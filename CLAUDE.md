# CLAUDE.md

Guidance for Claude Code in this repo. Read first every session.

## Project

SolveSphere AI: Photomath-style math solver + personal finance suite. Also keeps the original portfolio site at `index.html` (Kartik Joshi, finance & AI). Full detail in `README.md`.

- Monorepo: Turborepo + npm workspaces
- `apps/web`: Next.js 14 App Router
- `apps/mobile`: Expo SDK 52
- `packages/api`: tRPC routers, Prisma, AI/OCR services
- `packages/shared`: types, validators, financial utils, Vitest tests
- Stack: Supabase Postgres, Prisma, Anthropic Claude, Mathpix OCR, Stripe, Plaid

## Commands

- Install: `npm install`
- Dev all: `npm run dev`
- Web only: `cd apps/web && npm run dev` (http://localhost:3000)
- Tests: `npm run test`; shared only: `cd packages/shared && npx vitest run --coverage`
- Type check: `npm run type-check`
- DB: `npm run db:generate`, `npm run db:push`, `npm run db:studio`

## Working rules

- Commit and push only when asked. Never open a PR unless asked.
- Work on the branch set by the session. Do not push to other branches.
- Never commit `.env`, keys or tokens. `.env.example` holds names only.
- API keys stay server-side. Never put them in client bundles.
- Run the relevant tests or type check after code changes and report the real output.
- Keep changes small and scoped to the request. No drive-by refactors.
- Prefer editing existing files over creating new ones.

## Security and data

- Plaid tokens are AES-256 encrypted. Keep it that way.
- Supabase RLS covers all tables. New tables need RLS.
- Free-tier limits are enforced server-side. Do not move them to the client.
- Treat user financial data as private. Do not log it or send it to outside services.

## Style

- TypeScript strict. Prettier config in `prettier.config.js`.
- Follow the existing module layout before adding new patterns.
