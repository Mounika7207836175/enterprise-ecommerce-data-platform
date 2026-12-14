# Olist E-commerce Data Engineering — Architecture

## 1. Project overview

This portfolio project designs and implements a batch data pipeline using the historical Olist Brazilian e-commerce dataset. The pipeline preserves source data, produces validated datasets, and serves business-ready analytical data using Azure and Snowflake.

The project intentionally combines a lakehouse and a cloud data warehouse to demonstrate data engineering skills across both platforms. This document describes the target architecture, not an assertion that the cloud infrastructure or pipelines have already been deployed.

## 2. Design objectives

- Preserve original source files for replay and troubleshooting.
- Separate ingestion, transformation, orchestration, and analytical serving responsibilities.
- Implement Bronze, Silver, and Gold layers with clear data quality boundaries.
- Support repeatable batch processing, traceability, and controlled reprocessing.
- Build fact and dimension tables and validated business metrics.
- Maintain version-controlled code, configuration templates, tests, and documentation.

## 3. Source datasets

The Olist dataset contains nine historical CSV files:

| Dataset | Source filename |
| --- | --- |
| Customers | `olist_customers_dataset.csv` |
| Orders | `olist_orders_dataset.csv` |
| Order items | `olist_order_items_dataset.csv` |
| Order payments | `olist_order_payments_dataset.csv` |
| Order reviews | `olist_order_reviews_dataset.csv` |
| Products | `olist_products_dataset.csv` |
| Sellers | `olist_sellers_dataset.csv` |
| Geolocation | `olist_geolocation_dataset.csv` |
| Product category translation | `product_category_name_translation.csv` |

Detailed schemas, dataset grains, keys, and profiling results are maintained separately in the source inventory and data profiling documentation.

The dataset is a static historical snapshot, not a live operational source. The initial ingestion is a full batch load. Subsequent incremental processing exercises will use explicitly simulated batches; the source files do not provide a genuine change data capture (CDC) feed.

## 4. End-to-end architecture

```mermaid
flowchart TD
    SRC[Olist historical CSV files] --> ING[Initial upload / ADF ingestion]
    ING --> LAND[ADLS Gen2 landing: original CSV files]
    LAND --> DB1[Databricks / PySpark ingestion]
    DB1 --> BR[Bronze: raw Delta tables]
    BR --> DB2[Databricks / PySpark validation and transformation]
    DB2 --> SI[Silver: validated Delta tables]
    DB2 --> Q[Quarantine: rejected records and reasons]
    SI --> GATE{Data quality and reconciliation gate}
    GATE -->|Pass| EXP[ADLS: validated Parquet export]
    GATE -->|Fail| ERR[Stop publication and investigate]
    EXP --> ST[Snowflake staging tables: COPY INTO]
    ST --> SQL[Snowflake SQL transformations]
    SQL --> GATE2{Model and metric validation}
    GATE2 -->|Pass| GOLD[Gold: fact tables, dimensions and KPIs]
    GATE2 -->|Fail| ERR
    GOLD --> BI[Analytical SQL and reporting]
    ADF[Azure Data Factory orchestration] -.-> ING
    ADF -.-> DB1
    ADF -.-> DB2
    ADF -.-> EXP
    ADF -.-> ST
    ADF -.-> SQL
    DB1 -.-> AUDIT[Pipeline audit logs]
    DB2 -.-> AUDIT
    ST -.-> AUDIT
    SQL -.-> AUDIT
    ERR -.-> AUDIT
```

The pipeline is designed around batch ingestion, distributed processing in Databricks, and SQL-based analytical modelling in Snowflake. The physical implementation of the orchestrated Snowflake SQL execution and audit-log integration will be selected and tested during implementation.

## 5. Technology responsibilities

| Technology | Responsibility |
| --- | --- |
| Azure Data Lake Storage Gen2 (ADLS) | Durable storage for source files, Delta table files, quarantine datasets, and validated exports. |
| Azure Data Factory (ADF) | Ingestion and orchestration, including scheduling, activity dependencies, parameters, retries, and monitoring. |
| Azure Databricks | Managed platform for developing and running data processing workloads. |
| Apache Spark | Distributed computation engine that executes ingestion and transformation operations. |
| PySpark | Python API used to express Spark data processing and validation logic. |
| Delta Lake | Transactional table format providing reliable table updates, schema enforcement, and version history subject to retention policies. |
| Parquet | Columnar file format used for the validated handoff to Snowflake and underlying Delta data files. |
| Snowflake | Analytical data warehouse for staging, SQL transformations, dimensional modelling, and serving trusted business datasets. |
| SQL | Data transformation, joins, aggregations, modelling, reconciliation, and analytical queries. |
| Git and GitHub | Local version control and remote repository hosting for project code and documentation. |

ADF coordinates execution; Spark performs computation; Delta Lake manages table-level transactions. Delta Lake is not an orchestration engine, and table-level transaction guarantees do not automatically roll back an entire multi-step pipeline.

## 6. Storage and Medallion layers

### 6.1 Landing — original source files

- Store original CSV files in ADLS without modifying their contents.
- Organize files by dataset and ingestion batch so that previous batches remain available for replay.
- Record source file identity and ingestion details.
- Restrict write access and avoid accidental overwrites.

### 6.2 Bronze — raw records

- Read landing files into Delta tables using minimally invasive ingestion logic.
- Preserve source records, including duplicate and business-invalid records where readable.
- Capture malformed or unreadable input separately and reconcile it rather than silently dropping it.
- Add technical metadata such as `_source_file`, `_ingestion_timestamp`, `_batch_id`, and `_pipeline_run_id`.
- Retain enough source history to support traceability and reprocessing.

### 6.3 Silver — validated data

- Apply explicit schemas and appropriate data types.
- Validate mandatory fields, identifiers, domain values, and conditional business rules.
- Deduplicate using the correct dataset grain and deterministic rules; do not assume every table has one row per order.
- Validate relationships between datasets and investigate unexpected unmatched records.
- Standardize data where justified and preserve legitimate NULL values.
- Route rejected records to quarantine with rule identifiers, rejection reasons, and source lineage.
- Reconcile input and output records before publishing validated data.

For example, a shipped order may legitimately have a NULL customer delivery timestamp. A delivered order with a missing delivery timestamp requires investigation under a defined quality rule. A NULL order identifier is not acceptable for the trusted orders dataset.

### 6.4 Snowflake handoff and staging

- Export a consistent, validated Silver snapshot or batch to a dedicated Parquet location in ADLS.
- Load the exported data into Snowflake staging tables using an Azure external stage and `COPY INTO`.
- Configure secure access using a supported storage integration and least-privilege permissions.
- Validate source-to-target counts and load results before further processing.
- Track file/batch identity and design retry-safe loading so that a repeated run does not duplicate records.

Do not load every Parquet file directly from a Delta table directory as if it were an ordinary Parquet dataset. The Delta transaction log determines the files that belong to the active table snapshot. A controlled export ensures that only the intended records are transferred.

### 6.5 Gold — analytical serving in Snowflake

- Create business-ready fact and dimension tables with explicitly defined grains.
- Build SQL transformations, reusable analytical datasets, and KPI queries.
- Validate uniqueness, relationships, reconciliation, and metric definitions before publishing.
- Serve analytical SQL and reporting workloads from trusted data.

Candidate analytical domains include order activity, payment amounts, delivery performance, product performance, and customer activity. Exact KPI definitions, eligibility rules, and modelling decisions will be documented in the relevant project phase. Gold may contain detailed business-ready tables as well as aggregated datasets.

## 7. ETL, ELT, and batch strategy

| Pipeline boundary | Processing pattern |
| --- | --- |
| Load source records into Bronze, then transform into Silver | ELT-style lakehouse processing |
| Clean data in Databricks before loading into Snowflake | ETL relative to the Snowflake target |
| Load Snowflake staging tables, then transform into Gold | ELT within Snowflake |

Initial ingestion uses a full load. Incremental exercises will introduce simulated arrivals and updates, batch identifiers, watermarks where appropriate, and idempotent write or merge logic. A purchase timestamp alone cannot reliably identify subsequent order-status updates; genuine incremental capture would require a reliable change indicator or CDC mechanism from the source.

The eventual pipeline schedule will be configurable. A bounded hourly or daily execution is still batch processing. No live streaming source is assumed for this dataset.

## 8. Auditing, validation, and recovery

### 8.1 Validation checkpoints

| Checkpoint | Example controls |
| --- | --- |
| Landing to Bronze | Expected files, readable input, parsing failures, source-to-ingested counts. |
| Bronze to Silver | Schema, mandatory fields, duplicates, conditional rules, rejected records, and count reconciliation. |
| Silver to Snowflake | Expected export batch, file load results, data types, and record count reconciliation. |
| Snowflake to Gold | Model grain, uniqueness, join cardinality, referential checks, and metric reconciliation. |

For a record-preserving deduplication and rejection step, with mutually exclusive categories:

```text
Bronze input count = Valid output count + Redundant duplicate count + Quarantined count
```

Unexplained discrepancies block publication of the affected batch until resolved. Reconciliation rules must be adapted for joins, aggregations, and incremental merges, where input and output counts may legitimately differ.

A technically successful execution is not sufficient to establish data quality success. Expected rejections may be accepted only under documented quality rules and thresholds. Thresholds will be defined during implementation rather than assumed from sample exercises.

### 8.2 Pipeline audit logging

Maintain a pipeline-run-level audit log, with the proposed Snowflake table `PIPELINE_AUDIT_LOG` for consolidated reporting. Capture operational failures in the orchestration or processing logs as well, so that failures before Snowflake is reachable remain observable.

Proposed audit fields:

- Pipeline run ID, batch ID, dataset, source file, and processing stage.
- Start and end timestamps, execution status, and error details.
- Source, ingested, valid, duplicate, rejected, and unaccounted counts where applicable.
- Retry or attempt identifier and relevant target/load identifiers.

Bronze metadata identifies record lineage. Audit logs identify pipeline executions and operational outcomes. The final audit schema and implementation will be refined during pipeline development.

### 8.3 Failure recovery and idempotency

- Stop downstream publication if a critical quality check or reconciliation fails.
- Preserve rejected records and operational error details for investigation.
- Use configured retries for appropriate transient failures; fix deterministic code or data errors before rerunning.
- Design writes and batch tracking so that repeating the same logical batch does not create duplicate results.
- Reprocess affected data from landing or Bronze, rebuild dependent Silver and Gold datasets, and validate before republishing.
- Recognize that table-level Delta transactions do not guarantee atomicity across the complete pipeline.

## 9. Security and cost controls

- Use only an authorized personal or learning environment for hands-on cloud resource creation and modification.
- Use least-privilege access, secure storage integrations, and managed identities or approved credentials where supported.
- Keep passwords, keys, tokens, connection secrets, and local environment files out of Git. Use secret management services for cloud workloads and non-sensitive configuration templates in the repository.
- Review dataset redistribution terms before publishing source files; prefer dataset references and permitted samples over committing the full raw dataset.
- Configure compute termination, cost monitoring, and resource cleanup in the authorized learning environment.

## 10. Proposed repository organization

```text
ecommerce-data-engineering/
├── data/          # Local source data and permitted samples; raw files excluded from Git
├── docs/          # Architecture, inventory, profiling, and design documentation
│   └── architecture.md
├── sql/           # Snowflake DDL, loading, transformations, models, and validation
├── pyspark/       # Ingestion and transformation code
├── adf/           # Pipeline and orchestration definitions
├── config/        # Non-sensitive configuration and example templates
├── tests/         # Data quality and pipeline tests
├── .gitignore
└── README.md
```

This is the target organization. Existing work from earlier project days should be retained, and additional files or subdirectories can be introduced as implementation progresses.

## 11. Architecture decisions and trade-offs

| Decision | Rationale / trade-off |
| --- | --- |
| Batch processing | Appropriate for historical CSV inputs; simpler than introducing an artificial streaming pipeline. |
| Separate landing and Bronze | Preserves exact files while enabling efficient processing and record-level lineage. |
| Delta Lake for Bronze and Silver | Reliable table management and support for transactional updates and reprocessing. |
| Parquet export to Snowflake | Explicit and reproducible handoff; introduces additional storage and data movement. |
| Gold in Snowflake | Demonstrates warehouse modelling and SQL expertise; a standalone lakehouse could also serve analytical workloads. |
| ADF for orchestration | Demonstrates Azure ingestion, dependencies, retries, and monitoring. |
| Quality gates and auditing | Reduce the risk of publishing incomplete or incorrect analytical data. |

Using both Databricks and Snowflake is a deliberate portfolio learning decision, not a requirement for every production architecture. In production, platform selection should account for workload needs, existing systems, governance, operational complexity, and cost.

## 12. Implementation status and next steps

**Status:** Design baseline — Day 5. The cloud deployment, physical table schemas, transformations, tests, access configuration, and operational controls are planned, not represented as completed.

Subsequent work will cover repository version control, Snowflake and SQL development, Spark and Delta implementation, Azure integration, orchestration, end-to-end testing, and portfolio documentation.
