# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## CryptoBot Platform (`artifacts/cryptobot`)

Full-featured cryptocurrency trading platform with:
- **Auth**: Clerk (Replit-managed, `@clerk/react` v6.5.0)
  - Public landing page at `/` (renders immediately, no auth gate)
  - Protected routes: `/dashboard`, `/bots`, `/strategies`, etc.
  - Sign-in at `/sign-in`, sign-up at `/sign-up`
  - `clerk.browser.js` self-hosted from `public/` (avoids CDN restrictions)
  - `VITE_CLERK_PUBLISHABLE_KEY` env var wired; proxy via `/api/__clerk` (production only)
- **Features**: Trading bots, strategies, backtesting, copy trading, whale tracking, Kalshi prediction markets, leaderboard, marketplace with reviews, portfolio PnL chart, DeFi yield tracker, APY alerts, visual Strategy Builder with inline backtest panel, paper trading mode (TODO)
- **Routing**: wouter with `base={basePath}`, all protected routes use `useAuth()` guard
- **UI**: Tailwind v4, shadcn/ui, Recharts, dark slate theme
- **Frontend pattern**: `const BASE = import.meta.env.BASE_URL.replace(/\/$/, "")` then `fetch(\`\${BASE}/api/...\`)`

## API Server (`artifacts/api-server`)

Express 5 backend at path `/api`:
- Clerk middleware wired (`clerkMiddleware` + `publishableKeyFromHost`)
- Clerk proxy at `/api/__clerk` (production only)
- Real-time price stream via SSE
- PostgreSQL via Drizzle ORM
