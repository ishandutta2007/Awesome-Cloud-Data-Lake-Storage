<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Data Lake Storage — S3-Compatible Object Stores, Open Table Formats & Lakehouse Query Engines" width="100%">
</p>

# 🚀 Awesome Cloud Data Lake Storage

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Data-Lake-Storage/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Data-Lake-Storage?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Data-Lake-Storage/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Data-Lake-Storage?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Data-Lake-Storage/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Data-Lake-Storage?style=flat-square&color=green" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> 🌟 A curated directory of leading Cloud Data Lake Storage platforms, S3-compatible object stores, open table formats, federated lakehouse query engines, and open-source storage, catalog, & analytics (`MinIO`, `Apache Iceberg`, `Delta Lake`, `DuckDB`, `ClickHouse`, `Trino`, `SeaweedFS`, `Ceph`, `lakeFS`) repositories.

---

## 📌 Overview

Modern **Cloud Data Lake Storage** decouples exabyte-scale object storage (**S3**, **GCS**, **ADLS**, **MinIO**) from elastic analytical compute—transforming raw cloud buckets into ACID-compliant, SQL-queryable data lakes and AI data repositories. Powered by open columnar file formats (**Apache Parquet**, **Apache ORC**, **Lance**) and transactional open table formats (**Apache Iceberg**, **Delta Lake**, **Apache Hudi**, **Apache Paimon**), organizations query petabytes in place without costly proprietary warehouse ingestion.

This repository tracks the modern Cloud Data Lake Storage ecosystem across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Hyperscale cloud object & data lake storage engines, federated SQL-on-object-storage query services, and serverless analytical lakes (e.g., Azure Synapse Analytics, Amazon S3 & S3 Tables, Google BigQuery / BigLake, Databricks, Snowflake, MongoDB Atlas Data Federation, Starburst Galaxy, ClickHouse Cloud, Dremio, MotherDuck).

- 🛠️ **Open-Source GitHub Projects**: S3-compatible object storage engines (`MinIO`, `SeaweedFS`, `Ceph`, `Garage`, `OpenIO`), open table & AI columnar formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Lance`, `Apache Parquet`), zero-ETL SQL & OLAP engines (`DuckDB`, `ClickHouse`, `Trino`, `Presto`, `Apache Doris`, `StarRocks`), and Git-for-data & open catalogs (`lakeFS`, `Unity Catalog`, `Apache Polaris`, `Project Nessie`).

---

## 📑 Table of Contents

- [💡 Core Cloud Data Lake Storage Concepts](#-core-cloud-data-lake-storage-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-githubprojects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Data Lake Storage Concepts

| Concept / Layer | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **S3-Compatible Object Storage** | RESTful Immutable Blob Storage + Erasure Coding (`MinIO`, `S3`, `Ceph`) | 🪣 Providing 99.999999999% durable, horizontally scalable storage for structured, semi-structured, and multimodal AI data. |
| **Open Columnar & Table Formats** | `Parquet`, `Lance`, `Apache Iceberg`, `Delta Lake` & `Apache Hudi` | 🧊 Adding ACID transactions, schema evolution, partition pruning, and time-travel snapshots directly onto object storage files. |
| **Federated Query & Data Version Control** | Zero-Copy SQL Engines (`DuckDB`, `Trino`) & Git-Like Branching (`lakeFS`) | ⚡ Querying Parquet/Iceberg buckets directly in place while supporting atomic commits, branching, and rollbacks on data lakes. |

---

## 📊 Sector Overview & Market Dynamics

> 💰 **Market Size:** The global Cloud Data Lake Storage and Lakehouse infrastructure market exceeds **$22 billion+** in 2026 and is projected to surpass **$68 billion by 2033** (**17.5%+ CAGR**), driven by enterprise AI/RAG training data lakes, AWS S3 Tables / Apache Iceberg standardization, and zero-ETL analytics.
>
> ⚖️ **Market Structure (Concentration vs. Fragmentation):** The sector is **moderately concentrated at the hyperscale object-storage layer**—where **Amazon S3**, **Microsoft Azure (ADLS/OneLake)**, and **Google Cloud Storage** control the majority of raw cloud storage—while remaining **highly fragmented and fiercely competitive at the lakehouse, open table format, and federated query layer** (**Databricks**, **Snowflake**, **Starburst**, **ClickHouse**, **Dremio**, and open-source engines like **DuckDB**, **Trino**, and **MinIO**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Data Lake Storage, Federated Object-Store Query, and Serverless Lakehouse platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Storage Formats & Lake Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Azure Synapse Analytics (& OneLake)](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Unified cloud analytics and data lake service uniting Azure Data Lake Storage (ADLS Gen2), serverless SQL pools, and Apache Spark. | Delta Lake, Apache Iceberg, Parquet, CSV, JSON, ADLS Gen2, Microsoft Fabric OneLake | **Pay-as-you-go** (Serverless SQL from **$5/TB processed**; Dedicated SQL from ~$1.20/DWU-hr + ADLS storage) | **Permanent Free Tier**: **5 GB ADLS Gen2 storage/mo** (12 mos) + **$200 in free Azure credits** (30 days) |
| **[Amazon S3 (& S3 Tables / Athena)](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 The foundational cloud object store for data lakes, featuring native managed **S3 Tables** (Apache Iceberg) and serverless **Amazon Athena** SQL. | Apache Iceberg (native S3 Tables), Parquet, ORC, JSON, Avro, S3 Intelligent-Tiering | **Pay-as-you-go** (S3 Standard from **$0.023/GB-month**; Athena SQL **$5.00/TB** scanned) | **Permanent Free Tier**: **5 GB S3 Standard storage** + 20K GET / 2K PUT requests/mo (12 mos) + **Always Free** Glacier/tiering |
| **[Google BigQuery (& BigLake)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Serverless enterprise data warehouse and unified storage engine querying Google Cloud Storage, AWS S3, and Azure Blob in place via BigLake. | Apache Iceberg, Delta Lake, Apache Hudi, Parquet, Avro, ORC, GCS Object Tables | **On-demand ($6.25/TiB scanned)** or **Capacity Editions** (from **$0.04/slot-hour**; storage ~$20/TB/mo) | **Permanent Free Tier**: **1 TiB query processing/mo** + **10 GB active storage/mo** free forever (+$300 GCP trial) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Unified cloud data lakehouse built over customer-owned S3/ADLS/GCS buckets using Delta Lake, Apache Iceberg (UniForm), and Unity Catalog. | Delta Lake, Apache Iceberg, Apache Hudi, Parquet, Unity Catalog Volumes (unstructured AI data) | **Consumption-based (DBUs)** (Starts at **$0.07–$0.22/DBU** + underlying AWS/Azure/GCP storage & compute) | **Permanent Free Edition / Trial**: Databricks Free Edition for learners + **14-day full enterprise free trial** |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Multi-cloud data platform supporting Snowflake-managed storage alongside external S3/GCS/Azure data lakes and Apache Iceberg tables. | Apache Iceberg, Parquet, Avro, ORC, External Tables, Dynamic Tables, Cortex AI | **Consumption-based** (Storage from **~$23/TB-month** pass-through + Compute from **$2.00/credit** Standard) | **No permanent free tier**; **30-day free trial** with **$400 in free compute/storage credits** |
| **[MongoDB Atlas Data Federation](https://mongodb.com)** | **~$20B+ Public Market Cap** (NASDAQ: MDB) | 🍃 Serverless federated query and storage tiering engine querying live MongoDB clusters alongside AWS S3, Azure Blob, and HTTP data lakes via MQL. | BSON, JSON, Parquet, Avro, CSV, ORC, S3/Azure Blob cold archive & federated pipelines | **Usage-based** (Starts at **$5.00/TB of data scanned** + S3/Azure object storage pass-through rates) | **Permanent Free Tier**: **M0 Shared Cluster** (512 MB storage) + federated query sandbox in Atlas |
| **[Starburst Galaxy](https://starburst.io)** | **$3.35B Valuation** ($414M+ raised, Series D unicorn; Trino creators) | 🌟 Fully managed **Trino** data lake analytics engine querying S3, GCS, ADLS, Iceberg, and Delta Lake directly without moving data. | Apache Iceberg, Delta Lake, Hive, Parquet, ORC, 50+ federated database & object connectors | **Credit-based** (Starts at **$0.25/credit** on-demand; Enterprise custom-quoted) | **Permanent Free Tier**: Up to **$500 in free usage credits** / ongoing free developer tier for small clusters |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Repository & GitHub_Stars | Category | Description & Key Capabilities |
|:---|:---|:---|
| **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | 🪣 S3 Object Storage | High-performance, Kubernetes-native, S3-compatible distributed object storage built for AI/ML and cloud data lakes. |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | ⚡ OLAP & Lakehouse Engine | Real-time columnar DBMS with native S3, Iceberg, Delta Lake, and Parquet zero-ETL querying. |
| **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | 🦆 In-Process SQL OLAP | Fast in-process analytical database with direct HTTP/S3 Parquet, Iceberg, and Delta Lake querying. |
| **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** [![GitHub_Stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers) | 🌊 Distributed Object Store | Fast distributed storage system for blobs, objects, files, and S3-compatible data lakes with O(1) disk seek. |
| **[Presto](https://github.com/prestodb/presto)** [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers) | 🔍 Distributed SQL Engine | Open-source distributed SQL query engine for running interactive analytic queries against petabyte-scale data lakes. |
| **[Ceph](https://github.com/ceph/ceph)** [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers) | 🐙 Unified Distributed Storage | Resilient, software-defined storage platform delivering object (S3/Swift), block, and file storage at exabyte scale. |
| **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | 🚀 MPP Analytical Database | High-performance MPP data warehouse & lakehouse engine with federated querying over Iceberg, Hudi, and Paimon. |
| **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | ⚡ Federated SQL Engine | Distributed SQL query engine designed to query large data lakes across S3, Iceberg, Delta Lake, and Hive. |
| **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) | 🌟 Lakehouse Analytics | Next-generation sub-second MPP database for real-time analytics and direct data lake querying. |
| **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers) | 🔺 Open Table Format | Extensible open-source storage framework bringing ACID transactions and time travel to cloud data lakes. |
| **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) | 🧊 Open Table Format | High-performance format for huge analytic tables with hidden partitioning, schema evolution, and multi-engine support. |
| **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers) | 🔄 Streaming Data Lake | Transactional data lake platform enabling upserts, deletes, and incremental streaming pipelines on cloud storage. |
| **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers) | 🌿 Git for Data Lakes | Open-source data version control providing Git-like branching, committing, and merging over S3, GCS, and Azure Blob. |
| **[Lance](https://github.com/lancedb/lance)** [![GitHub_Stars](https://img.shields.io/github/stars/lancedb/lance?style=social&color=white)](https://github.com/lancedb/lance/stargazers) | 🧠 AI Columnar Format | Modern columnar data format optimized for multimodal AI, vector search, and zero-copy random access on object storage. |
| **[Apache Paimon](https://github.com/apache/paimon)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/paimon?style=social&color=white)](https://github.com/apache/paimon/stargazers) | 🌊 Streaming Lake Format | Unified lakehouse storage format built for real-time streaming updates with Flink and Spark. |
| **[Unity Catalog](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers) | 📚 Open Lakehouse Catalog | Open, multi-modal catalog for data and AI assets across Iceberg, Delta, Parquet, and unstructured volumes. |
| **[Garage](https://github.com/deuxfleurs/garage)** [![GitHub_Stars](https://img.shields.io/github/stars/deuxfleurs/garage?style=social&color=white)](https://github.com/deuxfleurs/garage/stargazers) | 🏠 Geo-Distributed S3 | Lightweight, self-hosted S3-compatible object store written in Rust for geo-distributed deployments. |
| **[Apache Polaris](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers) | 🧭 Iceberg REST Catalog | Open-source, vendor-neutral Iceberg REST catalog for multi-engine interoperability and fine-grained governance. |
| **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers) | 🐉 Transactional Catalog | Git-like transactional catalog for Apache Iceberg data lakes enabling isolated branches and atomic multi-table commits. |

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Data-Lake-Storage&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Data-Lake-Storage&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Data Lake Storage**! 🙏 If you found this curated directory helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools and platforms
- 📢 **Share** it with your data engineering and lakehouse community
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and updates!

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Data-Lake-Storage&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cloud-Data-Lake-Storage_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cloud-Data-Lake-Storage_growth.svg">
  </picture>
</a>
