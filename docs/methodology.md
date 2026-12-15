# Research methodology

**Project:** Job-Search Strategies and Unemployment Duration in Canada  
**Course:** CSCI 6686 — Big Data Analytics, FDU Vancouver  
**Study window:** January 2022–October 2026

## 1. Research questions and design

The project pools monthly Statistics Canada Labour Force Survey Public Use Microdata Files (LFS PUMF; catalogue 71M0001X). The original proposal ended in August 2026; the implemented window includes September and October 2026 after data acquisition and validation.

- **RQ1 (primary):** How are reported search methods related to observed unemployment duration after accounting for available worker characteristics?
- **RQ2:** How do search behaviour and duration differ across relevant demographic and geographic groups?
- **RQ3 (supporting):** Can exploratory clustering identify interpretable search profiles with different observed durations?
- **RQ4:** How do Pandas and PySpark compare on equivalent processing workloads as input size increases?

The unit of analysis is an eligible monthly survey record, not a unique individual. This is an observational, repeated cross-sectional study. The response variable is duration already experienced at the interview, not completed time to re-employment. The analysis estimates associations, not causal effects or job-finding probabilities.

## 2. Processing pipeline

| Notebook | Method | Main output |
|---|---|---|
| 00 — Ingestion | Inspect monthly CSVs; validate schemas, reference dates and record identifiers; consolidate in 50,000-row chunks with PyArrow | Consolidated Parquet |
| 01 — Exploration | Codebook inspection, population exploration, missingness and descriptive checks | Exploration reports |
| 02 — Cleaning | Parquet projection and filtering; documented encoding and lossless type conversion; integrity and round-trip checks | Cleaned Parquet |
| 03 — Descriptive analysis | Construct features; weighted and unweighted summaries, group comparisons, trends and sensitivity analysis | Feature Parquet, tables and figures |
| 04 — Statistical modeling | Rank-based tests, weighted linear regression, diagnostic and sensitivity analysis | Statistical results |
| 05 — Clustering | Frequency-weighted K-medoids with Hamming distance; internal and stability evaluation | Cluster profiles and pattern mapping |
| 06 — Pandas vs. PySpark | Equivalent queries, local scalability and configuration experiments, physical plan inspection | Benchmark results and Spark equivalence checks |

The implementation is hybrid (Pandas, PyArrow and PySpark). Spark is used for actual analytical processing and performance experiments in Notebook 06; it is not the engine for every notebook. Hadoop MapReduce was considered in Deliverable 1 but was not implemented.

### Population definition

| Stage | Records |
|---|---:|
| Combined 58 monthly files, 60 variables | 6,392,727 |
| Unemployed (LFSSTAT = 3) | 238,805 |
| Temporary layoffs (FLOWUNEM = 1), excluded | 9,310 |
| Future starts (FLOWUNEM = 8), excluded | 12,066 |
| Eligible searchers (FLOWUNEM = 2–7) | 217,429 |

Exclusions define the research scope; they do not imply that other records are erroneous. The eligible sample retained 27 source columns before derived features and removal of an inapplicable field. The cleaned file has 29 columns, and the feature file has 34.

### Missingness and validation

- Preserve 35,221 structurally missing joblessness durations for new entrants and 95,475 inapplicable previous-job-type values; create flags to document both.
- Remove the entirely inapplicable reason-not-searching field.
- Within the eligible searcher sample, transform each search flag into a recorded-use indicator: 1 for affirmative use, 0 for no affirmative value recorded. The codebook labels blanks as not applicable, not an explicit “No.”
- Preserve the 6,541 records at the observed 99-week unemployment-duration boundary; flag them and evaluate a separate sensitivity specification.
- Check uniqueness of the month/year/record-number key, code domains, month coverage, counts, weights, integer conversions and Parquet round-trip equality. Notebook 02 reported 79 passing checks.

See [data dictionary](data_dictionary.md) for definitions and [limitations](limitations.md) for interpretive boundaries.

## 3. Descriptive analysis and feature construction

Six search indicators can overlap. Their sum measures breadth of reported search methods (1–6) and a six-bit mask preserves exact combinations. Age and duration bands support descriptive comparisons; month is recorded as the first day of the reference month.

FINALWT is retained and used as a relative survey weight. Weighted mean = sum(weight × value) / sum(weight). Weighted medians use cumulative weights. Pooled weighted ratios describe eligible person-month records rather than unique Canadians. No claim of full survey-design inference is made.

Notebook 03 found an overall weighted mean observed duration of 18.368 weeks, a weighted median of 8 weeks and a weighted average of 2.55 recorded methods. Weighted mean duration rose from 15.938 weeks for one method to 23.792 weeks for six. Looking at advertisements was the most common recorded method and exact combination.

## 4. Statistical modeling (primary analysis)

The primary outcome is Duration_Unemployed (weeks). Notebook 04 fits weighted least squares (WLS) with survey weights divided by their sample mean. Categorical controls are age group, gender, education, immigration status, province, marital status, unemployment category and survey-period fixed effects. It uses four specifications:

| Model | Explanatory variables | Weighted R² |
|---|---|---:|
| A | Continuous method count | 0.0086 |
| B | Count plus categorical controls | 0.2746 |
| C | Categorical count plus controls | 0.2747 |
| D | Six binary methods plus controls | 0.2754 |

The count and all six indicators are not used simultaneously because the count is their sum. Outcomes, outcome-derived bands and the 99-week flag are not explanatory features. WLS was used for transparent, directly interpretable differences in observed weeks; model diagnostics and a log-outcome sensitivity check address limitations of a right-skewed outcome.

Spearman correlation, Kruskal–Wallis and six Mann–Whitney tests provide exploratory unweighted comparisons. Holm adjustment is applied to the six Mann–Whitney tests and separately to the six individual method coefficients in Model D. Working HC1 intervals and month-clustered standard-error sensitivity do not replace design-based inference.

| Finding | Result |
|---|---:|
| Spearman rho | 0.1594 |
| Model B estimated weeks per added method | 1.5406 (working 95% CI 1.4536–1.6275) |
| Model B adjusted R² | 0.2743 |
| Model B in-sample weighted RMSE | 19.1238 weeks |
| Model B in-sample weighted MAE | 13.3732 weeks |
| Unweighted adjusted estimate | 1.4863 weeks |
| Excluding 99-week records | 1.4687 weeks |

The full-sample estimation is intentional: the study seeks explanatory associations rather than prediction of unseen outcomes. Reported error and fit metrics are **in-sample**, not evidence of generalization. No conventional holdout split was implemented; acceptance of this approach under Deliverable 2 is subject to the instructor's interpretation. PyTorch was not needed for an interpretable explanatory model.

## 5. Exploratory search profiles

Notebook 05 uses only six binary indicators, excluding duration and demographic variables during cluster construction. The 217,429 rows are compressed into 63 observed patterns with their frequencies. This preserves the frequency-weighted Hamming-loss objective without fitting every duplicate pattern separately.

K-medoids uses actual observed binary combinations as cluster representatives. Hamming distance is the proportion of differing binary indicators; methods receive equal importance. Candidate k values 2–8 were evaluated through silhouette, cluster size and bootstrap adjusted Rand index (ARI), with multiple initializations. The planned heuristic favors the highest silhouette among solutions meeting a 5% minimum cluster size and mean bootstrap ARI ≥0.75. Two clusters met the stability criterion and had higher silhouette than the eligible three-cluster solution.

| Profile (interpretive label) | Records | Weighted share | Mean methods | Weighted mean weeks |
|---|---:|---:|---:|---:|
| Focused / advertisement-centred | 129,598 | 57.49% | 1.64 | 17.29 |
| Diversified / broader combination | 87,831 | 42.51% | 3.78 | 19.83 |

Selected k = 2, silhouette = 0.3535 and mean bootstrap ARI = 1.00. The alternative Jaccard average-linkage method achieved ARI = −0.0251 versus the primary assignment. Thus the profiles are stable for the tested procedure but method-dependent. Duration was compared after clustering; the findings are not independent replications or rankings of effectiveness. Survey weights are used in profile summaries, not in fitting the primary clustering objective.

## 6. Big Data performance experiment

Notebook 06 creates deterministic nested prefixes (10,000 to 6,392,727 rows) from the same five-column Parquet projection. Each framework filters LFSSTAT = 3, groups by year and province, counts records and sums integer survey weights. Both use the same local files and aggregate outputs. Warm-up is excluded, execution order alternates, and five measured runs per engine and size are summarized using median and interquartile range. Spark materializes its results via an action.

Additional experiments compare cached queries across 2, 4, 8 and 16 partitions, cached versus uncached processing, and one versus two local CPU task slots. Spark SQL and the physical plan demonstrate column pruning, pushed filters, partial aggregation, hash partitioning/shuffle and final aggregation. Spark also reproduces the six weighted duration means by search-method count using exactly matching integer totals.

Pandas took 0.2731 seconds and Spark 0.5686 seconds at full input size (median), with Spark/Pandas elapsed-time ratio ≈2.08. The relative gap narrowed at larger sizes, but no crossover was observed. Two partitions were the fastest tested cached partition configuration (0.6434 seconds). These are single-machine Colab measurements, not multi-node or peak-memory comparisons.

## 7. Evidence and provenance

- [Project notebooks](../notebooks/) and saved results under [results](../results/), [benchmarks](../benchmarks/) and [visualizations](../visualizations/).
- [Statistics Canada LFS PUMF catalogue page](https://www150.statcan.gc.ca/n1/pub/71m0001x/71m0001x2021001-eng.htm), as referenced in the project proposal and implementation report.
- [Reproducibility instructions](reproducibility.md).

Numerical results are recorded notebook outputs supplied during project development. The documentation is not an independent rerun or an assertion that every proposed procedure was performed. The implementation was developed with extensive ChatGPT assistance; individual work and verification should be described accurately in the team's final submission.
