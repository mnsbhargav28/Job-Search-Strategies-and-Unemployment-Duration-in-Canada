# Job-Search Strategies and Unemployment Duration in Canada

## Project Overview

This Big Data Analytics project investigates the association between job-search strategies and reported unemployment duration in Canada using Statistics Canada's Labour Force Survey (LFS) Public Use Microdata File (PUMF).

The project combines data ingestion, validation, descriptive analysis, statistical modeling, unsupervised clustering, and a performance comparison of Pandas and PySpark.

Google Colab and Google Drive were used for development and execution.

## Research Objectives

1. Examine the relationship between job-search methods and reported unemployment duration.
2. Identify recurring job-search strategy patterns among unemployed respondents.
3. Explore how demographic, geographic, and employment-related characteristics relate to unemployment duration.
4. Compare Pandas and PySpark in terms of processing time and scalability under a common execution environment.

## Dataset

| Attribute | Description |
| --- | --- |
| Source | Statistics Canada |
| Dataset | Labour Force Survey Public Use Microdata File (PUMF) |
| Study period | January 2022 – October 2026 |
| Monthly files | 58 |
| Original observations | 6,392,727 |
| Original variables | 60 |
| Eligible study observations | 217,429 |
| Cleaned variables | 29 |
| Feature dataset variables | 34 |
| Primary outcome | `DURUNEMP` |
| Survey weight | `FINALWT` |
| Storage format | CSV and Apache Parquet |

The study population includes unemployed respondents belonging to eligible active job-search categories. Record counts represent survey observations and not necessarily unique individuals.

Large raw and processed datasets are maintained separately in Google Drive.

- [Dataset Access](data/)
- [Statistics Canada LFS PUMF](https://www150.statcan.gc.ca/n1/pub/71m0001x/71m0001x2021001-eng.htm)
- [Data Dictionary](docs/data_dictionary.md)

## Research Workflow

| Notebook | Description |
| --- | --- |
| [00 — Data Ingestion](notebooks/00_lfs_data_ingestion.ipynb) | Monthly data ingestion, schema validation and Parquet consolidation |
| [01 — Data Exploration](notebooks/01_data_exploration.ipynb) | Exploratory analysis, variable assessment and missing-value investigation |
| [02 — Data Cleaning](notebooks/02_Data_Cleaning.ipynb) | Population filtering, variable standardization, missingness treatment and data type optimization |
| [03 — Descriptive Analysis](notebooks/03_descriptive_analysis.ipynb) | Feature engineering, survey-weighted statistics and visualizations |
| [04 — Statistical Modeling](notebooks/04_statistical_modeling.ipynb) | Hypothesis testing, regression analysis and robustness evaluation |
| [05 — Clustering](notebooks/05_clustering.ipynb) | K-medoids clustering, cluster evaluation and strategy profiling |
| [06 — Pandas vs. PySpark](notebooks/06_pandas_vs_pyspark.ipynb) | Performance benchmarking, scalability analysis and result equivalence |

## Methodology

### Data Ingestion and Validation

- Consolidation of 58 monthly LFS CSV files.
- Schema and data type consistency checks.
- Survey date and record identifier validation.
- Conversion to Apache Parquet.
- Verification of record counts and missing-value preservation.

### Data Cleaning and Feature Engineering

- Selection of relevant research variables.
- Filtering of eligible unemployed respondents.
- Standardization of variable names.
- Preservation of structural missing values.
- Binary encoding of six job-search methods.
- Unemployment duration boundary assessment.
- Search-method count and strategy combination features.
- Memory and data type optimization.

### Descriptive Analysis

- Survey-weighted descriptive statistics.
- Job-search method prevalence.
- Search-method co-occurrence.
- Strategy combination analysis.
- Demographic and geographic comparisons.
- Monthly unemployment and job-search trends.

### Statistical Modeling

The statistical analysis examines associations between reported job-search behaviour and observed unemployment duration using:

- Spearman rank correlation.
- Kruskal–Wallis test.
- Mann–Whitney U test.
- Holm multiple-testing correction.
- Weighted least-squares regression.
- Adjusted regression models.
- Model diagnostics.
- Sensitivity and robustness analysis.

### Clustering

K-medoids clustering with Hamming distance is used to identify patterns in binary job-search indicators.

The clustering evaluation considers:

- Silhouette score.
- Mean Hamming loss.
- Cluster size and balance.
- Bootstrap stability.
- Adjusted Rand index.
- Comparison with an alternative clustering approach.

Unemployment duration is excluded from the clustering input variables and is compared across clusters afterward.

### Big Data Benchmarking

Pandas and PySpark are evaluated using equivalent data-processing tasks across increasing dataset sizes.

The experiments include:

- Dataset sizes ranging from 10,000 to 6,392,727 observations.
- Repeated execution-time measurements.
- Framework scalability comparison.
- Spark partition configuration.
- CPU configuration experiments.
- Spark caching experiments.
- Physical execution plan inspection.
- Analytical result equivalence validation.

PySpark is evaluated in local mode within Google Colab rather than on a multi-node distributed cluster. Comparable peak-memory usage was not established.

## Key Findings

### Descriptive and Statistical Results

| Metric | Result |
| --- | ---: |
| Eligible study observations | 217,429 |
| Total recorded search-method selections | 538,734 |
| Weighted mean unemployment duration | 18.368 weeks |
| Weighted median unemployment duration | 8 weeks |
| Spearman correlation | 0.1594 |
| Adjusted association per additional search method | +1.541 weeks |
| Working 95% confidence interval | 1.454–1.628 weeks |
| Adjusted count model R-squared | 0.2746 |

Respondents reporting a greater number of job-search methods generally reported longer unemployment durations.

However, this finding represents an association and does not establish that using additional job-search methods causes longer unemployment.

### Search Intensity and Unemployment Duration

| Number of Methods | Weighted Mean Duration |
| ---: | ---: |
| 1 | 15.94 weeks |
| 2 | 17.66 weeks |
| 3 | 19.06 weeks |
| 4 | 20.28 weeks |
| 5 | 22.44 weeks |
| 6 | 23.79 weeks |

### Clustering Results

| Metric | Result |
| --- | ---: |
| Observed search patterns | 63 |
| Selected number of clusters | 2 |
| Silhouette score | 0.3535 |
| Mean bootstrap adjusted Rand index | 1.0000 |
| Agreement with alternative clustering (ARI) | -0.0251 |

The two-cluster solution was selected under the implemented stability-based selection criteria.

Although solutions with more clusters achieved higher silhouette scores, the selected solution demonstrated the strongest observed bootstrap stability. Its low agreement with the alternative clustering method remains a limitation.

### Pandas vs. PySpark Results

| Metric | Result |
| --- | --- |
| Largest dataset evaluated | 6,392,727 observations |
| Full-dataset speedup (Pandas time / Spark time) | 0.4803x |
| Spark initialization time | 21.77 seconds |
| Analytical result equivalence | PASS |

Pandas performed faster for the tested full-dataset workload within the local Google Colab environment.

These results are specific to the tested workload and execution environment and do not establish that Pandas will outperform Spark in multi-node distributed environments.

## Validation Results

| Notebook | Validation Status |
| --- | --- |
| 00 — Data Ingestion | 7/7 final grouped checks passed |
| 01 — Data Exploration | 14/14 final checks passed |
| 02 — Data Cleaning | 79/79 PASS |
| 03 — Descriptive Analysis | 28/28 PASS |
| 04 — Statistical Modeling | 27/27 PASS |
| 05 — Clustering | 24/24 PASS |
| 06 — Pandas vs. PySpark | 140/140 PASS |

These validation checks support the consistency and correctness of the implemented data-processing workflow. They do not represent independent scientific validation.

## Technologies

### Programming and Data Processing

- Python
- Pandas
- NumPy
- Apache PySpark
- Spark SQL
- PyArrow

### Statistical Analysis and Machine Learning

- SciPy
- Statsmodels
- Scikit-learn
- K-medoids clustering (custom implementation)

### Visualization

- Matplotlib
- Seaborn

### Development Environment

- Google Colab
- Google Drive
- Jupyter Notebook
- GitHub

## Repository Structure

```text
Job-Search-Strategies-and-Unemployment-Duration-in-Canada/
│
├── data/
│   └── Dataset access information and external links
│
├── notebooks/
│   ├── 00_lfs_data_ingestion.ipynb
│   ├── 01_data_exploration.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_descriptive_analysis.ipynb
│   ├── 04_statistical_modeling.ipynb
│   ├── 05_clustering.ipynb
│   └── 06_pandas_vs_pyspark.ipynb
│
├── visualizations/
│
├── benchmarks/
│
├── results/
│
├── docs/
│   ├── methodology.md
│   ├── data_dictionary.md
│   ├── limitations.md
│   └── reproducibility.md
│
├── requirements.txt
│
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/mnsbhargav28/Job-Search-Strategies-and-Unemployment-Duration-in-Canada.git
```

Navigate to the project directory:

```bash
cd Job-Search-Strategies-and-Unemployment-Duration-in-Canada
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

PySpark also requires a compatible Java runtime.

## Running the Project

Google Colab is the recommended environment for reproducing the project.

1. Obtain the required datasets and formatted codebook from the `data` directory instructions.
2. Upload or access the datasets through Google Drive.
3. Open the notebooks in Google Colab.
4. Mount Google Drive.
5. Configure the project directory.
6. Execute notebooks 00 through 06 sequentially.
7. Review the generated validation reports and analysis outputs.

The original project directory is:

```text
/content/drive/MyDrive/Bigdata project
```

For local execution, replace the Colab-specific Drive mounting instructions and file paths with local equivalents.

See the [Reproducibility Guide](docs/reproducibility.md) for detailed instructions.

## Project Documentation

- [Research Methodology](docs/methodology.md)
- [Data Dictionary](docs/data_dictionary.md)
- [Study Limitations](docs/limitations.md)
- [Reproducibility Guide](docs/reproducibility.md)

## Results and Visualizations

- [Analysis Results](results/)
- [Project Visualizations](visualizations/)
- [Performance Benchmarks](benchmarks/)

## Limitations

- The project examines associations rather than causal relationships.
- Unemployment duration represents the reported duration of an ongoing unemployment spell, not the completed time until re-employment.
- Monthly survey observations may include repeated respondents.
- Unobserved factors may influence both job-search behaviour and unemployment duration.
- Statistical uncertainty estimates do not replace full complex-survey variance estimation.
- Clustering results are sensitive to the selected clustering methodology.
- The Spark benchmark was conducted in a local Google Colab environment with limited computational resources.
- The research focuses on explanatory statistical modeling and unsupervised learning rather than supervised predictive classification. No train/test predictive accuracy, F1 score or ROC-AUC is claimed.

Further information is available in the [Limitations](docs/limitations.md) document.

## Authors

- Bhargav Manne
- Obianuju Maryann Anaebo

## Acknowledgments

Statistics Canada is acknowledged as the source of the Labour Force Survey Public Use Microdata Files used in this project.

ChatGPT provided extensive assistance with coding, methodological comparisons, debugging and documentation. Individual contributions and AI assistance should be disclosed in accordance with the course requirements.

## Project Status

**Implementation completed.**

All seven notebooks have been executed, and their reported validation results, analysis outputs, visualizations, benchmarking results and supporting documentation have been recorded.
