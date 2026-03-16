# Product Specification

> This is a living document. Update it as the product evolves.
> AI agents use this as their primary source of truth for "what to build."

## Problem

<!-- One paragraph. Who has this problem? Why does it matter? Why now? -->

Fantasy sports platforms take a cut of every bet, offer no transparency on fund management,
and exclude markets where mobile money (not credit cards) is the primary payment rail.
Millions of FPL managers in Africa and Asia have no way to stake on their skill
using the payment methods they actually have.

## Solution

A decentralized fantasy football staking platform where managers create FPL teams,
join weekly leagues, stake crypto (FGLD token on Solana) to enter, and the highest
scorer takes the pot. Transparent, onchain settlement. M-Pesa on-ramp for markets
where crypto wallets aren't mainstream.

## Users & Personas

| Persona | Description | Willingness to Pay |
|---------|-------------|-------------------|
| **Crypto-native FPL manager** | Already has a Solana wallet. Wants to stake on skill. | Direct FGLD purchase |
| **Mobile-money FPL manager** | Plays FPL obsessively but uses M-Pesa, not Coinbase. | M-Pesa → FGLD on-ramp |
| **SACCO league organizer** | Runs informal betting pools. Wants transparency. | Commission on league fees |

## Feature Map

Each feature maps to a billing tier AND a technical implementation.
This is what the agent uses to generate correct code with correct access controls.

| Feature | Free | Pro ($9/mo) | Implementation |
|---------|------|-------------|----------------|
| Join public leagues | 3/week | Unlimited | Convex mutation + Autumn usage tracking |
| Create private leagues | ❌ | ✅ | Autumn feature gate via `/check` |
| Lineup builder (pitch view) | ✅ | ✅ | React component, Convex query for player data |
| Real-time leaderboard | ✅ | ✅ | Convex subscription (live updates) |
| Staking (FGLD) | ✅ | ✅ | Solana program interaction via `@solana/web3.js` |
| M-Pesa on-ramp | ❌ | ✅ | Daraja STK Push → FGLD mint action |
| Historical performance | ❌ | ✅ | Convex query with date range filter |
| API access | ❌ | ✅ | Better Auth API key plugin + rate limiting |

## Architecture Decision Records

<!-- WHY each choice was made. Agents use this to avoid suggesting alternatives. -->

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Frontend framework | [TanStack Start](https://tanstack.com/start) on [Cloudflare Workers](https://workers.cloudflare.com) | No vendor lock-in, edge-fast, type-safe routing |
| Backend + DB | [Convex](https://convex.dev) | Real-time sync for leaderboards without WebSocket boilerplate. TypeScript-native = AI-friendly |
| Auth | [Better Auth](https://better-auth.com) | Self-hosted, framework-agnostic. Plugin for API keys. Passkey support for mobile |
| Billing | [Autumn](https://useautumn.com) on [Stripe](https://stripe.com) | 3 API calls, no webhooks. Usage-based billing for league joins |
| Global payments | [Polar](https://polar.sh) | MoR for international tax compliance if selling subscriptions globally |
| Blockchain | Solana (mainnet-beta) | Low fees, fast finality, large DeFi ecosystem for token liquidity |
| Mobile | [Expo](https://expo.dev) | Shared React codebase with web. OTA updates. |
| Error monitoring | [Sentry](https://sentry.io) | Industry standard. Tembo integration for auto-fix |
| Code review | [Tembo](https://tembo.io) | Autonomous PR review + Sentry error → fix PR loop |
| Docs | [Mintlify](https://mintlify.com) | API docs for third-party integrations |

## Data Model (Source of Truth)

<!-- This section syncs with convex/schema.ts. Update BOTH when changing. -->

```
Users
├── id, email, name, walletAddress?, phoneNumber?
├── authProvider: "email" | "google" | "wallet"
└── tier: "free" | "pro"

Leagues
├── id, name, gameweek, entryFee (FGLD lamports)
├── type: "public" | "private"
├── status: "open" | "locked" | "settled"
├── createdBy → Users.id
└── maxParticipants: number

Entries
├── id, leagueId → Leagues.id, userId → Users.id
├── lineup: { gk: playerId[], def: playerId[], mid: playerId[], atk: playerId[] }
├── formationValid: boolean (computed)
├── score: number (updated after gameweek)
└── stakeTxHash: string (Solana transaction signature)

Transactions
├── id, userId → Users.id, type: "stake" | "payout" | "onramp"
├── amount, currency: "FGLD" | "KES"
├── status: "pending" | "confirmed" | "failed"
├── txHash?, mpesaReceiptNumber?
└── createdAt
```

## User Flows

### Flow 1: Join League and Stake

```
User opens app
  → Selects league (Convex query: open leagues for current gameweek)
  → Builds lineup (React pitch component, validated against formation rules)
  → Confirms entry
  → IF wallet connected: Solana transaction (FGLD transfer to league escrow PDA)
  → IF M-Pesa user: STK Push → on-ramp service → FGLD mint → escrow
  → Entry recorded in Convex (Entries table)
  → League leaderboard updates in real-time (Convex subscription)
```

### Flow 2: Gameweek Settlement

```
Gameweek ends (FPL API data finalized, ~2 hours after last match)
  → Cron job fetches final scores (Convex scheduled function)
  → Scores assigned to each Entry
  → Winner determined per league
  → Solana program releases escrow to winner wallet
  → Payout recorded in Transactions
  → Push notification to winner (Expo push)
```

## Verification Criteria

<!-- How the agent (and Tembo) verify that a feature works correctly. -->

| Feature | Verification |
|---------|-------------|
| Lineup validation | Unit test: all valid formations (4-4-2, 4-3-3, 3-5-2, etc.) pass; invalid ones reject |
| Staking | Integration test: FGLD transfers to escrow PDA, balance decrements sender |
| M-Pesa on-ramp | E2E test: STK push callback → FGLD mint → entry created (use sandbox) |
| Real-time leaderboard | Manual: open two browser tabs, confirm score updates propagate within 1s |
| Settlement | Integration test: escrow releases full pot to highest-scoring entry |
| Billing gate | Test: free user blocked from creating private league; pro user allowed |

## Out of Scope (v1)

- Multi-gameweek leagues (season-long)
- Secondary market for FGLD
- Social features (chat, friend lists)
- Native iOS/Android app (web-first, Expo later)

---

*Last updated: 2026-03-14*
*Spec owner: Micheal Monyenye*
