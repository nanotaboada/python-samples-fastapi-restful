---
name: change-data
description: Change the database schema or seed data through a new Alembic migration, keeping the ORM schema, Pydantic models, test fixtures, and downgrade tests in sync. Use for any column, table, or seeded-player change.
---

# Change the schema or seed data

Schema and migrations are on the "ask before changing" list: confirm the
change with the user and make sure an issue exists first.

Run every command from the repository root. Migrations in `alembic/versions/`
are append-only once merged to `master`: never edit one; fix forward with a
new migration. `tools/` holds legacy seed scripts superseded by Alembic; do
not extend them.

## Schema change

1. Update the ORM model in `schemas/player_schema.py`.
2. Generate the migration:
   `uv run alembic revision --autogenerate -m "short description"`.
3. Review the generated file in `alembic/versions/` by hand: rename it to
   follow the `NNN_short_description.py` pattern with matching `revision` and
   `down_revision`, check that autogenerate caught every change (it misses
   renames and some type changes), and write a real `downgrade()`.
   `render_as_batch=True` is already set for SQLite `ALTER TABLE`.
4. Update `models/player_model.py` if the API shape changes (this is an API
   contract change: see the `change-endpoint` skill).
5. Update services, `tests/player_fake.py`, and tests.

## Seed data change

1. Add a new migration that inserts, updates, or deletes rows with raw SQL,
   following `alembic/versions/002_seed_starting11.py`.
2. Use deterministic UUID v5 values for seeded players (ADR-0003); API-created
   records keep UUID v4.
3. `downgrade()` reverses each operation, targeted by UUID: delete inserted
   rows, restore the previous values of updated rows, and re-insert deleted
   rows.
4. Update `tests/player_fake.py` and any test that references a seeded UUID
   or squad number.

## Finish

1. Verify the migration on a throwaway database, without touching your local
   `players-sqlite3.db` (with `DATABASE_URL` unset):

   ```bash
   export STORAGE_PATH=$(mktemp -d)/players-sqlite3.db
   uv run alembic upgrade head
   uv run alembic downgrade -1
   uv run alembic upgrade head
   unset STORAGE_PATH
   ```

2. Add a downgrade case to `tests/test_migrations.py` for the new migration.
3. Run `/pre-commit`.
