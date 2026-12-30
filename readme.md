# Orders Lakehouse Pipeline: Medallion ETL on Databricks

An end-to-end lakehouse pipeline that turns raw CSV order files into clean, governed reporting tables using the **Bronze / Silver / Gold (medallion) architecture** on Databricks.

**Tech:** Databricks · Spark SQL · Delta Lake · Unity Catalog · Lakeflow Jobs (serverless) · AI/BI Dashboards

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

## Dashboard

![Orders Lakehouse dashboard](dashboard.png)

A Databricks AI/BI dashboard built on the Gold and quarantine tables shows how the business is doing and how clean the data is:

- **KPIs:** total revenue ($62,012.50), total orders (442), average order value ($140.30), and the share of records passing quality checks (91.7%)
- **Daily revenue** from November 1 to December 20, 2026
- **Revenue by product** (coloured by category) and **revenue by country**
- **Quarantined records by reject reason:** invalid order date (19), missing customer ID (18), non-positive quantity (11), missing unit price (6)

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
| `*.lvdash.json` | The AI/BI dashboard definition |
| `dashboard.png` | Screenshot of the dashboard |

## How to run it

1. **Set up:** run `00_Setup` to create the schema `workspace.orders_project` and the volume `workspace.orders_project.raw`.
2. **Add data:** upload order CSV files to `/Volumes/workspace/orders_project/raw/`.
3. **Run the pipeline:** either run `01_Bronze`, `02_Silver` and `03_Gold` in order, or create the job from `job.yml` (update the notebook paths and alert email for your workspace) and let the file-arrival trigger start it.
4. **Explore:** open the dashboard (import the `.lvdash.json` file), or query the Gold and quarantine tables directly.

## What I'd add next

- Switch ingestion to **Auto Loader** for much larger file volumes
- Use **MERGE** to update Silver and Gold incrementally instead of rebuilding them
- Move the quality rules into **Lakeflow Declarative Pipelines expectations**
- Track quarantine volume over time to spot data-quality trends

---

Built by **Jay Parikh** · [LinkedIn](https://linkedin.com/in/jay-parikh-491204232) · [GitHub](https://github.com/JayParikh39)
