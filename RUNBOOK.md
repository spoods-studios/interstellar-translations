# Runbook — interstellar-translations

Community localization contributions for UI strings and knowledge-base
content. Currently a **dormant scaffold**: no translation strings, locale
files, or contribution workflow yet. Activates at **Phase 4**, when
localization opens to community contributors.

## Skills available here

| Skill | What it does |
|---|---|
| `/translations-start` | Auto-fires on the first turn of any session here. Reads `vault/context.md` + `vault/conventions.md`, checks `vault/decisions/` for recent entries, surfaces git status and `.planning/STATE.md` (if present), prints a compact briefing. |
| `/translations-end [--discard]` | Session close — appends `vault/learnings/sessions.md`, captures any gray-area decision to `vault/decisions/`, commits (no push). `--discard` skips all writes. |
| `gsd-*` phase-loop ceremonies (`gsd-new-milestone`, `gsd-discuss-phase`, `gsd-plan-phase`, `gsd-execute-phase`, `gsd-verify-work`, `gsd-code-review`) | Seeded once `/bootstrap-repo translations` activates this repo. |

## Lifecycle & gate tier

**Tier t3 — Standard Review** (`gate-tiers.md`). Milestone close needs a
standard `gsd-code-review` run, or a plain checklist review for translation
content (accuracy review, equations-stay-universal per the studio PRD). No
mandatory multi-vendor grid, no mandatory playtest. Bugs/broken strings
still block; cosmetic nits don't.

**Open ADR:** the translation workflow platform — **Crowdin vs. Weblate** —
is an unresolved research item in the studio PRD (`[RESEARCH NEEDED]`,
§19/Roadmap). Resolve it before or during activation and capture the pick in
`vault/decisions/`.

**Activation flow:** `/bootstrap-repo translations` from a studio session →
`gsd-new-project` fed the PRD/Roadmap sections scoped to this repo →
`gsd-new-milestone` per the org manifest's translations slice (Phase 4).

## What do I do next?

| State | Action |
|---|---|
| Repo still dormant | Nothing to do here — work starts once Phase 4 routes through `/bootstrap-repo translations`. |
| Just bootstrapped | Run `gsd-new-milestone` using the manifest's translations slice; settle the Crowdin-vs-Weblate ADR before wiring the contribution workflow. |
| Mid-milestone | Check `.planning/STATE.md`, then run the next phase: `gsd-discuss-phase` → `gsd-plan-phase` → `gsd-execute-phase` → `gsd-verify-work`. |
| Phase complete | Standard review — `gsd-code-review` or a plain content checklist. No playtest gate at this tier. |
| Milestone slice complete | File the review record, then run `/studio-milestone status` in `studio` to write back the slice and get the `Next up:` line. |
| Session ending | `/translations-end` (or `--discard` for a purely exploratory session). |
| Unsure | Read `../studio/RUNBOOK.md`. |

## Org context

- `../studio/RUNBOOK.md` — org-wide skill catalog + current state
- `../studio/vault/project/Milestone Playbook.md` — full open → close → devblog tutorial
- `../studio/vault/project/gate-tiers.md` — full tier definitions (this repo is t3)
- Standing obligations auto-surface at every session start via the SessionStart hook — nothing to run to see them.
