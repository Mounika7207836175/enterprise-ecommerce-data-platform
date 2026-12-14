# Olist E-commerce Data Engineering

An in-progress, Azure-focused data engineering portfolio project using the historical Brazilian e-commerce dataset released by Olist. The objective is to build a reproducible batch pipeline that preserves source data, validates and transforms records, and serves trusted analytical datasets in Snowflake.

## Project status

**Design and repository setup phase.** The target architecture is documented. Cloud infrastructure, production-style pipelines, automated tests, dimensional models, and KPI calculations are planned; they are not claimed to be implemented or validated yet.

## Business use cases

- Monitor order activity and payment amounts.
- Analyze delivery performance and order status.
- Prepare customer, product, and seller analytical datasets.

Exact metric definitions and eligibility rules will be documented and validated during implementation.

## Dataset and licensing

The source is the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), which contains historical records for approximately 100,000 orders from 2016 to 2018 across nine CSV files.

**Attribution:** Olist and the dataset contributors, via Kaggle.

**Dataset license:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

The dataset is used for learning and noncommercial demonstration. The original CSV files and dataset-derived exports are not intended to be redistributed through this repository. Download the dataset directly from its source and comply with its license. Redistribution or adaptation must comply with applicable attribution, noncommercial, and share-alike requirements. Obtain appropriate permission for uses outside the license.

The dataset license is distinct from any license selected for the independently authored project code. No separate code license has been selected in this draft. No affiliation with or endorsement by Olist is implied.

## Proposed architecture

```mermaid
flowchart TD
    A[Olist CSV files] --> B[ADLS Gen2 landing]
    B --> C[Databricks / PySpark]
    C --> D[Bronze Delta tables]
    D --> E[Silver validation and transformation]
    E --> F[Validated Silver Delta tables]
    E --> Q[Quarantine]
    F --> G{Quality and reconciliation gate}
    G -->|Pass| H[Validated Parquet export in ADLS]
    G -->|Fail| X[Investigate and stop publication]
    H --> I[Snowflake staging]
    I --> J[Snowflake SQL and dimensional modelling]
    J --> K{Model and metric validation}
    K -->|Pass| L[Gold facts, dimensions and KPIs]
    K -->|Fail| X
    M[Azure Data Factory] -.-> C
    M -.-> E
    M -.-> H
    M -.-> I
    M -.-> J
```

For the design rationale, layer responsibilities, security considerations, and failure recovery approach, see [Architecture documentation](docs/architecture.md).

## Technology stack

| Technology | Planned responsibility |
| --- | --- |
| Azure Data Lake Storage Gen2 | Original source files, Delta datasets, quarantine, and validated exports |
| Azure Data Factory | Ingestion, orchestration, dependency management, and monitoring |
| Azure Databricks, Apache Spark, PySpark | Distributed ingestion, data cleansing, and validation |
| Delta Lake | Transactional Bronze and Silver tables |
| Snowflake and SQL | Staging, transformations, dimensional modelling, and analytical serving |
| Git and GitHub | Version control and project documentation |

## Data quality and reliability

The planned pipeline will preserve raw records, enforce dataset-specific schemas and business rules, quarantine invalid records, reconcile counts, and capture pipeline audit metadata. Critical validation failures will prevent affected outputs from being published. Retries, reprocessing, and idempotent loading will be designed and tested during implementation.

The source is a static historical dataset. Incremental ingestion exercises will use explicitly simulated batches, not a live change data capture feed.

## Getting started

1. Clone this repository once it is available remotely.
2. Download the nine CSV files from the original Kaggle dataset page into the local `data/raw/` directory (create it if needed).
3. Keep raw data, generated dataset exports, credentials, and sensitive local configuration out of Git.
4. Read [the architecture design](docs/architecture.md).

Detailed environment setup, dependency installation, credential templates, and pipeline execution instructions will be added as the components are implemented. Use an authorized personal learning environment for cloud work and apply cost controls.

## Implementation roadmap

- [x] Define the target architecture and technology responsibilities.
- [ ] Verify the local repository and documentation setup.
- [ ] Implement Snowflake ingestion and SQL exercises.
- [ ] Implement distributed transformations and data quality checks with PySpark.
- [ ] Configure Azure storage, Databricks, and orchestration in an authorized learning environment.
- [ ] Integrate Snowflake analytical models, auditing, and validation.
- [ ] Document reproducible execution and tested results.


## Local Development Environment

- Operating System: Windows (64-bit)
- Python: 3.11.9
- Java: 21.0.2
- PySpark: 4.0.5
- Py4J: 0.10.9.9
- pip: 24.0
- IDE: Visual Studio Code
- Environment Management: Python venv
- Dependency Management: requirements.txt