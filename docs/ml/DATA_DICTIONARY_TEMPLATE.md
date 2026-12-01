# TRIAGE-X — Data Dictionary Template

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Template — to be completed by ML Lead after dataset access is obtained  

---

## Purpose

This template defines the standard structure for documenting every feature used in the TRIAGE-X ML pipeline. One completed row must exist for every column that enters the preprocessing pipeline, including features that are ultimately dropped. The completed data dictionary becomes the authoritative reference for:

- Preprocessing decisions (imputation, encoding, scaling).
- Inference schema validation (the FastAPI `POST /predict` input contract).
- Clinical review (a clinical advisor should review the completed dictionary before any pilot use).
- Audit and reproducibility (linking each model version to its exact feature set).

**Fill this template after dataset access is confirmed and before preprocessing code is written.**

---

## Section 1: Feature Inventory

Each row represents one column in the raw dataset after the initial extract but before any transformation. Use one row per feature. Add rows as needed.

| Field ID | Source Table | Raw Column Name | Feature Name (normalized) | Description | Clinical Meaning | Data Type (raw) | Data Type (after encoding) | Expected Range / Categories | Available at Triage Time? | Used in Model v1? | Preprocessing Treatment | Missing Data Strategy | Missing Rate (observed) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F-001 | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Instructions for each column:**

| Column | Guidance |
|---|---|
| **Field ID** | Unique identifier. Use `F-NNN` format. |
| **Source Table** | Table or file name in the raw dataset (e.g., `triage`, `edstays`). |
| **Raw Column Name** | Exact column name as it appears in the source (e.g., `heartrate`, `o2sat`). |
| **Feature Name (normalized)** | The name used in the pipeline and inference schema (snake_case, unambiguous). |
| **Description** | One sentence describing the variable. |
| **Clinical Meaning** | Why this variable is clinically relevant to acuity prediction. |
| **Data Type (raw)** | Type in the source: `integer`, `float`, `varchar`, `text`, `timestamp`, `boolean`. |
| **Data Type (after encoding)** | Type after preprocessing: `float32`, `int8`, `one-hot binary`, `ordinal integer`, `TF-IDF vector`, `dropped`. |
| **Expected Range / Categories** | Numeric: plausible clinical range (e.g., `HR: 20–300 bpm`). Categorical: list all valid categories. |
| **Available at Triage Time?** | `Yes` if the feature can be collected at the point of triage. `No` if it requires lab results, imaging, or post-triage observation. `Partial` with explanation. Features with `No` must not enter the inference-time model. |
| **Used in Model v1?** | `Yes`, `No`, or `Candidate` (pending ablation study). |
| **Preprocessing Treatment** | Specific transformation applied: e.g., `median imputation`, `z-score normalization`, `label encoding`, `log transform`, `dropped — not available at inference time`. |
| **Missing Data Strategy** | Specific strategy for missing values: `median imputation`, `mode imputation`, `indicator flag`, `model-based imputation (specify)`, `dropped`. |
| **Missing Rate (observed)** | Percentage of rows with a null or invalid value in this column, measured on the training set. Fill after EDA. |
| **Notes** | Any additional caveats, known data quality issues, or clinical advisor comments. |

---

## Section 2: Pre-Filled Template for MIMIC-IV-ED Features

The following rows are pre-filled based on the documented schema of MIMIC-IV-ED v2.2 as described in the official documentation. All values in `Missing Rate (observed)` and confirmed preprocessing choices require EDA on the actual dataset before they can be finalized.

> **Status of this section:** Schema-based pre-fill only. Treat these as starting points, not confirmed decisions.

| Field ID | Source Table | Raw Column Name | Feature Name (normalized) | Description | Clinical Meaning | Data Type (raw) | Data Type (after encoding) | Expected Range / Categories | Available at Triage Time? | Used in Model v1? | Preprocessing Treatment | Missing Data Strategy | Missing Rate (observed) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F-001 | `triage` | `temperature` | `temperature_f` | Body temperature in degrees Fahrenheit at triage | Fever or hypothermia are independent acuity indicators | NUMERIC | float32 | 85–109°F (clinical plausible range) | Yes | Candidate | z-score normalization after outlier clipping | Median imputation | ~5.5% | Some entries were converted from free text; nulls may be de-identification artifacts (see dataset docs). Flag if imputed. |
| F-002 | `triage` | `heartrate` | `heart_rate_bpm` | Heart rate in beats per minute at triage | Tachycardia (>100) and bradycardia (<60) indicate acuity | NUMERIC | float32 | 20–300 bpm | Yes | Yes | z-score normalization after outlier clipping | Median imputation | ~4.0% | Clip values outside 20–300 as likely errors before imputation. |
| F-003 | `triage` | `resprate` | `resp_rate_rpm` | Respiratory rate in breaths per minute at triage | Tachypnea (>20) and bradypnea (<12) indicate acuity | NUMERIC | float32 | 5–60 rpm | Yes | Yes | z-score normalization after outlier clipping | Median imputation | ~4.8% | High rates (>60) likely recording errors; clip before imputation. |
| F-004 | `triage` | `o2sat` | `o2_saturation_pct` | Peripheral oxygen saturation (SpO₂) at triage | Hypoxia (SpO₂ < 94%) is a critical acuity indicator | NUMERIC | float32 | 50–100% | Yes | Yes | Min-max normalization within 50–100 | Median imputation | ~4.8% | Values above 100 or below 50 are physiologically implausible; drop or clip. |
| F-005 | `triage` | `sbp` | `systolic_bp_mmhg` | Systolic blood pressure in mmHg at triage | Hypotension (<90) or hypertensive crisis (>180) indicate acuity | NUMERIC | float32 | 50–250 mmHg | Yes | Yes | z-score normalization after outlier clipping | Median imputation | ~4.3% | Clip at clinical plausible range before imputation. |
| F-006 | `triage` | `dbp` | `diastolic_bp_mmhg` | Diastolic blood pressure in mmHg at triage | Component of blood pressure acuity assessment | NUMERIC | float32 | 20–160 mmHg | Yes | Candidate | z-score normalization after outlier clipping | Median imputation | ~4.5% | Assess correlation with SBP; consider dropping if redundant. |
| F-007 | `triage` | `pain` | `pain_score` | Self-reported pain score at triage, scale 0–10 | Severe pain (≥7) is a clinical threshold relevant to ESI | TEXT → Numeric | float32 | 0–10 | Yes | Candidate | Parse text to numeric; clip to 0–10; z-score normalize | Median imputation after parsing | Unknown | Contains free text entries like "none", "10/10", "7-8". Requires parsing logic. Flag non-parseable entries. |
| F-008 | `triage` | `chiefcomplaint` | `chief_complaint_text` | De-identified free-text chief complaint at triage | Chief complaint is a primary driver of acuity assignment | TEXT | Encoded vector | Variable text | Yes | Candidate (Phase 2) | TF-IDF vectorization (top N terms) or categorical lookup against common complaint groups | Drop or encode as "unknown" | Unknown | High-cardinality free text. Recommend excluding from v1 baseline; include in v2 as optional feature. De-identification may alter or remove some entries. |
| F-009 | `edstays` | `gender` | `gender` | Administrative gender (M or F) | Included for fairness audit; not a primary acuity predictor | VARCHAR | binary (0/1 or one-hot) | M, F | Yes | Candidate | Label encode: M=0, F=1; unknown=NaN | Mode imputation or indicator flag | Low | Do not use as a clinical feature. Include for bias/fairness analysis only. |
| F-010 | `edstays` | `race` | `race` | Self-reported race | Included for fairness audit only; not a clinical acuity predictor | VARCHAR | One-hot or ordinal | 33 categories (see documentation) | Yes | No (fairness audit only) | Stratification variable for fairness evaluation; not an input feature | — | Low | Must not be used as a model input feature. Use only to stratify evaluation metrics. |
| F-011 | `edstays` | `arrival_transport` | `arrival_mode` | Method of arrival at the ED | Ambulance arrival may be associated with higher acuity | VARCHAR | One-hot | WALK IN, AMBULANCE, HELICOPTER, UNKNOWN, OTHER | Yes | Candidate | One-hot encoding; collapse UNKNOWN and OTHER into single category | Mode imputation | Low | Helicopter arrivals are very rare (~868 out of 425K); may need collapsing with AMBULANCE for model stability. |
| F-012 | `edstays` | `intime` | `arrival_hour` | Hour of arrival (derived from intime) | Time-of-day patterns may correlate with case mix | TIMESTAMP → INTEGER | int (0–23) | 0–23 | Yes | Candidate | Extract hour; apply cyclical encoding (sin/cos) or categorical binning | None (always present) | Zero | Cyclical encoding preserves hour-23 → hour-0 continuity. |
| F-013 | `triage` | `acuity` | `acuity_esi` | **Target label** — ESI level 1–5 assigned by triage nurse | The variable the model learns to predict | NUMERIC | integer (1–5) | 1, 2, 3, 4, 5 | N/A (target) | TARGET | Exclude from features; use as label. Drop rows where null. | Drop rows (~6,987 rows, ~1.6%) | ~1.6% | Do NOT use this as a feature. This is the classification target. |

---

## Section 3: Features Explicitly Excluded from Inference

The following are features present in the MIMIC-IV-ED dataset that must **not** be used as model inputs at inference time. They represent post-triage information not available when a real-time prediction is made.

| Feature Category | Examples | Reason for Exclusion |
|---|---|---|
| Disposition | `edstays.disposition` | Recorded at discharge, not at triage |
| Hospital admission | `edstays.hadm_id` | Known only after the admission decision is made |
| Lab results | MIMIC-IV hospital tables | Not yet ordered or resulted at triage |
| Medication administration | `pyxis` table | Administered after triage assessment |
| Diagnosis codes | `diagnosis` table | Assigned at or after discharge |
| Length of stay | Derived from `intime`/`outtime` | Known only at discharge |
| Serial vital signs | `vitalsign` table (post-triage) | Measured after triage assessment |

> **Data leakage note:** Including any of the above in model training creates a leakage scenario where the model implicitly learns from outcomes that cannot be known at inference time. This would produce artificially inflated performance metrics and a model that fails in deployment.

---

## Section 4: Target Label Definition

| Field | Value |
|---|---|
| **Variable** | `triage.acuity` (MIMIC-IV-ED) |
| **Task type** | Multi-class classification |
| **Number of classes** | 5 |
| **Class labels** | 1 (most critical), 2, 3, 4, 5 (least critical) |
| **Assignment process** | Assigned by a registered nurse at first triage contact |
| **Instrument** | Emergency Severity Index (ESI) v4 |
| **Null handling** | Drop rows where `acuity` is null (~6,987 rows in v2.2) |
| **Class ordinal relationship** | The classes are **ordinal** (1 is more severe than 2, etc.). Consider whether the model should use ordinal loss or treat classes as nominal. |
| **Clinical safety consideration** | Errors in predicting ESI 1 and 2 (under-triage) carry greater clinical risk than over-triage of ESI 4 and 5. Evaluation and threshold selection must reflect asymmetric costs. |

### Class Label Reference

| Label | ESI Level | Clinical Definition (per MIMIC-IV documentation) |
|---|---|---|
| 1 | Immediate | Unresponsive, apneic, pulseless, intubated, or requires immediate intervention (Narcan, cardioversion, trauma protocol, stroke, STEMI) |
| 2 | Emergent | High-risk situation, new-onset confusion, suicidal/homicidal, lethargy, seizure, possible ectopic, immunocompromised with fever, severe pain/distress, vital sign instability |
| 3 | Urgent | Requires ≥ 2 resources (labs, EKG, X-ray, IV fluids, etc.) with stable vital signs |
| 4 | Less Urgent | Requires exactly 1 resource |
| 5 | Non-Urgent | Requires no resources |

---

## Section 5: Derived Features (Optional)

Document any features derived during preprocessing that are not direct column copies from the source.

| Derived Feature ID | Feature Name | Derivation Formula / Logic | Source Columns | Rationale | Available at Inference Time? |
|---|---|---|---|---|---|
| DF-001 | `shock_index` | `heart_rate_bpm / systolic_bp_mmhg` | F-002, F-005 | A validated clinical ratio associated with hemodynamic instability | Yes (if HR and SBP are present) |
| DF-002 | `pulse_pressure` | `systolic_bp_mmhg - diastolic_bp_mmhg` | F-005, F-006 | Narrow pulse pressure can indicate cardiac tamponade or severe shock | Yes |
| DF-003 | `arrival_hour_sin` | `sin(2π × arrival_hour / 24)` | F-012 | Cyclical encoding of hour to preserve circular time structure | Yes |
| DF-004 | `arrival_hour_cos` | `cos(2π × arrival_hour / 24)` | F-012 | Paired with DF-003 for full cyclical encoding | Yes |

> **Note:** Derived features based on clinical ratios (e.g., shock index) should be reviewed by a clinical advisor before inclusion to confirm that the derivation is clinically meaningful and that the formula is correctly specified.

---

## Section 6: Preprocessing Pipeline Specification

The preprocessing pipeline must be **serialized** (e.g., as a scikit-learn `Pipeline` object) so that training-time transformations are identically applied at inference time.

| Step | Operation | Applies To | Implementation Note |
|---|---|---|---|
| 1 | Drop rows where `acuity_esi` is null | Label column | Before train/test split |
| 2 | Outlier clipping (clinical range) | All numeric vitals | Clip to plausible ranges before imputation |
| 3 | Numeric imputation | All numeric features with missing values | Use median computed on training set only |
| 4 | Pain text parsing | `pain_score` | Parse text to float; non-parseable → NaN; then impute |
| 5 | Categorical encoding | `arrival_mode`, `gender` | One-hot or label encoding; fit on training set only |
| 6 | Feature scaling | Numeric features | StandardScaler or MinMaxScaler; fit on training set only |
| 7 | Chief complaint encoding | `chief_complaint_text` (if used) | TF-IDF or embedding; fit on training set only |
| 8 | Drop non-inference features | Post-triage outcomes | Before pipeline fit |

> **Fit-on-train-only rule:** All statistics used in preprocessing (median values, encoder vocabularies, scaler parameters) must be computed on the training set and applied to validation and test sets without re-fitting. Violations constitute data leakage.

---

## Section 7: Inference Input Schema

This section defines the JSON schema that the FastAPI `POST /predict` endpoint will accept. It is derived directly from the features marked `Used in Model v1? = Yes` in Section 2.

> **Status:** To be finalized after feature selection and ablation study. The structure below is illustrative.

```json
{
  "schema_version": "1.0",
  "fields": {
    "heart_rate_bpm": {
      "type": "number",
      "required": true,
      "min": 20,
      "max": 300,
      "unit": "beats per minute"
    },
    "resp_rate_rpm": {
      "type": "number",
      "required": true,
      "min": 5,
      "max": 60,
      "unit": "breaths per minute"
    },
    "o2_saturation_pct": {
      "type": "number",
      "required": true,
      "min": 50,
      "max": 100,
      "unit": "percent"
    },
    "systolic_bp_mmhg": {
      "type": "number",
      "required": true,
      "min": 50,
      "max": 250,
      "unit": "mmHg"
    },
    "temperature_f": {
      "type": "number",
      "required": false,
      "min": 85,
      "max": 109,
      "unit": "degrees Fahrenheit"
    },
    "pain_score": {
      "type": "number",
      "required": false,
      "min": 0,
      "max": 10,
      "unit": "0-10 scale"
    },
    "arrival_mode": {
      "type": "string",
      "required": false,
      "enum": ["WALK_IN", "AMBULANCE", "HELICOPTER", "OTHER", "UNKNOWN"]
    },
    "gender": {
      "type": "string",
      "required": false,
      "enum": ["M", "F", "UNKNOWN"]
    }
  }
}
```

**Notes on the inference schema:**
- Fields marked `required: false` will be imputed at inference time using the training-set median or mode.
- The schema version must be incremented if features are added or removed.
- The model version identifier must accompany every inference response so that the exact feature schema used for training is traceable.

---

## Document Control

| Version | Date | Change |
|---|---|---|
| 0.1-draft | 2026-12-01 | Initial template; MIMIC-IV-ED pre-fill |

*Fill in observed statistics (missing rates, confirmed preprocessing choices) after EDA on the actual dataset.*
