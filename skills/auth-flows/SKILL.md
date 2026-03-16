---
name: auth-flows
description: Better Auth integration patterns for this project. Use when implementing 
  login, signup, session validation, protected routes, API key generation, or 
  role-based access control.
---

# Better Auth Flows

## When to Use This Skill

- Adding authentication to a new route or component
- Validating sessions in Convex functions
- Implementing social OAuth (Google, GitHub)
- Setting up API key authentication for external consumers
- Implementing role-based access (free vs pro users)

## Server Setup (Convex Adapter)

```typescript
// convex/auth.ts
import { betterAuth } from "better-auth";
import { convexAdapter } from "better-auth/adapters/convex";

export const auth = betterAuth({
  database: convexAdapter(),
  emailAndPassword: { enabled: true },
  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    },
  },
  plugins: [
    // API keys for programmatic access (Pro users only)
    apiKey({
      // Validate that user has Pro tier before issuing key
      onCreateKey: async ({ userId }) => {
        // Check Autumn for Pro access
        const check = await autumn.check({ customerId: userId, featureId: "api_access" });
        if (!check.allowed) throw new Error("API access requires Pro plan");
      },
    }),
  ],
});
```

## Client Setup

```typescript
// lib/auth-client.ts
import { createAuthClient } from "better-auth/client";

export const authClient = createAuthClient({
  baseURL: import.meta.env.VITE_APP_URL,
});

// Export typed hooks
export const { useSession, signIn, signUp, signOut } = authClient;
```

## Protected Routes (TanStack Start)

```typescript
// app/routes/dashboard.tsx
import { createFileRoute, redirect } from "@tanstack/react-router";
import { authClient } from "~/lib/auth-client";

export const Route = createFileRoute("/dashboard")({
  beforeLoad: async () => {
    const session = await authClient.getSession();
    if (!session) {
      throw redirect({ to: "/login" });
    }
    return { session };
  },
  component: DashboardPage,
});
```

## Session Validation in Convex

```typescript
// Pattern: get authenticated user in any Convex function
const identity = await ctx.auth.getUserIdentity();
if (!identity) throw new Error("Unauthenticated");

// identity.subject = user ID
// identity.email = user email
// identity.name = user display name
```

## Sign-In Components

```tsx
// components/auth/LoginForm.tsx
import { signIn } from "~/lib/auth-client";
import { Button } from "~/components/ui/button";

export function LoginForm() {
  const handleGoogleLogin = async () => {
    await signIn.social({ provider: "google", callbackURL: "/dashboard" });
  };

  const handleEmailLogin = async (email: string, password: string) => {
    await signIn.email({ email, password, callbackURL: "/dashboard" });
  };

  return (
    <div className="space-y-4">
      <Button onClick={handleGoogleLogin} variant="outline" className="w-full">
        Continue with Google
      </Button>
      {/* Email form here */}
    </div>
  );
}
```

## Anti-Patterns

- **Never** store passwords or secrets in Convex tables manually — Better Auth handles this
- **Never** check auth on the client and skip server validation — always validate in Convex
- **Never** pass session tokens in URL parameters — use HTTP-only cookies (Better Auth default)
- **Never** implement custom JWT logic — Better Auth's session management is sufficient
