---
name: upgrade-runtime
description: Upgrade the Python version or a major dependency, updating every place the version is pinned (.python-version, pyproject.toml, uv.lock, Dockerfile, CI/CD, docs). Use for Python minor-version upgrades or major package bumps.
---

# Upgrade the runtime

The Python version, dependencies, CI/CD, and Docker are on the "ask before
changing" list: confirm the target version with the user and make sure an
issue exists first.

Python has no LTS line: target the latest stable release that is still in
support (bugfix or security status) and that every dependency supports.
Patch and minor dependency bumps are handled by Dependabot and do not need
this skill.

## Where the version lives

| File | What to change |
| ---- | -------------- |
| `.python-version` | Python version (CI and CD read it via `python-version-file`) |
| `pyproject.toml` | `requires-python`, `description`, `[tool.black] target-version`, and every major dependency that needs a new release |
| `uv.lock` | regenerate with `uv lock` |
| `Dockerfile` | `python:<version>-slim-<distro>` builder and runtime images, and the comments that mention the version |
| `.github/workflows/python-ci.yml`, `python-cd.yml` | any pinned version not read from `.python-version` |
| `.coderabbit.yaml` | version mentions in review instructions |
| `README.md`, `CONTRIBUTING.md` | version mentions in the intro, Tech Stack, and Prerequisites |

## Steps

1. Set the target version in `.python-version`, then install it and recreate
   the environment: `uv python install`, `uv venv`, and
   `uv pip install --group dev`; confirm with `uv run python --version`.
2. Update every other file in the table; search for the old version (for example
   `3.13` and `py313`) to catch anything missed. Do not edit accepted ADRs.
3. Read the official "What's New" notes for removals and deprecations; fix
   `uv run flake8 .` and `uv run black --check .` findings.
4. Run `uv run pytest --cov=./ --cov-report=term --cov-fail-under=80`.
5. Run `docker compose build` and `docker compose up` to confirm the image
   starts and `GET /health` returns `200`.
6. If the upgrade changes an architectural decision, add an ADR (see the
   `create-adr` skill).
7. Run `/pre-commit`.
