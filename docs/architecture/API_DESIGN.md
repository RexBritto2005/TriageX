# TRIAGE-X — API Design

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending engineering review

---

## Table of Contents

1. [API Design Principles](#1-api-design-principles)
2. [Versioning Strategy](#2-versioning-strategy)
3. [Base URL and Format Conventions](#3-base-url-and-format-conventions)
4. [Authentication Endpoints](#4-authentication-endpoints)
5. [User Management Endpoints](#5-user-management-endpoints)
6. [Patient Endpoints](#6-patient-endpoints)
7. [Triage Endpoints](#7-triage-endpoints)
8. [Hospital Endpoints](#8-hospital-endpoints)
9. [Reservation Endpoints](#9-reservation-endpoints)
10. [Ambulance Endpoints](#10-ambulance-endpoints)
11. [Audit Log Endpoints](#11-audit-log-endpoints)
12. [AI Inference API (Internal)](#12-ai-inference-api-internal)
13. [Standard Response Envelopes](#13-standard-response-envelopes)
14. [Error Codes](#14-error-codes)
15. [Rate Limiting](#15-rate-limiting)
16. [Socket.IO Event Reference](#16-socketio-event-reference)

---

## 1. API Design Principles

1. **REST with pragmatic exceptions.** Resources are noun-based. Actions that do not map cleanly to CRUD (e.g., confirming an acuity, assigning an ambulance) are modelled as sub-resource actions using `POST` or `PATCH` on a child path.

2. **Versioning in the path.** All routes are prefixed with `/api/v1/`. When a breaking change is needed, a new prefix `/api/v2/` is introduced. The old version is maintained for a deprecation period.

3. **Consistent envelope.** All responses, including errors, use a consistent JSON envelope. Frontend code can rely on the shape without conditional parsing.

4. **IDs are MongoDB ObjectIds serialized as strings.** Clients treat them as opaque strings.

5. **Timestamps are ISO 8601 UTC strings** in both requests and responses.

6. **Pagination is cursor-based** for large collections (triage events, audit logs) and page/limit for smaller ones. The response always includes pagination metadata.

7. **No sensitive data in URLs.** Patient IDs or names are never embedded in query strings that could appear in server logs. Use request bodies or path params with opaque IDs.

8. **Authorization is documented per endpoint.** Every route table specifies the required role(s). The middleware enforces this; the documentation records the intent.

---

## 2. Versioning Strategy

| Version | Status | Notes |
|---|---|---|
| `/api/v1` | Active | Initial release |
| `/api/v2` | Not started | Introduce only on breaking changes |

A breaking change is any of:
- Removing or renaming a field that clients depend on.
- Changing an HTTP method for an existing route.
- Changing the meaning of an existing status code on a route.
- Removing an endpoint.

Additive changes (new optional fields, new endpoints) do not require a version bump.

---

## 3. Base URL and Format Conventions

```
Development:  http://localhost:3001/api/v1
Production:   https://<domain>/api/v1
```

All requests and responses use `Content-Type: application/json`.

**Pagination query parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | 1 | Page number (1-indexed) |
| `limit` | integer | 20 | Records per page (max 100) |
| `sortBy` | string | `created_at` | Field to sort by |
| `sortOrder` | string | `desc` | `asc` or `desc` |

**Date filtering:**

| Parameter | Format | Description |
|---|---|---|
| `from` | ISO 8601 | Start of date range |
| `to` | ISO 8601 | End of date range |

---

## 4. Authentication Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| POST | `/auth/login` | None | None | Authenticate; receive access + refresh tokens |
| POST | `/auth/refresh` | Refresh token | None | Exchange valid refresh token for new access token |
| POST | `/auth/logout` | Bearer | Any | Revoke current refresh token |
| POST | `/auth/password-reset/request` | None | None | Request a password reset email |
| POST | `/auth/password-reset/confirm` | None | None | Submit reset token + new password |

### POST `/auth/login`

**Request:**
```json
{ "email": "nurse@hospital.org", "password": "••••••••" }
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "accessToken": "<JWT>",
    "refreshToken": "<opaque>",
    "user": {
      "id": "...",
      "fullName": "Jane Smith",
      "role": "triage_nurse",
      "facilityId": "..."
    }
  }
}
```

**Response 401 (wrong credentials OR account not found — intentionally identical):**
```json
{ "success": false, "error": { "code": "INVALID_CREDENTIALS", "message": "Invalid email or password." } }
```

**Response 403 (account deactivated):**
```json
{ "success": false, "error": { "code": "ACCOUNT_INACTIVE", "message": "Account is not active." } }
```

### POST `/auth/refresh`

**Request:**
```json
{ "refreshToken": "<opaque>" }
```

**Response 200:** Same shape as login; returns a new access token (and optionally a rotated refresh token).

**Response 401:** Expired, revoked, or invalid refresh token.

---

## 5. User Management Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| GET | `/users` | Bearer | system_admin | List all users (paginated) |
| POST | `/users` | Bearer | system_admin, hospital_admin | Create user |
| GET | `/users/:id` | Bearer | system_admin, hospital_admin (own facility) | Get user by ID |
| PATCH | `/users/:id` | Bearer | system_admin, hospital_admin (own facility) | Update user (name, role) |
| PATCH | `/users/:id/deactivate` | Bearer | system_admin, hospital_admin (own facility) | Deactivate user |
| POST | `/users/:id/reactivate` | Bearer | system_admin | Reactivate user |

### POST `/users`

**Request:**
```json
{
  "email": "dr.jones@hospital.org",
  "fullName": "Dr. Alice Jones",
  "role": "doctor",
  "facilityId": "64a1b2c3d4e5f6a7b8c9d0e1"
}
```

**Rules:**
- `hospital_admin` may only create users with roles: `doctor`, `triage_nurse`, `ambulance_operator`.
- `hospital_admin` may only create users for their own `facilityId`.
- `system_admin` may create any role.
- Password is not set at creation; a reset token is emailed to the new user.

**Response 201:**
```json
{
  "success": true,
  "data": {
    "id": "...",
    "email": "dr.jones@hospital.org",
    "fullName": "Dr. Alice Jones",
    "role": "doctor",
    "facilityId": "...",
    "isActive": true
  }
}
```

---

## 6. Patient Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| GET | `/patients` | Bearer | system_admin, doctor, triage_nurse, coordination_operator | Search patients |
| POST | `/patients` | Bearer | system_admin, doctor, triage_nurse, coordination_operator | Register patient |
| GET | `/patients/:id` | Bearer | system_admin, doctor, triage_nurse (own facility) | Get patient profile |
| PATCH | `/patients/:id` | Bearer | system_admin, doctor, triage_nurse (own facility) | Update patient profile |
| GET | `/patients/:id/triage-history` | Bearer | system_admin, doctor, triage_nurse (own facility) | Patient's triage event history |

### GET `/patients?q=Jane&dob=1985-03-15&limit=10`

Searches by name fragment (`q`), date of birth (`dob`), or `patientUid`. At least one parameter required.

**Response 200:**
```json
{
  "success": true,
  "data": [
    {
      "id": "...",
      "patientUid": "TXP-20261201-00042",
      "fullName": "Jane Doe",
      "dateOfBirth": "1985-03-15",
      "sex": "female"
    }
  ],
  "meta": { "total": 1, "page": 1, "limit": 10 }
}
```

### POST `/patients`

**Request:**
```json
{
  "fullName": "Jane Doe",
  "dateOfBirth": "1985-03-15",
  "sex": "female",
  "contact": { "phone": "+44 7700 900001" },
  "knownAllergies": ["penicillin"],
  "existingConditions": ["type 2 diabetes"]
}
```

The `nationalId` field (optional) is accepted but stored encrypted.

---

## 7. Triage Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| POST | `/triage/intake` | Bearer | doctor, triage_nurse | Submit emergency intake; triggers ML prediction |
| GET | `/triage/:id` | Bearer | doctor, triage_nurse (own facility), system_admin | Get triage event detail |
| PATCH | `/triage/:id/confirm` | Bearer | doctor | Confirm or override ML acuity suggestion |
| GET | `/triage` | Bearer | doctor, triage_nurse (own facility), system_admin | List triage events (paginated) |

### POST `/triage/intake`

**Request:**
```json
{
  "patientId": "64a1...",
  "arrivalMode": "ambulance",
  "chiefComplaint": "chest pain and shortness of breath",
  "vitals": {
    "heartRateBpm": 118,
    "respRateRpm": 24,
    "o2SaturationPct": 91,
    "systolicBpMmhg": 88,
    "diastolicBpMmhg": 54,
    "temperatureF": 98.6,
    "painScore": 8
  }
}
```

**Response 200** (ML available):
```json
{
  "success": true,
  "data": {
    "triageEventId": "...",
    "status": "awaiting_confirmation",
    "mlSuggestion": {
      "acuityPredicted": 2,
      "confidenceScores": { "1": 0.07, "2": 0.62, "3": 0.24, "4": 0.06, "5": 0.01 },
      "shapFeatures": [
        { "feature": "o2_saturation_pct", "value": 91, "shapValue": 0.38, "direction": "increases_acuity" },
        { "feature": "systolic_bp_mmhg",  "value": 88, "shapValue": 0.31, "direction": "increases_acuity" }
      ],
      "modelVersion": "v1.2.0"
    },
    "disclaimer": "This prediction is advisory. Final triage decisions must be made by a licensed clinician."
  }
}
```

**Response 200** (ML unavailable):
```json
{
  "success": true,
  "data": {
    "triageEventId": "...",
    "status": "awaiting_confirmation",
    "mlSuggestion": null,
    "warning": "ML prediction service is currently unavailable. Acuity must be assigned manually by a clinician."
  }
}
```

### PATCH `/triage/:id/confirm`

**Request (ML accepted):**
```json
{ "confirmedAcuity": 2, "confirmationType": "ml_accepted" }
```

**Request (override):**
```json
{
  "confirmedAcuity": 1,
  "confirmationType": "clinician_override",
  "overrideReason": "Patient became unresponsive during triage; upgraded to Level 1."
}
```

**Validation:** `overrideReason` is required when `confirmationType = clinician_override`. A missing or empty reason returns HTTP 422.

**Response 200:**
```json
{
  "success": true,
  "data": {
    "triageEventId": "...",
    "confirmedAcuity": 1,
    "confirmationType": "clinician_override",
    "confirmedBy": { "id": "...", "fullName": "Dr. Alice Jones" },
    "confirmedAt": "2026-12-01T14:35:22Z",
    "status": "confirmed"
  }
}
```

---

## 8. Hospital Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| GET | `/hospitals` | Bearer | All authenticated | List/search hospitals with bed availability |
| POST | `/hospitals` | Bearer | system_admin, hospital_admin | Register hospital |
| GET | `/hospitals/:id` | Bearer | All authenticated | Get hospital detail |
| PATCH | `/hospitals/:id` | Bearer | system_admin, hospital_admin (own) | Update hospital profile/services |
| PATCH | `/hospitals/:id/beds` | Bearer | system_admin, hospital_admin (own) | Manually update bed counts |
| PATCH | `/hospitals/:id/deactivate` | Bearer | system_admin | Deactivate hospital |

### GET `/hospitals?bedType=icu&lat=51.5074&lng=-0.1278&radius=50`

**Query parameters:**

| Parameter | Description |
|---|---|
| `bedType` | `icu`, `general`, or omit for all |
| `lat`, `lng` | Coordinates for proximity sort |
| `radius` | Search radius in km (default: no limit) |
| `services` | Comma-separated list of required services |

**Response 200:**
```json
{
  "success": true,
  "data": [
    {
      "id": "...",
      "name": "City General Hospital",
      "facilityType": "trauma_center",
      "distanceKm": 3.2,
      "bedCounts": {
        "icuBedsAvailable": 2,
        "generalBedsAvailable": 14,
        "edBaysAvailable": 3
      },
      "emergencyServices": ["cardiac_cath_lab", "neurosurgery"],
      "contactPhone": "+44 20 7946 0000"
    }
  ],
  "meta": { "total": 5, "page": 1, "limit": 20 }
}
```

### PATCH `/hospitals/:id/beds`

Manual bed count update (admin use; e.g., to correct erroneous counts).

**Request:**
```json
{
  "icuBedsAvailable": 3,
  "generalBedsAvailable": 12,
  "edBaysAvailable": 5
}
```

**Validation:** No value may exceed the corresponding `*_total` field. No value may be negative. Returns 422 on violation.

---

## 9. Reservation Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| POST | `/reservations` | Bearer | system_admin, coordination_operator, hospital_admin | Create bed reservation |
| GET | `/reservations` | Bearer | system_admin, coordination_operator, hospital_admin (own) | List reservations (paginated) |
| GET | `/reservations/:id` | Bearer | system_admin, coordination_operator, hospital_admin (own) | Get reservation detail |
| PATCH | `/reservations/:id/confirm` | Bearer | system_admin, coordination_operator, hospital_admin (own) | Confirm reservation (patient en route) |
| PATCH | `/reservations/:id/occupy` | Bearer | system_admin, coordination_operator, hospital_admin (own) | Mark bed as occupied |
| POST | `/reservations/:id/cancel` | Bearer | system_admin, coordination_operator, hospital_admin (own) | Cancel reservation |

### POST `/reservations`

**Request:**
```json
{
  "patientId": "64a1...",
  "hospitalId": "64b2...",
  "bedType": "icu",
  "expectedArrival": "2026-12-01T16:00:00Z"
}
```

**Response 201:**
```json
{
  "success": true,
  "data": {
    "reservationId": "...",
    "patientId": "...",
    "hospitalId": "...",
    "bedType": "icu",
    "status": "pending",
    "expiresAt": "2026-12-01T15:32:00Z",
    "icuBedsAvailableAfter": 1
  }
}
```

**Response 409 (no beds):**
```json
{
  "success": false,
  "error": {
    "code": "NO_BEDS_AVAILABLE",
    "message": "No ICU beds are currently available at the requested hospital."
  }
}
```

**Response 409 (duplicate):**
```json
{
  "success": false,
  "error": {
    "code": "DUPLICATE_RESERVATION",
    "message": "An active reservation already exists for this patient at this hospital for the requested bed type."
  }
}
```

### POST `/reservations/:id/cancel`

**Request:**
```json
{ "reason": "Patient transported to alternative facility." }
```

**Response 200:**
```json
{
  "success": true,
  "data": {
    "reservationId": "...",
    "status": "cancelled",
    "icuBedsRestoredTo": 3
  }
}
```

---

## 10. Ambulance Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| GET | `/ambulances` | Bearer | system_admin, hospital_admin (own), coordination_operator | List ambulances |
| POST | `/ambulances` | Bearer | system_admin, hospital_admin (own) | Register ambulance |
| GET | `/ambulances/:id` | Bearer | system_admin, hospital_admin (own), coordination_operator, ambulance_operator (own) | Get ambulance detail |
| PATCH | `/ambulances/:id` | Bearer | system_admin, hospital_admin (own) | Update ambulance profile |
| POST | `/ambulances/:id/assign` | Bearer | coordination_operator, system_admin | Assign ambulance to triage event |
| PATCH | `/ambulances/:id/status` | Bearer | ambulance_operator (own), coordination_operator, system_admin | Update ambulance status |
| POST | `/ambulances/:id/location` | Bearer | ambulance_operator (own) | Push location update (REST fallback) |

### POST `/ambulances/:id/assign`

**Request:**
```json
{
  "triageEventId": "64c3...",
  "destinationHospitalId": "64b2..."
}
```

**Rules:**
- Ambulance status must be `available`. Returns 409 if not.
- Ambulance status transitions to `assigned` on success.

**Response 200:**
```json
{
  "success": true,
  "data": {
    "ambulanceId": "...",
    "vehicleId": "AMB-007",
    "status": "assigned",
    "assignedTo": {
      "triageEventId": "...",
      "patientId": "...",
      "destinationHospitalId": "..."
    },
    "assignedAt": "2026-12-01T14:40:00Z"
  }
}
```

### PATCH `/ambulances/:id/status`

**Request:**
```json
{ "status": "en_route_scene" }
```

Valid status transitions:
```
available → assigned                    (by: coordination_operator / system_admin — via /assign)
assigned → en_route_scene               (by: ambulance_operator)
en_route_scene → at_scene               (by: ambulance_operator)
at_scene → en_route_hospital            (by: ambulance_operator)
en_route_hospital → at_hospital         (by: ambulance_operator)
at_hospital → available                 (by: ambulance_operator after handoff)
any → out_of_service                    (by: hospital_admin / system_admin)
out_of_service → available              (by: hospital_admin / system_admin)
```

Invalid transitions return HTTP 422.

---

## 11. Audit Log Endpoints

| Method | Path | Auth | Roles | Description |
|---|---|---|---|---|
| GET | `/audit` | Bearer | system_admin | Query audit log |
| GET | `/audit/:id` | Bearer | system_admin | Get single audit entry |

### GET `/audit?actorUserId=...&action=acuity_overridden&from=2026-12-01&to=2026-12-01&limit=50`

Filters are all optional and combinable.

**Response 200:**
```json
{
  "success": true,
  "data": [
    {
      "id": "...",
      "timestamp": "2026-12-01T14:35:22Z",
      "actorUserId": "...",
      "actorRole": "doctor",
      "action": "acuity_overridden",
      "targetType": "triage_event",
      "targetId": "...",
      "outcome": "success",
      "ipAddress": "10.0.1.42",
      "requestId": "uuid",
      "details": "Override from ESI 2 to ESI 1"
    }
  ],
  "meta": { "total": 1, "page": 1, "limit": 50 }
}
```

**Note:** `hospital_admin` can view audit logs for their own facility only. This is enforced by automatically injecting a `facilityId` filter based on the requesting user's facility.

---

## 12. AI Inference API (Internal)

This API is **not** accessible from the internet or the frontend. It is called only by the Node.js backend service. It is documented here for completeness and to define the internal service contract.

**Base URL (internal):** `http://ai-service:8000`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/v1/predict` | X-API-Key header | Run acuity prediction |
| GET | `/health` | None | Service health check |

### POST `/v1/predict`

**Request:**
```json
{
  "heart_rate_bpm": 118,
  "resp_rate_rpm": 24,
  "o2_saturation_pct": 91.0,
  "systolic_bp_mmhg": 88.0,
  "diastolic_bp_mmhg": 54.0,
  "temperature_f": 98.6,
  "pain_score": 8.0,
  "arrival_mode": "AMBULANCE",
  "gender": "F"
}
```

**Response 200:**
```json
{
  "acuity_predicted": 2,
  "confidence_scores": { "1": 0.07, "2": 0.62, "3": 0.24, "4": 0.06, "5": 0.01 },
  "shap_top_features": [
    { "feature": "o2_saturation_pct", "value": 91.0, "shap_value": 0.38, "direction": "increases_acuity" },
    { "feature": "systolic_bp_mmhg",  "value": 88.0, "shap_value": 0.31, "direction": "increases_acuity" },
    { "feature": "heart_rate_bpm",    "value": 118.0, "shap_value": 0.19, "direction": "increases_acuity" }
  ],
  "model_version": "v1.2.0",
  "inference_timestamp": "2026-12-01T14:32:00Z",
  "disclaimer": "This prediction is advisory. Final triage decisions must be made by a licensed clinician."
}
```

**Response 422 (validation error):**
```json
{
  "detail": [
    { "loc": ["body", "o2_saturation_pct"], "msg": "value is not a valid float", "type": "type_error.float" }
  ]
}
```

**Response 401 (missing or invalid API key):**
```json
{ "detail": "Invalid or missing API key." }
```

---

## 13. Standard Response Envelopes

### Success Response

```json
{
  "success": true,
  "data": { ... },              // Object or array depending on endpoint
  "meta": {                     // Present on paginated responses
    "total": 100,
    "page": 2,
    "limit": 20,
    "totalPages": 5
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",        // Machine-readable error code
    "message": "Human-readable description.",
    "fields": [                        // Present on validation errors (422)
      { "field": "vitals.heartRateBpm", "message": "Must be between 20 and 300." }
    ]
  },
  "requestId": "uuid"                  // Correlates with server logs
}
```

---

## 14. Error Codes

| HTTP Status | Error Code | Meaning |
|---|---|---|
| 400 | `BAD_REQUEST` | Malformed request body or missing required parameter |
| 401 | `UNAUTHORIZED` | Missing, invalid, or expired JWT |
| 401 | `INVALID_CREDENTIALS` | Login failed |
| 401 | `TOKEN_EXPIRED` | Access token expired; use refresh endpoint |
| 403 | `FORBIDDEN` | Authenticated but insufficient role for this operation |
| 403 | `ACCOUNT_INACTIVE` | Account has been deactivated |
| 404 | `NOT_FOUND` | Resource with given ID does not exist |
| 409 | `CONFLICT` | Duplicate resource or concurrency conflict |
| 409 | `NO_BEDS_AVAILABLE` | Bed reservation rejected; no available beds |
| 409 | `DUPLICATE_RESERVATION` | Active reservation already exists |
| 409 | `AMBULANCE_UNAVAILABLE` | Ambulance not in `available` status |
| 422 | `VALIDATION_ERROR` | Request body failed schema validation |
| 422 | `INVALID_STATUS_TRANSITION` | Requested status change is not a valid transition |
| 429 | `RATE_LIMITED` | Too many requests from this IP |
| 500 | `INTERNAL_ERROR` | Unexpected server error (details logged, not exposed) |
| 503 | `ML_SERVICE_UNAVAILABLE` | AI inference service did not respond (not surfaced as error — handled gracefully) |

---

## 15. Rate Limiting

Rate limiting is applied by `express-rate-limit` keyed on IP address. Limits are configurable via environment variables.

| Endpoint group | Window | Limit | Note |
|---|---|---|---|
| `POST /auth/login` | 15 minutes | 10 requests | Brute-force protection |
| `POST /auth/password-reset/request` | 60 minutes | 5 requests | Prevents email flooding |
| `POST /triage/intake` | 1 minute | 30 requests | High-frequency clinical use; generous limit |
| All other endpoints | 15 minutes | 300 requests | General API usage |

When a rate limit is exceeded, the response is:
```json
HTTP 429 Too Many Requests
{ "success": false, "error": { "code": "RATE_LIMITED", "message": "Too many requests. Please try again later." } }
```

---

## 16. Socket.IO Event Reference

### Client → Server Events

| Event | Emitted by | Payload | Description |
|---|---|---|---|
| `location:push` | Ambulance Operator | `{ lat: float, lng: float }` | Push current GPS coordinates |

### Server → Client Events

| Event | Received by | Payload | Description |
|---|---|---|---|
| `ambulance:location_update` | Room `ambulance:global` | `{ ambulanceId, lat, lng, timestamp }` | Live ambulance position |
| `ambulance:status_change` | Room `ambulance:global` | `{ ambulanceId, vehicleId, status, timestamp }` | Ambulance status changed |
| `bed_count:update` | Room `hospital:<hospitalId>` | `{ hospitalId, bedType, available, timestamp }` | Bed count changed (reservation or manual update) |
| `reservation:created` | Room `hospital:<hospitalId>` | `{ reservationId, bedType, patientId, reservedBy }` | New reservation created |
| `reservation:cancelled` | Room `hospital:<hospitalId>` | `{ reservationId, bedType, cancelledBy }` | Reservation cancelled |
| `reservation:expired` | Room `hospital:<hospitalId>` | `{ reservationId, bedType }` | Reservation expired by scheduler |
| `assignment:new` | Room `ambulance:<ambulanceId>` | `{ triageEventId, patientId, destinationHospitalId, destinationName }` | New assignment for operator |
| `assignment:cancelled` | Room `ambulance:<ambulanceId>` | `{ triageEventId }` | Assignment cancelled |
| `connect_error` | Connecting client | `{ message }` | Authentication failure during handshake |

### Room Membership Rules

| Role | Rooms joined on connect |
|---|---|
| `system_admin` | `ambulance:global`, all `hospital:<id>` rooms |
| `hospital_admin` | `hospital:<own_facilityId>` |
| `coordination_operator` | `ambulance:global`, all `hospital:<id>` rooms |
| `ambulance_operator` | `ambulance:<own_ambulanceId>` (looked up from JWT claim) |
| `doctor` | `hospital:<facilityId>` |
| `triage_nurse` | `hospital:<facilityId>` |

Room membership is determined from JWT claims at connection time and cannot be changed without reconnecting with a new token.
