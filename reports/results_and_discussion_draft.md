# PT056 Results and Discussion — Working Draft

> **Verification status:** Values in this document are transcribed from the project's current results draft. They have not yet been independently regenerated from a clean notebook execution. Treat them as reported results pending validation.

## 1. Analysis samples

- Initial MR2 dataset: 1,934 participants.
- Complete-case sample for the eight-feature cognitive analysis: 1,744 participants.
- Cognitive K-Means experiment: 1,744 participants.
- Age-only clustering experiment: 1,934 participants.
- Integrated age-group and cognitive-cluster analysis: 1,744 matched participants.

These sample sizes describe different analysis stages and should not be interchanged.

## 2. Cognitive-profile clustering

K-Means was applied to eight standardised cognitive features: working memory, sustained attention, verbal fluency, backward-counting performance, reaction time, local task-switching cost, general task-switching cost, and episodic memory.

| Cluster | Participants | Percentage |
|---|---:|---:|
| 0 | 620 | 35.55% |
| 1 | 349 | 20.01% |
| 2 | 661 | 37.90% |
| 3 | 114 | 6.54% |
| **Total** | **1,744** | **100.00%** |

### Reported profile interpretation

- **Cluster 0:** Relatively stronger performance across several domains, including working memory, verbal fluency, backward counting, and episodic memory; reaction time and switching costs were comparatively favourable.
- **Cluster 1:** Sustained-attention values were all 0 in this cluster, indicating the attention measure's error-coded category. Other measures were generally below Cluster 0.
- **Cluster 2:** Lower working memory, verbal fluency, backward counting, and episodic-memory means than Cluster 0; sustained-attention values were all 1.
- **Cluster 3:** Markedly higher local and general switching costs, the lowest backward-counting mean, and the highest reaction-time mean. This was the smallest cluster.

Cluster IDs are algorithmic labels. They are not ordered ability levels, severity categories, or clinical diagnoses. Sustained attention is binary; higher reaction time and switching-cost values are generally less favourable.

## 3. Age-group comparisons

The integrated analysis sample contained the following age groups:

| Age group | Participants | Percentage |
|---|---:|---:|
| 34–48 | 377 | 21.62% |
| 49–60 | 420 | 24.08% |
| 61–72 | 542 | 31.08% |
| 73–86 | 405 | 23.22% |
| **Total** | **1,744** | **100.00%** |

Across these age groups, the reported means showed lower working memory, verbal fluency, backward counting, and episodic memory in older groups, while reaction time and switching costs generally increased. These are cross-sectional group differences, not evidence of within-person decline.

## 4. Age group and cognitive-cluster association

The reported chi-square test indicated an association between age group and cognitive cluster: χ²(9) = 197.575, p = 1.068 × 10⁻³⁷, Cramér's V = 0.194. All expected cell counts were reported to exceed 5.

Clusters 0 and 2 showed the clearest age-related distribution pattern: Cluster 0 was overrepresented in the two younger age groups and underrepresented in the two older groups; Cluster 2 showed the reverse pattern. No age-group cell for Cluster 1 was reported as significant after correction. For Cluster 3, only the youngest age group was reported as significantly underrepresented.

The effect size indicates an association of modest magnitude. Age does not determine an individual's cluster membership.

## 5. Multinomial logistic regression

The reported model used cognitive cluster as the outcome, Cluster 0 as the outcome reference, age group 34–48 as the age reference, and male as the sex reference. The model converged. Reported pseudo-R² was 0.04797 and the likelihood-ratio test p-value was 1.316 × 10⁻³⁷.

Age had a significant overall adjusted effect (χ² = 202.637, df = 9, p = 9.28 × 10⁻³⁹). The overall sex effect adjusted for age was not statistically significant (χ² = 4.069, df = 3, p = 0.254). Seven of nine reported age contrasts remained significant after Holm correction. Individual estimates and confidence intervals should be checked against the notebook before final publication.

## 6. Limitations and validation priorities

- The analysis is cross-sectional and cannot establish within-person cognitive decline or causal effects of age.
- The choice of four K-Means clusters requires validation and sensitivity analysis.
- Binary sustained attention and continuous features were standardised together; repeat clustering without sustained attention to assess its influence.
- Complete-case analysis may introduce selection bias.
- Cluster membership is exploratory and non-diagnostic; odds ratios describe relative odds, not direct impairment probabilities.
- The regression adjusts for age and sex only. Other potential confounders and model diagnostics require consideration.
- The current documented results use cognitive and demographic variables. Neuroimaging-specific processing and modelling are not yet represented in these results.

### Items to verify before finalising

1. Re-run the notebook from a clean environment and confirm sample sizes and all cluster summaries.
2. Verify the sustained-attention chi-square analysis, which is not fully reported in the current draft.
3. Confirm adjusted p-values, confidence intervals, and multinomial model diagnostics.
4. Add the final figures and relevant literature citations.
5. Conduct and document clustering sensitivity/validation analyses.

## 7. Conclusion

The reported analysis identifies four exploratory cognitive profiles and a statistically significant, modest association between age group and profile membership. Older age groups were more frequently represented in Cluster 2 and less frequently represented in Cluster 0. The results support further investigation of cognitive heterogeneity across age groups, while not establishing causation, diagnosis, or longitudinal decline.