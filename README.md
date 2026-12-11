# Road Injury Risk Analysis with PySpark

Analyzing patterns and risk factors of road-traffic injuries in Thailand (2018–2024) with PySpark on Databricks, answering three questions:

1. How do injuries vary by region, province, age group and vehicle type?
2. How do the "7 dangerous days" holiday periods (New Year and Songkran) compare with normal days?
3. Which risk factors tend to occur together, and how long do patients take to reach hospital?

Course project for **CS346 Big Data Applications and Analytics**, Thammasat University ([Semester / Year]). Team of 5 (Group G3).

## My Role: Data Preparation and Performance Experiment

My work is in **Sections B-2, B-3 and Part D** of the notebook.

- **B-2, B-3:** converted the cleaned dataset into CSV and year-partitioned Parquet (2,999,536 rows each)
- **Part D:** designed and ran a performance experiment comparing read times of CSV and Parquet (5 timed runs)
- Set up the structure of the team's combined notebook and compiled the presentation slides

## Data

- **Source:** [Injury Surveillance (IS) system – road traffic injuries](https://opendata.ddc.moph.go.th/dataset/dip-is), Division of Injury Prevention, Department of Disease Control, Thailand
- **License:** CC-BY
- **Size:** 9 CSV files, 2018–2024 (B.E. 2561–2567), 623.8 MB, 2,999,536 rows
- **Unit:** one row per injured person treated at a sentinel hospital (not every hospital in the country); no names, ID numbers or addresses
- **Downloaded:** 15 November 2026. The department may revise past data, so newer downloads can differ slightly in row count.
- **Severe case:** admitted to hospital or deceased (same definition as the CS345 project)

The raw data is not included in this repository because of its size. Download it from the link above.

## Performance Experiment: CSV vs Parquet

| Metric | Result |
|---|---|
| Query speed | Parquet ~1.2× faster than CSV in every run |
| Storage size | Parquet 6.4× smaller |
| Data read | Parquet read ~6× less data |

- **Partition pruning:** `explain` plans confirmed that the Parquet version skipped partitions for years not used in a query.
- **Why only 20–25% faster:** serverless compute adds a fixed overhead of about 1.5 seconds per query. At this data size, that overhead dominates, so Parquet's advantage shows up much more in size and data read than in wall-clock time.

## Team Findings

- **82.6%** of injured people were on motorcycles.
- Patients aged **60+** had the highest severity rate at **37.4%**.
- During the "7 dangerous days," injuries per day were about **1.8×** those of normal days.

## Limitations

- All findings are associations, not causes.
- Data covers sentinel hospitals only, not the whole country.
- 7,109 possible duplicate rows (0.24%) were kept because the data has no patient ID to confirm true duplicates.
- Running times vary between runs because Databricks Free Edition (serverless) does not allow choosing cluster size.

## Tools

PySpark, Databricks (serverless, Spark 4.2.0), Parquet, Delta Lake

## Files

The notebook, report and slides are in Thai.

- `CS346_G3_Notebook.ipynb` – full team notebook (Parts 0, A–E) with all outputs saved, so it can be reviewed without rerunning
- `README_TH.pdf` – original team README in Thai, with full setup and rerun instructions for Databricks
- `[report].pdf` – project report
- `[slides].pdf` – project presentation
