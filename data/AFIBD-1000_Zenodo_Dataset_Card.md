# Scimetra African Synthetic IBD Dataset (AFIBD-1000)

**Version 1.0** · [Simon Maepa](https://orcid.org/0009-0000-4519-5495) · Scimetra Research Labs · 26 December 2026

AFIBD-1000 contains 1,000 simulated adult cases of inflammatory bowel disease (IBD). Each row represents one fictional case at diagnosis. The simulation uses summary statistics from published African studies and assumptions documented in the codebook. The generator takes no individual patient records or previously generated synthetic datasets as inputs.

## Files and structure

- `Scimetra_African_Synthetic_IBD_1000.csv` contains 37 analytical variables and a synthetic row identifier. The variables cover demographics, presentation, comorbidities, laboratory results, diagnostic procedures and disease phenotype.
- `Scimetra_African_IBD_Codebook.csv` defines all 38 columns in file order. Each entry specifies the variable type, units where relevant, permissible values, missingness and evidence sources. The source codes correspond to the references below.

Both files use UTF-8 encoding, commas as delimiters and a header row.

## Composition

The simulation assigns 200 cases to each of five profiles. The field `calibration_country` identifies the literature used to inform a scenario. It carries no information about a person's nationality, residence or treatment site. The design excludes unclassified IBD (IBDU).

| Calibration profile | Crohn’s disease | Ulcerative colitis | Total |
|---|---:|---:|---:|
| Egypt | 77 | 123 | 200 |
| Ethiopia | 157 | 43 | 200 |
| Morocco | 128 | 72 | 200 |
| Nigeria | 73 | 127 | 200 |
| South Africa | 89 | 111 | 200 |
| **All profiles** | **524** | **476** | **1,000** |

Simulated ages at diagnosis range from 18 to 80 years in this release. The generator permits ages up to 85. The counts reflect the simulation design and cannot establish incidence or prevalence.

## Interpreting the fields

- A blank laboratory value denotes a simulated unavailable test. Faecal calprotectin is present in 300 of 1,000 cases.
- `Not applicable` indicates a structural exclusion, such as a Crohn’s disease phenotype field in an ulcerative colitis case.
- `Unknown` indicates an applicable category that could not be classified.
- `DESIGN` in the codebook identifies a simulation choice. Some variables combine published estimates and modelling assumptions.

## Suggested analyses

Use the data for teaching, testing software, comparing missing-data methods or exploring how performance changes across simulated case mixes.

For subtype classification, use `ibd_subtype` as the target. Exclude `synthetic_patient_id`, `crohn_location`, `crohn_behaviour`, `crohn_perianal_disease`, `uc_extent` and `uc_endoscopic_severity` from predictors. The disease-specific fields reveal the target through their applicability. For a presentation-only model, also exclude the calibration profile and any tests or diagnostic information unavailable at the intended prediction time. All rows describe IBD, so these data cannot evaluate screening for IBD versus other conditions.

## Quality checks and limits

The CSV contains 1,000 distinct identifiers and 1,000 distinct rows after excluding the identifier. All 38 fields match the codebook. Checks covered categorical values, subtype-specific fields, endoscopy-dependent results and extraintestinal manifestations. These checks establish internal consistency only. Independent clinical validation has not been performed.

The underlying studies differ in referral setting, period and disease stage. Most symptom and laboratory targets come from the Egyptian study EG22 and were applied across profiles. The simulation imposes associations between variables, age constraints and patterns of missingness. These relationships may differ from those in clinical practice. Laboratory units were inferred from published numerical scales, with total protein and albumin expressed in g/L. Both Moroccan sources are conference abstracts.

This release cannot support clinical decisions, estimates of disease burden or claims of model performance in real populations.

## Sources used in the codebook

- **EG22** — Elbadry et al. (2022). Egyptian nationwide multicentre study, Tables 1–3 and phenotype results. https://doi.org/10.3389/fmed.2022.867293
- **EG26** — Ahmed et al. (2026). Egyptian specialist-centre registry, subtype counts. https://doi.org/10.3390/jcm15239305
- **NET25** — Hodges et al. (2025). Sub-Saharan African IBD network, Tables 1–2. https://doi.org/10.1093/ecco-jcc/jjae126
- **NG25** — Musa et al. (2025). Nigerian multicentre cross-sectional study, Tables 1–4. https://doi.org/10.14218/JTG.2025.00011
- **ET25** — Desalegn et al. (2025). Addis Ababa hospital cohort, Tables 2–3. https://doi.org/10.3389/fgstr.2025.1569933
- **MA26** — Naciri et al. (2026). Moroccan IBD phenotypes, ECCO abstract P1253. https://doi.org/10.1093/ecco-jcc/jjaf231.1434
- **MA26B** — Sabbah et al. (2026). Rabat cohort, ECCO abstract P1199. https://doi.org/10.1093/ecco-jcc/jjaf231.1380
- **ZA12** — Deetlefs et al. (2012). South African IBD cohort and tuberculosis, Table 1. https://doi.org/10.7196/samj.5609
- **ZA21** — Chonco et al. (2021). Fourteen-year audit of IBD at a tertiary colorectal unit in Durban. https://doi.org/10.17159/2078-5151/2021/v59n4a3190

## Citation and reuse

Maepa, S. (2026). *Scimetra African Synthetic IBD Dataset (AFIBD-1000)* (Version 1.0) [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25656007](https://doi.org/10.5281/zenodo.25656007)

The dataset, codebook and dataset card are available under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). When reusing the files, credit the creator, link to the licence and indicate any changes. The generation software is outside this release.
