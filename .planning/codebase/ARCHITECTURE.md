---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# Architecture

**Analysis Date:** 2026-11-28

## Pattern Overview

**Overall:** Hexagonal (Ports & Adapters) CLI application

**Key Characteristics:**
- Single console entry point (`zotero-cli`) with self-registering subcommands
- Domain core (`core/`) has zero outbound-framework imports; adapters live in `infra/`
- One dependency-injection point: `GatewayFactory`
- Dual backend: live Zotero Web API or offline local `zotero.sqlite`, selected behind the same ports
- Companion surfaces (read-only HTTP bridge, read-only MCP server) reuse the same core

Reference: `docs/ARCHITECTURE.md` (C4 context, layers, aggregation sequence, job-queue model).

## Layers

**CLI (presentation):**
- Purpose: argument parsing and user-facing I/O only
- Contains: one file per top-level noun in `src/zotero_cli/cli/commands/*_cmd.py` (`item`, `collection`, `report`, `import`, `search`, `schema`, `mcp`, `system`, `tag`, `storage`, `serve`, `init`), output formatting in `cli/presenters/`
- Depends on: `GatewayFactory` getters — commands never instantiate services/adapters directly
- Used by: console script `zotero_cli.cli.main:main`

**Core (domain):**
- Purpose: business logic and ports
- Contains: `core/interfaces.py` (Protocols/ABCs: `ZoteroGateway`, `ItemRepository`, `CollectionRepository`, `TagRepository`, `NoteRepository`, `AttachmentRepository`, `JobRepository`, `MetadataProvider`, `PDFResolver`, ...), models in `core/models.py` / `core/zotero_item.py`, config in `core/config.py`, exceptions in `core/exceptions.py`, one service per concern in `core/services/` (attachment, integrity, purge, tag, import, export, search, backup/restore, pdf finder, merge, duplicate, enrichment, metadata aggregator, job queue, ...)
- Depends on: nothing outward (stdlib + models only)
- Used by: infra adapters implement its ports; CLI/API/MCP call its services

**Infra (adapters):**
- Purpose: implement ports against real systems
- Contains: `zotero_api.py` (Web API), `sqlite_repo.py` (offline), 14 metadata API clients, file-format gateways (`bibtex_lib.py`, `ris_lib.py`, `*_csv_lib.py`), `mcp_server.py`, and the factories
- Depends on: `core/interfaces.py`, third-party SDKs
- Used by: everything through `GatewayFactory`

**API (secondary presentation):**
- Purpose: read-only FastAPI bridge (`zotero-cli serve`) over the same gateway
- Contains: `src/zotero_cli/api/main.py`, `api/routes/{items,collections,jobs}.py`, `api/dependencies.py`
- Depends on: `GatewayFactory.get_zotero_gateway()` at lifespan startup

## Dependency Injection

`src/zotero_cli/infra/factory.py` (`GatewayFactory`) is a thin facade delegating to four sub-factories in the same package:
- `repository_factory.py` (`RepositoryFactory`) - core gateway + narrow Item/Collection/Tag/Note/Attachment repositories
- `metadata_client_factory.py` (`MetadataClientFactory`) - external bibliographic clients + file-format import/export gateways
- `resolver_factory.py` (`ResolverFactory`) - PDF resolvers
- `service_factory.py` (`ServiceFactory`) - domain services

Adding a service/client = wire it into the owning sub-factory + one delegating method on `GatewayFactory`.

## Data Flow

**CLI command execution:**
1. User runs `zotero-cli <command>` → `src/zotero_cli/cli/main.py:main()` (version pre-flight, then argparse)
2. `CommandRegistry` (`cli/base.py`) has built the parser from self-registered `BaseCommand` subclasses (import of `cli/commands` triggers registration)
3. Command's `execute(args)` loads config (`core/config.py:get_config()`) and asks `GatewayFactory` for the service it needs
4. Service performs domain logic against ports; gateway adapter talks to Zotero Web API **or** sqlite (offline)
5. Results formatted by `cli/presenters/` (rich) and printed; machine-readable modes (`schema`, `ndjson`, `keys`) bypass rich

**Metadata enrichment (fan-out/merge):**
1. `enrichment_service.py` requests metadata for an item
2. `metadata_aggregator.py` fans out in parallel to configured providers (see `INTEGRATIONS.md`)
3. Results deduplicated/merged into one `ResearchPaper`
4. Caller writes selected fields back (subject to offline read-only guard)

**Background jobs (serve):**
- Job queue persisted via `sqlite_job_repo.py`, executed per the model in `docs/ARCHITECTURE.md` ("Background Job Queue", Issue #150); status exposed on `/jobs` routes

**State Management:**
- No server-side state of its own; the Zotero library (remote or local sqlite) is the source of truth
- Local caches/checkouts under `storage_path` managed by `storage_service.py`

## Key Abstractions

**Port (Protocol/ABC):**
- Purpose: contract every adapter must satisfy
- Examples: `ZoteroGateway`, `ItemRepository`, `MetadataProvider` (+`SearchableMetadataProvider`, `CountableMetadataProvider`), `BibtexGateway`, `RisGateway`, `*CsvGateway`, `PDFResolver`, `FullTextProvider` — all in `src/zotero_cli/core/interfaces.py`
- Pattern: ports & adapters; adapters registered only via factories

**Command:**
- Purpose: one CLI noun with args + execution
- Examples: `cli/commands/item_cmd.py`, `collection_cmd.py`, ...
- Pattern: Command pattern via `BaseCommand` ABC + `CommandRegistry.register` decorator

**Service:**
- Purpose: one domain concern per module
- Examples: `core/services/import_service.py`, `integrity_service.py`, `merge_service.py`
- Pattern: plain classes assembled by `ServiceFactory`; dependencies injected as ports

**Strategy:**
- Purpose: pluggable file-format import behavior
- Examples: `core/strategies.py`, selected by extension/header via `get_file_import_strategy()`
- Pattern: strategy registry

**Domain exception hierarchy:**
- Purpose: user-actionable failures
- Examples: `ZoteroCliError` base; `UsageError`, `NotFound`, `AuthError`, `Unavailable`, `Conflict`, `PartialFailure`, `ConfigurationError`, `OfflineReadOnly`, `AmbiguousCollectionError`, `ImportParseError`, `RetryableError` in `core/exceptions.py`

## Entry Points

**Console script:** `zotero-cli` → `src/zotero_cli/cli/main.py:main()` (pyproject `[project.scripts]`; also `python -m zotero_cli.cli.main`)
**HTTP bridge:** `serve_cmd.py` → uvicorn serving `src/zotero_cli/api/main.py:app`
**MCP server:** `mcp_cmd.py` → `src/zotero_cli/infra/mcp_server.py` (stdin/stdout, lazy `mcp` import)

## Error Handling

**Strategy:** typed domain exceptions bubble to the CLI boundary, translated to stderr + exit codes
**Patterns:**
- Services raise `ZoteroCliError` subclasses; `cli/main.py` catches at top level
- `cli/notify.py:stderr_notify` keeps stdout clean for piping/`ndjson` (machine-readable modes)
- HTTP layer maps 4xx/5xx and Rate-Limit/Retry-After into `NotFound`/`AuthError`/`Unavailable`/`Conflict`/`RetryableError` (`infra/http_client.py`)
- Offline mode raises `OfflineReadOnly` on any write attempt

## Cross-Cutting Concerns

**Logging:** `core/logging_config.py` central config; `stderr_notify`/`notify_or_log` route notices
**Output:** rich everywhere in interactive paths; `--format schema|ndjson|keys` for scripts; `cli/presenters/` isolates formatting
**Resilience:** tenacity retry with Retry-After-aware 429 policy (`MAX_RATE_LIMIT_RETRIES = 2`), per-host throttle, shared User-Agent (`core/utils/`)
**Safety boundaries:** `tests/e2e`, `zotero-cli serve`, and `mcp serve` require explicit human invocation (see root `CLAUDE.md` "Agent safety boundaries"); read-only posture for anything that exposes the library
**Versioning:** SemVer per `docs/COMPATIBILITY.md`; version lives in both `pyproject.toml` and `src/zotero_cli/__init__.py`; SonarQube follows `pyproject.toml`

---

*Architecture analysis: 2026-11-28*
*Update when major patterns change*
