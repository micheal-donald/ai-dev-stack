---
name: solana-staking
description: Solana program interaction patterns for FGLD token staking. Use when 
  implementing wallet connection, token transfers, escrow deposits/withdrawals, or 
  on-chain transaction verification. All Solana calls must be in Convex actions.
---

# Solana Staking Patterns

## When to Use This Skill

- Connecting user wallets (Phantom, Solflare, Backpack)
- Transferring FGLD tokens to league escrow
- Verifying on-chain transactions from Convex
- Releasing escrow to winners after settlement
- Minting FGLD via the on-ramp (M-Pesa → FGLD)

## Wallet Connection (Frontend)

```tsx
// lib/solana.ts
import { WalletAdapterNetwork } from "@solana/wallet-adapter-base";
import { PhantomWalletAdapter } from "@solana/wallet-adapter-wallets";
import { clusterApiUrl } from "@solana/web3.js";

export const network = WalletAdapterNetwork.Devnet; // Switch to Mainnet for prod
export const endpoint = process.env.SOLANA_RPC_URL || clusterApiUrl(network);
export const wallets = [new PhantomWalletAdapter()];
```

```tsx
// In root layout (__root.tsx)
import { WalletProvider } from "@solana/wallet-adapter-react";
import { wallets, endpoint } from "~/lib/solana";

<WalletProvider wallets={wallets} autoConnect>
  {children}
</WalletProvider>
```

## FGLD Token Constants

```typescript
// CRITICAL: All amounts in lamports (u64 integer). 1 FGLD = 1_000_000_000 lamports.
// Never use floating point for token amounts.

export const FGLD_DECIMALS = 9;
export const FGLD_MINT = new PublicKey(process.env.FGLD_MINT_ADDRESS!);
export const ESCROW_PROGRAM = new PublicKey(process.env.ESCROW_PROGRAM_ID!);

export function fgldToLamports(amount: number): bigint {
  return BigInt(Math.round(amount * 10 ** FGLD_DECIMALS));
}

export function lamportsToFgld(lamports: bigint): number {
  return Number(lamports) / 10 ** FGLD_DECIMALS;
}
```

## Staking Flow (Client → Convex → Chain)

```tsx
// Frontend: initiate stake
const { publicKey, sendTransaction } = useWallet();
const stakeEntry = useMutation(api.entries.submitEntry);

async function handleStake(leagueId: string, lineup: Lineup) {
  // 1. Submit entry to Convex (validates lineup, checks billing)
  const entryId = await stakeEntry({ leagueId, lineup });

  // 2. Build Solana transaction
  const tx = new Transaction().add(
    // Transfer FGLD to escrow PDA
    createTransferCheckedInstruction(
      userFGLDAccount,     // source (user's ATA)
      FGLD_MINT,           // mint
      escrowFGLDAccount,   // destination (league escrow PDA's ATA)
      publicKey!,          // owner
      fgldToLamports(entryFee),
      FGLD_DECIMALS
    )
  );

  // 3. Send and confirm
  const signature = await sendTransaction(tx, connection);
  await connection.confirmTransaction(signature, "confirmed");

  // 4. Record tx hash in Convex
  await confirmStake({ entryId, txHash: signature });
}
```

## Escrow PDA Derivation

```typescript
// Deterministic escrow address per league
function getEscrowPDA(leagueId: string): [PublicKey, number] {
  return PublicKey.findProgramAddressSync(
    [Buffer.from("escrow"), Buffer.from(leagueId)],
    ESCROW_PROGRAM
  );
}
```

## Transaction Verification (Convex Action)

```typescript
// convex/solana.ts — MUST be an action (external API call)
export const verifyTransaction = action({
  args: { txHash: v.string(), expectedAmount: v.number() },
  handler: async (ctx, args) => {
    const connection = new Connection(process.env.SOLANA_RPC_URL!);

    const tx = await connection.getTransaction(args.txHash, {
      commitment: "confirmed",
      maxSupportedTransactionVersion: 0,
    });

    if (!tx) throw new Error("Transaction not found or not confirmed");
    if (tx.meta?.err) throw new Error("Transaction failed on-chain");

    // Verify amount transferred matches expected
    // ... parse token balance changes from tx.meta.preTokenBalances / postTokenBalances

    return { verified: true, slot: tx.slot };
  },
});
```

## Anti-Patterns

- **Never** store FGLD amounts as `number` — use lamports as `bigint` or string
- **Never** call Solana RPC from Convex `query` or `mutation` — actions only
- **Never** skip `confirmTransaction` — unconfirmed transactions can be dropped
- **Never** hardcode RPC URLs — use environment variables (switch devnet/mainnet)
- **Never** derive PDAs on the client and trust them on the server — re-derive server-side
