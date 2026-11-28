---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Code Conventions

**Analysis Date:** 2026-11-28

## Language & Typing

- Python 3.11.5+ syntax; target py311 for ruff, 3.14 for mypy/CI-main
- **Strict typing in `src/`**: `disallow_untyped_defs = true`, `warn_return_any = true` (`[tool.mypy]` in `pyproject.toml`) — every function in `src/` is fully annotated
- `tests/` lenient by exception (`tests.*` override); typed directories migrate in one-by-one (`tests.docs.*`, `tests.e2e.*`, `tests.unit.api.*`, `tests.unit.conftest` already strict — Issue #389)

## Style & Lint

- ruff with `F, E, W, I` rules; `E501` ignored (formatter owns line length); line-length 100
- isort with `known-first-party = ["zotero_cli"]`
- Format enforced by `ruff format --check` (CI + pre-commit); `.git-blame-ignore-revs` absorbs the format commit
- Imports in entry modules deliberately out of order with `# noqa: E402` where pre-flight checks must precede imports (`cli/main.py`)

## Naming

- Modules `snake_case`; layer suffixes: `*_cmd.py` (CLI), `*_service.py` (domain), `*_api.py` / `*_lib.py` (adapters), `*_factory.py` (DI)
- Ports: `*Repository`, `*Gateway`, `*Provider`, `*Resolver`; factory getters: `get_<thing>()`
- Classes PascalCase; constants UPPER_SNAKE (e.g. `MAX_RATE_LIMIT_RETRIES`)

## Documentation

- Docstrings on every public class and method (ABCs in `core/interfaces.py` document contracts method-by-method)
- **Comments carry issue references**: decisions cite the driving GitHub issue inline — `# Offline mode... (Issue #403)`, `# ... never more than this long (Issue #420)`
- `pyproject.toml` comments explain non-obvious packaging/history decisions (e.g. PyPI name `zotero-command-line`, pdfminer.six vs markitdown)

## Error Handling

- Raise `ZoteroCliError` subclasses from `core/exceptions.py` (`NotFound`, `AuthError`, `Unavailable`, `Conflict`, `PartialFailure`, `ConfigurationError`, `UsageError`, `OfflineReadOnly`, ...); never bare `Exception`
- CLI boundary (`cli/main.py`) catches and prints; stdout stays clean for machine-readable modes (notices go to stderr via `cli/notify.py:stderr_notify`)
- HTTP adapters translate status codes/Retry-After into typed exceptions (`infra/http_client.py`, `base_api_client.py`)

## Architectural Rules (enforced by review, `tests/docs`, and Sonar structure)

- `cli/` never imports `infra/` adapters directly — always `GatewayFactory.get_*()`
- `core/` imports nothing from `cli/`, `infra/`, or `api/` (dependency rule of the hexagon)
- One service per concern; new services wire into the owning sub-factory + one `GatewayFactory` delegate
- New metadata providers: aggregator member by default; strict-rate-limit/opt-in providers get a standalone getter instead (Issue #190 precedent: `core_api.py`)
- CLI arg/workflow changes must update `README.md` command table + `docs/commands/*.md` + `docs/help_specs/*.md` (asserted by `tests/docs`)
- Deliberate no-comment markers: zero `TODO`/`FIXME`/`HACK`/`XXX` in `src/` (grep-verified) — debt lives in GitHub Issues with the `type:`/`prio:`/`comp:` label taxonomy

## Versioning & Commits

- SemVer (`docs/COMPATIBILITY.md`); version in **both** `pyproject.toml` and `src/zotero_cli/__init__.py` (must match; SonarQube follows pyproject)
- Commit style: `type(scope): description (Issue #ID)`
- Branch naming: `feat/<issue-id>-<slug>`, `fix/...`, `chore/...`
- Full pre-commit gate before any commit: `ruff check .`, `ruff format --check .`, `mypy .`, `bandit -r src/`, pip-audit, `pytest tests/unit`

## Secrets & Safety

- No secret material in code, config examples, or scratch areas; scripts read auth from env at runtime (root `CLAUDE.md` "Repository notes")
- Security policy: private GitHub advisory reporting (`SECURITY.md`), bandit SAST in gate, pip-audit in CI

---

*Conventions analysis: 2026-11-28*
*Update when style or architectural rules change*
