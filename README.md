# nba-dfs-stats-lab

Builds a local SQLite analytics DB (`data/analytics.db`) of DraftKings NBA DFS data for modeling: slate players and results, projections, and the optimizer's ranked lineups. DK players are crosswalked to the `bigdataball-data` ops DB, and `actual_fpts` is reconciled against its box scores. The ops DB is only ever read (`ATTACH … mode=ro`).

## Setup

Needs [uv](https://docs.astral.sh/uv/). Python 3.14 (pinned in `.python-version`; 3.13 also works).

```powershell
uv sync                  # creates .venv from uv.lock
uv run pytest -q         # tests
uv run ruff check .      # lint
```

Source paths (salary, projections and lineups folders on `G:\`, and the ops DB snapshot) are in `src/nba_dfs_stats_lab/config.py`. Nothing in `data/` or any `*.db` is committed.

## Usage

```powershell
uv run python -m nba_dfs_stats_lab.ingest.orchestrator --dry-run   # what would be ingested
uv run python -m nba_dfs_stats_lab.ingest.orchestrator --all       # ingest every slate
uv run python -m nba_dfs_stats_lab.ingest.crosswalk --apply docs/crosswalk-approvals.csv   # auto tiers + approved names
uv run python -m nba_dfs_stats_lab.ingest.reconcile                # report only
uv run python -m nba_dfs_stats_lab.ingest.reconcile --write        # apply corrections + audit
```

Each phase gate has a check: `uv run python scripts/verify_phase<N>.py` (PASS/FAIL per check, nonzero exit on failure).

## More

- [CLAUDE.md](CLAUDE.md): project guide (commands, architecture, rules).
- [docs/codebase/ARCHITECTURE.md](docs/codebase/ARCHITECTURE.md): tables, column mappings, filename conventions.
- [plans/README.md](plans/README.md): status.
- Shared tooling files (`.claude/`, CI, PR template) come from [nba-dfs-devkit](https://github.com/JonnyRank/nba-dfs-devkit): edit them there, not here.
