# PT056 Analysis Workflow

**Project ID:** PT056
**Project:** AI-Based Neuroimaging Analysis for Cognitive Profiling and Age-Related Cognitive Changes

## Purpose

This document describes the analysis workflow represented in the project's Jupyter notebook. The current notebook focuses on cognitive-assessment data and demographic analysis. It does not yet implement neuroimaging-derived feature extraction or MRI modelling.

## Workflow at a glance

1. **Load and inspect the source data** — Read the MR2 BTACT/MOCA data and inspect dimensions, variable types, missingness, duplicates, descriptive statistics, and correlations.
2. **Understand and select variables** — Use the dataset codebook to interpret abbreviated variable names. Select cognitive and demographic variables relevant to the analysis. Participant identifiers may be used locally to join records, but must not be published.
3. **Prepare analysis tables** — Create working subsets, aggregate task measures where required, inspect missing values, and prepare cognitive features. Keep source data and participant-level intermediate files outside this public repository.
4. **Explore cognitive measures** — Examine distributions and relationships among working memory, attention, verbal fluency, backward counting, reaction time, task-switching costs, and episodic memory.
5. **Prepare features for clustering** — Select the eight cognitive features used in the reported cognitive-profile experiment and standardise features before K-Means. Higher reaction time and switching costs generally represent less favourable performance, while sustained attention is binary.
6. **Run cognitive clustering** — Apply K-Means with four clusters for the reported experiment. Treat cluster numbers as arbitrary identifiers, not ordered levels or clinical diagnoses. Review cluster sizes and feature summaries.
7. **Examine age patterns** — Group participants into the age bands used in the report and summarise cognitive measures across groups. Keep the separate age-based clustering sample counts distinct from the matched integrated analysis sample.
8. **Test demographic associations** — Examine age-group by cognitive-cluster relationships using a chi-square test and adjusted residuals. Use multinomial logistic regression for age- and sex-associated differences in relative cluster membership, with stated reference categories and multiple-comparison correction.
9. **Validate and document** — Verify sample sizes, feature definitions, cluster summaries, statistical outputs, assumptions, and correction procedures against a clean notebook execution. Record unresolved issues rather than silently filling gaps.

## Reproducibility and data protection

- Do not commit restricted participant-level datasets, source exports, participant identifiers, credentials, or access-controlled materials.
- The public notebook copy has saved cell outputs and execution counts removed. It still contains code and expected input-file references; use authorised source data locally.
- Keep local data files outside version control. Use synthetic or approved aggregate examples for public demonstrations.
- Install dependencies from the repository requirements file and update it when notebook imports are finalised.
- Run the notebook from top to bottom in a clean environment before treating reported results as independently reproduced.

## Current scope and limitations

The documented analysis is based on cognitive and demographic variables. It should not be described as completed neuroimaging analysis. The reported clustering is exploratory, cluster labels are not diagnostic categories, and cross-sectional age-group differences do not establish within-person cognitive decline or causation.

## Related files

- notebooks/Major_Project_Testing.ipynb — cleaned notebook copy.
- data/variable_mapping_template.csv — template for mapping dataset columns to codebook definitions.
- README.md — project overview and current status.