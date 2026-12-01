# AI-Based Neuroimaging Analysis for Cognitive Profiling and Age-Related Cognitive Changes

**Project ID:** PT056  
**Institution:** IILM University, Greater Noida  
**School:** School of Computer Science & Engineering  
**Project type:** B.Tech. Major Project  
**Status:** In progress

## 1. Project Overview

This project investigates data-driven approaches for identifying patterns in cognitive performance and examining how those patterns vary with age and other demographic characteristics. The broader objective is to support cognitive profiling and the study of age-related cognitive changes through computational analysis.

Work documented to date has focused on dataset exploration, interpretation of cognitive variables, preparation of analysis-ready data, cluster-based profiling, demographic comparisons, and academic reporting.

> **Scope note:** The project title includes neuroimaging analysis. The work documented to date establishes a cognitive-assessment and demographic-analysis workflow. Neuroimaging-specific processing and modelling should be documented when the relevant imaging data and procedures are incorporated and validated.

## 2. Objectives

- Explore datasets and identify cognitive and demographic variables relevant to the research questions.
- Interpret dataset columns using the accompanying codebook or documentation.
- Prepare structured data for exploratory and statistical analysis.
- Identify patterns in cognitive performance using clustering.
- Examine the distribution of cognitive profiles across age and sex categories.
- Evaluate observed demographic associations using appropriate statistical methods.
- Communicate the methodology, findings, and limitations in the project report and review paper.

## 3. Data and Preparation

Candidate dataset options, including MR1, M3, and MR2 BTACT-related data, were explored and compared. The MR2 BTACT and MOCA dataset was selected as the working dataset for the documented analysis stage.

Work completed includes:
- Reviewing the dataset structure and supporting codebook.
- Mapping abbreviated dataset columns to documented variable definitions.
- Identifying relevant cognitive-assessment and demographic fields.
- Preparing a working data export reported as **1,934 participant records and 399 variables**.
- Preparing a smaller analysis table reported as **1,744 rows and 5 columns** for the current cluster and demographic analysis.

These sizes refer to different stages or representations of the data. They should not be treated as interchangeable; filtering and preprocessing details should be documented in the relevant scripts or notebooks.

### Data access and privacy

Use only data for which the project team has appropriate access and permission. Do not commit restricted source datasets, participant-level records, personally identifiable information, credentials, or access tokens to this repository. Store approved data locally or in an institutionally authorised location and document the expected input format without publishing the data itself.

## 4. Analytical Workflow

1. **Dataset review:** Compare candidate datasets for relevance, participant coverage, cognitive measures, and documentation.
2. **Variable interpretation:** Use the codebook to understand and map dataset columns.
3. **Data extraction and preparation:** Create a working dataset and select fields needed for analysis.
4. **Cognitive clustering:** Analyse cognitive-performance patterns and assign records to cluster groups.
5. **Demographic profiling:** Examine how cluster membership is distributed across age and sex categories.
6. **Statistical interpretation:** Review counts, percentages, and adjusted residuals to understand deviations between observed and expected group distributions.
7. **Academic reporting:** Prepare descriptions of the methods and results for the project report and review paper.

The specific clustering algorithm, feature transformations, missing-data treatment, and statistical test settings should be recorded in the relevant notebooks or scripts once their final configurations are established.

## 5. Current Progress

The current working cluster summary contains the following distribution:

| Cognitive cluster | Number of records |
|---|---:|
| 0 | 620 |
| 1 | 349 |
| 2 | 661 |
| 3 | 114 |
| **Total** | **1,744** |

Cluster identifiers (0–3) are labels assigned by the clustering procedure. They do not, by themselves, indicate an ordering from low to high cognitive ability. Interpretation should be based on the cognitive variables and profile summaries associated with each cluster.

Other work completed includes:
- Exploratory review of cognitive-cluster distributions.
- Visual examination of age- and sex-related patterns in cluster membership.
- Review of cross-tabulations, percentages, and adjusted residuals for demographic comparisons.
- Preparation and refinement of the review paper in LaTeX, including its abstract and indexing keywords.

These are interim project outputs, not final scientific conclusions. Statistical findings should be reported only after the relevant tests, assumptions, effect sizes (where applicable), and interpretations have been checked against the analysis outputs.

## 6. Suggested Repository Structure

```text
PT056-AI-Neuroimaging-Cognitive-Profiling/
├── README.md
├── data/
│   └── README.md              # Data description; do not add restricted raw data
├── notebooks/                 # Exploratory analysis and experiments
│   └── Major_Project_Testing.ipynb  # Cleaned cognitive and demographic analysis
├── src/                       # Reusable data-processing and analysis code
├── results/                   # Approved aggregate tables and figures
├── reports/                   # Project report and review-paper sources
└── requirements.txt           # Python dependencies for the analysis notebook
```

This is a proposed structure. Add directories and files as the corresponding project artefacts become available.

## 7. Reproducibility

Each analysis script or notebook should document:
- Input dataset version and permitted source location.
- Included variables and their codebook definitions.
- Data-cleaning and exclusion criteria.
- Feature selection and preprocessing steps.
- Clustering method, parameters, and random seed, where applicable.
- Statistical tests, assumptions, and significance criteria.
- Software and package versions.
- The location and meaning of generated tables and figures.

Execution instructions and dependency versions should be added after the analysis code and environment have been consolidated.

## 8. Limitations and Responsible Use

- Cluster labels are data-derived group identifiers and require evidence-based interpretation.
- Descriptive differences between demographic groups do not establish statistical significance or causation.
- Associations involving age or sex should be interpreted in the context of the available sample, variables, and possible confounding factors.
- Cognitive assessment results should not be treated as a clinical diagnosis.
- Restricted datasets must be handled in accordance with their access conditions and institutional requirements.
- Neuroimaging-specific conclusions should not be drawn until the relevant imaging data and analysis procedures have been implemented and evaluated.

## 9. Next Steps

- Consolidate and document the data-preparation pipeline.
- Verify the statistical analysis and interpretation of demographic comparisons.
- Finalise cluster-profile descriptions using the underlying cognitive measures.
- Improve the presentation of figures and tables.
- Document neuroimaging-specific data and methods when incorporated into the project.
- Complete and proofread the academic report and review paper.

## 10. Academic Information

**Project ID:** PT056  
**Project title:** AI-Based Neuroimaging Analysis for Cognitive Profiling and Age-Related Cognitive Changes  
**Institution:** IILM University, Greater Noida  
**School:** School of Computer Science & Engineering

---

*This repository is intended for academic project documentation and research code. Results and methods should be updated as the project progresses and should reflect only analyses that have been implemented and verified.*


## Running the analysis notebook

Install the dependencies with `pip install -r requirements.txt`, then open `notebooks/Major_Project_Testing.ipynb` in Jupyter. The notebook expects authorised source and intermediate data files to be available locally; restricted participant-level datasets are not included in this repository.
