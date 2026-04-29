# SPD Claude Course — Roadmap

**Project:** SPD Claude Course
**Generated:** 2026-04-27
**Total phases:** 11 (v1 ships after phase 08; phases 09–11 are post-launch)
**Phase model:** Masterbuilder (`~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/phases/`)
**Total requirements:** 38

---

## Phases (v1 ships after phase 08)

- [x] **Phase 01: Product Clarity** — Hero promise, buyer persona, lead use case, pricing — confirm everything in PROJECT.md is right before we build it *(locked 2026-04-29)*
- [ ] **Phase 02: Core User Flow Clarity** — Map the visitor → buyer → student → consult-lead journey end-to-end
- [ ] **Phase 03: Frontend Foundation** — Clone `claude-code-platform/` template into this repo, swap branding, set up SPD design system
- [ ] **Phase 04: Core Experience Completion** — Lesson player, dashboard, resume button, mark-complete, mobile sidebar
- [ ] **Phase 05: Content & Resource System** — All 6 modules + close authored as MDX, video pipeline decided, downloadable assets
- [ ] **Phase 06: Assessment & Feedback** — End-of-module quizzes, scoring, pass/fail state, completion gating
- [ ] **Phase 07: Offer & Monetization** — Stripe Checkout, webhook gating, pricing page, consult CTA wiring
- [ ] **Phase 08: Backend & Data Reality** — Supabase + RLS for progress, payment access, admin views
- [ ] **Phase 09: Intelligence & Personalization** — *(post-launch)* Drip emails, recommendations — defer unless beta demands it
- [ ] **Phase 10: Production Hardening** — *(post-launch)* Performance, error monitoring, accessibility audit
- [ ] **Phase 11: Launch Readiness** — *(post-launch)* Beta cohort, sales-page polish, launch sequence

---

## Phase Details

### Phase 01: Product Clarity
**Lead/Support:** Product Architect, Scout, Chief Builder (masterbuilder roles)
**Goal:** The hero promise, primary buyer persona, lead use case, and pricing are confirmed (or revised) before any frontend work begins. PROJECT.md reflects locked decisions.
**Depends on:** —
**Requirements:** PROD-01, PROD-02, PROD-04, FUNNEL-01
**Success criteria:**
1. Hero promise can be stated in one sentence and Terry confirms it makes him excited.
2. Primary buyer persona is named with a real example ("a SPD educator at a 400-bed system who runs in-services and wants to stop spending Sunday nights making slides").
3. Lead use case is locked (currently: design / beautiful reports & decks).
4. Price point is locked within the $299–499 range with rationale.
5. The dual framing (SPD pro vs consultant) is approved or collapsed to one.
**Plans:** TBD
**UI hint:** no (strategy phase)

---

### Phase 02: Core User Flow Clarity
**Lead/Support:** Flow Architect, Scout
**Goal:** The full visitor → buyer → student → completion → consult-lead journey is mapped screen by screen with every CTA, redirect, and decision point.
**Depends on:** Phase 01
**Requirements:** AUTH-04, PAY-03, PLAYER-01, PLAYER-02, FUNNEL-01, FUNNEL-03
**Success criteria:**
1. A flow diagram exists for the marketing → purchase path and the post-purchase student path.
2. Every CTA on every page is named and points to a known destination.
3. Edge cases are mapped: payment failure, lost session, refund request, comp access.
4. The consult CTA is reachable from at least 3 places without being obnoxious.
**Plans:** TBD
**UI hint:** no (flow architecture, not visual design)

---

### Phase 03: Frontend Foundation
**Lead/Support:** Frontend Builder, Design Auditor, Systems Architect
**Goal:** The `claude-code-platform/` template is cloned into this repo, re-skinned with SPD branding, and ready to receive lesson content. The first marketing page renders with placeholder copy.
**Depends on:** Phase 01, Phase 02
**Requirements:** PROD-01, PROD-02, PROD-03, PROD-04, PROD-05
**Success criteria:**
1. `pnpm dev` runs the SPD course app locally with no errors.
2. The marketing page reflects SPD branding (color palette, typography, logo placeholder if final logo not ready).
3. Auth pages (login, signup, password reset) work end-to-end against a fresh Supabase project.
4. The lesson layout renders with placeholder MDX content.
5. Stack deviation decision documented: template is on Next.js 16; either we accept the deviation or downgrade to playbook default of Next 15 — locked decision either way.
**Plans:** TBD
**UI hint:** YES — UI-SPEC required

---

### Phase 04: Core Experience Completion
**Lead/Support:** Frontend Builder, Design Auditor
**Goal:** A logged-in user can land on the dashboard, navigate to a lesson, mark it complete, see progress reflected, and resume across sessions.
**Depends on:** Phase 03
**Requirements:** PLAYER-01, PLAYER-02, PLAYER-03, PLAYER-04, PLAYER-05
**Success criteria:**
1. Dashboard shows all 6 modules with completion %.
2. Resume button takes user to last incomplete lesson.
3. Mark-complete updates state immediately and persists across reload.
4. Sidebar collapses cleanly on mobile.
5. Lesson navigation (prev/next) works at module boundaries.
**Plans:** TBD
**UI hint:** YES — UI-SPEC required

---

### Phase 05: Content & Resource System
**Lead/Support:** Content Systems Builder
**Goal:** All 6 module + close lessons are authored as MDX with video, callouts, downloadable assets. No filler — every lesson produces a tangible artifact the student can use.
**Depends on:** Phase 03 (rendering pipeline must work first)
**Requirements:** CONTENT-01, CONTENT-02, CONTENT-03, CONTENT-04, CONTENT-05, CONTENT-06
**Success criteria:**
1. Every lesson MDX file exists with proper frontmatter, prose, and at least one tangible artifact (prompt, template, sample script).
2. Video hosting decision is locked (Vimeo vs Vercel-hosted) with cost/latency trade-offs documented.
3. Module 5 (data trending + brief) includes Terry's actual morning brief workflow as the worked example.
4. Module 6 (design) includes a real before/after .pptx pair.
5. Every example uses de-identified or fabricated data — zero PHI.
**Plans:** TBD
**UI hint:** PARTIAL — content presentation only

---

### Phase 06: Assessment & Feedback
**Lead/Support:** Assessment Builder
**Goal:** Each module has a 3–5 question end-of-module quiz; passing gates module completion; quizzes are useful (test understanding, not trivia).
**Depends on:** Phase 05
**Requirements:** QUIZ-01, QUIZ-02, QUIZ-03, QUIZ-04, QUIZ-05
**Success criteria:**
1. All 6 modules have quizzes authored and tested.
2. Quizzes test the *concept the lesson taught*, not surface trivia.
3. Pass state is persisted and gates the module completion badge.
4. Retry has no cooldown.
5. Feedback to user on wrong answers explains *why*, not just "incorrect".
**Plans:** TBD
**UI hint:** YES — UI-SPEC required for quiz UX

---

### Phase 07: Offer & Monetization
**Lead/Support:** Offer Strategist, Frontend Builder
**Goal:** Stripe Checkout wired to webhook-gated access. Pricing page sells. Consult CTA reachable. Refund/comp paths work.
**Depends on:** Phase 04
**Requirements:** PAY-01, PAY-02, PAY-03, PAY-04, FUNNEL-01, FUNNEL-02, FUNNEL-03, ADMIN-02, EMAIL-01
**Success criteria:**
1. End-to-end Stripe purchase flow works in test mode and grants lifetime access via webhook.
2. Pricing page communicates value with the locked hero promise + module list.
3. Consult CTA is wired to the Calendar booking integration.
4. Failed payment lands on a recovery page with retry.
5. Admin can manually grant access.
**Plans:** TBD
**UI hint:** YES — UI-SPEC required for pricing + checkout success/failure

---

### Phase 08: Backend & Data Reality
**Lead/Support:** Backend Builder, Systems Architect
**Goal:** Real Supabase + RLS. Real auth roles. Real payment-gated access. No mocked data anywhere.
**Depends on:** Phase 07
**Requirements:** AUTH-01, AUTH-02, AUTH-03, AUTH-05, AUTH-06, ADMIN-01, ADMIN-02, EMAIL-01, EMAIL-02
**Success criteria:**
1. RLS policies cover all tables with both SELECT and mutation policies.
2. Stripe webhook idempotently grants access (replays don't double-grant).
3. Admin views show real metrics from real DB queries.
4. No `getSession()` server-side; all authorization uses `getUser()`.
5. All Supabase queries flow through `src/lib/dal/` — no direct calls from components or pages.
**Plans:** TBD
**UI hint:** no (data layer)

---

### Phase 09: Intelligence & Personalization *(post-launch — defer)*
**Goal:** Lifecycle emails, gentle re-engagement, light recommendations. Defer unless beta cohort feedback demands it.
**Depends on:** beta launch
**Requirements:** *(none — would generate new requirements)*
**Plans:** TBD

---

### Phase 10: Production Hardening *(post-launch — defer)*
**Goal:** Performance budgets, error monitoring (Sentry?), accessibility audit, image optimization.
**Depends on:** beta launch
**Plans:** TBD

---

### Phase 11: Launch Readiness *(post-launch — defer)*
**Goal:** Sales page polished, beta cohort onboarded, launch sequence ready, ATS distribution channel activated.
**Depends on:** Phases 09–10 (or skip if not needed)
**Plans:** TBD

---

## Phase Dependencies (Visual)

```
01 → 02 → 03 → 04 → 07 → 08 → [v1 LAUNCH]
                ↓               ↑
               05 → 06 ─────────┘

09, 10, 11 — post-launch, deferred
```

**Critical path:** 01 → 02 → 03 → 04 → 07 → 08
**Parallelizable after 03:** Content (05 → 06) can run in parallel with Player + Monetization (04 → 07).
