# Job-Search Strategies and Unemployment Duration in Canada

## Project Overview

This project investigates the relationship between job-search strategies and unemployment duration in Canada using Statistics Canada's Labour Force Survey (LFS) Public Use Microdata File (PUMF).

The study examines whether different job-search methods are associated with differences in reported unemployment duration while accounting for available demographic and employment-related characteristics.

It also evaluates the scalability and performance of Pandas and PySpark when processing datasets of different sizes.

## Research Objectives

1. Examine the relationship between job-search methods and reported unemployment duration.
2. Identify patterns in the job-search strategies used by unemployed individuals.
3. Explore how available demographic and employment-related characteristics relate to unemployment duration.
4. Compare Pandas and PySpark in terms of processing time, memory usage, and scalability.

## Dataset

- **Source:** Statistics Canada
- **Dataset:** Labour Force Survey (LFS) Public Use Microdata File
- **Planned period:** January 2022 – August 2026
- **Primary outcome variable:** `DURUNEMP`

Dataset availability, variable definitions, and monthly consistency will be verified against official documentation before analysis.

## Technologies

- Python
- Pandas
- PySpark
- Jupyter Notebook / Google Colab
- Matplotlib
- Seaborn
- Statistical analysis and machine learning libraries

## Repository Structure

```text
data/           Raw and processed datasets
notebooks/      Jupyter and Colab notebooks
src/            Reusable Python scripts
visualizations/ Project charts and graphs
benchmarks/     Performance comparison results
docs/           Project documentation
results/        Final analysis outputs
```

## Methodology

- Data collection and validation
- Data cleaning and preprocessing
- Exploratory data analysis
- Statistical analysis and modeling
- Job-search strategy pattern exploration
- Pandas vs. PySpark scalability benchmarking

## Important Note

This project studies associations, not causal effects. Unemployment duration represents the reported duration of an ongoing unemployment spell at the time of the survey interview, not the time until someone finds a job.

Large datasets will be maintained separately from this GitHub repository.

## Authors

- Bhargav Manne
- Obianuju Maryann Anaebo

## Project Status

In progress.
