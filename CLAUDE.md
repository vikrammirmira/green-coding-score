# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```powershell
# Install dependencies into the venv
venv/Scripts/python.exe -m pip install -r requirements.txt

# Run the dev server (port 8000, hot-reload)
venv/Scripts/python.exe run.py

# Run all tests
venv/Scripts/pytest assignment/tests/ -v

# Run a single test
venv/Scripts/pytest assignment/tests/test_api.py::test_record_optimization -v
```

The dev server can also be launched via `.claude/launch.json` (configured for `preview_start`).

## Architecture

**Entry point:** `app/main.py` — creates the FastAPI app, registers all routers, calls `init_db()` on startup.

**Database:** `database.py` — SQLite (`green_coding.db`), WAL mode, no ORM. Four tables: `events`, `scores`, `badges`, `optimizations`. Schema is created idempotently in `init_db()`. Override path with `DB_PATH` env var (tests use `:memory:`).

**Scoring pipeline** (triggered on every `POST /events/llm` and `POST /optimizations`):
1. `badgelogic/score_service.py::update_user_score` — aggregates the user's `events` rows **and** `optimizations.tokens_saved`, computes net tokens/carbon, calls the calculator, upserts `scores`, awards badges.
2. `models/services/calculator.py` — pure math: `efficiency_score` (inverse of avg net tokens per event vs. baseline), `carbon_score` (log-normalized per-event carbon), `total_score` (60% efficiency + 40% carbon), badge thresholds.

**Routers** (`assignment/routers/`):
- `events.py` — `POST /events/llm`: stores an LLM call, triggers score recalc.
- `scores.py` — `GET /score/{user_id}`: returns the latest computed score row.
- `leaderboard.py` — `GET /leaderboard`: paginated, 30s in-process cache (single-process only).
- `badges.py` — `GET /badges/{user_id}`: earned badges.
- `optimizations.py` — `POST /optimizations` / `GET /optimizations/{user_id}`: record baseline-vs-optimized token comparisons; savings feed into score via `update_user_score`.
- `insights.py` — `GET /insights/{user_id}`: aggregates lifetime tokens/carbon saved from optimizations.

**Schemas:** `registration/models/schemas.py` — all Pydantic v2 request/response models.

## Key design decisions

- Optimizations affect `efficiency_score`/`carbon_score` by netting `tokens_saved` out of the totals before scoring; raw totals stored in `scores` are unchanged so `insights` reflects actual savings separately.
- Scoring constants (`ENERGY_PER_TOKEN_KWH`, `CARBON_INTENSITY_GCO2_PER_KWH`, weights, baseline) are all overridable via env vars.
- The tests currently fail at collection: they import `app.database` and `app.services.calculator`, which don't exist (the real modules are `database` and `models.services.calculator`).
