---
gsd_state_version: 1.0
milestone: v1.0
milestone_name: v1-launch
current_phase: 02-core-user-flow
current_plan: null
status: phase-01-complete
stopped_at: Phase 01 (Product Clarity) locked — ready to run /gsd-plan-phase 02
last_updated: "2026-04-29T00:00:00.000Z"
last_activity: 2026-04-29
progress:
  total_phases: 11
  v1_phases: 8
  completed_phases: 1
  total_plans: 0
  completed_plans: 0
  percent: 12
---

# SPD Claude Course — Project State

## Status

**Current phase:** 02-core-user-flow (Phase 01 complete)
**Current plan:** none yet
**Last activity:** 2026-04-29
**Next action:** `/gsd-plan-phase 02` — map the visitor → buyer → student → consult-lead journey end-to-end

## Project Reference

See: `.planning/PROJECT.md` (created 2026-04-27)
See: `.planning/ROADMAP.md` (11-phase masterbuilder model; v1 ships after phase 08)
See: `.planning/REQUIREMENTS.md` (38 v1 requirements)

## Session History

### 2026-04-27 — Bootstrap

- Repo cloned from `https://github.com/terrysc107-cloud/spd-claude-course.git` (empty)
- `.planning/` scaffolded with PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, config.json
- Phase model: masterbuilder 11-phase (sourced from `~/Documents/Codex/2026-04-25-connect-to-the-rei-app-on/masterbuilder/phases/`)
- Stack defaults: from `~/Desktop/north-star-os/playbook/stack.md`
- Anti-patterns enforced: from `~/Desktop/north-star-os/playbook/anti-patterns.md`
- Locked decisions captured: hero promise (design / beautiful reports & decks as lead), 7-module list, $299–499 pricing direction, gateway-to-consult positioning, "platform teaches, doesn't host" rule

### 2026-04-29 — Phase 01 (Product Clarity) locked

- Lead use case **confirmed**: module 6 (Claude design / beautiful reports & decks). Daily brief and QA reports remain *taught* use cases under the same hero promise but are not the marketing headline.
- Dual framing **confirmed**: keep both SPD-pro and educator/consultant framings on the landing page (PROD-02 unchanged).
- Primary buyer persona **locked**: Maria — SPD educator at a 400-bed health system. Secondary persona (James, manager) and conversion persona (Dana, aspiring consultant) recorded for context but not headline.
- Pricing **locked at $499** one-time, lifetime access. Rationale: gateway-to-consult model favors qualified-lead filtering over impulse volume; preserves room to drop to $399 if beta data justifies it.
- All Phase 01 success criteria (ROADMAP.md) are met. Ready to advance to Phase 02 (Core User Flow Clarity).

## Locked Decisions

1. **Hero promise** (locked 2026-04-27): "Turn Claude Code into your SPD assistant — beautiful reports, brand-compliant decks, AAMI/ANSI-aligned policies, and your own Monday-morning trend brief."
2. **Lead use case** (locked 2026-04-27, reconfirmed 2026-04-29): module 6 — Claude design / beautiful reports & decks
3. **Module list** (locked 2026-04-27): 7 modules (6 content + close)
4. **Platform rule** (locked 2026-04-27): platform teaches, doesn't host. No data ingestion, no scheduled jobs, no per-student automation.
5. **Positioning** (locked 2026-04-27): gateway product to AI consulting; course revenue is secondary
6. **Phase model** (locked 2026-04-27): masterbuilder 11-phase, ship after phase 08
7. **Dual framing** (locked 2026-04-29): retain both SPD-pro and educator/consultant framings on the landing page
8. **Primary buyer persona** (locked 2026-04-29): Maria — SPD educator at a 400-bed health system
9. **Price** (locked 2026-04-29): $499 one-time, lifetime access

## Open Decisions (to resolve in upcoming phases)

- **Phase 03:** Stack deviation — accept Next 16 from template, or downgrade to playbook default of Next 15
- **Phase 03:** Final brand palette and typography (vs claudecodeclass.com defaults)
- **Phase 05:** Video hosting (Vimeo vs Vercel-hosted) with cost/latency trade-offs
- **Phase 07:** Calendar integration provider for consult booking (Cal.com? Calendly? existing MCP?)
