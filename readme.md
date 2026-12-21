# Orders Lakehouse Pipeline: Medallion ETL on Databricks

An end-to-end lakehouse pipeline that turns raw CSV order files into clean, governed reporting tables using the **Bronze / Silver / Gold (medallion) architecture** on Databricks.

**Tech:** Databricks · Spark SQL · Delta Lake · Unity Catalog · Lakeflow Jobs (serverless)

---

## Architecture

```mermaid
flowchart LR
    A[CSV order files<br/>Unity Catalog volume] -->|COPY INTO| B[Bronze<br/>raw rows + source file name]
    B --> C[Silver<br/>typed, deduplicated, standardized]
    C -->|fails a rule| Q[Quarantine<br/>bad rows + reject reason]
    C --> G[Gold<br/>daily revenue · product performance · country KPIs]
```

| Layer | What it holds | Why |
|---|---|---|
| **Bronze** | Raw order rows exactly as they arrived, plus the source file name | Full history and file-level lineage; Silver and Gold can be rebuilt without re-ingesting files |
| **Silver** | Cleaned rows: type-validated, deduplicated, standardized values | One trusted version of each order |
| **Quarantine** | Rows that failed a data-quality rule, with the reason | Bad data is set aside for review, never silently dropped |
| **Gold** | Reporting tables: daily revenue, product performance, country KPIs | Fast, consistent tables for dashboards and analysis |

## Key features

- **Idempotent, incremental loading:** `COPY INTO` tracks which files it has already loaded and skips them, so reruns and retries never create duplicate rows.
- **File-level lineage:** every Bronze row records the file it came from, so any value in a report can be traced back to its source file.
- **Data-quality rules with quarantine:** Silver applies type validation, deduplication and value standardization. In a test run, **54 of 650 records** were routed to the quarantine table with reject reasons.
- **Automated orchestration:** a Lakeflow job runs three dependent tasks (Bronze → Silver → Gold). It starts automatically when a new file lands, queues runs that overlap, and sends an alert on failure.
- **Governance with Unity Catalog:** all tables and the landing volume live under `workspace.orders_project`.

## Repository contents

| File | Purpose |
|---|---|
| `00_Setup.ipynb` | Creates the `orders_project` schema and the `raw` volume, and previews the incoming CSV files |
| `01_Bronze.ipynb` | Loads new CSV files into the Bronze Delta table with `COPY INTO`, capturing the source file name |
| `02_Silver.ipynb` | Applies data-quality rules, writes valid rows to Silver and failed rows to the quarantine table |
| `03_Gold.ipynb` | Builds the Gold reporting tables |
| `job.yml` | Lakeflow job definition: three dependent tasks, file-arrival trigger, failure alert |

## How to run it

1. **Set up:** run `00_Setup` to create the schema `workspace.orders_project` and the volume `workspace.orders_project.raw`.
2. **Add data:** upload order CSV files to `/Volumes/workspace/orders_project/raw/`.
3. **Run the pipeline:** either run `01_Bronze`, `02_Silver` and `03_Gold` in order, or create the job from `job.yml` (update the notebook paths and alert email for your workspace) and let the file-arrival trigger start it.
4. **Explore:** query the Gold tables, or the quarantine table to see which records were rejected and why.

## What I'd add next

- Switch ingestion to **Auto Loader** for much larger file volumes
- Use **MERGE** to update Silver and Gold incrementally instead of rebuilding them
- Move the quality rules into **Lakeflow Declarative Pipelines expectations**
- Add a small dashboard tracking quarantine volume over time

---

Built by **Jay Parikh** · [LinkedIn](https://linkedin.com/in/jay-parikh-491204232) · [GitHub](https://github.com/JayParikh39)