# NYC Taxi Cloud Analytics — PySpark on EMR vs Amazon Athena

Analysed **35,541,024 New York City yellow taxi trips** from 2023 across two architecturally different cloud platforms, and benchmarked them on runtime, bytes scanned, cost, setup effort and code volume.

The question behind it: can distributed cloud analytics surface useful operational patterns in large-scale taxi data — and which execution model is the right one for the job?

---

## Headline results

| | PySpark on EMR | Amazon Athena |
|---|---|---|
| Analytical stage runtime | 223.4 s | **34.37 s** (6.5× faster) |
| Cost as incurred | $1.6440 | **$0.0033** (492× cheaper) |
| Cost, compute only | $0.0765 | **$0.0033** (23× cheaper) |
| Setup | 13 infrastructure decisions, 4 min 33 s boot | 3 DDL statements |
| Lines of code | 337 | ~122 |

**The finding that mattered most:** the EMR cluster was billed for **2 h 17 min** but performed only **6 min 23 s** of actual computation — a **21.5:1 idle-to-compute ratio**. Over 95% of cluster spend went to booting, waiting, uploading and debugging. In a provisioned cloud model, most of the money goes to waiting, not computing.

**Storage design beat engine choice.** Columnar Parquet scanned **25.3× fewer bytes** than row-oriented CSV for an identical query, and partition pruning cut a further **12.1×**. Both are free — no change to query logic or compute configuration.

---

## Analytical findings

- **Demand is single-peaked, not double-peaked.** Trips rise almost monotonically from a 04:00 trough (180,747) to an 18:00 peak (2,518,010) — a **13.9:1 ratio**. The morning commute is only an inflection, not a second peak.
- **Revenue concentrates far more sharply than volume.** JFK Airport produced **$153.1M from 1.88M trips**; Upper East Side South had comparable volume (1.70M trips) but returned **$35.1M** — under a quarter as much.
- **Fare-per-mile inverts that ranking.** Airports are the *cheapest* per mile ($5.29, $4.88) despite the highest fares per trip, because they are long motorway runs. Dense Manhattan zones charge $7.90–$9.31 per mile on short congested trips. Fare-per-mile is a proxy for congestion, not value.
- **Group-relative anomaly detection flagged 1,761,947 trips (4.958%)** as fare-per-mile outliers — close to the ~4.7% a 1.5×IQR fence predicts, with the overshoot explained by right-skew. Airports had the *highest* anomaly rates (JFK 7.84%) not because they are expensive, but because their fare distribution is unusually wide.

---

## Why this needed distributed processing

Beyond raw volume, three properties pushed this out of single-machine territory:

- **Schema drift across files.** `passenger_count` is INT64 in some monthly files and DOUBLE in others. Reading all twelve through a wildcard fails at the Parquet decode layer, below where a cast can intervene — disabling the vectorized reader doesn't help. Resolved architecturally by reading each month individually and standardising at the Catalyst layer before `unionByName`.
- **Group-relative computation.** Anomaly bounds are computed independently for each of ~6,360 pickup-zone × hour cohorts, then joined back against all 35.5M trips. A two-pass, shuffle-heavy workload.
- **Ranking within partitions.** Window functions over month require a second shuffle on a different partition key.

---

## Architecture

Medallion layout in Amazon S3:

| Layer | Contents | Size |
|---|---|---|
| Bronze | 12 raw monthly Parquet files, unmodified | 606.3 MB |
| Silver | Cleaned, type-standardised, feature-engineered, partitioned by month | 1,011.2 MB |
| Gold | Four analytical output tables | 29.3 MB |

Solution A (PySpark on EMR) produced the silver layer; Solution B (Athena) queried it in place via an external table. Both engines independently returned the same cleaned record count (35,541,024), confirming they worked on identical data.

---

## Cross-engine correctness

Three of four analyses matched exactly — including window-function revenue ranking agreeing to floating-point representation ($577,586.4199999985 on both engines).

The one divergence was anomaly count: **1,761,947 (Spark) vs 1,756,378 (Athena)**, a 0.316% relative difference. PySpark's `percentile_approx()` and Presto's `approx_percentile()` use different approximate-quantile algorithms, so quartile boundaries differ slightly per group and boundary-adjacent trips get reclassified. Within tolerance for an approximate method — but a real caution for any pipeline planning to swap engines.

---

## Repository contents

```
src/pyspark/
  clean_and_engineer.py        Stage 1: ingestion, cleaning, feature engineering
  aggregate_and_analyze.py     Stage 2: aggregation, window ranking, anomaly detection
  show_gold_tables.py          Utility: read back gold tables
  export_gold_to_csv.py        Utility: export gold tables as single CSVs
src/athena/
  athena_solution_b.sql        All DDL and analytical queries
outputs/                       Gold tables as CSV
figures/make_figures.py        Generates every chart in the report
docs/                          Captured Spark physical plan
screenshots/                   Execution evidence
report/                        Full write-up
```

Raw Parquet source files are not checked in — too large for GitHub, and freely available from the source below.

---

## Data

2023 Yellow Taxi Trip Records, NYC Taxi and Limousine Commission, via NYC Open Data (dataset `4b4i-vvec`), plus the TLC taxi zone lookup table.

## Stack

PySpark 3.5.6 · Amazon EMR 7.13.0 · Amazon Athena (Presto/Trino) · Amazon S3 · AWS Glue Data Catalog · Apache Parquet · Python

---

## Conclusion

Athena won on every quantitative dimension — but that framing misses the point. Solution B was only possible because Solution A first reconciled twelve mismatched schemas, derived the analytical columns and wrote a partitioned columnar layer. The right answer is a division of labour: **imperative cluster processing for ingesting and transforming messy data, serverless SQL for querying it once it's clean.**

---

*University group project (IST3134 Big Data Analytics in the Cloud, Sunway University, 2026). Two contributors. My contribution: performance and cost measurement, all figures and charts, report writing, repository documentation, and support on the PySpark, EMR and Athena implementation.*
