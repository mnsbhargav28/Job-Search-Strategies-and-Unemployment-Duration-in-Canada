# Data dictionary

**Project:** Job-Search Strategies and Unemployment Duration in Canada

Source: Statistics Canada LFS PUMF, catalogue 71M0001X. This dictionary documents the 27 selected source fields, 29 cleaned columns and five additional analytical features. Codes are taken from the supplied LFS codebook and the implemented cleaning and feature-engineering notebooks, not inferred from variable abbreviations.

## 1. Selected source variables

| Original LFS field | Project column | Meaning / retained coding | Cleaned type |
|---|---|---|---|
| REC_NUM | Record_ID | Record order within a monthly file; not a person identifier | uint32 |
| SURVYEAR | Survey_Year | Survey year 2022–2026 | uint16 |
| SURVMNTH | Survey_Month | Calendar month 1–12 | uint8 |
| LFSSTAT | Labour_Force_Status | Status 3 = unemployed (only retained code) | uint8 |
| FLOWUNEM | Unemployment_Category | Unemployment flow category, retained codes 2–7 | uint8 |
| PROV | Province | Province code (see below) | uint8 |
| CMA | CMA | Nine largest census metropolitan areas; 0 = other CMA or non-CMA | uint8 |
| AGE_12 | Age_Group | Twelve coded age groups, 1–12 | uint8 |
| GENDER | Gender | Gender: 1 Men+, 2 Women+ | uint8 |
| MARSTAT | Marital_Status | 1 married, 2 common-law, 3 widowed, 4 separated, 5 divorced, 6 single/never married | uint8 |
| EDUC | Education_Level | Highest educational attainment, codes 0–6 | uint8 |
| IMMIG | Immigration_Status | 1 landed immigrant ≤10 years earlier; 2 >10 years; 3 non-immigrant | uint8 |
| EVERWORK | Ever_Worked | 1 worked within last year; 2 worked more than a year ago; 3 never worked | uint8 |
| FTPTLAST | Previous_Job_Type | 1 full-time (≥30 hours); 2 part-time (<30 hours); null if not applicable | UInt8 |
| DURUNEMP | Duration_Unemployed | Observed unemployment duration in weeks, 1–99 | uint8 |
| DURJLESS | Duration_Jobless | Joblessness duration in **months**, 1–240; null for new entrants in sample | UInt8 |
| UNEMFTPT | Job_Type_Sought | 1 full-time, 2 part-time (eligible sample); source also has 3 future starts | uint8 |
| AVAILABL | Availability | 1 not available, 2 available during reference week | uint8 |
| PRIORACT | Prior_Activity | 0 other, 1 working, 2 managing a home, 3 going to school | uint8 |
| LKPUBAG | Search_Public_Agency | Recorded use of public employment agency | uint8 |
| LKEMPLOY | Search_Employer | Recorded direct employer contact | uint8 |
| LKRELS | Search_Relatives_Friends | Recorded contact with friends or relatives | uint8 |
| LKATADS | Search_Look_Ads | Recorded looking at job advertisements | uint8 |
| LKANSADS | Search_Answer_Place_Ads | Recorded answering or placing advertisements | uint8 |
| LKOTHERN | Search_Other | Recorded other search methods | uint8 |
| YNOLOOK | Reason_Not_Searching | Inapplicable for all eligible records; removed from cleaned file | Removed |
| FINALWT | Survey_Weight | Standard final survey weight, documented integer range 1–99,999 | uint32 |

Capitalized `UInt8` denotes Pandas' nullable integer type. Original search-method fields use 1 for affirmative and blank for not applicable. The cleaned indicator uses 0 for **not recorded affirmative** within the eligible search population; it is not an explicit negative survey response. A person can report multiple methods. All 538,734 affirmative selections were preserved.

## 2. Category lookup

### Labour force status

| Code | Label |
|---:|---|
| 1 | Employed, at work |
| 2 | Employed, absent from work |
| 3 | Unemployed |
| 4 | Not in labour force |

### Unemployment flow (FLOWUNEM)

| Code | Meaning | Eligible? |
|---:|---|---|
| 1 | Job losers, temporary layoff | No |
| 2 | Job losers, permanent layoff | Yes |
| 3 | Job leavers | Yes |
| 4 | Job leavers/losers (status unknown), worked more than 1 year ago | Yes |
| 5 | New entrants | Yes |
| 6 | Re-entrants, worked 1 year ago or less | Yes |
| 7 | Re-entrants, worked more than 1 year ago | Yes |
| 8 | Future starts | No |

### Province (PROV) and CMA

| PROV code | Province | CMA code | Metropolitan area |
|---:|---|---:|---|
| 10 | Newfoundland and Labrador | 0 | Other CMA or non-CMA |
| 11 | Prince Edward Island | 1 | Québec |
| 12 | Nova Scotia | 2 | Montréal |
| 13 | New Brunswick | 3 | Ottawa–Gatineau (Ontario part) |
| 24 | Quebec | 4 | Toronto |
| 35 | Ontario | 5 | Hamilton |
| 46 | Manitoba | 6 | Winnipeg |
| 47 | Saskatchewan | 7 | Calgary |
| 48 | Alberta | 8 | Edmonton |
| 59 | British Columbia | 9 | Vancouver |

These columns have separate code systems; the table layout does not imply correspondence between adjacent values.

### Age and education

| AGE_12 | Age (years) | EDUC | Highest attainment |
|---:|---|---:|---|
| 1 | 15–19 | 0 | 0–8 years |
| 2 | 20–24 | 1 | Some high school |
| 3 | 25–29 | 2 | High school graduate |
| 4 | 30–34 | 3 | Some postsecondary |
| 5 | 35–39 | 4 | Postsecondary certificate or diploma |
| 6 | 40–44 | 5 | Bachelor's degree |
| 7 | 45–49 | 6 | Above bachelor's degree |
| 8 | 50–54 | | |
| 9 | 55–59 | | |
| 10 | 60–64 | | |
| 11 | 65–69 | | |
| 12 | 70+ | | |

Age and education codes are independent.

## 3. Derived cleaning columns (Notebook 02)

| Column | Type | Definition / caution |
|---|---|---|
| Duration_Unemployed_At_99 | int8 | 1 when observed duration equals 99 weeks; 0 otherwise. Boundary flag, not confirmed censoring flag; outcome-derived |
| Duration_Jobless_Missing | int8 | 1 for structurally missing joblessness duration, otherwise 0 |
| Previous_Job_Type_Missing | int8 | 1 for missing previous job type, otherwise 0 |

Output: 27 selected original fields − 1 inapplicable field + 3 flags = **29 columns**.

Remaining missing values are intentional: 35,221 in Duration_Jobless and 95,475 in Previous_Job_Type. Both null indicators are deterministic functions of unemployment category in the analytical sample and are redundant with a complete encoding of that category.

## 4. Analytical features (Notebook 03)

| Column | Type | Definition / allowed values |
|---|---|---|
| Search_Method_Count | uint8 | Sum of six binary search flags, 1–6 |
| Search_Pattern | uint8 | Six-bit mask; each method has a different bit weight; 1–63 observed |
| Survey_Period | datetime | First day of survey reference month |
| Age_Band | ordered category | 15–24, 25–44, 45–64, 65+ |
| Duration_Band | ordered category | 1–4, 5–13, 14–26, 27–52, 53–99 observed weeks |

Search_Pattern bit weights: public agency = 1, employer = 2, relatives/friends = 4, look at ads = 8, answer/place ads = 16, other = 32. For example, looking at ads and employer contact produces 8 + 2 = 10. This is a nominal identifier, not a measure of search intensity.

Output: 29 cleaned columns + 5 engineered features = **34 columns**.

`Duration_Band` and `Duration_Unemployed_At_99` are derived from the outcome; they must not be used as predictors of unemployment duration. Record identifiers are not explanatory features. The six individual methods and their total count are redundant if used jointly.

## 5. Cluster output (Notebook 05)

Cluster_ID (1 or 2) is assigned to each six-bit search pattern in the saved cluster mapping, not added to the feature Parquet by Notebook 05. Medoid_Strategy describes the actual representative combination. Cluster IDs are nominal labels; neither cluster is an official Statistics Canada classification or a ranking of effectiveness.

## 6. Sources and use

- [Statistics Canada LFS PUMF catalogue](https://www150.statcan.gc.ca/n1/pub/71m0001x/71m0001x2021001-eng.htm)
- Supplied LFS codebook: `LFS_PUMF_EPA_FGMD_codebook.csv`; the project uses the formatted Excel copy during Notebook 01.
- [Methodology](methodology.md) · [Limitations](limitations.md) · [Reproducibility](reproducibility.md)

The codebook supports the recorded ranges and categories, but detailed upper-bound coding and survey-weight scaling guidance were not established in this project. The dictionary does not assert independent verification against each monthly codebook edition.
