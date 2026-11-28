---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Testing

**Analysis Date:** 2026-11-28

## Framework & Layout

- pytest >=9.0.3 + pytest-cov; config in `pyproject.toml` `[tool.pytest.ini_options]`
- `testpaths = ["tests/unit", "tests/docs"]` — a bare `pytest` **never collects `tests/e2e`** (writes to a real Zotero library; Issue #400)
- 201 test files total: `tests/unit/` (177), `tests/e2e/` (13), `tests/docs/` (3)

## Markers (registered in pyproject)

| Marker | Meaning | Runs in CI |
|--------|---------|-----------|
| `unit` | fast isolated logic tests | yes (with coverage) |
| `e2e` | real APIs / external state | no — manual only |
| `docs` | docs/repo-structure consistency | yes |

## Unit Tests (`tests/unit/`)

- Mirror the src layout: `tests/unit/core/test_attachment_service.py`, `tests/unit/api/`, ...
- Isolated: external APIs mocked/stubbed; no network, no live library
- Run: `uv run pytest tests/unit`; single test: `uv run pytest tests/unit/core/test_attachment_service.py::test_looks_like_pdf -v`
- Coverage gate matches CI: `uv run pytest tests/unit --cov=src/zotero_cli --cov-report=xml`
- Sonar coverage exclusions: `src/zotero_cli/cli/**` (presentation) and `core/interfaces.py` (Protocols only) — domain logic in `core/` carries the gate (`sonar-project.properties`)

## E2E Tests (`tests/e2e/`)

- Gated twice: not in `testpaths`, **and** require `ZOTERO_CLI_E2E=1` + `ZOTERO_CLI_E2E_LIBRARY_ID=<sandbox id>` (env-checked in `tests/e2e/conftest.py`)
- Write to the sandbox library — destructive-capable; run only on explicit human request
- `uv run scripts/test_runner.sh e2e` or direct pytest with env set

## Docs Tests (`tests/docs/`)

- Assert documentation consistency with the real parser: import `zotero_cli.cli.main` in-process (registers every command as a side effect), then check README table, `docs/commands/*.md`, `docs/help_specs/*.md`, repo structure
- `uv run pytest tests/docs`

## Typed Test Directories (mypy overrides)

- Strict `disallow_untyped_defs` currently: `tests.docs.*`, `tests.e2e.*`, `tests.unit.api.*`, `tests.unit.conftest`
- Migration in progress directory-by-directory (Issue #389); rest of `tests/` lenient (Issue #132)

## Quality Gates

**Local (`.pre-commit-config.yaml`, opt-in via `uv run pre-commit install --hook-type pre-commit --hook-type pre-push`):**
- pre-commit: `ruff check`, `ruff format --check`, `mypy .`, `bandit -r src/ -q` (all call `.venv/bin/` directly — hooks run in non-interactive shells)
- pre-push: `pytest tests/unit -q`

**CI (`.github/workflows/tests.yml`):**
- Main job: `uv sync --extra dev` → ruff check → ruff format check → mypy → bandit → `pytest tests/unit` with coverage → `pytest tests/docs` → SonarQube scan + quality gate (version read from `pyproject.toml`; skipped without SONAR_TOKEN, e.g. Dependabot)
- Runtime-only smoke install + pip-audit on runtime deps (optional/dev audit informational)
- `test-min-python` job: mypy `--python-version 3.11` + unit tests on Python 3.11
- Wheel-resolution matrix job per supported platform; Docker image build
- Not in CI: e2e (needs live credentials), pip-audit of dev deps informational only

## Fixtures & Conventions

- Shared fixtures in `tests/unit/conftest.py` (typed, strict)
- `filterwarnings = ["ignore::FutureWarning"]` set globally
- Tests use tmp paths and injected fakes per the ports/adapters design — services take gateway/repository doubles, no monkeypatching of internals required

---

*Testing analysis: 2026-11-28*
*Update when test structure or gates change*
