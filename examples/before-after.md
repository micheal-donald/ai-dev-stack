# Before & After: Context Engineering in Practice

Real examples showing how the same AI coding agent produces different output
depending on the context you provide.

---

## Example 1: "Add a billing gate to league creation"

### ❌ BEFORE — Vague prompt, no context files

**Prompt to agent**: "Add a billing check so only paid users can create private leagues"

**Agent output** (wrong in 4 ways):

```typescript
// The agent invents its own billing logic
export async function createLeague(userId: string, data: LeagueData) {
  // ❌ Checks a "subscriptions" table that doesn't exist in our schema
  const sub = await db.query("subscriptions").filter(q => q.eq("userId", userId)).first();

  // ❌ Hardcodes plan names instead of using Autumn
  if (sub?.plan !== "pro") {
    throw new Error("Upgrade to pro");
  }

  // ❌ Uses wrong Convex API (this isn't how you write mutations)
  return await db.insert("leagues", { ...data, createdBy: userId });
}
```

**Time spent fixing**: 25 minutes rewriting to use Convex patterns + Autumn integration.

---

### ✅ AFTER — Same prompt, with AGENTS.md + billing skill loaded

**Prompt to agent**: "Add a billing check so only paid users can create private leagues"

**Agent output** (correct on first pass):

```typescript
// convex/leagues.ts
import { mutation } from "./_generated/server";
import { v } from "convex/values";
import { internal } from "./_generated/api";

export const createPrivateLeague = mutation({
  args: {
    name: v.string(),
    gameweek: v.number(),
    entryFee: v.number(),
    maxParticipants: v.number(),
  },
  handler: async (ctx, args) => {
    // 1. Auth (from AGENTS.md pattern)
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    // 2. Billing check via Autumn (from billing skill)
    const billingCheck = await ctx.runAction(internal.billing.checkFeature, {
      userId: identity.subject,
      featureId: "create_private_league",
    });
    if (!billingCheck.allowed) {
      throw new Error("Upgrade to Pro to create private leagues");
    }

    // 3. Execute (follows Convex mutation pattern from skill)
    const leagueId = await ctx.db.insert("leagues", {
      name: args.name,
      gameweek: args.gameweek,
      entryFee: args.entryFee,
      maxParticipants: args.maxParticipants,
      type: "private",
      status: "open",
      createdBy: identity.subject,
      participantCount: 0,
    });

    // 4. Track usage (from billing skill pattern)
    await ctx.scheduler.runAfter(0, internal.billing.trackUsage, {
      userId: identity.subject,
      featureId: "create_private_league",
    });

    return leagueId;
  },
});
```

**Time spent fixing**: 0 minutes. Reviewed, tested, merged.

---

## Example 2: "Handle M-Pesa payment callback"

### ❌ BEFORE — No M-Pesa skill

Agent generates a generic webhook handler that:
- Doesn't check for duplicate callbacks (Daraja sends them)
- Uses wrong phone number format
- Stores amounts as floats
- Calls Solana RPC from inside a Convex mutation (breaks determinism)

**Time to fix**: 45 minutes + debugging a production duplicate payment bug 2 days later.

### ✅ AFTER — With `skills/mpesa-daraja/SKILL.md` loaded

Agent generates a handler that:
- Checks `CheckoutRequestID` for idempotency (from skill anti-patterns)
- Formats phone as `254XXXXXXXXX` (from skill utility)
- Stores amounts as integers (from skill rules)
- Uses `ctx.scheduler.runAfter` to trigger Solana mint as a separate action (from skill pattern)

**Time to fix**: 0 minutes. The duplicate callback bug never happens.

---

## Example 3: Tembo auto-fix from Sentry error

### The error

```
TypeError: Cannot read properties of undefined (reading 'length')
  at validateLineup (convex/entries.ts:47:28)
  at handler (convex/entries.ts:31:5)
```

### What happened

A user submitted an entry with a `null` midfield array (the mobile client had a race condition).

### Tembo's auto-generated PR

```typescript
// Before (line 47)
if (lineup.mid.length < FORMATION_RULES.mid.min) return false;

// After (Tembo's fix)
if (!Array.isArray(lineup.mid) || lineup.mid.length < FORMATION_RULES.mid.min) return false;
```

Plus a regression test:

```typescript
test("validates lineup with null position array", () => {
  const lineup = { gk: ["p1"], def: ["p2", "p3", "p4"], mid: null, atk: ["p5"] };
  expect(validateLineup(lineup as any)).toBe(false);
});
```

**Time spent**: 2 minutes to review the PR and merge. Fix was live before I finished my coffee.

---

## The Compounding Math

| Week | Context Quality | Agent Accuracy | Features/Week | Fix Time |
|------|----------------|----------------|---------------|----------|
| 1 | Basic AGENTS.md | ~60% correct | 1 | Hours per bug |
| 4 | Refined + 3 skills | ~80% correct | 3-4 | Minutes per bug |
| 8 | Full skill library | ~90% correct | 5+ | Seconds (Tembo) |
| 12 | Mature + error history | ~95% correct | Limited by ideas | Automated |

The 35% accuracy improvement from week 1 to week 12 doesn't come from better AI models.
It comes from better context. Same Claude, same OpenCode. Different inputs, different outputs.

**That's the whole thesis.**
