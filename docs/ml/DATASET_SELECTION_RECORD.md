# TRIAGE-X — Dataset Selection Record

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Status:** Pending ML Lead and Clinical Advisor sign-off  
**Related documents:** `docs/ml/DATASET_COMPARISON.md`, `docs/ml/DATA_DICTIONARY_TEMPLATE.md`

---

## Purpose

This record formalizes the dataset selection decision for the TRIAGE-X ML triage acuity classification pipeline. It captures the recommendation, the decision rationale, known risks, and the conditions that must be met before training begins. It is intended to be a durable audit artifact that links model versions to their source data decisions.

---

## 1. Decision Summary

| Item | Decision |
|---|---|
| **Primary dataset** | MIMIC-IV-ED v2.2 |
| **Backup dataset** | Yale-EMMLC ED Triage Dataset (Hong et al., 2018) |
| **Datasets not selected** | NHAMCS ED Public-Use Data (all years); MIMIC-IV-Ext Triage Corpus (unverified) |
| **Triage scale** | Emergency Severity Index (ESI), 5-level (1–5) |
| **Target variable** | `triage.acuity` — clinician-assigned ESI level, registered nurse, at first triage contact |
| **Decision status** | **Recommended** — requires ML Lead and Clinical Advisor confirmation before access is initiated |

---

## 2. Primary Dataset: MIMIC-IV-ED v2.2

### 2.1 Dataset Identity

| Property | Value |
|---|---|
| **Full name** | MIMIC-IV Emergency Department, version 2.2 |
| **DOI / Permanent link** | https://doi.org/10.13026/5ntk-km72 |
| **Host** | PhysioNet (physionet.org) |
| **Source institution** | Beth Israel Deaconess Medical Center, Boston, MA, USA |
| **Coverage period** | 2011–2019 |
| **Total ED stays** | 425,087 |
| **Usable stays for acuity classification** | ~418,100 (after excluding null acuity rows) |
| **Citation** | Johnson A, Bulgarelli L, Pollard T, Celi LA, Mark R, Horng S. MIMIC-IV-ED (version 2.2). PhysioNet. 2023. https://doi.org/10.13026/5ntk-km72 |

### 2.2 Selection Rationale

**Criterion 1 — Genuine acuity label:** MIMIC-IV-ED contains `triage.acuity`, a real ESI 1–5 score assigned by a registered nurse at the time of triage. This is the only candidate dataset with a verified, clinician-assigned triage acuity label that is native to the data collection process, not derived from outcomes. NHAMCS lacks this. The Yale dataset has ESI but as a secondary feature in an admission-prediction study without documented per-class statistics.

**Criterion 2 — Sample size:** At ~418,100 labeled visits, the dataset is large enough to support stratified 5-class classification with sufficient samples in minority classes (ESI 1 and 5), train/validation/test splitting, and 5-fold cross-validation, without excessive class imbalance handling complexity.

**Criterion 3 — Feature quality:** The triage table provides six numeric vital sign features, a pain score, and a free-text chief complaint. All are available at triage time. No post-triage leakage variables are present in the triage or edstays tables when the target label column is excluded.

**Criterion 4 — Documentation and versioning:** The dataset has a permanent DOI, a versioned release (v2.2), official schema documentation at mimic.mit.edu, and a public code repository (MIT-LCP/mimic-code). These support reproducible research.

**Criterion 5 — Published benchmarks:** Multiple peer-reviewed studies have used MIMIC-IV-ED for acuity classification tasks, including 5-level ESI prediction on ~418,100 visits (Thiebauts, 2024), enabling comparison of TRIAGE-X results against published baselines. This facilitates external validation of model quality.

**Criterion 6 — Community and tooling:** The MIT-LCP mimic-code repository contains shared preprocessing SQL and Python scripts, reducing development time for standard preprocessing operations.

### 2.3 Access Plan

| Step | Action | Owner | Prerequisite |
|---|---|---|---|
| 1 | Each team member who will access data completes the CITI Program "Data or Specimens Only Research" course and obtains a Completion Report | ML Lead, all analysts | None |
| 2 | Each team member creates a PhysioNet account and submits a credentialing application with institutional affiliation and supervisor reference | ML Lead, all analysts | Step 1 |
| 3 | Await PhysioNet credentialing approval (estimated 1–2 weeks; may be longer per 2024 notices) | ML Lead | Step 2 |
| 4 | ML Lead signs the MIMIC-IV-ED Data Use Agreement (DUA) | ML Lead | Step 3 |
| 5 | ML Lead configures Google BigQuery access for the MIMIC-IV-ED PhysioNet project (recommended) | ML Lead | Step 4 |
| 6 | ML Lead confirms that no patient-level data, model outputs derived from patient-level data, or intermediate files will be committed to version control | Project Lead | Step 4 |
| 7 | Conduct initial EDA (exploratory data analysis) to verify class distribution, missingness rates, and feature value ranges. Document findings in `DATA_DICTIONARY_TEMPLATE.md` | ML Lead | Step 5 |

### 2.4 Data Governance Commitments

By proceeding with MIMIC-IV-ED, the team commits to:

1. **DUA compliance:** All use of MIMIC-IV-ED data is governed by the PhysioNet Credentialed Health Data License 1.5.0 and the signed DUA. The DUA terms must be read and understood by each team member with data access before they begin work.
2. **No PHI in version control:** Patient-level data, intermediate files containing patient records, and model outputs that could be traced back to individual patients must not be committed to any repository.
3. **No PHI in logs:** Application logs must reference patient IDs from the TRIAGE-X system only, never from MIMIC-IV.
4. **Team access only:** Data access is restricted to credentialed team members who have individually signed the DUA. Sharing data with non-credentialed parties is prohibited.
5. **Non-commercial use:** The DUA covers research use. Any commercial deployment of a model trained on MIMIC-IV-ED data requires separate legal review and negotiation with the data stewards.
6. **Secure storage:** Any local copy of data must be stored with appropriate access controls. Cloud storage must use the PhysioNet-approved mechanisms (BigQuery project or PhysioNet GCS).

### 2.5 Known Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Credentialing delays** | High (confirmed by PhysioNet 2024 notice) | Blocks training start | Begin backup plan (Section 3) in parallel; do not block all pipeline work on credential approval |
| **Single-center generalizability** | High (structural) | Model may underperform in other facility types | Document as a known limitation; include in prototype disclaimer; plan multi-site validation for future work |
| **Inter-rater variability in ESI assignment** | Inherent | Introduces label noise in minority classes | Cannot be eliminated; document in model card; use threshold calibration; flag disagreement cases |
| **Missing vital signs are not randomly distributed** | Likely | Imputation may systematically bias predictions for high-acuity patients | Apply indicator flags alongside imputed values; analyze missing patterns before training |
| **Chief complaint de-identification** | Confirmed | Reduces NLP utility; some complaint categories may be absent | Treat chief complaint as optional/Phase 2 feature; baseline model uses numeric features only |
| **ESI 1 class rarity** | High | Model will likely under-predict ESI 1 | Apply class weights or SMOTE in training; evaluate ESI 1 recall separately; set a clinical safety threshold |
| **Pre-2020 data** | Structural | COVID-era and post-pandemic triage patterns not represented | Document in limitations; not addressed in this release |

---

## 3. Backup Dataset: Yale-EMMLC (Hong et al., 2018)

### 3.1 Dataset Identity

| Property | Value |
|---|---|
| **Full name** | Yale Emergency Medicine ML Collaborative — ED Triage Dataset |
| **GitHub** | https://github.com/yaleemmlc/admissionprediction |
| **Paper** | Hong WS, Haimovich AD, Taylor RA. PLoS ONE 13(7):e0201016. 2018. https://doi.org/10.1371/journal.pone.0201016 |
| **Coverage** | March 2014 – July 2017; three Yale New Haven Health System EDs |
| **Total visits** | 560,486 |
| **Access** | Public, no credentials required |
| **Format** | R binary (.RData); ~1.7 GB uncompressed as CSV |

### 3.2 When to Use the Backup

The backup dataset should be initiated if:
- PhysioNet credentialing for MIMIC-IV-ED cannot be completed within the project's model development window.
- An unanticipated legal or compliance issue prevents use of MIMIC-IV-ED in this project context.

It should **not** replace MIMIC-IV-ED if credentials can be obtained in a reasonable timeframe.

### 3.3 Backup Limitations and Additional Work Required

If the Yale dataset is used, the following additional work is required compared to MIMIC-IV-ED:

1. **R-to-Python data conversion:** The `.RData` file must be converted to Parquet or CSV using `rpy2` or R directly. This step must be documented.
2. **Feature selection from 972 columns:** The dataset contains 972 variables, many of which are EHR history or post-triage variables. A leakage analysis is mandatory to identify and exclude any feature not available at inference time. This is non-trivial and requires careful mapping.
3. **Acuity distribution EDA:** Per-class ESI statistics for this dataset are not separately published. EDA must confirm that ESI labels are present, non-trivially distributed, and usable as a classification target.
4. **Baseline documentation:** Published ML benchmarks for 5-level ESI acuity classification on this dataset are sparse. Direct comparison against published results will be limited.
5. **Age restriction:** The original paper restricted to adult visits. Confirm whether the released dataset includes pediatric records and whether age filtering is needed.

---

## 4. Datasets Not Selected

### 4.1 NHAMCS Emergency Department Public-Use Data

**Reason not selected:** NHAMCS does not contain a native clinician-assigned ESI acuity label. The "immediacy" variable (`IMMEDR`) describes recommended time-to-be-seen and is not equivalent to ESI. The derived NHAMCS-ESI (Pines et al., 2020) uses post-triage resource variables as inputs to construct the label, introducing data leakage that would prevent deployment of a real-time classifier.

NHAMCS remains potentially useful for:
- Population-level analysis of ED utilization patterns.
- Disparities research on a nationally representative sample.
- Secondary validation of model outputs against national ED visit statistics.

It is explicitly not suitable as a training dataset for the TRIAGE-X acuity classification task.

### 4.2 MIMIC-IV-Ext Triage Instruction Corpus

**Reason not selected:** No official PhysioNet publication matching this exact name was confirmed as of 2026-12-01. The closest identified candidate (MIETIC, available on HuggingFace) is an NLP instruction-tuning corpus derived from MIMIC-IV-ED, designed for LLM fine-tuning rather than structured tabular classification. Its provenance, official access path, and license compliance for TRIAGE-X's use case were not confirmed at the time of this review.

If the ML Lead identifies an official dataset matching this description on PhysioNet, the comparison analysis should be updated and this record revised.

---

## 5. Triage Scale Decision

The TRIAGE-X model will use the **Emergency Severity Index (ESI), 5-level classification** as its target.

| Property | Value |
|---|---|
| **Scale** | ESI v4 (as assigned in MIMIC-IV-ED) |
| **Number of levels** | 5 |
| **Ordinal direction** | 1 = most critical, 5 = least critical |
| **Validation** | ESI is a validated, widely used triage instrument in US EDs. Its reliability and validity are documented in peer-reviewed literature. |
| **Geographic note** | ESI is predominantly used in the United States. This model should not be described as predicting "CTAS levels," "MTS levels," or any other triage system without additional validation on appropriately labeled data. |
| **Alternative if dataset changes** | If the backup dataset (Yale-EMMLC) is used, the same ESI 1–5 scale applies. If a non-ESI dataset is used in future, this record and the data dictionary must be updated. |

> **This decision supersedes the placeholder in PROJECT_REQUIREMENTS.md UD-01.** UD-01 may be marked resolved.

---

## 6. Pre-Training Checklist

The following conditions must be verified before model training begins. The ML Lead should check each item off in this document and record the verification date.

| # | Condition | Status | Date Verified | Notes |
|---|---|---|---|---|
| 1 | CITI training completed and Completion Report obtained by all data-accessing team members | ⬜ Pending | — | — |
| 2 | PhysioNet credentialing approved for all data-accessing team members | ⬜ Pending | — | — |
| 3 | MIMIC-IV-ED Data Use Agreement signed | ⬜ Pending | — | — |
| 4 | Data accessed via approved method (BigQuery or PhysioNet GCS) | ⬜ Pending | — | — |
| 5 | No patient-level data committed to any repository (verified by `.gitignore` review) | ⬜ Pending | — | — |
| 6 | Exploratory data analysis completed; actual missing rates and class distribution documented in DATA_DICTIONARY_TEMPLATE.md | ⬜ Pending | — | — |
| 7 | Feature leakage review completed; Section 3 of DATA_DICTIONARY_TEMPLATE.md confirmed with no post-triage features in training set | ⬜ Pending | — | — |
| 8 | Clinical advisor has reviewed the feature inventory and confirmed clinical appropriateness | ⬜ Pending | — | — |
| 9 | Class imbalance strategy documented (class weights, SMOTE, or other) | ⬜ Pending | — | — |
| 10 | Preprocessing pipeline design reviewed and serialization approach confirmed | ⬜ Pending | — | — |
| 11 | Experiment tracking tool configured (MLflow or equivalent) | ⬜ Pending | — | — |

---

## 7. Unresolved Questions

| ID | Question | Decision Needed By | Owner |
|---|---|---|---|
| DSR-01 | How long will PhysioNet credentialing take, given stated 2024 delays? Should backup dataset work begin in parallel immediately? | Before training sprint begins | ML Lead |
| DSR-02 | Will the model include `chiefcomplaint` as a feature in v1, or defer it to v2? Text encoding adds pipeline complexity; numeric-only baseline is simpler and still aligns with published benchmarks. | Before pipeline design is finalized | ML Lead |
| DSR-03 | Should MIMIC-IV hospital tables (labs, prior visits, medications) be joined for a richer feature set? This requires a separate MIMIC-IV DUA. | Before pipeline design is finalized | ML Lead |
| DSR-04 | What class imbalance technique will be applied for ESI 1 (very rare)? Options: class-weighted loss, SMOTE on training set only, oversampling, threshold calibration, or rejection of ESI 1 prediction in favor of a binary "is ESI 1?" flag. | Before training begins | ML Lead + Clinical Advisor |
| DSR-05 | What is the clinical risk framework for under-triage vs. over-triage, and how should it inform threshold selection and the asymmetric cost function in evaluation? | Before final model selection | Clinical Advisor |
| DSR-06 | Is the team's deployment context primarily US-based (where ESI is standard) or international? If international, the ESI label choice needs to be revisited. | Before selection is finalized | Project Lead |
| DSR-07 | Is the prototype intended to run on the same type of academic ED population as BIDMC, or a different population (community, rural, pediatric)? This affects generalizability risk assessment. | Before deployment planning | Clinical Advisor + Project Lead |

---

## 8. Approvals

This record becomes active upon signature by the roles below. Changes to the primary or backup dataset selection after approval require a new revision of this document.

| Role | Name | Date | Signature |
|---|---|---|---|
| ML Lead | _(to be assigned)_ | — | — |
| Clinical Advisor | _(to be assigned)_ | — | — |
| Project Lead | _(to be assigned)_ | — | — |
| Security/Compliance | _(to be assigned)_ | — | — |

---

## Document Control

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1-draft | 2026-12-01 | Initial authoring | First draft based on dataset comparison research |

---

*End of DATASET_SELECTION_RECORD.md v0.1-draft*
