# Olist E-commerce Data Engineering Project

## Business KPI definitions and acceptance rules

**Status:** Initial portfolio specification; project-specific rules, pending implementation and validation against the dataset.  
**Scope:** Brazilian e-commerce marketplace analytics.  
**Purpose:** Agree on what the business measures before building Snowflake SQL and PySpark transformations.

The definitions below are proposed for this educational project. They are not official Olist reporting policies and have not been approved by Olist stakeholders. The numerical examples are synthetic test fixtures, not measured Olist results.

## 1. Business questions

- Sales: How many orders and items were successfully delivered? What merchandise value did those orders generate?
- Payments: How much payment value is recorded against delivered orders?
- Operations: How long do deliveries take, and how often are delivery commitments met?
- Customer experience: How frequently are orders canceled, and how often do customers purchase again?
- Data reliability: Can the published metrics be reconciled with eligible source records?

## 2. Source tables and grain

| CSV source | Row grain | Expected key | Relevant columns |
|---|---|---|---|
| `olist_orders_dataset.csv` | One order | `order_id` | `customer_id`, `order_status`, `order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date` |
| `olist_order_items_dataset.csv` | One item within an order | (`order_id`, `order_item_id`) | `price`, `freight_value` |
| `olist_order_payments_dataset.csv` | One payment record within an order | (`order_id`, `payment_sequential`) | `payment_type`, `payment_value` |
| `olist_customers_dataset.csv` | One order-associated customer record | `customer_id` | `customer_unique_id` |

The expected keys must be validated before using them. In Olist, `customer_id` links orders to customer records, while `customer_unique_id` identifies customers across purchases. The item and payment tables have different grains; joining them directly on `order_id` can multiply rows.

## 3. Shared reporting conventions

- **Scope and time:** Use the full available snapshot or an explicitly selected purchase-date period. For monthly KPIs, group by the calendar month of `order_purchase_timestamp`. Delivered status means delivered as observed in the snapshot, not necessarily delivered during the purchase month. Historical purchase-month totals can change as statuses change in later snapshots. A separate fulfillment-month report would require a separately named metric.
- **Order population:** Count distinct valid order IDs across the recognized statuses (`created`, `approved`, `processing`, `invoiced`, `shipped`, `delivered`, `canceled`, `unavailable`). Preserve all raw records. Investigate missing keys, unknown statuses and conflicting duplicate orders; do not silently choose a conflicting record. Orders without valid purchase dates cannot be assigned to a purchase-month report and must be flagged. This is a proposed certified-report eligibility policy.
- **Money:** Use BRL (Brazilian real, R$), not INR. Store monetary values as fixed-point decimals with appropriate precision. Display amounts and rates to two decimal places; aggregate before rounding.
- **Dates:** Use calendar-day differences, not inclusive day counts or elapsed 24-hour durations. Convert delivery timestamps to their recorded calendar dates before comparison. For delivery calculations, require the dates specified by the individual KPI to be parseable and non-null; flag impossible chronology, such as actual delivery before a known purchase date. Do not invent or impute missing timestamps. The source time zone and a more detailed chronology policy remain to be confirmed before production use.
- **Missing detail:** Missing or invalid item/payment records do not automatically mean zero merchandise value or zero payment. Preserve the order, flag incomplete detail, and reconcile affected metrics. A certified monetary result requires complete, valid eligible detail; otherwise block publication or explicitly label the result as partial under an agreed exception policy. AOV uses only orders with complete valid merchandise values, with coverage reported.
- **Zero denominators:** Return NULL / not applicable when no eligible population exists, rather than claiming a rate of 0%. A rate of 0% is meaningful only if the denominator is positive and the numerator is zero.
- **Rates:** Preserve unrounded numerators and denominators. Reaggregate additive counts only across non-overlapping groups. Recompute distinct-customer metrics from the appropriate customer/order grain when combining periods or groups that can overlap.

## 4. KPI catalog

The term **eligible** below means the record satisfies the relevant business and data-quality conditions for that particular KPI. All source reconciliation tests compare the same reporting scope and eligibility rules.

### 4.1 Order and sales measures

| ID / KPI | Business definition and calculation | Inclusion / exclusion | Source and calculation grain | Unit | Acceptance rules |
|---|---|---|---|---|---|
| K01 Total order count | Count distinct valid `order_id` values. Measures orders placed. | All recognized statuses, including canceled and unavailable. | Orders; order | Orders | Nonnegative integer; reconcile to the valid distinct source order count in scope. |
| K02 Delivered order count | Count distinct orders with `order_status = 'delivered'`. Measures fulfilled orders. | Exclude all other statuses. Missing actual delivery timestamp alone does not exclude an order. | Orders; order | Orders | 0 <= K02 <= K01; reconcile to delivered source orders. |
| K03 Items sold | Count valid distinct (`order_id`, `order_item_id`) records associated with delivered orders. | Exclude items from non-delivered orders and invalid or unresolved duplicate item keys. Flag missing item detail. | Orders + order items; order item | Items | Nonnegative integer; reconcile to eligible item keys. Verify no join-induced duplication. |
| K04 Delivered GMV | Sum `price` of eligible delivered item records. Measures merchandise value facilitated by the platform. | Delivered orders only; exclude freight, non-delivered orders and invalid monetary detail. This is merchandise-only GMV, not net sales after refunds or marketplace revenue. | Orders + order items; item, optionally pre-aggregated to order | BRL | Reconcile to eligible source item prices; nonnegative under the project's expected nonnegative-price rule; no fan-out. |
| K05 Delivered freight amount | Sum `freight_value` for eligible delivered item records. Measures recorded delivery charges. | Delivered orders only; do not mix freight into merchandise-only GMV. Flag missing or invalid monetary detail. | Orders + order items; item | BRL | Reconcile to eligible source freight values; no fan-out; validate nonnegative expected values. |
| K06 Delivered recorded payment amount | Sum `payment_value` for eligible payment records linked to delivered orders. | Include all valid payment sequences and methods for delivered orders; exclude non-delivered orders. Do not equate this to settled cash, net refunds or revenue. | Orders + payments; payment record, optionally pre-aggregated to order | BRL | Reconcile to eligible source payment values; validate payment keys and expected nonnegative amounts. Report missing payment detail and investigate item-plus-freight discrepancies. |
| K07 Average order value (AOV; proposed extension) | Sum merchandise value for delivered orders with complete valid item values / count of those same orders. | Merchandise only, excluding freight. Exclude orders without complete valid item values from both numerator and denominator and report coverage. | Orders + order items; order | BRL/order | Denominator <= K02; numerator and denominator use the same order population; reconcile quotient; NULL when denominator = 0. |

### 4.2 Operations measures

| ID / KPI | Business definition and calculation | Inclusion / exclusion | Source and calculation grain | Unit | Acceptance rules |
|---|---|---|---|---|---|
| K08 Cancellation rate | Distinct canceled orders / total valid distinct orders x 100. | Numerator: `canceled` only. Denominator: all valid orders, including `unavailable`, delivered and pending statuses. Unavailable orders are not cancellations under this definition. | Orders; order | % | 0 <= canceled orders <= K01; 0% to 100% when defined; reconcile to numerator / denominator. |
| K09 Average delivery time | Sum of (actual delivery calendar date - purchase calendar date) / number of eligible delivered orders. | Delivered status, valid actual and purchase dates, nonnegative duration. Exclude missing/invalid dates and unresolved impossible chronology. | Orders; order | Calendar days | Individual durations and mean must be nonnegative; reconcile sum of durations and eligible count; NULL if no eligible orders. |
| K10 On-time delivery rate (OTD) | Count of eligible orders with actual delivery date on or before estimated delivery date / count of eligible delivered orders x 100. | Delivered status and valid actual and estimated delivery dates. Early deliveries count as successful. Exclude non-delivered orders and delivered orders whose delivery commitment cannot be evaluated. | Orders; order | % | 0 <= on-time orders <= eligible delivered orders <= K02; 0% to 100% when defined; on-time + late = eligible count; reconcile quotient. |
| K11 Delivery date coverage | Count of delivered orders eligible for K10 / total delivered orders x 100. | Numerator uses the same date validity rules as K10. Denominator includes all delivered orders, including orders with missing delivery dates. | Orders; order | % | 0% to 100% when defined; eligible plus excluded delivered orders = K02; reconcile quotient. |

Supporting order-level delivery measures:

| Measure | Definition | Interpretation |
|---|---|---|
| Delivery time | Actual delivery date - purchase date | Customer wait, in calendar days |
| Delivery variance | Actual delivery date - estimated delivery date | Negative = early; zero = on expected date; positive = late |
| Days late | max(0, delivery variance) | Nonnegative lateness severity; NULL if variance is unknown |

Delivery variance here means a signed schedule difference, not statistical variance. Delivery time and delivery variance have different eligibility requirements. Track their valid-date coverage separately if necessary. An outstanding shipped order can be monitored using a separate overdue-order metric; it is not part of completed-delivery OTD.

### 4.3 Customer measures

| ID / KPI | Business definition and calculation | Inclusion / exclusion | Source and calculation grain | Unit | Acceptance rules |
|---|---|---|---|---|---|
| K12 Repeat customer rate | Unique customers with at least two distinct delivered orders within the selected purchase period / unique customers with at least one such order x 100. | Delivered orders only; valid mapped `customer_unique_id`. Exclude canceled purchases, missing/unresolved customer identities and customers with zero eligible orders. Multiple items in one order do not count as multiple purchases. | Orders + customers; group by `customer_unique_id` after joining on `customer_id` | % | 0 <= repeat customers <= eligible unique customers; each repeat customer has >= 2 distinct eligible orders; rate 0% to 100% when defined. Flag customer mapping gaps; recompute across overlapping periods. |

**Advanced analytics (deferred):** Month-to-month purchase retention = distinct eligible customers present in both the earlier and later months / distinct eligible customers in the earlier month x 100. This is different from repeat purchase rate. Cohort analysis will be designed later.

## 5. Revenue and payment limitations

For a hypothetical 1,000 BRL product and 100 BRL freight charge, merchandise-only GMV is 1,000 BRL. The recorded payment might be 1,100 BRL. If a marketplace hypothetically charges 10% commission on the product price alone, commission revenue would be 100 BRL (`1,000 * 10 / 100`). The commission base and rate are assumptions for illustration only.

The public project sources do not establish Olist's actual commission arrangements, seller settlements, complete refund history or revenue recognition policy. Do not label GMV, payment amounts, seller proceeds or assumed commissions as actual company revenue or profit. Payment reconciliation against merchandise plus freight is an investigative check, not an assumption that the amounts must always be identical.

## 6. Engineering design and acceptance testing

### 6.1 Proposed layer responsibilities

| Layer | Responsibility |
|---|---|
| Bronze | Preserve raw records, all business statuses and source traceability. |
| Silver | Standardize types, validate expected keys, identify duplicates, flag missing fields, validate relationships and conditional date rules. Retain valid canceled/unavailable orders. |
| Gold | Apply KPI-specific eligibility rules, aggregate at the intended grain, publish business measures together with supporting counts and coverage. |
| Publication gate | Reconcile metrics, check ranges and cross-metric relationships, investigate failures, and block or label impacted outputs according to severity and agreed policy. |

### 6.2 Avoiding fan-out and incorrect rollups

1. Validate the key and grain of each input.
2. Aggregate item and payment measures separately to `order_id` when building an order-level fact.
3. Join the aggregated tables to the order population (prefer order-preserving joins for identifying missing detail). Do not multiply item and payment records by directly joining their detail on `order_id`.
4. Reconcile pre- and post-join sums and order counts. Do not use `SUM(DISTINCT price)` as a generic deduplication fix.
5. Store additive components of ratios (e.g., canceled and total orders; on-time and eligible orders; sum of valid delivery days and valid duration count). Recalculate ratios after aggregation, rather than summing or averaging precomputed percentages. Distinct-customer counts require identity-level recomputation if groups overlap.

### 6.3 Illustrative acceptance fixtures

These cases are learning examples, suitable for later automated tests. They are not executed test results.

| Test | Input | Expected output |
|---|---|---|
| T01 Sales eligibility | Two delivered orders with item prices 500, 300, 200 and freight 50, 30, 20; one canceled order with item price 400 and freight 40 | K01 = 3, K02 = 2, K03 = 3, K04 = 1,000 BRL, K05 = 100 BRL, K07 = 500 BRL/order (assuming complete valid item detail). |
| T02 Payment reconciliation | Delivered-order payment records 600, 280 and 220; canceled-order payment 440 | K06 = 1,100 BRL; canceled payment excluded. |
| T03 Fan-out | One order with two items priced 500 and 300, and two payment records 600 and 280 | Raw join produces 4 rows and inflated sums of 1,600 and 1,760. Separate aggregation produces 800 and 880, respectively. |
| T04 Conditional NULL | 5 delivered orders, including 1 with missing actual delivery date; 1 shipped order | Delivered count = 5; 4 eligible for OTD if other dates are valid; date coverage = 80%. Missing actual date is flagged only as unexpected for delivered status. |
| T05 Delivery timing | Purchase Jan 1, actual Jan 6; estimated Jan 10, Jan 4 or Jan 6 across three orders | Each delivery time = 5 days; variances = -4, +2 and 0 days; OTD = 2/3 = 66.67%. |
| T06 Cancellation status | 1,000 valid orders, including 50 canceled and 30 unavailable | Cancellation rate = 5%; unavailable orders count in denominator but not numerator. |
| T07 Weighted aggregation | Jan: 20 canceled / 100 orders; Feb: 40 canceled / 400 orders | Combined rate = 60/500 = 12%, not 15% or 30%. |
| T08 Repeat customers | Delivered order counts by unique identity U001 = 2, U002 = 1, U003 = 2; another identity has canceled orders only | Repeat customers = 2; eligible unique customers = 3; repeat rate = 66.67%. |
| T09 Zero denominator | No eligible delivered orders for OTD | OTD = NULL / N/A, not 0%. |
| T10 Invalid output | 650 repeat customers, 600 eligible unique customers | Fail acceptance check; investigate before publication. |

## 7. Implementation boundaries and open decisions

- The current phase defines business logic only. Actual CSV profiling results, SQL and PySpark execution, financial reconciliation results and automated tests are not included in this document.
- AOV is an additional proposed KPI; detailed financial eligibility and incomplete-order handling should be reviewed before implementation. Delivery date coverage is a supporting data-quality KPI.
- The monthly reporting convention, certified-order eligibility, completeness gate, decimal precision and chronology policy are proposed implementation decisions, not official business requirements. Confirm or refine them during implementation. No numeric completeness or payment-reconciliation tolerance has been invented.
- Build and validate order-level and customer-level transformations before publishing metrics; document observed exceptions and business assumptions in the repository.
