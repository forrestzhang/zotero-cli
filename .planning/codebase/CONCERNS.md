---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Code Concerns

**Analysis Date:** 2026-11-28

## Known Technical Debt

**Test-suite typing migration (Issues #132, #389):**
- `src/` is fully strict-typed but most of `tests/` is not (~2,000 unannotated test functions)
- Managed via per-directory mypy overrides; typed dirs move into the strict override as completed
- Watch-out: new test files outside the already-strict dirs silently allow untyped defs

**Legacy/partially-covered services:**
- Sonar coverage excludes `src/zotero_cli/cli/**` and `core/interfaces.py` from the gate; a few legacy services are also excluded (see `sonar-project.properties` comments) — changes there get less automated verification than `core/` services

**Offline mode schema coupling (`infra/sqlite_repo.py` + `sqlite_searches.py` + `sqlite_shadow.py`):**
- Reads Zotero's internal `zotero.sqlite` schema directly; Zotero schema changes can break offline mode with no contract test against upstream
- Read-only posture is enforced in code (`OfflineReadOnly`), but the schema itself is an undocumented external contract

## Security Posture

- Strong baseline: bandit SAST in the commit gate + CI, pip-audit in CI, private advisory reporting (`SECURITY.md`), defusedxml for untrusted XML, no secrets in repo (root `CLAUDE.md` documents a purged history of leaked secrets in `scratch/` — keep it that way; auth material must come from env vars at runtime)
- `scratch/` is gitignored/excluded from mypy and has held live plaintext secrets historically — treat anything not freshly written as untrusted
- `serve` and `mcp serve` expose the live library: loopback-only by default, `--allow-remote` requires bearer token (v2.8.12); both plus `tests/e2e` are "explicit human invocation only" per `CLAUDE.md` — never wire them into hooks/automation

## Fragile Areas

**Version triple-sync:** version must match across `pyproject.toml`, `src/zotero_cli/__init__.py`, and the `vX.Y.Z` git tag (PyPI publish job reads the tag; Sonar reads pyproject). Drift breaks release or Sonar gate.
**PyPI name trap:** published as `zotero-command-line` but command/import are `zotero-cli`/`zotero_cli` — renaming anything by "consistency" breaks installs.
**Doc consistency net:** `tests/docs` asserts README/commands/help-specs against the live parser — CLI arg changes without doc updates fail CI (good), but only after the fact; keep the three doc trees in the same PR.
**MCP/serve lazy imports:** `mcp` extra is lazily imported in `infra/mcp_server.py`; base install must never import it eagerly or runtime-only installs break (CI smoke test covers this).

## Performance Notes

- Enrichment fans out to up to 14 external APIs; per-host throttle (`core/utils/host_throttle.py`) + Retry-After-aware 429 policy bound the wait (never > 2 waits per request), but a cold full-library enrichment remains network-bound by design
- PDF extraction via pdfminer.six is CPU-bound on large PDFs (accepted after Issue #403 trade-off: correctness/size over markitdown convenience)

## Process Concerns

- Zero TODO/FIXME markers in `src/` (verified by grep) — debt tracking lives entirely in GitHub Issues; anything spotted must become an issue, not a comment
- Status narration is banned in docs (see `docs/archive/README.md` history); quality-gate verdicts must be freshly run, never asserted
- Upstream-vs-fork note (this working copy): planning artifacts (`.planning/`, `AGENTS.md`) live on the fork's `main` and must be stripped from PR branches via `git rebase --onto upstream/main main <feature>` before opening PRs upstream

---

*Concerns analysis: 2026-11-28*
*Update when new debt or risks are identified*
