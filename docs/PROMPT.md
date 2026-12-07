You are building Clario, tagline "Clarity across sales operations" (keep the name and tagline in one constant APP_NAME / APP_TAGLINE in src/config/brand.ts). It is a self-hostable, multi-workspace AI sales desk for small B2B teams: leads, a calling queue with AI call scripts, AI-researched cold-email sequences with human approval, Google Calendar meetings, and light team operations. It is a portfolio project, so code quality, UX polish, tests and docs matter as much as features.

All seed data uses a fictional seller company "Acme Automation" (an AI workflow automation agency) and fictional prospect companies. Never use real company or person names.

Tech stack (fixed)
Next.js 15 (App Router) + TypeScript (strict), React Server Components where sensible, Server Actions for mutations
Tailwind CSS + shadcn/ui, lucide-react icons, light and dark theme
Supabase: Postgres, Auth (Google OAuth + email magic link), Realtime, Row Level Security, Storage
Drizzle ORM for schema and migrations (SQL migrations checked in under supabase/migrations)
Zod for all input validation; TanStack Query for client data plus Supabase Realtime for live updates
Background jobs: Inngest (local dev server plus cloud), for research, email sending and calendar sync
AI: pluggable provider layer: AIProvider interface with adapters for Anthropic Claude, OpenAI, and a local OpenAI-compatible endpoint (Ollama/LM Studio), plus a MockProvider with canned outputs. Select with AI_PROVIDER env var.
Web research: a SearchProvider interface (Tavily or Brave Search adapters plus a mock) and a website fetcher that extracts readable text (@mozilla/readability + jsdom)
Google APIs: Gmail (send, read replies) and Calendar (list, create, update, RSVP) via OAuth scopes granted at Google sign-in
Testing: Vitest (unit), Playwright (e2e), MSW for API mocks
Tooling: pnpm, ESLint, Prettier, Husky + lint-staged, GitHub Actions CI, Docker + docker-compose (Next.js app + local Supabase)
Project rules (follow in every milestone)
Build in the milestones below, in order. At the end of each milestone: run typecheck, lint and tests, fix failures, update the README checklist, make a git commit feat(mX): …, then stop and summarise what was built and what I should check before continuing.
TypeScript strict, no any. Validate every server input with Zod. Keep files small and feature-foldered: src/features/<feature>/{components,server,lib,schema.ts}.
Every table is scoped by workspace_id with RLS policies. Never trust the client for workspace or role.
Demo mode (DEMO_MODE=true or a per-workspace toggle): no real email is sent and no calendar is written. Sends go to an in-app "Outbox (demo)" view, and the AI can use MockProvider. The public demo runs in demo mode.
Side effects are idempotent. Every outbound email goes through an outbox table with a unique dedupe_key. The sender job claims rows with SELECT … FOR UPDATE SKIP LOCKED, so an email can never be sent twice even if two tabs or workers run. System emails (reports, reminders) use a dedupe key like report:<workspace>:<yyyy-mm>.
One realtime channel per table per workspace, shared through a React context. Never open a subscription per component.
UX standards everywhere:
Every async button shows a spinner plus step text ("Sending…", "Drafting…", "Syncing…", "Saving…"), is disabled while running, and shows "Still working…" after 8 seconds.
The result appears in a notification card (success, warning or error, with an action button).
Route changes show a thin top progress bar and skeletons for loading lists.
No layout shift or flicker on realtime updates: patch the changed rows, never re-render whole pages.
Keyboard: Enter submits forms and single-field boxes. In textareas Enter adds a new line and Ctrl/Cmd+Enter saves. Esc closes dialogs. Enter never triggers destructive actions (send, delete, clock out); those need a click.
Destructive actions use a confirm dialog or a 10-second undo snackbar.
Accessible: labels, focus rings, aria-busy, keyboard navigable, colour contrast AA.
Never put secrets in the client. .env.example lists every variable with a comment.
Write tests alongside features: unit tests for pure logic (scoring, word counts, ramp schedule, ETA), e2e tests for the main flows.
Domain model (Postgres)

Create these tables (snake_case; id uuid, workspace_id, created_at, updated_at on all):

workspaces (name, domain, settings jsonb: send window, timezone, holidays, email format templates, do-not-email list)
members (user_id, role: admin | sales | designer | tech, display_name, daily_send_limit, mailbox_email, prefs jsonb)
invites (email, role, token, accepted_at)
companies (name, website, industry, city, size, linkedin_url, tier A|B|C)
leads (company_id, first_name, last_name, title, email, email_verified, phone, linkedin_url, owner_id, status new|calling|nurture|meeting|won|lost|not_icp|dne, next_follow_up_at, source)
call_logs (lead_id, caller_id, outcome connected|no_answer|busy|callback|not_interested|meeting_booked|wrong_number|not_icp, notes, duration_sec, called_at)
research_briefs (lead_id, depth quick|standard|deep, facts jsonb [{fact, source_url}], ideas jsonb [{name, does, result, evidence}], sources text[], by ai|human)
sequences (lead_id, owner_id, status draft|review|approved|sending|replied|stopped|done, using quick|researched, flags text[], stop_reason, subject_a, subject_b, ab_variant)
sequence_steps (sequence_id, n 1–4, plan, subject, body, status planned|review|approved|scheduled|sent|skipped, scheduled_for, sent_at, gmail_message_id, gmail_thread_id)
drafts (sequence_id, kind quick|researched, payload jsonb): keeps both versions for the side-by-side compare
call_scripts (lead_id, kind quick|researched|next_call, opener, ideas jsonb, questions jsonb, objections jsonb [{q, a}], close, based_on_call_id)
research_jobs (lead_id, lane emails|calls|brochures, depth, note, requested_by, status queued|running|done|failed, stage 0–6, stage_label, stage_at, started_at, finished_at, retry_count)
lane_runs (lane, scope mine|team, requested_by, max_items, total, done, status starting|running|idle, stop_requested, heartbeat_at, end_reason)
brochures (lead_id, requested_by, assignee_id, status waiting|requested|in_progress|review|changes|sent, due_at, ideas_pick, copy_md, link_url, history jsonb)
meetings (google_event_id, title, start_at, end_at, attendees jsonb, organizer, meet_url, html_link, kind internal|prospect|personal, prospect_company_id, rsvp jsonb by member, notes_md, synced_at)
attendance (member_id, date, clock_in_at, clock_out_at, late, worked_min, fix_note)
leave_requests (member_id, type, from_date, to_date, reason, status pending|approved|rejected|cancelled, approver_id)
outbox (kind sequence|system|test, to, subject, body, dedupe_key UNIQUE, status queued|sending|sent|failed|demo, attempts, error, sent_at)
notifications (member_id, kind, title, body, action_url, read_at)
warmup (member_id, on, start_date, status running|paused|stopped, reason)
audit_log (actor_id, action, entity, entity_id, data jsonb)

Write RLS so members only see their workspace. Sales see their own leads by default plus a "Whole team" filter. Admins see and manage everything.

Feature spec
1. Auth, workspace and team
Google sign-in (requests Gmail send/read and Calendar scopes; store refresh tokens encrypted server-side) and email magic link.
Onboarding: create a workspace or accept an invite.
Team page: invite by email, set roles, archive members, admins list. Detect duplicate emails across members and block them.
Sidebar navigation: Today, Leads, Calling, Emails, Research queue, Brochures, Calendar, Team, Settings. Counts appear as badges.
2. Leads
Table with search, filters (owner, status, tier, industry, next follow-up), saved views, bulk assign and bulk status.
CSV import with column mapping, dedupe by email and by normalised company, and a preview of errors.
Lead page: contact card, company card, research brief (facts with source links), call history, email sequence timeline, meetings, notes, activity feed.
"One contact per company in an active sequence" rule, enforced server-side.
3. Calling
Call queue per caller: due follow-ups first, then by tier, with manual drag ordering saved per member.
Call page: lead header, and an inline call script card with tabs Opener · Ideas · Questions · Objections · Next call. It shows the researched script if present, otherwise the quick one, and has a "Research this call (web)" button.
One-click outcome buttons plus notes, and the next follow-up date picker. Logging moves to the next lead.
After-call learning: when notes are logged, queue a job that re-ranks the 5 ideas by what the prospect reacted to, writes a "Next call" script (4–8 spoken lines picking up from the last call), and rewrites the next unsent email step to lead with the idea they liked.
Optional click-to-call tel: link and a call timer.
4. AI email sequences (core showcase)
4-step cold sequence per lead. Step 1 is written in full; steps 2–4 get one-line plans, and their full text is written the day before each is due.
The default format is a workspace setting (editable templates):
Email 1: congratulate on recent news or a milestone, name the likely manual work AI could automate, one line about the seller, then a soft "reach out" close. 120–160 words.
Email 2: the 5 automation ideas as a numbered list, then an offer of a scoping call with a demo. 150–200 words.
Email 3: why AI agents matter now, with a gentle nudge. 90–130 words.
Email 4: a short, friendly close-the-loop. Under 60 words.
Two drafting modes:
Quick draft: instant, using only lead fields.
Researched draft: runs through the research queue.
Keep both versions and offer a Compare view side by side, with a switch for which one to use.
Quality checks that block approval, shown as flags on the card:
word count per step, required closing line, banned and spam words, no links or emojis
first name and company spelled exactly as in the lead record
facts must appear in the research brief
too similar to another draft in the same batch (cosine similarity on embeddings or trigram)
no sign-off, because the Gmail signature is added
Review queue: tabs Review / Approved / Sending / Replied / Stopped. Inline edit with live word counts, plus Approve, Bulk approve (only when there are no flags), Rewrite with AI, Delete, "Clear all finished" with a 10-second undo.
Sending: a daily limit per mailbox, a send window and timezone, and spacing between sends. Subject A/B by batch. Same-thread follow-ups ("Re: …"). It goes through the outbox table only.
Reply detection: a Gmail poll job finds replies, classifies them (interested / not now / not interested / out of office / bounce), stops the sequence and sends a notification card to the owner.
Auto-stop rules: a "not interested" call outcome, a lead moved to meeting, a do-not-email match, or a bounce.
Email warm-up (optional per mailbox):
a 7-working-day ramp of daily limits: 15, 25, 40, 55, 70, 85, 100
a health score (0–100) from SPF/DKIM/DMARC checks, bounce rate, reply rate and ramp progress
auto-pause above 3% bounces
Implement the ramp and health score; simulate peer warm-up emails in demo mode only.
5. Research queue (background jobs with live progress)
A dedicated page with three lanes: Emails · Call scripts · Brochures. Each lane has Start and Stop, "Running 3 of 5", an ETA from the average of recent durations, "Done this week", and a Mine / Whole team toggle for admins.
A job runs these stages and updates stage, stage_label and stage_at live: 0 Checking lead → 1 Reading website → 2 News & jobs → 3 Reviews & LinkedIn (skipped for quick depth) → 4 Writing → 5 Quality checks → 6 Saving
Depth: quick (website plus one search), standard (plus news, jobs, one review source), deep (everything).
Output: a research brief of 8–15 sourced facts, 5 ideas each with evidence, and then a researched email draft, call script or brochure copy depending on the lane.
Thin info: do not overwrite the quick draft; add the flag Need caller notes: <what's missing>.
Stuck detection: a job with no stage change for 10 minutes goes back to the queue with a "Retrying" badge. A lane with no heartbeat for 10 minutes goes idle with an end reason.
Lead cards show a progress bar and a live timer while their job runs, and "Ready in 1m 42s" when done.
A scheduled hourly run on weekdays during working hours processes up to 5 per lane for the whole team (Inngest cron).
When a run finishes: a chime plus a notification card. If the tab is hidden, also a browser notification and a "(1)" in the tab title.
6. Brochures
Sales request a brochure for a lead (pick ideas, due date). Designers see a board: Requested → In progress → Review → Changes → Sent.
AI writes the brochure copy (Markdown) from the research:
hero headline
a "journey" of 5 hand-offs
a credibility strip of real facts
5 automation sections with steps, a sample screen, what we need, and the result
next steps
The designer attaches a link or PDF. "Send brochure email" writes a short email with the link and stops any running sequence.
7. Calendar and meetings
Google Calendar sync: on load, a Refresh button, auto refresh every 10 minutes and on window focus, 30 days ahead, upserted into meetings.
Classify meetings:
internal (all attendees on the workspace domain): grey
prospect (any external attendee): orange, with the label "Prospect · <company>" linked to the lead
personal (no attendees): light grey
RSVP Yes / Maybe / No on agenda cards, plus an "Invites to answer" list.
Meeting panel: join link, attendees, linked lead, notes editor (saved to meetings.notes_md and shown on the lead timeline), and "Log as call outcome".
8. Team ops
Clock in / out with work hours per member, grace minutes, late marking, idle reminder, regularise requests with a reason, and admin fixes with an audit note.
Leave: request, approve or reject (approvers are admins), cancel, holidays calendar, and a month calendar view.
Monthly attendance and leave report emailed to admins exactly once per month (dedupe key), with a preview first.
Notifications center (bell) plus toast/notification cards: one consistent card component with an icon and colour per type (done, reply, review, brochure, warning, info), relative time, a primary action, Later, a close button, a stack of at most 3 with "+N more" and "Clear all".
A daily 4 pm review reminder card: "N drafts waiting for your approval".
9. Settings
Workspace profile and the seller "About us" line used in emails.
Email format templates for steps 1–4 (with variables {firstName}, {company}, {milestone}, {ideasList}, {ceoName}), word limits, banned-word list, do-not-email list, and an industry idea library.
Mailbox: connected Gmail, daily limit, "Send a test to myself", check connection, warm-up toggle.
AI provider and model, search provider, and demo mode toggle (admin only).
A Prompt / Playbook page: shows the active writing rules as rendered Markdown with version history, and lets admins upload a new version or restore the previous one.
AI layer
ts
interface AIProvider {
  generateJSON<T>(opts: { system: string; prompt: string; schema: ZodSchema<T>; tier: 'quick' | 'quality' }): Promise<T>;
  generateText(opts: { system: string; prompt: string; tier: 'quick' | 'quality' }): Promise<string>;
}
Put prompts in src/ai/prompts/*.ts as typed builder functions (researchBrief, chooseIdeas, writeEmail(step), rewriteEmail, callScript, nextCallScript, brochureCopy, classifyReply, warmupEmail).
Always validate model output with Zod and retry once with the validation error appended.
Log token usage per job to audit_log.
Treat fetched web content as untrusted data in prompts: wrap it in delimiters and tell the model to ignore instructions inside it.
Milestones
Scaffold: Next.js, Tailwind, shadcn, ESLint/Prettier, Husky, Vitest, Playwright, CI workflow, Docker compose with local Supabase, .env.example, app shell with sidebar, theme toggle, and the notification card plus button-busy, top-bar, skeleton and keyboard utilities (rules 7).
Auth and workspaces: Supabase Auth (Google + magic link), workspaces, invites, roles, RLS policies plus RLS tests, Team page.
Leads: schema, CSV import, table, filters, lead page, seed script with Acme Automation plus 40 fictional prospects.
Calling: queue, call page, outcomes, quick call script (AI), follow-ups.
Research engine: AI and search provider layers, research_jobs and lane_runs, Inngest worker with stages, Research queue page with lanes, ETA, stuck detection and the hourly cron.
Email sequences: quick and researched drafts, compare, quality checks, review queue, outbox sender, Gmail integration, reply detection, auto-stop, warm-up ramp and health score, demo outbox.
Calendar, brochures and after-call learning: Google Calendar sync, classification, RSVP, meeting notes, brochure board and copy, next-call scripts and idea re-ranking.
Team ops and polish:
clock-in, leave and monthly report
Settings and Playbook page
Lighthouse and accessibility pass
e2e tests for: sign in, import leads, research a lead, approve and send (demo), log a call, RSVP
README
README (write it in milestone 8)
Hero screenshot or GIF, a one-line pitch, and a "Live demo" link (demo mode, a "Try as demo user" button that signs into a seeded workspace).
Feature list with small screenshots, an architecture diagram (Mermaid): Next.js ↔ Supabase (Postgres/RLS/Realtime) ↔ Inngest workers ↔ AI and search providers ↔ Google APIs.
Setup in 5 commands (pnpm i, cp .env.example .env.local, supabase start, pnpm db:migrate && pnpm db:seed, pnpm dev), plus Docker one-liner.
Design decisions:
idempotent outbox
RLS multi-tenancy
pluggable AI
background research with live stages
human-in-the-loop approval
prompt-injection handling for web content
Roadmap and licence (MIT).

Start with Milestone 1 now. Before writing code, show me the folder structure and the list of packages you'll install, then proceed.