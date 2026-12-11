# Mul Biotech Farms — dMRV API Security Framework

**Document Status:** Proposed Security Design (Pending Security & Technical Approval)  
**Scope:** Python REST API (`api/`), Integration Channels (Razin's Engine, Prerna's Module, Mul OS, Agri-GIS, Dashboards)

---

## 1. Security Objectives

The dMRV API handles environmental telemetry, proprietary farm/farmer data (`dim_farm`), audit records (`CALC-xxxxxx`), and evidence artifacts. Security controls must:

1. **Authenticate** all human users and upstream/downstream services before accessing MRV data.
2. **Enforce Least-Privilege Authorization (RBAC + Scope)** aligned with `dashboard_layer/powerbi_architecture.md`.
3. **Validate All Inputs in Depth** before anything reaches `calculation_engine`.
4. **Protect Audit Integrity & Data Honesty** (immutable records, SHA-256 evidence hashes, no unverified claims).
5. **Isolate Environments** so development/sample runs (`SAMPLE-OBS-*`) never contaminate production or public Git repositories.

---

## 2. Authentication Architecture

### 2.1 Human Users (Web Dashboard, Power BI, QA Reviewers)
- **Protocol:** OAuth 2.0 / OpenID Connect (OIDC) issuing short-lived **JWT Access Tokens** (15-minute TTL, `RS256` asymmetric signature via Mul OS Identity Provider) + refresh token rotation.
- **Claims Required in JWT:**
  - `sub`: User UUID
  - `role`: `Admin` | `Validator` | `Farm Manager`
  - `farm_ids`: List of authorized `farm_id` / `project_id` scopes (mandatory for `Farm Manager`)
  - `exp`, `iat`, `iss`, `aud`

### 2.2 Service-to-Service Clients (Prerna's Module, Agri-GIS, Satellite Pipeline)
- **Protocol:** OAuth 2.0 Client Credentials flow (preferred) or scoped HMAC-signed Service API Keys rotated every 90 days.
- **Transport:** TLS 1.2+ / HTTPS mandatory in staging and production; plain HTTP disabled outside `localhost` development.

---

## 3. Authorization Matrix (RBAC + Resource Scoping)

Aligned directly with the role definitions in `dashboard_layer/powerbi_architecture.md`:

| Endpoint Group | `Admin` | `Validator` | `Farm Manager` (Own Farms Only) | `MonitoringService` (Prerna) | `AgriGIS` / `PowerBI` (Read Services) |
|---|---|---|---|---|---|
| `GET /health` | Full | Basic | Basic | Basic | Basic |
| `GET /methodologies*` | Read | Read | Read | Read | Read |
| `POST /calculations` & `/validate` | Full | Full | Assigned `project_id`/`farm_id` | Yes | No |
| `GET /calculations*` | All projects | All projects | Assigned `farm_id` only | Assigned scope | Read-only aggregate |
| `POST /calculations/{id}/qa-review` | Yes | **Yes (Primary)** | **No (403)** | **No (403)** | **No (403)** |
| `POST /monitoring/observations` & `/telemetry` | Yes | No | Assigned `farm_id` | **Yes (Primary)** | No |
| `POST /evidence` | Yes | Yes | Assigned `farm_id` | **Yes (Primary)** | No |
| `GET /gis/*` | All | All | Assigned `farm_id` | Read | **Yes (Primary)** |
| `GET /analytics/*` (Star Schema) | All | All | **No (403)** | No | **Yes (`PowerBIService`)** |
| `GET /exports/*` | All | All | Assigned `farm_id` | No | Read (`PowerBIService`) |

**Anti-IDOR (Insecure Direct Object Reference) Rule:** Every `GET /calculations/{id}`, `GET /evidence/{id}`, and `POST /calculations` request from a `Farm Manager` verifies `record.project_id` / `farm_id` against `token.farm_ids` before returning data or invoking `run_calculation()`.

---

## 4. Input Validation & Defense-in-Depth

Input validation operates across **two sequential layers**:

### Layer 1: API Gateway & Pydantic v2 Validation (Before Engine)
- **Strict Payload Typing & Size Limits:** Max JSON body `1 MB`; max evidence upload `25 MB` (allowlisted MIME types: `image/jpeg`, `image/png`, `application/pdf`, `application/geo+json`).
- **Extra Field Control:** Unknown/unexpected keys on metadata envelopes are rejected (`extra="forbid"`); methodology observation payloads allow only keys declared in `METH-xxx.json` (`required_inputs` + `optional_inputs` + reserved keys `observation_id`, `project_type`, `evidence_reference`, `units`).
- **Path & Query Sanitization:** `calculation_id` must match `^CALC-\d{6}$`; `methodology_id` must match `^METH-\d{3}$`; prevents path traversal (`../`) against `records_dir` or `METHODOLOGIES_DIR`.
- **No Synthetic Data Guard:** In `ENVIRONMENT=production`, reject `observation_id` or `project_id` prefixed with `SAMPLE-` or `EXAMPLE_`.
- **GeoJSON Validation (Agri-GIS):** Validate `EPSG:4326` coordinate bounds (`lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`), closed polygon rings, and non-self-intersecting geometries.

### Layer 2: `calculation_engine` Domain Validation (Razin's Engine)
- Invokes `calculation_engine.validation.validator.validate_observation()` unchanged:
  - Enforces `rules.json` bounds (e.g., `dbh` `(0, 1000]`, `height` `(0, 150]`, `wood_density` `[0.1, 1.5]`, `soc_percent` `[0, 100]`, finite numbers, non-boolean numeric checks).
  - Enforces relational checks (`trees_surviving <= trees_planted`).
  - Rejects unknown or mismatched units (`CHECKABLE_UNITS = {"%", "g/cm3", "cm", "m", "ha", "count"}`) without silent conversion.
  - Enforces duplicate protection (`DUPLICATE_OBSERVATION`) per `(methodology_id, methodology_version, engine_version)`.
  - Uses Python function dispatch (`EQUATIONS` dict in `biomass_equations.py`)—never `eval()` on formula strings.

---

## 5. Data Protection, Integrity & Misrepresentation Prevention

1. **Immutable Audit Records:** API exposes no `PUT`, `PATCH`, or `DELETE` endpoints for `/calculations/{id}`. Even QA approvals write to a separate `qa_reviews` overlay rather than mutating original calculation results.
2. **Evidence Integrity:** All uploaded/linked files in Prerna's Evidence Management module are hashed (`SHA-256`) on intake and served via time-limited signed URLs (`<= 15 min` expiry).
3. **Spreadsheet Formula Injection Protection:** Export endpoints rely on `calculation_engine/export.py` (`_safe_text()`), neutralizing leading `=`, `+`, `-`, `@`, `\t`, `\r` characters in CSV outputs.
4. **Scientific & Verification Claim Guardrails (per `HANDOVER.md` §8 & `CALCULATION_ENGINE.md` §11):**
   - API responses and exports **always** retain `status` (`QA_PENDING` vs `QA_APPROVED`), `warnings` (`UNAPPROVED_FACTOR`, `NO_STATED_UNCERTAINTY`, `DEFAULT_APPLIED`, `MISSING_EVIDENCE`), and the mandatory `notice` stating results are not verified carbon credits.
   - Prevents dashboards from displaying `"Tier-1 Verified"` or simulated values as live verified data.
5. **Secrets & Repository Hygiene:**
   - Never commit `.env`, JWT keys, database credentials, or real `calculation_records/CALC-*.json` files to the public GitHub repository (`Mul-Biotech-dMRV-dashboard`).
   - Configure `.gitignore` in the API/deployment setup for `records_dir`, `exports/`, and `.env*`.

---

## 6. Network, Rate Limiting & Observability

- **CORS Policy:** Restrict `Allow-Origin` strictly to the approved GitHub Pages origin, Agri-GIS domain, and local dev port (`http://localhost:*` in dev only)—never `*` with credentials.
- **Security Headers:** `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Cache-Control: no-store` on authenticated responses.
- **Rate Limiting:**
  - Read endpoints: `120 req/min` per user/token.
  - Calculation & upload endpoints: `30 req/min` per user, `300 req/min` per service account.
- **Structured Audit Logging:** Every request logs `request_id`, `actor_id`, `role`, `method`, `path`, `http_status`, `latency_ms`, and `calculation_id`/`observation_id` (never logging secrets, raw JWTs, or PII).
