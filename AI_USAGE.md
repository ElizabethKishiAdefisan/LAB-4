# AI usage

The following user prompts were used during this Lab 4 work. They are listed
verbatim, including the repeated SQL-query request.

1. > Unpack it (`tar -xzf luad_tcga_pan_can_atlas_2018.tar.gz`) and find these three files: `data_clinical_patient.txt`,
   > `data_clinical_sample.txt`, and `data_mutations.txt`

2. > Rebuild the database (needs `pandas`):
   >
   > ```
   > python data/raw/lab4-cbioportal-luad/generate_data.py PATH_TO_FOLDER cohort.db
   > ```

3. > **Write SQL queries** to:
   >
   > - For each patient and each of these five genes (`TP53`, `KRAS`, `EGFR`,
   >   `STK11`, `KEAP1`), count the protein-altering mutations (exclude
   >   `Silent`).
   > - Count patients per tissue source site per tumor stage.
   >
   > For each query, record the row count you expected and the row count you
   > got (Week 8, habit 1). If they differ, explain why

4. > **Write SQL queries** to:
   >
   > - For each patient and each of these five genes (`TP53`, `KRAS`, `EGFR`,
   >   `STK11`, `KEAP1`), count the protein-altering mutations (exclude
   >   `Silent`).
   > - Count patients per tissue source site per tumor stage.
   >
   > For each query, record the row count you expected and the row count you
   > got (Week 8, habit 1). If they differ, explain why.

5. > **Build a feature table**: one row per patient (566 rows), with columns
   > for sex, age at diagnosis, stage, tissue source site, tumor mutation
   > burden, and one column per gene from Task 2 (its protein-altering
   > mutation count). Do this by combining SQL (for the querying/joining)
   > with Python or R scripting (for reshaping into wide format), not pure
   > SQL pivoting.

6. > create a README.md for this and add the prompts to an AI_USAGE.md file

7. > - **Handle missing data explicitly**: some patients lack sex, age, or
   >   stage, and most patients have no mutation in any given gene. Document
   >   how you handled each kind of gap (e.g., left join and keep the NA, not
   >   silently dropping patients). Show the patient count before and after
   >   your joins so a reader can see no one was lost by accident. A gene
   >   count of zero and a missing value mean different things; say which one
   >   you used and why.
   >
   > - **Metadata:** produce a small data dictionary (column name, meaning,
   >   units, source table) for your final feature table.
