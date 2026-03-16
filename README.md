# 2026 AI-Native Developer Stack — Companion Repo

> **Blog post**: [I Stopped Writing Code. I Started Writing Specs.](https://medium.com/@michealmonyenye/i-stopped-writing-code-i-started-writing-specs)

This repo contains the reference implementation of the **Three-File Contract** methodology described in the blog post. These are production-tested templates drawn from real projects — a crypto staking platform, a SACCO treasury system for Kenyan boda boda operators, and payment orchestration infrastructure.

## What's Inside

```
├── spec.md                          # Product specification template
├── AGENTS.md                        # Agent context for coding assistants
├── skills/
│   ├── convex-patterns/SKILL.md     # Convex database patterns
│   ├── auth-flows/SKILL.md          # Better Auth integration
│   ├── billing-integration/SKILL.md # Autumn + Stripe billing
│   ├── mpesa-daraja/SKILL.md        # M-Pesa Daraja API patterns
│   └── solana-staking/SKILL.md      # Solana program interactions
├── .tembo/
│   └── config.yaml                  # Tembo automation rules
└── examples/
    └── before-after.md              # Real before/after comparison
```

## The Idea

AI coding agents (Claude Code, OpenCode, Cursor) are only as good as the context you give them. These three files — `spec.md`, `AGENTS.md`, and `skills/` — form a contract between you and the agent that:

1. **Eliminates ambiguity** → Agent generates correct code on first pass
2. **Prevents repeat mistakes** → "Do NOT" rules accumulate over time
3. **Enables progressive disclosure** → Agent loads only relevant skills per task
4. **Compounds across projects** → Skills transfer to every new product you build

## How to Use This

**Option A: Copy into an existing project**
```bash
# Copy the three-file contract into your project
cp spec.md AGENTS.md your-project/
cp -r skills/ your-project/skills/
```

Then customize for your stack, your schema, and your conventions.

**Option B: Start a new project from this template**
```bash
git clone https://github.com/your-username/2026-ai-dev-stack.git my-new-project
cd my-new-project
# Edit spec.md with your product idea
# Edit AGENTS.md with your stack decisions
# Keep or remove skills based on your tech choices
```

## The Stack

These templates are designed around the following tools, but the methodology works with any stack:

| Layer | Tool | Role |
|-------|------|------|
| Frontend | [TanStack Start](https://tanstack.com/start) | Type-safe full-stack React framework |
| UI | [shadcn/ui](https://ui.shadcn.com) | Copy-paste component system |
| Backend | [Convex](https://convex.dev) | Reactive TypeScript backend + database |
| Auth | [Better Auth](https://better-auth.com) | Framework-agnostic auth library |
| Billing | [Autumn](https://useautumn.com) | Stripe billing abstraction |
| Payments (MoR) | [Polar](https://polar.sh) | Merchant of Record for global sales |
| Code Review | [Tembo](https://tembo.io) | Autonomous coding agent platform |
| Error Monitoring | [Sentry](https://sentry.io) | Error tracking and performance |
| Web Scraping | [Firecrawl](https://firecrawl.dev) | LLM-ready web data extraction |
| AI Search | [Exa](https://exa.ai) | Semantic search API for agents |
| Mobile | [Expo](https://expo.dev) | React Native framework |
| Docs | [Mintlify](https://mintlify.com) | Developer documentation platform |
| Coding Agent | [OpenCode](https://opencode.ai) | Open-source terminal coding agent |

## About

Built by [Micheal Monyenye](https://github.com/your-username) — Senior DevOps & Cloud Platform Engineer building at the intersection of fintech, crypto, and AI-native development.

If this helped you, star the repo. If you have improvements, open a PR.

## License

MIT — use however you want.
