# Mul Biotech Farms — dMRV Database Integration Map

**Document Status:** Proposed Integration Map (Pending Database & Technical Approval)  
**Policy Compliance:** **No independent production database will be created without explicit architectural approval.**

---

## 1. Governance & Persistence Strategy

### 1.1 Current State in Repository
1. **Razin's `calculation_engine` (`v0.1.0`):** File-based persistence via `records.py` writing immutable `CALC-xxxxxx.json` files to `records_dir` (`calculation_engine/calculation_records/` by default), plus derived exports via `export.py` (`calculation_records.json`, `calculation_records.csv`, `calculation_results.csv`).
2. **Power BI Star Schema (`data_model/star_schema_design.md`):** Defines an analytical schema with `fact_carbon_emission`, `dim_farm`, `dim_activity`, and `dim_date`, consumed by Power BI (`dashboard_layer/metric_mapping.md`).
3. **Mul OS Master Data & Prerna's Monitoring Module:** External master/operational stores not yet included in `Mul-Biotech-dMRV-dashboard`.

### 1.2 Phased Storage Approach (Zero Shadow-DB Policy)

| Environment | Storage Mechanism | Purpose | Approval Required? |
|---|---|---|---|
| **Phase 1: Isolated Dev / Sandbox** | Isolated local `records_dir` outside Git repo (`./.local_dev/records/`) + optional ephemeral SQLite for API metadata tests | Validate API contracts with Razin & Prerna without touching production or committing synthetic records. | No (local dev only) |
| **Phase 2: Staging & Production (Proposed)** | **Schema extension (`dmrv` schema) inside the existing approved Mul OS PostgreSQL + PostGIS database** + existing object storage for evidence files | Single source of truth linking Mul OS master IDs, Prerna's monitoring/evidence, Razin's immutable calculation records, Agri-GIS geometries, and Power BI SQL views. | **Yes — requires Mul OS DB owner approval before provisioning** |

---

## 2. Logical Entity & Schema Mapping Across Workstreams

```text
Mul OS Master Data (Canonical Owner)
  ├── organization / project (project_id: e.g. MBF-DMRV-2026-001)
  ├── farm (farm_id) ──────────────────────────► Power BI: dim_farm
  ├── plot (plot_id, EPSG:4326 geometry) ──────► Agri-GIS Dashboard
  └── species_catalog (species)

Prerna's Monitoring & Evidence Workstream
  ├── monitoring_observations (observation_id, source_type, payload, units)
  ├── environmental_telemetry (plot_id, kpi_id, metric_name, value, recorded_at)
  └── evidence_artifacts (evidence_id, sha256, storage_uri, artifact_type)

Razin's Carbon Calculation Engine (Immutable Audit Core)
  └── calculation_records (calculation_id: CALC-xxxxxx, methodology_id,
      methodology_version, engine_version, input_observation_ids,
      input_values, formula, factors_used, result, unit, uncertainty,
      warnings, status='QA_PENDING', calculated_at)
        │
        ├──► qa_review_log (review_id, calculation_id, reviewer_id, decision, reviewed_at)
        └──► Power BI Analytical Views (star_schema_design.md)
               ├── fact_carbon_emission
               ├── dim_farm
               ├── dim_activity
               └── dim_date
```

---

## 3. Canonical Data Mapping Tables

### 3.1 Master Data Alignment (Mul OS ↔ Calculation Engine ↔ Star Schema)

| Concept | Mul OS Canonical Key | Calculation Engine Field (`METH-001`..`003`) | Star Schema (`star_schema_design.md`) | Agri-GIS Property |
|---|---|---|---|---|
| Project | `mul_os.projects.project_id` (`MBF-DMRV-2026-001`) | `observation["project_id"]` | Filter/attribute (recommended extension to `dim_farm` / `dim_project`) | `properties.project_id` |
| Farm | `mul_os.farms.farm_id` | Derived from `project_id` / `plot_id` via Mul OS lookup | `dim_farm.farm_id`, `farm_name`, `location`, `farmer_name` | `properties.farm_id` |
| Plot / Zone | `mul_os.plots.plot_id` (`PLOT-A`) | `observation["plot_id"]` (`METH-001`, `METH-003`) or `sample_id` (`METH-002`) | Grain extension (`plot_id` on fact or `dim_plot`) | `feature.id` / `properties.plot_id` + `geometry` (`EPSG:4326`) |
| Activity / Methodology | `mul_os.activities.activity_id` | `methodology_id` (`METH-001`, `METH-002`, `METH-003`) + `project_type` | `dim_activity.activity_id`, `activity_type`, `category` | `properties.project_type` |
| Observation Date | `collected_at` / `monitoring_date` | `monitoring_date` / `sampling_date` / `calculated_at` | `dim_date.date_id`, `date`, `month`, `year` | `properties.observed_at` |

### 3.2 Prerna's Monitoring & Evidence ↔ Calculation Engine Mapping

| Prerna Workstream Field | Target in Engine / API | Validation & Provenance Rule |
|---|---|---|
| `observation_id` | `observation["observation_id"]` | Must be unique per `(methodology_id, methodology_version, engine_version)` (`records.used_observation_ids`). |
| `source_type` | Stored in `monitoring_observations` provenance table | Must be one of: `sensor_observed`, `laboratory`, `satellite_derived`, `weather_provider`, `farmer_reported`, `modelled`, `calculated`, `ai_inferred` (`CALCULATION_ENGINE.md` §6). |
| `evidence_id` / `storage_uri` | `observation["evidence_reference"]` | Resolves to `evidence_artifacts` (with SHA-256 hash). Missing value triggers `MISSING_EVIDENCE` warning in V1. |
| `units` map | `observation["units"]` | Must match `CHECKABLE_UNITS` (`%`, `g/cm3`, `cm`, `m`, `ha`, `count`)—API never auto-converts unless explicitly approved. |
| `lab_uncertainty_percent` | `observation["lab_uncertainty_percent"]` (`METH-002`) | Passed directly to `build_uncertainty()`. |
| Satellite / sensor metrics (`NDVI`, `EVI`, `NDWI`, `DO`) | `environmental_telemetry` (`kpi_id` from `kpi_dictionary_master_v1`) | Powers Monitoring Dashboard and Agri-GIS overlays; never mixed into `CALC-*` records unless consumed by an approved methodology. |

### 3.3 Calculation Engine Records ↔ Power BI Star Schema Mapping

`data_model/star_schema_design.md` defines `fact_carbon_emission` (`emission_id`, `farm_id`, `activity_id`, `date_id`, `emission_value`, `carbon_offset`), whereas `calculation_engine` outputs stock and monitoring metrics (`co2e_t`, `carbon_stock_t_c`, `soc_stock_t_c_per_ha`, `survival_rate_percent`) with `status = "QA_PENDING"`.

To bridge these cleanly **without altering either the engine or existing Power BI DAX measures**, the API/DB layer exposes a **SQL Materialized View / Projection**:

| Star Schema Table / Column | Source Expression from `calculation_records` + Mul OS | Notes / Caveats |
|---|---|---|
| `fact_carbon_emission.emission_id` | Surrogate/hash key from `(calculation_id, result_name)` | Preserves 1:1 traceability back to `CALC-xxxxxx`. |
| `fact_carbon_emission.farm_id` | Joined via `project_id` / `plot_id` → `mul_os.farms.farm_id` | Required FK to `dim_farm`. |
| `fact_carbon_emission.activity_id` | Mapped from `(methodology_id, project_type)` → `dim_activity` | e.g., `METH-001` → Agroforestry Biomass Carbon; `METH-002` → Soil Organic Carbon. |
| `fact_carbon_emission.date_id` | Derived from `COALESCE(input_values->>'monitoring_date', input_values->>'sampling_date', calculated_at::date)` | Links to `dim_date`. |
| `fact_carbon_emission.carbon_offset` | `result->>'co2e_t'` (`METH-001`) or `result->>'co2e_total_t'` (`METH-002`) **when `qa_status = 'QA_APPROVED'`** | **CRITICAL:** `QA_PENDING` records MUST be flagged/filtered in Power BI so unreviewed stocks or `METH-001` point-in-time stocks are not misreported as verified offsets (`metric_mapping.md` / `HANDOVER.md`). |
| `fact_carbon_emission.emission_value` | `0` (V1 methodologies track stocks & survival; future emission methodologies map here) | Avoids breaking `SUM(emission_value)` DAX in `metric_mapping.md`. |
| **Extended View:** `vw_dmrv_calculation_results` | Mirrors `calculation_engine/export.py` `RESULT_COLUMNS` + `qa_status` + `has_unapproved_factors` | Recommended for Power BI **Validation Dashboard** and **Monitoring Dashboard** pages (`powerbi_architecture.md`). |

---

## 4. Proposed Relational Tables (In Approved `dmrv` Schema)

> **Reminder:** These tables are **proposed** for the existing Mul OS PostgreSQL (+PostGIS) instance and will only be created after database owner approval.

1. **`dmrv.monitoring_observations`**
   - `observation_id` (PK, text), `project_id` (FK → Mul OS), `plot_id` (FK → Mul OS, nullable for soil sample), `project_type`, `source_type`, `collected_at` (timestamptz), `payload` (jsonb), `units` (jsonb), `evidence_id` (FK → `evidence_artifacts`), `created_by`, `created_at`.
2. **`dmrv.evidence_artifacts`**
   - `evidence_id` (PK, text), `project_id`, `plot_id`, `artifact_type`, `storage_uri`, `sha256` (char(64)), `mime_type`, `uploaded_by`, `uploaded_at`.
3. **`dmrv.environmental_telemetry`**
   - `telemetry_id` (PK, uuid), `project_id`, `plot_id`, `kpi_id` (e.g., `KPI-101`), `source`, `source_type`, `metric_name`, `metric_value` (numeric), `unit`, `recorded_at` (timestamptz).
4. **`dmrv.calculation_records`** *(append-only mirror/store of `CALC-xxxxxx`)*
   - `calculation_id` (PK, text e.g. `CALC-000001`), `project_id`, `methodology_id`, `methodology_version`, `engine_version`, `input_observation_ids` (text[]), `input_values` (jsonb), `formula` (jsonb), `factors_used` (jsonb), `result` (jsonb), `unit` (jsonb), `uncertainty` (jsonb), `warnings` (jsonb), `engine_status` (text default `QA_PENDING`), `calculated_at` (timestamptz).
   - **Unique Constraint (Duplicate Protection):** Unique index on `(methodology_id, methodology_version, engine_version, observation_id)` matching `records.used_observation_ids`.
   - **Immutability Trigger/Rule:** `UPDATE` and `DELETE` blocked on `dmrv.calculation_records` to match `open(path, "x")` in `records.py`.
5. **`dmrv.qa_reviews`** *(separate governance overlay so `calculation_records` stays immutable)*
   - `review_id` (PK, uuid), `calculation_id` (FK → `dmrv.calculation_records`), `qa_status` (`QA_PENDING` | `QA_APPROVED` | `QA_REJECTED`), `reviewer_id`, `reviewer_notes`, `reviewed_at`.
6. **`dmrv.api_audit_logs`**
   - `log_id` (PK, uuid), `request_id`, `actor_id`, `actor_role`, `endpoint`, `method`, `resource_id`, `http_status`, `created_at`.

---

## 5. Data Integrity & Synchronization Rules

1. **No Synthetic Data Leakage:** `SAMPLE-OBS-*`, `SAMPLE-PROJECT-001`, and `calculation_engine/examples/CALC-*.json` are restricted to `ENVIRONMENT=development|test` and rejected if `project_id` starts with `SAMPLE-` in `ENVIRONMENT=production`.
2. **File-to-DB Parity:** While Razin's engine writes JSON to `records_dir`, the API's `CalculationService` wraps `run_calculation(..., records_dir=env_records_dir)` and persists the returned `record` atomically into `dmrv.calculation_records` (or reads directly from `records_dir` in Phase 1).
3. **CSV/JSON Export Continuity:** `calculation_engine/export.py` continues to produce derived files (`calculation_records.json`, `calculation_records.csv`, `calculation_results.csv`) strictly from saved records, never modifying them.
