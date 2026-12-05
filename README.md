# E-Commerce Customer & Revenue Analytics

SQL-driven analytics project on the Online Retail transactional dataset, translated into a Power BI dashboard for customer segmentation, customer activity, and revenue performance analysis.

`SQL` · `Power BI` · `Customer Analytics` · `RFM Segmentation` · `Cohort Analysis` · `Pareto Analysis`

---

## Overview

This project analyzes **200,000 order-line records** from a cleaned sample of the Online Retail dataset to examine customer behavior, revenue trends, and product performance for a UK-based online retailer selling giftware, with customers across 37 countries.

The analysis covers data profiling, revenue and product KPIs, rule-based RFM segmentation, cohort activity, and Pareto analysis. SQL is used for data exploration and analytical queries, while Power BI provides interactive reporting across customer, product, revenue, and geographic dimensions.

**At a glance (supplied sample dataset):**

| Metric | Value |
| --- | ---: |
| Order-line records analyzed | 200,000 |
| Unique customers | 4,275 |
| Unique orders (invoices) | 17,512 |
| Unique products (stock codes) | 3,519 |
| Countries | 37 |
| Total sales value | £4.42M |
| SQL analytical queries | 30+ |

*Sales value is calculated as `Quantity × Price` across the supplied sample. It is not an audited net-revenue or profit figure.*

---

## Objectives

- Quantify revenue, order, and customer-level KPIs, including AOV and revenue per customer
- Identify top-performing products, customers, and countries by sales value and quantity
- Segment customers using Recency, Frequency, and Monetary (RFM) metrics
- Examine customer activity across first-purchase cohorts
- Measure revenue concentration using Pareto analysis
- Present key findings through an interactive Power BI report

---

## Repository Structure

```text
├── P2analysis.sql                     # SQL analysis script
├── E-Commerce.pbix                    # Power BI report
├── online_retail_sample.csv           # Supplied cleaned transaction sample
├── country_summary.csv                # Aggregated country-level output
├── Detailed_RFM_Table_generated.csv   # Customer-level RFM metrics and segments
└── README.md
```

---

## Tools & Techniques

- **MySQL** — data profiling, transformations, aggregation, and analysis
- CTEs (Common Table Expressions)
- Window functions (`ROW_NUMBER`, `NTILE`, `SUM() OVER`, `COUNT() OVER`)
- Date/time transformation (`STR_TO_DATE`, `DATEDIFF`, `TIMESTAMPDIFF`)
- Conditional segmentation using `CASE WHEN`
- **Power BI** — interactive dashboard design, KPI reporting, and data exploration

---

## Analysis Phases (SQL)

The SQL script (`P2analysis.sql`) covers the following analytical areas:

| Phase | Focus | Key Analysis |
| --- | --- | --- |
| Data Exploration | Row counts, distinct customers/orders/countries, date range | Dataset profiling |
| Revenue & Order KPIs | Total sales value, AOV, revenue per customer, units per invoice, orders per customer | Core business metrics |
| Trend Analysis | Monthly sales value | Time-based performance |
| Customer Analysis | Top customers by sales value/orders, purchase-frequency distribution, repeat customers | Customer behavior |
| Product Analysis | Top products by sales value and quantity, unique product count, average sales value per product | Product performance |
| Country Analysis | Sales value, customers, orders, and sales value per customer by country | Geographic performance |
| Customer Value Analysis | Top/bottom customers and sales value by High/Medium/Low tiers | Customer value segmentation |
| Date Transformation | Convert `InvoiceDate` text into a `DATETIME` field | Time-based analysis |
| RFM Analysis | Recency, Frequency, Monetary metrics and rule-based customer segmentation | Customer segmentation |
| Cohort Analysis | First-purchase month and distinct active customers by cohort index | Customer activity over time |
| Pareto Analysis | Customer revenue ranking and top-decile/top-quintile contribution | Revenue concentration |

### RFM segmentation

The SQL calculates each customer's:

- **Recency:** Days since the most recent purchase, measured against the fixed reference date of December 9, 2011
- **Frequency:** Number of distinct invoices
- **Monetary value:** Total sales value in the supplied sample

Customers are assigned to **Champions**, **Loyal Customers**, **Recent Customers**, or **At Risk** using fixed threshold-based rules. These are exploratory business segments, not statistically optimized RFM scores or a predictive churn model.

### Cohort analysis

The SQL assigns customers to cohorts based on their first-purchase month and counts distinct active customers by cohort month and subsequent activity-month index.

The current query produces **cohort activity counts**, not normalized retention percentages. A retention-rate matrix would require dividing each period's active-customer count by the original cohort size.

### Pareto analysis

Customers are ranked by sales value and grouped into deciles using SQL window functions. The analysis measures the cumulative contribution of high-value customers to total sales value.

---

## Power BI Dashboard

The `E-Commerce.pbix` report contains five pages:

- **Executive Overview** — headline revenue, order, and customer KPIs, sales trends, and customer concentration
- **Customer Analytics** — customer segmentation and value distribution
- **Product & Geographic Analysis** — product performance and cross-market comparisons
- **Geographic Analytics** — country-level sales and customer metrics
- **Spare Executive Overview** — an alternate executive layout

The report includes interactive filters where applicable, enabling users to explore sales performance by time period, country, and customer segment.

Open the `.pbix` file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to explore the report.

---

## Key Insights

- **UK sales concentration:** The United Kingdom contributes approximately **£3.60M**, or about 81.4% of sales value in the supplied sample. Country-level averages should be interpreted alongside customer counts, particularly for markets with few customers.
- **Customer revenue concentration:** The top 10% of customers contribute approximately **60.66%** of sales value, while the top 20% contribute approximately **74.16%**. This indicates substantial revenue concentration, although the distribution does not exactly follow an 80/20 split.
- **RFM segmentation:** The 4,275 customers are classified into the following rule-based segments:

| Segment | Customers |
| --- | ---: |
| At Risk | 2,499 |
| Recent Customers | 1,079 |
| Loyal Customers | 615 |
| Champions | 82 |

- **High-value customer contribution:** Champions and Loyal Customers together account for **697 customers (16.30%)** and approximately **65.24%** of sample sales value. This highlights a customer group worth investigating for retention opportunities.

*These findings describe the supplied historical sample. They identify patterns and potential opportunities but do not establish causation, predict future churn, or prove that a specific marketing intervention will succeed.*

---

## Dataset

The project uses a cleaned sample of the **Online Retail** dataset, which covers transactions for a UK-based online retailer selling giftware. The supplied sample spans December 1, 2010, to December 9, 2011.

The repository includes the transaction sample and pre-aggregated country and customer RFM outputs.

**Fields:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer_ID`, `Country`

The supplied CSV uses `Customer_ID` as its customer identifier column. When importing into MySQL, ensure the column name matches the identifier referenced in the SQL script (`Customer ID`), either by renaming it during import or updating the SQL references consistently.

The sample contains positive quantities and does not include cancellation-coded invoice IDs. Consequently, the reported sales value should be interpreted as sales value in the supplied sample rather than audited net revenue after returns, refunds, taxes, or other adjustments.

**Source:** [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

---

## Limitations

- The repository contains a cleaned sample; the complete upstream cleaning and sampling procedure is not documented here.
- RFM segments use fixed business rules and should not be interpreted as validated churn predictions.
- Cohort analysis currently reports activity counts rather than normalized retention rates.
- Sales value does not account for all possible accounting adjustments, costs, or profit.
- Country-level averages based on small customer counts can be unstable.
- December 2011 contains only nine days of observations, so it should not be compared directly with complete months.

---

## Future Improvements

- Add a normalized cohort retention matrix and heatmap in Power BI
- Document and automate the data-cleaning and import workflow
- Separate non-merchandise stock codes from product-performance rankings
- Incorporate product-category-level segmentation
- Explore customer lifetime value estimation using appropriate historical data
- Automate the SQL pipeline with a scheduled ETL process
