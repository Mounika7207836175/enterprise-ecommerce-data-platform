# Enterprise E-Commerce Data Engineering Platform
## 1. Business Overview
An e-commerce marketplace is an online platform where multiple buyers and sellers come together to buy and sell products. The platform connects buyers with sellers and provides services such as product listings, order management, payment processing and delivery tracking.
For example, Amazon and Flipkart allow different sellers to list their products so that customers can browse and purchase them through a common platform.
An e-commerce business generates data through customer registrations, product listings, order placement, payments, shipments, deliveries and customer reviews. Operational systems use this data to run the business, while analytical systems use it to understand business performance and support decision-making.
Consider a situation where only one unit of a product is available in stock and multiple customers attempt to purchase it simultaneously. The transactional application must use appropriate inventory reservation and concurrency controls to prevent overselling. This illustrates the importance of reliable operational systems, although implementing checkout and inventory management is outside the scope of our data engineering project.
## 2. Business Problem and Project Objective
E-commerce data is distributed across multiple business domains, including customers, orders, order items, payments, products, sellers, reviews and delivery information. Analyzing these datasets separately makes it difficult to obtain a consistent view of business performance.
The objective of this project is to design and implement a centralized analytical data platform that integrates, processes and validates e-commerce data, making it available for reliable business reporting and decision-making.
The platform aims to:
- Collect and preserve raw data from the nine Olist source files.
- Integrate related business entities using validated identifiers and relationships.
- Transform raw data into clean, consistent and business-ready datasets.
- Build analytical data models that support sales, customer, payment, seller and delivery performance analysis.
- Implement incremental processing, data quality checks, reconciliation and failure recovery through controlled simulations.
- Enable business reporting using SQL and Snowflake.
- Explore distributed processing and performance optimization using PySpark.
The project uses a historical public dataset to simulate an enterprise data engineering environment. It is a learning and portfolio project, not a live production deployment.
## 3. Project Scope
### 3.1. Version 1.0 — Current Implementation
The first version focuses on the following technologies and capabilities:
| Technology or capability | Purpose |
|---|---|
| Python | File handling, reusable utilities and pipeline logic |
| PySpark | Data ingestion exercises, profiling, validation, transformation and distributed processing |
| Snowflake | Raw data ingestion, analytical storage, SQL processing and business-ready tables |
| SQL | Data transformation, data modeling, reconciliation and business KPI calculations |
| Git and GitHub | Version control, documentation and project reproducibility |
| Data quality and testing | Validation of completeness, accuracy, consistency and uniqueness |
| Incremental processing | Simulated daily loads, source changes and safe reprocessing |
| Performance optimization | Analysis of Spark execution plans and Snowflake query performance |
The Olist dataset is small enough that many transformations could be performed using Snowflake SQL alone. PySpark is included deliberately to learn distributed processing, connector integration and architectural trade-offs. Larger synthetic datasets may be used for performance experiments and clearly identified as simulated data.
### 3.2. Planned Logical Architecture
The proposed architecture for Version 1.0 is:
```mermaid
flowchart TD
    A[Olist source CSV files] --> B[Snowflake stage and raw ingestion]
    B --> C[Snowflake Bronze - raw tables]
    C --> D[PySpark validation and transformation]
    D --> E[Snowflake Silver - clean tables]
    E --> F[Snowflake Gold - facts dimensions and KPIs]
    F --> G[Business reporting and SQL analytics]
```
- **Bronze:** Preserve source records and ingestion metadata for traceability.
- **Silver:** Validate, clean and standardize data according to defined business rules.
- **Gold:** Organize trusted data into analytical models and reporting views.
This is the planned learning architecture. We will also practice reading local CSV files directly in PySpark, writing Parquet files and comparing Spark-based processing with Snowflake-native ELT. The design may evolve as we validate the data and technical requirements.
### 3.3. Future Enhancements — Azure Data Engineering
Future versions may extend the same project with:
- Azure Storage Accounts, Blob Storage containers and Azure Data Lake Storage Gen2 (ADLS Gen2) for cloud-based storage.
- Azure Data Factory (ADF) for managed data ingestion and orchestration.
- Azure Databricks and Delta Lake for managed Spark processing and lakehouse workloads.
- Apache Airflow as an alternative workflow orchestration approach.
- Azure Key Vault for secrets management.
- Azure Monitor, automated testing and CI/CD for monitoring and deployment.
These technologies are planned enhancements, not features already implemented in Version 1.0. Their inclusion will depend on business requirements, architectural suitability and available resources.
## 4. Business Participants
An e-commerce marketplace consists of several participants who work together to complete a customer's purchase.
| Participant | Responsibility | Examples of business data |
|---|---|---|
| Buyers | Browse products, place orders, make payments and receive products | Customer identifiers, order information and reviews |
| Sellers | List products, manage product availability and fulfill orders | Seller identifiers, product listings and order items |
| Marketplace | Connect buyers and sellers and coordinate order management | Orders, order items and status updates |
| Payment services | Process payments, maintain payment records and handle applicable refunds | Payment method, payment amount and transaction information |
| Logistics services | Coordinate shipment, transportation and delivery | Shipment status, carrier handover and delivery timestamps |
The responsibilities above describe a general e-commerce business. Not all operational activities or records are included in the public Olist dataset.
## 5. Order Lifecycle
The order lifecycle describes the stages through which a customer's purchase progresses, from product selection to delivery and feedback.
The following diagram illustrates a typical marketplace workflow. It is a conceptual business model, not a reconstruction of Olist's internal application or transaction design.
```mermaid
flowchart TD
    A[Customer selects product] --> B[Check product availability]
    B --> C{Inventory reservation successful?}
    C -->|No| D[Show out of stock]
    D --> E[Order not confirmed]
    C -->|Yes| F[Process payment]
    F --> G{Payment successful?}
    G -->|No| H[Payment failed]
    H --> I[Release inventory reservation]
    I --> E
    G -->|Yes| J[Confirm order and finalize inventory allocation]
    J --> K[Notify seller]
    K --> L[Seller prepares order]
    L --> M[Hand over to logistics carrier]
    M --> N[Ship order]
    N --> O{Delivery successful?}
    O -->|No| P[Handle delivery exception]
    P -->|Retry| N
    P -->|Cannot fulfill| Q[Cancellation or return process]
    O -->|Yes| R[Deliver order to customer]
    R --> S[Update order status]
    S --> T[Customer may submit review]
```
Different stages of the lifecycle generate or update different records. For example, placing an order creates order and order-item information, payment processing generates payment records, and delivery updates shipment or order-level delivery information.
A single order may contain multiple products and multiple payment records. Therefore, data from these systems must be combined carefully to avoid duplicate counting.
Not every order follows the successful delivery path. Orders may be cancelled, become unavailable or encounter delivery exceptions. The analytical platform must account for the statuses and missing timestamps actually present in the source data.
## 6. Source Systems and Dataset Files
This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), a historical dataset containing anonymized commercial data. It consists of nine CSV files representing different business entities and activities.
These files are historical extracts, not live connections to operational databases. The source-system domains below are conceptual mappings; the dataset does not establish which internal applications Olist used.
| Dataset file | Business domain | Description |
|---|---|---|
| `olist_customers_dataset.csv` | Customer management | Customer ID, customer unique ID and location details such as ZIP code prefix, city and state. |
| `olist_geolocation_dataset.csv` | Geographic reference data | ZIP code prefixes, latitude, longitude, city and state. Useful for geographic analysis of customers and sellers. |
| `olist_order_items_dataset.csv` | Order line items | Individual items purchased in an order, including product ID, seller ID, price, freight value and shipping limit date. |
| `olist_order_payments_dataset.csv` | Payment processing | Order-level payment records, including payment sequence, payment type, installments and payment value. |
| `olist_order_reviews_dataset.csv` | Customer feedback | Review scores, comments and review-related timestamps. |
| `olist_orders_dataset.csv` | Order management and delivery milestones | Order status, purchase and approval timestamps, carrier handover, actual customer delivery and estimated delivery date. |
| `olist_products_dataset.csv` | Product catalog | Product ID, category, dimensions, weight and product description length. |
| `olist_sellers_dataset.csv` | Seller management | Seller ID, ZIP code prefix, city and state. |
| `product_category_name_translation.csv` | Reference data | Portuguese product category names and their corresponding English translations. |
The datasets can be integrated using identifiers such as `customer_id`, `order_id`, `product_id` and `seller_id`. The grain, uniqueness, join cardinality and completeness of these identifiers will be investigated during source analysis and data profiling.
In particular, `customer_unique_id` will be used to identify repeat customers across orders, after validating its meaning and relationships with `customer_id`.
## 7. Data Availability and Project Limitations
A business requirement is feasible only if the required data is available and sufficiently reliable. The project must distinguish between activities performed by a real e-commerce business and information actually present in the Olist dataset.
| Business domain or requirement | Availability in the Olist dataset |
|---|---|
| Orders and order statuses | Available |
| Order items and product prices | Available |
| Customer and seller information | Available |
| Customer payment values and payment methods | Available |
| Delivery milestones and estimated delivery dates | Available at order level |
| Customer reviews and ratings | Available |
| Geographic information | Available |
| Inventory stock levels and inventory movement history | Not provided |
| Marketing channels, campaigns and attribution | Not provided |
| Marketplace commission, costs and accounting revenue | Insufficient data |
| Detailed refund transaction history | Not provided |
| Live source-system change history | Not provided; changes will be simulated for learning |
Inventory management and marketing campaigns are relevant business concepts, but they are not analytical deliverables of Version 1.0. Similarly, actual marketplace revenue, profit and net payment after refunds cannot be calculated reliably from the available data alone.
## 8. OLTP vs OLAP
E-commerce businesses use data for both operational transactions and business analysis.
### 8.1. OLTP — Online Transaction Processing
OLTP systems handle day-to-day operations such as customer registrations, order placement, payment processing and inventory updates.
For example, if only one unit of a product is available and multiple customers attempt to purchase it at the same time, the operational application and database must enforce appropriate transactional and concurrency controls to prevent overselling.
OLTP workloads generally involve frequent, relatively small reads and writes, low-latency responses and concurrent transactions.
### 8.2. OLAP — Online Analytical Processing
OLAP systems support business analysis and decision-making. For example, a business manager may want to analyze monthly merchandise sales, identify the best-selling categories or compare delivery performance across regions.
These workloads often involve scanning historical records, joining multiple datasets and calculating aggregations.
| Aspect | OLTP | OLAP |
|---|---|---|
| Primary purpose | Run business operations | Analyze business performance |
| Typical users | Operational applications and customers | Analysts and business stakeholders |
| Typical workload | Frequent small reads and writes | Large scans, joins and aggregations |
| Data focus | Operational records | Integrated and historical data |
| Example | Update an order's delivery status | Calculate the monthly late-delivery rate |
Separating analytical workloads from customer-facing transactional systems can reduce competition for CPU, memory, I/O and other resources. It also enables data from multiple operational domains to be integrated into a centralized analytical platform.
These are typical workload characteristics; some modern platforms can support both transactional and analytical workloads.
## 9. Role of Our Data Platform and the Data Engineer
Our platform focuses on the analytical side of the e-commerce business. It collects historical operational data, validates and transforms it, and makes trusted data available in Snowflake for analytical workloads.
The Data Engineer is responsible for:
1. **Requirement gathering:** Understand business questions, metric definitions and stakeholder expectations.
2. **Source analysis:** Identify required source files, columns, relationships and data limitations.
3. **Ingestion:** Load source records into the data platform while preserving raw data and relevant metadata.
4. **Profiling and validation:** Investigate missing values, duplicate records, invalid data and unexpected relationships.
5. **Transformation:** Clean, standardize and integrate data using PySpark and SQL as appropriate.
6. **Data modeling:** Design analytical tables and views with clearly defined data grain and business rules.
7. **Incremental processing:** Simulate source changes, handle repeated loads and maintain consistent target data.
8. **Data quality and reconciliation:** Verify results against the source data and agreed business rules.
9. **Monitoring and recovery:** Record pipeline activity, investigate failures and support safe reprocessing.
10. **Documentation and version control:** Maintain reproducible scripts, architecture decisions, tests and documentation in GitHub.
PySpark can read, transform and write data. Snowflake can ingest, store, transform and serve analytical data. The selection of a processing engine depends on workload complexity, data movement, performance, cost and maintainability rather than a fixed rule that each technology must perform only one type of task.
## 10. Business Metrics and Definitions
Business metrics must be clearly defined before developing analytical queries. A technically correct query can still produce misleading results if the business definition is incorrect.
| Metric | Proposed definition for this project |
|---|---|
| Gross Merchandise Value (GMV) | Sum of item prices for the agreed population of delivered orders, excluding freight. This is a project-specific delivered-order GMV definition. |
| Customer payment value | Sum of recorded payment amounts for the defined order population. It is not necessarily net cash received after refunds. |
| Average Order Value (AOV) | Delivered-order GMV divided by the number of distinct delivered orders in the same population. |
| Cancellation rate | Number of distinct cancelled orders divided by the number of distinct orders in the defined population. |
| Late-delivery rate | Number of delivered orders arriving after the agreed estimated delivery deadline divided by eligible delivered orders with valid actual and estimated delivery dates. |
| Repeat customer rate | Percentage of purchasing customers who have more than one qualifying order within the defined analysis period, using a validated customer identity. |
| Marketplace revenue | Income recognized by the marketplace, such as applicable commissions and service fees. It cannot be determined reliably from this dataset. |
| Profit | Revenue minus applicable costs and expenses. It cannot be calculated reliably without additional financial data. |
### Example: GMV vs Customer Payments vs Marketplace Revenue
Assume a customer purchases a product priced at R$1,000 and pays an additional R$50 in freight charges.
- Merchandise value (GMV): R$1,000.
- Customer payment value: R$1,050.
- If the marketplace hypothetically charges a 10% commission on the item price, the illustrative commission income would be R$100.
The commission rate is an example only; it is not provided by the Olist dataset. GMV and customer payment value must not be mislabeled as the marketplace's actual revenue or profit.
The detailed metric definitions, date boundaries, eligible statuses, missing-data handling and reconciliation rules will be finalized during business requirements and data modeling exercises. In particular, the delivery deadline must account for the granularity of the estimated delivery field rather than treating an estimated date at midnight as an automatic late delivery later that same day.
## 11. Business Stakeholder Questions
Different stakeholders use the platform to understand business performance. The following initial questions are aligned with the data available in the Olist dataset.
| Business stakeholder | Business question | Required datasets |
|---|---|---|
| CEO | What is the monthly delivered-order GMV, and how does it change month over month? | Orders, Order Items |
| Finance Team | What is the total recorded customer payment value by month and payment method? | Orders, Order Payments |
| Marketing Team | What percentage of purchasing customers make repeat purchases? | Customers, Orders |
| Operations Team | Which customer regions have the highest late-delivery rates? | Customers, Orders |
| Seller Management Team | Which sellers generate the highest delivered merchandise sales, and how do delivery outcomes vary across orders associated with each seller? | Sellers, Order Items, Orders |
For monthly payment reporting, the initial reporting period will be based on the associated order's purchase date because the payment dataset does not provide an individual payment transaction timestamp. The resulting metric should be labeled accordingly.
For seller-level delivery analysis, one order may contain items from multiple sellers, while delivery timestamps are recorded at order level. The analysis must avoid double counting and must not attribute a delivery delay directly to an individual seller without supporting shipment-level evidence.
These questions will guide the source-to-target mappings, data transformations, analytical data models and quality checks developed in subsequent stages of the project.
---
**Project status:** Version 1.0 — Day 1: Business Foundations and Initial Scope Definition. The architecture, pipeline capabilities and metric definitions described here are planned and will be refined and validated as implementation progresses.
