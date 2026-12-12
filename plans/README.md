# Plans and status

This file is the repo's only status table (R-1 §3.12). Specs live in `Dev\specs`; the Project roadmap indexes them across repos. Phase results, decisions and review lessons: [docs/STATUS-HISTORY.md](../docs/STATUS-HISTORY.md).

## Phases (ingestion build, [docs/ingestion-plan.md](../docs/ingestion-plan.md))

| Phase | Title | Status |
|-------|-------|--------|
| 0–2 | Config, DB layer, projections ingest | DONE ✓ (PR #2) |
| 3 | Salary + lineups loaders | DONE ✓ (PR #7) |
| 4 | Orchestrator + backfill (412 slates, 0 failures) | DONE ✓ (PR #9) |
| 5 | Crosswalk to ops `dim_players` (599 of 610 names) | DONE ✓ (PR #10) |
| 6 | Ops reconciliation, `fpts_audit` (930 corrected, 27/27 PASS) | DONE ✓ (PR #11) |

Still open from Phase 6: 2026-01-25 DAL/MIL (36 rows, `no_ops_game`, Jonny investigating) · `dk_unscored`'s cause · orchestrator wiring of `reconcile`.

## Specs

| Spec | Title | Status |
|------|-------|--------|
| R-1 | Repo standardization (uv, Python 3.14, ruff, CI, nba-dfs-devkit) | DONE ✓ (PR #12) |
| R-2 | devkit follow-ups (worktree local settings, hook-mode check, TZ comment, manifest errors, full-review concurrency, jship from Dev) | DONE ✓ (PR #14) |
| R-3 | merge without prompts, status in the PR, /jspec | DONE ✓ (PR #16) |

Status values: TODO | IN PROGRESS | DONE | BLOCKED (one-line reason) | REJECTED (one-line rationale)
