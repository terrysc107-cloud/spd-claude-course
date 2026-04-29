# SPD Claude Course

## What This Is

SPD Claude Course is a paid micro-course platform that teaches Sterile Processing Department (SPD) professionals how to use Claude and Claude Code to dramatically accelerate the most painful parts of their job — building beautiful committee reports and presentations, drafting policies and SOPs from AAMI/ANSI sources, generating role-specific competency assessments, surfacing data trends with daily/weekly briefs, and assembling work aids. Built by cloning the existing `claude-code-platform` template (the engine behind [claudecodeclass.com](https://claudecodeclass.com)) and re-skinning it for the SPD niche.

It is **separate from**:
- **SPD Ready** (`~/Desktop/untitled folder/spd internship os/`) — readiness-to-placement engine for SPD students and hospitals
- **SPD Cert Prep** — exam prep
- **ATS** (Aseptic Technical Solutions) — Terry's sterile processing education company; potential distribution channel

## Core Value

A working SPD professional pays once, and within a single afternoon they own a Claude-powered workflow that turns a 4-hour committee deck or QA report into a 20-minute task — and they leave the course knowing exactly what to ask for if they want a custom AI workflow built for their department.

## Strategic Positioning

The course is a **gateway product**, not the primary revenue line. Course revenue is welcome; the real monetization is **personal AI-development consulting** for SPD departments and educators. Students who finish a module and want it done at department scale become qualified consult leads.

Same content, two framings on the landing page (**dual-framing locked 2026-04-29**):
- **For SPD pros** — "Save 5+ hours a week. Stop dreading the next committee deck."
- **For SPD educators / consultants** — "Add agentic AI to your service line."

## Primary Buyer Persona (locked 2026-04-29)

**Maria — SPD educator at a 400-bed health system.**

- Runs in-services, competency check-offs, and onboarding for ~60 CRCST/CIS staff across two campuses.
- Has institutional access to a small education budget (~$30–80k/year) but no developer resources.
- Spends Sunday nights making slides for Monday huddles and quarterly committee decks.
- Buys at $499 to stop dreading slide-making; her primary felt pain is the *time and ugliness* of weekly/monthly deliverables.
- Strongest persona-to-hero-promise fit: the design lead use case (module 6) is exactly her Sunday-night problem.

**Secondary persona (case-study / email list, not the v1 buyer headline):** James, SPD manager at a 250-bed community hospital — owns monthly QA reports and AAMI policy updates.

**Conversion persona (consult target, not the buyer headline):** Dana, SPD director / aspiring independent consultant — buys the course as a stepping stone to a consult engagement.

## Hero Promise (locked 2026-04-27)

> "Turn Claude Code into your SPD assistant — beautiful reports, brand-compliant decks, AAMI/ANSI-aligned policies, and your own Monday-morning trend brief."

Lead use case for marketing: **module 6 (Claude design / beautiful reports & decks)**. Reasoning: reports and decks are a universal SPD pain — every role makes them. The before/after is screenshot-able and immediately desired.

## Locked v1 Module List

1. **Setup + first prompt** — install Claude Code, run a first agent, dispel the "this is for developers" fear
2. **Monthly QA reports** — Claude Code reads last month's data and produces the report in your facility's format
3. **Policy & SOP drafting from AAMI/ANSI** — first-draft policy from a standard reference
4. **Competency assessments** — generate role-specific competencies on demand
5. **Data trending + daily/weekly brief** — students build their own version of Terry's morning brief
6. **Claude design — beautiful reports & decks** ← LEAD use case
7. **Where this goes → consult CTA + v2 teaser** (n8n, custom agents, dept-wide automation)

## Critical Constraints (locked 2026-04-27)

- **The platform teaches, the platform does not host.** Students build workflows on their *own machines* with *their own data*. The course platform itself does NOT do data ingestion, scheduled jobs, per-student automation, or PHI handling. Demos of Terry's own workflows go on the landing page (e.g., a 3-min screen recording of his real morning brief).
- **One hero promise, several taught use cases.** "One outcome" = one marketing promise that sells the course; the course teaches multiple skills under it. Do NOT bloat into adjacent products.
- **No PHI ever.** All teaching examples use de-identified or fabricated data. The course explicitly teaches HIPAA-safe Claude Code usage.
- **Gateway-to-consult, not a Coursera competitor.** Every module ends with "what this looks like at department scale" → consult CTA.

## Pricing (locked 2026-04-29)

**$499 one-time, lifetime access.**

Rationale:
- Course is a *gateway* to AI consulting — qualified leads matter more than course volume. Higher price filters for serious, deliberate buyers more likely to convert to a $5k–25k consult engagement.
- $499 signals professional tooling, not a content-skimmer course — keeps the room with Maria's institutional-budget mindset rather than a $49 impulse-purchase audience.
- Out-of-pocket-affordable for the secondary persona (James) without budget approval, while still inside Maria's discretionary education spend.
- Lower support burden than a high-volume low-priced course — fewer "is this for me?" tickets, fewer refund requests.
- Easier to lower than to raise: if beta cohort feedback shows the price is choking conversion without lifting consult quality, drop to $399. Locking high preserves optionality.

## Stack

Defaults from `north-star-os/playbook/stack.md`. The platform template at `~/Desktop/untitled folder/claude-code-platform/` already uses:

- Next.js 16 App Router (template is on 16; Terry's playbook default is 15 — see decision in phase 03)
- Supabase (`@supabase/ssr` — NOT `@supabase/auth-helpers-nextjs`)
- Stripe Checkout (one-time payment, webhook-gated access)
- MDX + `next-mdx-remote/rsc` for lessons
- Tailwind CSS v4 + `@theme` brand colors
- Vercel hosting

## Out of Scope (v1)

- n8n deep-dive — taught at high level only; full automation course is v2
- Multi-user / team licenses — single-seat only in v1
- Native mobile app — web responsive only
- Drip email sequences / lifecycle automation — defer to phase 09
- Recommendation engine / personalization — defer to phase 09
- Cohort-based features (live calls, community) — defer indefinitely
- White-label for other niches — the platform template already does that; this repo is the SPD instance only

## Anti-Patterns Enforced

From `north-star-os/playbook/anti-patterns.md`:
- ❌ `@supabase/auth-helpers-nextjs` (deprecated)
- ❌ `getSession()` server-side for authorization
- ❌ Direct Supabase calls from components/pages — must go through `src/lib/dal/`
- ❌ Tables without SELECT policies — UPDATE/DELETE silently fail
- ❌ Comments that explain WHAT — only WHY when non-obvious
- ❌ Premature abstraction — ship three similar lines before extracting

Specific to this product:
- ❌ Building course infrastructure to do students' work for them (per "platform teaches, doesn't host" rule)
- ❌ Bundled pricing tiers in v1 (single price, single product)
- ❌ Free trial in v1 (sample lesson on landing page is enough)

## Source Materials

- Platform template: `~/Desktop/untitled folder/claude-code-platform/` (clone & re-skin in phase 03)
- Live reference: [claudecodeclass.com](https://claudecodeclass.com)
- Build-system: `~/Desktop/north-star-os/` (playbook, decisions, patterns)
- Phase model: `~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/phases/`
- Terry's morning brief (case study for module 5): `~/Desktop/MORNING_BRIEF_QUICK_START.md`
- Sister project for cross-reference: `~/Desktop/untitled folder/spd internship os/` (SPD Ready)
