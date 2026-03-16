---
name: billing-integration
description: Autumn billing integration patterns. Use when implementing feature gates,
  usage tracking, checkout flows, plan upgrades, or displaying billing UI.
  Autumn sits between this app and Stripe — never call Stripe directly.
---

# Billing Integration (Autumn)

## When to Use This Skill

- Gating a feature behind a paid plan
- Tracking usage events (league joins, API calls)
- Creating checkout flows for upgrades
- Displaying pricing tables or current plan info
- Handling plan changes (upgrade/downgrade)

## Three Core API Calls

Autumn reduces all billing logic to three operations:

### 1. `/check` — Can the user do this?
```typescript
// convex/billing.ts
export const checkFeature = action({
  args: { userId: v.string(), featureId: v.string() },
  handler: async (ctx, args) => {
    const response = await fetch("https://api.useautumn.com/v1/check", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${process.env.AUTUMN_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        customer_id: args.userId,
        feature_id: args.featureId,
      }),
    });
    return response.json(); // { allowed: boolean, remaining?: number }
  },
});
```

### 2. `/track` — Record that they did it
```typescript
export const trackUsage = action({
  args: { userId: v.string(), featureId: v.string(), value: v.optional(v.number()) },
  handler: async (ctx, args) => {
    await fetch("https://api.useautumn.com/v1/track", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${process.env.AUTUMN_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        customer_id: args.userId,
        feature_id: args.featureId,
        value: args.value ?? 1,
      }),
    });
  },
});
```

### 3. `/checkout` — Let them pay
```tsx
// Frontend: components/billing/UpgradeButton.tsx
import { useAutumn } from "@useautumn/react";

export function UpgradeButton() {
  const { checkout } = useAutumn();

  return (
    <Button onClick={() => checkout({ productId: "pro" })}>
      Upgrade to Pro
    </Button>
  );
  // Autumn returns a Stripe checkout URL or handles upgrade inline
}
```

## Feature-to-Plan Mapping

Defined in Autumn dashboard, NOT in code. Reference only:

| Feature ID | Free | Pro |
|-----------|------|-----|
| `join_public_league` | 3/week | Unlimited |
| `create_private_league` | ❌ | ✅ |
| `api_access` | ❌ | ✅ |
| `historical_data` | ❌ | ✅ |

## Pattern: Mutation with Billing Gate

```typescript
// ALWAYS follow this pattern for gated features:
// 1. Authenticate
// 2. Check billing
// 3. Execute logic
// 4. Track usage

export const joinLeague = mutation({
  args: { leagueId: v.id("leagues") },
  handler: async (ctx, args) => {
    // 1. Auth
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    // 2. Check
    const allowed = await ctx.runAction(internal.billing.checkFeature, {
      userId: identity.subject,
      featureId: "join_public_league",
    });
    if (!allowed.allowed) throw new Error("Weekly league limit reached. Upgrade to Pro.");

    // 3. Execute
    const entryId = await ctx.db.insert("entries", { /* ... */ });

    // 4. Track
    await ctx.scheduler.runAfter(0, internal.billing.trackUsage, {
      userId: identity.subject,
      featureId: "join_public_league",
    });

    return entryId;
  },
});
```

## Anti-Patterns

- **Never** hardcode plan limits in code — define in Autumn dashboard
- **Never** expose `AUTUMN_API_KEY` to the client — all Autumn calls from Convex actions
- **Never** skip tracking after a gated action — usage counts will drift
- **Never** call Stripe directly — Autumn handles Stripe communication
- **Never** implement webhook handlers for Stripe — Autumn manages subscription state
