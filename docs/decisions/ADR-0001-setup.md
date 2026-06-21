# ADR-0001: Next.js App Router + Prisma/PostgreSQL on Vercel

- Status: Accepted
- Date: 2026-06-08
- Deciders: <me>

## Context
Building a multi-tenant issue tracker as a solo developer at ~15h/week. It needs
both public, SEO-critical marketing pages and a dynamic, per-user authenticated
dashboard. I want end-to-end type safety, a single codebase, and simple deployment.

## Decision
We will use Next.js 16 (App Router) with TypeScript in strict mode, Tailwind for
styling, Prisma + PostgreSQL for data, and deploy on Vercel. Environment variables
are validated at startup with Zod so a missing/invalid var fails the build.

## Consequences
**Easier / gained:**
- One codebase serves both the public site (static/cached) and the app (dynamic).
- Server Components keep data and secrets on the server and cut client JS.
- First-class Vercel deploys with preview environments; type-safe DB access.

**Harder / cost:**
- App Router + RSC + Cache Components has a real learning curve.
- Serverless requires connection pooling for Postgres (Accelerate or a pooled provider).
- Prisma adds a generate/migrate step to the build.

## Alternatives considered
- **Vite SPA + separate API** — rejected: loses SSR/SEO for the marketing pages and
  adds a second thing to deploy and maintain.
- **Remix** — viable and capable, but less familiar to me and a smaller ecosystem for
  this particular use case.
- **Drizzle instead of Prisma** — lighter and SQL-first, but Prisma's migrations and
  DX better fit a solo project on a tight time budget.