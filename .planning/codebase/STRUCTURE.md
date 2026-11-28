---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Project Structure

**Analysis Date:** 2026-11-28

## Root Layout

```
zotero-cli/
├── pyproject.toml            # metadata, deps, ruff/mypy/pytest/coverage config
├── uv.lock                   # exact resolved versions (source of truth)
├── .python-version           # pins 3.14 for dev/CI/binaries/Docker
├── .pre-commit-config.yaml   # ruff + ruff format + mypy + bandit (commit), unit tests (push)
├── sonar-project.properties  # SonarQube scan + coverage exclusions
├── config.toml.example       # user-config template
├── Dockerfile                # container packaging
├── install.sh / install.ps1  # installers
├── MANIFEST.in
├── packaging/                # release-binary packaging assets
├── scripts/                  # test_runner.sh [unit|e2e|docs|all], release helpers
├── src/zotero_cli/           # the package (see below)
├── tests/                    # unit/ e2e/ docs/ (see TESTING.md)
├── docs/                     # user + contributor docs, command specs
└── .planning/                # GSD planning (fork-local, git-excluded here)
```

## Source Tree (`src/zotero_cli/`)

**`cli/` — presentation (argparse + I/O only)**
- `main.py` - entry point: `verify_environment()` pre-flight, parser build, top-level error handling
- `base.py` - `BaseCommand` ABC + `CommandRegistry` (self-registration via decorator)
- `commands/` - one file per top-level noun: `item_cmd.py`, `collection_cmd.py`, `report_cmd.py`, `import_cmd.py`, `search_cmd.py`, `schema_cmd.py`, `mcp_cmd.py`, `system_cmd.py`, `tag_cmd.py`, `storage_cmd.py`, `serve_cmd.py`, `init_cmd.py`; item helpers split into `item_args.py`, `item_annotations.py`, `item_inspect.py`
- `presenters/` - rich/machine-readable output formatting
- `flags.py`, `notify.py` - shared flag builders, stderr notification

**`core/` — domain (no outward dependencies)**
- `interfaces.py` - every port: `ZoteroGateway`, `ItemRepository`, `CollectionRepository`, `TagRepository`, `NoteRepository`, `AttachmentRepository`, `JobRepository`, `MetadataProvider` family, file-format gateways, `PDFResolver`, `FullTextProvider`
- `models.py`, `zotero_item.py` - domain models (`ResearchPaper`, ...)
- `config.py` - `ZoteroConfig` loading (`~/.config/zotero-cli/config.toml`)
- `exceptions.py` - `ZoteroCliError` hierarchy
- `strategies.py` - file-format import strategies
- `runtime.py`, `annotations.py`, `logging_config.py`
- `utils/` - cross-cutting helpers (`host_throttle.py`, `retry_after.py`, `user_agent.py`, `notify.py`)
- `services/` - one service per concern: `attachment_service.py`, `integrity_service.py`, `purge_service.py`, `tag_service.py`, `import_service.py`, `export_service.py`, `search_service.py`, `backup_service.py`, `restore_service.py`, `pdf_finder_service.py`, `enrichment_service.py`, `metadata_aggregator.py`, `merge_service.py`, `duplicate_service.py`, `collection_service.py`, `storage_service.py`, `transfer_service.py`, `job_queue_service.py`, `sandbox_service.py`, `verify_service.py`, `diagnostics_service.py`, `agent_tools.py`, `resolvers/`
- `templates/` - embedded templates for export/report output

**`infra/` — adapters**
- Gateways: `zotero_api.py` (Web API), `sqlite_repo.py` + `sqlite_searches.py` + `sqlite_shadow.py` + `sqlite_job_repo.py` (offline mode)
- Metadata clients: `base_api_client.py`, `http_client.py` (shared transport/retry), `arxiv_lib.py`, `crossref_api.py`, `semantic_scholar_api.py`, `openalex_api.py`, `pubmed_api.py`, `unpaywall_api.py`, `dblp_api.py`, `hal_api.py`, `eric_api.py`, `zbmath_api.py`, `inspire_hep_api.py`, `bdtd_api.py`, `core_api.py`, `doaj_api.py`
- File formats: `bibtex_lib.py`, `bxc_formatter.py`, `ris_lib.py`, `canonical_csv_lib.py`, `ieee_csv_lib.py`, `springer_csv_lib.py`
- `mcp_server.py` - read-only MCP server (lazy `mcp` import)
- Factories: `factory.py` (`GatewayFactory` facade) + `repository_factory.py`, `metadata_client_factory.py`, `resolver_factory.py`, `service_factory.py`
- `config_resolution.py`, `repositories.py`

**`api/` — FastAPI bridge (`serve`)**
- `main.py` - app, lifespan (config + gateway init), loopback bind / bearer-token guards
- `routes/` - `items.py`, `collections.py`, `jobs.py`
- `dependencies.py` - singleton gateway/service injection

## Tests (`tests/`)

- `unit/` - 177 test files, isolated logic tests (mirrors src layout, e.g. `tests/unit/core/test_attachment_service.py`)
- `e2e/` - 13 files, hit live APIs/Zotero; opt-in via `ZOTERO_CLI_E2E=1` + `ZOTERO_CLI_E2E_LIBRARY_ID`
- `docs/` - 3 files asserting README/docs/help-spec consistency with the real parser

## Docs (`docs/`)

- `ARCHITECTURE.md` - C4 + layers + aggregation sequence + job queue
- `commands/*.md`, `help_specs/*.md` - per-command docs asserted by `tests/docs`
- `COMPATIBILITY.md` (SemVer), `CONTRIBUTING.md` (gates/process), `DOC_CONSISTENCY_PROTOCOL.md`
- `archive/` - retired status docs, historical only

## Naming Conventions

- Modules: `snake_case.py`; domain term + `_service.py` / `_api.py` / `_lib.py` / `_cmd.py` suffix by layer
- Ports named as nouns (`*Repository`, `*Gateway`, `*Provider`, `*Resolver`); adapters match their port's file stem
- Factory getters: `get_<thing>()` (`get_search_service`, `get_openalex_client`)

---

*Structure analysis: 2026-11-28*
*Update when directories change materially*
