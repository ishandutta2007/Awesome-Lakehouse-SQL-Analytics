# Awesome-Lakehouse-SQL-Analytics

# Top Lakehouse SQL Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud Data Warehouses, Lakehouse Query Engines & Self-Hosted Analytics Stacks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Lakehouse SQL Analytics**. These tools let analysts query data directly in open table formats—Apache Iceberg, Delta Lake, Parquet—without loading it into a proprietary warehouse, combining the scale of data lakes with the SQL semantics and performance of a warehouse.

**Examples** include Databricks SQL, Snowflake, Google BigQuery, Amazon Redshift, ClickHouse Cloud, Firebolt, Starburst Galaxy, Dremio, MotherDuck, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the query engine and table format layers**. **Trino** is the open-source distributed SQL engine behind Starburst Galaxy—querying Iceberg, Hive, and relational sources without data movement . **Apache Iceberg** has become the de facto open table format, with Trino, Spark, and DuckDB all supporting it . **DuckDB** provides embedded analytical SQL for local files, with MotherDuck extending it to the cloud . The gap versus SaaS is **managed infrastructure and proprietary optimizations**—Databricks Photon, Snowflake's virtual warehouses, and BigQuery's serverless slots deliver performance and operational simplicity that self-hosted engines require you to assemble.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks SQL](https://www.databricks.com/)**  
  **Serverless SQL warehouse on the lakehouse**—queries Delta Lake and Iceberg tables with Photon vectorized engine. **Cost visibility**: `system.billing.attributed_cost` estimates each query's share of warehouse spend—but **does not meter individual queries**; it splits billed usage proportionally by task execution time . **Unattributed time** (warehouse ready but idle) is excluded from query costs but still billed—sum of query costs is **less than or equal to total warehouse usage** . **Best for**: teams already on Databricks wanting SQL analytics on lakehouse data with query-level cost attribution.

- **[Snowflake](https://www.snowflake.com/)**  
  **Multi-cluster cloud data warehouse with consumption-based credit pricing**—**Standard $2.00/credit**, **Enterprise $3.00/credit**, **Business Critical $4.00/credit** in AWS US East . **Virtual warehouses** consume credits by size while running—billing per second with a **one-minute minimum** each time a warehouse starts or resumes . **Serverless features** (Snowpipe, automatic clustering) burn credits on Snowflake-managed compute; **AI Features bill in separate AI Credits** ($2.00 global, $2.20 regional) that do **not** receive capacity discounts . **Storage**: **$23/TB/month** in US East . **Best for**: enterprises wanting a mature cloud warehouse with broad SQL support and separate AI compute billing.

- **[Google BigQuery](https://cloud.google.com/bigquery/pricing)**  
  **Serverless data warehouse with two compute pricing models**—**On-demand (per TiB)**: **$6.25/TiB** after **first 1 TiB/month free** per account; you pay for **bytes processed by columns selected** . **Capacity (per slot-hour)**: **Standard $0.04/slot-hour** (no commitment), **Enterprise $0.06/slot-hour**, **Enterprise Plus $0.10/slot-hour**—with 1-year and 3-year committed use discounts . **Billing**: per second with **1-minute minimum** by default; **fluid scaling** opts into per-second billing with no minimum . **Critical**: on-demand charges apply even with `LIMIT`—you pay for all columns scanned . **Best for**: GCP-native teams wanting serverless SQL with columnar pricing and slot-based capacity options.

- **[Amazon Redshift](https://aws.amazon.com/redshift/pricing/)**  
  **Provisioned and Serverless data warehouse**—**Provisioned from $0.543/hour**; **Serverless from $1.50/hour** (RPU-hour, **60-second minimum**) . **Redshift Serverless**: scales automatically, shuts down when idle—**no charge for idle time**; **Serverless Reservations** reduce compute costs up to **45% (3-year)** or **24% (1-year)** . **Spectrum**: query S3 directly at **$5/TB scanned** (CNY 35.74/TB in China regions) . **RA3 clusters**: separate compute and managed storage—storage billed at RMS rates, manual snapshots at S3 rates . **Best for**: AWS-native teams wanting a warehouse with provisioned or serverless options and S3 federation.

- **[ClickHouse Cloud](https://clickhouse.com/pricing)**  
  **Columnar OLAP database with per-unit compute pricing**—**Basic $0.2181/unit-hour** (up to 1 TB storage, 8–12 GiB RAM), **Scale $0.2985/unit-hour** (unlimited storage, compute-compute separation), **Enterprise $0.3903/unit-hour** (private regions) . **One compute unit = 8 GiB RAM + 2 vCPU**—billed per minute . **Storage**: **$25.30/TB-month** (compressed size—analytical data compresses ~10×, so 1 TB raw ≈ 100 GB billed) . **Scale-to-zero**: compute scales to zero after inactivity—**no charge until next query** . **Best for**: teams wanting high-performance columnar analytics with scale-to-zero compute and compression-based storage.

- **[Firebolt](https://www.firebolt.io/)**  
  **Cloud data warehouse with per-second compute billing**—**Storage $27.07/TiB-month** (US East, S3 costs only) . **Compute**: **Storage-optimized** for production (default), **Compute-optimized** ~2× cheaper for dev/test—**FBU pricing $0.23/FBU/hr (Standard US)** to **$0.42/FBU/hr (Enterprise non-US)** . **Per-second billing** only while engines run—**engines stop after idle**. **Firebolt Core**: **forever-free self-hosted edition** with the **same query engine** as the managed service—no handicaps, no limitations, not for building a competing hosted SaaS . **Best for**: teams wanting low-latency analytics with per-second compute billing and a free self-hosted path.

- **[Starburst Galaxy](https://www.starburst.io/)**  
  **Managed Trino platform**—queries cloud data without moving it . **Credit-based pricing**: **Pro from $0.50/credit**, **Enterprise from $0.75/credit**, **Mission-Critical from $1.00/credit** . **Credit consumption is the same across tiers**—price per credit varies by tier . **Worked example**: a 2-cluster worker uses **12 credits/hour** in all tiers—Pro $6/hr, Enterprise $9/hr, Mission-Critical $12/hr . **Enterprise** adds ABAC, SCIM, AWS PrivateLink, AIDA (token usage billed separately) . **Best for**: teams wanting managed Trino with credit-based pricing and lakehouse federation.

- **[Dremio](https://www.dremio.com/)**  
  **Lakehouse query engine with Reflections for acceleration**—**Dremio Cloud $0.20/DCU** (Dremio Compute Unit), **per-second billing with 60-second minimum** . **Engine sizes**: XSmall (32 DCU/hr, **$6.40/hr**), Medium (128 DCU/hr, **$25.60/hr**), 3XLarge (2,048 DCU/hr, **$409.60/hr**) . **Storage**: **$23/TB-month** for Dremio-hosted project storage; **bring your own S3 bucket—Dremio charges nothing for storage** . **Critical cost lever**: **auto-stop window defaults to 2 hours**—a Medium engine idle for 2 hours after an 8-hour workday bills **$51.20 of idle time**; **change this first** . **Best for**: teams wanting a lakehouse engine with Reflections acceleration and BYO-storage flexibility.

- **[MotherDuck](https://motherduck.com/)**  
  **Serverless cloud DuckDB with hybrid local/cloud execution**—**Lite $0** (3 users, 10 GB storage, 10 Pulse CU-hours/month) . **Business $250/month + usage**: **Pulse $0.60/CU-hour** (ad hoc, 1-second cooldown), **Standard $2.40/hr** (dbt, 1-minute cooldown), **Jumbo $4.80/hr**, **Mega $12/hr**, **Giga $24/hr** . **Storage $0.04/GB-month**—**7-day failsafe** keeps deleted data on the bill for a week . **Critical billing trap**: **cooldown time is billed**—five 30-second queries on Standard bill **210 seconds** (150s queries + 100ms startup + **60s cooldown**), ~$0.14 . A 5-minute Giga job bills **15 minutes** ($6 instead of $2) unless you shorten the cooldown or call `SHUTDOWN` (still 1-minute minimum) . **Best for**: teams wanting DuckDB's analytical performance with cloud collaboration and per-second Duckling billing.

## Open-Source GitHub Projects

- **[Trino](https://github.com/trinodb/trino)**  
  **Open-source distributed SQL query engine**—queries Iceberg, Hive, relational databases, and lakehouse data without moving it . **The engine behind Starburst Galaxy**—Galaxy adds managed operations, credit pricing, and enterprise features like ABAC and PrivateLink . **Architecture**: coordinator plans queries; workers execute fragments in parallel; Iceberg connector reads Parquet data from object storage . **Best for**: teams wanting a proven open-source SQL engine for lakehouse federation—accepting cluster management and tuning.

- **[Apache Iceberg](https://github.com/apache/iceberg)**  
  **Open table format for huge analytic tables**—has become the **de facto lakehouse standard**, with community and open-source support significantly larger than Delta Lake or Apache Hudi . **Specifications**: tabular format, indexes and statistics, REST catalog API, and views—enabling interoperability with Trino, Spark, and DuckDB . **Best for**: teams wanting an open table format that avoids vendor lock-in across query engines.

- **[DuckDB](https://github.com/duckdb/duckdb)**  
  **Embedded, in-process analytical SQL database**—MIT licensed, reads Parquet/CSV/JSON directly, columnar storage . **MotherDuck** extends DuckDB to the cloud with hybrid execution . **Best for**: local analytics on files without a server—and as the foundation for MotherDuck cloud workflows.

### Additional Strong Open-Source Options

- **Apache Spark** — Open-source distributed processing engine—batch, streaming, SQL, and ML. **Best for**: large-scale ETL and lakehouse processing alongside Trino for interactive queries.
- **Project Nessie** — Open-source Iceberg catalog with Git-like branching and merging. **Best for**: teams wanting versioned lakehouse data with branch-based workflows.
- **Lakekeeper** — Open-source Iceberg REST catalog implementation—used in production lakehouse stacks for catalog management and permissions . **Best for**: teams wanting an open-source Iceberg catalog.

**Frameworks for building custom systems**: For **open-source lakehouse SQL federation**, **Trino** queries Iceberg, Hive, and relational sources without data movement—the engine behind Starburst Galaxy . For **an open table format with broad engine support**, **Apache Iceberg** has become the de facto standard with REST catalog and view specifications . For **local analytical SQL on files**, **DuckDB** provides embedded performance—with **MotherDuck** extending it to the cloud . For **managed Trino with credit pricing**, **Starburst Galaxy** offers Pro at **$0.50/credit** and Enterprise at **$0.75/credit** . For **a free self-hosted path**, **Firebolt Core** provides the **same query engine** as Firebolt's managed service—forever free, no handicaps . **No open-source project matches Databricks Photon's vectorized Spark performance** or **Snowflake's multi-cluster virtual warehouse elasticity**—those are proprietary platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Query cost attribution is an estimate, not a meter**: Databricks does **not meter individual queries**—`system.billing.attributed_cost` splits warehouse billed usage proportionally by task execution time . **Unattributed time** (warehouse ready but idle) is excluded from query costs but still billed—sum of query costs is **less than or equal to total warehouse usage** . The same query can have a different attributed cost on a different day depending on what else ran concurrently .
- **MotherDuck bills cooldown time**: Duckling billing includes **startup and cooldown**—five 30-second queries on Standard bill **210 seconds** (150s queries + 100ms startup + **60s cooldown**) . A 5-minute Giga job bills **15 minutes** ($6 instead of $2) unless you shorten the cooldown (minimum 1 minute) or call `SHUTDOWN` (still 1-minute minimum) .
- **Dremio's default auto-stop window is 2 hours**: A Medium engine running 8 hours/day for 22 working days bills **$4,505.60/month**—but with the default 2-hour auto-stop, every working day can end with **$51.20 of idle time** . **Change the auto-stop timer first** before optimizing anything else .
- **BigQuery on-demand charges apply even with LIMIT**: You pay for **all columns scanned**—`LIMIT` does not reduce bytes processed . Partitioning and clustering are the primary cost controls . **First 1 TiB/month is free per account**—not per project .
- **ClickHouse storage is billed on compressed size**: Analytical data compresses ~10×—**1 TB raw data bills as ~100 GB** . **Compute units are 8 GiB RAM + 2 vCPU**—billed per minute . **Scale-to-zero** means idle services incur no compute charges—only storage .
- **Firebolt Core is free forever—with one restriction**: It cannot be used to build a **hosted SaaS solution that competes with Firebolt's managed service** . The query engine is the **same** as the managed version—no handicaps or limitations .
- **Snowflake AI Credits do not receive capacity discounts**: AI features bill in **separate AI Credits** ($2.00 global, $2.20 regional) that are **not discounted** by capacity contracts . Serverless features and cloud services burn platform credits on their own meters .

---

**Made for data engineers, analytics architects, and platform teams evaluating lakehouse SQL analytics and open-source query infrastructure.**  
Let's make lakehouse choices more open, cost-aware, and honestly scoped.
