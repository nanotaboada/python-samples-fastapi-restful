# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Release Naming Convention ♟️

This project uses famous football coaches as release codenames, following an A-Z naming pattern.

| Letter | Coach Name | Country/Notable Era | Tag Name |
|--------|-----------|---------------------|----------|
| A | Ancelotti (Carlo) | Italy | `ancelotti` |
| B | Bielsa (Marcelo) | Argentina | `bielsa` |
| C | Capello (Fabio) | Italy | `capello` |
| D | Del Bosque (Vicente) | Spain | `delbosque` |
| E | Eriksson (Sven-Göran) | Sweden | `eriksson` |
| F | Ferguson (Alex) | Scotland | `ferguson` |
| G | Guardiola (Pep) | Spain | `guardiola` |
| H | Heynckes (Jupp) | Germany | `heynckes` |
| I | Inzaghi (Simone) | Italy | `inzaghi` |
| J | Klopp (Jürgen) | Germany | `klopp` |
| K | Kovač (Niko) | Croatia | `kovac` |
| L | Löw (Joachim) | Germany | `low` |
| M | Mourinho (José) | Portugal | `mourinho` |
| N | Nagelsmann (Julian) | Germany | `nagelsmann` |
| O | Ottmar Hitzfeld | Germany/Switzerland | `ottmar` |
| P | Pochettino (Mauricio) | Argentina | `pochettino` |
| Q | Queiroz (Carlos) | Portugal | `queiroz` |
| R | Ranieri (Claudio) | Italy | `ranieri` |
| S | Simeone (Diego) | Argentina | `simeone` |
| T | Tuchel (Thomas) | Germany | `tuchel` |
| U | Unai Emery | Spain | `unai` |
| V | Van Gaal (Louis) | Netherlands | `vangaal` |
| W | Wenger (Arsène) | France | `wenger` |
| X | Xavi Hernández | Spain | `xavi` |
| Y | Yozhef Sabo | Ukraine | `yozhef` |
| Z | Zeman (Zdeněk) | Czech Republic | `zeman` |

---

## [Unreleased]

### Added

- Claude Code skills `change-endpoint`, `change-data`, `upgrade-runtime` (latest
  stable Python in support), and `create-adr` in `.claude/skills/` (#686)
- Path-scoped Claude Code rules in `.claude/rules/` (`testing.md`,
  `models.md`), loaded only when matching files are read (#686)
- `permissions.deny` for reading or editing `.env` in `.claude/settings.json`
  (#686)
- `.github/workflows/dependabot-auto-merge.yml`: enables GitHub auto-merge
  (squash) on Dependabot pull requests that are not semver-major updates; the
  required `test` check still gates every merge (#687)
- ADR-0011: Use Coach-Themed Semantic Versioning
- ADR-0012: Adopt AI-Assisted Development Workflow
- ADR-0013: Adopt Spec-Driven Development (SDD)
- `.claude/skills/create-issue/SKILL.md` and `.claude/skills/add-endpoint/SKILL.md`:
  extracted from `CLAUDE.md` as on-demand skills, so the SDD issue templates and
  the endpoint/schema-change recipes load only when invoked instead of every
  session; each starts with a top-level heading per `markdownlint` MD041

### Changed

- `CLAUDE.md` reordered (Overview, Structure, Coding Guidelines, Commands,
  Agent Mode, Invariants, ADRs, Claude Code) and trimmed to 128 lines; test
  and model details moved to `.claude/rules/`, Key workflows reduced to skill
  pointers (#686)
- `pre-commit` and `pre-release` moved from `.claude/commands/` to
  `.claude/skills/`; `pre-release` sets `disable-model-invocation: true` (#686)
- `create-issue` skill points to `.github/ISSUE_TEMPLATE/` and requires
  approval before creating the issue (#686)
- `.github/workflows/dependabot-auto-merge.yml`: auto-merge every Dependabot
  pull request, majors included, once the required `test` check passes;
  drop the `dependabot/fetch-metadata` step (#692)
- `.github/dependabot.yml`: add a release cooldown to every ecosystem, 3 days
  for patch and minor versions and 14 days for majors (#692)
- `.github/dependabot.yml`: weekly schedule; one `uv-minor-patch` group and
  one `github-actions` group, replacing daily per-package pull requests
  (#687)
- `CLAUDE.md`: trimmed the Tech Stack list, plain directory tree, and Overview
  prose (all reconstructable from `pyproject.toml` and `ls`); moved "Creating
  Issues" and "Key workflows" to on-demand skills; `Releases` section now
  points to `CHANGELOG.md`'s coach table as the single source instead of
  duplicating it; removed the "Pre-commit Checks" section and the Quick Start
  linting commands, both already covered by `.claude/commands/pre-commit.md`;
  removed the "Line length" / "Import order" bullets, already enforced by
  `.flake8` and Black config
- `CLAUDE.md`: fix stale `docker-compose.yml` reference to `compose.yaml`; add
  `rest/` and `gunicorn.conf.py` to Structure section; condense "Creating
  Issues" templates from 18 lines to 4 lines; remove redundant commit format
  block from "After completing work"
- `routes/player_route.py`: explicitly document `422 Unprocessable Entity` for
  payload validation errors on POST and PUT endpoints — added `responses={422:
  ...}` to route decorators (OpenAPI schema) and `Raises:` entries to
  docstrings; clarifies the 422 (Pydantic validation failure) vs 400 (semantic
  ambiguity) distinction (#568)
- `CLAUDE.md`: consolidated from `.github/copilot-instructions.md` as the
  single source of truth for AI coding assistants; added Invariants section and
  Architecture Decision Records section; added pre-commit step 7 for ADR
  updates; corrected cache layer description (caching is in routes, not
  services) (#590)
- `.coderabbit.yaml`: updated `enforce http error handling` finishing touch with
  precise 422/400/404/409 status code guidance; updated `sync documentation`
  finishing touch and `knowledge_base.code_guidelines` to reference `CLAUDE.md`;
  added `alembic/versions/**/*.py` path instruction enforcing append-only
  migration policy (#590)

### Fixed

- CodeRabbit step in `/pre-commit` uses `coderabbit review --uncommitted
  --agent`; the previous flags are no longer accepted by the CLI (#686)
- `/pre-release` runs every `/pre-commit` check after the CHANGELOG step,
  including CodeRabbit (step 6), not only steps 2–5 (#686)
- CI: bump pinned Python from 3.13.3 to 3.13.18 in `.python-version`, both
  `Dockerfile` stages and the `.coderabbit.yaml` base-image check;
  `actions/setup-python` has no 3.13.3 build for the Ubuntu 26.04
  `ubuntu-latest` runners, which failed every job (#684)
- `docs/adr/README.md`: corrected ADR-0002 status from `Accepted` to
  `Superseded`; added missing ADR-0010 row (#590)
- `.github/dependabot.yml`: `package-ecosystem` was `pip`, which bumps the
  version pins in `pyproject.toml` but never regenerates `uv.lock`; the
  lockfile drifted behind the manifest and Dependabot could not open
  lockfile security-update PRs. Switched to the `uv` ecosystem so both
  files stay in sync

### Removed

- `add-endpoint` skill, replaced by `change-endpoint` and `change-data` (#686)
- `Commands > Commits` section of `CLAUDE.md`, duplicated by Invariants and
  enforced by commitlint (#686)
- `.github/copilot-instructions.md`: content consolidated into `CLAUDE.md`;
  GitHub Copilot is no longer in use (#590)

### Security

- `uv.lock`: Mako `1.3.10` → `1.4.1` (CVE-2026-41205, CVE-2026-44307 — path
  traversal via crafted URI in `TemplateLookup`; high) and Pygments
  `2.19.2` → `2.21.0` (CVE-2026-4539 — ReDoS in GUID matching; low).
  Re-synced the `alembic`, `cffi`, `fastapi`, `gevent`, `pytest`, and
  `sqlalchemy` lock entries that had drifted behind `pyproject.toml`

---

## [2.1.1 - Eriksson] - 2026-04-11

### Added

- Extract `test` job from `release` in CD pipeline so tests run in isolation
  before any publish step; run `pytest -v` only (no coverage — CI owns that);
  add `enable-cache: true` to `astral-sh/setup-uv` for faster dependency
  installs; add `id-token: write` and `attestations: write` permissions to
  `release`; set `provenance: mode=max` and attest the image digest with
  `actions/attest-build-provenance@v4.1.0` (`push-to-registry: true`); add
  `--no-merges` to the changelog `git log` command; normalize first-release
  message to `"No changes (first release)"` (#564)

- `alembic/`: Alembic migration support for async SQLAlchemy — `env.py`
  configured for async execution with `render_as_batch=True` (SQLite/PostgreSQL
  compatible); three migrations: `001` creates the `players` table, `002` seeds
  11 Starting XI players, `003` seeds 15 Substitute players (all with
  deterministic UUID v5 values); `alembic upgrade head` applied by
  `entrypoint.sh` (Docker) or manually for local development (#2)
- `alembic==1.18.4`, `asyncpg==0.31.0`, `gunicorn==25.3.0` added to dependencies (#2)
- `gunicorn.conf.py`: Gunicorn configuration — binds to `0.0.0.0:9000`, uses
  `UvicornWorker`, derives worker count from `WEB_CONCURRENCY` env var; the
  `on_starting` hook runs `alembic upgrade head` once in the master process
  before any workers are forked, replacing the entrypoint-driven migration
  pattern (#2)
- `tests/test_migrations.py`: integration tests for migration downgrade paths —
  verifies each step removes only its seeded rows and restores correctly; guarded
  with `pytestmark` skip for non-SQLite databases; assertions moved before
  `upgrade head` restore step for clarity (#2)
- `tests/conftest.py`: session-scoped `apply_migrations` fixture runs
  `alembic upgrade head` once before the test session, ensuring the database
  exists and is at head in CI and local environments (#2)
- `codecov.yaml`: excludes `alembic/env.py` from coverage (offline mode is
  tooling infrastructure, not application logic) (#2)
- `.sonarcloud.properties`: SonarCloud Automatic Analysis configuration —
  sources, tests, coverage exclusions aligned with `codecov.yml` (#554)
- `.dockerignore`: added `.claude/`, `CLAUDE.md`, `.coderabbit.yaml`,
  `.sonarcloud.properties`, `CHANGELOG.md`, `README.md` (#554)
- CD workflow now verifies tag commit is reachable from `master` before
  proceeding with build and publish steps (#549)

### Changed

- `databases/player_database.py`: extracted `get_database_url()` helper
  (reads `DATABASE_URL`, falls back to `STORAGE_PATH`, SQLite default);
  `connect_args` made conditional on SQLite dialect (#2)
- `alembic/env.py`: removed duplicated DATABASE_URL construction; now calls
  `get_database_url()` from `databases.player_database` (#2)
- `main.py`: removed `_apply_migrations` from lifespan — migrations are a
  one-shot step, not a per-process startup concern; lifespan now logs startup
  only (#2)
- `Dockerfile`: removed `COPY storage/ ./hold/` and its associated comment;
  added `COPY alembic.ini` and `COPY alembic/` (#2)
- `scripts/entrypoint.sh`: checks for an existing database file in the Docker
  volume (informational logging only); adds structured `log()` helper with
  timestamps and API/Swagger UI addresses; migrations delegated to Gunicorn
  `on_starting` hook (#2)
- `Dockerfile`: replaced `CMD uvicorn` with `CMD gunicorn -c gunicorn.conf.py` (#2)
- `compose.yaml`: replaced `STORAGE_PATH` with `DATABASE_URL` pointing to the
  SQLite volume path (#2)
- `.gitignore`: added `*.db`; `storage/players-sqlite3.db` removed from git
  tracking; `storage/` directory deleted (#2)
- `tests/player_stub.py` renamed to `tests/player_fake.py`; class docstring
  updated to reflect fake (not stub) role; module-level docstring added
  documenting the three-term data-state vocabulary (`existing`, `nonexistent`,
  `unknown`); imports in `conftest.py` and `test_main.py` updated accordingly;
  `test_request_get_player_id_nonexistent_response_status_not_found` renamed to
  `test_request_get_player_id_unknown_response_status_not_found` (#559)
- `GET /players/` cache check changed from `if not players` to
  `if players is None` so that an empty collection is cached correctly
  instead of triggering a DB fetch on every request (#530)
- `POST /players/` 409 response now includes a human-readable `detail`
  message: "A Player with this squad number already exists." (#530)

### Fixed

- `POST /players/` 201 response now includes a `Location` header
  pointing to the created resource at
  `/players/squadnumber/{squad_number}` per RFC 7231 §7.1.2 (#530)

### Removed

---

## [2.1.0 - Del Bosque] - 2026-03-31

### Added

- Architecture Decision Records (ADRs) in `docs/adr/` documenting key
  decisions: SQLite, no Alembic, UUID primary key, squad number as
  mutation key, full replace PUT, in-memory caching, integration-only
  tests (#482)

### Changed

- Normalize player dataset: add Lo Celso (squad 27) as test fixture,
  add Almada (squad 16) as seeded substitute, correct
  Martínez/Fernández/Mac Allister/Messi field values, replace
  pre-computed UUIDs with canonical UUID v5 values (namespace
  `FIFA_WORLD_CUP_QATAR_2022_ARGENTINA_SQUAD`); bundled
  `storage/players-sqlite3.db` rebuilt from seed scripts — Docker
  deployments with a persisted volume will continue to use the old
  database until the volume is recreated (`docker compose down -v &&
  docker compose up --build`) (#543)
- Align CRUD test fixtures: Lo Celso (squad 27) for Create and Delete,
  Messi (squad 10) for Retrieve, Damián Martínez (squad 23) for Update
  (#543)

---

## [2.0.0 - Capello] - 2026-03-17

### Changed

- **BREAKING**: `PUT /players/{player_id}` replaced by `PUT /players/squadnumber/{squad_number}` — mutation endpoints now use Squad Number (natural key) instead of UUID (surrogate key), consistent with `GET /players/squadnumber/{squad_number}` (#521)
- **BREAKING**: `DELETE /players/{player_id}` replaced by `DELETE /players/squadnumber/{squad_number}` — same rationale as above (#521)
- `update_async` and `delete_async` (UUID-based) replaced by `update_by_squad_number_async` and `delete_by_squad_number_async` in `services/player_service.py` (#521)

### Fixed

- Removed stale `assets/` folder references from `Dockerfile`,
  `codecov.yml`, and `.coderabbit.yaml` after the folder was deleted
  when the README was migrated to Mermaid diagrams

---

## [1.1.0 - Bielsa] - 2026-03-02

### Added

- `rest/players.rest` file covering all CRUD operations, compatible with the VS Code REST Client extension (#493)
- `humao.rest-client` added to `.vscode/extensions.json` recommendations (#493)
- UUID v4 primary key for the `players` table, replacing the previous integer PK (#66)
- `PlayerRequestModel` Pydantic model for POST/PUT request bodies (no `id` field) (#66)
- `PlayerResponseModel` Pydantic model for GET/POST response bodies (includes `id: UUID`) (#66)
- `tools/seed_001_starting_eleven.py`: standalone seed script populating 11 starting-eleven players with deterministic UUID v5 PKs (#66)
- `tools/seed_002_substitutes.py`: standalone seed script populating 14 substitute players with deterministic UUID v5 PKs (#66)

### Changed

- `PlayerModel` split into `PlayerRequestModel` and `PlayerResponseModel` in `models/player_model.py` (#66)
- All route path parameters and service function signatures updated from `int` to `uuid.UUID` (#66)
- POST conflict detection changed from ID lookup to `squad_number` uniqueness check (#66)
- `pyproject.toml` migrated to full PEP 735 format: `[project]` (with `dependencies` field) and `[dependency-groups]` (`test`, `lint`, `dev`) (#447)
- GitHub Actions CI/CD (`python-ci.yml`, `python-cd.yml`) updated to install and run via `uv` instead of `pip` (#447)
- Dockerfile updated: builder stage uses `uv export | pip wheel` for reproducible offline wheel builds; runtime installs from pre-built wheels with no network access (#447)
- `uv.lock` added for fully pinned, reproducible dependency resolution across all environments (#447)

### Removed

- `postman_collections/` directory replaced by `rest/players.rest` (#493)
- `requirements.txt`, `requirements-lint.txt`, `requirements-test.txt` replaced by `pyproject.toml` with PEP 735 dependency groups (#447)

### Fixed

- POST/PUT/DELETE routes now raise `HTTP 500` on DB failure instead of silently returning success (#66)
- Cache cleared only after confirmed successful create, update, or delete (#66)

---

## [1.0.0 - Ancelotti] - 2026-01-24

Initial release. See [README.md](README.md) for complete feature list and documentation.

<!-- Template for new releases:

## [X.Y.Z - COACH_NAME] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security vulnerability fixes

-->

---

[unreleased]: https://github.com/nanotaboada/python-samples-fastapi-restful/compare/v2.1.1-eriksson...HEAD
[2.1.1 - Eriksson]: https://github.com/nanotaboada/python-samples-fastapi-restful/compare/v2.1.0-delbosque...v2.1.1-eriksson
[2.1.0 - Del Bosque]: https://github.com/nanotaboada/python-samples-fastapi-restful/compare/v2.0.0-capello...v2.1.0-delbosque
[2.0.0 - Capello]: https://github.com/nanotaboada/python-samples-fastapi-restful/compare/v1.1.0-bielsa...v2.0.0-capello
[1.1.0 - Bielsa]: https://github.com/nanotaboada/python-samples-fastapi-restful/compare/v1.0.0-ancelotti...v1.1.0-bielsa
[1.0.0 - Ancelotti]: https://github.com/nanotaboada/python-samples-fastapi-restful/releases/tag/v1.0.0-ancelotti
