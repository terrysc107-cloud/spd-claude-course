# SPD Claude Course

> A paid micro-course teaching Sterile Processing Department (SPD) professionals how to use Claude and Claude Code to accelerate the most painful parts of their job — committee decks, QA reports, AAMI/ANSI policies, competency assessments, and Monday-morning data briefs.

**Status:** Bootstrapped 2026-04-27 — planning artifacts in `.planning/`. No application code yet.
**Phase:** Awaiting `/gsd-discuss-phase 01` (Product Clarity).

---

## What this is

A re-skin of the [claudecodeclass.com](https://claudecodeclass.com) course platform, branded and re-authored for the SPD niche. The course is a **gateway product** — primary monetization is personal AI-development consulting for SPD departments and educators. Course revenue is secondary.

## Hero promise

> "Turn Claude Code into your SPD assistant — beautiful reports, brand-compliant decks, AAMI/ANSI-aligned policies, and your own Monday-morning trend brief."

**Lead use case for marketing:** beautiful reports & decks. Reasoning: every SPD role makes presentations and committee reports — universal pain, screenshot-able demo.

## v1 modules (locked)

1. Setup + first prompt
2. Monthly QA reports
3. Policy & SOP drafting from AAMI/ANSI
4. Competency assessments
5. Data trending + daily/weekly brief
6. **Claude design — beautiful reports & decks** ← LEAD
7. Where this goes → consult CTA

## Critical rule

**The platform teaches; it does not host.** Students build workflows on their own machines with their own data. No PHI, no scheduled jobs for students, no per-student automation. Demos of real workflows go on the landing page as recordings.

## Build system

| Layer | Source |
|---|---|
| Phase model | [Masterbuilder](`~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/`) — 11-phase reusable playbook |
| Execution discipline | [GSD](https://github.com/...) — `.planning/` artifacts + slash commands |
| Stack defaults & anti-patterns | [North Star OS](`~/Desktop/north-star-os/`) — playbook |
| Source template | [`claude-code-platform/`](`~/Desktop/untitled folder/claude-code-platform/`) |

## Roadmap

- [ ] Phase 01 — Product Clarity (NEXT)
- [ ] Phase 02 — Core User Flow Clarity
- [ ] Phase 03 — Frontend Foundation (clone template, re-skin)
- [ ] Phase 04 — Core Experience Completion (lesson player, dashboard)
- [ ] Phase 05 — Content & Resource System (6 modules + close authored)
- [ ] Phase 06 — Assessment & Feedback (quizzes)
- [ ] Phase 07 — Offer & Monetization (Stripe, consult CTA)
- [ ] Phase 08 — Backend & Data Reality (Supabase + RLS) — *v1 ships here*
- [ ] Phases 09–11 deferred to post-launch

See [.planning/ROADMAP.md](.planning/ROADMAP.md) for full phase detail.

## Local development

*Not yet bootstrapped — Phase 03 will clone the platform template and stand up `pnpm dev`.*

## Project structure

```
.
├── .planning/              # GSD planning artifacts
│   ├── PROJECT.md          # locked decisions, product context
│   ├── REQUIREMENTS.md     # 38 v1 requirements
│   ├── ROADMAP.md          # 11-phase plan
│   ├── STATE.md            # current phase status
│   ├── config.json         # GSD config
│   ├── phases/             # per-phase plans (filled as we go)
│   └── research/           # phase research outputs
├── CLAUDE.md               # project instructions for AI sessions
└── README.md               # this file
```

## Sister projects

- [SPD Ready](`~/Desktop/untitled folder/spd internship os/`) — readiness-to-placement engine for SPD students and externship sites. Different product, shared audience.
