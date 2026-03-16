---
name: convex-patterns
description: Convex database query, mutation, and action patterns for this project. 
  Use when writing backend functions, modifying the schema, or setting up real-time 
  subscriptions. Includes index design, pagination, and scheduled function patterns.
---

# Convex Patterns

## When to Use This Skill

- Writing any new query, mutation, or action
- Adding a new table or index to the schema
- Setting up real-time subscriptions in frontend components
- Creating scheduled functions (cron jobs)
- Paginating large result sets

## Schema Reference

Always check `/convex/schema.ts` before writing functions. The schema is the source
of truth. If the schema doesn't have what you need, update the schema FIRST, then
write the function.

## Query Patterns

### Basic query with index
```typescript
export const getByStatus = query({
  args: { status: v.string() },
  handler: async (ctx, args) => {
    return ctx.db
      .query("leagues")
      .withIndex("by_status", (q) => q.eq("status", args.status))
      .order("desc")
      .take(20); // ALWAYS limit results
  },
});
```

### Paginated query
```typescript
export const listPaginated = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return ctx.db
      .query("leagues")
      .withIndex("by_creation_time")
      .order("desc")
      .paginate(args.paginationOpts);
  },
});
```

### Query with relationship (manual join)
```typescript
export const getLeagueWithEntries = query({
  args: { leagueId: v.id("leagues") },
  handler: async (ctx, args) => {
    const league = await ctx.db.get(args.leagueId);
    if (!league) throw new Error("League not found");

    const entries = await ctx.db
      .query("entries")
      .withIndex("by_league", (q) => q.eq("leagueId", args.leagueId))
      .collect(); // OK here because entries per league are bounded by maxParticipants

    // Fetch user data for each entry
    const entriesWithUsers = await Promise.all(
      entries.map(async (entry) => {
        const user = await ctx.db.get(entry.userId);
        return { ...entry, userName: user?.name ?? "Unknown" };
      })
    );

    return { league, entries: entriesWithUsers };
  },
});
```

## Mutation Patterns

### Mutation with auth + validation
```typescript
export const submitEntry = mutation({
  args: {
    leagueId: v.id("leagues"),
    lineup: v.object({
      gk: v.array(v.string()),
      def: v.array(v.string()),
      mid: v.array(v.string()),
      atk: v.array(v.string()),
    }),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    const league = await ctx.db.get(args.leagueId);
    if (!league) throw new Error("League not found");
    if (league.status !== "open") throw new Error("League is not accepting entries");

    // Validate lineup server-side (NEVER trust client validation alone)
    if (!validateLineup(args.lineup)) {
      throw new Error("Invalid lineup formation");
    }

    // Check for duplicate entry
    const existing = await ctx.db
      .query("entries")
      .withIndex("by_league_user", (q) =>
        q.eq("leagueId", args.leagueId).eq("userId", identity.subject)
      )
      .first();

    if (existing) throw new Error("Already entered this league");

    return ctx.db.insert("entries", {
      leagueId: args.leagueId,
      userId: identity.subject,
      lineup: args.lineup,
      formationValid: true,
      score: 0,
      stakeTxHash: "",
    });
  },
});
```

## Action Patterns (External API Calls)

### Action for Solana interaction
```typescript
// Actions CAN call external APIs. Queries and mutations CANNOT.
export const verifyStakeTransaction = action({
  args: {
    txHash: v.string(),
    entryId: v.id("entries"),
  },
  handler: async (ctx, args) => {
    const connection = new Connection(process.env.SOLANA_RPC_URL!);

    const tx = await connection.getTransaction(args.txHash, {
      commitment: "confirmed",
    });

    if (!tx) throw new Error("Transaction not found");

    // Verify the transaction transferred FGLD to escrow
    // ... validation logic ...

    // Update the entry with confirmed stake
    await ctx.runMutation(internal.entries.confirmStake, {
      entryId: args.entryId,
      txHash: args.txHash,
    });
  },
});
```

## Scheduled Functions

```typescript
// In convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Fetch FPL scores every hour during active gameweeks
crons.interval(
  "fetch-fpl-scores",
  { hours: 1 },
  internal.scores.fetchAndUpdateScores
);

// Settle completed leagues daily at 6 AM UTC
crons.cron(
  "settle-leagues",
  "0 6 * * *",
  internal.scores.settleCompletedLeagues
);

export default crons;
```

## Index Design Rules

1. Every `.withIndex()` call must reference an index defined in `schema.ts`
2. Compound indexes: put equality fields first, range field last
3. Name indexes descriptively: `by_gameweek_status`, `by_league_user`
4. If you're using `.filter()` after a query, you probably need a new index

## Anti-Patterns

- **Never** use `.collect()` on unbounded queries — always `.take(n)` or paginate
- **Never** call external APIs from queries or mutations — use actions
- **Never** use `setTimeout` or `setInterval` — use Convex scheduled functions
- **Never** modify `_generated/` files — they're auto-generated by `npx convex dev`
- **Never** use `console.log` for production logging — Convex has built-in logging

## Frontend Integration

```tsx
// In a TanStack Start route component
import { useQuery, useMutation } from "convex/react";
import { api } from "../convex/_generated/api";

function LeaguePage() {
  // Real-time subscription — updates automatically when data changes
  const leagues = useQuery(api.leagues.getOpenLeagues, { gameweek: 20 });

  // Mutation with optimistic update
  const submitEntry = useMutation(api.entries.submitEntry);

  // NEVER use useEffect to fetch Convex data. useQuery handles it.
}
```
