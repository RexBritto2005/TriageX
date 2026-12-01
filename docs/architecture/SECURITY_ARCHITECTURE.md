# TRIAGE-X — Security Architecture

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending security review  
**Related documents:**
- `docs/requirements/PROJECT_REQUIREMENTS.md` (Section 11)
- `docs/architecture/SYSTEM_ARCHITECTURE.md`
- `docs/architecture/API_DESIGN.md`

---

## Table of Contents

1. [Security Model Overview](#1-security-model-overview)
2. [Authentication Architecture](#2-authentication-architecture)
3. [RBAC Architecture](#3-rbac-architecture)
4. [Transport Security](#4-transport-security)
5. [Secret and Credential Management](#5-secret-and-credential-management)
6. [Data Protection](#6-data-protection)
7. [Audit Logging Architecture](#7-audit-logging-architecture)
8. [Internal Service Security](#8-internal-service-security)
9. [Input Validation and Injection Prevention](#9-input-validation-and-injection-prevention)
10. [Error Handling Security](#10-error-handling-security)
11. [Account Lockout and Brute-Force Protection](#11-account-lockout-and-brute-force-protection)
12. [Privacy Controls](#12-privacy-controls)
13. [Security Risks and Mitigations](#13-security-risks-and-mitigations)
14. [Unresolved Security Decisions](#14-unresolved-security-decisions)

---

## 1. Security Model Overview

TRIAGE-X operates in a healthcare context with the following threat model assumptions:

- **Authorized insiders are the primary risk.** All users are authenticated staff. The main threats are accidental over-privileged access, deliberate insider data access, and clinical errors amplified by unauthorized overrides.
- **External network access is limited.** Only the backend and frontend are exposed externally. The AI service and MongoDB are internal to the Docker network.
- **This is a research prototype.** Enterprise controls (HSM key management, WAF, SIEM integration) are noted as future requirements but not implemented in v1.
- **Clinical safety is a security concern.** A tampered acuity prediction or an unauthorized override is a patient safety issue, not just an IT security event. Audit integrity is treated as equivalent in importance to authentication.

### Threat Surface Map

```mermaid
graph LR
    subgraph External Threats
        AT[Attacker<br/>Internet]
        UI[Authorized User<br/>Browser]
    end

    subgraph Attack Surface
        FE[React Frontend<br/>Public]
        BE[Node.js Backend<br/>Public]
    end

    subgraph Internal Only
        AI[FastAPI AI<br/>Internal]
        DB[MongoDB<br/>Internal]
    end

    AT -- HTTPS --> FE
    AT -- HTTPS --> BE
    UI -- HTTPS + WSS --> BE
    UI -- serves --> FE
    BE -- Internal HTTP --> AI
    BE -- Mongoose --> DB

    AT -. blocked .-> AI
    AT -. blocked .-> DB

    style AT fill:#ffcccc,stroke:#cc0000
    style AI fill:#ffe4b5,stroke:#cc8800
    style DB fill:#ffe4e4,stroke:#cc0000
    style BE fill:#d4ffd4,stroke:#006600
    style FE fill:#d4edff,stroke:#0066cc
```

---

## 2. Authentication Architecture

### Token Strategy

TRIAGE-X uses a **short-lived JWT access token + server-side refresh token** pattern.

| Token | Type | Storage | Lifetime | Revocable |
|---|---|---|---|---|
| Access token | Signed JWT (HS256) | Client memory / `Authorization` header | 15 minutes | No (expires naturally) |
| Refresh token | Opaque random string | HttpOnly cookie OR request body | 7 days | Yes (server-side, MongoDB) |

**Why server-side refresh tokens?**  
Stateless refresh tokens cannot be revoked immediately. For a healthcare system where deactivating an account must take effect within seconds (e.g., a compromised or terminated employee), server-side storage with instant revocation is required. The 15-minute access token TTL limits the exposure window between account deactivation and all tokens expiring.

### JWT Structure

```json
// Header
{ "alg": "HS256", "typ": "JWT" }

// Payload
{
  "sub":        "userId_as_string",
  "role":       "triage_nurse",
  "facilityId": "hospitalId_as_string",   // null for facility-independent roles
  "iat":        1701432000,
  "exp":        1701432900,                // 15 minutes
  "jti":        "unique_token_id"          // for future blacklisting
}
```

**Claims used for authorization:**
- `sub` — identifies the actor; used in audit logs.
- `role` — drives RBAC middleware decisions.
- `facilityId` — drives facility-scoped data isolation without an extra DB query on every request.

**JWT secrets:**
- Stored in environment variables (`JWT_SECRET`, `JWT_REFRESH_SECRET`).
- Never hardcoded or committed to version control.
- Separate secrets for access and refresh tokens; rotating one does not invalidate the other.
- Minimum 32 bytes of random entropy recommended.

### Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant BE as Backend
    participant DB as MongoDB

    C->>BE: POST /auth/login {email, password}
    BE->>DB: Find user by email
    BE->>BE: bcrypt.compare(password, hash)
    alt Credentials valid and account active
        BE->>DB: Insert refresh_token {hash, userId, expiresAt}
        BE-->>C: 200 {accessToken: JWT, refreshToken: opaque}
    else Invalid credentials
        BE->>DB: Write audit log (user_login_failed)
        BE-->>C: 401 INVALID_CREDENTIALS (generic message)
    end

    Note over C,BE: 15 minutes later...
    C->>BE: POST /auth/refresh {refreshToken}
    BE->>DB: Find by token_hash WHERE revoked=false AND expiresAt > now
    alt Valid refresh token
        BE->>DB: Optionally rotate: revoke old, insert new refresh token
        BE-->>C: 200 {accessToken: new JWT}
    else Invalid / expired
        BE-->>C: 401 TOKEN_EXPIRED
    end

    C->>BE: POST /auth/logout {refreshToken}
    BE->>DB: Update refresh_token SET revoked=true
    BE-->>C: 200 OK
```

### Password Management

| Requirement | Implementation |
|---|---|
| Hashing algorithm | bcrypt with cost factor 12 (minimum) |
| Salt | Automatically generated per-password by bcrypt |
| Plaintext storage | Never — hash stored only |
| Password reset | Time-limited (30 min), single-use, random token (32 bytes, cryptographically random) |
| Reset token storage | SHA-256 hash stored in DB; raw token emailed once |
| Initial password | Account creation sends reset token email; user sets password on first login |
| Minimum password length | 10 characters (enforced at API layer) |

### Account Lockout

After 5 consecutive failed login attempts (configurable), the account is temporarily locked for a configurable duration (default: 15 minutes). After the lockout period, login attempts are allowed again. A system administrator can manually unlock an account at any time.

The lockout state is stored on the user document:
```js
{
  failedLoginAttempts: Number,  // incremented on each failure, reset on success
  lockedUntil: Date             // null when not locked
}
```

The login endpoint checks `lockedUntil > now` and returns a generic 401 (not a specific lockout message, to avoid enumeration).

---

## 3. RBAC Architecture

### Role Definitions

```
system_admin
  → Unrestricted access to all resources
  → Cannot be created by any other role

hospital_admin
  → Full access to own facility's data
  → Can create: doctor, triage_nurse, ambulance_operator (own facility only)
  → Cannot access other facilities' clinical data

doctor
  → Read/write access to patient records at own facility
  → Sole role authorized to confirm or override acuity
  → Cannot access other facilities

triage_nurse
  → Can register patients and submit triage intake
  → Can view patient records at own facility
  → Cannot override acuity (can only suggest escalation)
  → Cannot manage users

ambulance_operator
  → Can update status and push location for own assigned ambulance
  → Cannot access patient clinical records

coordination_operator
  → Read access to all hospitals' bed availability and ambulance locations
  → Can create and cancel reservations
  → Can assign ambulances
  → Cannot access patient-level clinical records
```

### Middleware Implementation

Authorization is a two-layer check:

**Layer 1 — Route-level role gate (`authorize` middleware):**
```js
// Factory pattern
authorize('doctor', 'system_admin')
// → Returns 403 if req.user.role is not in the list
```

**Layer 2 — Resource-level ownership check (inside the service):**
```js
// Example: hospital_admin can only modify their own facility
if (user.role === 'hospital_admin' && hospital.id !== user.facilityId) {
  throw new ForbiddenError('You do not have access to this facility.');
}
```

Layer 2 is essential. Layer 1 alone would allow any `hospital_admin` to modify any hospital by guessing the ID. Both layers must pass for the operation to proceed.

### Permission Matrix (Implementation Reference)

| Endpoint | system_admin | hospital_admin | doctor | triage_nurse | ambulance_operator | coordination_operator |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| POST /patients | ✓ | — | ✓ | ✓ | — | ✓ |
| GET /patients/:id | ✓ | — | ✓ (own facility) | ✓ (own facility) | — | — |
| POST /triage/intake | — | — | ✓ | ✓ | — | — |
| PATCH /triage/:id/confirm | — | — | ✓ | — | — | — |
| POST /hospitals | ✓ | ✓ (own) | — | — | — | — |
| PATCH /hospitals/:id/beds | ✓ | ✓ (own) | — | — | — | — |
| POST /reservations | ✓ | ✓ (own) | — | — | — | ✓ |
| POST /reservations/:id/cancel | ✓ | ✓ (own) | — | — | — | ✓ |
| POST /ambulances/:id/assign | ✓ | — | — | — | — | ✓ |
| PATCH /ambulances/:id/status | ✓ | — | — | — | ✓ (own) | ✓ |
| location:push (Socket.IO) | — | — | — | — | ✓ (own) | — |
| GET /audit | ✓ | ✓ (own facility) | — | — | — | — |
| POST /users | ✓ | ✓ (scoped) | — | — | — | — |

---

## 4. Transport Security

### HTTPS

- All client-to-server communication uses HTTPS (TLS 1.2 minimum; TLS 1.3 preferred).
- In local Docker Compose development, plain HTTP is acceptable for localhost-only traffic.
- In any shared or production environment, TLS must be terminated at a reverse proxy (nginx or cloud load balancer) in front of the Node.js backend.
- Strict-Transport-Security (HSTS) header is set by the reverse proxy.

### WebSocket Security

- Socket.IO connections use `wss://` (WebSocket Secure) in production, sharing the same TLS certificate as the HTTP backend.
- Authentication is enforced at the handshake phase via the `io.use` middleware before any event handlers fire. Unauthenticated connections are disconnected immediately.

### Security Headers (HTTP)

The backend sets the following security headers on all responses via the `helmet` middleware:

| Header | Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Content-Security-Policy` | Restricted to own origin; no inline scripts |
| `X-XSS-Protection` | `1; mode=block` (legacy browsers) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `geolocation=(self)` (required for ambulance location) |

### CORS

CORS is configured with an explicit allowlist:
- In development: `http://localhost:5173`
- In production: the specific production frontend origin

Wildcard (`*`) origins are never permitted.

---

## 5. Secret and Credential Management

### Hierarchy

```
Secrets
├── JWT_SECRET                  → HS256 signing key for access tokens
├── JWT_REFRESH_SECRET          → Signing key for refresh token hashes
├── AI_API_KEY                  → Shared secret between backend and AI service
├── MONGO_URI                   → Includes credentials; never logged
├── SMTP_USER / SMTP_PASS       → Email delivery credentials
└── NATIONAL_ID_ENCRYPTION_KEY  → AES-256 key for field-level encryption (P2)
```

### Rules

1. All secrets are provided via environment variables, never hardcoded.
2. `.env` files containing real values are listed in `.gitignore` and never committed.
3. Only `.env.example` with empty values is committed.
4. No secret value ever appears in a log line. The `MONGO_URI` and `SMTP_PASS` environment variable names are explicitly excluded from any structured log dump.
5. In CI/CD, secrets are injected via pipeline environment variables (GitHub Actions secrets, etc.), never stored in the repository.
6. Secret rotation procedure:
   - JWT_SECRET: Rotate by deploying a new value. All access tokens are immediately invalidated (users must re-login after the 15-minute window). Refresh tokens are invalidated server-side before rotation.
   - AI_API_KEY: Rotate by updating both backend and AI service simultaneously in a coordinated deployment.
   - MONGO_URI credentials: Rotate via the MongoDB admin interface; update backend environment and redeploy.

---

## 6. Data Protection

### Password Hashing

```js
// bcrypt with cost factor 12 — synchronous comparison only in auth service
const hash = await bcrypt.hash(plaintext, 12);
const valid = await bcrypt.compare(plaintext, hash);
```

Passwords are never:
- Stored in plaintext anywhere.
- Logged (even in debug mode).
- Returned in any API response.
- Transmitted between services.

### Field-Level Encryption (P2 — National ID)

Application-layer AES-256-GCM encryption for sensitive identifier fields:

```
encrypt(plaintext, key) → { iv, ciphertext, authTag } → stored as base64 string
decrypt(storedString, key) → plaintext
```

The encryption key is loaded from an environment variable and never stored in MongoDB. Without the key, encrypted fields are opaque. This is classified as P2 for the prototype.

### PHI in Logs

**Prohibited log content:**
- Patient full names
- Dates of birth
- National ID numbers
- Clinical vitals (vital signs, diagnoses)
- Chief complaint free text

**Permitted log content:**
- System-generated IDs (patient ObjectId, triage event ID)
- Request metadata (method, path, status code, duration)
- User IDs and roles
- Action types

Code review must check log statements for PHI before merge.

### Database Security

- MongoDB listens only on the internal Docker network. No external port binding.
- Application credentials use a dedicated MongoDB user with the minimum required permissions:
  - Read/write on `triagex` database collections.
  - Read-only on `audit_logs` for the application user.
  - Write-only on `audit_logs` for the audit middleware service account (separate credential).
- In production, MongoDB authentication must be enabled (`--auth` flag).

---

## 7. Audit Logging Architecture

### Design

The audit log is an **append-only event stream**. Its integrity properties:

- Written by the backend middleware, not by application code that could be bypassed.
- The MongoDB user that the application uses has no `delete` or `update` permissions on the `audit_logs` collection.
- System administrators can query audit logs but cannot modify them through the application API.

### Middleware Implementation

The `auditLogger` middleware runs **after** route handlers respond, capturing:
- The request actor (from the authenticated JWT)
- The action type (determined by the route handler)
- The target resource (populated by the route handler in `res.locals`)
- The outcome (HTTP status code ≥ 400 → `failure`)

```
Route handler sets:
  res.locals.auditAction = 'acuity_overridden'
  res.locals.auditTargetType = 'triage_event'
  res.locals.auditTargetId = triageEventId

auditLogger reads req.user, res.locals, res.statusCode, req.ip, req.requestId
auditLogger writes to audit_logs collection (non-blocking — fire and forget on success)
```

If the audit log write fails, the event is logged to the application error log at `ERROR` level. The original response to the client is **not** affected — an audit write failure is not a reason to return an error to the user, but it must be monitored and alerted on.

### Covered Events

All events listed in `audit_logs.action` in `DATABASE_DESIGN.md` Section 4.8 are covered. The middleware is attached to routes rather than opt-in; routes must explicitly suppress audit logging (not opt in), making omission the safer default.

### Integrity Enhancement (Future)

For stronger tamper evidence, a hash chain can be added:
```js
// Each new entry hashes the previous entry's _id + timestamp
{
  ...entry,
  previous_hash: sha256(previousEntry._id + previousEntry.timestamp)
}
```

This makes undetected modification of a past entry detectable by traversing the chain. Deferred to a future security hardening sprint.

---

## 8. Internal Service Security

### AI Service Access Control

The FastAPI AI service is protected by a shared API key:

```
Backend → AI Service: X-API-Key: <secret>
```

The AI service's `api_key_auth.py` middleware validates this header on every request. Requests without a valid key receive HTTP 401.

The key is:
- Generated as a cryptographically random 32-byte string.
- Stored in environment variables on both services.
- Never logged on either service.
- Rotatable without data migration.

### Network Isolation

The Docker Compose configuration does not expose the AI service's port 8000 to the host machine (`ports` section is omitted for `ai-service`). The AI service is reachable only via the internal `triagex_net` Docker bridge network, by other containers on that network.

This means:
- An external attacker cannot reach the AI service directly even if they know the port.
- A developer cannot accidentally test the AI service from their laptop without going through the backend.

### MongoDB Access

MongoDB port 27017 is not exposed to the host machine. The backend connects via internal Docker DNS (`mongodb:27017`). MongoDB authentication is enabled in production. In development, authentication may be relaxed but must be re-enabled before any shared or clinical deployment.

---

## 9. Input Validation and Injection Prevention

### Request Validation

All incoming request bodies are validated before reaching the controller:

- **Node.js backend:** `express-validator` or `joi` schemas defined per route. Invalid inputs return HTTP 422 with structured field-level errors before any business logic executes.
- **AI service:** Pydantic models in FastAPI enforce types, ranges, and enum values. Invalid inputs return HTTP 422 automatically.

Validation rules cover:
- Required vs. optional fields
- Type coercion limits (no auto-converting strings to numbers)
- Range checks (vital sign plausible ranges)
- Enum membership (role, status, bed type, arrival mode)
- String length limits (prevent excessively large free-text fields)
- ObjectId format validation (24-character hex string)

### NoSQL Injection Prevention

MongoDB queries constructed through Mongoose are parameterized by design — Mongoose does not concatenate user input into query strings. Additional measures:

1. All query filters use typed ObjectId fields or string literals, never raw user input as operator objects.
2. The `express-mongo-sanitize` middleware strips any request fields that contain MongoDB operator characters (`$`, `.`) before they reach route handlers.
3. Query parameters used in `$text` search are passed as-is to MongoDB's text index, which does not execute arbitrary operators.

### SQL/Command Injection

No SQL database or shell commands are used. This attack surface does not apply.

### XSS Prevention

- The backend returns `Content-Type: application/json` on all API responses. It never renders HTML from user data.
- The React frontend uses JSX rendering, which escapes user-provided strings by default. `dangerouslySetInnerHTML` is never used with untrusted data.
- The `Content-Security-Policy` header blocks inline script execution.

---

## 10. Error Handling Security

### Principle: Error detail is for logs, not responses

```js
// Application error handler — centralised in middleware/errorHandler.js

if (err instanceof AppError) {
  // Known, expected error — safe to surface the message
  res.status(err.statusCode).json({ success: false, error: { code: err.code, message: err.message } });
} else {
  // Unknown error — log full details, return generic message only
  logger.error({ err, requestId: req.requestId }, 'Unhandled error');
  res.status(500).json({ success: false, error: { code: 'INTERNAL_ERROR', message: 'An unexpected error occurred.' } });
}
```

Stack traces, database error details, and internal service URLs are never returned in HTTP responses. They are captured in structured logs only.

### Validation Errors

Validation errors (HTTP 422) return field-level detail safe for display:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "fields": [
      { "field": "vitals.heartRateBpm", "message": "Must be a number between 20 and 300." }
    ]
  }
}
```

No internal implementation detail (stack trace, Mongoose path name, MongoDB collection name) is included.

---

## 11. Account Lockout and Brute-Force Protection

### Login Rate Limiting

The login endpoint is rate-limited to 10 attempts per 15-minute window per IP address (configurable). This is enforced before bcrypt comparison, preventing timing-based enumeration on slow hash computation.

### Account Lockout

After 5 consecutive failed login attempts (tracked per account, not per IP):
- `lockedUntil` is set to `now + 15 minutes`.
- The login response remains HTTP 401 with the generic `INVALID_CREDENTIALS` message. The lockout status is not revealed.
- An audit log entry is written with action `user_account_locked`.
- An administrator can clear the lockout manually.

### Credential Stuffing

For the prototype, rate limiting and account lockout are the primary controls. In production, consider:
- IP-based reputation checks.
- CAPTCHA after N failed attempts.
- Anomalous login time/location detection.

---

## 12. Privacy Controls

### Patient Data Access

Patient records are accessible only to users with an active, authorized role at the same facility as the treating team:

```js
// Service layer check
if (user.role === 'doctor' || user.role === 'triage_nurse') {
  // Inject facility filter — user can only see patients at their facility
  query.hospitalId = user.facilityId;
}
```

This filter is applied at the service layer, not the frontend. Frontend filtering is UX only.

### Cross-Facility Access

A `coordination_operator` can see aggregated hospital data (bed counts, hospital names) but cannot access individual patient records. This is enforced by the RBAC permission matrix — the patient endpoints return 403 for `coordination_operator` role.

A `system_admin` has access to all patient records. Each access is recorded in the audit log.

### Bulk Export

No endpoint returns a bulk export of all patient records for any role below `system_admin`. Even `system_admin` bulk exports are gated behind audit log entries.

### Right to Erasure (Future)

GDPR or equivalent right-to-erasure is not implemented in v1. The soft-delete pattern allows future implementation without schema changes. A future "anonymize" operation would:
1. Replace identifying fields with anonymized values.
2. Record the anonymization in the audit log.
3. Preserve the record structure (required for statistical and clinical record integrity).

---

## 13. Security Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| SEC-R01 | JWT secret exposed through misconfigured logging | Low | Critical | Never log environment variables; use structured logging config to exclude secret keys |
| SEC-R02 | Insider accesses patient records outside their facility | Medium | High | Facility-scoped queries enforced server-side; audit log captures every patient_viewed event |
| SEC-R03 | Brute-force login attack | Medium | High | Rate limiting (10/15min per IP) + account lockout (5 attempts) |
| SEC-R04 | Stolen access token used after account deactivation | Medium | High | 15-minute access token TTL limits exposure window; deactivation revokes all refresh tokens immediately |
| SEC-R05 | PHI leaked in application logs | Medium | Critical | Log policy enforced at code review; structured logging with field exclusions |
| SEC-R06 | MongoDB exposed to internet via misconfigured Docker port | Low | Critical | MongoDB has no host port mapping in Docker Compose; verified during deployment |
| SEC-R07 | AI service accessed directly (bypassing auth/audit) | Low | High | AI service bound to internal Docker network only; no host port exposure |
| SEC-R08 | Acuity override recorded without reason | Medium | High | Service-layer validation requires `overrideReason` for `clinician_override` confirmationType; API returns 422 |
| SEC-R09 | Audit log deleted or modified by DB admin | Low | High | MongoDB user permissions restrict application from modifying audit_logs; physical DB access is an infrastructure control |
| SEC-R10 | NoSQL injection via request body | Low | High | `express-mongo-sanitize` strips operator characters; Mongoose parameterizes queries |
| SEC-R11 | AI disclaimer stripped before display | Low | Critical | Backend validates disclaimer is present in AI response; frontend required to display it; clinical acceptance criteria includes disclaimer visibility test |
| SEC-R12 | Location data for ambulance operator tracked without consent | Medium | Medium | Operator actively pushes location via `location:push` event; passive background tracking not implemented in this release |

---

## 14. Unresolved Security Decisions

| ID | Decision | Options | Owner |
|---|---|---|---|
| SD-01 | Refresh token storage location: HttpOnly cookie vs. response body + localStorage | Cookies are more secure against XSS; response body is simpler for mobile/non-browser clients | Backend Lead + Security |
| SD-02 | Field-level encryption key management: environment variable vs. managed KMS (AWS KMS, HashiCorp Vault) | Env variable is simpler for prototype; KMS provides auditable key access and rotation | Security Lead |
| SD-03 | HTTPS enforcement mechanism: nginx reverse proxy vs. Node.js built-in TLS vs. cloud load balancer | Nginx is the standard choice; built-in TLS in Node adds complexity; cloud LB is easiest in production | DevOps + Security |
| SD-04 | Audit log hash chaining for tamper evidence | Implementation complexity vs. security benefit for prototype | Security Lead |
| SD-05 | Whether `ambulance_operator` JWT should encode the `ambulanceId` as a claim, or whether this is looked up at connection time | Encoding in JWT prevents the operator from pushing location for a different ambulance without a re-login; lookup is more flexible | Backend Lead |
| SD-06 | CORS policy for production: how to handle multiple environment origins (staging, prod) | Allowlist approach vs. regex-based origin matching | Backend Lead |

---

*End of SECURITY_ARCHITECTURE.md v0.1-draft*

**Document Control**

| Version | Date | Change |
|---|---|---|
| 0.1-draft | 2026-12-01 | Initial draft |
