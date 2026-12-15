# Study limitations and interpretation

**Project:** Job-Search Strategies and Unemployment Duration in Canada

This document distinguishes what the analysis establishes from what it cannot establish. See [methodology](methodology.md) for methods and [reproducibility](reproducibility.md) for the execution workflow.

## 1. Population and measurement

- The 58 monthly Canadian Labour Force Survey (LFS) public-use files cover January 2022–October 2026. The full consolidated dataset contains 6,392,727 survey records, but the analytic population is 217,429 eligible unemployed job-search records. These are survey observations, not necessarily 217,429 distinct people.
- Only unemployment categories 2–7 are retained. Categories 1 and 8 are excluded under the active-search eligibility rule. The results do not describe all unemployed people, employed job seekers, people outside the labour force, or a particular cohort followed until employment.
- The files are pooled repeated cross-sections. The available record identifiers are not longitudinal person identifiers. The same respondent may contribute to multiple months under the LFS rotation scheme, so independence cannot be assumed.
- The outcome is unemployment duration reported at the survey reference period, not completed time until re-employment. An ongoing spell can continue after the interview. This is not a survival analysis or a model of the probability of exiting unemployment.
- Search methods are binary multi-response indicators. They do not capture the intensity, timing, quality, platform, frequency or success of individual applications.
- Individual observations with longer unemployment may have had more time to adopt additional methods. Reverse causality, selection into unemployment, and unmeasured factors (such as local demand, occupation, skills, constraints, motivation or previous applications) can affect the estimated association.
- The PUMF contains grouped rather than unrestricted demographic and geographic information. Category-level findings cannot establish effects for an individual, and small groups require caution.

## 2. Cleaning and measurement boundaries

The six source search indicators use 1 for a recorded choice; blank values are converted to zero only in the selected study population, where every retained record reports at least one method. This operational rule was checked against the source coding and recorded counts. It is not a guarantee that a blank means the same thing across all other LFS population groups.

Structural missingness is preserved rather than imputed:

- Joblessness duration is absent for 35,221 new entrants (category 5).
- Previous job type is absent for 95,475 observations (categories 4, 5 and 7).
- The reason-for-not-searching field is entirely null in the eligible population and is removed.

The observed maximum unemployment duration is 99 weeks (6,541 records, 3.0083% unweighted; 3.122% weighted). A boundary flag preserves this feature of the released data. The available evidence does not establish whether 99 should always be interpreted as exactly 99 weeks or as a capped reporting category.

| Duration sensitivity scenario | Records | Weighted mean (weeks) | Weighted median (weeks) |
| --- | ---: | ---: | ---: |
| All eligible records | 217,429 | 18.368 | 8 |
| Excluding the 99-week boundary | 210,888 | 15.770 | 8 |

The sensitivity result demonstrates the influence of the upper tail; exclusion is not a correction to the primary estimate and cannot recover true durations above the accessible boundary.

## 3. Statistical inference

The analysis uses survey weights for descriptive estimates and weighted least squares for adjusted associations. Normalized weights retain relative influence, not a full survey-design variance estimator. Pooling monthly weights does not convert their sum into a unique-person population total.

The public-use data and implemented models do not supply a complete complex-survey variance estimation procedure with strata, primary sampling units and official replicate weights. Heteroskedasticity-robust errors and robustness checks involving survey-month clustering do not solve all dependence between repeated respondents or the full survey design. Consequently, confidence intervals and significance tests are working/model-based estimates, not official Statistics Canada estimates. Unweighted rank tests are exploratory. Printed values of p = 0.0 indicate numerical underflow or display rounding, not a probability of literally zero.

The adjusted model estimates approximately 1.541 additional observed weeks per additional recorded method (working 95% CI: 1.454–1.628). The association remains positive when 99-week observations are excluded (approximately 1.469 additional weeks). These are conditional associations, **not causal effects** of using another method.

The adjusted count model explains approximately 27.46% of the weighted in-sample variation (adjusted R-squared: 0.2743). Much variation remains unexplained, and a linear model is an approximation for a positively skewed, bounded duration variable. Model fit and residual diagnostics concern the observed sample; they do not establish forecasting accuracy.

## 4. Model evaluation and clustering

The research task implemented here is explanatory association analysis and unsupervised strategy segmentation, not supervised binary classification. The project evaluates regression through effect estimates, uncertainty, fit, diagnostics and sensitivity; clustering through silhouette, dissimilarity loss, cluster balance and resampling stability.

No train/test split, out-of-sample predictive evaluation, classification accuracy, F1, precision, recall or ROC-AUC was implemented. These measures are not directly applicable to this unsupervised or explanatory design unless a separate prediction task and target are defined. If the course deliverable requires supervised predictive models and specified classification metrics, the current analysis cannot be represented as satisfying that requirement without instructor approval or a genuine additional prediction exercise.

Clustering uses the six binary search indicators (not duration, demographics or survey date as input features). A two-cluster k-medoids solution was selected because it was the most stable candidate under the implemented selection rule, not because it is the uniquely correct partition.

| Indicator | Reported result |
| --- | ---: |
| Selected number of clusters | 2 |
| Silhouette | 0.3535 |
| Mean bootstrap adjusted Rand index (ARI) | 1.0000 |
| Agreement with alternative grouping (ARI) | -0.0251 |
| Silhouette at k = 8 | 0.5087 |
| Mean bootstrap ARI at k = 8 | 0.7353 |

A higher silhouette at k = 8 did not outweigh the stability criterion. The low agreement with the alternative method indicates sensitivity to the choice of clustering approach. The two-cluster solution is a useful descriptive simplification of 63 observed search patterns; it does not establish natural, permanent job-seeker types. Stability under implemented resampling is not independent external validation. Cluster comparisons of duration and demographics are descriptive and should not be interpreted as causal group effects.

## 5. Pandas and PySpark benchmarking

The benchmark used Google Colab in local Spark mode, with a limited number of CPU slots and a shared runtime environment. It is not a multi-node distributed-cluster experiment.

- Both frameworks execute comparable filtering and grouped aggregation of projected columns, with exact result-equivalence checks.
- Benchmarks use increasing deterministic prefixes of the consolidated dataset, rather than independent random samples at each size.
- Local disk, operating-system cache, JVM warm-up, task scheduling, Colab resource allocation and runtime version can influence results. Repeated timings and medians reduce, but do not eliminate, these effects.
- Initial Spark startup (approximately 21.77 seconds) is measured separately; it is not included in the reported steady-state framework speedup.
- The reported full-data speedup (Pandas time divided by Spark time) is about 0.4803, i.e. Pandas was faster for this workload in this environment. It does not establish that Pandas is universally faster, nor that Spark would yield the same outcome on a large multi-node cluster.
- The project did not establish independently comparable peak-memory consumption or cluster/network scaling. A Spark execution plan and local thread/partition experiments demonstrate execution mechanics, not distributed hardware performance.
- The benchmark's feature equivalence uses only the required numeric fields, after the reported Parquet timestamp compatibility issue was corrected. It does not independently verify the full statistical and clustering pipelines.

## 6. Reproducibility and transparency

The original codebook supplied to the project and the recorded schema checks support the cleaning choices. Detailed coding documentation was not independently verified for every monthly edition. Changes in survey definitions, coding or sampling over time may introduce comparability issues.

Reported validation counts describe the checks encoded in the individual notebooks; they are not independent scientific certification, and checks across notebooks may overlap. This documentation summarizes recorded project evidence rather than an independent rerun of all notebooks.

The implementation and documentation were developed with extensive AI assistance. The team should accurately distinguish its own contributions, reviews and implementation decisions from generated assistance and follow the course's academic-integrity and disclosure requirements.

## 7. Appropriate conclusions

The analysis supports an association between broader reported search behaviour and longer observed unemployment spells within the specified eligible LFS sample. It supports describing recurring search patterns and comparing framework performance for a controlled local workload. It does not establish that additional job-search methods cause unemployment to last longer, predict whether a particular individual will obtain employment, or demonstrate multi-node Spark performance.

Future work could examine longitudinal spell-completion data, complex-survey variance estimation, time-varying search behaviours, external validation of clusters and multi-node benchmarking.
