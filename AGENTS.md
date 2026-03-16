# Agent Context — FPL Staking Platform

> This file is read automatically by coding agents (Claude Code, OpenCode, Cursor).
> It contains project-specific rules, patterns, and accumulated error prevention.
> Update this file every time the agent makes a mistake you want to prevent.

## Project Overview

Decentralized fantasy football staking platform. Users build FPL lineups, join leagues,
stake FGLD (Solana SPL token), and compete for the pot. Supports crypto wallets and
M-Pesa on-ramp for East African markets.

See `spec.md` for full product specification with feature map and user flows.

## Project Structure

```
/app                     → TanStack Start routes and pages
  /routes/
    __root.tsx           → Root layout with auth provider and wallet adapter
    index.tsx            → Landing page
    dashboard.tsx        → Authenticated dashboard
    leagues/
      index.tsx          → Browse open leagues
      $leagueId.tsx      → League detail + leaderboard
      create.tsx         → Create private league (Pro only)
    lineup/
      $leagueId.tsx      → Lineup builder (pitch visualization)
/convex                  → Backend functions
  schema.ts              → Database schema (SOURCE OF TRUTH for all types)
  auth.ts                → Better Auth Convex adapter
  leagues.ts             → League queries and mutations
  entries.ts             → Entry mutations with lineup validation
  scores.ts              → Score fetching and settlement logic
  billing.ts             → Autumn integration (check, track, checkout)
  mpesa.ts               → M-Pesa Daraja actions (STK Push, callbacks)
  crons.ts               → Scheduled functions (score fetch, settlement)
/components              → Shared React components
  /ui                    → shadcn/ui components (DO NOT EDIT directly)
  /lineup                → Pitch visualization, player cards, formation picker
  /league                → League cards, leaderboard table, entry form
/lib                     → Client utilities
  auth-client.ts         → Better Auth client setup
  autumn-client.ts       → Autumn React hooks (useAutumn)
  solana.ts              → Wallet adapter config, transaction helpers
  fpl-api.ts             → FPL Bootstrap API types and fetchers
/programs                → Solana program (Anchor)
  /fgld-escrow           → Escrow program for league staking
```

## Stack Rules

These are non-negotiable. If you're unsure, follow these over documentation defaults.

1. **All backend logic in Convex functions** — never in TanStack Start server functions
   or API routes. Convex is the backend. TanStack Start is the frontend framework.

2. **Auth via Better Auth** — session validation happens in Convex using the auth adapter.
   Never roll custom auth logic. Never store passwords manually.

3. **Billing via Autumn SDK** — always call `/check` before gated mutations.
   Always call `/track` after usage events (league joins, API calls).
   Never hardcode plan limits — they live in Autumn dashboard.

4. **UI from shadcn/ui only** — no Material UI, no Chakra, no Ant Design.
   If a component doesn't exist in shadcn/ui, build it from Radix primitives + Tailwind.

5. **Styles via Tailwind CSS** — no CSS modules, no styled-components, no inline styles
   (except for dynamic values that Tailwind can't handle).

6. **Convex indexes for every filtered query** — if you're filtering with `.filter()`,
   you need an index. No exceptions. Full table scans will fail at scale.

7. **Solana interactions via actions only** — Convex `action` (not `query` or `mutation`)
   for any external API call, including Solana RPC. Actions can have side effects.

8. **M-Pesa callbacks are idempotent** — use the `CheckoutRequestID` as idempotency key.
   Store in Convex, check before processing. Daraja sends duplicate callbacks.

## Coding Patterns

### Convex Query (with auth)
```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const getOpenLeagues = query({
  args: { gameweek: v.number() },
  handler: async (ctx, args) => {
    // Auth check for protected queries
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    return ctx.db
      .query("leagues")
      .withIndex("by_gameweek_status", (q) =>
        q.eq("gameweek", args.gameweek).eq("status", "open")
      )
      .order("desc")
      .take(20);
  },
});
```

### Convex Mutation (with billing check)
```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const createPrivateLeague = mutation({
  args: {
    name: v.string(),
    gameweek: v.number(),
    entryFee: v.number(),
    maxParticipants: v.number(),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    // ALWAYS check billing access before gated features
    const billingCheck = await ctx.runAction(internal.billing.checkFeature, {
      userId: identity.subject,
      featureId: "create_private_league",
    });

    if (!billingCheck.allowed) {
      throw new Error("Upgrade to Pro to create private leagues");
    }

    return ctx.db.insert("leagues", {
      name: args.name,
      gameweek: args.gameweek,
      entryFee: args.entryFee,
      maxParticipants: args.maxParticipants,
      type: "private",
      status: "open",
      createdBy: identity.subject,
      participantCount: 0,
    });
  },
});
```

### Lineup Validation
```typescript
// Formation rules — these are FIXED, do not change
const FORMATION_RULES = {
  gk:  { min: 1, max: 1 },
  def: { min: 3, max: 4 },
  mid: { min: 3, max: 5 },
  atk: { min: 1, max: 3 },
} as const;

const TOTAL_PLAYERS = 11;

function validateLineup(lineup: Lineup): boolean {
  const total = lineup.gk.length + lineup.def.length +
                lineup.mid.length + lineup.atk.length;

  if (total !== TOTAL_PLAYERS) return false;

  for (const [pos, rules] of Object.entries(FORMATION_RULES)) {
    const count = lineup[pos as keyof Lineup].length;
    if (count < rules.min || count > rules.max) return false;
  }

  // Check for duplicate players
  const allIds = [...lineup.gk, ...lineup.def, ...lineup.mid, ...lineup.atk];
  return new Set(allIds).size === allIds.length;
}
```

## Testing Conventions

- **Convex functions**: Integration tests using `convex-test` library
- **Lineup validation**: Unit tests covering all valid formations + edge cases
- **Solana interactions**: Devnet integration tests (never mainnet in CI)
- **M-Pesa flows**: Sandbox mode with Daraja test credentials
- **E2E**: Playwright for critical user flows (join league, stake, view leaderboard)

Run tests before every PR: `npx convex dev --once && npm test`

## Do NOT

<!-- This section grows over time. Add every agent mistake here. -->

- ❌ **Never use `ctx.db.query("table").collect()` without `.take(limit)`**
  Agents love to do this. It loads the entire table into memory. Always paginate.

- ❌ **Never import from `convex/_generated/` in frontend code**
  Use the generated hooks from `convex/react` instead.

- ❌ **Never store FGLD amounts as floating point**
  Use lamports (u64 integers). 1 FGLD = 1_000_000_000 lamports.

- ❌ **Never call Solana RPC from a Convex `query` or `mutation`**
  External calls only in `action`. Queries and mutations must be deterministic.

- ❌ **Never trust client-side formation validation alone**
  Always re-validate in the Convex mutation before accepting an entry.

- ❌ **Never use `useEffect` to fetch Convex data**
  Use `useQuery` from `convex/react`. It handles real-time subscriptions automatically.

- ❌ **Never hardcode gameweek numbers**
  Fetch the current gameweek from FPL bootstrap-static API.

- ❌ **Never process an M-Pesa callback without checking idempotency**
  Daraja sends duplicates. Check `CheckoutRequestID` in Convex before processing.

- ❌ **Never expose Autumn API keys in client-side code**
  Autumn calls happen in Convex actions (server-side only).

- ❌ **Never use `WidthType.PERCENTAGE` in docx table generation**
  Breaks in Google Docs. Always use `WidthType.DXA`.

## Environment Variables

```
# Convex
CONVEX_DEPLOYMENT=           # Set by `npx convex dev`

# Better Auth
BETTER_AUTH_SECRET=          # 32+ char random string
BETTER_AUTH_URL=             # Your app's base URL
GOOGLE_CLIENT_ID=            # Google OAuth
GOOGLE_CLIENT_SECRET=

# Autumn
AUTUMN_API_KEY=              # From Autumn dashboard (server-side only)

# Solana
SOLANA_RPC_URL=              # Helius or Alchemy RPC
FGLD_MINT_ADDRESS=           # SPL token mint address
ESCROW_PROGRAM_ID=           # Deployed Anchor program ID

# M-Pesa Daraja
MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_CALLBACK_URL=          # Public URL for Daraja callbacks

# Sentry
SENTRY_DSN=
```

---

*Last updated: 2026-03-14*
*Maintained by: Micheal Monyenye*
*Every "Do NOT" entry has a story behind it. Ask me sometime.*
