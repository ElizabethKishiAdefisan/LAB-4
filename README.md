# Lab 4: cBioPortal LUAD feature table

This project builds a patient-level feature table from the TCGA LUAD PanCancer
Atlas cBioPortal data. It combines patient and sample clinical attributes with
per-patient counts of non-silent mutations in five genes.

## Files

- `luad_tcga_pan_can_atlas_2018.tar.gz`: source study archive.
- `luad_tcga_pan_can_atlas_2018/`: extracted study data.
- `cohort.db`: SQLite database generated from the patient, sample, and mutation
  files.
- `Lab4.ipynb`: SQL queries, feature-table construction, and validation.
- `feature_table.csv`: exported wide patient-level feature table.

## Rebuild and run

Requirements: Python 3 and `pandas`. SQLite support is included with Python.

The database generator is in the `applied-computing-HDS` repository at
`data/raw/lab4-cbioportal-luad/generate_data.py`. After extracting the archive
if needed, run the generator with paths to the extracted folder and desired
database output:

```bash
python /path/to/applied-computing-HDS/data/raw/lab4-cbioportal-luad/generate_data.py \
  "/path/to/luad_tcga_pan_can_atlas_2018" \
  "/path/to/LAB 4/cohort.db"
```

Open `Lab4.ipynb` with the working directory set to the folder containing
`cohort.db`, then run the feature-table code cell. It uses SQL for the
patient/sample/mutation joins and pandas to pivot the gene counts into columns.
The cell writes `feature_table.csv` in the working directory.

## Feature table and validation

The resulting table has **566 rows and 11 columns**: `patient_id`, five
clinical/sample fields, and five gene mutation-count fields. The SQL result has
one row per patient/gene (566 × 5 = **2,830 rows**) before pandas pivots the
genes wide. The separate tissue-source-site/stage query returns **142 observed
groups**.

The feature-table code checks patient counts before the joins, after the SQL
joins, and after pivoting. All are **566** for this dataset. Every patient has
exactly one sample in the current data. The SQL uses a left join so a patient
would remain in the result if a sample were absent.

### Missing data

- Missing patient sex, age, or stage stays missing (`NULL` in SQLite and NA/NaN
  in pandas); no imputation or row dropping is performed. In this dataset,
  missing counts are: sex **52**, age at diagnosis **71**, and stage **54**.
- Tissue source site and nonsynonymous TMB have no missing values among the
  566 current samples. A missing sample would leave these sample-derived
  fields missing because of the left join.
- A gene mutation count of **0** means the patient has a sample, but no
  non-silent mutation record for that gene. It is not treated as missing. If
  there were no sample for a patient, the gene count would remain missing
  (`NULL`/NA), rather than being changed to zero. The current cohort has no
  patients without samples.
- For the current cohort, zero counts are: TP53 **279**, KRAS **398**, EGFR
  **497**, STK11 **492**, and KEAP1 **464**. Non-silent mutation records are
  counted; `Silent` records are excluded.

## Data dictionary

`patient_id` identifies the patient and is retained as a column in the CSV.
The `*_mutation_count` fields count mutation records, not distinct variant
positions.

| Column name | Meaning | Units | Source table |
|---|---|---|---|
| `patient_id` | Patient identifier (primary key) | Identifier | `patients.patient_id` |
| `sex` | Recorded patient sex, normalized to lowercase | Category | `patients.sex` |
| `age_at_diagnosis` | Age at initial diagnosis | Years as recorded; source metadata does not explicitly state units | `patients.age_at_diagnosis` |
| `stage` | AJCC pathologic tumor stage, with the `STAGE ` prefix removed | Category | `patients.stage` |
| `tissue_source_site` | Source site associated with the tumor sample | Category | `samples.tissue_source_site` |
| `tmb_nonsynonymous` | Source-reported nonsynonymous tumor mutation burden | Source unit not specified in supplied metadata | `samples.tmb_nonsynonymous` |
| `TP53_mutation_count` | Non-silent TP53 mutation records for the patient | Count of records | `mutations`, linked through `samples` |
| `KRAS_mutation_count` | Non-silent KRAS mutation records for the patient | Count of records | `mutations`, linked through `samples` |
| `EGFR_mutation_count` | Non-silent EGFR mutation records for the patient | Count of records | `mutations`, linked through `samples` |
| `STK11_mutation_count` | Non-silent STK11 mutation records for the patient | Count of records | `mutations`, linked through `samples` |
| `KEAP1_mutation_count` | Non-silent KEAP1 mutation records for the patient | Count of records | `mutations`, linked through `samples` |
# LAB-4
