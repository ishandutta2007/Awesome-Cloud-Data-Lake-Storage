# Awesome-Cloud-Data-Lake-Storage
<<<<<<< HEAD

=======
>>>>>>> 6f336ddf255cb587a1c3f16b999235706b994019
## Top Cloud Data Lake Storage Tools Ecosystem



<p align="center">

  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>

  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>

  <img src="https://shields.io" alt="Stars"/>

  <img src="https://shields.io" alt="Forks"/>

  <img src="https://shields.io" alt="Issues"/>

  <img src="https://shields.io" alt="License"/>

  <img src="https://shields.io" alt="PRs Welcome"/>

  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</p>



---



# 🚀 Awesome Cloud Data Lake Storage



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

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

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



> The global Cloud Data Lake Storage and Lakehouse infrastructure market exceeds **$22 billion+** in 2026 and is projected to surpass **$68 billion by 2033** (**17.5%+ CAGR**), driven by enterprise AI/RAG training data lakes, AWS S3 Tables / Apache Iceberg standardization, and zero-ETL analytics. Hyperscale leaders (**Amazon S3**, **Microsoft Azure Synapse**, **Google BigQuery**, **Databricks**, **Snowflake**, **MongoDB Atlas**) and specialized lake query clouds (**Starburst**, **ClickHouse Cloud**, **Dremio**, **MotherDuck**) anchor commercial adoption, while open-source projects (**MinIO**, **Apache Iceberg**, **Delta Lake**, **DuckDB**, **ClickHouse**, **Trino**, **SeaweedFS**, **lakeFS**) form the open data lake foundation.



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

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Data-Lake-Storage&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cloud-Data-Lake-Storage_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cloud-Data-Lake-Storage_growth.svg">
  </picture>
</a>
