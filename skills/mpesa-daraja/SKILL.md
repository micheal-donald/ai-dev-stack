---
name: mpesa-daraja
description: M-Pesa Daraja API integration patterns. Use when implementing STK Push
  payments, processing payment callbacks, handling M-Pesa-to-crypto on-ramp flows,
  or troubleshooting M-Pesa transaction issues. Kenya-specific.
---

# M-Pesa Daraja Patterns

## When to Use This Skill

- Initiating STK Push (Lipa Na M-Pesa Online)
- Processing Daraja payment callbacks
- Building the M-Pesa → FGLD on-ramp flow
- Handling transaction status queries
- Debugging failed M-Pesa transactions

## Authentication

Daraja uses OAuth2. Token expires every 3600s — cache it.

```typescript
// convex/mpesa.ts
async function getDarajaToken(): Promise<string> {
  const auth = Buffer.from(
    `${process.env.MPESA_CONSUMER_KEY}:${process.env.MPESA_CONSUMER_SECRET}`
  ).toString("base64");

  const response = await fetch(
    "https://sandbox.safaricom.co.ke/oauth/v1/generate?grant_type=client_credentials",
    { headers: { Authorization: `Basic ${auth}` } }
  );

  const data = await response.json();
  return data.access_token;
}
```

**Production URL**: `https://api.safaricom.co.ke/` (swap `sandbox` when going live)

## STK Push (Lipa Na M-Pesa)

```typescript
export const initiateSTKPush = action({
  args: {
    phoneNumber: v.string(), // Format: 254XXXXXXXXX
    amount: v.number(),       // KES amount (integer)
    entryId: v.id("entries"), // Reference for callback
  },
  handler: async (ctx, args) => {
    const token = await getDarajaToken();
    const timestamp = new Date().toISOString().replace(/[-T:.Z]/g, "").slice(0, 14);
    const password = Buffer.from(
      `${process.env.MPESA_SHORTCODE}${process.env.MPESA_PASSKEY}${timestamp}`
    ).toString("base64");

    const response = await fetch(
      "https://sandbox.safaricom.co.ke/mpesa/stkpush/v1/processrequest",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${token}`,
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          BusinessShortCode: process.env.MPESA_SHORTCODE,
          Password: password,
          Timestamp: timestamp,
          TransactionType: "CustomerPayBillOnline",
          Amount: args.amount,
          PartyA: args.phoneNumber,
          PartyB: process.env.MPESA_SHORTCODE,
          PhoneNumber: args.phoneNumber,
          CallBackURL: `${process.env.MPESA_CALLBACK_URL}/api/mpesa/callback`,
          AccountReference: `FGLD-${args.entryId}`,
          TransactionDesc: "FGLD Token Purchase",
        }),
      }
    );

    const data = await response.json();

    if (data.ResponseCode !== "0") {
      throw new Error(`STK Push failed: ${data.ResponseDescription}`);
    }

    // Store the checkout request for idempotency
    await ctx.runMutation(internal.mpesa.storeCheckoutRequest, {
      checkoutRequestId: data.CheckoutRequestID,
      merchantRequestId: data.MerchantRequestID,
      entryId: args.entryId,
      phoneNumber: args.phoneNumber,
      amount: args.amount,
      status: "pending",
    });

    return { checkoutRequestId: data.CheckoutRequestID };
  },
});
```

## Callback Handler

```typescript
// CRITICAL: Callbacks must be idempotent.
// Daraja sends duplicate callbacks. Always check CheckoutRequestID.

export const handleCallback = action({
  args: { body: v.any() },
  handler: async (ctx, args) => {
    const callback = args.body.Body.stkCallback;
    const checkoutRequestId = callback.CheckoutRequestID;
    const resultCode = callback.ResultCode;

    // Idempotency check
    const existing = await ctx.runQuery(internal.mpesa.getCheckoutRequest, {
      checkoutRequestId,
    });

    if (!existing) return; // Unknown checkout request
    if (existing.status !== "pending") return; // Already processed

    if (resultCode === 0) {
      // Payment successful
      const metadata = callback.CallbackMetadata.Item;
      const mpesaReceiptNumber = metadata.find(
        (i: any) => i.Name === "MpesaReceiptNumber"
      )?.Value;

      await ctx.runMutation(internal.mpesa.confirmPayment, {
        checkoutRequestId,
        mpesaReceiptNumber,
      });

      // Trigger FGLD mint (on-ramp)
      await ctx.scheduler.runAfter(0, internal.solana.mintFGLD, {
        entryId: existing.entryId,
        amountKES: existing.amount,
      });
    } else {
      // Payment failed
      await ctx.runMutation(internal.mpesa.failPayment, {
        checkoutRequestId,
        reason: callback.ResultDesc,
      });
    }
  },
});
```

## Phone Number Formatting

```typescript
// Daraja requires 254XXXXXXXXX format
function formatKenyanPhone(phone: string): string {
  const cleaned = phone.replace(/\D/g, "");
  if (cleaned.startsWith("0")) return `254${cleaned.slice(1)}`;
  if (cleaned.startsWith("+254")) return cleaned.slice(1);
  if (cleaned.startsWith("254")) return cleaned;
  throw new Error(`Invalid Kenyan phone number: ${phone}`);
}
```

## Anti-Patterns

- **Never** process a callback without checking `CheckoutRequestID` for duplicates
- **Never** store amounts as floats — M-Pesa uses integer KES amounts
- **Never** hardcode sandbox URLs in production — use environment variable for base URL
- **Never** log full callback payloads in production — they contain sensitive data
- **Never** trust `ResultCode` alone — also verify the amount matches what was requested
