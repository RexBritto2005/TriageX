# TRIAGE-X — ML Engineering Specification

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Draft — pending ML Lead and Clinical Advisor review  
**Related documents:**
- `docs/ml/DATASET_COMPARISON.md`
- `docs/ml/DATASET_SELECTION_RECORD.md`
- `docs/ml/DATA_DICTIONARY_TEMPLATE.md`
- `docs/requirements/PROJECT_REQUIREMENTS.md`
- `docs/architecture/SYSTEM_ARCHITECTURE.md`

> **Scope boundary:** This document specifies design and engineering decisions for the ML pipeline. It does not contain trained models, evaluation results, or performance claims. All numerical thresholds marked as **(placeholder — pending EDA)** must be confirmed from actual data before training begins. No model has been trained as of this document version.

> **Clinical disclaimer:** The TRIAGE-X ML model is a decision-support tool. All predictions are advisory. Final triage and treatment decisions are the exclusive responsibility of licensed clinicians. Performance thresholds in this document are engineering targets, not clinical safety guarantees. Clinical validation is a separate, required activity beyond this specification.

---

## Table of Contents

1. [Task Definition](#1-task-definition)
2. [Target Label and Clinical Interpretation](#2-target-label-and-clinical-interpretation)
3. [Candidate Input Features](#3-candidate-input-features)
4. [Leakage Prevention — Features Excluded from Training](#4-leakage-prevention--features-excluded-from-training)
5. [Data Preprocessing Strategy](#5-data-preprocessing-strategy)
6. [Missing-Value Strategy](#6-missing-value-strategy)
7. [Categorical Feature Encoding](#7-categorical-feature-encoding)
8. [Train / Validation / Test Strategy](#8-train--validation--test-strategy)
9. [Patient-Level and Temporal Leakage Prevention](#9-patient-level-and-temporal-leakage-prevention)
10. [Baseline Model](#10-baseline-model)
11. [Random Forest and XGBoost Comparison](#11-random-forest-and-xgboost-comparison)
12. [Hyperparameter Tuning](#12-hyperparameter-tuning)
13. [Class Imbalance Handling](#13-class-imbalance-handling)
14. [Evaluation Metrics](#14-evaluation-metrics)
15. [Under-Triage Error Analysis](#15-under-triage-error-analysis)
16. [Probability Calibration](#16-probability-calibration)
17. [SHAP Explainability](#17-shap-explainability)
18. [Model Versioning](#18-model-versioning)
19. [Reproducibility](#19-reproducibility)
20. [Model Limitations and Monitoring](#20-model-limitations-and-monitoring)
21. [Model Acceptance Criteria](#21-model-acceptance-criteria)
22. [Python Project Structure](#22-python-project-structure)
23. [Unresolved Items](#23-unresolved-items)

---

## 1. Task Definition

| Property | Value |
|---|---|
| **Task type** | Supervised multi-class classification |
| **Number of classes** | 5 |
| **Input** | Structured triage-time patient data (vitals, demographics, arrival context) |
| **Output** | Predicted ESI acuity level (1–5), class probability scores, SHAP explanation |
| **Prediction horizon** | Instantaneous — a single prediction per triage event at the moment of intake |
| **Unit of prediction** | One ED visit (one row in the `triage` table) |
| **Nature of output** | Advisory — the model suggests, a clinician decides |
| **Dataset** | Primary: MIMIC-IV-ED v2.2 (pending credentialed access). Backup: Yale-EMMLC. See `DATASET_COMPARISON.md`. |

The task is a **5-class ordinal classification problem**. The classes have a natural ordering (ESI 1 is more severe than ESI 2, etc.), but the clinical cost of errors is asymmetric: under-triage (predicting a lower acuity than the true level) carries a higher patient safety risk than over-triage. This asymmetry must be reflected in both the training objective and the evaluation framework.

---

## 2. Target Label and Clinical Interpretation

### 2.1 Label Definition

| Property | Value |
|---|---|
| **Variable** | `triage.acuity` (MIMIC-IV-ED v2.2) |
| **Assignment** | Registered nurse, at first triage contact |
| **Scale** | Emergency Severity Index (ESI) v4, 5 levels |
| **Null handling** | Rows where `acuity IS NULL` are excluded from training (~6,987 rows, ~1.6%) |
| **Nature** | Clinician-assigned; not derived, not synthetic |

### 2.2 ESI Level Definitions

| ESI Level | Label in model | Clinical definition (MIMIC-IV documentation) | Clinical urgency |
|---|---|---|---|
| 1 | `1` | Unresponsive, apneic, pulseless, intubated, or requires immediate intervention (Narcan, cardioversion, trauma protocol, stroke, STEMI) | Immediate — seconds matter |
| 2 | `2` | High-risk situation, new-onset confusion, suicidal/homicidal, lethargy, seizure, possible ectopic, immunocompromised with fever, severe pain/distress, vital sign instability | Emergent — minutes matter |
| 3 | `3` | Requires ≥ 2 resources (labs, EKG, X-ray, IV fluids) with stable vital signs | Urgent — tens of minutes |
| 4 | `4` | Requires exactly 1 resource | Less urgent — hours |
| 5 | `5` | Requires no resources | Non-urgent |

### 2.3 Label Quality Considerations

The ESI label is nurse-assigned and therefore subject to inter-rater variability. This is a known property of real-world clinical triage data, not an artifact of MIMIC-IV. Its practical consequences for modelling:

- Noise is highest at the ESI 2/3 boundary — the most clinically contested area in ESI practice.
- Adjacent-class errors (predicting ESI 3 when the true label is ESI 2) are common in both human and model triage, and are qualitatively different from non-adjacent errors (predicting ESI 5 when the true label is ESI 1).
- Label noise is not correctable without re-examining the original records. It must be treated as an inherent ceiling on model accuracy.

**Implication:** Accuracy alone is not an appropriate target metric. The evaluation must separately examine adjacent-class confusion versus non-adjacent-class confusion, with particular attention to under-triage in the high-acuity classes (ESI 1 and 2).

### 2.4 What This Label Is Not

| Label | Is it the target? | Why not |
|---|---|---|
| Hospital admission (admitted vs. discharged) | No | A downstream outcome, not triage acuity; available only at discharge |
| Mortality (in-hospital or 30-day) | No | Outcome, not triage decision |
| Length of stay | No | Outcome, not triage decision |
| NHAMCS `IMMEDR` (immediacy/wait time) | No | A recommended wait time, not an ESI assignment; see DATASET_COMPARISON.md |
| NHAMCS-derived ESI (Pines et al., 2020) | No | Uses post-triage resource variables; data leakage for real-time prediction |

---

## 3. Candidate Input Features

All features listed here are **available at the moment of triage assessment** — before any lab results, imaging, medication, or treatment decisions have been made. Features not satisfying this constraint are listed in Section 4.

### 3.1 Core Vital Signs (from `triage` table)

These are the primary clinical signals in ESI assessment.

| Feature ID | Raw column | Normalized name | Type | Plausible range | Clinical role in ESI |
|---|---|---|---|---|---|
| F-001 | `temperature` | `temperature_f` | float | 85–109 °F | Fever (>100.4) or hypothermia (<96) relevant to ESI 2 triggers |
| F-002 | `heartrate` | `heart_rate_bpm` | float | 20–300 bpm | Tachycardia >100 or bradycardia <60; vital sign instability drives ESI 2 |
| F-003 | `resprate` | `resp_rate_rpm` | float | 5–60 rpm | Tachypnea >20 or bradypnea <12; respiratory distress is an ESI 2 indicator |
| F-004 | `o2sat` | `o2_saturation_pct` | float | 50–100% | SpO₂ < 94% (hypoxia) is a critical ESI 2/1 trigger |
| F-005 | `sbp` | `systolic_bp_mmhg` | float | 50–250 mmHg | Hypotension <90 mmHg is an ESI 2 vital sign instability criterion |
| F-006 | `dbp` | `diastolic_bp_mmhg` | float | 20–160 mmHg | Contributes to blood pressure assessment; correlated with SBP |
| F-007 | `pain` (parsed) | `pain_score` | float | 0–10 | Severe pain ≥ 7 is clinically relevant to ESI 2 (severe distress) |

### 3.2 Arrival Context (from `edstays` table)

| Feature ID | Raw column | Normalized name | Type | Categories | Clinical role |
|---|---|---|---|---|---|
| F-008 | `arrival_transport` | `arrival_mode` | categorical | WALK_IN, AMBULANCE, HELICOPTER, UNKNOWN, OTHER | Ambulance/helicopter arrival is associated with higher acuity case mix |
| F-009 | `intime` (derived) | `arrival_hour_sin`, `arrival_hour_cos` | float | Cyclical encoding of 0–23 | Time-of-day patterns in case mix (e.g., overnight trauma) |

### 3.3 Demographics (fairness audit and secondary model)

| Feature ID | Raw column | Normalized name | Type | Use | Note |
|---|---|---|---|---|---|
| F-010 | `gender` | `gender` | binary | Candidate — fairness audit | Not a primary clinical acuity predictor; must not be a primary driver |
| F-011 | `race` | `race` | categorical | **Not a model input** — stratification only | Must not be used as a model feature; used only for subgroup evaluation |

### 3.4 Derived Features (Phase 1 candidates)

These are engineered from existing features and are computable at triage time.

| Feature ID | Derivation | Name | Rationale |
|---|---|---|---|
| DF-001 | `heart_rate_bpm / systolic_bp_mmhg` | `shock_index` | Validated clinical ratio; SI > 1.0 is associated with hemodynamic instability and hemorrhagic shock. Requires clinical advisor confirmation before inclusion. |
| DF-002 | `systolic_bp_mmhg - diastolic_bp_mmhg` | `pulse_pressure` | Narrow pulse pressure can indicate cardiac tamponade or severe shock. |
| DF-003 | `sin(2π × arrival_hour / 24)` | `arrival_hour_sin` | Cyclical time encoding |
| DF-004 | `cos(2π × arrival_hour / 24)` | `arrival_hour_cos` | Cyclical time encoding |

### 3.5 Phase 2 Feature Extensions (not in v1 baseline)

The following features are deferred to a second model iteration. Including them in v1 would increase pipeline complexity before the core numeric model is validated.

| Feature category | Source | Reason for deferral |
|---|---|---|
| Chief complaint text | `triage.chiefcomplaint` | Requires NLP encoding; de-identification artifacts; adds pipeline complexity |
| Prior ED visit count | MIMIC-IV hospital tables (`edstays`) | Requires patient-level aggregation; additional DUA for MIMIC-IV hospital module |
| Prior diagnoses / comorbidities | MIMIC-IV hospital tables | Additional DUA; significantly increases preprocessing scope |
| Prior medications | MIMIC-IV `medrecon` table | High missingness; requires medication normalization |

---

## 4. Leakage Prevention — Features Excluded from Training

Data leakage occurs when a model learns from information that is not available at the moment the model would be deployed. For a triage acuity classifier, the prediction moment is the initial triage assessment — before any clinical workup has begun.

The following features must be **strictly excluded** from both training and inference.

### 4.1 Mandatory Exclusions

| Feature | Source | Reason |
|---|---|---|
| `disposition` | `edstays.disposition` | Recorded at discharge; known only after care delivery |
| `hadm_id` / hospital admission status | `edstays.hadm_id` | Known only after the admission decision is made |
| Length of stay | `outtime - intime` | Requires `outtime`; known only at discharge |
| Serial vital signs | `vitalsign` table | Measured during the ED stay, after triage |
| Lab results | MIMIC-IV hospital tables | Ordered and resulted after triage |
| Imaging results | MIMIC-IV hospital tables | Ordered after triage |
| Medication administration | `pyxis` table | Administered after triage |
| Diagnosis codes | `diagnosis` table | Assigned at or after discharge |
| Discharge medications | MIMIC-IV | Post-discharge |
| `outtime` timestamp | `edstays` | Contains future information |

### 4.2 Why This Matters

Including any of the above variables — even indirectly, e.g., as an aggregate — would cause the model to learn patterns from information unavailable at inference time. The model would appear to perform better during offline evaluation but would fail in deployment where these values are absent. This is the most consequential engineering error in clinical ML.

**Verification requirement:** Before training, an explicit leakage audit must be run. Each column in the training feature matrix must be traced back to a confirmed triage-time source. This audit must be documented and reviewed.

### 4.3 Borderline Cases

| Feature | Status | Reasoning |
|---|---|---|
| `gender` from `edstays` | Allowed (candidate) | Known at registration, before triage |
| `race` from `edstays` | Allowed (stratification only) | Known at registration; not used as a model input |
| `arrival_transport` from `edstays` | Allowed | Recorded on arrival; available at triage |
| `intime` (hour extraction) | Allowed | Known at the moment of arrival |
| Prior visit count (aggregated over past visits) | Conditional — Phase 2 only | Requires careful temporal construction: only visits with `outtime` before the current `intime` may be counted. Incorrect aggregation that includes the current visit is leakage. |

---

## 5. Data Preprocessing Strategy

The preprocessing pipeline is implemented as a serializable scikit-learn `Pipeline` object. All statistics (medians, encoder vocabularies, scaler parameters) are fitted exclusively on the training set and applied to validation and test sets without re-fitting. Violations of this rule constitute data leakage.

### 5.1 Pipeline Stages

```
Raw features
    ↓
Stage 1: Row-level exclusions
    - Drop rows where acuity_esi IS NULL
    - Drop rows where ALL vital signs are null (non-informative records)
    ↓
Stage 2: Outlier clipping (per feature, using clinical range)
    - Clip numeric vitals to plausible ranges before imputation
    - Values outside clinical range are more likely recording errors than extremes
    ↓
Stage 3: Pain score text parsing
    - Parse text field to numeric: "7/10" → 7.0, "none" → 0.0, "7-8" → 7.5 (mean)
    - Non-parseable entries → NaN (handled in Stage 4)
    ↓
Stage 4: Missing value imputation
    - Numeric features: median imputation (fit on train only)
    - Add missingness indicator flags alongside imputed values
    ↓
Stage 5: Categorical encoding
    - Arrival mode: one-hot encoding (fit on train only)
    - Gender: binary encoding (M=0, F=1, unknown=NaN → imputed)
    ↓
Stage 6: Derived feature computation
    - Shock index, pulse pressure (computed from already-cleaned numeric columns)
    ↓
Stage 7: Feature scaling
    - StandardScaler on all numeric features (fit on train only)
    - Tree-based models (RF, XGBoost) do not require scaling for performance
      but uniform scaling simplifies SHAP interpretation
    ↓
Feature matrix ready for model training
```

### 5.2 Outlier Clipping Ranges

These are physiologically plausible ranges. Values outside these ranges are more likely data entry errors than genuine extremes.

| Feature | Clip min | Clip max | Basis |
|---|---|---|---|
| `heart_rate_bpm` | 20 | 300 | Physiological extremes (documented cases of ~300 in SVT; <20 non-survivable without intervention) |
| `resp_rate_rpm` | 4 | 60 | Clinical extremes |
| `o2_saturation_pct` | 50 | 100 | SpO₂ < 50 is incompatible with consciousness; > 100 is physically impossible |
| `systolic_bp_mmhg` | 40 | 300 | Extreme hypotension and hypertensive emergency bounds |
| `diastolic_bp_mmhg` | 20 | 200 | Clinical extremes |
| `temperature_f` | 85 | 115 | Survivable hypothermia and hyperthermia extremes |
| `pain_score` | 0 | 10 | Scale bounds — defined |

> **Note:** Clipping does not impute; it replaces values outside the range with the boundary value. Clipping happens before imputation so that extreme outliers do not inflate or deflate the imputation median.

### 5.3 Pain Score Text Parsing Rules

The `pain` field in MIMIC-IV-ED is stored as free text. A deterministic parsing function must be applied:

| Input pattern | Parsed value | Rule |
|---|---|---|
| Plain integer or float: `"7"`, `"7.0"` | 7.0 | Direct cast |
| Fraction: `"7/10"`, `"8/10"` | Numerator (7.0, 8.0) | Extract numerator |
| Range: `"7-8"`, `"6-7"` | Mean (7.5, 6.5) | Take midpoint |
| Word: `"none"`, `"no pain"`, `"0"` | 0.0 | Map to zero |
| Word: `"worst"`, `"10/10"` | 10.0 | Map to maximum |
| Ambiguous / non-parseable | NaN | Falls through to imputation |

This parsing function must be **identical** in the training pipeline and in the inference service. A discrepancy here is a silent bug that degrades inference performance.

### 5.4 Serialization Requirement

The complete preprocessing pipeline must be serialized to disk alongside the model artifact:

```
models/v1.0.0/
├── pipeline.joblib          ← Contains both preprocessor and model (sklearn Pipeline)
├── feature_list.json        ← Ordered list of input features (inference schema)
├── preprocessing_stats.json ← Fitted medians, encoder vocabularies (for auditability)
└── metadata.json            ← Training date, dataset version, pipeline hash
```

The inference service loads `pipeline.joblib` and calls `pipeline.predict_proba(X)`. It never re-constructs the preprocessing logic from scratch.

---

## 6. Missing-Value Strategy

### 6.1 Rationale

MIMIC-IV-ED vital sign missingness is documented at approximately 4–6% per feature (see `DATA_DICTIONARY_TEMPLATE.md` Section 2). Missingness is **not random** — it is higher for certain visit types (e.g., level 1 patients who are rushed directly to a resuscitation bay without a full vital sign set). Imputing without an indicator flag loses this signal.

### 6.2 Strategy Per Feature Type

| Feature type | Strategy | Indicator flag? |
|---|---|---|
| Numeric vital signs | Median imputation (training median, applied at inference) | Yes — add binary `{feature}_was_missing` column |
| Pain score (after parsing) | Median imputation | Yes |
| Arrival mode (categorical) | Most-frequent-category imputation | No (low missingness) |
| Gender | Most-frequent imputation | No (low missingness) |
| Arrival hour | Never missing (derived from `intime`; `intime` is mandatory) | N/A |

### 6.3 Indicator Flag Design

For each numeric feature `f` with non-trivial missingness (> 1%), add a binary column `f_missing`:

```
f_missing = 1  if the original value was null before imputation
f_missing = 0  if the original value was present
```

This allows the model to learn patterns associated with missingness itself — e.g., the absence of a respiratory rate may correlate with a walk-in patient presenting with a minor complaint, or conversely with a critical patient who bypassed the standard assessment.

### 6.4 Training vs. Inference Consistency

At inference time, the FastAPI service receives a payload that may contain null/absent fields. The inference pipeline must apply the same imputation medians that were fitted on the training set. These medians are stored in `preprocessing_stats.json` and loaded at service startup.

**A missing vital sign at inference time is not an error.** It is an expected condition that the pipeline handles.

### 6.5 Rows With Extreme Missingness

Rows where more than 5 of the 7 vital signs are null represent incomplete assessments. The decision on whether to include or exclude these rows must be made after EDA. **(Unresolved item UNR-01 — see Section 23.)**

---

## 7. Categorical Feature Encoding

### 7.1 Arrival Mode

**Method:** One-hot encoding.

Categories (from `edstays.arrival_transport`):
- `WALK_IN` → `arrival_walk_in`
- `AMBULANCE` → `arrival_ambulance`
- `HELICOPTER` → `arrival_helicopter` (rare; ~868/425K — assess whether to collapse with AMBULANCE)
- `UNKNOWN` / `OTHER` → `arrival_other` (collapsed)

**Sparse category handling:** `HELICOPTER` has ~0.2% prevalence. Options are:
1. Keep as a separate one-hot column — the model may learn a valid signal from helicopter arrivals.
2. Collapse into `arrival_ambulance` — reduces sparsity but loses specificity.

Decision: **(Unresolved item UNR-02 — see Section 23.)** Default: keep separate; reassess if model instability is observed.

**Drop-first:** One category is dropped to avoid multicollinearity (not critical for tree-based models, but applied for consistency).

### 7.2 Gender

**Method:** Binary label encoding: `M → 0`, `F → 1`, unknown → imputed as most frequent.

This is used as a candidate feature only. If feature importance analysis indicates it contributes minimally to performance and raises fairness concerns, it is removed before deployment.

### 7.3 Race

**Method:** Not encoded for model input. Race is used only as a stratification variable in evaluation (see Section 14). Including race as a model feature would encode health disparities into predictions and risk amplifying existing triage bias.

### 7.4 Chief Complaint (Phase 2)

**Method (deferred):** When included in Phase 2:
- TF-IDF vectorization (top 500–1000 terms), sparse representation.
- Alternatively: map to a predefined clinical category taxonomy (e.g., chief complaint categories from the NHAMCS reason-for-visit classification).
- Embedding-based encoding (sentence transformers) is a Phase 3 option.

The choice depends on de-identification quality in MIMIC-IV-ED's `chiefcomplaint` field, which must be evaluated after data access.

---

## 8. Train / Validation / Test Strategy

### 8.1 Split Design

The dataset is split **chronologically**, not randomly. This is a deliberate choice for clinical ML (see Section 9).

```
Temporal split (MIMIC-IV-ED covers 2011–2019)
┌─────────────────────────────────────────────────────────────┐
│  Train          2011 – 2016          ~65–70% of stays       │
│  Validation     2017                 ~10–15% of stays       │
│  Test           2018 – 2019          ~15–20% of stays       │
└─────────────────────────────────────────────────────────────┘
```

The exact year boundaries must be computed after data access to achieve approximately the target proportions. **(Unresolved item UNR-03.)**

**Why temporal split:** A random split would allow the model to learn patterns from visits that happened after the test period, which would not be possible in deployment. A temporal split provides a more realistic estimate of how the model performs on future data it has not seen.

### 8.2 Cross-Validation on the Training Set

After the temporal split is applied, a **stratified k-fold cross-validation (k = 5)** is used within the training set for:
- Hyperparameter tuning (see Section 12).
- Model comparison (see Section 11).

Stratified folds preserve the ESI class distribution in each fold, which matters because ESI 1 is very rare.

**Important:** Cross-validation folds are drawn only from the training period data. The validation and test sets are never used during hyperparameter search.

### 8.3 Final Evaluation

The test set (2018–2019 data) is used **exactly once**, after the final model is chosen and trained on the full training set. It is not used iteratively during development. Using the test set more than once introduces optimistic bias.

---

## 9. Patient-Level and Temporal Leakage Prevention

### 9.1 Patient-Level Leakage

MIMIC-IV-ED contains multiple visits from the same patient (many patients visit the ED more than once). A naive random split may assign some visits from the same patient to both the training and test sets, allowing the model to implicitly learn patient-specific patterns that are not generalizable.

**Solution:** Group-aware splitting by patient (`subject_id`).

The temporal split already largely addresses this, but an explicit check is required:

```python
# Verification step (not training code):
train_patients = set(train_df['subject_id'])
test_patients = set(test_df['subject_id'])
overlap = train_patients & test_patients
# overlap should be empty (or very small due to patients who visited across year boundaries)
```

If a patient has visits spanning the train/test boundary (e.g., a 2016 visit and a 2018 visit), both are retained but the temporal split still ensures the model cannot see the future visit during training. **(Unresolved item UNR-03: quantify overlap after data access.)**

### 9.2 Temporal Leakage in Preprocessing

All preprocessing statistics (medians, encoder vocabularies, scaler means and standard deviations) must be computed on the **training set only** and applied to validation and test sets. This includes:

- Imputation medians.
- One-hot encoder category lists.
- StandardScaler mean and variance.
- TF-IDF vocabulary (Phase 2).

Computing these on the full dataset before splitting is a subtle but common error.

### 9.3 Temporal Leakage in Derived Features

Derived features based on aggregates over past visits (Phase 2) must be constructed using only information available before the current visit's `intime`:

```python
# Correct: count prior visits where outtime < current intime
# Incorrect: count all visits for the same patient (includes future visits)
```

This requires a carefully constructed SQL window query or pandas groupby with cumulative counting.

### 9.4 Leakage Audit Checklist

Before training begins, the following must be verified and documented:

| Check | Method | Expected result |
|---|---|---|
| No post-triage features in feature matrix | Column-by-column review against Section 4 | Zero post-triage columns |
| No test set data in preprocessing stats | Verify pipeline is fitted on train only | Confirmed in code review |
| No patient-level data crossing train/test boundary (beyond year boundary cases) | `subject_id` overlap check | Overlap = 0 or explained by boundary visits |
| No future visit aggregates in derived features | SQL/pandas query audit | Zero forward-looking aggregations |
| Acuity label not present in feature matrix | Verify label is not in `X` | Confirmed |

---

## 10. Baseline Model

### 10.1 Purpose of a Baseline

A baseline establishes the performance floor. All candidate models must exceed the baseline to justify their additional complexity.

The baseline answers: "How well can the simplest possible approach do?"

### 10.2 Stratified Majority-Class Classifier

**Type:** scikit-learn `DummyClassifier(strategy='stratified')` or `strategy='most_frequent'`.

**Purpose:** Establishes the chance-level performance for each metric. Any model that does not significantly exceed this provides no value over the null hypothesis.

### 10.3 Logistic Regression Baseline

**Type:** `sklearn.linear_model.LogisticRegression(multi_class='multinomial', C=1.0, max_iter=500)`

**Rationale:**
- Interpretable coefficients — provides early evidence on which features are most informative.
- Fast to train — allows rapid iteration during preprocessing development.
- Establishes a linear performance ceiling — if Logistic Regression achieves nearly the same performance as Random Forest or XGBoost, the relationship between features and labels is largely linear and the simpler model may be preferred.
- Published studies using MIMIC-IV-ED for acuity classification have used logistic regression as a comparison point, enabling benchmark comparison.

**Input:** Scaled numeric features + one-hot categorical features (same pipeline as tree-based models, except scaling is beneficial for LR).

**Expected weaknesses:**
- Cannot capture non-linear vital sign interactions (e.g., the combination of low SpO₂ AND high heart rate is more severe than either alone).
- Poor calibration on minority classes without additional adjustment.

---

## 11. Random Forest and XGBoost Comparison

Both tree ensemble models are developed and compared. Neither is selected a priori.

### 11.1 Random Forest

| Property | Specification |
|---|---|
| **Library** | `sklearn.ensemble.RandomForestClassifier` |
| **Multi-class handling** | Native (inherits from base tree) |
| **Probability output** | `predict_proba` — leaf frequency voting |
| **Key hyperparameters** | `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features`, `class_weight` |
| **Class weight** | `class_weight='balanced'` as starting point |
| **Scaling required** | No (tree splits are scale-invariant) |
| **Interpretability** | Feature importance via `feature_importances_`; SHAP via `TreeExplainer` |

**Strengths for this task:**
- Robust to moderate missing data effects (after imputation).
- Handles class imbalance with `class_weight='balanced'`.
- Low hyperparameter sensitivity compared to gradient boosting.
- SHAP `TreeExplainer` is fast and exact.

**Weaknesses:**
- Probability estimates are poorly calibrated (leaf frequency averaging tends toward 0.5 in multi-class).
- Slower inference than XGBoost on large feature sets.

### 11.2 XGBoost

| Property | Specification |
|---|---|
| **Library** | `xgboost.XGBClassifier` |
| **Objective** | `multi:softprob` (outputs full probability vector) |
| **Multi-class handling** | Native |
| **Key hyperparameters** | `n_estimators`, `learning_rate`, `max_depth`, `subsample`, `colsample_bytree`, `scale_pos_weight` (per-class equivalent), `reg_alpha`, `reg_lambda` |
| **Class imbalance** | Use `sample_weight` per training instance (computed from class frequencies) |
| **Scaling required** | No |
| **Early stopping** | Enabled on validation set during hyperparameter search |
| **Interpretability** | SHAP via `TreeExplainer` |

**Strengths for this task:**
- Generally achieves better accuracy than Random Forest on tabular data with moderate size.
- Built-in regularization (`reg_alpha`, `reg_lambda`) reduces overfitting.
- Early stopping prevents overfitting to the training fold.
- Fast inference after training.

**Weaknesses:**
- More hyperparameters to tune.
- Probability outputs require calibration (Platt scaling or isotonic regression).

### 11.3 LightGBM (Optional Third Candidate)

`LightGBMClassifier` is included as an optional third candidate. It uses histogram-based gradient boosting and is generally faster to train than XGBoost on large datasets. It is included if training time becomes a constraint. Configuration parallels XGBoost.

### 11.4 Comparison Methodology

All three models are evaluated on the same validation fold using the same preprocessing pipeline. The final model is selected based on:

1. Macro-averaged F1-score on the validation set.
2. ESI-1 and ESI-2 recall (clinical safety priority).
3. Macro-averaged AUC-ROC.
4. Inference latency on a single sample (must be < 2 seconds including SHAP).
5. Calibration quality (measured by Expected Calibration Error — see Section 16).

The winning model proceeds to the held-out test set evaluation.

---

## 12. Hyperparameter Tuning

### 12.1 Strategy

**Method:** Randomized search (`sklearn.model_selection.RandomizedSearchCV`) with stratified k-fold cross-validation (k = 5) on the training set.

**Rationale for Randomized over Grid Search:** The hyperparameter space for tree ensembles is large and largely continuous. Randomized search covers the space more efficiently per compute unit than exhaustive grid search and is not substantially outperformed by Bayesian optimization at this scale.

**Number of iterations:** 50–100 random samples per model. **(Unresolved item UNR-04 — depends on available compute.)**

**Scoring metric for tuning:** Macro-averaged F1-score. This penalizes poor performance on minority classes (ESI 1, ESI 5) equally with majority classes (ESI 3).

### 12.2 Hyperparameter Spaces

**Random Forest:**

| Parameter | Search range | Type |
|---|---|---|
| `n_estimators` | 100–1000 | Integer (log-uniform) |
| `max_depth` | 5–50, None | Integer + None |
| `min_samples_leaf` | 1–20 | Integer |
| `max_features` | `sqrt`, `log2`, 0.3–0.8 | Categorical + float |
| `class_weight` | `balanced`, `balanced_subsample`, None | Categorical |

**XGBoost:**

| Parameter | Search range | Type |
|---|---|---|
| `n_estimators` | 100–1000 | Integer (log-uniform) |
| `learning_rate` | 0.005–0.3 | Float (log-uniform) |
| `max_depth` | 3–12 | Integer |
| `subsample` | 0.5–1.0 | Float (uniform) |
| `colsample_bytree` | 0.4–1.0 | Float (uniform) |
| `reg_alpha` | 0–10 | Float (log-uniform with 0) |
| `reg_lambda` | 0.5–10 | Float (log-uniform) |
| `min_child_weight` | 1–20 | Integer |

### 12.3 Reproducibility

All random searches are seeded (`random_state` parameter). Seeds are recorded in `metadata.json` for the training run. Identical seeds with the same code and data reproduce identical hyperparameter search paths.

### 12.4 Final Training

After the best hyperparameters are identified using cross-validation on the training set, the final model is re-trained on the **full training set** (not just one fold) using those hyperparameters. This model is then evaluated once on the held-out test set.

---

## 13. Class Imbalance Handling

### 13.1 Documented Class Distribution

The exact ESI distribution in MIMIC-IV-ED v2.2 is **not confirmed until EDA** is performed. Based on published research using this dataset, the approximate distribution is:

| ESI Level | Approximate share | Character |
|---|---|---|
| 1 | ~1–2% | Very rare |
| 2 | ~10–15% | Minority |
| 3 | ~40–45% | Dominant |
| 4 | ~30–35% | Large |
| 5 | ~5–10% | Small |

> These percentages are estimates from published literature. They must be confirmed from the actual dataset before choosing an imbalance strategy. **(Unresolved item UNR-05.)**

### 13.2 Why Imbalance Matters Here

A model that always predicts ESI 3 would achieve approximately 40% accuracy by default. More critically, it would have 0% recall for ESI 1 — the most dangerous class. Standard accuracy is therefore an insufficient metric and an insufficient training objective.

The imbalance also affects gradient-based models (XGBoost) differently from ensemble voting models (Random Forest). Both require specific handling.

### 13.3 Strategies to Evaluate

| Strategy | Applies to | Mechanism | Risk |
|---|---|---|---|
| **Class weights** | LR, RF, XGBoost | Weight each training sample inversely proportional to class frequency; penalizes errors on rare classes more heavily | May cause over-prediction of rare classes |
| **SMOTE (Synthetic Minority Oversampling)** | Any model | Generate synthetic minority-class samples in feature space via k-NN interpolation | Only applied to training fold; never to validation or test. Risk: synthetic samples may not reflect real clinical variation |
| **Threshold adjustment** | Post-training | Lower the decision threshold for ESI 1 and 2 predictions to increase recall at the cost of precision | May increase false positives (over-triage), which has clinical and resource implications |
| **Ordinal loss** | Custom model | Use an ordinal loss function that penalizes non-adjacent class errors more severely | Requires custom implementation; not in scikit-learn out-of-the-box |
| **Tomek Links / undersampling** | Any model | Remove borderline majority-class samples near minority-class samples | Loses information; not recommended as the primary strategy |

### 13.4 Recommended Approach

Apply class weights as the primary strategy (simplest, well-supported, no data augmentation risks). Evaluate SMOTE as a secondary experiment. The two are compared by their effect on ESI-1 and ESI-2 recall on the validation set.

**Class weight computation:**
```python
from sklearn.utils.class_weight import compute_class_weight
weights = compute_class_weight('balanced', classes=[1,2,3,4,5], y=y_train)
class_weight_dict = dict(zip([1,2,3,4,5], weights))
```

**If SMOTE is used:**
```python
# SMOTE is applied INSIDE each cross-validation training fold only
# Never on the entire dataset before splitting
from imblearn.over_sampling import SMOTE
# Applied as a step in an imblearn Pipeline, not before train/test split
```

### 13.5 Clinical Asymmetry

Class imbalance handling affects all classes equally, but the clinical cost structure is asymmetric. After training with class weights:
- Threshold calibration (Section 16) is used to further tune the ESI 1/2 decision boundary.
- The final threshold is chosen based on clinical guidance on the acceptable trade-off between under-triage recall and over-triage rate. **(Unresolved item UNR-06.)**

---

## 14. Evaluation Metrics

### 14.1 Primary Metrics

| Metric | Scope | Rationale |
|---|---|---|
| **Macro-averaged F1-score** | All 5 classes | Treats each class equally; penalizes poor performance on ESI 1 as much as ESI 3 |
| **Per-class Precision, Recall, F1** | ESI 1–5 individually | Surfaces class-specific performance; ESI 1 and 2 recall are the safety-critical metrics |
| **Macro-averaged AUC-ROC** | All 5 classes (OvR) | Measures discrimination ability independently of threshold; macro-averaging weights classes equally |

### 14.2 Secondary Metrics

| Metric | Scope | Rationale |
|---|---|---|
| **Confusion matrix** | 5×5 | Reveals which class pairs are confused; under-triage vs. over-triage patterns |
| **Adjacent-class accuracy** | All classes | Proportion of predictions that are within 1 ESI level of true label; clinically meaningful partial credit |
| **Expected Calibration Error (ECE)** | All classes | Measures whether predicted probabilities are reliable; important for clinical interpretation of confidence scores |
| **Top-2 accuracy** | All classes | Proportion of predictions where the true label is in the top 2 predicted classes |
| **Cohen's kappa** | Overall | Agreement above chance; useful for comparing against human inter-rater agreement |
| **Weighted F1-score** | All 5 classes | Alternative aggregate weighted by class frequency; useful for overall performance context |

### 14.3 Fairness Metrics

The following subgroup evaluations are run on the test set. These are not acceptance criteria for the initial release but are required documentation:

| Subgroup variable | Analysis |
|---|---|
| `gender` | Per-class recall and F1 by gender |
| `race` | Per-class recall and F1 by race (collapsed to major groups: White, Black, Hispanic, Asian, Other) |
| `arrival_mode` | Per-class recall and F1 by arrival mode (ambulance vs. walk-in) |
| `arrival_hour` | Per-class recall by time of day (overnight vs. daytime) |

**Fairness criterion:** Differences in ESI 1/2 recall greater than 10 percentage points across demographic groups must be documented and reported to clinical advisors. The model is not automatically rejected on this basis for the prototype but the disparity must be disclosed. **(Unresolved item UNR-07.)**

### 14.4 Metric Computation

All metrics are computed on the **held-out test set** (Section 8). Cross-validation metrics on the training set are used for model selection but not reported as final results.

---

## 15. Under-Triage Error Analysis

Under-triage — predicting a lower acuity (less urgent) than the clinician assigned — is the clinically higher-risk error class. A model that frequently predicts ESI 3 when the true level is ESI 1 or 2 would delay critical care if used as the sole triage basis. Because TRIAGE-X is advisory, the actual consequence depends on clinician review behavior, but the model's under-triage rate must be characterized and disclosed.

### 15.1 Under-Triage Definition

| Error type | Definition | Clinical risk |
|---|---|---|
| **Critical under-triage** | Predicted ESI ≥ 3, true ESI = 1 | Highest — model missed life-threatening presentation |
| **Major under-triage** | Predicted ESI = 3 or 4, true ESI = 2 | High — model missed emergent presentation |
| **Minor under-triage** | Predicted ESI = n+1, true ESI = n (adjacent) | Moderate — model one level below; still likely to trigger review |
| **Over-triage** | Predicted ESI < true ESI | Lower patient safety risk; resource and workflow cost |

### 15.2 Required Analysis

After training, the following must be computed on the test set:

1. **Under-triage rate by severity:**
   - Critical under-triage rate = (true ESI 1 predicted as ESI ≥ 3) / (all true ESI 1)
   - Major under-triage rate = (true ESI 2 predicted as ESI ≥ 3) / (all true ESI 2)

2. **Feature patterns in under-triage cases:**
   - For all critical and major under-triage test cases, compute mean SHAP values to identify which features are driving the miss.
   - Are vital signs in the normal range? Is the presentation text-dominant (requires chief complaint)?

3. **Clinician override analysis (after deployment):**
   - In production, track the rate at which clinicians override the model's ESI 1/2 suggestions downward vs. upward.
   - A high downward override rate suggests over-triage; a high upward override rate suggests under-triage.

### 15.3 Threshold Adjustment for High-Acuity Classes

After probability calibration (Section 16), apply lowered decision thresholds for predicting ESI 1 and 2:

```python
# Instead of argmax(proba), apply class-specific thresholds
# If P(ESI=1) > threshold_esi1 → predict ESI 1
# If P(ESI=2) > threshold_esi2 → predict ESI 2
# else → standard argmax
```

Threshold values must be determined through a clinical discussion on the acceptable under-triage rate. **(Unresolved item UNR-06.)**

**The thresholds must not be tuned on the test set.** They are tuned on the validation set and applied once to the test set.

---

## 16. Probability Calibration

### 16.1 Why Calibration Matters

Both tree ensemble models produce uncalibrated probability estimates by default:
- Random Forest leaf-frequency probabilities tend to cluster toward 0.5 in multi-class settings.
- XGBoost probabilities are better than RF but still benefit from calibration.

For the TRIAGE-X use case, the confidence scores displayed in the UI alongside the prediction must be reliable. If the model outputs `P(ESI=2) = 0.85`, a clinician should be able to interpret that as a genuinely high-confidence emergent prediction. Miscalibrated probabilities undermine this clinical utility.

### 16.2 Calibration Method

**Method:** Platt scaling (logistic regression calibration) or isotonic regression, applied via `sklearn.calibration.CalibratedClassifierCV`.

| Calibration method | Appropriate when | Risk |
|---|---|---|
| Platt scaling | Small to medium calibration sets; sigmoidal miscalibration | Assumes sigmoid shape; may not correct non-monotonic errors |
| Isotonic regression | Larger calibration sets (> 1000 samples per class); non-monotonic errors | Prone to overfitting on small calibration sets |

For MIMIC-IV-ED (~418K samples): isotonic regression is appropriate if the calibration set is sufficiently large per class. For ESI 1 (rare), Platt scaling may be more reliable. **(Unresolved item UNR-08.)**

### 16.3 Calibration Set

The calibration is fitted on the **validation set** (held out from training). The calibrated model is then evaluated on the test set.

### 16.4 Calibration Evaluation

**Expected Calibration Error (ECE):**
- Bin predictions into 10 equal-width probability bins.
- Compute |mean predicted probability - true fraction positive| per bin.
- Average weighted by bin size.

A well-calibrated model has an ECE < 0.05. **(This is a commonly cited target, not a formally validated clinical threshold.)**

**Reliability diagram:** Plot predicted probability vs. observed positive fraction per bin for each class. Visual inspection is a required output.

---

## 17. SHAP Explainability

### 17.1 Rationale

The SHAP (SHapley Additive exPlanations) framework provides a theoretically grounded decomposition of a prediction into contributions from each input feature. For TRIAGE-X, SHAP serves two purposes:

1. **Clinical transparency:** The triage nurse and clinician can see why the model predicted ESI 2 (e.g., "low SpO₂ was the dominant factor") rather than receiving an opaque number.
2. **Debugging and bias detection:** Global SHAP analysis reveals whether the model is relying on clinically sensible features or on artifacts.

### 17.2 Explainer Type

| Model | SHAP explainer | Notes |
|---|---|---|
| Random Forest | `shap.TreeExplainer` | Exact computation; fast |
| XGBoost | `shap.TreeExplainer` | Exact computation; fast |
| Logistic Regression (baseline) | `shap.LinearExplainer` | Exact for linear models |

`TreeExplainer` is preferred because it computes exact Shapley values for tree-based models rather than the approximations used by `KernelExplainer`. Computation time for a single prediction is well within the 2-second inference SLA.

### 17.3 Inference-Time SHAP Output

For each prediction, the AI service computes and returns the top N SHAP features (default N = 5, configurable):

```python
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_instance)
# shap_values shape: (n_samples, n_features, n_classes) for multi-class
# For the predicted class, extract and rank by |shap_value|
```

**Response fields per SHAP feature:**
```json
{
  "feature": "o2_saturation_pct",
  "value": 88.0,              // The actual observed value for this patient
  "shap_value": 0.42,         // Signed contribution to the predicted class log-odds
  "direction": "increases_acuity"  // Derived from sign of shap_value for the predicted class
}
```

The `direction` field is derived from the sign of the SHAP value for the predicted class:
- Positive SHAP value for ESI class `c` → "increases probability of class `c`" → "increases acuity" if c < 3.
- The exact human-readable mapping must be validated by a clinical advisor.

### 17.4 Global Analysis (Training Phase)

Required offline outputs during model evaluation:

| Output | Purpose |
|---|---|
| SHAP summary plot (beeswarm) | Feature importance ranked by mean |SHAP| across test set |
| SHAP dependence plots (top 5 features) | How each feature's value affects its SHAP contribution |
| SHAP interaction values (optional) | Identify feature pairs with strong interaction effects |
| Per-class SHAP summary | Separate analysis per ESI level (not just the predicted class) |

These outputs are stored in the experiment tracking artifact store (MLflow) and reviewed by the clinical advisor before any pilot deployment.

### 17.5 SHAP Stability

SHAP values for tree models are deterministic (no sampling). For a given model and input, the SHAP values are always identical. This is a correctness property, not a performance property — it matters because the same triage intake submitted twice must return the same explanation.

---

## 18. Model Versioning

### 18.1 Version Scheme

Models are versioned using semantic versioning: `vMAJOR.MINOR.PATCH`.

| Change | Version bump |
|---|---|
| New dataset version or new training data | MAJOR |
| New feature set, encoding changes, or retraining with same architecture | MINOR |
| Bug fix in preprocessing with no feature change | PATCH |

### 18.2 Artifact Contents

Each model version is stored as a directory:

```
ai-service/models/
└── v1.0.0/
    ├── pipeline.joblib           # Full sklearn Pipeline (preprocessor + model)
    ├── feature_list.json         # Ordered list: ["heart_rate_bpm", "resp_rate_rpm", ...]
    ├── preprocessing_stats.json  # Fitted imputation medians, encoder vocabularies
    ├── metadata.json             # See below
    ├── calibrator.joblib         # Fitted CalibratedClassifierCV wrapper (if separate)
    └── evaluation_report.json    # Test set metrics (populated after final eval)
```

**`metadata.json` schema:**
```json
{
  "model_version": "v1.0.0",
  "created_at": "2026-12-01T00:00:00Z",
  "dataset": {
    "name": "MIMIC-IV-ED",
    "version": "2.2",
    "doi": "10.13026/5ntk-km72",
    "train_period": "2011-2016",
    "test_period": "2018-2019",
    "n_train": null,
    "n_test": null
  },
  "model_type": "XGBoostClassifier",
  "hyperparameters": {},
  "feature_list": [],
  "pipeline_hash_sha256": "",
  "mlflow_run_id": "",
  "git_commit_hash": "",
  "trained_by": "",
  "clinical_reviewed": false,
  "clinical_reviewer": null,
  "approved_for_inference": false
}
```

The `approved_for_inference` flag is set to `true` only after clinical advisor review. The inference service checks this flag at startup and refuses to load a model with `approved_for_inference: false` in production mode.

### 18.3 Active Model Selection

The active model is controlled by the `ACTIVE_MODEL_VERSION` environment variable. The inference service loads `models/${ACTIVE_MODEL_VERSION}/pipeline.joblib` at startup. Switching versions requires changing the environment variable and restarting the service — no code change is needed.

### 18.4 Experiment Tracking

MLflow is used for experiment tracking:

```
mlflow
├── Experiment: "triage_acuity_v1"
│   ├── Run: "logistic_regression_baseline"
│   │   ├── params: {...}
│   │   ├── metrics: {macro_f1, per_class_recall, auc_roc, ece}
│   │   └── artifacts: pipeline.joblib, confusion_matrix.png, shap_summary.png
│   ├── Run: "random_forest_tuned"
│   └── Run: "xgboost_tuned"
```

MLflow tracking server is run as a local process during training (not containerized in v1). Run artifacts are stored locally and committed to the repository only if they do not contain patient data.

**Model artifacts that derive from patient data must not be committed to version control.** Only evaluation metrics summaries (non-patient-identifiable) are committable.

---

## 19. Reproducibility

Reproducibility ensures that the same training process produces the same model, that the model can be reloaded and serve predictions identically, and that the evaluation results reported in the model card are verifiable.

### 19.1 Random Seed Management

All sources of randomness are seeded explicitly:

| Component | Seed parameter | Location |
|---|---|---|
| Train/test split | Not applicable (temporal split is deterministic) | — |
| Cross-validation folds | `random_state=42` | `StratifiedKFold` |
| RandomizedSearchCV | `random_state=42` | `RandomizedSearchCV` |
| Random Forest | `random_state=42` | `RandomForestClassifier` |
| XGBoost | `seed=42`, `nthread=1` | `XGBClassifier` |
| SMOTE (if used) | `random_state=42` | `SMOTE` |
| NumPy global | `np.random.seed(42)` | Training script top level |

Seed `42` is used as the project-wide default. If a specific experiment requires a different seed for analysis purposes, the seed is recorded in the MLflow run parameters.

### 19.2 Environment Pinning

A `requirements.txt` or `pyproject.toml` with pinned package versions is committed to the repository. Key packages:

```
scikit-learn==1.5.x
xgboost==2.x.x
lightgbm==4.x.x
shap==0.46.x
imbalanced-learn==0.12.x
pandas==2.x.x
numpy==1.26.x
joblib==1.4.x
mlflow==2.x.x
scipy==1.13.x
```

Exact versions are pinned to `==` after confirming the training environment. Using `>=` constraints allows silent upgrades that change model behavior.

### 19.3 Dockerfile for Training Environment

A separate `Dockerfile.train` is provided for the ML training environment (distinct from the inference `Dockerfile`). It pins the Python version and installs from the pinned `requirements.txt`:

```dockerfile
FROM python:3.11.9-slim
COPY requirements-train.txt .
RUN pip install --no-cache-dir -r requirements-train.txt
```

Training runs in this container. This ensures the training environment is reproducible independently of the developer's local environment.

### 19.4 Training Script

Training is invoked via a single entry-point script:

```bash
python train.py \
  --dataset-version 2.2 \
  --model-version v1.0.0 \
  --train-period 2011-2016 \
  --test-period 2018-2019 \
  --seed 42 \
  --experiment-name triage_acuity_v1
```

This script:
1. Loads data.
2. Applies temporal split.
3. Runs the preprocessing pipeline (fit on train only).
4. Runs hyperparameter search.
5. Trains the final model on the full training set.
6. Evaluates on the validation and test sets.
7. Serializes the pipeline to `models/v1.0.0/`.
8. Logs all metrics and parameters to MLflow.
9. Writes `evaluation_report.json` to the model directory.

The script does not use Jupyter notebooks for the training execution path. Notebooks are used for EDA and analysis only.

### 19.5 Git Commit Hash

The git commit hash at training time is recorded in `metadata.json`. This links the model artifact to the exact version of the training code that produced it.

---

## 20. Model Limitations and Monitoring

### 20.1 Known Limitations at Training Time

| Limitation | Detail | Impact on deployment |
|---|---|---|
| Single-center training data | MIMIC-IV-ED is from one US academic medical center (BIDMC, 2011–2019) | Model may underperform in community EDs, rural EDs, pediatric EDs, or non-US settings |
| ESI 1 rarity | ESI 1 is ~1–2% of visits; model will have limited training signal for the most critical class | ESI 1 recall may be low; require clinician override emphasis for all critical presentations |
| Nurse inter-rater variability | ESI is nurse-assigned; some labels are inconsistent across nurses | Model learns from noisy labels; a theoretical accuracy ceiling below 100% exists |
| Pre-COVID data | Coverage through 2019 misses COVID-era ED presentation patterns | May underperform if deployed in an environment with high COVID case volume |
| No chief complaint in v1 | A primary clinical cue is absent from the v1 feature set | Model relies entirely on numeric vitals; misses presentation-specific patterns |
| English-only institution | MIMIC-IV-ED is from a US facility | Not validated for non-English-speaking patient populations or non-US triage contexts |
| De-identification artifacts | Vital signs that could not be converted from free text were removed without indicators | Some missingness in numeric fields is not random missingness but a de-identification artifact |

### 20.2 Monitoring Requirements (Post-Deployment)

After deployment, the following must be monitored to detect model degradation:

| Signal | Method | Trigger for review |
|---|---|---|
| **Clinician override rate** | Log each confirmation type (ml_accepted vs. clinician_override); compute weekly rate | Override rate > 25% sustained over 2 weeks |
| **Acuity distribution shift** | Compare weekly predicted ESI distribution against training distribution | KL divergence > threshold (set after baseline) |
| **Input feature distribution drift** | Monitor means and standard deviations of incoming vital signs against training statistics | >2 standard deviations from training mean for any feature, sustained over 1 week |
| **Missing data rate change** | Monitor proportion of null vital signs in incoming requests | >10 percentage point increase from training baseline per feature |
| **Inference latency** | P95 latency logged per request | >2 seconds P95 |
| **ESI 1/2 override rate** | Specifically track when model predicts ESI ≥ 3 but clinician assigns ESI 1 or 2 | Any instance of critical under-triage (ESI 1 predicted as ESI ≥ 3) triggers immediate manual review |

### 20.3 Model Re-Training Triggers

The model should be re-trained when:
- The clinician override rate exceeds 25% over a sustained period (indicates distribution shift or model failure).
- Input feature distribution drift is detected and confirmed (not a data pipeline error).
- A new dataset version (e.g., MIMIC-IV-ED v2.3) with additional data becomes available.
- The feature set changes (e.g., chief complaint is added in Phase 2).
- The clinical advisor identifies a systematic under-triage pattern in the error analysis.

Automated continuous retraining is out of scope for the prototype.

---

## 21. Model Acceptance Criteria

These criteria define the minimum conditions for a model to be approved for prototype deployment. They are engineering gates, not clinical safety standards. Meeting these criteria does not constitute clinical validation.

> All numeric thresholds marked **(TBD after EDA)** are placeholders. The ML Lead and Clinical Advisor must jointly set these values after completing EDA and reviewing the class distribution.

### 21.1 Functional Acceptance Criteria

| Criterion | Measurement | Target | Status |
|---|---|---|---|
| AC-ML-01 | Macro-averaged F1-score on test set | ≥ 0.60 **(TBD after EDA — this is the PROJECT_REQUIREMENTS.md placeholder; must be confirmed)** | Pending |
| AC-ML-02 | ESI 1 recall on test set | **(TBD after EDA and clinical consultation)** | Pending |
| AC-ML-03 | ESI 2 recall on test set | **(TBD after EDA and clinical consultation)** | Pending |
| AC-ML-04 | Critical under-triage rate (ESI 1 predicted as ESI ≥ 3) | **(TBD — requires clinical consultation on acceptable rate)** | Pending |
| AC-ML-05 | Model exceeds Logistic Regression baseline on macro-F1 | Positive margin | Pending |
| AC-ML-06 | Model exceeds DummyClassifier baseline on ESI 1 recall | Positive margin | Pending |
| AC-ML-07 | Expected Calibration Error (ECE) on test set | < 0.10 **(indicative; confirm with clinical advisor)** | Pending |

### 21.2 Operational Acceptance Criteria

| Criterion | Measurement | Target |
|---|---|---|
| AC-ML-08 | Inference latency for a single prediction (warm service, excluding cold start) | < 2 seconds (P95) |
| AC-ML-09 | SHAP output present in every prediction response | 100% of responses include top-5 SHAP features |
| AC-ML-10 | Disclaimer present in every prediction response | 100% of responses include the advisory disclaimer |
| AC-ML-11 | Invalid input returns HTTP 422 with structured error body | Verified by test suite |
| AC-ML-12 | Unauthorized request returns HTTP 401 or 403 | Verified by test suite |
| AC-ML-13 | Model version identifier present in every prediction response | 100% of responses |

### 21.3 Process Acceptance Criteria

| Criterion | Evidence required |
|---|---|
| AC-ML-14 | Clinical advisor has reviewed the feature inventory and confirmed clinical appropriateness | Signed review in `DATASET_SELECTION_RECORD.md` |
| AC-ML-15 | Leakage audit checklist (Section 9.4) completed and documented | Signed checklist |
| AC-ML-16 | Fairness subgroup analysis documented (Section 14.3) | Evaluation report includes subgroup metrics |
| AC-ML-17 | `metadata.json` `approved_for_inference` flag set to `true` by authorized approver | File inspection |
| AC-ML-18 | Model artifacts not committed to version control if trained on credentialed data | `.gitignore` audit |

---

## 22. Python Project Structure

```
ai-service/
├── Dockerfile                        # Production inference image
├── Dockerfile.train                  # Training environment image
├── requirements.txt                  # Inference dependencies (pinned)
├── requirements-train.txt            # Training dependencies (pinned — superset of inference)
│
├── app/                              # FastAPI inference service
│   ├── main.py                       # FastAPI app, lifespan events, middleware registration
│   ├── config.py                     # Pydantic-settings config (env vars)
│   ├── routers/
│   │   ├── predict.py                # POST /v1/predict
│   │   └── health.py                 # GET /health
│   ├── services/
│   │   ├── predictor.py              # Load pipeline, run predict_proba
│   │   └── explainer.py              # Compute SHAP values, format response
│   ├── schemas/
│   │   ├── request.py                # Pydantic TriagePredictRequest model
│   │   └── response.py               # Pydantic TriagePredictResponse model
│   └── middleware/
│       └── api_key_auth.py           # X-API-Key validation
│
├── training/                         # ML pipeline — not part of the inference image
│   ├── train.py                      # Main training entry point (CLI)
│   ├── config_train.py               # Training configuration (seeds, paths, splits)
│   ├── data/
│   │   ├── loader.py                 # Load from BigQuery / CSV; return raw DataFrame
│   │   ├── validator.py              # Schema and range validation on raw data
│   │   └── splitter.py               # Temporal + patient-level split logic
│   ├── preprocessing/
│   │   ├── pipeline.py               # Build sklearn ColumnTransformer + Pipeline
│   │   ├── pain_parser.py            # Text-to-numeric pain score parsing
│   │   ├── outlier_clipper.py        # Custom Transformer for clinical range clipping
│   │   ├── missing_indicator.py      # Custom Transformer to add _was_missing flags
│   │   └── cyclical_encoder.py       # Custom Transformer for sin/cos time encoding
│   ├── models/
│   │   ├── baseline.py               # DummyClassifier and LogisticRegression wrappers
│   │   ├── random_forest.py          # RF config, hyperparameter space, training wrapper
│   │   ├── xgboost_model.py          # XGBoost config, hyperparameter space, training wrapper
│   │   └── calibrator.py             # Platt/isotonic calibration wrapper
│   ├── evaluation/
│   │   ├── metrics.py                # Compute all metrics (F1, AUC, ECE, confusion matrix)
│   │   ├── under_triage.py           # Under-triage rate computation
│   │   ├── fairness.py               # Subgroup metric computation
│   │   ├── calibration_plot.py       # Reliability diagram generation
│   │   └── shap_analysis.py          # Global SHAP summary plots
│   ├── tuning/
│   │   └── search.py                 # RandomizedSearchCV orchestration
│   └── versioning/
│       ├── serializer.py             # Save pipeline.joblib, metadata.json, feature_list.json
│       └── mlflow_logger.py          # Log params, metrics, artifacts to MLflow
│
├── models/                           # Model artifact store (NOT committed to git if from PHI data)
│   └── v1.0.0/
│       ├── pipeline.joblib
│       ├── feature_list.json
│       ├── preprocessing_stats.json
│       ├── metadata.json
│       └── evaluation_report.json
│
├── notebooks/                        # EDA and analysis (not part of training pipeline)
│   ├── 01_eda_mimic_iv_ed.ipynb
│   ├── 02_missing_data_analysis.ipynb
│   ├── 03_class_distribution.ipynb
│   ├── 04_feature_correlation.ipynb
│   └── 05_shap_global_analysis.ipynb
│
└── tests/
    ├── unit/
    │   ├── test_pain_parser.py
    │   ├── test_outlier_clipper.py
    │   ├── test_missing_indicator.py
    │   └── test_cyclical_encoder.py
    ├── integration/
    │   ├── test_pipeline_fit_transform.py
    │   ├── test_predict_endpoint.py          # FastAPI TestClient tests
    │   └── test_pipeline_consistency.py      # Train-time vs. inference-time preprocessing match
    └── fixtures/
        ├── sample_triage_request.json        # Valid inference request
        └── sample_triage_request_invalid.json
```

### Directory Responsibilities

| Directory | Purpose | Committed to git? |
|---|---|---|
| `app/` | Inference service code | Yes |
| `training/` | ML pipeline code | Yes |
| `models/` | Serialized model artifacts | No (if derived from PHI) |
| `notebooks/` | EDA and exploration | Yes (outputs cleared) |
| `tests/` | Test suite | Yes |

---

## 23. Unresolved Items

These items must be resolved before training begins. They are not blockers for writing this specification but are blockers for executing the training pipeline.

| ID | Item | Decision needed | Owner |
|---|---|---|---|
| UNR-01 | Threshold for excluding records with extreme vital sign missingness (e.g., 5+ of 7 vitals null) | After EDA: quantify how many records this affects and whether the missing pattern correlates with acuity | ML Lead |
| UNR-02 | Whether to collapse `HELICOPTER` with `AMBULANCE` in one-hot encoding | After EDA: check prevalence and whether RF/XGBoost treat it as a distinctive signal | ML Lead |
| UNR-03 | Exact year boundary years for train/validation/test split to achieve target proportions | After data access: compute record counts by year | ML Lead |
| UNR-04 | Number of random search iterations (compute budget) | Before tuning run | ML Lead |
| UNR-05 | Actual per-class ESI distribution in MIMIC-IV-ED v2.2 | Measured in EDA notebook | ML Lead |
| UNR-06 | Clinical decision thresholds for ESI 1 and ESI 2 probability cutoffs (acceptable under-triage rate) | Clinical consultation required before final model selection | Clinical Advisor |
| UNR-07 | Acceptable demographic performance disparity threshold (> 10 pp difference in ESI 1/2 recall) | Clinical and ethics review | Clinical Advisor + Project Lead |
| UNR-08 | Calibration method choice: Platt vs. isotonic, per-class vs. multiclass | After training: evaluate ECE of each method on validation set | ML Lead |
| UNR-09 | Whether chief complaint encoding should be included in v1 (increases pipeline complexity) | Before pipeline design is finalized | ML Lead + Project Lead |
| UNR-10 | Whether the model should output a binary "high-acuity flag" (ESI 1 or 2) in addition to the 5-class prediction | Clinical consultation | Clinical Advisor |
| UNR-11 | CITI training and PhysioNet credentialing timeline — determines whether MIMIC-IV-ED or Yale-EMMLC is used for training | As early as possible | ML Lead |

---

*End of ML_ENGINEERING_SPECIFICATION.md v0.1-draft*

**Document Control**

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1-draft | 2026-12-01 | Initial authoring | First complete draft |
