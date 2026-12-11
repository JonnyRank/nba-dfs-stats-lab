# nba-dfs-stats-lab — Project guide

## Purpose
Ingests DraftKings DFS data (salary/results, projections, ranked lineups) into a local SQLite analytics DB (`data/analytics.db`) for DFS modeling, crosswalks DK players to the ops DB, and reconciles `actual_fpts` against ops box scores. The analytics DB is this project's output; the ops DB (`bigdataball-data`'s) is a read-only data dependency.

## Status
- R-1 done.
  - uv (`.venv`, `uv.lock`) and Python 3.14.
  - ruff + pytest CI.
  - Shared Claude config comes from nba-dfs-devkit; don't edit shared files here.
  - Status lives in `plans/README.md`.
- Phases 0–6 done; Phase 6 (ops reconciliation) merged 2026-09-07. Next phase not yet chosen.
- Still open: 2026-01-25 DAL/MIL (36 rows, `no_ops_game`, Jonny investigating) · `dk_unscored`'s cause · orchestrator wiring of `reconcile`.
- Status table: [plans/README.md](plans/README.md). Phase results, decisions and review lessons: [docs/STATUS-HISTORY.md](docs/STATUS-HISTORY.md).

## Commands
- `uv sync` — install into `.venv` from `uv.lock` (runtime + dev tools).
- `uv run pytest -q` · `uv run ruff check .`
- Modules run with `uv run python -m nba_dfs_stats_lab.ingest.<module>` (no `[project.scripts]` entry points yet):
  - `orchestrator` — discovery and ingest: `--list`, `--dry-run`, `--all`, `--slate`, `--date`, `--limit`, `--per-slate`, `-v`.
  - `crosswalk` — DK → ops name matching: `--review`, `--apply <csv>`, `--write`, `--rebuild`, `--unmatched`, `-v`.
  - `reconcile` — `actual_fpts` vs ops: report only by default; `--write`, `--slate ID`, `--audit`, `-v`.
- Gates: `uv run python scripts/verify_phase<N>.py` (report only) / `--write`; PASS/FAIL per check, nonzero exit on failure.
- Rebuild the crosswalk from scratch: `uv run python scripts/verify_phase5.py --write --apply docs/crosswalk-approvals.csv`.

## Architecture
A batch ingest pipeline over local files; no service. `config.py` holds every path (analytics DB, ops DB, the three source dirs on `G:\`). `ingest/filenames.py` parses source filenames into a `slate_id` (`{date}_classic_{slate_type}`); `ingest/schemas.py` declares the column contracts; `ingest/{salary,projections,lineups}.py` read → validate → normalize → write; `db/writers.py:load_slate` writes idempotently. `ingest/orchestrator.py` discovers slates across the three sources and backfills them; `ingest/crosswalk.py` maps DK names to ops `player_id`; `ingest/reconcile.py` corrects `actual_fpts` from ops and writes the `fpts_audit` census.

Six tables: `slate_players`, `projections`, `lineups`, `lineup_players`, `dk_crosswalk`, `fpts_audit` (`db/schema.py`, `SCHEMA_VERSION` 3; `migrate()` handles drift).

Details: [ARCHITECTURE](docs/codebase/ARCHITECTURE.md) (key paths, slate key, filename regexes, tables and column mappings, module layout) · [ingestion-plan.md](docs/ingestion-plan.md) (build order and gates) · [phase6-ops-reconciliation.md](docs/phase6-ops-reconciliation.md).

## Conventions
- `src/` layout (`src/nba_dfs_stats_lab/`). Declare new entry points in `[project.scripts]`.
- Tests mirror module names (`tests/test_<module>.py`); gate scripts have `tests/test_verify_phase<N>.py`.
- Progress and reports are `print()`-based.
- ruff: defaults + import sorting; anything it can't auto-fix gets `# noqa: <code>`, never a blanket ignore.
- Modules over ~600 lines are split when they're next changed for a feature, not before (today: `crosswalk.py`, `orchestrator.py`, `reconcile.py`).
- `ingest_*` raises `SlateValidationError` (carrying the report) rather than returning it; normalized ints are pandas `Int64` and the writer turns `NA` into SQL NULL; `get_connection` opens with `uri=True` so `ATTACH 'file:…?mode=ro'` parses.
- **Every ✋ gate ships with a runnable check** — a `scripts/verify_*.py` (PASS/FAIL per check, nonzero exit) in the same PR as the phase code, exercised against synthetic stand-ins in-session. Jonny reads code but doesn't write it; a gate in prose only isn't actionable.
- **A gate check that cannot fail is worse than none.** Ask what data would make it FAIL; test both sides of every flag.
- Local shell is Windows PowerShell: use PowerShell syntax for commands Jonny runs.

## Rules and pitfalls
- **Ops DB rule (hard constraint).** The ops DB is a data-only dependency: never import its code, never modify it, never copy its tables into `analytics.db`. Touch it only through `ATTACH … mode=ro` at query time, with Windows paths URL-encoded (spaces → `%20`, backslashes → `/`).
- **Idempotent writes only.** `load_slate` deletes the slate then inserts, in one transaction; `write_crosswalk` upserts (approvals arrive in batches); `--rebuild` is the explicit clear. Single writer, no concurrent ingest.
- **Surface, don't drop.** Validation reports errors and warnings; nothing writes if validation fails. Off-slate games (every player on both sides at 0) are warned about, never dropped. Partial coverage (`Status.ABSENT`) isn't a failure.
- **`dk_id` is per-slate, not per-player** (DK re-issues ids every slate). The crosswalk matches over names and writes at the `dk_id` grain.
- **Only `EXACT` and `NORMALIZED` crosswalk tiers auto-write; fuzzy matches always go to Jonny.** Ambiguity and a `dk_id` claimed by two `player_id`s are refused, never resolved.
- **`docs/crosswalk-approvals.csv` is tracked** — the only non-reproducible input. Never move it into `data/`.
- **Reconcile at game grain, never per player:** resolve the `(date, team, opp)` matchup with exact → +1 → −1, then apply it to that game's players. Off-slate detection reads the **pristine** DK values, and `write_audit` runs before `apply_corrections`; both orders are load-bearing.
- **DNP zeros stay `0`**; `actual_fpts` has no NULLs.
- **Lineups ingest reads `data/lineups_slate_match/relabeled/`**, never `LINEUPS_DIR`, and keep-latest selects on the manifest's parsed `generated_at`, never the `_HHMMSS` suffix.
- No data files committed: `data/`, `*.db`, source CSVs, `.env`. `analytics.db` is rebuildable from the sources and code.
- No new dependencies without asking.
- Out of scope until a spec says otherwise: Showdown, actual ownership.
- The *why* behind each rule is in [docs/STATUS-HISTORY.md](docs/STATUS-HISTORY.md) under *Decisions / notes*.

## Cloud sessions
- The shared `SessionStart` hook installs a current uv from PyPI (never `uv self update`: cloud GitHub access is repo-scoped) and runs `uv sync` on Python 3.14, or 3.13 (`UV_PYTHON=3.13`) if 3.14 can't be downloaded. **Both are healthy states**, so don't "fix" whichever fired.
- Tests use synthetic fixtures. Anything that needs the real data (`G:\`, the ops DB, `data/`) runs only on Jonny's PC.
- A PR comment isn't an instruction to this session unless it addresses this session. `@claude` comments are for the reviewer Action; don't act on comments meant for another agent or person.

@.claude/WORKFLOW.md
