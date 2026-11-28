---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Technology Stack

**Analysis Date:** 2026-11-28

## Languages

**Primary:**
- Python >=3.11.5 (`requires-python` in `pyproject.toml`) - all application code under `src/zotero_cli/`
- Python 3.14 - pinned via `.python-version` for development, CI's main job, release binaries and the Docker image

**Secondary:**
- TOML - project config (`pyproject.toml`), user config (`config.toml.example`)
- YAML - CI workflows (`.github/workflows/`), pre-commit config
- Bash / PowerShell - install scripts (`install.sh`, `install.ps1`), hook scripts

## Runtime

**Environment:**
- Python 3.11.5+ at runtime (enforced by `verify_environment()` pre-flight in `src/zotero_cli/cli/main.py` before any dependency import)
- No Node.js, no browser runtime

**Package Manager:**
- [uv](https://docs.astral.sh/uv/) - all dependency management; `uv.lock` is the committed source of truth
- `uv sync --extra dev` creates `.venv/` and installs the project editable
- Build backend: setuptools >=77 (`[build-system]` in `pyproject.toml`)

## Frameworks

**Core:**
- FastAPI >=0.109 - local read-only HTTP bridge (`zotero-cli serve`, `src/zotero_cli/api/`)
- uvicorn >=0.27 - ASGI server for the FastAPI app
- requests >=2.33 - Zotero Web API and all external metadata HTTP calls
- httpx >=0.27 - async HTTP where needed
- rich >=13.7 - all terminal output (tables, panels, progress, markup)
- argparse (stdlib) - CLI argument parsing (no third-party CLI framework)

**Testing:**
- pytest >=9.0.3 - unit, e2e and docs tests (markers: `unit`, `e2e`, `docs`)
- pytest-cov >=4.1.0 - coverage (CI runs `--cov=src/zotero_cli`)

**Build/Dev:**
- ruff - lint (`check`) + format, line-length 100, target py311
- mypy >=1.5 - strict typing over `src/` (`disallow_untyped_defs = true`)
- bandit >=1.7.5 - security SAST over `src/`
- pre-commit >=3.6 - mechanical gate (`.pre-commit-config.yaml`)
- PyInstaller >=6.22 (`release` dependency group) - standalone binaries

## Key Dependencies

**Critical:**
- `requests` - every outbound API call (Zotero + metadata providers) goes through `src/zotero_cli/infra/http_client.py` / `base_api_client.py`
- `tenacity` - retry/backoff policy, including Retry-After-aware 429 handling (rate-limit policy, Issue #420)
- `bibtexparser` 2.x + `bxc` - BibTeX parse and LaTeX-to-Unicode normalisation on import (Issue #531)
- `rispy` - RIS import/export
- `rapidfuzz` - fuzzy matching (duplicate detection, merge service)
- `pdfminer.six` - PDF text extraction for `--format md` export and MCP `get_item_text` (replaced markitdown, Issue #403)
- `defusedxml` - safe XML parsing of PubMed responses
- `mcp` (optional extra `mcp`) - read-only MCP server (`zotero-cli mcp serve`), lazily imported only in `src/zotero_cli/infra/mcp_server.py`

**Infrastructure:**
- toml / PyYAML - config and data-file handling
- beautifulsoup4 - HTML scraping where a provider lacks a clean API
- arxiv - arXiv API client wrapper
- pygments - syntax highlighting in output

## Configuration

**Environment:**
- User config at `~/.config/zotero-cli/config.toml` (Linux/macOS) or `%APPDATA%\zotero-cli\config.toml` (Windows); see `config.toml.example`
- Keys: `api_key`, `library_id`, `library_type` (`user`/`group`), `user_id`, optional `database_path` (offline mode), `storage_path`, optional provider keys (`semantic_scholar_api_key`, `core_api_key`, `openalex_api_key`, `ncbi_api_key`), `unpaywall_email`
- `--config` flag overrides the config path; `--offline` switches to the local sqlite adapter
- Env vars: `ZOTERO_CLI_E2E` + `ZOTERO_CLI_E2E_LIBRARY_ID` gate e2e tests; `ZOTERO_CLI_E2E` etc. per `tests/e2e/conftest.py`

**Build:**
- `pyproject.toml` - single source for metadata, deps, ruff/mypy/pytest/coverage config
- `uv.lock` - exact resolved versions (commit alongside any dep change)
- `sonar-project.properties` - SonarQube scan config; version follows `pyproject.toml` through CI
- `Dockerfile` + `packaging/` - image and release binary packaging

## Platform Requirements

**Development:**
- macOS / Linux / Windows (classifiers assert all three)
- uv (will download the pinned 3.14 interpreter automatically)
- Python 3.11 needed for CI's `test-min-python` job (`mypy --python-version 3.11` + unit tests)

**Production:**
- Distributed on PyPI as **`zotero-command-line`** (the `zotero-cli` PyPI name belongs to an unrelated 2016 project); command/import name stays `zotero-cli`/`zotero_cli`
- Publishing is tag-triggered: pushing `vX.Y.Z` must match `pyproject.toml` version exactly
- PyInstaller binaries per platform (CI release job), Docker image

---

*Stack analysis: 2026-11-28*
*Update after major dependency changes*
