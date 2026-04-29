# SPD Claude Course — Requirements

**Project:** SPD Claude Course
**Generated:** 2026-04-27
**Total v1 requirements:** 38

These are the v1 requirements derived from PROJECT.md. They will be refined and assigned to phases during `/gsd-discuss-phase 01`. This is a starting point, not a frozen contract.

---

## Product (PROD-*)

- **PROD-01** Landing page communicates the hero promise (design / beautiful reports & decks) above the fold with a screenshot-quality demo
- **PROD-02** Landing page has dual framing: SPD pro framing AND educator/consultant framing, switchable via a tab or single page section
- **PROD-03** Landing page has a 3-min screen recording of Terry's real morning brief above the fold as a sales hook (no platform feature — just the recording)
- **PROD-04** A pricing card showing single one-time price of **$499** (locked 2026-04-29) with "What you get" bullets
- **PROD-05** A "Where this goes" section that previews the consult upsell at the bottom of the marketing page

## Auth & Access (AUTH-*)

- **AUTH-01** Visitor can sign up with email + password and verify email
- **AUTH-02** Returning user can log in and stay logged in across browser sessions
- **AUTH-03** User can request a password reset and complete it via emailed link
- **AUTH-04** Unauthenticated user navigating to a gated lesson is redirected to login (not pricing) if they have access; to pricing if they don't
- **AUTH-05** Roles: `student` (paid access) and `admin` (Terry only). No instructor/educator role in v1.
- **AUTH-06** Course access is gated by Stripe webhook — paid users get `student` role, unpaid get nothing

## Payment (PAY-*)

- **PAY-01** User can purchase the course through Stripe Checkout (hosted)
- **PAY-02** Successful payment grants lifetime access via Supabase row + JWT claim
- **PAY-03** Failed/canceled payment redirects to a recovery page with retry CTA
- **PAY-04** Refund flow is manual via Terry; no in-app refund UI in v1

## Content & Lessons (CONTENT-*)

- **CONTENT-01** All 6 modules + close exist as MDX files with frontmatter (title, slug, order, duration, video URL)
- **CONTENT-02** Each module has 2–4 lessons; each lesson is one MDX file
- **CONTENT-03** Lessons support `<Callout>`, `<KeyPoint>`, `<LessonImage>`, `<CodeBlock>` MDX components from the template
- **CONTENT-04** Lessons can embed video (Vimeo or self-hosted on Vercel — TBD in phase 05)
- **CONTENT-05** Each lesson has downloadable assets (prompts, sample data, templates) where relevant
- **CONTENT-06** All lesson examples use de-identified or fabricated SPD data — no PHI

## Lesson Player & Progress (PLAYER-*)

- **PLAYER-01** A logged-in paid student sees a course dashboard with module list and per-module completion %
- **PLAYER-02** Student can resume from the last incomplete lesson via a "Resume" button on the dashboard
- **PLAYER-03** Lesson page has previous/next navigation and "Mark complete" action
- **PLAYER-04** Sidebar collapses on mobile and shows the current module + lesson
- **PLAYER-05** Completion is persisted server-side (Supabase) and reflected immediately in the dashboard

## Assessment / Quizzes (QUIZ-*)

- **QUIZ-01** Each module has an end-of-module quiz (3–5 questions) with multiple choice
- **QUIZ-02** Quiz scoring is server-side; pass/fail state persists per attempt
- **QUIZ-03** Passing the module quiz is required to "complete" a module
- **QUIZ-04** Failed quiz allows retry without cooldown (this is education, not certification)
- **QUIZ-05** No PHI in quiz scenarios; all examples are fabricated SPD situations

## Consult Funnel (FUNNEL-*)

- **FUNNEL-01** Module 7 ("Where this goes") has a prominent "Book a consult" CTA
- **FUNNEL-02** Booking integrates with Calendar (existing MCP) — no custom calendar build
- **FUNNEL-03** Each module page footer has a soft "Want this built for your department?" link to the consult page

## Email (EMAIL-*)

- **EMAIL-01** Welcome email on purchase (Resend + React Email)
- **EMAIL-02** Password reset email
- **EMAIL-03** Receipt is handled by Stripe (not custom-built)
- **EMAIL-04** No drip / lifecycle sequences in v1

## Admin (ADMIN-*)

- **ADMIN-01** Terry can view total purchases, completions per module, and consult-CTA clicks
- **ADMIN-02** Terry can grant access manually to a user (comp / refund recovery / beta cohort)

## Out of Scope (explicit non-requirements)

- Multi-user / team licenses
- Cohort-based features (live calls, community, leaderboards)
- White-label / multi-tenant
- Mobile native app
- AI assistant inside the course
- Drip email sequences
- Free tier / freemium
- Affiliate / referral program
- Course marketplace presence (Udemy, Skool, Teachable)
- Hosting student data, scheduled jobs, per-student automation (the platform teaches; it does not host)
