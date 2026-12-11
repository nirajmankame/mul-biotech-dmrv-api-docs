# Mul Biotech Farms — dMRV Python API Architecture & Integration Deliverables

Initial Phase 1 architecture, endpoint specification, database integration mapping, security framework, and testing strategy for expanding the **Mul Biotech Farms Digital MRV (dMRV)** platform.

> **Status:** Submitted for Technical Review & Approval (No independent database created; Razin's `calculation_engine` and production `index.html` remain unmodified).

---

## Deliverables

| # | Document | Purpose |
|---|---|---|
| 1 | [dMRV_API_Architecture.md](./dMRV_API_Architecture.md) | Repository assessment, proposed FastAPI layer, and communication flows across Razin's Calculation Engine, Prerna's Monitoring & Evidence module, Mul OS, Agri-GIS, and dashboards. |
| 2 | [API_Endpoint_Specification.md](./API_Endpoint_Specification.md) | `/api/v1` REST endpoints, JSON request/response schemas, and HTTP status mappings for calculation engine validation errors and warnings. |
| 3 | [Database_Integration_Map.md](./Database_Integration_Map.md) | Entity mapping across Mul OS master data, Prerna's monitoring/evidence data, immutable `CALC-xxxxxx` records, and the Power BI star schema (`fact_carbon_emission`), proposing a `dmrv` schema extension in the approved Mul OS DB. |
| 4 | [API_Security_Framework.md](./API_Security_Framework.md) | OAuth2/OIDC JWT auth, RBAC (`Admin`, `Validator`, `Farm Manager`) with Anti-IDOR farm scoping, two-layer validation, SHA-256 evidence integrity, and production sample-data guards. |
| 5 | [API_Testing_Plan.md](./API_Testing_Plan.md) | Isolated `pytest` + `TestClient` strategy building on `calculation_engine/tests/`, including RBAC/security tests, CSV injection tests, and CI quality gates. |

---

## Reference Repository Assessed
- `Mul-Biotech-dMRV-dashboard` (`main` branch & `calculation_engine` `v0.1.0` covering `METH-001`, `METH-002`, `METH-003`).
