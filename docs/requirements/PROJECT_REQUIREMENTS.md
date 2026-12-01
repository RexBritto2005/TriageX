# TRIAGE-X — Project Requirements

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending stakeholder review  
**Audience:** Engineering, Clinical Advisors, Product, Security

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [User Roles and Permissions](#4-user-roles-and-permissions)
5. [Functional Requirements](#5-functional-requirements)
   - 5.1 AI/ML Triage Acuity Prediction
   - 5.2 Patient Management
   - 5.3 Hospital Management
   - 5.4 Reservation Management
   - 5.5 Ambulance Management
   - 5.6 User Management
   - 5.7 Security and Audit
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [Primary Workflows](#7-primary-workflows)
8. [System Boundaries](#8-system-boundaries)
9. [Assumptions](#9-assumptions)
10. [Constraints](#10-constraints)
11. [Security and Privacy Requirements](#11-security-and-privacy-requirements)
12. [Acceptance Criteria](#12-acceptance-criteria)
13. [Out of Scope — Initial Release](#13-out-of-scope--initial-release)
14. [Unresolved Decisions](#14-unresolved-decisions)

---

## 1. Project Overview

TRIAGE-X is a full-stack intelligent emergency triage and hospital coordination platform designed as a **research and clinical decision-support prototype**. It combines an ML-based acuity prediction system with real-time operational tools for patient intake, hospital resource tracking, bed reservation, and ambulance coordination.

The platform targets emergency departments, hospital networks, and pre-hospital coordination centers. It is intended to augment—not replace—the clinical judgment of trained healthcare professionals.

> **Important disclaimer:** TRIAGE-X is a decision-support prototype. All acuity predictions produced by the ML subsystem are advisory. Final triage and treatment decisions remain the exclusive responsibility of licensed clinicians. No feature of this platform constitutes autonomous medical diagnosis or treatment.

### Technology Stack

| Layer | Technology |
|---|---|
| ML / AI | Python, scikit-learn / XGBoost / LightGBM, SHAP, MLflow |
| AI Inference API | FastAPI |
| Backend API | Node.js, Express |
| Database | MongoDB |
| Frontend | React, Vite |
| Real-time | Socket.IO |
| Containerization | Docker, Docker Compose |

---

## 2. Problem Statement

Emergency departments worldwide face persistent challenges with patient overcrowding, delayed triage, misclassification of acuity, and poor visibility into inter-hospital resource availability. These conditions increase mortality risk, particularly for high-acuity patients who may wait while lower-acuity cases are processed first.

Existing triage processes are largely manual, inconsistent across facilities, and disconnected from downstream resource planning. Ambulance crews lack live visibility into bed availability, and coordination between pre-hospital and in-hospital teams relies heavily on phone-based communication.

TRIAGE-X addresses these gaps by providing:

- **A standardized, ML-assisted triage acuity suggestion** to reduce inter-clinician variability.
- **Real-time hospital resource visibility** so dispatchers and coordinators can route patients to appropriate facilities.
- **Integrated reservation and ambulance management** to reduce coordination overhead.

---

## 3. Objectives

| ID | Objective |
|---|---|
| OBJ-01 | Develop an ML pipeline that classifies emergency patient acuity into standard triage levels using validated clinical datasets. |
| OBJ-02 | Provide a FastAPI inference endpoint that returns an acuity prediction, confidence score, and SHAP-based explanation for each triage event. |
| OBJ-03 | Build a patient management module supporting registration, emergency intake, triage history, and profile maintenance. |
| OBJ-04 | Build a hospital management module that tracks facility profiles, emergency service offerings, and live bed availability (ICU and general). |
| OBJ-05 | Implement concurrency-safe bed reservation and release workflows. |
| OBJ-06 | Provide ambulance registration, assignment, and real-time location tracking via Socket.IO. |
| OBJ-07 | Enforce role-based access control across all platform features. |
| OBJ-08 | Maintain a tamper-evident audit log for all clinically significant and security-relevant actions. |
| OBJ-09 | Containerize all services for reproducible local and cloud deployment. |
| OBJ-10 | Document model selection rationale, preprocessing decisions, and evaluation metrics for clinical and regulatory reviewability. |

---

## 4. User Roles and Permissions

Six roles are defined for the initial release. Each role is assigned the minimum permissions necessary for its function (principle of least privilege).

### 4.1 Role Definitions

| Role ID | Role Name | Description |
|---|---|---|
| ROLE-01 | System Administrator | Platform-wide configuration, user provisioning, audit log access, and infrastructure management. |
| ROLE-02 | Hospital Administrator | Manages their hospital's profile, bed counts, service listings, and approves local staff accounts. |
| ROLE-03 | Doctor / Clinician | Reviews triage predictions, overrides acuity assignments, documents clinical decisions, views patient records. |
| ROLE-04 | Triage Nurse | Initiates emergency intake, enters patient vitals and symptoms, views ML acuity suggestion, escalates to clinician. |
| ROLE-05 | Ambulance Operator | Receives dispatch assignments, updates vehicle location, views destination hospital details. |
| ROLE-06 | Coordination Operator | Views multi-hospital resource status, initiates bed reservations, assigns ambulances, coordinates inter-facility transfers. |

### 4.2 Permission Matrix

| Capability | Sys Admin | Hosp Admin | Doctor | Triage Nurse | Amb. Operator | Coord. Operator |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Manage platform users | ✓ | — | — | — | — | — |
| Manage hospital profile | ✓ | ✓ | — | — | — | — |
| Manage hospital bed counts | ✓ | ✓ | — | — | — | — |
| Register patient | ✓ | — | ✓ | ✓ | — | ✓ |
| Initiate emergency intake | — | — | ✓ | ✓ | — | — |
| View ML acuity suggestion | — | — | ✓ | ✓ | — | ✓ |
| Override acuity decision | — | — | ✓ | — | — | — |
| View full patient record | ✓ | — | ✓ | ✓ (own dept) | — | — |
| Reserve / cancel bed | ✓ | ✓ | — | — | — | ✓ |
| Register ambulance | ✓ | ✓ | — | — | — | — |
| Assign ambulance | — | — | — | — | — | ✓ |
| Update ambulance location | — | — | — | — | ✓ | — |
| View real-time map | ✓ | ✓ | — | — | ✓ | ✓ |
| View audit logs | ✓ | ✓ (own) | — | — | — | — |
| Manage ML models | ✓ | — | — | — | — | — |

---

## 5. Functional Requirements

Requirements use the identifier format `[MODULE]-[NNN]`. Priority levels: **P1** (must-have for initial release), **P2** (important, included if capacity allows), **P3** (future release).

---

### 5.1 AI/ML Triage Acuity Prediction

> The ML subsystem produces **advisory** acuity suggestions. It does not render diagnoses.

#### 5.1.1 Dataset Discovery and Selection

| ID | Requirement | Priority |
|---|---|:---:|
| ML-001 | The team shall identify and document at least one publicly available emergency triage dataset suitable for training an acuity classification model (e.g., MIMIC-ED, CTU-CHB, or equivalent). Dataset provenance, license, access method, and clinical coverage shall be recorded. | P1 |
| ML-002 | The selected dataset(s) shall be evaluated against the following criteria: acuity label availability, vital sign coverage, symptom or chief complaint fields, and sample size adequacy for the chosen model family. The evaluation shall be documented. | P1 |
| ML-003 | Datasets containing protected health information (PHI) shall not be committed to version control. Access shall follow the data provider's data use agreement. | P1 |

#### 5.1.2 Data Preprocessing and Feature Engineering

| ID | Requirement | Priority |
|---|---|:---:|
| ML-010 | The preprocessing pipeline shall handle missing values using a documented strategy (e.g., median imputation, model-based imputation, or indicator flags). Decisions shall be justified in the data processing documentation. | P1 |
| ML-011 | Categorical variables (e.g., chief complaint categories, arrival mode) shall be encoded using a documented scheme. | P1 |
| ML-012 | Numerical features (e.g., heart rate, SpO₂, respiratory rate, GCS) shall be scaled or normalized using a method compatible with the chosen model family. | P1 |
| ML-013 | The preprocessing pipeline shall be implemented as a reproducible, serializable artifact (e.g., scikit-learn Pipeline) so that training-time transformations can be applied identically at inference time. | P1 |
| ML-014 | A feature inventory document shall list each input feature, its clinical meaning, source field in the dataset, data type, expected range, and preprocessing treatment. | P1 |
| ML-015 | Class imbalance across acuity levels shall be measured and addressed using a documented technique (e.g., SMOTE, class weights, threshold tuning). | P2 |

#### 5.1.3 Model Training, Comparison, and Evaluation

| ID | Requirement | Priority |
|---|---|:---:|
| ML-020 | At least three candidate model architectures shall be trained and compared (e.g., logistic regression as baseline, gradient boosting, and one additional approach). | P1 |
| ML-021 | Model evaluation shall report: accuracy, macro-averaged precision, recall, F1-score, AUC-ROC per class, and a confusion matrix. All metrics shall be computed on a held-out test set, not the validation fold. | P1 |
| ML-022 | Stratified k-fold cross-validation (k ≥ 5) shall be used during model selection to reduce split-dependent variance. | P1 |
| ML-023 | The final model selection rationale shall be documented, referencing evaluation metrics and any clinical plausibility considerations. | P1 |
| ML-024 | Evaluation results shall be tracked using MLflow or an equivalent experiment tracking tool, enabling reproducible comparison of runs. | P2 |

#### 5.1.4 SHAP Explainability

| ID | Requirement | Priority |
|---|---|:---:|
| ML-030 | The inference API shall return a SHAP explanation for each prediction, identifying the top N contributing features (configurable, default N = 5) and their directional impact on the predicted class. | P1 |
| ML-031 | SHAP values shall be computed using the `shap` library with an explainer appropriate for the chosen model family (e.g., `TreeExplainer` for tree-based models). | P1 |
| ML-032 | The frontend shall display the SHAP explanation in a human-readable format alongside the acuity suggestion, so clinicians can assess the factors driving the prediction. | P1 |
| ML-033 | Global SHAP summary plots (feature importance across the test set) shall be generated and included in the model documentation package. | P2 |

#### 5.1.5 Model Versioning and Inference API

| ID | Requirement | Priority |
|---|---|:---:|
| ML-040 | Trained model artifacts (serialized model, preprocessing pipeline, feature list, version metadata) shall be stored with a unique version identifier. | P1 |
| ML-041 | The FastAPI inference service shall expose a `POST /predict` endpoint that accepts a structured patient feature payload and returns: predicted acuity level, confidence scores per class, top SHAP features, model version used, and a timestamp. | P1 |
| ML-042 | The inference API shall validate all inputs against a defined schema and return a structured error response (HTTP 422) for malformed or out-of-range inputs. | P1 |
| ML-043 | The inference API shall respond within 2 seconds under normal load (single prediction, excluding cold start). | P1 |
| ML-044 | The active model version shall be configurable via an environment variable or admin endpoint, without requiring a service restart. | P2 |
| ML-045 | The inference API shall be protected by API key authentication. It shall not be publicly accessible without credentials. | P1 |

---

### 5.2 Patient Management

| ID | Requirement | Priority |
|---|---|:---:|
| PM-001 | The system shall allow authorized users to register a new patient by capturing: full name, date of birth, biological sex, contact information, national ID or medical record number, known allergies, and existing conditions. | P1 |
| PM-002 | Each patient shall be assigned a unique system-generated Patient ID upon registration. | P1 |
| PM-003 | Authorized users shall be able to search for existing patients by name, date of birth, or Patient ID. | P1 |
| PM-004 | The system shall support emergency intake for walk-in patients where full registration may be completed after initial triage. A temporary ID shall be assigned if no prior record exists. | P1 |
| PM-005 | Emergency intake shall capture: chief complaint, arrival mode (walk-in, ambulance, transfer), arrival timestamp, initial vitals (heart rate, blood pressure, temperature, SpO₂, respiratory rate, GCS or pain score as applicable), and the attending triage nurse's ID. | P1 |
| PM-006 | Upon completion of intake data entry, the system shall send the structured intake data to the ML inference API and display the returned acuity suggestion, confidence score, and SHAP explanation to the triage nurse. | P1 |
| PM-007 | A triage nurse may submit the intake form without waiting for the ML response if the system is unreachable or the response is delayed beyond a configurable timeout. The acuity field shall then be blank, pending clinician entry. | P1 |
| PM-008 | A doctor or clinician shall be able to review the ML-suggested acuity and either confirm or override it. Any override shall require a free-text reason and shall be recorded in the triage record with the clinician's ID. | P1 |
| PM-009 | Each patient shall have a triage history view listing all past emergency intake events, their acuity assignments (ML-suggested and clinician-confirmed), and the treating facility. | P1 |
| PM-010 | Patient records shall not be deleted. Records may be marked inactive (administrative hold) only by a System Administrator, with a mandatory audit entry. | P1 |
| PM-011 | Patient data shall be accessible only to users with an active, authorized role at the treating facility, or to System Administrators. Cross-facility access shall require explicit grant by a System Administrator. | P1 |

---

### 5.3 Hospital Management

| ID | Requirement | Priority |
|---|---|:---:|
| HM-001 | A Hospital Administrator or System Administrator shall be able to register a hospital with: name, address, geolocation (latitude/longitude), contact details, license number, and facility type (e.g., trauma center, general, pediatric). | P1 |
| HM-002 | Each hospital shall list its available emergency services (e.g., cardiac catheterization lab, neurosurgery, burn unit, neonatal ICU). Service listings shall be manually maintained. | P1 |
| HM-003 | Each hospital shall maintain a live bed availability record with separate counts for: ICU beds available, general ward beds available, and emergency department bays available. | P1 |
| HM-004 | Hospital Administrators shall be able to update bed counts manually. Automated decrements and increments shall occur when reservations are confirmed and released. | P1 |
| HM-005 | The system shall display a list of hospitals filterable by: proximity to a given location (using stored geolocation), available bed type, and emergency services offered. | P1 |
| HM-006 | Each hospital's public profile shall show: facility name, type, address, contact number, services, and current bed availability counts. It shall not expose internal administrative data to roles that do not require it. | P1 |
| HM-007 | Bed availability counts shall never go below zero. The system shall reject any update that would result in a negative count. | P1 |
| HM-008 | Hospital profiles shall support soft-delete (deactivation). Deactivated hospitals shall not appear in recommendation or assignment workflows but their historical records shall be preserved. | P2 |

---

### 5.4 Reservation Management

| ID | Requirement | Priority |
|---|---|:---:|
| RM-001 | An authorized Coordination Operator or System Administrator shall be able to create a bed reservation for a patient at a specified hospital, selecting the bed type (ICU or general). | P1 |
| RM-002 | Reservation creation shall be atomic and concurrency-safe. If two reservations are attempted simultaneously for the last available bed of a given type, only one shall succeed. The other shall receive an explicit "no beds available" response. | P1 |
| RM-003 | Each reservation shall record: patient ID, hospital ID, bed type, reserving user ID, reservation timestamp, expected arrival time (if known), and current status (pending, confirmed, occupied, cancelled, released). | P1 |
| RM-004 | A bed reservation shall automatically decrement the hospital's available bed count for the reserved type upon confirmation. | P1 |
| RM-005 | An authorized user shall be able to cancel a reservation. Cancellation shall restore the bed count at the target hospital and record the cancelling user's ID and timestamp. | P1 |
| RM-006 | Reservations shall carry a configurable expiry time (default: 60 minutes from creation). An expired unconfirmed reservation shall be automatically released and the bed count restored. | P2 |
| RM-007 | A patient's active reservation shall be visible in their patient profile and in the hospital's reservation dashboard. | P1 |
| RM-008 | The system shall prevent duplicate active reservations for the same patient at the same hospital for the same bed type. | P1 |

---

### 5.5 Ambulance Management

| ID | Requirement | Priority |
|---|---|:---:|
| AM-001 | A Hospital Administrator or System Administrator shall be able to register an ambulance with: vehicle ID, license plate, owning facility, type (BLS, ALS, neonatal, etc.), and initial status (available, in-service, out-of-service). | P1 |
| AM-002 | Each ambulance shall have a current status: available, assigned, en-route-to-scene, en-route-to-hospital, at-scene, at-hospital, out-of-service. | P1 |
| AM-003 | A Coordination Operator shall be able to assign an available ambulance to an emergency event, linking it to a patient intake record. | P1 |
| AM-004 | An Ambulance Operator shall be able to update the status and geographic location of their assigned ambulance. Location updates shall be transmitted via Socket.IO and stored with a timestamp. | P1 |
| AM-005 | Authorized users (Coordination Operator, Hospital Administrator, System Administrator) shall see real-time ambulance locations on a map view, updated as location events arrive. | P1 |
| AM-006 | Ambulance assignment shall record: ambulance ID, assigned operator ID, patient intake ID, assigning coordinator ID, assignment timestamp, and destination hospital ID. | P1 |
| AM-007 | The system shall maintain a location history for each ambulance during an active assignment. History shall be retained for a configurable period for audit purposes. | P2 |
| AM-008 | An ambulance shall not be assignable to a new case while its status is anything other than "available." The assignment endpoint shall enforce this. | P1 |

---

### 5.6 User Management

| ID | Requirement | Priority |
|---|---|:---:|
| UM-001 | A System Administrator shall be able to create, modify, deactivate, and view all user accounts. | P1 |
| UM-002 | A Hospital Administrator shall be able to create and deactivate user accounts scoped to their facility (roles: Doctor, Triage Nurse, Ambulance Operator). They shall not be able to create or modify accounts at other facilities. | P1 |
| UM-003 | Each user account shall store: full name, email address, role, affiliated facility (if applicable), account status (active/inactive), created-by, and created-at. | P1 |
| UM-004 | User accounts shall be deactivated, not deleted. Deactivated accounts shall be unable to authenticate. | P1 |
| UM-005 | Each user shall be assigned exactly one role. Multi-role assignment is out of scope for the initial release. | P1 |
| UM-006 | The system shall provide a self-service password reset flow using a time-limited, single-use token delivered to the user's registered email address. | P1 |
| UM-007 | Account creation shall send a notification to the new user's email with instructions to set an initial password. | P2 |

---

### 5.7 Security and Audit

Requirements in this section are elaborated further in [Section 11](#11-security-and-privacy-requirements).

| ID | Requirement | Priority |
|---|---|:---:|
| SEC-001 | All API endpoints shall require authentication except the login endpoint and the health check endpoint. | P1 |
| SEC-002 | Authorization checks shall be enforced server-side. Frontend visibility alone does not constitute access control. | P1 |
| SEC-003 | The system shall maintain an append-only audit log recording: actor (user ID and role), action type, target entity (type and ID), timestamp, and outcome (success/failure). | P1 |
| SEC-004 | Audit log entries shall be generated for: login and logout events, patient record create/update/view, triage intake submission, acuity override, reservation create/cancel/expire, ambulance assignment/status update, and user account changes. | P1 |
| SEC-005 | All data in transit shall be encrypted using TLS 1.2 or higher. | P1 |
| SEC-006 | Passwords shall be hashed using bcrypt (minimum cost factor 12) or argon2id. Plaintext passwords shall never be stored or logged. | P1 |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement |
|---|---|
| NFR-P01 | The ML inference endpoint shall return a prediction response within **2 seconds** for a single patient payload under normal operating conditions. |
| NFR-P02 | Backend API endpoints (non-ML) shall respond within **500 ms** at the 95th percentile under a load of 50 concurrent users. |
| NFR-P03 | The frontend shall achieve a Largest Contentful Paint (LCP) of under **3 seconds** on a standard broadband connection. |
| NFR-P04 | Real-time ambulance location updates via Socket.IO shall be delivered within **3 seconds** of transmission under normal network conditions. |

### 6.2 Availability and Reliability

| ID | Requirement |
|---|---|
| NFR-A01 | The platform targets **99% uptime** during operational hours for the prototype deployment. This is a research prototype; enterprise SLA guarantees are out of scope. |
| NFR-A02 | If the ML inference service is unavailable, the rest of the platform shall remain operational. Triage intake shall complete with an empty acuity field pending clinician entry. |
| NFR-A03 | The system shall handle Socket.IO disconnections gracefully and re-establish connections without data loss on ambulance location streams. |

### 6.3 Scalability

| ID | Requirement |
|---|---|
| NFR-S01 | The Docker Compose deployment shall support running multiple instances of the Node.js backend behind a load balancer as a horizontal scaling path, though this is not required to be demonstrated in the initial release. |
| NFR-S02 | MongoDB collections shall use appropriate indexes on query-critical fields (patient ID, hospital ID, reservation status, ambulance status) from initial deployment. |

### 6.4 Maintainability

| ID | Requirement |
|---|---|
| NFR-M01 | Each service (ML API, Node.js backend, React frontend) shall be independently deployable via Docker. |
| NFR-M02 | ML experiment results, model versions, and preprocessing artifacts shall be tracked in a way that allows any prior model to be re-deployed without re-running training. |
| NFR-M03 | Environment-specific configuration (database URIs, API keys, JWT secrets) shall be provided via environment variables and must not appear in version control. |
| NFR-M04 | The codebase shall include a top-level `README.md` with setup, build, and local run instructions for each service. |

### 6.5 Usability

| ID | Requirement |
|---|---|
| NFR-U01 | The triage intake form shall be completable in under **3 minutes** for a trained user under normal conditions. |
| NFR-U02 | The ML acuity suggestion and SHAP explanation shall be presented in plain language alongside the numeric/coded result to support users without ML expertise. |
| NFR-U03 | The platform shall display a prominent, persistent disclaimer on all triage-related screens stating that ML predictions are advisory and do not substitute for clinical judgment. |

### 6.6 Interoperability

| ID | Requirement |
|---|---|
| NFR-I01 | All backend APIs shall use JSON over HTTP/HTTPS. |
| NFR-I02 | The ML inference API request and response schema shall be versioned and documented (OpenAPI 3.x). |
| NFR-I03 | HL7 FHIR and external EHR integration are out of scope for the initial release (see Section 13). |

---

## 7. Primary Workflows

### 7.1 Emergency Triage Workflow

```
1. Patient arrives at emergency department.
2. Triage Nurse opens a new Emergency Intake form.
3. Nurse searches for existing patient record or creates a temporary profile.
4. Nurse enters chief complaint, arrival mode, and initial vitals.
5. System submits intake data to ML inference API.
6. System displays acuity suggestion (e.g., ESI Level 2), confidence scores,
   and top SHAP features to the Nurse.
7. Nurse reviews the suggestion and escalates to a Clinician if needed.
8. Clinician reviews the suggestion and either confirms or overrides the acuity level.
   If overriding, the Clinician enters a reason.
9. Confirmed acuity is recorded in the triage event. Audit log entry is created.
```

### 7.2 Hospital Recommendation and Bed Reservation Workflow

```
1. Coordination Operator identifies a patient requiring hospital admission.
2. Operator queries the hospital list, filtered by required service,
   bed type (ICU or general), and proximity to patient location.
3. System returns ranked hospitals with live bed availability.
4. Operator selects a hospital and initiates a bed reservation.
5. System performs a concurrency-safe availability check and decrements
   the bed count atomically.
6. Reservation record is created with status "pending."
7. Operator is shown confirmation. Hospital Administrator receives notification.
8. If the patient cannot be transported, the Operator cancels the reservation.
   Bed count is restored. Audit log entry is created.
```

### 7.3 Ambulance Dispatch Workflow

```
1. Coordination Operator receives an emergency alert.
2. Operator views available ambulances on the real-time map.
3. Operator selects an ambulance and assigns it to the patient intake record.
4. Ambulance status changes to "assigned."
5. Ambulance Operator receives the assignment with patient location
   and destination hospital details.
6. As the ambulance moves, the Operator transmits location updates via the app.
7. Location updates are broadcast via Socket.IO to authorized map viewers.
8. On arrival at the hospital, the Operator updates status to "at-hospital."
9. Coordination Operator updates the reservation status to "occupied."
10. On completion, the Operator sets the ambulance to "available."
    Assignment record is closed.
```

### 7.4 User Provisioning Workflow

```
1. System Administrator or Hospital Administrator creates a new user account,
   selecting role and (if applicable) affiliated facility.
2. System generates a temporary credential token and sends it to the new
   user's email address.
3. New user logs in with the temporary token and sets a permanent password.
4. Account becomes active.
```

---

## 8. System Boundaries

### 8.1 In Scope

- ML triage acuity prediction, explainability, and inference API.
- Patient registration, intake, triage records, and history.
- Hospital profile management and live bed availability.
- Concurrency-safe bed reservation and release.
- Ambulance registration, assignment, and real-time location tracking.
- Role-based user management and authentication.
- Audit logging.
- Containerized deployment via Docker Compose.

### 8.2 External Integrations (Out of Scope, Initial Release)

- **EHR/EMR systems** — no HL7 FHIR, HL7 v2, or DICOM integration.
- **National patient identity registries** — patient identity is local to TRIAGE-X.
- **Medical billing or insurance systems.**
- **Pharmacy, lab, or radiology systems.**
- **Third-party mapping services** — geolocation is stored as coordinates; no live map tile API is required, though the frontend may integrate a tile service (e.g., OpenStreetMap) independently.
- **SMS or push notification gateways** — email notifications only.
- **Regulatory submission systems** (FDA, CE marking workflows).

### 8.3 Actors Outside the System

- Patients interact indirectly; there is no patient-facing portal.
- Clinical equipment (monitors, ECG machines) does not connect to TRIAGE-X in this release.
- Hospital bed management hardware (nurse-call systems, sensor beds) is not integrated.

---

## 9. Assumptions

| ID | Assumption |
|---|---|
| ASM-01 | A publicly available emergency triage dataset with labeled acuity levels and sufficient clinical features exists and is accessible under terms that permit research use. |
| ASM-02 | The ML model's acuity output will map to a standard triage scale (e.g., Emergency Severity Index levels 1–5 or equivalent). The specific scale will be confirmed during dataset selection. |
| ASM-03 | All users of the platform are trained healthcare or operations staff; there is no anonymous public access. |
| ASM-04 | Hospitals deploying the platform have reliable internet connectivity for real-time features (Socket.IO location updates). |
| ASM-05 | A single MongoDB instance is sufficient for the prototype; replica sets and sharding are not required for the initial release. |
| ASM-06 | Email delivery for password reset and account creation notifications will use an external SMTP provider configured via environment variables. |
| ASM-07 | All hospitals in the system are within a single administrative jurisdiction for the prototype. Multi-jurisdiction governance is out of scope. |
| ASM-08 | Clinical advisors will review the final model selection, feature set, and triage mapping before any clinical pilot use, however limited. |

---

## 10. Constraints

| ID | Constraint | Category |
|---|---|---|
| CON-01 | The platform is a prototype and must not be used as the sole basis for clinical triage decisions in a live care environment without additional validation, clinical review, and applicable regulatory clearance. | Clinical / Regulatory |
| CON-02 | All ML training data must be used in accordance with its data use agreement. PHI must not be committed to version control or logged to application logs. | Legal / Privacy |
| CON-03 | The technology stack is fixed as stated in Section 1 (Python/FastAPI for ML, Node.js/Express for backend, MongoDB, React/Vite, Socket.IO, Docker). Substitutions require documented approval. | Technical |
| CON-04 | The initial release targets a single-tenant deployment (one operational instance per Docker Compose stack). Multi-tenancy is out of scope. | Technical |
| CON-05 | Budget and timeline are not finalized at time of writing. Requirements are scoped to what is necessary and sufficient for a demonstrable prototype, not a production system. | Project |
| CON-06 | The platform will not store biometric data (fingerprints, facial recognition) in this release. | Privacy |

---

## 11. Security and Privacy Requirements

### 11.1 Authentication

| ID | Requirement |
|---|---|
| AUTH-01 | The system shall authenticate users using JSON Web Tokens (JWT). Access tokens shall have a configurable expiry (default: 15 minutes). Refresh tokens shall have a longer expiry (default: 7 days) and shall be stored server-side to enable revocation. |
| AUTH-02 | Login shall require email and password. The login response shall not reveal whether the account exists or the password was incorrect — both failure cases shall return the same generic error. |
| AUTH-03 | Accounts shall be locked after a configurable number of consecutive failed login attempts (default: 5). An administrator shall be required to unlock the account or a time-based cooldown shall apply. |
| AUTH-04 | Password reset tokens shall be single-use, time-limited (default: 30 minutes), and transmitted only to the registered email address. |

### 11.2 Authorization

| ID | Requirement |
|---|---|
| AUTHZ-01 | All protected routes shall verify the JWT signature and claims server-side before processing the request. |
| AUTHZ-02 | Facility-scoped roles (Hospital Administrator, Doctor, Triage Nurse, Ambulance Operator) shall only access data belonging to their registered facility, enforced at the data query layer, not only via frontend filtering. |
| AUTHZ-03 | Coordination Operators shall be granted read access to aggregated hospital and ambulance data across facilities, but shall not access patient-level clinical records outside their operational scope. |
| AUTHZ-04 | Any attempt to access a resource outside a user's permitted scope shall return HTTP 403 and generate an audit log entry. |

### 11.3 Data Protection

| ID | Requirement |
|---|---|
| DP-01 | All client-to-server communication shall use HTTPS (TLS 1.2 minimum). WebSocket connections (Socket.IO) shall use WSS. |
| DP-02 | Passwords shall be hashed with bcrypt (cost ≥ 12) or argon2id. No plaintext or reversibly encrypted passwords shall be stored. |
| DP-03 | Sensitive fields in the database (e.g., national ID numbers) should be encrypted at the application layer using a managed key. Key management strategy shall be documented. This is a P2 requirement for the prototype. |
| DP-04 | Application logs shall not contain patient names, national ID numbers, clinical vitals, or other PHI. Log entries shall reference patient or record IDs only. |
| DP-05 | JWT secrets and database credentials shall be provided via environment variables and must not be hardcoded in source code or committed to version control. |

### 11.4 Audit Logging

| ID | Requirement |
|---|---|
| AL-01 | The audit log shall be stored in a dedicated MongoDB collection. Standard application users shall not have write or delete access to this collection. |
| AL-02 | Each audit entry shall contain: `event_id`, `timestamp` (UTC ISO 8601), `actor_user_id`, `actor_role`, `action`, `target_type`, `target_id`, `outcome` (success / failure), `ip_address`, and optionally `details` (non-PHI context string). |
| AL-03 | Audit logs shall be retained for a minimum of 90 days in the prototype deployment. A configurable retention policy shall be documented. |
| AL-04 | System Administrators shall be able to query audit logs filtered by user, action type, target, and date range. |

### 11.5 Privacy Controls

| ID | Requirement |
|---|---|
| PRIV-01 | Patient data shall only be accessible to users with a current active role at a facility that has a care relationship with the patient. |
| PRIV-02 | The platform shall not expose an endpoint that returns a bulk export of patient records to any role other than System Administrator, and such exports shall generate an audit event. |
| PRIV-03 | The system shall provide a mechanism for a System Administrator to flag a patient record for administrative review if a data accuracy concern is raised. Full record deletion is not supported in this release; it is deferred to a future compliance review. |

---

## 12. Acceptance Criteria

Acceptance criteria define the minimum conditions under which a module is considered complete for the initial release. Each criterion must be verifiable through automated tests, manual QA, or documented review.

### 12.1 ML Triage Acuity Prediction Module

| # | Criterion |
|---|---|
| AC-ML-01 | The selected dataset(s) are documented with provenance, license, access instructions, and clinical coverage assessment. |
| AC-ML-02 | The preprocessing pipeline runs end-to-end without error on the selected dataset and produces a training-ready feature matrix. |
| AC-ML-03 | At least three model architectures have been trained, evaluated, and their metrics recorded in an experiment tracking system. |
| AC-ML-04 | The final model achieves a macro-averaged F1-score of ≥ 0.60 on the held-out test set. *(This threshold is indicative for a research prototype; it shall be re-evaluated based on the dataset and acuity distribution.)* |
| AC-ML-05 | The FastAPI `POST /predict` endpoint returns a valid JSON response with acuity prediction, confidence scores, SHAP features, model version, and timestamp for a valid input payload. |
| AC-ML-06 | The endpoint returns HTTP 422 with a structured error body for a payload with missing required fields or out-of-range values. |
| AC-ML-07 | The inference endpoint responds in under 2 seconds for a single prediction (measured from request receipt to response sent, service warm). |
| AC-ML-08 | An unauthorized request (missing or invalid API key) to the inference endpoint returns HTTP 401 or HTTP 403. |

### 12.2 Patient Management Module

| # | Criterion |
|---|---|
| AC-PM-01 | A Triage Nurse can register a new patient and complete an emergency intake form end-to-end without errors. |
| AC-PM-02 | The intake form submission triggers a call to the ML inference API and displays the returned acuity suggestion and SHAP explanation on the UI. |
| AC-PM-03 | If the ML API does not respond within the configured timeout, the intake form submits successfully with an empty acuity field and shows a warning to the user. |
| AC-PM-04 | A Doctor can confirm or override the ML acuity suggestion. An override without a reason is rejected by the API with a validation error. |
| AC-PM-05 | A user can view the full triage history for a patient they are authorized to access. |
| AC-PM-06 | A user without access to a patient's record receives HTTP 403 when attempting to view it; this event appears in the audit log. |

### 12.3 Hospital Management Module

| # | Criterion |
|---|---|
| AC-HM-01 | A Hospital Administrator can create and edit a hospital profile including services and bed counts via the API. |
| AC-HM-02 | The hospital list endpoint returns results filtered by bed type and proximity when both parameters are provided. |
| AC-HM-03 | Bed counts for a hospital cannot be decremented below zero; the API returns a validation error on any such attempt. |
| AC-HM-04 | A deactivated hospital does not appear in reservation or ambulance assignment workflows. |

### 12.4 Reservation Management Module

| # | Criterion |
|---|---|
| AC-RM-01 | A Coordination Operator can create a reservation that decrements the target hospital's bed count by one. |
| AC-RM-02 | Concurrent reservation attempts for the last available bed result in exactly one success and one "no beds available" error (verified by a concurrency test). |
| AC-RM-03 | Cancelling a reservation increments the hospital's bed count and records the cancelling user. |
| AC-RM-04 | Attempting to create a duplicate active reservation for the same patient, hospital, and bed type returns a conflict error (HTTP 409). |

### 12.5 Ambulance Management Module

| # | Criterion |
|---|---|
| AC-AM-01 | An ambulance can be registered and its status set to "available." |
| AC-AM-02 | A Coordination Operator can assign an available ambulance to a patient intake record; the ambulance status changes to "assigned." |
| AC-AM-03 | Attempting to assign an ambulance with a status other than "available" returns an error. |
| AC-AM-04 | An Ambulance Operator can transmit location updates that are broadcast via Socket.IO and visible to map viewers within 3 seconds. |

### 12.6 User Management Module

| # | Criterion |
|---|---|
| AC-UM-01 | A System Administrator can create users of any role. A Hospital Administrator can create users only for facility-scoped roles at their own facility. |
| AC-UM-02 | A deactivated user cannot authenticate; the login endpoint returns a generic authentication error. |
| AC-UM-03 | The password reset flow delivers a time-limited token to the registered email and allows the user to set a new password. The token is invalidated after first use. |

### 12.7 Security Module

| # | Criterion |
|---|---|
| AC-SEC-01 | All non-public API endpoints return HTTP 401 when called without a valid JWT. |
| AC-SEC-02 | A user with an insufficient role for a given endpoint receives HTTP 403, and the attempt is recorded in the audit log. |
| AC-SEC-03 | Audit log entries are present for all actions listed in SEC-004. |
| AC-SEC-04 | No plaintext passwords appear in logs, API responses, or the database. |
| AC-SEC-05 | The login endpoint does not differentiate between "account not found" and "wrong password" in its response body. |

---

## 13. Out of Scope — Initial Release

The following capabilities are explicitly excluded from the initial release. They are documented here to prevent scope creep and to inform future planning.

| Feature | Notes |
|---|---|
| Patient-facing portal or mobile app | Patients do not interact directly with TRIAGE-X in this release. |
| HL7 FHIR / EHR integration | Interoperability with external electronic health record systems is deferred. |
| Medical billing and insurance | No claim generation, payer integration, or coding (ICD, CPT) in scope. |
| Multi-tenancy (SaaS model) | Single-tenant deployment only. |
| Multi-role user accounts | Each user has exactly one role. |
| Automated clinical equipment data ingestion | Vitals entry is manual; no integration with bedside monitors. |
| Offline / disconnected operation | The platform assumes continuous network connectivity. |
| Native mobile applications | Frontend is web-only (React/Vite). Responsive design is encouraged but no native iOS/Android app. |
| Regulatory clearance workflows | No FDA 510(k), CE mark, or equivalent submissions are in scope. |
| Advanced analytics dashboards | Operational reporting beyond basic record views is deferred. |
| SMS / push notifications | Email only for account and password notifications. |
| Pharmacy, lab, and radiology modules | No clinical ancillary system integration. |
| Disaster / mass casualty incident (MCI) mode | Specialized MCI triage protocols are not implemented in this release. |
| Multi-language (i18n) support | English only for the prototype. |
| Automated model retraining pipelines | Model updates are manual; automated continuous training is not in scope. |

---

## 14. Unresolved Decisions

The following decisions are open and must be resolved before or during development. They are listed separately to avoid embedding unsupported assumptions in the requirements above.

| ID | Decision | Options / Notes | Owner |
|---|---|---|---|
| UD-01 | **Acuity scale selection** — Which triage scale will the ML model target? ESI (1–5), CTAS (1–5), MTS, or another? This depends on the selected dataset's labeling scheme. | Preference: ESI if dataset supports it. Confirm with clinical advisor. | Clinical Advisor + ML Lead |
| UD-02 | **Dataset selection** — Which publicly available dataset will be used for initial training? Candidates include MIMIC-ED (PhysioNet), CTU-CHB Triage Dataset, or synthetic datasets if real data access is delayed. | Each candidate has different access requirements and feature coverage. | ML Lead |
| UD-03 | **ML performance threshold** — The AC-ML-04 criterion proposes macro-F1 ≥ 0.60. This is a placeholder. The appropriate threshold depends on the acuity distribution in the chosen dataset and clinical risk tolerance. | Consult clinical advisors before finalizing. | Clinical Advisor + ML Lead |
| UD-04 | **Concurrency control mechanism** — MongoDB optimistic locking (version fields) vs. pessimistic locking vs. atomic `findOneAndUpdate` with `$inc` for bed count decrements. | `findOneAndUpdate` with conditional match is likely the simplest path in MongoDB. | Backend Lead |
| UD-05 | **Map tile provider** — Will the frontend use a commercial mapping API (Google Maps, Mapbox) or an open alternative (OpenStreetMap/Leaflet)? Licensing and API key management implications differ. | OpenStreetMap/Leaflet preferred to avoid cost and key management in prototype. | Frontend Lead |
| UD-06 | **Email provider** — Which SMTP provider will be used for password reset and notification emails? Options include SendGrid, AWS SES, Mailgun, or a self-hosted relay. | Configuration via environment variable. Provider selection does not affect feature requirements. | DevOps |
| UD-07 | **PHI field-level encryption** — CON-02 and DP-03 require that PHI not be stored in plaintext. The scope of which fields require field-level encryption (vs. relying on disk encryption at the MongoDB host) needs to be defined with legal/compliance input. | At minimum: national ID numbers. Possibly: names, dates of birth, clinical notes. | Security Lead + Legal |
| UD-08 | **Audit log immutability enforcement** — Should the audit log use MongoDB append-only access controls, a separate write-once store, or a cryptographic hash chain? For a prototype, MongoDB role restriction may be sufficient. | Assess based on intended pilot environment. | Security Lead |
| UD-09 | **Refresh token storage strategy** — Server-side refresh token storage requires a session store (Redis or MongoDB collection). Redis is not in the stated stack; MongoDB-based session store is the default assumption. | Confirm before AUTH-01 implementation. | Backend Lead |
| UD-10 | **Clinical advisory review gate** — At what milestone will a clinical advisor formally review the model feature set, preprocessing decisions, and acuity mapping before any pilot use? This gate is referenced in ASM-08 but not yet scheduled. | Required before any real-patient or clinical-environment use. | Project Lead |

---

*End of TRIAGE-X Project Requirements v0.1-draft*

---

**Document Control**

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1-draft | 2026-12-01 | Initial authoring | First complete draft |
