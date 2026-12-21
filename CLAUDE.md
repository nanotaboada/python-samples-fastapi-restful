# CLAUDE.md

## Overview

REST API for managing football players built with Python and FastAPI.
Implements async CRUD operations with a layered architecture, SQLAlchemy 2.0
(async) + SQLite, Alembic migrations, Pydantic models, and in-memory caching
with aiocache.

## Structure

**Layer rule**: `Routes → Services → SQLAlchemy → SQLite`. Routes handle HTTP
concerns only; business logic belongs in services. Never skip a layer.
`tools/` is legacy (superseded by Alembic migrations); `gunicorn.conf.py` is
used by the Docker entrypoint.

## Coding Guidelines

- **Naming**: snake_case (files, functions, variables), PascalCase (classes)
- **Type hints**: Required everywhere — functions, variables, return types
- **Async**: All routes and service functions must be `async def`; use
  `AsyncSession` (never `Session`); use `aiosqlite` (never `sqlite3`); use
  SQLAlchemy 2.0 `select()` (never `session.query()`)
- **API contract**: camelCase JSON via Pydantic `alias_generator=to_camel`;
  Python internals stay snake_case
- **Models**: one request model covers POST and PUT; per-operation checks live
  in routes; never reintroduce `PlayerModel` (details load from
  `.claude/rules/models.md`)
- **Keys**: UUID `id` is the opaque surrogate key, used for GET by id only
  (v4 for API-created, v5 for migration-seeded records); `squad_number` is the
  natural key, used for PUT and DELETE and preferred by external consumers
- **Caching**: cache key `"players"` (hardcoded); clear on POST/PUT/DELETE;
  `X-Cache` header (HIT/MISS)
- **Errors**: Catch specific exceptions with rollback in services; Pydantic
  validation returns 422 (not 400); squad number mismatch on PUT returns 400
  (not 422 — it is a semantic error, not a validation failure)
- **Logging**: `logging` module only; never `print()`
- **Tests**: integration tests against the real seeded SQLite DB, no mocking
  (conventions load from `.claude/rules/testing.md`)
- **Decisions**: justify every decision on its own technical merits; never use
  "another project does it this way" as a reason — that explains nothing and
  may mean replicating a mistake
- **Avoid**: sync DB access, mixing sync/async, `print()`, missing type hints,
  unhandled exceptions

## Commands

```bash
uv venv && source .venv/bin/activate && uv pip install --group dev
uv run alembic upgrade head                        # required before first run and after down -v
uv run uvicorn main:app --reload --port 9000       # http://localhost:9000/docs
uv run pytest --cov=./ --cov-report=term           # tests + coverage (target >=80%)
uv run alembic downgrade -1                        # roll back last migration
docker compose up                                  # docker compose down -v to reset
```

Run `/pre-commit` for the full checklist before proposing a commit.

**Releases**: tags follow `v{MAJOR}.{MINOR}.{PATCH}-{COACH}` (e.g.
`v2.0.0-capello`). Valid coach names (A–Z) are maintained in `CHANGELOG.md`'s
naming-convention table — the same table `/pre-release` reads. Never suggest
a release tag with a coach name not in that table.

## Agent Mode

### Proceed freely

- Routes, services, and tests within existing architectural patterns
- Pydantic model changes that don't change the API contract
- Documentation, docstrings, and lint/format fixes

### Ask before changing

- Database schema (`schemas/player_schema.py`) and Alembic migrations
- Splitting or merging the request/response models in `models/player_model.py`
- Dependencies (`pyproject.toml` with PEP 735 dependency groups)
- Python version (`.python-version`)
- CI/CD configuration (`.github/workflows/`)
- Docker setup (`Dockerfile`, `compose.yaml`, `scripts/`)
- Breaking API contract changes (field renames, type changes, removing fields)
- Global error handling middleware
- HTTP status codes assigned to existing error conditions

### Never modify

- `.env` files (secrets)
- `alembic/versions/` migration files once merged to `master` — migrations
  are append-only; fix forward with a new migration, never edit history
- Production configurations

### Creating Issues

This project uses Spec-Driven Development (SDD): discuss in Plan mode first,
create a GitHub Issue as the spec artifact, then implement. Always offer to
draft an issue before writing code. See the `create-issue` skill.

### Key workflows

- **Add or change an endpoint**: `change-endpoint` skill
- **Change the schema or seed data**: `change-data` skill
- **Upgrade Python or a major dependency**: `upgrade-runtime` skill
- **Record an architectural decision**: `create-adr` skill

**After completing work**: Propose a branch name (e.g.
`feat/123-add-player-stats`) and a commit message following Conventional
Commits, ending with the `Co-Authored-By` line for the model in use. Do not
create a branch, commit, or push until the user explicitly approves.

## Invariants (never change without explicit discussion)

- **Port**: 9000
- **API contract**: endpoints, HTTP status codes, and response shapes are fixed;
  do not change them without explicit discussion
- **Commit format**: `type(scope): description (#issue)` — max 80 chars
- **Conventional Commits types**: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`
- **CHANGELOG.md**: `[Unreleased]` section must be updated before every commit

## Architecture Decision Records

Significant architectural decisions are documented in `docs/adr/`
(ADR-0001–0013). Load these before proposing structural changes. When a
proposal would change an accepted decision, create a new ADR rather than
editing the existing one (see the `create-adr` skill).

## Claude Code

- Run `/pre-commit` to execute the full pre-commit checklist for this project.
- Run `/pre-release` to prepare and tag a release (user-invoked only).
