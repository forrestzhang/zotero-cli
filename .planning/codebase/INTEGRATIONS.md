---
last_mapped_commit: 0dae8a760689714fc96c11ffea0180a36127455c
last_mapped_at: 2026-11-28
---
# External Integrations

**Analysis Date:** 2026-11-28

## Zotero

**Zotero Web API (primary):**
- Adapter: `src/zotero_cli/infra/zotero_api.py` (implements `ZoteroGateway` from `src/zotero_cli/core/interfaces.py`)
- Auth: personal API key from user config (`[zotero] api_key`), library targeted by `library_id` + `library_type` (`user`/`group`)
- All HTTP via shared `src/zotero_cli/infra/http_client.py` (tenacity retry, Retry-After-aware 429 handling, notify hooks)

**Zotero local database (offline mode):**
- Adapter: `src/zotero_cli/infra/sqlite_repo.py` (+ `sqlite_searches.py`, `sqlite_shadow.py`, `sqlite_job_repo.py`)
- Activated by `--offline` with `database_path` pointing at `zotero.sqlite` in the Zotero data directory
- Read-only posture: `OfflineReadOnly` exception in `src/zotero_cli/core/exceptions.py` guards write attempts

## External Metadata APIs

All clients live in `src/zotero_cli/infra/*_api.py`, extend `src/zotero_cli/infra/base_api_client.py` (`BaseAPIClient`: rate-limit policy with max 2 waits on 429, Retry-After parsing, per-host throttle via `core/utils/host_throttle.py`, shared user-agent), and are wired through `GatewayFactory`/`MetadataClientFactory` (`src/zotero_cli/infra/factory.py`, `metadata_client_factory.py`).

| Provider | Client | API key needed | Aggregator member |
|----------|--------|----------------|-------------------|
| arXiv | `arxiv_lib.py` (uses `arxiv` pkg) | no | yes |
| CrossRef | `crossref_api.py` | no (polite pool via `unpaywall_email`) | yes |
| Semantic Scholar | `semantic_scholar_api.py` | optional key | yes |
| OpenAlex | `openalex_api.py` | optional key | yes |
| PubMed/NCBI | `pubmed_api.py` (defusedxml) | optional key | yes |
| Unpaywall | `unpaywall_api.py` | requires contact email | yes |
| DBLP | `dblp_api.py` | no | yes |
| HAL | `hal_api.py` | no | yes |
| ERIC | `eric_api.py` | no | yes |
| zbMATH | `zbmath_api.py` | no | yes |
| INSPIRE-HEP | `inspire_hep_api.py` | no | yes |
| BDTD | `bdtd_api.py` | no | yes |
| DOAJ | `doaj_api.py` | no | yes |
| CORE | `core_api.py` | **required** (free key, 3k req/month cap) | **no** — standalone `GatewayFactory.get_core_client()` only (Issue #190) |

- `MetadataAggregatorService` (`src/zotero_cli/core/services/metadata_aggregator.py`) fans out to configured providers in parallel and merges results into a single `ResearchPaper` (`src/zotero_cli/core/models.py`); enrichment flow documented in `docs/ARCHITECTURE.md` ("Data Flow: Metadata Aggregation")

## File-Format Gateways

- BibTeX: `bibtex_lib.py` (bibtexparser 2) + `bxc_formatter.py` (LaTeX→Unicode)
- RIS: `ris_lib.py` (rispy)
- CSV dialects: `canonical_csv_lib.py`, `ieee_csv_lib.py`, `springer_csv_lib.py`
- Strategy-selected by `GatewayFactory.get_file_import_strategy()`; strategy registry in `src/zotero_cli/core/strategies.py`

## Local HTTP Bridge (serve)

- FastAPI app: `src/zotero_cli/api/main.py`; routers in `src/zotero_cli/api/routes/` (`items.py`, `collections.py`, `jobs.py`)
- Read-only over the live library; binds loopback by default
- Remote bind requires `--allow-remote` **and** a bearer token (hmac/IP Guards in `api/main.py`, v2.8.12)
- Background job queue surfaced at `/jobs` (`sqlite_job_repo.py`, execution model in `docs/ARCHITECTURE.md`)

## MCP Server (AI clients)

- `src/zotero_cli/infra/mcp_server.py`, optional `mcp` extra, run via `zotero-cli mcp serve`
- Transport: stdin/stdout (started by the user's AI client config, never by automation)
- Read-only tools over the library; PDF fulltext via `attachment_service.py::get_fulltext`

## PDF Resolution

- `PDFResolver` protocol (`src/zotero_cli/core/interfaces.py`); resolvers in `src/zotero_cli/core/services/resolvers/`, wired by `src/zotero_cli/infra/resolver_factory.py`
- `pdf_finder_service.py` locates open-access PDFs during enrichment

## Outbound HTTP Conventions

- Polite pool: user's `unpaywall_email` sent as contact to CrossRef/OpenAlex/NCBI
- Shared User-Agent string (`core/utils/user_agent.py`)
- Host-level throttle shared across providers (`core/utils/host_throttle.py`)

---

*Integrations analysis: 2026-11-28*
*Update when providers or transport rules change*
