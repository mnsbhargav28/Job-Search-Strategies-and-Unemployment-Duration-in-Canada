# Reproducibility guide

**Project:** Job-Search Strategies and Unemployment Duration in Canada

This guide describes how to reproduce the seven-notebook workflow in Google Colab using Google Drive. Files in the GitHub repository are organized for sharing code, documentation and results; the notebooks themselves use a Drive directory for their execution inputs and outputs.

## 1. Obtain the data

Use Statistics Canada's Labour Force Survey Public Use Microdata Files (LFS PUMF), catalogue 71M0001X:

- [Statistics Canada LFS PUMF catalogue](https://www150.statcan.gc.ca/n1/pub/71m0001x/71m0001x2021001-eng.htm)
- See the repository's [data directory](../data/) for the dataset access instructions and Drive links supplied by the project team.

The study uses monthly CSV files from January 2022 through October 2026 (58 files). Each filename follows the convention `pubMMYY.csv`, for example `pub0122.csv` and `pub1026.csv`. Preserve leading zeros and the original CSV contents.

Large source and processed datasets are maintained separately in Google Drive rather than duplicated in GitHub. Confirm that the Drive links are accessible to the intended reviewer and that any redistribution complies with the applicable source terms. The source catalogue is referenced here, but access permissions and redistribution conditions must be checked before submission.

## 2. Set up Google Drive

Create the project directory in **My Drive**, using the following case-sensitive names:

```text
MyDrive/
└── Bigdata project/
    ├── raw data/
    │   ├── pub0122.csv
    │   ├── ... (58 monthly CSV files in total)
    │   └── pub1026.csv
    ├── Documentation/
    │   ├── LFS_PUMF_EPA_FGMD_codebook.csv
    │   └── LFS_PUMF_EPA_FGMD_codebook_formatted.xlsx
    ├── Notebooks/
    │   ├── 00_lfs_data_ingestion.ipynb
    │   ├── 01_data_exploration.ipynb
    │   ├── 02_Data_Cleaning.ipynb
    │   ├── 03_descriptive_analysis.ipynb
    │   ├── 04_statistical_modeling.ipynb
    │   ├── 05_clustering.ipynb
    │   └── 06_pandas_vs_pyspark.ipynb
    ├── Processed Data/
    ├── Exploration Reports/
    ├── Validation Reports/
    ├── Analysis/
    │   ├── Descriptive/
    │   ├── Statistical/
    │   ├── Clustering/
    │   └── Benchmarking/
    └── Visualizations/
        ├── Descriptive/
        ├── Statistical/
        ├── Clustering/
        └── Benchmarking/
```

Upload the seven notebooks available in the [repository's notebooks directory](../notebooks/) (use the final corrected versions). The formatted XLSX codebook is required by Notebook 01; the CSV is the accompanying reference.

Open a notebook in Google Colab and mount Drive:

```python
from google.colab import drive
drive.mount("/content/drive")
```

The shared project root in the notebook configuration is:

```text
/content/drive/MyDrive/Bigdata project
```

If a collaborator has the shared project elsewhere, create a shortcut in My Drive or update the corresponding project-path variable consistently in all seven notebooks. Do not rename `raw data` to `Raw LFS` or `Raw Data` without also editing the ingestion configuration.

## 3. Environment and libraries

Use a standard CPU runtime in Google Colab. A GPU is not required. The main libraries used across the workflow are:

- Python, Pandas, NumPy and PyArrow for ingestion, transformation and Parquet.
- SciPy and Statsmodels for statistical tests and regression.
- Scikit-learn for clustering evaluation.
- Matplotlib and Seaborn for visualization.
- OpenPyXL for the formatted codebook.
- PySpark and a compatible Java runtime for the framework benchmark.

Most Python libraries are available in standard Colab runtimes. Install missing packages and restart the runtime if an installation requires it. Notebook 06 includes an installation fallback for PySpark when it is unavailable; do not assume that the fallback package version is identical to the version used during the recorded run.

The original benchmark records its runtime and CPU configuration in `Analysis/Benchmarking/environment.json` (copy in [benchmarks](../benchmarks/)). For strict benchmark replication, use the recorded versions of Python, Pandas, PySpark and Java, the same local Spark configuration and available CPU slots. Colab may change its installed packages and hardware, so exact timing replication is not guaranteed.

## 4. Execute all seven notebooks in order

Run each notebook from top to bottom and inspect its validation summary before continuing. Intermediate datasets are saved to Drive, so notebooks do not require a single continuous Python session.

| Order | Notebook | Main input | Main output |
| ---: | --- | --- | --- |
| 00 | Ingestion | 58 monthly source CSVs | `lfs_consolidated_2022_2026.parquet`, validation CSVs |
| 01 | Exploration | Consolidated Parquet and formatted XLSX codebook | Exploration reports and eligibility/cleaning requirements |
| 02 | Data cleaning | Consolidated Parquet | `lfs_cleaned_2022_2026.parquet`, cleaning reports |
| 03 | Descriptive analysis | Cleaned Parquet | `lfs_features_2022_2026.parquet`, descriptive tables and figures |
| 04 | Statistical modeling | Feature Parquet | Statistical tests, regression summaries, robustness checks and figures |
| 05 | Clustering | Feature Parquet | Cluster selection, cluster profiles, summaries and figures |
| 06 | Pandas vs PySpark | Consolidated and feature Parquets | Benchmark timings, environment, execution plan and equivalence results |

### Expected intermediate datasets

All three Parquet files are under `Processed Data/` inside the Drive project root.

| File | Rows | Columns | Approx. size |
| --- | ---: | ---: | ---: |
| `lfs_consolidated_2022_2026.parquet` | 6,392,727 | 60 | 150.61 MiB |
| `lfs_cleaned_2022_2026.parquet` | 217,429 | 29 | 2.55 MiB |
| `lfs_features_2022_2026.parquet` | 217,429 | 34 | 2.92 MiB |

The reported consolidated file has 170 Parquet row groups. Physical file size and row-group layout can vary with writer settings or library versions; dataset counts, values and schema are more important correctness checks.

## 5. Validate the outputs

The following are baseline results recorded from the completed project:

| Check | Expected result |
| --- | --- |
| Monthly files and survey months | 58 |
| Consolidated records | 6,392,727 |
| Unemployed records before active-search eligibility | 238,805 |
| Retained unemployed job-search records | 217,429 |
| All six recorded method selections combined | 538,734 |
| Observations reporting zero search methods after cleaning | 0 |
| Observations at the 99-week duration boundary | 6,541 |
| Structurally missing joblessness duration | 35,221 |
| Structurally missing previous job type | 95,475 |
| Mean weighted recorded unemployment duration | 18.368 weeks |
| Adjusted regression association per additional method | Approximately 1.541 weeks |
| Selected cluster count | 2 |
| Pandas and PySpark research aggregate equivalence | PASS |

Notebook 00 reports seven final grouped checks, and Notebook 01 reports 14 final checks in the supplied executed notebook. The subsequent recorded validation summaries are:

| Notebook | Recorded checks |
| --- | ---: |
| 02 — Cleaning | 79/79 PASS |
| 03 — Descriptive | 28/28 PASS |
| 04 — Statistical | 27/27 PASS |
| 05 — Clustering | 24/24 PASS |
| 06 — Benchmarking | 140/140 PASS |

Check counts are specific to the saved notebook versions and should not be interpreted as independent replications. Report any differences rather than changing assertions merely to force a pass.

## 6. PySpark troubleshooting

Notebook 06 copies benchmark inputs to local runtime storage under `/content/lfs_benchmark` to reduce the influence of Google Drive I/O. Run it in a fresh Colab CPU session when measuring startup and avoid other intensive workloads.

During the reported project run, Spark could not read the nanosecond timestamp column metadata in the features Parquet:

```text
[PARQUET_TYPE_ILLEGAL] Illegal Parquet type: INT64 (TIMESTAMP(NANOS,false))
```

The fix is to create a temporary Parquet projection of only the three numeric columns needed for the research equivalence comparison, and read that projected file with Spark. Verify that the committed Notebook 06 includes the correction; the earlier draft shared in the project history did not.

If the error recurs, replace only the original Spark read line in the research-equivalence cell with the following, after `fpath`, `fcols`, `local`, and `spark` have been defined:

```python
spark_feature_path = str(local / "features_spark_compatible.parquet")
pq.write_table(
    pq.read_table(fpath, columns=fcols),
    spark_feature_path,
    coerce_timestamps="us",
    allow_truncated_timestamps=False,
)
sf = spark.read.parquet(spark_feature_path).select(*fcols)
```

Keep the existing Pandas aggregation, Spark aggregation, exact equality assertion and validation checks. This fix does not modify the original feature dataset, and the projected columns contain no timestamps.

## 7. Find the outputs

The notebooks write the following evidence to Drive. Repository copies can be organized under the existing GitHub directories; filenames should be preserved where possible.

| Drive folder | Contents | Recommended GitHub directory |
| --- | --- | --- |
| `Notebooks/` | All seven executed notebooks | `notebooks/` |
| `Exploration Reports/` | Initial distributions, eligibility and codebook checks | `results/` |
| `Validation Reports/` | Ingestion, cleaning, analysis and benchmarking validation CSVs | `results/` |
| `Analysis/Descriptive/` | Prevalence, combinations, intensity, trends and summaries | `results/` |
| `Analysis/Statistical/` | Rank tests, coefficients, fit, diagnostics and sensitivity | `results/` |
| `Analysis/Clustering/` | Candidate metrics, method profiles and cluster summaries | `results/` |
| `Analysis/Benchmarking/` | Repeated timings, speedup, environment, execution plan and equivalence | `benchmarks/` |
| `Visualizations/` | Saved PNG figures | `visualizations/` |
| `Documentation/` | Source codebook and supporting reference materials | `docs/` or `data/` as appropriate |
| `raw data/`, `Processed Data/` | Large CSV and Parquet datasets | Drive access instructions in `data/` |

GitHub folder names in this guide describe the intended organization; confirm them against the final repository. The notebooks' Drive paths remain unchanged regardless of the GitHub folder arrangement.

## 8. Before submission or demonstration

- Confirm the seven notebook files are the final versions, including the corrected Spark equivalence cell.
- Confirm the instructor can open necessary Drive files without an access request.
- Verify the notebooks' expected paths and the formatted codebook.
- Keep saved notebook outputs and the validation evidence available.
- Present the main results alongside [methodological limitations](limitations.md); do not describe this project as causal or as a validated supervised prediction model.
- Describe local Spark benchmark performance accurately and disclose AI assistance as required by the course.

The numerical baselines are from the team's reported completed Colab runs and supplied notebooks. This guide itself does not certify an independent end-to-end rerun.
