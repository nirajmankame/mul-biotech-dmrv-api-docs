# Mul Biotech Farms — dMRV Python REST API Architecture

**Document Status:** Proposed Architecture (Pending Technical Review & Approval)  
**Target Branch:** `api-architecture-v1` (isolated from `main` and `calculation-engine-v1`)  
**Repository Assessed:** `Mul-Biotech-dMRV-dashboard` (`main` @ `7356888`, `origin/dev` @ `93371dd`)  
**Engine Baseline:** `calculation_engine` (`ENGINE_VERSION = "v0.1.0"`)

---

## 1. Executive Summary

This document defines the proposed **Python REST API integration layer** for the Mul Biotech Farms Digital MRV (dMRV) platform. Its purpose is to connect five ecosystem components without duplicating calculation logic, modifying Razin's `calculation_engine`, altering the production static dashboard (`index.html`), or creating an unapproved independent database:

1. **Carbon Calculation Engine (Razin's workstream)** — `calculation_engine/` (`METH-001`, `METH-002`, `METH-003`).
2. **Environmental Monitoring & Evidence Management (Prerna's workstream)** — field surveys, lab reports, sensor/satellite feeds (`MBF-dMRV-SAT-001`), and supporting evidence artifacts.
3. **Mul OS Master Data Architecture** — canonical registry of projects, farms, plots, species, and organizations.
4. **Agri-GIS Dashboard** — spatial plot boundaries (`EPSG:4326` GeoJSON/KML) and geospatial analytics.
5. **Existing dMRV & Power BI Dashboards** — static web dashboard (`index.html`) and Power BI star schema (`data_model/star_schema_design.md`).

> **Approval Gate:** Per project governance, no full API implementation, database provisioning, or production dashboard modification will begin until this architecture is reviewed and approved by the technical lead, Razin, and Prerna.

---

## 2. Repository Assessment Summary

An assessment of `Mul-Biotech-dMRV-dashboard` establishes the current system baseline:

| Component | Current Location in Repo | Observed State | Integration Implication |
|---|---|---|---|
| **Calculation Engine** | `calculation_engine/` (`engine.py`, `records.py`, `export.py`, `validation/validator.py`, `calculators/`) | Python 3.10+ package (`v0.1.0`), file-based JSON records (`CALC-*.json`), 3 methodologies (`METH-001`–`003`) marked `DRAFT_PENDING_REVIEW`. | API wraps `engine.py` (`run_calculation`, `available_methodologies`) and `export.py` as an imported library—never re-implements formulas or modifies engine code. |
| **Existing Web Dashboard** | `index.html`, `.github/workflows/static.yml` | Single static HTML page on GitHub Pages (Tailwind CDN, Chart.js, Leaflet). Live Open-Meteo fetch; KPIs, trajectory chart, polygons, and ledger table (`#live-do-cell`) are hardcoded/simulated. | GitHub Pages cannot host Python. API must be hosted separately with CORS enabled; `index.html` remains untouched until API approval and phase-2 integration. |
| **Analytical Data Model** | `data_model/star_schema_design.md`, `dashboard_layer/metric_mapping.md`, `dashboard_layer/powerbi_architecture.md`, `.pbix` internals | Star schema (`fact_carbon_emission`, `dim_farm`, `dim_activity`, `dim_date`) and Power BI role model (`Admin`, `Validator`, `Farm Manager`). | API must project validated calculation outputs and monitoring observations into read-optimized views/endpoints aligned with the star schema. |
| **KPI & Framework Specs** | `kpi_dictionary_master_v1`, `kpi_dictionary/satellite_layer/README.md`, `mrv_framework/mrv_framework/carbon_engine` | 97 KPIs across 12 categories (`KPI-001` to `KPI-1107`); design specs `MBF-dMRV-CARBON-001` and `MBF-dMRV-SAT-001`. | API schemas should include `kpi_id` / provenance metadata so satellite, field, and carbon outputs map cleanly to the Master KPI Framework. |
| **Monitoring / Mul OS / Agri-GIS** | Not present in `Mul-Biotech-dMRV-dashboard` | External repositories/workstreams referenced in `README.md` and `HANDOVER.md`. | Defined in this architecture via explicit interface contracts to be confirmed with Prerna and platform owners. |

---

## 3. Architectural Principles & Constraints

1. **Zero Modification to Calculation Engine:** The API imports `calculation_engine.engine.run_calculation`, `available_methodologies`, `records.load_records`, and `export.export_records` as a read/execute dependency. All formulas, factor files, and validation rules remain owned by `calculation_engine/`.
2. **Engine Independence:** Per `HANDOVER.md`, the API depends on `calculation_engine`, never the reverse.
3. **No Independent Database Without Approval:** In Phase 1 (development/sandbox), the API uses an isolated local records path (`records_dir` outside the repo) and adapter interfaces. Persistent relational storage (PostgreSQL + PostGIS) will extend the approved **Mul OS / MRV shared database** rather than creating an unapproved shadow database (see `Database_Integration_Map.md`).
4. **Immutable Audit Trail & Honest Statuses:** Calculation records default to `QA_PENDING`, carry all engine `warnings` (such as `UNAPPROVED_FACTOR`, `DEFAULT_APPLIED`, `NO_STATED_UNCERTAINTY`), and are never overwritten. The API never strips warnings or claims third-party carbon credit verification.
5. **No Synthetic Records in Production:** Development/sample runs (`SAMPLE-OBS-*`, `CALC-000001..003` examples) are strictly isolated from production storage (`records_dir` separated by environment).
6. **Isolated Environments:** Development runs in an isolated Python virtual environment on a separate `api-*` branch, never on `main` (which auto-deploys to GitHub Pages via `.github/workflows/static.yml`).

---

## 4. High-Level System Architecture

```text
+-----------------------+     +----------------------------+     +-----------------------+
|  Prerna's Monitoring  |     |       Mul OS Master        |     |   Agri-GIS Dashboard  |
|  & Evidence Module    |     |     Data Architecture      |     |   (Spatial / GeoJSON) |
+-----------+-----------+     +-------------+--------------+     +-----------+-----------+
            |                               |                                |
            | HTTPS / JSON (Bearer JWT / Service Key)                        |
            v                               v                                v
+----------------------------------------------------------------------------------------+
|                        Mul Biotech dMRV Python REST API (FastAPI)                      |
|                                                                                        |
|  [ Security & Gateway Layer ]  JWT / OAuth2 + RBAC + Rate Limiting + Audit Logging     |
|  [ Validation & Schema Layer ] Pydantic v2 DTOs + Observation Normalization            |
|  [ Service / Orchestration ]                                                           |
|    ├── MasterDataAdapter      (Mul OS project/farm/plot/species sync & lookup)         |
|    ├── MonitoringService      (Observation intake & Prerna evidence reference linking) |
|    ├── CalculationService     (Wraps calculation_engine.engine.run_calculation)        |
|    ├── GovernanceQAService    (QA_PENDING -> QA_APPROVED / QA_REJECTED workflow)       |
|    ├── GISAdapter             (Plot polygons EPSG:4326, NDVI/satellite KPI attachment)  |
|    └── ReportingExportService (Wraps export.py CSV/JSON + Power BI / Dashboard feeds)  |
+-------------------+------------------------------------------------+-------------------+
                    |                                                |
                    | Python In-Process Import                       | SQLAlchemy / Adapter
                    v                                                v
+---------------------------------------+         +--------------------------------------+
|  Razin's Calculation Engine (v0.1.0)  |         |  Approved Persistence Layer          |
|  - validation/validator.py            |         |  - Dev: Isolated local storage/SQLite|
|  - calculators/ (METH-001..003)       |         |  - Prod (Pending Approval): Shared   |
|  - factor_loader.py & factors/*.json  |         |    Mul OS PostgreSQL + PostGIS +     |
|  - records.py & export.py             |         |    Object Storage (Evidence Files)   |
+---------------------------------------+         +------------------+-------------------+
                                                                     |
                                                                     v
                                                  +--------------------------------------+
                                                  |  Consumers (Read-Only / Role-Scoped) |
                                                  |  - Existing dMRV Web Dashboard       |
                                                  |  - Power BI (Star Schema Views)      |
                                                  |  - Agri-GIS Dashboard                |
                                                  +--------------------------------------+
```

---

## 5. Technology Stack Recommendation

| Layer | Choice | Rationale |
|---|---|---|
| **Web Framework** | **FastAPI** (Python 3.11+) | Explicitly recommended in `HANDOVER.md`; native OpenAPI/Swagger docs, async I/O, strict Pydantic validation, zero friction importing `calculation_engine`. |
| **ASGI Server** | **Uvicorn** (with Gunicorn workers in prod) | Standard production ASGI runner for FastAPI. |
| **Schema Validation** | **Pydantic v2** | Structural HTTP validation before passing flat observation dicts to `calculation_engine.validation.validator`. |
| **Data Access** | **Adapter Pattern** (`RecordsRepository` interface) | Allows Phase-1 file-backed `records_dir` (matching Razin's `records.py`) and Phase-2 SQLAlchemy/GeoAlchemy2 repository against the approved Mul OS database without changing API routes. |
| **Authentication** | **OAuth2 / OIDC JWT + Service-to-Service Tokens** | Aligns with `powerbi_architecture.md` roles (`Admin`, `Validator`, `Farm Manager`) and external module callers. |
| **Testing** | **pytest + httpx (`TestClient`)** | Matches `calculation_engine/tests/` (`pytest`) so engine + API tests run in one CI pipeline. |
| **Hosting (Future)** | Containerized service (Docker) on Render / Railway / Cloud Run / Azure App Service | Static GitHub Pages cannot execute Python; backend deploys independently from `index.html`. |

---

## 6. Module Communication Flows

### 6.1 Razin's Carbon Calculation Engine ↔ API

The API treats `calculation_engine` as an immutable domain core:

1. **Discovery (`GET /api/v1/methodologies`)**: Calls `available_methodologies()` and loads methodology metadata (`required_inputs`, `optional_inputs`, `output_units`, `status`) from `calculation_engine/methodologies/*/*.json` so clients (dashboards, Prerna's module) dynamically know what fields and units are required.
2. **Execution (`POST /api/v1/calculations`)**:
   - API validates authentication, user permissions for `project_id`, and JSON payload types via Pydantic.
   - API verifies `project_id` and `plot_id` (if applicable) against Mul OS Master Data (when integrated) and confirms `evidence_reference` resolves to a valid record in Prerna's Evidence Registry (or passes through with `MISSING_EVIDENCE` warning if optional per V1 rules).
   - API constructs the **flat observation dictionary** expected by `calculation_engine`:
     - Reserved keys: `observation_id`, `project_type`, `evidence_reference`, `units`.
     - Methodology-specific keys (e.g., `dbh`, `height`, `wood_density`, `soc_percent`).
   - API invokes `run_calculation(methodology_id, observation, records_dir=settings.RECORDS_DIR)`.
   - API inspects `outcome["status"]`:
     - `VALIDATION_FAILED` → HTTP `422 Unprocessable Entity` with structured `errors` (`MISSING_INPUT`, `INVALID_UNIT`, `OUT_OF_RANGE`, etc.) or `409 Conflict` if `DUPLICATE_OBSERVATION` is the error code.
     - `NO_CALCULATOR` → HTTP `501 Not Implemented` returning `outcome["validation"]`.
     - `QA_PENDING` → HTTP `201 Created` returning the full calculation record, `warnings`, and `result`.
3. **Read & Export (`GET /api/v1/calculations`, `GET /api/v1/exports`)**:
   - Reads stored calculation records via `load_records(records_dir)` (never mutating saved `CALC-*.json` files).
   - Generates CSV/JSON bundles via `export_records(records_dir, output_dir)` into an isolated temp/export directory, preserving Razin's `NOTICE` disclaimer and `_safe_text` formula neutralization.

### 6.2 Prerna's Environmental Monitoring & Evidence Management ↔ API

Because Prerna's module produces field surveys, lab soil analyses, sensor streams, and photographic/PDF evidence:

1. **Monitoring Observation Submission (`POST /api/v1/monitoring/observations`)**:
   - Prerna's module submits normalized field/lab/sensor observations tagged with provenance metadata (`source_type`: `sensor_observed`, `laboratory`, `satellite_derived`, `farmer_reported`, etc., per `CALCULATION_ENGINE.md` Section 6).
   - Optionally triggers calculation immediately (`auto_calculate: true`) or stages the observation for batch/manual calculation.
2. **Evidence Registration & Linking (`POST /api/v1/evidence`)**:
   - Prerna's Evidence Management service uploads or registers an evidence artifact (photo, lab PDF, field sheet) and receives an immutable `evidence_id` / `evidence_reference` URI + SHA-256 checksum.
   - Calculation payloads reference this `evidence_reference`, replacing ad-hoc strings like `"photo_plotA_2026-10-22.jpg"` with traceable metadata.
3. **Satellite & Environmental Telemetry (`POST /api/v1/monitoring/telemetry`, `GET /api/v1/monitoring/telemetry`)**:
   - Ingests time-series environmental readings (NDVI, EVI, NDWI from `MBF-dMRV-SAT-001`; soil moisture, dissolved O₂, weather) for dashboard charts and KPI tracking (`kpi_dictionary_master_v1`).

### 6.3 Mul OS Master Data ↔ API

1. **Canonical IDs**: Mul OS is the source of truth for `organization_id`, `project_id` (e.g., `MBF-DMRV-2026-001`), `farm_id`, `plot_id` (`PLOT-A`), `species`, and user-to-farm assignments.
2. **Sync Pattern**: The API resolves/caches read-only master data from Mul OS via REST/webhook sync (or shared DB views once approved) so calculations never proceed against non-existent or unauthorized `project_id` / `plot_id` values.

### 6.4 Agri-GIS Dashboard ↔ API

1. **Spatial Boundaries (`GET /api/v1/gis/plots`, `PUT /api/v1/gis/plots/{plot_id}/geometry`)**: Serves and validates `EPSG:4326` GeoJSON polygons (replacing the hardcoded polygons in `index.html`).
2. **Spatial Carbon & KPI Overlay (`GET /api/v1/gis/layers/carbon-stock`)**: Joins plot geometries with latest `METH-001` / `METH-002` / `METH-003` calculation records and `MBF-dMRV-SAT-001` vegetation indices so Agri-GIS can render carbon density (`tCO2e/ha`) maps.

### 6.5 Existing dMRV Web Dashboard & Power BI ↔ API

1. **dMRV Web Dashboard (`index.html`)**: Once approved in Phase 2, replaces hardcoded KPIs, Chart.js presets, Leaflet popups, and simulated `setInterval` ledger rows with authenticated calls to `/api/v1/dashboard/summary`, `/api/v1/dashboard/trajectory`, `/api/v1/gis/plots`, and `/api/v1/calculations`.
2. **Power BI Dashboard**: Consumes star-schema-aligned endpoints (`/api/v1/analytics/facts/emissions`, `/api/v1/analytics/dimensions/*`) or direct read-only SQL views mapped in `Database_Integration_Map.md`.

---

## 7. Proposed Project Folder Layout (For Phase 2 Implementation)

To keep the repository clean and preserve `calculation_engine/` untouched:

```text
Mul-Biotech-dMRV-dashboard/
├── calculation_engine/          # UNTOUCHED (Razin's core engine)
├── index.html                   # UNTOUCHED until Phase 2 approval
├── docs/api/                    # Phase 1 Architecture Deliverables (this folder)
└── api/                         # Phase 2 Python API service (proposed, pending approval)
    ├── pyproject.toml
    ├── .env.example
    ├── app/
    │   ├── main.py              # FastAPI app factory, CORS, lifespan, exception handlers
    │   ├── config.py            # Environment-isolated settings (dev/staging/prod)
    │   ├── core/                # Auth, RBAC, logging, rate limiting
    │   ├── schemas/             # Pydantic v2 request/response models
    │   ├── routers/             # methodologies, observations, calculations, evidence, gis, dashboard, analytics, qa
    │   ├── services/            # Engine bridge, QA workflow, export wrapper
    │   └── adapters/            # Mul OS, Prerna Monitoring, Agri-GIS, storage repositories
    └── tests/                   # Unit, integration, contract, and security tests
```

---

## 8. Open Coordination Items (Before Implementation)

1. **With Razin:** Confirm `records_dir` concurrency behavior (file-lock vs DB backing for `CALC-xxxxxx` sequential IDs under concurrent API requests) and confirm `QA_PENDING` → `QA_APPROVED` transition rules without modifying `calculation_engine/records.py`.
2. **With Prerna:** Finalize the observation intake JSON schema, provenance metadata fields, and evidence storage mechanism (S3/Azure Blob/Mul OS object store URI format for `evidence_reference`).
3. **With Mul OS / Infra Lead:** Confirm whether Mul OS already runs PostgreSQL/PostGIS and an OIDC/JWT identity provider, and obtain approval for schema extensions (`Database_Integration_Map.md`) and API hosting.
4. **With Domain Reviewers:** Track approval of `DRAFT_PENDING_REVIEW` methodologies (`METH-001`–`003`), `wood_density.json` (`FAC-005`), and `rules.json` sanity bounds before live reporting.
