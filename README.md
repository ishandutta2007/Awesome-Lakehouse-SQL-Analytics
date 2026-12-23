# Awesome-Lakehouse-SQL-Analytics 🏔️⚡

[![Awesome](https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Lakehouse-SQL-Analytics?style=social)](https://github.com/ishandutta2007/Awesome-Lakehouse-SQL-Analytics/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Lakehouse-SQL-Analytics?style=social)](https://github.com/ishandutta2007/Awesome-Lakehouse-SQL-Analytics/network/members)
[![License](https://img.shields.io/github/license/ishandutta2007/Awesome-Lakehouse-SQL-Analytics?style=flat-square)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-March%202026-blue?style=flat-square)]()
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

![Awesome Lakehouse SQL Analytics Banner](assets/banner.svg)

## Sector Overview & Market Dynamics 📊

The **Lakehouse SQL Analytics** market is estimated at **$15–20B ARR (2025)**, growing at ~25% CAGR as enterprises shift from proprietary warehouses to open table formats (Iceberg, Delta Lake, Hudi). The sector is **moderately concentrated**—the top 5 vendors (Snowflake, Databricks, Google, AWS, Microsoft) capture ~65% of revenue, but open-source engines (Trino, Spark, DuckDB) and specialized OLAP databases (ClickHouse, Firebolt, Apache Druid) create a long tail of viable alternatives, preventing a pure winner-take-all dynamic.

---

## Top Lakehouse SQL Analytics Ecosystem 🏆

**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Cloud Data Warehouses, Lakehouse Query Engines & Self-Hosted Analytics Stacks*

**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Lakehouse SQL Analytics**. These tools let analysts query data directly in open table formats—Apache Iceberg, Delta Lake, Parquet—without loading it into a proprietary warehouse, combining the scale of data lakes with the SQL semantics and performance of a warehouse.

**Examples** include Databricks SQL, Snowflake, Google BigQuery, Amazon Redshift, ClickHouse Cloud, Firebolt, Starburst Galaxy, Dremio, MotherDuck, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the query engine and table format layers**. **Trino** is the open-source distributed SQL engine behind Starburst Galaxy—querying Iceberg, Hive, and relational sources without data movement. **Apache Iceberg** has become the de facto open table format, with Trino, Spark, and DuckDB all supporting it. **DuckDB** provides embedded analytical SQL for local files, with MotherDuck extending it to the cloud. The gap versus SaaS is **managed infrastructure and proprietary optimizations**—Databricks Photon, Snowflake's virtual warehouses, and BigQuery's serverless slots deliver performance and operational simplicity that self-hosted engines require you to assemble.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## SaaS/Hosted Platforms 💰

| Product | Company Size (Valuation/Revenue) | Pricing (Starting Tier) | Free Tier / Trial Limits | Best For |
|---------|----------------------------------|-------------------------|---------------------------|----------|
| **[Snowflake](https://www.snowflake.com/)** | **$52B market cap** (NYSE: SNOW), **$3.4B ARR** (FY2025) | Standard: **$2.00/credit** (AWS US East); Enterprise: $3.00; Business Critical: $4.00 | **30-day trial** with **$400 free credits**; no perpetual free tier | Enterprises wanting mature cloud warehouse with broad SQL support & separate AI compute billing |
| **[Databricks SQL](https://www.databricks.com/)** | **$43B valuation** (2024), **$2.4B+ ARR** (2024) | Serverless SQL Warehouse: **$0.70/DBU/hour** (Pro); **$0.95/DBU/hour** (Enterprise) | **14-day free trial**; **Community Edition** (single-node, 15 GB DBU limit) for learning | Teams on Databricks wanting SQL analytics on lakehouse with query-level cost attribution |
| **[Google BigQuery](https://cloud.google.com/bigquery/pricing)** | **$2.1T market cap** (Alphabet), **$48B+ Cloud revenue** (2024) | On-demand: **$6.25/TiB** processed; Capacity: **$0.04/slot-hour** (Standard, no commitment) | **1 TiB/month free** query processing (per billing account); **$300 free credits** for 90 days new customers | GCP-native teams wanting serverless SQL with columnar pricing & slot-based capacity options |
| **[Amazon Redshift](https://aws.amazon.com/redshift/pricing/)** | **$1.9T market cap** (AWS ~$100B+ ARR), Redshift ~$3B+ ARR | Provisioned: **$0.543/hour** (dc2.large); Serverless: **$1.50/RPU-hour** (60-sec min) | **2-month free trial**: 750 hours/month dc2.large + 50 GB storage; Serverless: **$300 free credits** | AWS-native teams wanting provisioned/serverless options with S3 federation via Spectrum |
| **[ClickHouse Cloud](https://clickhouse.com/pricing)** | **$2B+ valuation** (2024), **$100M+ ARR** | Basic: **$0.2181/unit-hour** (8 GiB RAM, 1 TB storage); Scale: $0.2985; Enterprise: $0.3903 | **$300 free credits** (30 days); **Developer tier**: 1 GB storage free forever | Teams wanting high-performance columnar analytics with scale-to-zero & compression-based storage |
| **[Firebolt](https://www.firebolt.io/)** | **$1.4B valuation** (2023), **$50M+ ARR** | Compute: **$0.23/FBU/hr** (Standard US); Storage: **$27.07/TiB-month** | **30-day free trial** with **$500 credits**; **Firebolt Core**: free forever self-hosted (no SaaS competing) | Teams wanting low-latency analytics with per-second billing & free self-hosted path |
| **[Starburst Galaxy](https://www.starburst.io/)** | **$3.35B valuation** (2022), **$150M+ ARR** | Pro: **$0.50/credit**; Enterprise: $0.75/credit; Mission-Critical: $1.00/credit | **30-day free trial** with **$500 credits** (~1000 credits = ~83 hours on 2-worker cluster) | Teams wanting managed Trino with credit-based pricing & lakehouse federation |
| **[Dremio](https://www.dremio.com/)** | **$2B+ valuation** (2021), **$100M+ ARR** | Cloud: **$0.20/DCU** (per-sec, 60-sec min); Engine: XSmall **$6.40/hr**, Medium **$25.60/hr** | **30-day free trial**; **Community Edition**: free self-hosted (no cloud managed) | Teams wanting lakehouse engine with Reflections acceleration & BYO-storage flexibility |
| **[MotherDuck](https://motherduck.com/)** | **$400M+ valuation** (2024), **$10M+ ARR** | Lite: **$0** (3 users, 10 GB, 10 CU-hr/mo); Business: **$250/mo + usage** (Pulse $0.60/CU-hr) | **Lite plan free forever**: 3 users, 10 GB storage, 10 Pulse CU-hours/month | Teams wanting DuckDB's analytical performance with cloud collaboration & per-second billing |

> **Sorting**: By company valuation/revenue (descending) — Snowflake → Databricks → Google → AWS → ClickHouse → Firebolt → Starburst → Dremio → MotherDuck

---

## Open-Source GitHub Projects ⭐

| Project | Stars | Description |
|---------|-------|-------------|
| **[Trino](https://github.com/trinodb/trino)** | [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social)](https://github.com/trinodb/trino/stargazers) | Open-source distributed SQL query engine—queries Iceberg, Hive, relational databases, and lakehouse data without moving it. The engine behind Starburst Galaxy. |
| **[Apache Iceberg](https://github.com/apache/iceberg)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social)](https://github.com/apache/iceberg/stargazers) | Open table format for huge analytic tables—de facto lakehouse standard with specs for tabular format, indexes, REST catalog API, and views. |
| **[DuckDB](https://github.com/duckdb/duckdb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social)](https://github.com/duckdb/duckdb/stargazers) | Embedded, in-process analytical SQL database—MIT licensed, reads Parquet/CSV/JSON directly, columnar storage. MotherDuck extends it to cloud. |
| **[Apache Spark](https://github.com/apache/spark)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social)](https://github.com/apache/spark/stargazers) | Open-source distributed processing engine—batch, streaming, SQL, and ML. Best for large-scale ETL and lakehouse processing alongside Trino. |
| **[Apache Druid](https://github.com/apache/druid)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/druid?style=social)](https://github.com/apache/druid/stargazers) | Real-time analytical database—sub-second OLAP queries on streaming & batch data. Best for real-time dashboards & high-concurrency analytics. |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social)](https://github.com/ClickHouse/ClickHouse/stargazers) | Columnar OLAP database—fast analytical queries on billions of rows. Best for high-performance self-hosted analytics & log analytics. |
| **[Apache Flink](https://github.com/apache/flink)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social)](https://github.com/apache/flink/stargazers) | Stream processing framework with SQL support—exactly-once, event-time processing. Best for real-time ETL & streaming analytics on lakehouse. |
| **[Project Nessie](https://github.com/projectnessie/nessie)** | [![GitHub Repo stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social)](https://github.com/projectnessie/nessie/stargazers) | Open-source Iceberg catalog with Git-like branching and merging. Best for versioned lakehouse data with branch-based workflows. |
| **[Lakekeeper](https://github.com/lakekeeper/lakekeeper)** | [![GitHub Repo stars](https://img.shields.io/github/stars/lakekeeper/lakekeeper?style=social)](https://github.com/lakekeeper/lakekeeper/stargazers) | Open-source Iceberg REST catalog implementation—used in production for catalog management and permissions. |
| **[Apache Hudi](https://github.com/apache/hudi)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hudi?style=social)](https://github.com/apache/hudi/stargazers) | Open table format with upserts, incremental processing, and time travel. Best for CDC pipelines & near-real-time lakehouse ingestion. |
| **[Delta Lake](https://github.com/delta-io/delta)** | [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social)](https://github.com/delta-io/delta/stargazers) | Open table format with ACID transactions, scalable metadata, and time travel—native to Databricks, supported by Spark/Flink/Trino. |
| **[StarRocks](https://github.com/StarRocks/starrocks)** | [![GitHub Repo stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social)](https://github.com/StarRocks/starrocks/stargazers) | High-performance analytical database—vectorized engine, materialized views, tiered storage. Best for unified OLAP & lakehouse queries. |
| **[Polars](https://github.com/pola-rs/polars)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social)](https://github.com/pola-rs/polars/stargazers) | Fast DataFrame library in Rust with SQL interface—parallel execution, lazy evaluation. Best for Python/Rust analytics on Parquet/Iceberg. |
| **[DataFusion](https://github.com/apache/datafusion)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/datafusion?style=social)](https://github.com/apache/datafusion/stargazers) | Extensible query engine in Rust—Arrow-native, SQL & DataFrame API. Best for embedding analytics in Rust/Python applications. |
| **[Velox](https://github.com/facebookincubator/velox)** | [![GitHub Repo stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social)](https://github.com/facebookincubator/velox/stargazers) | Composable execution engine in C++—used by Presto, Spark, Velox. Best for building custom high-performance query engines. |

> **Sorting**: By GitHub stars (descending) — badges link to each repo's stargazers page

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Query cost attribution is an estimate, not a meter**: Databricks does **not meter individual queries**—`system.billing.attributed_cost` splits warehouse billed usage proportionally by task execution time. **Unattributed time** (warehouse ready but idle) is excluded from query costs but still billed—sum of query costs is **less than or equal to total warehouse usage**. The same query can have a different attributed cost on a different day depending on what else ran concurrently.
- **MotherDuck bills cooldown time**: Duckling billing includes **startup and cooldown**—five 30-second queries on Standard bill **210 seconds** (150s queries + 100ms startup + **60s cooldown**). A 5-minute Giga job bills **15 minutes** ($6 instead of $2) unless you shorten the cooldown (minimum 1 minute) or call `SHUTDOWN` (still 1-minute minimum).
- **Dremio's default auto-stop window is 2 hours**: A Medium engine running 8 hours/day for 22 working days bills **$4,505.60/month**—but with the default 2-hour auto-stop, every working day can end with **$51.20 of idle time**. **Change the auto-stop timer first** before optimizing anything else.
- **BigQuery on-demand charges apply even with LIMIT**: You pay for **all columns scanned**—`LIMIT` does not reduce bytes processed. Partitioning and clustering are the primary cost controls. **First 1 TiB/month is free per account**—not per project.
- **ClickHouse storage is billed on compressed size**: Analytical data compresses ~10×—**1 TB raw data bills as ~100 GB**. **Compute units are 8 GiB RAM + 2 vCPU**—billed per minute. **Scale-to-zero** means idle services incur no compute charges—only storage.
- **Firebolt Core is free forever—with one restriction**: It cannot be used to build a **hosted SaaS solution that competes with Firebolt's managed service**. The query engine is the **same** as the managed version—no handicaps or limitations.
- **Snowflake AI Credits do not receive capacity discounts**: AI features bill in **separate AI Credits** ($2.00 global, $2.20 regional) that are **not discounted** by capacity contracts. Serverless features and cloud services burn platform credits on their own meters.

---

**Made for data engineers, analytics architects, and platform teams evaluating lakehouse SQL analytics and open-source query infrastructure.**

Let's make lakehouse choices more open, cost-aware, and honestly scoped. 🚀

---
## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Lakehouse-SQL-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Lakehouse-SQL-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Lakehouse-SQL-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Lakehouse-SQL-Analytics&type=date&legend=top-left)

---

## Support ❤️

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- ☕ **Buying me a coffee** to support ongoing maintenance

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor" /></a>

Thank you for your support! 🙏