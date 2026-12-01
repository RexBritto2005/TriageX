# TRIAGE-X — System Architecture

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending engineering review  
**Related documents:**
- `docs/requirements/PROJECT_REQUIREMENTS.md`
- `docs/architecture/DATABASE_DESIGN.md`
- `docs/architecture/API_DESIGN.md`
- `docs/architecture/SECURITY_ARCHITECTURE.md`

---

## Table of Contents

1. [Architecture Philosophy](#1-architecture-philosophy)
2. [Overall System Diagram](#2-overall-system-diagram)
3. [Service Inventory](#3-service-inventory)
4. [Node.js Backend — Module Breakdown](#4-nodejs-backend--module-breakdown)
5. [AI Inference Service Architecture](#5-ai-inference-service-architecture)
6. [Frontend Architecture](#6-frontend-architecture)
7. [Real-Time Communication Architecture](#7-real-time-communication-architecture)
8. [Workflow Diagrams](#8-workflow-diagrams)
   - 8.1 AI Prediction Request Flow
   - 8.2 Patient Registration and Emergency Intake
   - 8.3 Hospital Bed Reservation
   - 8.4 Ambulance Tracking
9. [Docker Deployment Architecture](#9-docker-deployment-architecture)
10. [Testing Strategy](#10-testing-strategy)
11. [Observability Strategy](#11-observability-strategy)
12. [Architectural Decisions](#12-architectural-decisions)
13. [Identified Risks](#13-identified-risks)

---

## 1. Architecture Philosophy

TRIAGE-X is a **clinically sensitive decision-support prototype**, not a general-purpose SaaS application. The architectural choices reflect three priorities above all others:

1. **Safety over convenience.** The ML inference path is advisory. The architecture must make it structurally impossible for a client to bypass the Node.js backend and call the AI service directly in production, and it must surface the advisory disclaimer at every inference response boundary.

2. **Auditability over simplicity.** Every state-changing operation on a patient record, bed reservation, or acuity decision must leave a tamper-resistant trace. This is a first-class concern, not an afterthought.

3. **Modularity over micro-services.** The backend is a single Node.js process with strong internal module boundaries. Full micro-service decomposition is premature for a prototype; it would increase operational overhead without meaningful isolation benefits at this scale. Module boundaries are enforced through directory structure, explicit dependency injection, and interface contracts — not network hops.

---

## 2. Overall System Diagram

```mermaid
graph TB
    subgraph Client Layer
        RB[React + Vite Browser App]
    end

    subgraph Gateway Layer
        NB[Node.js / Express Backend<br/>:3001<br/>Auth · RBAC · Business Logic<br/>Socket.IO Server]
    end

    subgraph AI Layer
        AI[FastAPI Inference Service<br/>:8000<br/>Internal network only]
        ML[(Model Artifacts<br/>+ Preprocessing Pipeline)]
        AI --> ML
    end

    subgraph Data Layer
        MDB[(MongoDB<br/>:27017)]
    end

    subgraph External
        SMTP[SMTP Provider<br/>Email]
    end

    RB -- HTTPS + WSS --> NB
    NB -- Internal HTTP + API Key --> AI
    NB -- Mongoose ODM --> MDB
    NB -- SMTP --> SMTP

    style AI fill:#ffe4b5,stroke:#cc8800
    style RB fill:#d4edff,stroke:#0066cc
    style NB fill:#d4ffd4,stroke:#006600
    style MDB fill:#ffe4e4,stroke:#cc0000
```

**Key architectural constraint:** The AI inference service is bound to the internal Docker network only. It has no port exposed to the host or the internet. All external clients — including the React frontend — reach it exclusively through the Node.js backend, which enforces authentication, RBAC, rate limiting, and audit logging before forwarding any inference request.

---

## 3. Service Inventory

| Service | Technology | Internal Port | External Exposure | Responsibility |
|---|---|---|---|---|
| `frontend` | React 18 + Vite | 5173 | 5173 (dev only) | UI for all roles; connects via HTTPS and WSS |
| `backend` | Node.js 20 + Express | 3001 | 3001 | Business logic, auth, RBAC, real-time, audit log |
| `ai-service` | Python 3.11 + FastAPI | 8000 | **None** (internal only) | ML inference, SHAP explanation |
| `mongodb` | MongoDB 7 | 27017 | **None** (internal only) | Primary data store |

In a local development Docker Compose environment, the backend and frontend ports are mapped to the host for developer access. In a production deployment, only the frontend port (or an upstream reverse proxy) is exposed.

---

## 4. Node.js Backend — Module Breakdown

The backend is a single Express application structured as a collection of **feature modules**. Each module owns its routes, controllers, services, middleware, and validators. Cross-module communication goes through service interfaces — no module imports another module's controller or repository directly.

```
backend/
├── src/
│   ├── app.js                    # Express app setup, middleware registration
│   ├── server.js                 # HTTP + Socket.IO server bootstrap
│   ├── config/
│   │   ├── env.js                # Validated environment variable loading
│   │   ├── database.js           # Mongoose connection
│   │   └── socket.js             # Socket.IO initialisation
│   ├── middleware/
│   │   ├── authenticate.js       # JWT verification
│   │   ├── authorize.js          # RBAC gate factory
│   │   ├── auditLogger.js        # Automatic audit entry on responses
│   │   ├── errorHandler.js       # Centralised error handler
│   │   ├── rateLimiter.js        # express-rate-limit configuration
│   │   └── requestId.js          # Attach a UUID to every request
│   ├── modules/
│   │   ├── auth/                 # Login, logout, token refresh, password reset
│   │   ├── users/                # User CRUD, role management
│   │   ├── patients/             # Patient registration, profile, intake
│   │   ├── triage/               # Triage intake, ML call, acuity override
│   │   ├── hospitals/            # Hospital profiles, bed counts, services
│   │   ├── reservations/         # Bed reservation, cancellation, expiry
│   │   ├── ambulances/           # Ambulance registration, assignment, location
│   │   └── audit/                # Audit log query API (admin only)
│   ├── services/
│   │   ├── aiService.js          # HTTP client for FastAPI inference
│   │   ├── emailService.js       # SMTP wrapper
│   │   └── socketService.js      # Socket.IO room and event utilities
│   └── utils/
│       ├── AppError.js           # Typed error class
│       ├── asyncHandler.js       # Async route wrapper
│       └── pagination.js         # Cursor/offset pagination helpers
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── Dockerfile
```

### Module Responsibilities

| Module | Owns | Does NOT own |
|---|---|---|
| `auth` | JWT issuance, refresh token lifecycle, password reset tokens | User profile data (delegates to `users`) |
| `users` | User CRUD, role validation, deactivation | Authentication tokens (delegates to `auth`) |
| `patients` | Patient registration, profile read/update, search | Triage logic (delegates to `triage`) |
| `triage` | Intake form, ML inference call, acuity confirmation/override, triage event record | Patient profile data (reads from `patients`), ML model (calls `aiService`) |
| `hospitals` | Hospital profile, services list, bed count management | Reservation state (delegates to `reservations`) |
| `reservations` | Bed reservation CRUD, concurrency-safe atomic decrements, expiry | Bed count directly (calls `hospitals` service layer for atomic update) |
| `ambulances` | Ambulance CRUD, assignment, status transitions, location storage | Real-time broadcast (delegates to `socketService`) |
| `audit` | Audit log query and export | Audit log writes (handled by `auditLogger` middleware) |

### Dependency Rules

```
Routes → Controllers → Services → Repositories (Mongoose models)
                   ↘ External Services (aiService, emailService, socketService)
```

- Controllers handle HTTP concerns (request parsing, response shaping).
- Services contain business logic and are unit-testable in isolation.
- Repositories handle only Mongoose queries.
- No controller imports another module's controller. Cross-module calls go service-to-service.

---

## 5. AI Inference Service Architecture

```
ai-service/
├── app/
│   ├── main.py                  # FastAPI app, startup/shutdown events
│   ├── config.py                # Settings via pydantic-settings
│   ├── routers/
│   │   ├── predict.py           # POST /v1/predict
│   │   └── health.py            # GET /health
│   ├── services/
│   │   ├── predictor.py         # Load pipeline, run inference
│   │   └── explainer.py         # SHAP explanation generation
│   ├── schemas/
│   │   ├── request.py           # Pydantic input validation model
│   │   └── response.py          # Pydantic response model
│   └── middleware/
│       └── api_key_auth.py      # Validates X-API-Key header
├── models/                      # Versioned model artifacts (not committed if trained on PHI)
├── tests/
└── Dockerfile
```

### Inference API Contract

**Request:** `POST /v1/predict`  
**Auth:** `X-API-Key: <secret>` header (checked by middleware)

**Input schema** (Pydantic):
```
heart_rate_bpm      float  required
resp_rate_rpm       float  required
o2_saturation_pct   float  required
systolic_bp_mmhg    float  required
diastolic_bp_mmhg   float  optional
temperature_f       float  optional
pain_score          float  optional (0–10)
arrival_mode        string optional (enum)
gender              string optional (enum)
```

**Response schema:**
```json
{
  "acuity_predicted": 2,
  "confidence_scores": { "1": 0.08, "2": 0.61, "3": 0.24, "4": 0.06, "5": 0.01 },
  "shap_top_features": [
    { "feature": "o2_saturation_pct", "value": 88.0, "shap_value": 0.42, "direction": "increases_acuity" },
    { "feature": "heart_rate_bpm",    "value": 128.0, "shap_value": 0.31, "direction": "increases_acuity" }
  ],
  "model_version": "v1.2.0",
  "inference_timestamp": "2026-12-01T14:32:00Z",
  "disclaimer": "This prediction is advisory. Final triage decisions must be made by a licensed clinician."
}
```

The disclaimer field is **always** present in every response from the service. The Node.js backend must relay it to the frontend verbatim and must not strip it.

### Model Versioning

Serialized model artifacts are stored as versioned files:
```
models/
├── v1.0.0/
│   ├── pipeline.joblib       # scikit-learn Pipeline (preprocessor + model)
│   ├── feature_list.json     # Ordered feature names
│   └── metadata.json         # Training date, dataset, metrics
└── v1.2.0/
    └── ...
```

The active model version is set via the `ACTIVE_MODEL_VERSION` environment variable. Switching versions requires only an environment variable change and a service restart — not a redeployment.

---

## 6. Frontend Architecture

```
frontend/
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── router/
│   │   └── index.jsx            # React Router v6 route definitions
│   ├── store/
│   │   ├── authStore.js         # Zustand auth state (token, user, role)
│   │   └── socketStore.js       # Socket.IO connection state
│   ├── api/
│   │   └── client.js            # Axios instance with interceptors (JWT attach, 401 refresh)
│   ├── hooks/
│   │   ├── useSocket.js         # Subscribe to real-time events
│   │   └── useAuth.js           # Auth context utilities
│   ├── components/
│   │   ├── common/              # Button, Modal, Table, Spinner
│   │   └── layout/              # Sidebar, TopBar, RoleGuard
│   ├── pages/
│   │   ├── auth/                # Login, PasswordReset
│   │   ├── triage/              # IntakeForm, TriageResult, TriageHistory
│   │   ├── patients/            # PatientSearch, PatientProfile
│   │   ├── hospitals/           # HospitalList, HospitalDetail, BedManagement
│   │   ├── reservations/        # ReservationDashboard
│   │   ├── ambulances/          # AmbulanceMap, AmbulanceList
│   │   ├── users/               # UserManagement
│   │   └── audit/               # AuditLog (admin only)
│   └── utils/
│       └── roleGuard.js         # Permission check utility
└── Dockerfile
```

### Client-Side Role Guard

The `RoleGuard` component wraps any route or UI element that requires a specific role. It reads the decoded JWT claims from `authStore` and renders a 403 page or null if the user's role is insufficient.

**Important:** This is a UX-only guard. All authorization is enforced server-side. The frontend guard prevents rendering unauthorized UI; it does not constitute access control.

---

## 7. Real-Time Communication Architecture

Socket.IO runs on the same Node.js process as Express, sharing the HTTP server. This avoids a separate WebSocket service and keeps the authentication context unified.

### Connection Authentication

Every Socket.IO connection must present a valid JWT as a query parameter or in the `auth` object during the handshake:
```js
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  // verify JWT → attach user and role to socket.data
});
```

Unauthenticated connections are rejected before any event handler fires.

### Room Strategy

| Room name | Membership | Events emitted |
|---|---|---|
| `ambulance:global` | Coordination Operators, Hospital Admins, Sys Admins | `ambulance:location_update`, `ambulance:status_change` |
| `hospital:<hospitalId>` | Staff of that hospital + Sys Admin | `bed_count:update`, `reservation:created`, `reservation:cancelled` |
| `ambulance:<ambulanceId>` | Assigned operator of that ambulance | `assignment:new`, `assignment:cancelled` |
| `user:<userId>` | Individual user | `notification:account_created`, `notification:password_reset` |

Rooms are joined on connection based on the JWT role and facility claims. Users are removed from rooms on disconnection.

### Event Catalogue

| Event | Direction | Payload summary |
|---|---|---|
| `ambulance:location_update` | Server → Client | `{ ambulanceId, lat, lng, timestamp }` |
| `ambulance:status_change` | Server → Client | `{ ambulanceId, status, timestamp }` |
| `bed_count:update` | Server → Client | `{ hospitalId, bedType, available, timestamp }` |
| `reservation:created` | Server → Client | `{ reservationId, hospitalId, bedType, patientId }` |
| `reservation:cancelled` | Server → Client | `{ reservationId, hospitalId, bedType }` |
| `location:push` | Client → Server | `{ lat, lng }` (Ambulance Operator only) |

The `location:push` event is the only client-to-server data event. All other events are server-initiated.

---

## 8. Workflow Diagrams

### 8.1 AI Prediction Request Flow

```mermaid
sequenceDiagram
    participant N as Triage Nurse (Browser)
    participant BE as Node.js Backend
    participant AI as FastAPI AI Service
    participant DB as MongoDB

    N->>BE: POST /api/v1/triage/intake<br/>{vitals, chiefComplaint, patientId}<br/>Authorization: Bearer <JWT>
    BE->>BE: Verify JWT signature + expiry
    BE->>BE: Check role = TRIAGE_NURSE or DOCTOR
    BE->>DB: Persist intake draft (status: pending_ml)
    BE->>AI: POST /v1/predict {vitals}<br/>X-API-Key: <secret>
    alt AI responds in time
        AI-->>BE: {acuity_predicted, confidence_scores,<br/>shap_top_features, model_version, disclaimer}
        BE->>DB: Update intake record (ml_suggestion, model_version)
        BE->>DB: Write audit log entry
        BE-->>N: 200 OK {triageEventId, ml_suggestion,<br/>confidence_scores, shap_features, disclaimer}
    else AI timeout / error
        BE->>DB: Update intake record (ml_suggestion: null, ml_error)
        BE->>DB: Write audit log entry (ml_unavailable)
        BE-->>N: 200 OK {triageEventId, ml_suggestion: null,<br/>warning: "ML service unavailable"}
    end
```

**Decision:** The backend always responds to the client, even when the AI service fails. A missing ML suggestion is a degraded-but-operational state, not an error. The triage nurse can still submit the intake form; the clinician will assign acuity manually.

---

### 8.2 Patient Registration and Emergency Intake Workflow

```mermaid
sequenceDiagram
    participant N as Triage Nurse
    participant BE as Node.js Backend
    participant DB as MongoDB
    participant AI as FastAPI AI Service

    N->>BE: GET /api/v1/patients/search?q=Jane+Doe
    BE-->>N: [] (no match)

    N->>BE: POST /api/v1/patients<br/>{name, dob, sex, contact, allergies}
    BE->>DB: Insert patient document
    BE->>DB: Write audit log (patient_created)
    BE-->>N: 201 Created {patientId}

    N->>BE: POST /api/v1/triage/intake<br/>{patientId, vitals, chiefComplaint, arrivalMode}
    BE->>DB: Insert triage event (status: pending_ml)
    BE->>AI: POST /v1/predict {vitals}
    AI-->>BE: {acuity_predicted: 2, shap_features, disclaimer}
    BE->>DB: Update triage event (ml_suggestion: 2, model_version)
    BE->>DB: Write audit log (triage_intake_submitted)
    BE-->>N: 200 OK {triageEventId, ml_suggestion: 2,<br/>shap_features, disclaimer}

    Note over N: Nurse reviews suggestion and escalates

    N->>BE: PATCH /api/v1/triage/{triageEventId}/confirm<br/>{confirmed_acuity: 2, confirmed_by: doctorId}<br/>(Doctor token)
    BE->>DB: Update triage event (confirmed_acuity: 2, status: confirmed)
    BE->>DB: Write audit log (acuity_confirmed)
    BE-->>N: 200 OK {triageEventId, status: confirmed}
```

---

### 8.3 Hospital Bed Reservation Workflow

```mermaid
sequenceDiagram
    participant CO as Coordination Operator
    participant BE as Node.js Backend
    participant DB as MongoDB
    participant WS as Socket.IO Server

    CO->>BE: GET /api/v1/hospitals?bedType=ICU&lat=51.5&lng=-0.1
    BE->>DB: Query hospitals with icu_beds_available > 0, sorted by distance
    BE-->>CO: [{hospitalId, name, icu_beds_available, distance_km}]

    CO->>BE: POST /api/v1/reservations<br/>{patientId, hospitalId, bedType: ICU}
    BE->>DB: findOneAndUpdate hospitals<br/>WHERE _id=hospitalId AND icu_beds_available >= 1<br/>$inc: {icu_beds_available: -1}  ← atomic
    alt Beds available (document returned)
        BE->>DB: Insert reservation document (status: pending)
        BE->>DB: Write audit log (reservation_created)
        BE->>WS: Emit bed_count:update to room hospital:<hospitalId>
        BE-->>CO: 201 Created {reservationId, status: pending}
    else No beds (null returned from findOneAndUpdate)
        BE-->>CO: 409 Conflict {error: "No ICU beds available"}
    end
```

**Concurrency safety:** The `findOneAndUpdate` with the `icu_beds_available >= 1` condition in the query filter is MongoDB's native atomic document-level operation. If two requests arrive simultaneously for the last bed, MongoDB's document-level locking guarantees exactly one succeeds. No application-level locking is needed.

---

### 8.4 Ambulance Tracking Workflow

```mermaid
sequenceDiagram
    participant AO as Ambulance Operator (Mobile Browser)
    participant BE as Node.js Backend + Socket.IO
    participant DB as MongoDB
    participant CO as Coordination Operator (Browser)

    Note over AO,BE: Initial connection
    AO->>BE: Socket.IO connect {auth: {token: JWT}}
    BE->>BE: Verify JWT → role = AMBULANCE_OPERATOR
    BE->>BE: Join room ambulance:<ambulanceId>
    BE-->>AO: connected

    Note over CO,BE: Coordinator connects
    CO->>BE: Socket.IO connect {auth: {token: JWT}}
    BE->>BE: Verify JWT → role = COORDINATION_OPERATOR
    BE->>BE: Join room ambulance:global
    BE-->>CO: connected

    Note over AO: Assignment received
    BE->>AO: Emit assignment:new {patientId, destinationHospitalId}

    loop Every ~5 seconds while en route
        AO->>BE: Emit location:push {lat: 51.5102, lng: -0.1256}
        BE->>DB: Push to ambulance.location_history<br/>{lat, lng, timestamp}
        BE->>DB: Update ambulance.current_location
        BE->>BE: Emit ambulance:location_update<br/>to room ambulance:global
        BE-->>CO: ambulance:location_update<br/>{ambulanceId, lat, lng, timestamp}
    end

    AO->>BE: PATCH /api/v1/ambulances/{id}/status<br/>{status: "at-hospital"}
    BE->>DB: Update ambulance.status
    BE->>DB: Write audit log (ambulance_status_update)
    BE->>BE: Emit ambulance:status_change to ambulance:global
    BE-->>CO: ambulance:status_change {ambulanceId, status: "at-hospital"}
```

---

## 9. Docker Deployment Architecture

### Local Development — docker-compose.yml Structure

```yaml
# Conceptual structure — not production-ready configuration
services:

  frontend:
    build: ./frontend
    ports: ["5173:5173"]          # Vite dev server
    volumes: ["./frontend/src:/app/src"]  # Hot reload
    environment:
      VITE_API_URL: http://localhost:3001

  backend:
    build: ./backend
    ports: ["3001:3001"]
    volumes: ["./backend/src:/app/src"]   # Nodemon watch
    environment:
      MONGO_URI: mongodb://mongodb:27017/triagex
      AI_SERVICE_URL: http://ai-service:8000
      AI_API_KEY: ${AI_API_KEY}
      JWT_SECRET: ${JWT_SECRET}
      JWT_REFRESH_SECRET: ${JWT_REFRESH_SECRET}
      SMTP_HOST: ${SMTP_HOST}
      SMTP_PORT: ${SMTP_PORT}
      SMTP_USER: ${SMTP_USER}
      SMTP_PASS: ${SMTP_PASS}
    depends_on:
      mongodb:
        condition: service_healthy
      ai-service:
        condition: service_healthy

  ai-service:
    build: ./ai-service
    # No ports mapping to host — internal network only
    environment:
      AI_API_KEY: ${AI_API_KEY}
      ACTIVE_MODEL_VERSION: ${ACTIVE_MODEL_VERSION:-v1.0.0}
    volumes: ["./ai-service/models:/app/models:ro"]  # Read-only model mount
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      timeout: 5s
      retries: 3

  mongodb:
    image: mongo:7
    # No ports mapping to host
    volumes: ["mongo_data:/data/db"]
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 3

volumes:
  mongo_data:
```

### Network Isolation

All services share a single Docker bridge network `triagex_net`. The key isolation properties:

| Service | Reachable from host | Reachable from frontend container | Reachable from backend container |
|---|:---:|:---:|:---:|
| `frontend` | ✓ (port 5173) | — | ✓ |
| `backend` | ✓ (port 3001) | ✓ | — |
| `ai-service` | ✗ | ✗ | ✓ |
| `mongodb` | ✗ | ✗ | ✓ |

The frontend container communicates with the backend via the browser (not container-to-container), so the browser uses `http://localhost:3001`. The backend communicates with `ai-service` using the Docker internal DNS name `http://ai-service:8000`.

### Environment Variables

All secrets are injected via a `.env` file (never committed to git):

```
# .env.example (committed — no real values)
AI_API_KEY=
JWT_SECRET=
JWT_REFRESH_SECRET=
MONGO_URI=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
ACTIVE_MODEL_VERSION=v1.0.0
```

---

## 10. Testing Strategy

### Backend

| Level | Tool | Scope | Target |
|---|---|---|---|
| Unit | Jest | Service functions, utility functions | Business logic in isolation, mocked DB and external services |
| Integration | Jest + Supertest | Route handlers + real MongoDB (test database) | Full request/response cycle, auth middleware, RBAC |
| Contract | Manual / Postman | Backend ↔ AI Service | Verify inference API schema compatibility |

**Key test cases required:**
- Concurrent reservation attempt (two requests, one remaining bed) → exactly one 201, one 409.
- Triage intake with AI service down → 200 with `ml_suggestion: null`, no 500.
- Role escalation attempts → 403 for every unauthorized role/endpoint combination.
- Acuity override without reason field → 422 validation error.
- Audit log entry created for every required action (SEC-004).

### AI Service

| Level | Tool | Scope |
|---|---|---|
| Unit | pytest | Predictor, explainer, schema validation |
| Schema | pytest | Valid input → valid response shape; invalid input → HTTP 422 |
| Performance | pytest-benchmark or locust | Single prediction < 2s under warm service |

### Frontend

| Level | Tool | Scope |
|---|---|---|
| Component | Vitest + React Testing Library | Individual components in isolation |
| End-to-end | Playwright | Critical user journeys (intake form, login, reservation) |

---

## 11. Observability Strategy

### Structured Logging

Both services use structured JSON logging:

**Backend (pino or winston):**
```json
{ "level": "info", "requestId": "uuid", "userId": "...", "method": "POST",
  "path": "/api/v1/triage/intake", "statusCode": 200, "durationMs": 143 }
```

**AI Service (Python logging + JSON formatter):**
```json
{ "level": "INFO", "modelVersion": "v1.2.0", "durationMs": 380,
  "acuity_predicted": 2, "requestId": "..." }
```

Logs **must not** contain patient names, national IDs, clinical vitals, or other PHI. All patient references use system-generated IDs only.

### Health Endpoints

| Service | Endpoint | Returns |
|---|---|---|
| Backend | `GET /health` | `{ status: "ok", uptime, mongoConnected }` |
| AI Service | `GET /health` | `{ status: "ok", modelVersion, modelLoaded }` |

Docker Compose uses these health endpoints to gate `depends_on` conditions.

### Metrics (Future)

For the prototype, structured logs are sufficient. When moving toward production:
- Add Prometheus counters/histograms to both services.
- Expose `/metrics` endpoints.
- Deploy Grafana + Prometheus sidecar containers.

---

## 12. Architectural Decisions

### AD-01: Single Node.js process, not micro-services

**Decision:** One Express application with module separation rather than separate services per domain.  
**Rationale:** The prototype team is small. Micro-services add network overhead, service discovery, distributed tracing, and independent deployment pipelines without meaningful isolation benefits at this scale. Module boundaries are enforced structurally within the codebase. If a module needs to be extracted later (e.g., reservation service under high load), the boundary is already defined.  
**Risk:** A bug in one module can affect all modules. Mitigated by comprehensive integration tests and the centralized error handler.

### AD-02: AI service on internal network only, reached via backend proxy

**Decision:** FastAPI is not exposed externally. All clients reach it through the Node.js backend.  
**Rationale:** The inference path requires authentication, RBAC enforcement, audit logging, and timeout handling — all of which the backend provides. Direct client-to-AI access would bypass all of these. This also means the AI service's API key never leaves the server environment.  
**Risk:** The backend becomes a bottleneck for high-frequency inference calls. Mitigated by keeping inference stateless and fast (< 2s SLA). Horizontal scaling of the backend is the relief valve.

### AD-03: MongoDB `findOneAndUpdate` for concurrency-safe bed reservation

**Decision:** Use an atomic `findOneAndUpdate` with a conditional query (`icu_beds_available >= 1`) rather than optimistic locking with version fields or application-level mutexes.  
**Rationale:** MongoDB's document-level write locks guarantee that concurrent updates to the same hospital document are serialized. The condition in the query filter acts as the availability check and the decrement atomically. This is simpler than optimistic locking (no retry loop required) and avoids the need for Redis or any distributed lock mechanism.  
**Risk:** This only protects the bed count field. If multiple fields need to be updated atomically across documents, a MongoDB multi-document transaction would be needed. For v1, all reservation data is scoped to two documents (hospital + new reservation record), which is manageable.

### AD-04: Socket.IO co-located with Express, not a separate service

**Decision:** Socket.IO attaches to the same HTTP server as Express.  
**Rationale:** Shared authentication context, shared in-process data, simpler deployment. If horizontal scaling is needed later, Socket.IO supports a Redis adapter for multi-instance coordination; this can be added without architectural changes.  
**Risk:** WebSocket connections are long-lived and consume file descriptors. High concurrent connections could starve HTTP handler threads. Monitor connection counts during load testing.

### AD-05: Refresh tokens stored server-side in MongoDB

**Decision:** Refresh tokens are persisted in a `refresh_tokens` MongoDB collection with expiry, rather than stateless JWT refresh tokens.  
**Rationale:** Stateless refresh tokens cannot be revoked before expiry. For a healthcare platform where account deactivation must take immediate effect, server-side storage enables instant revocation when a user is deactivated.  
**Risk:** Adds a database lookup on every token refresh. Mitigated by indexing the token hash field and keeping the access token TTL short (15 minutes) to limit refresh frequency.

### AD-06: Audit log as an append-only MongoDB collection with restricted write access

**Decision:** Audit entries are written by the `auditLogger` middleware directly to a dedicated `audit_logs` collection. Application roles other than the middleware service account cannot write to or delete from this collection.  
**Rationale:** Separation of the audit collection prevents application bugs or insider actions from silently modifying the audit trail. MongoDB's role-based access control can restrict write access to the specific service account used by the backend.  
**Risk:** A determined insider with database admin access could still alter logs. Cryptographic hash chaining (each entry hashes the previous) is the stronger solution but is deferred to a future release.

---

## 13. Identified Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | AI service unavailability blocks triage intake | Medium | High | Backend detects timeout and continues with `ml_suggestion: null`. Frontend displays warning. No intake is blocked. |
| R-02 | Concurrent bed reservation race condition | Low (mitigated by AD-03) | High | Atomic `findOneAndUpdate`; integration test with concurrent requests required. |
| R-03 | Socket.IO connection storms on reconnect | Low | Medium | Implement exponential backoff on the client side; set `maxReconnectionAttempts` limit. |
| R-04 | PHI leakage through application logs | Medium | Critical | Structured logging policy enforced at code review. No plaintext patient data in log payloads. |
| R-05 | Model artifact committed to version control after training on credentialed data | Low (process risk) | Critical | `.gitignore` rules for `models/` directory; CI pre-commit hook to block large binary files from restricted data paths. |
| R-06 | JWT secret rotation breaks active sessions | Low | High | Secret rotation procedure: deploy new secret, invalidate all refresh tokens, force re-login. Document in runbook. |
| R-07 | MongoDB single point of failure | Medium | High | Acceptable for prototype. Production path: MongoDB Atlas with replica set or self-hosted replica set. |
| R-08 | MIMIC-IV-ED credentialing delays blocking model training | High | Medium (architecture unaffected) | Backend AI service can run a stub/mock model in development. Architecture is dataset-agnostic. |
| R-09 | Long-lived ambulance WebSocket connections consuming resources | Medium | Medium | Monitor connection counts; set idle timeout for inactive operators; test with realistic concurrent connection load. |
| R-10 | Acuity override audit trail tampered | Low | High | Append-only audit collection (AD-06); each override stored with actor ID, timestamp, and reason. |

---

*End of SYSTEM_ARCHITECTURE.md v0.1-draft*

**Document Control**

| Version | Date | Change |
|---|---|---|
| 0.1-draft | 2026-12-01 | Initial draft |
