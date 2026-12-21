---
paths:
  - "tests/**"
---

# Testing

- Integration tests only (ADR-0007): exercise the API through FastAPI's
  `TestClient` against the real SQLite database seeded by Alembic
  migrations. Never mock services, sessions, or the database.
- `tests/conftest.py` applies migrations once per session
  (`apply_migrations`) and provides a `function`-scoped `client` fixture for
  isolation; `nonexistent_player_in_db` creates a fake player and deletes it
  on teardown.
- Test data lives in `tests/player_fake.py`; fixtures that reference seeded
  players use the UUID v5 values from the seed migrations.
- Naming: `test_request_{method}_{resource}_{context}_response_{outcome}`,
  e.g. `test_request_get_players_response_header_cache_hit`.
- Docstrings: single line, concise.
- `tests/test_main.py` is excluded from Black and has `E501` ignored in
  `.flake8`; keep other test files Black-formatted.
- `tests/test_migrations.py` covers Alembic downgrade paths (SQLite only):
  each test downgrades, asserts the remaining rows, then upgrades back to
  `head`. Add a case for every new seed or schema migration.
