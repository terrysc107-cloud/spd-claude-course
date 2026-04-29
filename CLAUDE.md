# SPD Claude Course — Project Instructions

## Project Summary

SPD Claude Course is a **paid micro-course platform** that teaches Sterile Processing Department (SPD) professionals how to use Claude and Claude Code to accelerate the most painful parts of their job. Built by cloning the existing `claude-code-platform` template (engine behind [claudecodeclass.com](https://claudecodeclass.com)) and re-skinning it for the SPD niche.

The course is a **gateway product** — primary monetization is personal AI-development consulting; course revenue is secondary.

**Core loop:** Visitor lands → sees design demo → buys ($499) → completes 6 modules → books a consult.

## Strategic Positioning

- **Hero promise:** "Turn Claude Code into your SPD assistant — beautiful reports, brand-compliant decks, AAMI/ANSI-aligned policies, and your own Monday-morning trend brief."
- **Lead use case:** module 6 (Claude design / beautiful reports & decks)
- **Primary buyer persona (locked 2026-04-29):** Maria — SPD educator at a 400-bed health system. Runs in-services, owns slide decks for Monday huddles and quarterly committees. Buys at $499 to stop dreading slide-making.
- **Dual framing (locked 2026-04-29):** retain both SPD-pro and educator/consultant framings on the landing page — same content, two callouts.
- **Price (locked 2026-04-29):** $499 one-time, lifetime access. Filters for qualified consult leads over impulse volume.
- **Differentiator:** Terry uniquely owns this niche (Director of SPD at Virtua + ATS sterile processing education company)

## Module List (locked)

1. Setup + first prompt
2. Monthly QA reports
3. Policy & SOP drafting from AAMI/ANSI
4. Competency assessments
5. Data trending + daily/weekly brief (modeled on Terry's morning brief)
6. **Claude design — beautiful reports & decks** ← LEAD
7. Where this goes → consult CTA

## Critical Rules

### 1. Platform teaches, platform does not host

Students build workflows on **their own machines** with **their own data**. The course platform itself does NOT:
- ingest student data
- run scheduled jobs for students
- handle PHI in any form
- host per-student automation

Demos of Terry's workflows go on the landing page (e.g., a screen recording of his real morning brief) — no platform-level features for it.

### 2. No PHI ever

All teaching examples use de-identified or fabricated SPD data. Module 1 explicitly teaches HIPAA-safe Claude Code usage.

### 3. One hero promise, multiple taught use cases

"One outcome" = one marketing promise that sells the course. The course teaches several skills under it. Do NOT bloat into adjacent products (n8n deep-dive, full agent building, multi-user SaaS).

### 4. Gateway to consult, not a Coursera competitor

Every module ends with "what this looks like at department scale" → consult CTA.

## Tech Stack

Defaults from `~/Desktop/north-star-os/playbook/stack.md`. The platform template at `~/Desktop/untitled folder/claude-code-platform/` already uses:

- **Framework:** Next.js 16 App Router (template default; playbook default is Next 15 — see Phase 03 for the locked decision)
- **Database + Auth:** Supabase Postgres + RLS + `@supabase/ssr` — NOT `@supabase/auth-helpers-nextjs`
- **Payments:** Stripe Checkout (one-time payment, webhook-gated access)
- **Content:** MDX + `next-mdx-remote/rsc`, `gray-matter` for frontmatter
- **UI:** Tailwind CSS v4 (`@theme` brand colors) + custom MDX components
- **Hosting:** Vercel
- **Email:** Resend + React Email (transactional only)

## Architecture Patterns

### Route Groups
```
src/app/
  (marketing)/     # landing page, pricing, consult page
  (auth)/          # login, signup, password reset
  (course)/        # gated lessons, dashboard, quizzes
  (admin)/         # Terry-only admin views
```

### Data Access Layer
All Supabase queries flow through `src/lib/dal/`. Never call Supabase directly from components or pages.

### Supabase Client Files (3 separate)
- `src/lib/supabase/server.ts` — Server Components, Route Handlers
- `src/lib/supabase/client.ts` — Client Components
- `src/lib/supabase/middleware.ts` — middleware session refresh

### Server Actions
All mutations go through Server Actions. Route Handlers only for OAuth callback and Stripe webhook.

## Critical Security Rules (from north-star anti-patterns)

1. **NEVER use `getSession()` server-side** for authorization — use `getUser()` (verifies token with Supabase Auth servers)
2. **Roles in JWT claims** via Supabase Custom Access Token Hook. RLS policies read `(select auth.jwt()->>'app_role')` — `(select ...)` wrapper is required for performance
3. **Middleware only refreshes sessions and redirects unauthenticated.** Role enforcement happens in route group layouts + DAL
4. **Every table needs a SELECT policy** before UPDATE/DELETE will work. Missing SELECT = silent mutation failures
5. **`@supabase/auth-helpers-nextjs` is deprecated** — do not install or import it

## GSD Workflow

This project uses GSD (Get Shit Done). Planning artifacts in `.planning/`.

### Key Files
- `.planning/PROJECT.md` — locked decisions and product context
- `.planning/REQUIREMENTS.md` — 38 v1 requirements
- `.planning/ROADMAP.md` — 11-phase plan (masterbuilder model; v1 ships after phase 08)
- `.planning/STATE.md` — current phase status

### Phase Model: Masterbuilder

Phases sourced from `~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/phases/`:

01 Product Clarity → 02 Core User Flow → 03 Frontend Foundation → 04 Core Experience → 05 Content & Resource System → 06 Assessment & Feedback → 07 Offer & Monetization → 08 Backend & Data Reality → [v1 ships] → 09 Intelligence → 10 Hardening → 11 Launch Readiness

### Workflow Commands
```
/gsd-discuss-phase 01     # gather context before planning
/gsd-plan-phase 01        # create PLAN.md files
/gsd-execute-phase 01     # execute plans
/gsd-verify-work 01       # verify deliverables
```

### Current Status
- [x] Phase 01: Product Clarity — locked 2026-04-29
- [ ] Phase 02: Core User Flow Clarity — **NEXT**
- [ ] Phases 03–08: not started
- [ ] Phases 09–11: deferred (post-launch)

## What NOT to Build

- No team licenses / multi-user accounts
- No cohort / community / live calls
- No drip email sequences (welcome + reset only)
- No mobile native app
- No AI assistant inside the course platform
- No free tier / freemium
- No affiliate / referral program
- No course marketplace listings (Udemy, Skool, Teachable)
- No platform-level data ingestion or scheduled jobs (the platform teaches, it does not host)
- No PHI handling — ever

## Sister / Reference Projects

- **SPD Ready** — `~/Desktop/untitled folder/spd internship os/` — readiness-to-placement engine. Different product, shared SPD audience.
- **Claude Code Platform** — `~/Desktop/untitled folder/claude-code-platform/` — the source template. Generic reusable course SaaS.
- **North Star OS** — `~/Desktop/north-star-os/` — Terry's personal operator OS, build playbook, and patterns.
- **Masterbuilder** — `~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/` — phase model and agent roster.
