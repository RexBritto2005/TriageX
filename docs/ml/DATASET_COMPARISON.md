# TRIAGE-X — Emergency Triage Dataset Comparison

**Document version:** 0.1-draft  
**Date:** 2026-12-01  
**Author:** Healthcare Data Science, TRIAGE-X  
**Status:** Draft — pending ML Lead and Clinical Advisor review

---

## Purpose

This document evaluates candidate datasets for training the TRIAGE-X emergency triage acuity classification model. It records factual properties of each dataset as obtained from official sources, and applies a consistent set of criteria to support an evidence-based selection decision.

> **Important:** No dataset has been downloaded, accessed, or committed to this repository. This document records publicly available metadata and official documentation only. Any restricted data accessed for training must be handled in accordance with the applicable Data Use Agreement.

---

## Evaluation Criteria

Each dataset is assessed against the following dimensions:

| Criterion | Why it matters |
|---|---|
| Official source and citation | Traceability and reproducibility |
| Dataset size (rows / visits) | Sufficient sample size for stratified evaluation |
| Access requirements | Team feasibility and compliance overhead |
| License and data-use restrictions | Legal permissibility for research use |
| Available structured features | Suitability for a structured ML pipeline |
| Triage acuity label | Whether a real, clinician-assigned acuity label exists |
| Label definition and scale | Compatibility with ESI or equivalent; not proxy labels |
| Missing data | Extent and clinical impact of missingness |
| Class distribution | Extent of imbalance; feasibility of learning rare classes |
| Suitability for structured ML | Tabular feature quality; preprocessing burden |
| Known limitations | Dataset-specific risks and biases |
| Reproducibility support | Versioning, DOI, public benchmarks, prior work |

---

## Dataset 1: MIMIC-IV-ED

### 1.1 Basic Information

| Field | Value |
|---|---|
| **Full name** | MIMIC-IV Emergency Department |
| **Version evaluated** | v2.2 (current as of 2026-12-01) |
| **Official source** | PhysioNet — [https://doi.org/10.13026/5ntk-km72](https://doi.org/10.13026/5ntk-km72) |
| **Source institution** | Beth Israel Deaconess Medical Center (BIDMC), Boston, MA, USA |
| **Coverage period** | 2011–2019 |
| **Citation** | Johnson A, Bulgarelli L, Pollard T, Celi LA, Mark R, Horng S. (2023). MIMIC-IV-ED (version 2.2). PhysioNet. https://doi.org/10.13026/5ntk-km72 |

### 1.2 Access Requirements

| Requirement | Detail |
|---|---|
| **Access level** | Credentialed (restricted) — not publicly downloadable without approval |
| **Step 1** | Create a PhysioNet account at physionet.org |
| **Step 2** | Complete CITI Program human subjects training: "Data or Specimens Only Research" course. Submit the Completion Report (not just the certificate). |
| **Step 3** | Submit credentialing application with institutional affiliation. Students and postdocs must provide supervisor contact as a reference. Review takes approximately 1–2 weeks. |
| **Step 4** | Sign the Data Use Agreement (DUA) for MIMIC-IV-ED specifically. MIMIC-IV and MIMIC-IV-ED require separate DUAs. |
| **Step 5** | Access via Google BigQuery (recommended), Google Cloud Storage, or local CSV download. |
| **Demo version** | A publicly available MIMIC-IV Clinical Database Demo exists but it is an ICU/hospital demo, not an ED-specific demo. It is not suitable as a full training corpus. |
| **Credential delay** | As of 2024, PhysioNet noted significant credentialing delays due to staffing changes. Plan for extended wait time. |

### 1.3 License and Data-Use Restrictions

- Licensed under the **PhysioNet Credentialed Health Data License 1.5.0**.
- Use is restricted to **research purposes** as described in the researcher's DUA application.
- Data must not be re-identified, shared with uncredentialed parties, or committed to public version control.
- Each team member who accesses or processes patient-level data or model outputs derived from it must independently obtain credentials and sign the DUA.
- Commercial deployment is not covered by the standard DUA; separate negotiation with the data stewards would be required.

### 1.4 Dataset Size

| Table | Rows | Notes |
|---|---|---|
| `edstays` | 425,087 | One row per ED stay (primary unit of analysis) |
| `triage` | 425,087 | One row per ED stay; contains vitals and acuity at triage |
| `vitalsign` | ~1.5M (estimated) | Periodic vital signs during the stay; multiple per stay |
| `medrecon` | ~2.1M (estimated) | Medication reconciliation records |
| `diagnosis` | ~600K (estimated) | Discharge ICD-10 diagnoses |
| `pyxis` | ~700K (estimated) | Medication dispensing records |

Effective training corpus for acuity classification: approximately **418,100 stays** after excluding those with missing acuity labels (6,987 null acuity values in v2.2).

### 1.5 Available Features

**Triage table (at time of assessment):**

| Feature | Type | Notes |
|---|---|---|
| `temperature` | Numeric | Degrees Fahrenheit; some free-text entries removed during de-identification |
| `heartrate` | Numeric | Beats per minute |
| `resprate` | Numeric | Breaths per minute |
| `o2sat` | Numeric | SpO₂ percentage |
| `sbp` | Numeric | Systolic blood pressure (mmHg) |
| `dbp` | Numeric | Diastolic blood pressure (mmHg) |
| `pain` | Text | Self-reported 0–10 pain scale; stored as free text |
| `chiefcomplaint` | Text (VARCHAR 255) | De-identified free-text chief complaint |
| `acuity` | Numeric (1–5) | **Target label** — ESI level assigned by triage nurse |

**Edstays table (demographics and disposition):**

| Feature | Type | Notes |
|---|---|---|
| `gender` | Categorical | Administrative gender (M/F) |
| `race` | Categorical | 33 unique categories; self-reported |
| `arrival_transport` | Categorical | WALK IN, AMBULANCE, HELICOPTER, UNKNOWN, OTHER |
| `intime` | Timestamp | Arrival time; proxy for time-of-day feature engineering |
| `outtime` | Timestamp | Departure time; enables LOS calculation |
| `disposition` | Categorical | HOME, ADMITTED, TRANSFER, LEFT WITHOUT BEING SEEN, etc. |

**Linkage to MIMIC-IV hospital tables** (requires separate MIMIC-IV access):
- Lab results, medication orders, imaging, prior admission history.
- Linking these significantly expands the feature space but adds complexity and requires a second DUA.

### 1.6 Triage Label — Acuity Field

| Property | Value |
|---|---|
| **Variable** | `triage.acuity` |
| **Scale** | Emergency Severity Index (ESI), 5-level |
| **Values** | 1 (most critical), 2 (emergent), 3 (urgent), 4 (less urgent), 5 (non-urgent) |
| **Assigned by** | Registered nurse at triage |
| **Nature** | Real clinician-assigned label — not derived, not synthetic |
| **Missing** | 6,987 null values in v2.2 (approximately 1.6% of stays) |

**ESI Level definitions as documented in MIMIC-IV:**
- Level 1: Unresponsive, intubated, apneic, pulseless, or requires immediate intervention (e.g., Narcan, cardioversion, trauma, stroke, STEMI).
- Level 2: High-risk, new-onset confusion, suicidal/homicidal ideation, lethargy, seizure, possible ectopic pregnancy, immunocompromised with fever, severe pain, vital sign instability.
- Level 3: Requires ≥ 2 resources (labs, EKG, X-ray, IV fluids) with stable vital signs.
- Level 4: Requires exactly 1 resource.
- Level 5: Requires no resources.

> **This is a genuine triage acuity label.** It is distinct from downstream outcomes such as hospital admission, ICU transfer, or mortality.

### 1.7 Missing Data

| Feature | Null count (v2.2) | Null % | Notes |
|---|---|---|---|
| `temperature` | 23,415 | ~5.5% | 680 of these are de-identification removals; remainder were not recorded |
| `heartrate` | 17,090 | ~4.0% | 292 de-identification removals |
| `resprate` | 20,353 | ~4.8% | 223 de-identification removals |
| `o2sat` | 20,596 | ~4.8% | 414 de-identification removals |
| `sbp` | 18,291 | ~4.3% | 238 de-identification removals |
| `dbp` | 19,091 | ~4.5% | 214 de-identification removals |
| `acuity` | 6,987 | ~1.6% | Standard exclusion in acuity classification tasks |
| `pain` | Unknown | — | Text field; some entries are non-numeric free text |
| `chiefcomplaint` | Unknown | — | Requires NLP preprocessing; not all visits have one |

**Important note on missing vital signs:** Because all numeric fields were originally free text, a null value in a numeric column in MIMIC-IV-ED indicates either that no data was recorded OR that a free-text entry could not be converted for de-identification. The two causes cannot be distinguished from the data alone.

### 1.8 Class Distribution

No official per-class percentage table is published in the MIMIC-IV-ED documentation. Based on published research using this dataset:

| ESI Level | Approximate share | Character |
|---|---|---|
| 1 | ~1–2% | Very rare; life-threatening |
| 2 | ~10–15% | Minority class |
| 3 | ~40–45% | Dominant class |
| 4 | ~30–35% | Large class |
| 5 | ~5–10% | Small class |

The distribution is markedly imbalanced. ESI 1 is very rare. Models trained without imbalance correction will likely under-represent the clinically most critical class. Research using MIMIC-IV-ED by Thiebauts (2024) operated on ~418,100 visits with 5-level ESI prediction using this dataset, confirming viability.

### 1.9 Suitability for Structured ML

**High.** The triage table is a clean, row-per-visit relational table with 11 columns, designed for direct query. All six vital sign fields are numeric. The chief complaint and pain fields require encoding. No complex temporal joins are needed if the analysis is restricted to triage-time features. The edstays table adds demographics with a single join on `stay_id`.

Joining MIMIC-IV hospital tables for lab values and prior history is straightforward in SQL but substantially increases preprocessing scope; it is recommended as a Phase 2 enhancement.

### 1.10 Known Limitations

1. **Single-center dataset.** All visits are from BIDMC, a large US academic medical center. Models trained here may not generalize to other facility types (community EDs, pediatric EDs, rural EDs).
2. **US ESI-specific labels.** ESI is predominantly used in the United States. The model is not directly transferable to systems using CTAS (Canada), MTS (UK/Australia), or the Manchester Triage System without label harmonization.
3. **De-identification artifacts.** Free-text vital signs that could not be converted cleanly were removed without an indicator flag. Standard missing-value treatment cannot distinguish true missingness from removal.
4. **Chief complaint de-identification.** The chief complaint field has been de-identified. Some entries may be altered, truncated, or removed if they contained identifying information.
5. **Temporal range.** Data runs through 2019. It does not include the COVID-19 era, which altered triage patterns significantly.
6. **Nurse-assigned acuity variability.** ESI is assigned by individual nurses. Inter-rater variability in ESI assignment is a documented phenomenon and is embedded in the labels.
7. **No triage timestamp.** The `triage` table does not contain a triage time column. Arrival time (`edstays.intime`) is the closest approximation.
8. **Preprocessing burden on chief complaint.** Using `chiefcomplaint` as a feature requires text encoding (e.g., TF-IDF, sentence embeddings, or categorical lookup) and adds complexity beyond purely numeric tabular ML.
9. **Credential access delay.** Obtaining access is a multi-step process that can take several weeks, particularly given stated delays in 2024.

### 1.11 Reproducibility Support

- Versioned dataset with a permanent DOI.
- Large community of published research using this dataset enables benchmark comparison.
- MIT-LCP provides a public [mimic-code repository](https://github.com/MIT-LCP/mimic-code) with shared SQL and Python preprocessing scripts.
- Multiple published ML papers have used this exact dataset for acuity classification, providing published macro-F1 and AUC baselines for comparison.

---

## Dataset 2: NHAMCS Emergency Department Public-Use Data

### 2.1 Basic Information

| Field | Value |
|---|---|
| **Full name** | National Hospital Ambulatory Medical Care Survey — Emergency Department Public-Use Data |
| **Official source** | CDC / NCHS — [https://www.cdc.gov/nchs/ahcd/new_ahcd.htm](https://www.cdc.gov/nchs/ahcd/new_ahcd.htm) |
| **Survey years available** | 1992–2022 (2022 is the final year; survey has ended) |
| **Coverage** | National probability sample of ED visits across US hospitals |
| **Citation** | CDC/NCHS, National Hospital Ambulatory Medical Care Survey: 2022 Emergency Department Public Use Data File and Documentation. Available at: https://www.cdc.gov/nchs/nhamcs/documentation/ |

### 2.2 Access Requirements

| Requirement | Detail |
|---|---|
| **Access level** | **Public** — no registration, credentials, or DUA required for the public-use data files |
| **Download** | Free download from CDC FTP / data portal |
| **Format** | ASCII flat file with SAS, Stata, and SPSS input files provided |
| **Restricted variables** | Some sample design variables are masked on the public-use file. Restricted files with unmasked design variables and additional geographic identifiers are available through the NCHS Research Data Center (RDC) with an approved research proposal. |
| **RDC access** | Required only for restricted variables; not needed for the standard feature set for ML. |

### 2.3 License and Data-Use Restrictions

- Published as **US federal government data** under a public domain / open government data policy.
- No proprietary license. Free to use for research, education, and analysis.
- Standard citation of NCHS is expected.
- Survey microdata must not be used in any way that could re-identify individual patients or providers.
- Restricted file (RDC version) has additional use restrictions specific to that application.

### 2.4 Dataset Size

| Year | Approximate ED visit records (unweighted) |
|---|---|
| 2022 | ~31,000 visit records (from ~319 EDs) |
| 2021 | ~29,000 visit records |
| 2019 | ~25,000–30,000 visit records |
| Combined 2016–2022 | ~180,000–200,000 unweighted records |

> **Critical distinction:** NHAMCS is a **nationally representative probability sample**, not a census of all visits. Each record carries a survey weight that extrapolates it to an estimated 130+ million ED visits nationwide per year. For ML purposes, the **unweighted record count** determines usable training samples. The weighted estimates represent population inference, not training data volume.

### 2.5 Available Features

The 2022 public-use data file contains approximately 300+ variables per visit. Key features relevant to triage acuity classification:

**Patient demographics:**
- Age, sex, race, ethnicity, insurance/payment type.

**Triage and presentation:**
- `IMMEDR` / `IMMEDIACY` — the "immediacy" variable (see Section 2.6 — this is **not** a standard ESI label).
- Chief complaint reason-for-visit (up to three coded reasons, using a proprietary NAMCS/NHAMCS reason-for-visit classification, not free text in later years).
- Arrival mode (ambulance, walk-in, etc.).
- Triage-level (varies by year; see critical note below).

**Vital signs:**
- Pulse, temperature, respiratory rate, blood pressure, oxygen saturation — but **not consistently captured** across all visits; recording was optional in earlier years and varies by site.

**Disposition and outcomes:**
- Disposition (admitted, discharged, transferred, left without being seen, etc.).
- Admission type.
- Length of stay.

**Resources used:**
- Diagnostic services ordered (labs, imaging, EKG).
- Procedures performed.
- Medications given.
- These are **outcomes of the visit**, not features available at triage time.

### 2.6 Triage Label — Critical Analysis

This is the most important distinction in evaluating NHAMCS for acuity classification.

#### The "Immediacy" / IMMEDR Variable

NHAMCS has collected a triage-related variable under various names (`URGENT`, `IMMED`, `IMMEDR`) throughout its history. The definition and categories have changed across survey years:

| Era | Variable | Categories |
|---|---|---|
| ≤2005 | `URGENT` | Immediate, urgent, semi-urgent, non-urgent (4 levels) |
| 2005–2011 | `IMMED` | Immediate, emergent, urgent, semi-urgent, non-urgent (5 levels) |
| 2012–present | `IMMEDR` | Immediate (<1 min), Emergent (1–14 min), Urgent (15–60 min), Semi-urgent (1–2 hr), Non-urgent (>2 hr) |

**The IMMEDR variable is defined by the recommended time-to-be-seen, not by a clinician-assigned acuity score such as ESI.** It was recorded in NHAMCS by abstractors reviewing medical records, not assigned at triage by a nurse using a validated instrument.

This distinction has direct ML implications:
- ESI is an **input to care decisions** (a clinician assesses and assigns a level).
- `IMMEDR` is a **retrospective time-based abstraction**, not the same construct.
- Research has shown that the `IMMEDR` variable has a different distributional pattern than ESI-based acuity scores derived from NHAMCS records. The two are related but are not equivalent labels.

#### NHAMCS-ESI (Derived Label)

Pines et al. (2020) published *"A Method for Grouping Emergency Department Visits by Severity and Complexity"* (Academic Emergency Medicine) which derives a 5-level ESI-analogous classification from NHAMCS data items (vitals, resources used, chief complaint). Their derived NHAMCS-ESI is:
- **Algorithmically constructed**, not clinician-assigned.
- Requires the resource-use variables, which are **observed outcomes** (what happened), not inputs available at triage.
- Cannot be reproduced at inference time, because a real triage system does not yet know which labs or procedures the patient will receive.

> **Conclusion for TRIAGE-X:** Neither the IMMEDR variable nor the derived NHAMCS-ESI is a suitable primary target label for a real-time triage acuity classifier. Using IMMEDR as a label trains a model to predict recommended wait time, not acuity. Using derived NHAMCS-ESI introduces data leakage because it uses post-triage resource information as inputs to construct the label.

### 2.7 Missing Data

The public-use files have moderate to high missingness for vital signs:
- Vital sign recording was not mandatory across all surveyed EDs, particularly in earlier years.
- Missing data rates for individual vital signs in specific years have been reported as 20–60% for some measurements.
- Missingness is not random — higher-acuity visits are more likely to have vital signs recorded.
- Year-to-year variable definitions change, complicating multi-year pooling.

### 2.8 Class Distribution

If IMMEDR is used (acknowledging its limitations):
- Distribution is different from ESI; visits are clustered in the mid-range categories.
- Level 1 (Immediate) is very rare (~1–3% depending on year).
- Distribution varies significantly across survey years.

If NHAMCS-ESI (derived) is used:
- Published results show approximately 42.5% of visits classified as level 3.
- Heavily concentrated in levels 2–3.

### 2.9 Suitability for Structured ML

**Moderate to low for primary acuity classification.**

- Survey design weights mean standard ML cross-validation must account for the sampling structure, or be explicitly restricted to unweighted record-level analysis with the accompanying external validity limitation.
- Variable definitions change across years, complicating multi-year pooling.
- The lack of a genuine clinician-assigned acuity label is the fundamental disqualifier for the primary task.
- The dataset is well-suited for population-level analyses of ED utilization, disparities research, or predicting admission, but not for learning to replicate the triage acuity assignment decision.

### 2.10 Known Limitations

1. **No genuine ESI label.** The primary classification target for TRIAGE-X does not exist natively in this dataset.
2. **Small unweighted sample per year.** ~25,000–31,000 records per year is a fraction of MIMIC-IV-ED's corpus. Even combined across years, preprocessing challenges may outweigh the size benefit.
3. **Survey weight complexity.** Proper statistical use requires weighted analysis. Standard ML splits do not respect the survey design; ignoring weights introduces representativeness bias.
4. **Vital sign missingness.** High and non-random missingness in the key triage features.
5. **Survey ended in 2022.** No future updates will be available.
6. **Multi-year inconsistency.** Variable definitions, response categories, and form designs changed between survey years. Pooling across years requires careful harmonization.
7. **No chief complaint free text.** Reason for visit uses a proprietary coded classification, not raw clinical text.
8. **No temporal sequence within visit.** The file is a single-record-per-visit snapshot; it does not contain the kind of time-series vital signs available in MIMIC-IV-ED.

### 2.11 Reproducibility Support

- Public data with stable FTP download links.
- SAS/Stata/SPSS input programs provided by CDC.
- Survey methodology documentation is comprehensive.
- ML benchmark comparisons using NHAMCS for acuity classification are sparse, reducing the ability to compare results against published baselines.

---

## Dataset 3: MIMIC-IV-Ext Triage Instruction Corpus

### 3.1 Identification and Findings

After systematic searching of PhysioNet, arXiv, PubMed, and GitHub (conducted 2026-12-01), **no dataset matching the exact name "MIMIC-IV-Ext Triage Instruction Corpus" was found as an official PhysioNet publication.**

The following related entities were identified and are documented separately:

#### 3.1a MIMIC-IV-Ext Family

"MIMIC-IV-Ext" is not a single dataset — it is a naming convention applied by various research groups to extensions of MIMIC-IV for specific tasks. Known instances include:
- **MIMIC-IV-Ext DiReCT** — clinical notes annotated for diagnosis reasoning.
- **MIMIC-IV-Ext DischargeBench** — discharge educator evaluation dataset (arXiv 2609.20827).
- **MIMIC-IV-Ext Clinical Decision-Making** — 1,680 abdominal diagnosis admissions.

None of these are ED triage acuity datasets.

#### 3.1b MIETIC (MIMIC-IV ED Triage Instruction Corpus)

A dataset with the HuggingFace identifier `jackf7499/MIETIC` was found, described as "a large collection of real-world emergency department triage notes" formatted as instruction-tuning data for LLMs. A UC Berkeley capstone project (2025) also referenced "the MIETIC dataset from PhysioNet."

| Property | Finding |
|---|---|
| **Nature** | Instruction-tuning corpus for LLM fine-tuning on ESI-level reasoning |
| **Source material** | Derived from MIMIC-IV-ED (credentialed) |
| **Format** | Prompt–response instruction pairs, not raw tabular records |
| **Triage label** | ESI Level 2 identification is the documented focus |
| **Official PhysioNet page** | Not confirmed as an official PhysioNet publication at time of review |
| **Structured ML suitability** | Low — this is an NLP/LLM fine-tuning corpus, not a tabular classification dataset |
| **Access** | HuggingFace (unverified licensing and provenance at time of review) |

> **Assessment:** If this corpus exists and derives from MIMIC-IV-ED, it is a secondary derivative and its use would still require MIMIC-IV-ED credentialed access. It is designed for LLM instruction tuning, not structured tabular ML. It is **not suitable** as the primary dataset for TRIAGE-X's structured ML pipeline. It may be relevant as supplementary material for a future NLP-enhanced feature stage.

#### 3.1c Recommendation

Given the inability to confirm an official "MIMIC-IV-Ext Triage Instruction Corpus" publication on PhysioNet, this item should be treated as **unverified** and excluded from primary dataset consideration. The ML Lead should:

1. Search PhysioNet directly for any dataset containing "triage" and "instruction" in its title or description.
2. Verify provenance of any HuggingFace-hosted derivative before use.
3. Confirm that any derivative dataset's use is consistent with the MIMIC-IV DUA under which the source data was accessed.

---

## Dataset 4: Yale-EMMLC ED Triage Dataset (Hong et al., 2018)

### 4.1 Basic Information

| Field | Value |
|---|---|
| **Full name** | Yale Emergency Medicine Machine Learning Collaborative — ED Admission Prediction Dataset |
| **Official source** | GitHub: [yaleemmlc/admissionprediction](https://github.com/yaleemmlc/admissionprediction) |
| **Associated paper** | Hong WS, Haimovich AD, Taylor RA. "Predicting hospital admission at emergency department triage using machine learning." PLoS ONE 13(7): e0201016. https://doi.org/10.1371/journal.pone.0201016 |
| **Coverage** | March 2014 – July 2017; three Yale New Haven Health System EDs (1 academic, 2 community) |

### 4.2 Access Requirements

- **Publicly accessible** via GitHub without credentials.
- File: `Results/5v_cleandf.RData` — an R dataframe (~1.7 GB uncompressed as CSV).
- No formal DUA; available for research use. Proper citation of the associated paper is expected.

### 4.3 Dataset Size

- **560,486 ED visits**, 972 variables per visit.

### 4.4 Available Features

The 972 variables include:
- Triage vitals (heart rate, temperature, blood pressure, respiratory rate, SpO₂).
- Chief complaint categories.
- ESI level assigned at triage.
- Patient history variables derived from EHR (prior diagnoses, medications, prior ED visits).
- Demographics (age, sex).
- Arrival time and mode.

### 4.5 Triage Label

| Property | Value |
|---|---|
| **Variable** | ESI level (1–5) |
| **Nature** | Clinician-assigned at triage |
| **Primary paper task** | Hospital admission prediction (binary), **not** acuity classification |

> **Critical note:** The primary task in Hong et al. is **binary hospital admission prediction** (admitted vs. discharged), not 5-level ESI acuity classification. ESI is used as a feature, not purely as the target label in the original paper.

The ESI label is present in the data and could be used as a classification target. However:
- The distribution, missing data rate, and label quality for ESI specifically in this dataset are not separately documented in the paper.
- The dataset is an R binary format; loading it outside R requires format conversion.
- No separate preprocessing documentation for the ESI acuity task exists.

### 4.6 Missing Data

Not explicitly documented per-variable for the full 972-column file. The paper reports no exclusions on vital sign completeness but does restrict to adult visits.

### 4.7 Suitability for Structured ML

**Moderate.** The dataset is large and contains real ESI labels with clinical features. However:
- It was designed and documented for admission prediction, not acuity classification.
- Using it for acuity classification would be an application the original authors did not validate, requiring independent preprocessing and evaluation design.
- The 972-variable width suggests many derived or administrative variables that are not available at triage time and must be excluded to avoid data leakage in real-time inference.
- R binary format requires conversion.

### 4.8 Known Limitations

1. Single health system (Yale New Haven), limiting generalizability.
2. Primary task is admission prediction; ESI acuity classification is secondary.
3. Many variables are post-triage or EHR history variables. Care needed to avoid leakage.
4. No associated versioning or DOI for the dataset itself.
5. Data runs through 2017; older than MIMIC-IV-ED.

---

## Comparative Summary

| Criterion | MIMIC-IV-ED | NHAMCS | MIMIC-IV-Ext Triage Corpus | Yale-EMMLC |
|---|:---:|:---:|:---:|:---:|
| **Official source** | PhysioNet (DOI) | CDC/NCHS | Unverified | GitHub / PLoS ONE |
| **Dataset size** | ~418K stays | ~30K/year | NLP corpus | ~560K visits |
| **Access** | Credentialed DUA | Public, free | Unverified | Public, free |
| **Genuine acuity label (ESI 1–5)** | ✓ ESI, nurse-assigned | ✗ Immediacy / derived only | Partial (ESI 2 focus) | ✓ ESI present |
| **Label is triage acuity (not outcome)** | ✓ | ✗ | Partial | ✓ (but primary task was admission) |
| **Structured tabular features** | ✓ Strong | ✓ Moderate | ✗ NLP format | ✓ Strong (972 cols) |
| **Vital signs at triage** | ✓ 6 vars, low missingness | Partial, high missingness | N/A | ✓ |
| **Chief complaint** | ✓ Free text (de-id'd) | Coded classification | ✓ | ✓ |
| **Missing data burden** | Low–Moderate | High | N/A | Undocumented |
| **Class imbalance** | Moderate (ESI 1 rare) | High / undefined | N/A | Undocumented for acuity |
| **Single-center** | ✓ (BIDMC only) | ✗ (national sample) | ✓ (derived from BIDMC) | ✓ (Yale NH only) |
| **Published benchmarks** | Many | Sparse | None | Moderate |
| **Versioned / DOI** | ✓ | ✓ | ✗ | ✗ |
| **Suitable for structured ML** | ✓ High | ✗ Low (label issue) | ✗ Not applicable | ✓ Moderate |
| **Recommended for TRIAGE-X** | **PRIMARY** | No (label mismatch) | No (unverified) | **BACKUP** |

---

## Dataset Recommendation

### Primary: MIMIC-IV-ED v2.2

MIMIC-IV-ED is the recommended primary dataset. It contains the only verified, clinician-assigned, 5-level ESI acuity label among the candidates, in a large, versioned, well-documented corpus with an active research community and published baselines. The structured triage table is immediately suitable for tabular ML. Credentialed access, while requiring effort, is a standard requirement for responsible health data research.

### Backup: Yale-EMMLC (Hong et al., 2018)

The Yale dataset provides a publicly accessible alternative with a genuine ESI label. Its limitations (single system, older data, R format, 972-column width requiring leakage-aware feature selection, and undocumented acuity distribution) make it secondary to MIMIC-IV-ED, but it is usable if credentialed access is significantly delayed.

### Not recommended: NHAMCS

NHAMCS does not contain a native clinician-assigned ESI acuity label. Its "immediacy" variable is not equivalent to ESI, and the derived NHAMCS-ESI uses post-triage resource information, making it unsuitable as a training label for a real-time classifier. It may be useful for disparity analysis or population-level secondary analysis after model development.

### Not recommended at this stage: MIMIC-IV-Ext Triage Corpus

Provenance and official access path are unverified. If confirmed as a derivative of MIMIC-IV-ED, it would be subject to the same DUA and appropriate only for NLP/LLM work, not structured tabular classification.

---

## Unresolved Questions for Dataset Selection

| ID | Question | Impact |
|---|---|---|
| DQ-01 | Can the team complete CITI training and PhysioNet credentialing within the project timeline, given documented delays? | Determines whether MIMIC-IV-ED is accessible before model training begins. |
| DQ-02 | Will MIMIC-IV-ED's single-center, US academic, pre-2020 data introduce biases that limit the prototype's generalizability to the target deployment context? | Requires clinical advisor review. |
| DQ-03 | Should the MIMIC-IV hospital tables be joined to add lab results and prior visit history as features? | Adds feature richness but substantially increases preprocessing scope and requires a second DUA. |
| DQ-04 | Does the Yale dataset's absence of per-acuity-class statistics prevent reliable class imbalance analysis before access? | Need to perform EDA on the dataset to confirm suitability. |
| DQ-05 | Is there an ED triage dataset from a non-US healthcare system (CTAS, MTS) that the team may have direct access to through a clinical partner? | Could provide a more geographically appropriate dataset if the system is intended for non-US deployment. |
| DQ-06 | Is the MIMIC-IV-ED `chiefcomplaint` field included as a feature in the initial model, and if so, what encoding strategy is used? | Affects preprocessing pipeline design and model complexity. |

---

*End of DATASET_COMPARISON.md v0.1-draft*

**Sources:**
- Johnson A et al. MIMIC-IV-ED v2.2. PhysioNet. 2023. https://doi.org/10.13026/5ntk-km72
- mimic.mit.edu/docs/iv/modules/ed/triage.html (accessed 2026-12-01)
- mimic.mit.edu/docs/iv/modules/ed/edstays.html (accessed 2026-12-01)
- mimic.mit.edu/docs/faq/how-to-get-access.html (accessed 2026-12-01)
- CDC/NCHS. NHAMCS Documentation 2022. https://ftp.cdc.gov/Pub/Health_Statistics/NCHS/Dataset_Documentation/NHAMCS/doc22-ed-508.pdf
- CDC/NCHS. NHAMCS Survey Ended 2022. https://origin.cdc.gov/nchs/nhamcs/about/index.html (accessed 2026-12-01)
- Pines JM et al. "A Method for Grouping Emergency Department Visits by Severity and Complexity." Academic Emergency Medicine. 2020. PMID: 32970568
- Hong WS, Haimovich AD, Taylor RA. PLoS ONE 13(7):e0201016. 2018. https://doi.org/10.1371/journal.pone.0201016
- casrai.org/guides/physionet-credentialed-access-restricted-data (accessed 2026-12-01)
- physionet.org/news/2024/ (access delay notice, accessed 2026-12-01)
