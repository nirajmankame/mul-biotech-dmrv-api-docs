# Mul Biotech Farms — dMRV API Testing Plan

**Document Status:** Proposed Testing Strategy (Pending Technical Review & Approval)  
**Test Framework:** `pytest` + `httpx` / `fastapi.testclient` (unified with `calculation_engine/tests/`)  
**Existing Engine Baseline:** 10 test modules in `calculation_engine/tests/` (90 tests reported in `HANDOVER.md`)

---

## 1. Testing Principles & Environment Isolation

1. **Zero Pollution of Production or Repo Records:** All automated tests **must** pass a `pytest` `tmp_path` fixture as `records_dir` and `output_dir` so tests never write `CALC-*.json` files into `calculation_engine/calculation_records/` or touch production storage.
2. **Engine Parity:** Existing tests in `calculation_engine/tests/` (`test_engine.py`, `test_validation.py`, `test_samples.py`, `test_audit_trail.py`, `test_export.py`, `test_factors.py`, `test_soil_carbon.py`, `test_tree_carbon.py`, `test_tree_monitoring.py`, `test_uncertainty.py`) remain unmodified and run alongside API tests in CI.
3. **No Synthetic Records Outside Test Fixtures:** Test payloads use dedicated fixture data clearly isolated by `ENVIRONMENT=test`.

---

## 2. Test Pyramid & Coverage Scope

### 2.1 Level 1 — Existing Engine Regression Suite
- **Command:** `python -m pytest calculation_engine/tests -v`
- **Purpose:** Verify Razin's calculation engine (`v0.1.0`) passes 100% before and after API packaging (requires `pytest` installed in the isolated venv).

### 2.2 Level 2 — API Unit Tests (`api/tests/unit/`)
- **Schema & DTO Tests:** Verify Pydantic models accept valid `METH-001`, `METH-002`, `METH-003` payloads and reject malformed JSON, non-finite floats (`NaN`, `Inf`), invalid dates, and oversized payloads.
- **Adapter Unit Tests (Mocked External Services):**
  - `MasterDataAdapter`: Mock Mul OS responses (`200`, `404 unknown project_id`, `503 timeout`).
  - `EvidenceAdapter`: Mock Prerna's Evidence Registry checksum and signed URL generation.
  - `GISAdapter`: Validate GeoJSON `EPSG:4326` polygon parsing and bounds rejection.
- **Production Sample Guard Test:** Verify `ENVIRONMENT=production` rejects `project_id="SAMPLE-PROJECT-001"` and `observation_id="SAMPLE-OBS-001"`.

### 2.3 Level 3 — API Integration & Engine Contract Tests (`api/tests/integration/`)
Using FastAPI `TestClient` with an isolated `tmp_path` `records_dir`:

| Test ID | Scenario | Expected Outcome |
|---|---|---|
| `IT-01` | `GET /api/v1/methodologies` | Returns `METH-001`, `METH-002`, `METH-003` matching `available_methodologies()`. |
| `IT-02` | `POST /api/v1/calculations` with `samples/meth-001_tree_carbon_input.json` | HTTP `201`, `status="QA_PENDING"`, `result` matches `meth-001_tree_carbon_expected_output.json` (`co2e_t == 27.3693`), warnings include `UNAPPROVED_FACTOR`, `DEFAULT_APPLIED`, `NO_STATED_UNCERTAINTY`. |
| `IT-03` | `POST /api/v1/calculations` with `samples/meth-002_soil_carbon_input.json` | HTTP `201`, `result` matches `meth-002_soil_carbon_expected_output.json`, `DEFAULT_APPLIED` recorded for `gravel_fraction`. |
| `IT-04` | `POST /api/v1/calculations` with `samples/meth-003_tree_monitoring_input.json` | HTTP `201`, `survival_rate_percent == 87.0`, matches `meth-003_tree_monitoring_expected_output.json`. |
| `IT-05` | Re-submit identical `observation_id` under same `METH-003` v1.0 | HTTP `409 Conflict` with error code `DUPLICATE_OBSERVATION`; no second file created in `tmp_path`. |
| `IT-06` | `POST /api/v1/calculations/validate` (dry-run) | HTTP `200`, returns validation errors/warnings; **zero** files created in `records_dir`. |
| `IT-07` | Invalid unit (`dbh` in `"m"` instead of `"cm"`) | HTTP `422`, error code `INVALID_UNIT`, no record created. |
| `IT-08` | Logical relation violation (`trees_surviving > trees_planted`) | HTTP `422`, error code `INVALID_RELATION`. |
| `IT-09` | Unknown methodology (`METH-999`) | HTTP `404` / `422` with `MISSING_METHODOLOGY`. |
| `IT-10` | `POST /api/v1/monitoring/observations` with `auto_calculate_methodology_id="METH-002"` | Stores observation with provenance (`source_type="laboratory"`) and returns linked `CALC-xxxxxx`. |
| `IT-11` | `GET /api/v1/exports/csv-results` & `json` | Matches `export.py` output, includes `NOTICE` disclaimer, and neutralizes `=cmd` formula injection payloads. |
| `IT-12` | `GET /api/v1/analytics/facts/emissions` | Returns star-schema projection excluding `QA_PENDING` from verified offset totals unless explicitly requested. |

### 2.4 Level 4 — Security & RBAC Tests (`api/tests/security/`)
- **Unauthenticated Access:** All protected routes return `401 Unauthorized` without a valid Bearer JWT.
- **Role Enforcement:**
  - `Farm Manager` calling `POST /calculations/{id}/qa-review` → `403 Forbidden`.
  - `Farm Manager` assigned to `FARM-01` requesting `CALC-*` or `GIS` belonging to `FARM-02` → `403 Forbidden` (Anti-IDOR).
  - `Validator` calling `POST /calculations/{id}/qa-review` → `200 OK`, original `CALC-*.json` file remains byte-for-byte unchanged.
- **Path Traversal & File Upload Safety:** Requests like `GET /calculations/../../etc/passwd` or uploading `.exe`/`.sh` to `/evidence` → `400` / `422` rejected.
- **Rate Limit & CORS Checks:** Burst beyond threshold returns `429`; untrusted `Origin` headers receive no `Access-Control-Allow-Origin`.

### 2.5 Level 5 — Cross-Workstream End-to-End (E2E) Staging Tests
Conducted in an isolated **staging environment** once Mul OS, Prerna's module, and Agri-GIS endpoints are connected:
1. **Prerna → API → Razin Engine → Dashboard Flow:** Upload field photo + observation from Prerna's staging module → verify SHA-256 `evidence_id` links to `CALC-xxxxxx` → verify `Validator` approval → verify Power BI & dMRV dashboard summary update.
2. **Agri-GIS GeoJSON Round-Trip:** Fetch `GET /api/v1/gis/plots` → confirm valid `EPSG:4326` FeatureCollection renders on Leaflet / Agri-GIS without hardcoded polygons.

---

## 3. Performance & Concurrency Verification

- **Concurrent `CALC-xxxxxx` Creation Test:** Simulate 20 concurrent `POST /api/v1/calculations` requests to verify unique `calculation_id` generation without race-condition collisions (addressing `records.next_calculation_id` 5-retry loop when moving to DB/lock-protected execution).
- **Target Latency SLOs (Staging):**
  - `POST /api/v1/calculations` (single observation): `< 200 ms` p95.
  - `GET /api/v1/dashboard/summary`: `< 300 ms` p95.
  - `GET /api/v1/exports/csv-results` (1,000 records): `< 1.5 s`.

---

## 4. CI/CD & Quality Gates (Addressing `.github/workflows/static.yml` Gap)

Currently, `.github/workflows/static.yml` deploys `main` directly to GitHub Pages without installing Python or running tests (`HANDOVER.md` §9). Before API code is merged in Phase 2, add a dedicated CI workflow (`.github/workflows/api-ci.yml`) running on every Pull Request:

1. Set up Python `3.11` in an isolated runner.
2. Install `pytest`, `httpx`, `ruff`, and API dependencies from `api/pyproject.toml`.
3. Run `ruff check api/` (linting) and `python -m pytest calculation_engine/tests api/tests -v --cov=api`.
4. Block PR merge if any engine test or API test fails, or if any `CALC-*.json` record exists inside `calculation_engine/calculation_records/` outside `examples/`.
