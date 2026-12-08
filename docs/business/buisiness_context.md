# Enterprise E-commerse Data Engineering Platform
## 1. Buisiness overview

An e-commerce marketplace is an online platform where multiple buyers and sellers come together to buy and sell products. The platform connects buyers with sellers and provides services such as product listings, order management, payments, and delivery tracking.

For example, Amazon and Flipkart allow different sellers to list their products, and customers can purchase those products through the platform.

## 2. Objective

The objective of this project is to design and implement a scalable enterprise e-commerce data platform that integrates data from multiple sources, processes large volumes of data using PySpark, and stores transformed data in Snowflake for analytical purposes.

The platform aims to:

- Integrate data from customers, products, orders, payments, inventory, and delivery systems.
- Build reliable and scalable data pipelines using Azure Data Factory, Apache Airflow, and PySpark.
- Transform raw data into clean, consistent, and business-ready datasets.
- Support incremental data processing and maintain data quality.
- Enable analytical reporting and business intelligence using SQL and Snowflake.
- Provide business insights into sales, customer behavior, product performance, and inventory management.
- Support better business decisions through centralized and reliable data.

## 3. Project Overview

An e-commerce marketplace is an online platform where multiple buyers and sellers come together to buy and sell products. Platforms like Amazon and Flipkart generate large amounts of data every day through customer activities, product listings, orders, payments, inventory updates, and deliveries.

An e-commerce business needs a data platform to manage and analyze this continuously growing volume of data.

For example, consider a situation where only 1 unit of a particular product is available in stock, and multiple customers are trying to purchase it at the same time. The transactional system must ensure that only 1 customer successfully places the order and that the inventory is updated immediately. Otherwise, multiple customers might purchase the same item, resulting in incorrect inventory information and order cancellations.

While the transactional system handles these real-time operations, the business also needs to analyze its historical and current data to understand customer behavior, product performance, sales trends, inventory levels, and overall business performance.

The objective of this project is to build an **Enterprise E-commerce Data Platform** that collects data from multiple sources, processes and transforms it into a clean and consistent format, and makes it available for business analysis and reporting.

We use **PySpark** to process and transform large volumes of data using distributed computing. We use **Snowflake** as our cloud data warehouse to store structured, transformed, and business-ready data. SQL is used for querying, data transformation, and analysis.

We also use Azure Data Factory and Apache Airflow for data ingestion and workflow orchestration, respectively, along with other technologies required to build and manage the data pipeline.

The platform centralizes data from different business domains and provides reliable, consistent, and accessible data for analytical workloads. This enables business teams to make informed decisions, improve operational efficiency, understand customer behavior, and identify opportunities for business growth.

## 4. Buisiness Participants (Roles of Buyers, Sellers, Marketplace, Payment, and Logistics Services)

An e-commerce marketplace consists of several key entities that work together to complete a customer's purchase.

1. **Buyers:** Buyers are the customers who browse products, place orders, make payments, and receive the purchased products.

2. **Sellers:** Sellers are individuals or businesses that list their products on the marketplace, manage product availability, and fulfill customer orders.

3. **Marketplace:** The marketplace acts as a central platform that connects buyers and sellers. It manages product listings, customer orders, and communication between the different entities.

4. **Payment Services:** Payment services handle payment-related operations, including payment processing, transaction records, refunds, and payment status updates.

5. **Logistics Services:** Logistics services manage the transportation and delivery of products from sellers to buyers. They maintain delivery information, shipment status, tracking details, and delivery confirmation.

These entities work together to complete the e-commerce order lifecycle, from product selection and order placement to payment processing and final delivery.


## 5. Order Lifecycle

```mermaid
flowchart TB
    n1["Customer Selects a Product"] --> n2["Check the availability of the product"]
    n2 --> n3{"Product available?"}

    n3 -- Yes --> n4["Proceed to payment"]
    n3 -- No --> n5["Show out of stock"]
    n5 --> n6["Order not placed"]

    n4 --> n7{"Payment successful?"}
    n7 -- Yes --> n8["Confirm order"]
    n7 -- No --> n9["Payment failed"]
    n9 --> n6

    n8 --> n10["Update Inventory"]
    n10 --> n11["Send order to Logistics"]
    n11 --> n12["Order placed successfully"]
```


## 6. Source Systems and Dataset Files

For this project, we are using the Brazilian Olist e-commerce dataset. It contains 9 different files, and each file represents a specific business entity or activity in the e-commerce marketplace.

These files provide information about customers, sellers, products, orders, payments, reviews, and deliveries.

| Dataset File | Description |
|---|---|
| Olist Customers Dataset | Contains customer information such as customer ID, customer unique ID, and customer location details, including city, state, and zip code. |
| Olist Geolocation Dataset | Contains geographical information such as zip code prefixes, latitude, longitude, city, and state. It helps identify the geographical location of customers and sellers. |
| Olist Order Items Dataset | Contains details of individual items purchased in each order, including product ID, seller ID, price, freight value, and shipping limit date. |
| Olist Order Payments Dataset | Contains payment-related information for each order, including payment type, payment installments, and payment value. |
| Olist Order Reviews Dataset | Contains customer feedback and ratings for their orders, including review scores, review comments, and review-related timestamps. |
| Olist Orders Dataset | Contains order-level information such as order status, purchase timestamp, approval timestamp, carrier handover timestamp, delivery timestamp, and estimated delivery date. |
| Olist Products Dataset | Contains product-related information such as product ID, category, dimensions, weight, and product description length. |
| Olist Sellers Dataset | Contains seller information such as seller ID, zip code prefix, city, and state. |
| Product Category Name Translation Dataset | Contains the original Portuguese product category names and their corresponding English translations. It helps make product categories understandable for English-language analysis. |

These datasets can be integrated using common identifiers such as customer ID, order ID, product ID, and seller ID to build a centralized e-commerce data platform.

## 7. OLTP vs OLAP

In an e-commerce business, data is used for both day-to-day transactions and business analysis.

**OLTP (Online Transaction Processing):**

OLTP systems handle day-to-day transactions such as placing orders, processing payments, and updating inventory.

For example, if only 1 unit of a product is available and multiple customers try to purchase it simultaneously, the OLTP system ensures that only 1 customer successfully places the order and the inventory is updated immediately.

**OLAP (Online Analytical Processing):**

OLAP systems are used to analyze business data and support decision-making.

For example, a business manager may want to analyze monthly sales, identify the best-selling products, or understand which regions generate the highest revenue. OLAP systems help answer these questions by analyzing large volumes of historical and current data.

## 8. Role of Our Data Platform

Our Enterprise E-commerce Data Platform focuses on the analytical side of the business. It collects data generated by operational systems, processes and transforms it using PySpark, and stores the business-ready data in Snowflake.

This enables business teams to analyze sales, customer behavior, product performance, and inventory trends without affecting the performance of operational systems.

## 9. Role of a Data Engineer

A data engineer is responsible for building and maintaining data pipelines that collect data from different source systems, process it, and make it available for analysis.

In our e-commerce project, the data engineer is responsible for:

- Collecting data from different source files, such as customers, orders, products, and payments.
- Ingesting data into the data platform using Azure Data Factory or other ingestion tools.
- Cleaning and transforming raw data using PySpark.
- Storing the processed data in Snowflake for analytical purposes.
- Automating and scheduling data pipelines using Apache Airflow.
- Ensuring data quality, accuracy, and consistency throughout the pipeline.

The main objective of a data engineer is to build a reliable and scalable data platform that provides clean, consistent, and business-ready data for reporting and decision-making.

## 10. Business Stakeholder Questions

Different business stakeholders use the e-commerce data platform to understand business performance and make better decisions.

| Business Stakeholder | Business Question |
|---|---|
| CEO | What was the total revenue generated by the business during the previous month? |
| Finance Team | How many orders were cancelled, and what was the potential revenue lost due to cancellations? |
| Marketing Team | Which marketing channels or campaigns generated the highest number of orders and revenue? |
| Operations Team | Which products or regions are experiencing the highest delivery delays, and how can we improve delivery performance? |
| Seller Management Team | Which sellers have the highest order cancellation rates, and which sellers are performing well in terms of sales and order fulfillment? |

These business questions help identify the data requirements for our project and determine what information needs to be processed and made available in Snowflake for analysis.


