# Mul Biotech Farms — dMRV REST API Endpoint Specification

**Document Status:** Proposed Specification (Pending Technical Review & Approval)  
**API Base Path:** `/api/v1`  
**Content-Type:** `application/json` (except binary/file exports and multipart evidence uploads)  
**Calculation Engine Compatibility:** `calculation_engine` `v0.1.0` (`METH-001`, `METH-002`, `METH-003`)

---

## 1. Conventions & Standard Envelope

### 1.1 Standard Response Envelope

All JSON endpoints return a consistent structure so dashboards, Prerna's module, and Agri-GIS handle successes and errors uniformly:

```json
{
  "success": true,
  "request_id": "req_01JFK8Z2M9X3Q",
  "timestamp": "2026-12-11T09:30:00Z",
  "data": {},
  "meta": {},
  "warnings": [],
  "notice": "All calculated values are modelled estimates (QA_PENDING until reviewed) and are not verified carbon credits."
}
```

### 1.2 Standard Error Response

```json
{
  "success": false,
  "request_id": "req_01JFK8Z2M9X3Q",
  "timestamp": "2026-12-11T09:30:00Z",
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Observation failed calculation engine validation.",
    "details": [
      {
        "code": "INVALID_UNIT",
        "field": "dbh",
        "message": "dbh must be in 'cm' but was given in 'm'. Automatic conversion is not applied in V1."
      }
    ]
  }
}
```

### 1.3 HTTP Status & Engine Error Code Mapping

| Engine / API Condition | HTTP Status | Error Code(s) |
|---|---|---|
| Calculation succeeded (`QA_PENDING`) | `201 Created` | — |
| Read / list / export succeeded | `200 OK` | — |
| Async batch job accepted | `202 Accepted` | — |
| Missing/invalid JWT or API token | `401 Unauthorized` | `AUTH_REQUIRED`, `TOKEN_INVALID` |
| Role/farm scope denied | `403 Forbidden` | `FORBIDDEN_SCOPE` |
| Unknown `methodology_id` / `calculation_id` / `plot_id` | `404 Not Found` | `MISSING_METHODOLOGY`, `RECORD_NOT_FOUND` |
| Duplicate `observation_id` for same methodology+engine version | `409 Conflict` | `DUPLICATE_OBSERVATION` |
| Engine/Pydantic validation failure | `422 Unprocessable Entity` | `MISSING_INPUT`, `INVALID_TYPE`, `NEGATIVE_VALUE`, `OUT_OF_RANGE`, `INVALID_UNIT`, `INVALID_RELATION`, `INCOMPATIBLE_PROJECT_TYPE`, `UNKNOWN_EQUATION` |
| Methodology exists without calculator | `501 Not Implemented` | `NO_CALCULATOR` |
| Rate limit exceeded | `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` |

---

## 2. Health & System Endpoints

### `GET /api/v1/health`
- **Auth:** Public (minimal status) / Detailed diagnostics for `Admin`.
- **Purpose:** Readiness & liveness check for API host, `calculation_engine` importability, and upstream adapters.
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "api_version": "0.1.0",
    "engine_version": "v0.1.0",
    "methodologies_loaded": 3,
    "environment": "development"
  }
}
```

---

## 3. Methodology & Factor Discovery Endpoints

### `GET /api/v1/methodologies`
- **Auth:** `Admin`, `Validator`, `Farm Manager`, `ServiceAccount`
- **Source:** Calls `calculation_engine.engine.available_methodologies()`.
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "methodology_id": "METH-001",
      "name": "Agroforestry / Tree Biomass Carbon",
      "version": "1.0",
      "status": "DRAFT_PENDING_REVIEW",
      "calculator_available": true
    },
    {
      "methodology_id": "METH-002",
      "name": "Soil Organic Carbon",
      "version": "1.0",
      "status": "DRAFT_PENDING_REVIEW",
      "calculator_available": true
    },
    {
      "methodology_id": "METH-003",
      "name": "Tree Survival and Biomass Monitoring",
      "version": "1.0",
      "status": "DRAFT_PENDING_REVIEW",
      "calculator_available": true
    }
  ]
}
```

### `GET /api/v1/methodologies/{methodology_id}`
- **Auth:** Authenticated user
- **Purpose:** Returns full rulebook (`required_inputs`, `optional_inputs`, `applicable_project_types`, `output_units`, `factors_used`, `validation_rules` from `rules.json`) so frontend forms and Prerna's module validate inputs against exact engine expectations.

---

## 4. Carbon Calculation Engine Endpoints (Razin's Workstream)

### `POST /api/v1/calculations`
- **Auth:** `Admin`, `Validator`, `Farm Manager` (scoped to assigned farm/project), `MonitoringService`
- **Purpose:** Validates an observation and runs `calculation_engine.engine.run_calculation(methodology_id, observation, records_dir=...)`.
- **Request Body (`METH-001` example):**
```json
{
  "methodology_id": "METH-001",
  "observation": {
    "observation_id": "OBS-2026-00045",
    "project_type": "agroforestry",
    "project_id": "MBF-DMRV-2026-001",
    "plot_id": "PLOT-A",
    "species": "Mangifera indica",
    "num_trees": 100,
    "survival_rate": 80.0,
    "dbh": 20.0,
    "height": 12.0,
    "wood_density": 0.6,
    "plot_area": 0.5,
    "biomass_equation": "EQ-001",
    "carbon_fraction": 0.47,
    "root_shoot_ratio": 0.24,
    "monitoring_date": "2026-10-22",
    "evidence_reference": "evd_9941a2",
    "units": {
      "num_trees": "count",
      "survival_rate": "%",
      "dbh": "cm",
      "height": "m",
      "wood_density": "g/cm3",
      "plot_area": "ha"
    }
  }
}
```
- **Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "status": "QA_PENDING",
    "calculation_id": "CALC-000004",
    "project_id": "MBF-DMRV-2026-001",
    "methodology_id": "METH-001",
    "methodology_version": "1.0",
    "engine_version": "v0.1.0",
    "input_observation_ids": ["OBS-2026-00045"],
    "result": {
      "surviving_trees": 80.0,
      "agb_per_tree_kg": 160.0966,
      "above_ground_biomass_t": 12.8077,
      "below_ground_biomass_t": 3.0739,
      "total_biomass_t": 15.8816,
      "carbon_stock_t_c": 7.4643,
      "co2e_t": 27.3693,
      "carbon_stock_t_c_per_ha": 14.9287
    },
    "unit": {
      "above_ground_biomass_t": "t dry matter",
      "below_ground_biomass_t": "t dry matter",
      "total_biomass_t": "t dry matter",
      "carbon_stock_t_c": "tC",
      "co2e_t": "tCO2e",
      "carbon_stock_t_c_per_ha": "tC/ha"
    },
    "uncertainty": {
      "value": null,
      "basis": "V1: no default uncertainty value is attached until a reviewer supplies one..."
    },
    "factors_used": [],
    "calculated_at": "2026-12-11T09:30:01+00:00"
  },
  "warnings": [
    {
      "code": "UNAPPROVED_FACTOR",
      "field": "biomass_equation",
      "message": "Equation EQ-001 is pending review."
    },
    {
      "code": "NO_STATED_UNCERTAINTY",
      "field": "uncertainty",
      "message": "The methodology gives no default uncertainty value yet."
    }
  ]
}
```

> **Note for `METH-002` (Soil Organic Carbon):** `observation` accepts `sample_id`, `soc_percent` (`%`), `bulk_density` (`g/cm3`), `soil_depth` (`cm`), `area` (`ha`), plus optional `gravel_fraction` (defaults to `0` with `DEFAULT_APPLIED`), `sampling_date`, `lab_method`, `lab_uncertainty_percent`, and `evidence_reference`.  
> **Note for `METH-003` (Tree Monitoring):** `observation` accepts `plot_id`, `monitoring_date`, `trees_planted` (`count`), `trees_surviving` (`count`), plus optional `species`, `evidence_reference`, `notes`.

### `POST /api/v1/calculations/validate`
- **Auth:** Authenticated user
- **Purpose:** Dry-run validation only (`validate_observation`) without writing any calculation record. Useful for real-time dashboard form validation.
- **Response (`200 OK`):** `{ "is_valid": true|false, "errors": [...], "warnings": [...] }`.

### `GET /api/v1/calculations`
- **Auth:** `Admin`, `Validator`, `Farm Manager` (filtered to authorized `project_id`/`farm_id`)
- **Query Params:** `project_id`, `methodology_id`, `status` (`QA_PENDING`, `QA_APPROVED`, `QA_REJECTED`), `from_date`, `to_date`, `page`, `page_size`.
- **Response (`200 OK`):** Paginated list of immutable calculation records.

### `GET /api/v1/calculations/{calculation_id}`
- **Auth:** `Admin`, `Validator`, `Farm Manager` (scoped)
- **Purpose:** Full audit trail for a single record (`CALC-000001`), including `formula`, `factors_used`, `input_values`, `uncertainty`, `warnings`, and QA review history.

### `POST /api/v1/calculations/{calculation_id}/qa-review`
- **Auth:** `Validator`, `Admin` only
- **Purpose:** Records an external QA decision (`QA_APPROVED` or `QA_REJECTED`) in the governance overlay table without overwriting the immutable engine calculation output.
- **Request Body:**
```json
{
  "decision": "QA_APPROVED",
  "reviewer_notes": "Verified against field sheet evd_9941a2 and species wood density table.",
  "verification_scope": "INTERNAL_QA"
}
```

---

## 5. Environmental Monitoring & Evidence Endpoints (Prerna's Workstream)

### `POST /api/v1/monitoring/observations`
- **Auth:** `MonitoringService`, `Farm Manager`, `Admin`
- **Purpose:** Receives raw/structured field, lab, or sensor observations with data provenance (`CALCULATION_ENGINE.md` Section 6).
- **Request Body:**
```json
{
  "observation_id": "OBS-2026-00046",
  "project_id": "MBF-DMRV-2026-001",
  "plot_id": "PLOT-A",
  "project_type": "soil_carbon",
  "source_type": "laboratory",
  "collected_at": "2026-12-10T11:15:00Z",
  "location": { "lat": 22.5726, "lon": 88.3639 },
  "processing_method": "Walkley-Black wet oxidation",
  "confidence": "HIGH",
  "evidence_id": "evd_8821b0",
  "payload": {
    "sample_id": "SAMPLE-A2",
    "soc_percent": 1.45,
    "bulk_density": 1.28,
    "soil_depth": 30.0,
    "area": 2.0,
    "lab_uncertainty_percent": 5.0
  },
  "units": {
    "soc_percent": "%",
    "bulk_density": "g/cm3",
    "soil_depth": "cm",
    "area": "ha"
  },
  "auto_calculate_methodology_id": "METH-002"
}
```
- **Response (`201 Created`):** Stored observation reference + optional linked `calculation_id`.

### `GET /api/v1/monitoring/observations`
- **Query Params:** `project_id`, `plot_id`, `source_type`, `from_date`, `to_date`, `page`, `page_size`.

### `POST /api/v1/monitoring/telemetry`
- **Auth:** `MonitoringService`, `SatellitePipeline`, `Admin`
- **Purpose:** Ingests time-series indicators (weather, aquaculture dissolved O₂ / temperature, or `MBF-dMRV-SAT-001` satellite indices: `NDVI`, `EVI`, `SAVI`, `NDWI`).
- **Request Body:**
```json
{
  "project_id": "MBF-DMRV-2026-001",
  "plot_id": "PLOT-02",
  "source": "Sentinel-2",
  "source_type": "satellite_derived",
  "recorded_at": "2026-12-09T05:10:00Z",
  "metrics": [
    { "kpi_id": "KPI-101", "name": "ndvi", "value": 0.78, "unit": "Index" },
    { "kpi_id": "KPI-509", "name": "ndwi", "value": 0.21, "unit": "Index" }
  ]
}
```

### `POST /api/v1/evidence`
- **Auth:** `MonitoringService`, `Farm Manager`, `Validator`, `Admin`
- **Content-Type:** `multipart/form-data` (or JSON metadata registration if stored externally by Prerna's module)
- **Purpose:** Registers supporting evidence (field photo, lab report PDF, GeoJSON track) and computes SHA-256 checksum for traceability (`evidence_reference`).
- **Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "evidence_id": "evd_8821b0",
    "project_id": "MBF-DMRV-2026-001",
    "plot_id": "PLOT-A",
    "artifact_type": "lab_report_pdf",
    "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "storage_uri": "s3://mbf-dmrv-evidence/MBF-DMRV-2026-001/evd_8821b0.pdf",
    "uploaded_at": "2026-12-10T11:20:00Z"
  }
}
```

### `GET /api/v1/evidence/{evidence_id}`
- **Purpose:** Returns evidence metadata and a short-lived signed download URL (never exposes raw bucket credentials).

---

## 6. Mul OS Master Data & Agri-GIS Endpoints

### `GET /api/v1/projects` & `GET /api/v1/projects/{project_id}`
- **Purpose:** Proxy/cached read view of Mul OS project master data (`project_id`, `farm_id`, `farm_name`, `farmer_name`, `project_type`, `total_area_ha`, `start_date`).

### `GET /api/v1/gis/plots`
- **Query Params:** `project_id`, `farm_id`, `format=geojson`
- **Purpose:** Returns an RFC 7946 `FeatureCollection` (`EPSG:4326`) of plot boundaries, latest NDVI, survival rate (`METH-003`), and carbon stock (`METH-001` / `METH-002`) for both `index.html` Leaflet maps and the Agri-GIS dashboard.

### `GET /api/v1/gis/layers/carbon-stock`
- **Purpose:** Spatial aggregation of `co2e_t`, `carbon_stock_t_c_per_ha`, and `soc_stock_t_c_per_ha` joined to plot polygons, explicitly carrying `qa_status` (`QA_PENDING` vs `QA_APPROVED`).

---

## 7. Dashboard, Analytics (Power BI) & Export Endpoints

### `GET /api/v1/dashboard/summary`
- **Query Params:** `project_id`, `zone_id`, `status` (defaults to showing both `QA_APPROVED` and `QA_PENDING` clearly separated).
- **Purpose:** Replaces the hardcoded KPI cards in `index.html` (`Total Carbon Sequestration`, `Mean SOC`, `Tree Survival Rate`, `QA Status Breakdown`).

### `GET /api/v1/dashboard/trajectory`
- **Query Params:** `project_id`, `plot_id`, `from_date`, `to_date`
- **Purpose:** Time-series carbon stock & sequestration trajectory for Chart.js.

### `GET /api/v1/analytics/facts/emissions` & `GET /api/v1/analytics/dimensions/{farms|activities|dates}`
- **Auth:** `Admin`, `Validator`, `PowerBIService`
- **Purpose:** Read-only endpoints aligned 1:1 with `data_model/star_schema_design.md` (`fact_carbon_emission`, `dim_farm`, `dim_activity`, `dim_date`) for Power BI ingestion.

### `GET /api/v1/exports/{format}`
- **Path Params:** `format` ∈ `{json, csv-summary, csv-results, pdf}`
- **Purpose:**
  - `json`, `csv-summary`, `csv-results`: Invokes `calculation_engine.export.export_records()` logic (`calculation_records.json`, `calculation_records.csv`, `calculation_results.csv`), retaining `NOTICE` and formula neutralization.
  - `pdf`: Phase 2 report generation (flagged as not yet implemented in `HANDOVER.md`).
