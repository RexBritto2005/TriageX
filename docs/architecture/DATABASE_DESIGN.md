# TRIAGE-X — Database Design

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending engineering review  
**Database:** MongoDB 7 via Mongoose ODM

---

## Table of Contents

1. [Design Principles](#1-design-principles)
2. [Collection Inventory](#2-collection-inventory)
3. [Entity Relationship Diagram](#3-entity-relationship-diagram)
4. [Collection Schemas](#4-collection-schemas)
   - 4.1 users
   - 4.2 refresh_tokens
   - 4.3 patients
   - 4.4 triage_events
   - 4.5 hospitals
   - 4.6 reservations
   - 4.7 ambulances
   - 4.8 audit_logs
5. [Index Strategy](#5-index-strategy)
6. [Concurrency Design](#6-concurrency-design)
7. [Data Retention and Soft-Delete Policy](#7-data-retention-and-soft-delete-policy)
8. [Known Limitations and Future Considerations](#8-known-limitations-and-future-considerations)

---

## 1. Design Principles

### Embedding vs. Referencing

MongoDB allows data to be embedded within a document or referenced across collections. The rule applied here:

- **Embed** data that is always read together and does not need to be queried or updated independently (e.g., a hospital's service list, a triage event's SHAP features).
- **Reference** (store an `ObjectId`) when two entities have independent lifecycles, are queried separately, or when embedding would cause unbounded document growth (e.g., ambulance location history).

### Schema Versioning

A `_schemaVersion` field is included on every document. When the schema changes, a migration script updates existing documents and increments the version field. This allows the application to handle both old and new document shapes during rolling updates.

### Soft Delete

No document is physically deleted in the initial release. All collections use an `isActive` boolean (users, patients, hospitals, ambulances) or a `status` field (reservations, triage events). Physical deletion is deferred to a future compliance and data retention review.

### Timestamps

All collections include `createdAt` and `updatedAt` fields managed by Mongoose's `timestamps: true` option.

---

## 2. Collection Inventory

| Collection | Description | Approx. write frequency |
|---|---|---|
| `users` | System user accounts and roles | Low (account provisioning) |
| `refresh_tokens` | Server-side refresh token store | Medium (per login/refresh) |
| `patients` | Patient demographic profiles | Medium (per registration) |
| `triage_events` | Emergency intake and acuity records | High (per ED visit) |
| `hospitals` | Hospital profiles, services, bed counts | Low (admin updates) + Medium (bed count deltas) |
| `reservations` | Bed reservations with lifecycle status | Medium (per coordination action) |
| `ambulances` | Vehicle registration, assignment, location | Low (registration) + High (location updates) |
| `audit_logs` | Tamper-evident event log | High (every significant action) |

---

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string email UK
        string password_hash
        string full_name
        string role
        ObjectId facility_id FK
        boolean is_active
        ObjectId created_by FK
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    REFRESH_TOKENS {
        ObjectId _id PK
        ObjectId user_id FK
        string token_hash UK
        datetime expires_at
        boolean revoked
        datetime created_at
    }

    PATIENTS {
        ObjectId _id PK
        string patient_uid UK
        string full_name
        date date_of_birth
        string sex
        string national_id_encrypted
        object contact
        array known_allergies
        array existing_conditions
        boolean is_active
        ObjectId registered_by FK
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    TRIAGE_EVENTS {
        ObjectId _id PK
        ObjectId patient_id FK
        ObjectId hospital_id FK
        ObjectId intake_nurse_id FK
        datetime arrival_time
        string arrival_mode
        object vitals
        string chief_complaint
        int ml_suggested_acuity
        object ml_confidence_scores
        array shap_features
        string ml_model_version
        string ml_error
        int confirmed_acuity
        ObjectId confirmed_by FK
        string confirmation_type
        string override_reason
        datetime confirmed_at
        string status
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    HOSPITALS {
        ObjectId _id PK
        string name
        string license_number UK
        string facility_type
        object address
        object geolocation
        string contact_phone
        array emergency_services
        object bed_counts
        boolean is_active
        ObjectId registered_by FK
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    RESERVATIONS {
        ObjectId _id PK
        ObjectId patient_id FK
        ObjectId hospital_id FK
        string bed_type
        ObjectId reserved_by FK
        datetime reserved_at
        datetime expected_arrival
        datetime expires_at
        string status
        ObjectId cancelled_by FK
        string cancellation_reason
        datetime cancelled_at
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    AMBULANCES {
        ObjectId _id PK
        string vehicle_id UK
        string license_plate UK
        ObjectId owning_facility FK
        string ambulance_type
        string status
        ObjectId assigned_operator FK
        ObjectId current_assignment FK
        object current_location
        array location_history
        boolean is_active
        datetime created_at
        datetime updated_at
        int _schema_version
    }

    AUDIT_LOGS {
        ObjectId _id PK
        datetime timestamp
        ObjectId actor_user_id FK
        string actor_role
        string action
        string target_type
        string target_id
        string outcome
        string ip_address
        string request_id
        string details
    }

    USERS ||--o{ TRIAGE_EVENTS : "intake_nurse_id"
    USERS ||--o{ TRIAGE_EVENTS : "confirmed_by"
    USERS ||--o{ PATIENTS : "registered_by"
    USERS ||--o{ RESERVATIONS : "reserved_by"
    USERS ||--o{ RESERVATIONS : "cancelled_by"
    USERS ||--o{ AMBULANCES : "assigned_operator"
    USERS ||--o{ AUDIT_LOGS : "actor_user_id"
    PATIENTS ||--o{ TRIAGE_EVENTS : "patient_id"
    PATIENTS ||--o{ RESERVATIONS : "patient_id"
    HOSPITALS ||--o{ TRIAGE_EVENTS : "hospital_id"
    HOSPITALS ||--o{ RESERVATIONS : "hospital_id"
    HOSPITALS ||--o{ AMBULANCES : "owning_facility"
    USERS ||--o{ REFRESH_TOKENS : "user_id"
```

---

## 4. Collection Schemas

### 4.1 `users`

```js
{
  _id:              ObjectId,
  email:            String,     // unique, lowercase, indexed
  password_hash:    String,     // bcrypt hash — never plaintext
  full_name:        String,
  role:             String,     // enum: system_admin | hospital_admin | doctor | triage_nurse | ambulance_operator | coordination_operator
  facility_id:      ObjectId,   // ref: hospitals — null for system_admin and coordination_operator
  is_active:        Boolean,    // default: true; set false to deactivate
  created_by:       ObjectId,   // ref: users
  created_at:       Date,
  updated_at:       Date,
  _schema_version:  Number      // default: 1
}
```

**Notes:**
- `password_hash` is set via pre-save hook using bcrypt (cost factor 12).
- `role` must be a single value. Multi-role is out of scope.
- `facility_id` is null for roles that are not facility-scoped (system_admin, coordination_operator).

---

### 4.2 `refresh_tokens`

```js
{
  _id:          ObjectId,
  user_id:      ObjectId,   // ref: users — indexed
  token_hash:   String,     // SHA-256 hash of the opaque token — unique, indexed
  expires_at:   Date,       // TTL index: document auto-deleted after expiry
  revoked:      Boolean,    // default: false; set true on logout or account deactivation
  created_at:   Date
}
```

**Notes:**
- The raw token value is sent to the client once and never stored. Only the SHA-256 hash is stored.
- MongoDB TTL index on `expires_at` automatically removes expired tokens.
- When a user is deactivated, all their refresh tokens are updated to `revoked: true` in a single bulk write.

---

### 4.3 `patients`

```js
{
  _id:                  ObjectId,
  patient_uid:          String,     // system-generated, human-readable (e.g., "TXP-20261201-00001"), unique
  full_name:            String,     // indexed for search (text index)
  date_of_birth:        Date,       // indexed
  sex:                  String,     // enum: male | female | unknown
  national_id_encrypted: String,   // AES-256-GCM encrypted at application layer (P2)
  contact: {
    phone:              String,
    email:              String,
    address:            String
  },
  known_allergies:      [String],   // free-text array
  existing_conditions:  [String],   // free-text array
  is_active:            Boolean,    // default: true; admin hold sets false
  registered_by:        ObjectId,   // ref: users
  created_at:           Date,
  updated_at:           Date,
  _schema_version:      Number
}
```

**Notes:**
- `patient_uid` is the human-facing identifier used in clinical workflows. `_id` is the internal reference used in joins.
- Text index on `full_name` enables `$text` search; also indexed on `date_of_birth` and `patient_uid`.
- `national_id_encrypted` stores the encrypted value only. The encryption key is managed outside MongoDB. This is a P2 requirement; the field is nullable in v1.

---

### 4.4 `triage_events`

```js
{
  _id:                  ObjectId,
  patient_id:           ObjectId,   // ref: patients — indexed
  hospital_id:          ObjectId,   // ref: hospitals — indexed
  intake_nurse_id:      ObjectId,   // ref: users
  arrival_time:         Date,       // indexed
  arrival_mode:         String,     // enum: walk_in | ambulance | helicopter | transfer | unknown
  vitals: {
    heart_rate_bpm:     Number,
    resp_rate_rpm:      Number,
    o2_saturation_pct:  Number,
    systolic_bp_mmhg:   Number,
    diastolic_bp_mmhg:  Number,
    temperature_f:      Number,
    pain_score:         Number      // 0–10
  },
  chief_complaint:      String,     // free text; indexed with text index
  ml_suggested_acuity:  Number,     // 1–5; null if ML unavailable
  ml_confidence_scores: {           // embedded; keyed by ESI level as string
    "1": Number, "2": Number, "3": Number, "4": Number, "5": Number
  },
  shap_features: [{                 // top N features returned by AI service
    feature:    String,
    value:      Number,
    shap_value: Number,
    direction:  String              // enum: increases_acuity | decreases_acuity
  }],
  ml_model_version:     String,     // e.g., "v1.2.0"
  ml_error:             String,     // null on success; error message if AI unavailable
  confirmed_acuity:     Number,     // 1–5; null until confirmed
  confirmed_by:         ObjectId,   // ref: users (doctor); null until confirmed
  confirmation_type:    String,     // enum: ml_accepted | clinician_override | manual_entry
  override_reason:      String,     // required when confirmation_type = clinician_override
  confirmed_at:         Date,
  status:               String,     // enum: pending_ml | awaiting_confirmation | confirmed | error
  created_at:           Date,
  updated_at:           Date,
  _schema_version:      Number
}
```

**Notes:**
- `vitals` is embedded because it is always read together with the triage event.
- `shap_features` is embedded (small, bounded array — max 10 items).
- `ml_confidence_scores` is embedded (fixed 5-key object).
- `override_reason` is required at the application layer when `confirmation_type = clinician_override`. Enforced by service validation, not Mongoose schema (to allow null for non-override confirmations).

---

### 4.5 `hospitals`

```js
{
  _id:               ObjectId,
  name:              String,       // indexed
  license_number:    String,       // unique
  facility_type:     String,       // enum: trauma_center | general | pediatric | psychiatric | rehabilitation
  address: {
    street:          String,
    city:            String,
    state:           String,
    country:         String,
    postal_code:     String
  },
  geolocation: {
    type:            String,       // always "Point"
    coordinates:     [Number]      // [longitude, latitude] — GeoJSON format
  },
  contact_phone:     String,
  emergency_services: [String],    // e.g., ["cardiac_cath_lab", "neurosurgery", "burn_unit"]
  bed_counts: {
    icu_beds_total:          Number,
    icu_beds_available:      Number,   // ← updated atomically by reservation operations
    general_beds_total:      Number,
    general_beds_available:  Number,
    ed_bays_total:           Number,
    ed_bays_available:       Number
  },
  is_active:         Boolean,      // default: true
  registered_by:     ObjectId,     // ref: users
  created_at:        Date,
  updated_at:        Date,
  _schema_version:   Number
}
```

**Notes:**
- `geolocation` uses GeoJSON `Point` format, enabling MongoDB's `$near` and `$geoWithin` geospatial queries for proximity-based hospital filtering.
- A `2dsphere` index on `geolocation` is required for geospatial queries.
- `bed_counts` values are modified exclusively by the reservation service using atomic `findOneAndUpdate` operations. Direct writes to bed count fields from anywhere else are prohibited.
- `icu_beds_available` and `general_beds_available` have an application-layer constraint: they cannot go below 0. The `findOneAndUpdate` conditional query enforces this.

---

### 4.6 `reservations`

```js
{
  _id:                ObjectId,
  patient_id:         ObjectId,    // ref: patients — indexed
  hospital_id:        ObjectId,    // ref: hospitals — indexed
  bed_type:           String,      // enum: icu | general
  reserved_by:        ObjectId,    // ref: users
  reserved_at:        Date,
  expected_arrival:   Date,        // optional
  expires_at:         Date,        // TTL logic: app-layer check; auto-expire via scheduled job
  status:             String,      // enum: pending | confirmed | occupied | cancelled | expired
  cancelled_by:       ObjectId,    // ref: users; null if not cancelled
  cancellation_reason: String,
  cancelled_at:       Date,
  created_at:         Date,
  updated_at:         Date,
  _schema_version:    Number
}
```

**Notes:**
- A **compound unique index** on `{ patient_id, hospital_id, bed_type, status }` where `status` is in `[pending, confirmed, occupied]` prevents duplicate active reservations for the same patient/hospital/bed combination. This is enforced via a partial index.
- Expiry is handled by a scheduled job (node-cron or similar) that queries for `status: pending` reservations where `expires_at < now()` and transitions them to `expired`, restoring the bed count. A MongoDB TTL index is not used directly because we need the bed count restoration side effect.
- `status` transitions:
  ```
  pending → confirmed → occupied → (terminal)
  pending → cancelled (by operator)
  pending → expired   (by scheduler)
  confirmed → cancelled
  ```

---

### 4.7 `ambulances`

```js
{
  _id:               ObjectId,
  vehicle_id:        String,       // unique; human-readable ID (e.g., "AMB-001")
  license_plate:     String,       // unique
  owning_facility:   ObjectId,     // ref: hospitals
  ambulance_type:    String,       // enum: BLS | ALS | neonatal | HEMS | other
  status:            String,       // enum: available | assigned | en_route_scene | at_scene | en_route_hospital | at_hospital | out_of_service
  assigned_operator: ObjectId,     // ref: users (ambulance_operator); null when unassigned
  current_assignment: ObjectId,    // ref: triage_events; null when unassigned
  current_location: {
    type:            String,       // "Point"
    coordinates:     [Number],     // [lng, lat]
    recorded_at:     Date
  },
  location_history: [{             // ring buffer — capped or time-limited
    coordinates:     [Number],
    recorded_at:     Date
  }],
  is_active:         Boolean,
  created_at:        Date,
  updated_at:        Date,
  _schema_version:   Number
}
```

**Notes:**
- `location_history` is an embedded array. To prevent unbounded document growth, the application enforces a maximum of 500 entries (approximately 40 minutes at 5-second intervals). Entries older than the retention window are pruned using `$push` with `$slice`.
- `current_location` uses GeoJSON `Point` for future geospatial query support (e.g., find nearest available ambulance).
- Status transitions:
  ```
  available → assigned → en_route_scene → at_scene → en_route_hospital → at_hospital → available
  any → out_of_service (admin action)
  out_of_service → available (admin action)
  ```
- An ambulance with status other than `available` cannot be assigned. Enforced at the service layer.

---

### 4.8 `audit_logs`

```js
{
  _id:            ObjectId,
  timestamp:      Date,        // indexed — UTC
  actor_user_id:  ObjectId,    // ref: users — indexed
  actor_role:     String,
  action:         String,      // indexed — enum of defined action types
  target_type:    String,      // enum: patient | triage_event | hospital | reservation | ambulance | user
  target_id:      String,      // ObjectId as string (heterogeneous target types)
  outcome:        String,      // enum: success | failure
  ip_address:     String,
  request_id:     String,      // correlates with application log
  details:        String       // non-PHI context string; optional
}
```

**Notes:**
- This collection has **no `updatedAt`** field. Entries are write-once and never modified.
- No `_schemaVersion` field — the audit collection schema is frozen. Changes require a new collection and migration, not in-place modification.
- Write access is restricted to the backend service account MongoDB user. All other application roles have read-only access to this collection (or no access for lower-privilege roles).
- TTL index on `timestamp` with a 90-day retention period. Configurable via environment variable for longer retention.
- Compound index on `{ actor_user_id, timestamp }` and `{ action, timestamp }` supports the admin query filters.

**Required `action` values** (from SEC-004 in requirements):

| Action | Trigger |
|---|---|
| `user_login` | Successful login |
| `user_login_failed` | Failed login attempt |
| `user_logout` | Explicit logout |
| `patient_created` | New patient registered |
| `patient_viewed` | Patient record accessed |
| `patient_updated` | Patient profile modified |
| `triage_intake_submitted` | Emergency intake form submitted |
| `triage_ml_unavailable` | AI service did not respond |
| `acuity_confirmed` | Clinician confirmed ML suggestion |
| `acuity_overridden` | Clinician overrode ML suggestion |
| `reservation_created` | Bed reservation created |
| `reservation_cancelled` | Reservation cancelled by operator |
| `reservation_expired` | Reservation expired by scheduler |
| `ambulance_assigned` | Ambulance assigned to intake event |
| `ambulance_status_updated` | Ambulance operator updated status |
| `user_created` | New account provisioned |
| `user_deactivated` | Account deactivated |
| `unauthorized_access_attempt` | 403 response generated |

---

## 5. Index Strategy

| Collection | Index | Type | Purpose |
|---|---|---|---|
| `users` | `email` | Unique | Login lookup |
| `users` | `facility_id` | Standard | List all staff at a hospital |
| `users` | `role` | Standard | Filter by role |
| `refresh_tokens` | `token_hash` | Unique | Token validation lookup |
| `refresh_tokens` | `user_id` | Standard | Revoke all tokens for a user |
| `refresh_tokens` | `expires_at` | TTL | Auto-delete expired tokens |
| `patients` | `patient_uid` | Unique | Record lookup by human ID |
| `patients` | `full_name` | Text | Full-text search |
| `patients` | `date_of_birth` | Standard | Search by DOB |
| `triage_events` | `patient_id` | Standard | Patient triage history |
| `triage_events` | `hospital_id` | Standard | Hospital intake list |
| `triage_events` | `status` | Standard | Filter by confirmation state |
| `triage_events` | `arrival_time` | Standard | Time-range queries |
| `hospitals` | `geolocation` | 2dsphere | Proximity search |
| `hospitals` | `is_active` | Standard | Filter active hospitals |
| `hospitals` | `license_number` | Unique | Duplicate prevention |
| `reservations` | `patient_id` | Standard | Patient's active reservation |
| `reservations` | `hospital_id` | Standard | Hospital's reservation dashboard |
| `reservations` | `status` | Standard | Filter active reservations |
| `reservations` | `{ patient_id, hospital_id, bed_type }` | Partial (status in active set) | Duplicate active reservation prevention |
| `reservations` | `expires_at` | Standard | Expiry job query |
| `ambulances` | `vehicle_id` | Unique | Vehicle lookup |
| `ambulances` | `status` | Standard | Filter available ambulances |
| `ambulances` | `owning_facility` | Standard | Hospital's fleet list |
| `ambulances` | `current_location` | 2dsphere | Proximity search (future) |
| `audit_logs` | `timestamp` | TTL (90 days) | Auto-retention |
| `audit_logs` | `{ actor_user_id, timestamp }` | Compound | Admin queries by user |
| `audit_logs` | `{ action, timestamp }` | Compound | Admin queries by action type |
| `audit_logs` | `request_id` | Standard | Correlate log entry with request |

---

## 6. Concurrency Design

### Bed Count Reservation

The critical concurrency scenario is two coordination operators simultaneously attempting to reserve the last available bed at a hospital.

**Solution: Conditional atomic `findOneAndUpdate`**

```js
// Pseudo-code — not implementation
const result = await Hospital.findOneAndUpdate(
  {
    _id: hospitalId,
    [`bed_counts.${bedType}_beds_available`]: { $gte: 1 }  // Condition
  },
  {
    $inc: { [`bed_counts.${bedType}_beds_available`]: -1 }  // Atomic decrement
  },
  { new: true }
);

if (!result) {
  throw new ConflictError("No beds available for the requested type");
}
// If result is not null, the decrement succeeded and we can create the reservation
```

MongoDB's document-level write lock serializes concurrent modifications to the same hospital document. Only one of the two concurrent requests will satisfy the `$gte: 1` condition; the other will receive `null` and be rejected with 409.

**What this does NOT cover:**
- Transactions spanning multiple documents. If the reservation document creation fails after the bed count is decremented, the count is not automatically restored. The service must handle this in a try/catch with an explicit compensation (`$inc: +1`).
- Distributed locks across multiple Node.js instances. For the prototype (single instance), MongoDB document locking is sufficient. Multi-instance deployment would require a Redis-based lock or MongoDB multi-document transaction.

### Ambulance Location Updates

Location updates arrive at high frequency and are write-heavy. The design uses `$push` with `$slice` to maintain a bounded history:

```js
// Pseudo-code
await Ambulance.findByIdAndUpdate(ambulanceId, {
  $set: { current_location: { coordinates: [lng, lat], recorded_at: now } },
  $push: {
    location_history: {
      $each: [{ coordinates: [lng, lat], recorded_at: now }],
      $slice: -500   // Keep only the last 500 entries
    }
  }
});
```

This is a single atomic operation. No separate cleanup job is needed for location history pruning.

---

## 7. Data Retention and Soft-Delete Policy

| Entity | Retention | Delete mechanism |
|---|---|---|
| `users` | Indefinite | Soft-delete: `is_active = false` |
| `refresh_tokens` | Until expiry | TTL index auto-deletes; revoked tokens deleted on next cleanup |
| `patients` | Indefinite | Soft-delete: `is_active = false` (admin only) |
| `triage_events` | Indefinite | No delete; status transitions only |
| `hospitals` | Indefinite | Soft-delete: `is_active = false` |
| `reservations` | Indefinite | No delete; status transitions only |
| `ambulances` | Indefinite | Soft-delete: `is_active = false` |
| `audit_logs` | 90 days (configurable) | TTL index auto-deletes |

**Future compliance consideration:** Permanent deletion of patient records (e.g., under GDPR right-to-erasure) is out of scope for the initial release. The architecture accommodates it through the soft-delete pattern — a future "hard delete" operation would remove or anonymize the document while preserving audit log entries that reference only the system-generated patient ID.

---

## 8. Known Limitations and Future Considerations

| Limitation | Impact | Future path |
|---|---|---|
| Single MongoDB instance | No replica set; write operations are a SPOF | MongoDB Atlas free tier supports a 3-node replica set; migrate before any clinical pilot |
| No multi-document transactions for reservation | Manual compensation on creation failure | Add transaction wrapping around bed decrement + reservation insert in v2 |
| `location_history` as embedded array | 500-entry cap; potential for large documents during long shifts | Migrate to a separate `ambulance_location_events` collection for unlimited history |
| Audit log TTL is 90 days | May not meet extended clinical record retention requirements | Increase TTL, export to cold storage, or use a dedicated audit log store |
| No field-level encryption for national IDs (P2) | National IDs stored in plaintext | Implement application-layer encryption with AWS KMS or similar key management |
| No full-text search beyond basic `$text` | Search quality limited for clinical text fields | Integrate Atlas Search (Lucene) or Elasticsearch for clinical-grade text search |
| Geospatial distance in km not natively formatted | Hospital proximity returned as degrees | Add distance calculation in the aggregation pipeline using `$geoNear` and unit conversion |
