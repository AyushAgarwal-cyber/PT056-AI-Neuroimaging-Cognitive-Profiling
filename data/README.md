# PT056 Data Directory

**Project ID:** PT056

This directory contains data documentation and templates for the project. It is not intended to store restricted participant-level research data.

## What belongs here

| File or location | Purpose |
|---|---|
| `variable_mapping_template.csv` | Blank template for mapping dataset columns to codebook definitions and analysis roles. |
| `raw/` (local only) | Original datasets obtained through the relevant data-access process. Do not upload to this public repository. |
| `processed/` (local only) | Cleaned or transformed participant-level tables used during analysis. Keep local and access-controlled unless publication is explicitly authorised. |

Folders marked local only are suggested local-workspace organisation, not folders that should be committed to GitHub.

## Variable mapping template

Use `variable_mapping_template.csv` to document each variable before including it in an analysis. Its columns are:

| Column | What to record |
|---|---|
| `dataset_column` | Exact column name in the dataset. |
| `codebook_name` | Corresponding variable name in the codebook. |
| `definition` | Definition copied or accurately paraphrased from the codebook. |
| `data_type` | Type such as integer, float, string, date, or categorical. |
| `units_or_coding` | Units, category labels, valid range, or coding scheme. |
| `analysis_role` | Intended role, such as cognitive feature, demographic variable, identifier, or exclusion field. |
| `missing_value_coding` | Documented missing-value codes or conventions. |
| `included_in_analysis` | Whether the variable is included in a particular analysis; specify the analysis in `notes` if needed. |
| `notes` | Transformation details, caveats, source page, or unresolved questions. |

Do not guess variable meanings or missing-value codes. Check the dataset's official codebook and record uncertainty in `notes`.

## Data access and privacy

- Obtain datasets only through the relevant provider's authorised access procedure and comply with its data-use agreement.
- Keep participant-level files, identifiers (including participant IDs), linkage keys, and restricted source exports out of this repository.
- Do not upload raw data, cleaned participant-level data, screenshots containing participant records, credentials, access tokens, or private download links.
- Store local research data in an access-controlled location and follow institutional and provider retention requirements.
- Before publishing aggregate tables or figures, confirm that sharing is permitted and that small-cell or other disclosure risks have been considered.
- The public notebook may refer to local input files. Place authorised files in the expected local paths; do not commit those files.

## Reproducible local organisation

A suggested local-only structure is:

```text
data/
├── raw/          # authorised original data; never commit
├── processed/    # participant-level intermediate data; never commit
└── variable_mapping_template.csv
```

Keep the repository's `.gitignore` rules in place and check `git status` before every commit to ensure that data files have not been staged accidentally.

## Current project scope

The analysis currently documented in this repository uses cognitive-assessment and demographic variables. Neuroimaging-specific datasets and processing outputs should be added only when those data are authorised for use and the corresponding workflow has been implemented and documented.