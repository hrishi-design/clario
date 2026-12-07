# Tech stack (fixed)

- Next.js 15 (App Router) + TypeScript (strict), React Server Components where sensible, Server Actions for mutations
- Tailwind CSS + shadcn/ui, lucide-react icons, light and dark theme
- Supabase: Postgres, Auth (Google OAuth + email magic link), Realtime, Row Level Security, Storage
- Drizzle ORM for schema and migrations (SQL migrations checked in under supabase/migrations)
- Zod for all input validation; TanStack Query for client data plus Supabase Realtime for live updates
- Background jobs: Inngest (local dev server plus cloud), for research, email sending and calendar sync
- AI: pluggable provider layer: AIProvider interface with adapters for Anthropic Claude, OpenAI, and a local OpenAI-compatible endpoint (Ollama/LM Studio), plus a MockProvider with canned outputs. Select with AI_PROVIDER env var.
- Web research: a SearchProvider interface (Tavily or Brave Search adapters plus a mock) and a website fetcher that extracts readable text (@mozilla/readability + jsdom)
- Google APIs: Gmail (send, read replies) and Calendar (list, create, update, RSVP) via OAuth scopes granted at Google sign-in
- Testing: Vitest (unit), Playwright (e2e), MSW for API mocks
- Tooling: pnpm, ESLint, Prettier, Husky + lint-staged, GitHub Actions CI, Docker + docker-compose (Next.js app + local Supabase)

# Project rules (follow in every milestone)

- Build in the milestones below, in order. At the end of each milestone: run typecheck, lint and tests, fix failures, update the README checklist, make a git commit feat(mX): …, then stop and summarise what was built and what I should check before continuing.
- TypeScript strict, no any. Validate every server input with Zod. Keep files small and feature-foldered: src/features/<feature>/{components,server,lib,schema.ts}.
- Every table is scoped by workspace_id with RLS policies. Never trust the client for workspace or role.
- Demo mode (DEMO_MODE=true or a per-workspace toggle): no real email is sent and no calendar is written. Sends go to an in-app "Outbox (demo)" view, and the AI can use MockProvider. The public demo runs in demo mode.
- Side effects are idempotent. Every outbound email goes through an outbox table with a unique dedupe_key. The sender job claims rows with SELECT … FOR UPDATE SKIP LOCKED, so an email can never be sent twice even if two tabs or workers run. System emails (reports, reminders) use a dedupe key like report:<workspace>:<yyyy-mm>.
- One realtime channel per table per workspace, shared through a React context. Never open a subscription per component.
- UX standards everywhere:
  - Every async button shows a spinner plus step text ("Sending…", "Drafting…", "Syncing…", "Saving…"), is disabled while running, and shows "Still working…" after 8 seconds.
  - The result appears in a notification card (success, warning or error, with an action button).
  - Route changes show a thin top progress bar and skeletons for loading lists.
  - No layout shift or flicker on realtime updates: patch the changed rows, never re-render whole pages.
  - Keyboard: Enter submits forms and single-field boxes. In textareas Enter adds a new line and Ctrl/Cmd+Enter saves. Esc closes dialogs. Enter never triggers destructive actions (send, delete, clock out); those need a click.
  - Destructive actions use a confirm dialog or a 10-second undo snackbar.
  - Accessible: labels, focus rings, aria-busy, keyboard navigable, colour contrast AA.
- Never put secrets in the client. .env.example lists every variable with a comment.
- Write tests alongside features: unit tests for pure logic (scoring, word counts, ramp schedule, ETA), e2e tests for the main flows.
