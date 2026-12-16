# 📦 DataCo Smart Supply Chain Analysis
### Business Process Analysis | SQL | Power BI | Business Intelligence

## 📌 Project Overview

DataCo Smart Supply Chain Analysis is an end-to-end business analytics project focused on understanding supply chain operations, identifying operational inefficiencies, and improving business decision-making through data analysis.

Using the DataCo Smart Supply Chain dataset containing approximately 180K+ order records, this project examines how customer orders, shipping operations, product performance, customer behaviour, and profitability are connected.

The project uses SQL for data cleaning, transformation and analysis, and Power BI to develop interactive dashboards that convert business data into meaningful insights and actionable recommendations.

**Business Objective:** Identify problems affecting delivery performance, operational efficiency and profitability, and recommend data-driven improvements.

## 🎯 Business Problems Addressed

The analysis focuses on the following business challenges:

- **Delivery Delays:** Identify late deliveries and evaluate shipping performance across different shipping modes and regions.
- **Profitability Issues:** Understand why certain products and orders generate losses despite high sales.
- **Discount Impact:** Analyse how product discounts affect revenue and profit margins.
- **Customer Behaviour:** Examine customer segments, purchasing patterns and customer contribution to revenue.
- **Regional Performance:** Compare supply chain efficiency and profitability across different geographical markets.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| SQL (Google BigQuery) | Data cleaning, transformation and business analysis |
| Power BI | Interactive dashboards and business reporting |
| DAX | KPI calculations and business metrics |
| Python | Supporting data cleaning and documentation |
| Jupyter Notebook | SQL analysis and documentation |
| dbdiagram.io | Database schema design |
| Git & GitHub | Project version control |

## 🔄 Project Workflow

The project follows a structured data analytics workflow:

1. **Data Collection:** Obtained the DataCo Smart Supply Chain dataset containing order, customer, product, shipping and financial information.

2. **Data Cleaning:** Imported the dataset into Google BigQuery, standardized column names, handled formatting inconsistencies and created a cleaned SQL view.

3. **Data Modelling:** Designed a Snowflake Schema consisting of a central fact table and related dimension tables to organize business data and support analysis.

4. **SQL Analysis:** Used SQL queries, joins, aggregations and business metrics to investigate delivery performance, profitability, customer behaviour and regional trends.

5. **Dashboard Development:** Connected the analytical data to Power BI and created interactive reports using visualizations, filters, KPIs and DAX measures.

6. **Business Insights:** Interpreted the findings, identified operational problems and proposed recommendations for improving business performance.

## 🗄️ Database Design

A Snowflake Schema was designed to organize transactional and descriptive business data.

**Fact Table:**
- `fact_orders` – Contains order-level transactional information, quantities, revenue, discounts, profit and shipping details.

**Dimension Tables:**
- `dim_customer` – Customer details and segmentation.
- `dim_product` – Product information and pricing.
- `dim_category` – Product categories and departments.
- `dim_shipping` – Shipping methods and delivery performance.
- `dim_order_location` – Geographic and regional information.
- `dim_date` – Order and shipping date information.

This structure supports organized reporting and analysis across different business dimensions.

## 📊 Power BI Dashboard

The project includes a six-page interactive Power BI dashboard.

### 1. Business Overview
- Total revenue, profit and order performance.
- Revenue trends and best-performing categories.
- Overall business performance indicators.

### 2. Time Intelligence
- Monthly and yearly sales trends.
- Year-over-year growth.
- Shipping and delivery performance over time.

### 3. Customer & Product Analysis
- Customer segmentation and purchasing behaviour.
- Top customers and product performance.
- Product combinations and bundled purchasing patterns.

### 4. Logistics & Delivery Analysis
- Late delivery rates across shipping modes.
- Delivery performance by region and category.
- Identification of shipping-related inefficiencies.

### 5. Profitability Analysis
- Revenue and profit margin analysis.
- Discount impact on profitability.
- Identification of negative-profit orders and products.

### 6. Executive Summary & Action Radar
- Consolidated business performance indicators.
- Key operational and profitability concerns.
- Strategic recommendations and improvement opportunities.

## 💡 Key Business Insights

The analysis revealed several important findings:

| Area | Finding |
|---|---|
| Delivery Performance | Approximately 54.82% of orders were marked as late. |
| Shipping | First Class shipping showed particularly high delivery delays. |
| Revenue | The business generated approximately $33 million in revenue. |
| Profitability | Approximately 14,000 orders recorded negative profit. |
| Product Performance | Computers frequently appeared among loss-making orders. |
| Customer Behaviour | The top 10 customers contributed approximately 0.25% of total revenue. |
| Regional Performance | Some markets, including Pacific Asia and Europe, showed delivery and profitability challenges. |

## 🚀 Business Recommendations

Based on the findings, the following improvements were identified:

1. **Improve Delivery Reliability:** Review First Class shipping performance and align delivery commitments with actual operational capabilities.

2. **Optimize Discount Strategies:** Review discounting practices for products generating negative profit and establish better pricing controls.

3. **Improve Product Profitability:** Investigate loss-making product categories and strengthen strategies around consistently profitable products.

4. **Strengthen Customer Retention:** Use customer purchasing patterns to identify opportunities for targeted marketing and retention strategies.

5. **Improve Regional Operations:** Investigate markets experiencing delivery delays and lower margins to identify opportunities for process improvement.

## 📁 Project Structure

```text
DataCo-Supply-Chain/
│
├── dashboard/
│   ├── DataCo Supply Chain Power BI.pbix
│   ├── DataCo Supply Chain Power BI.pdf
│   └── pages/
│
├── data/
│   ├── raw_data/
│   └── clean_data/
│
├── notebooks/
│   ├── DataCo Supply Chain SQL Notebook.ipynb
│   └── DataCo Supply Chain Power BI Notebook.ipynb
│
├── schema/
│   └── DataCo Supply Chain Schema.pdf
│
└── README.md
```

## 📂 Dataset Source

The project uses the publicly available DataCo Smart Supply Chain Dataset.

- [DataCo Dataset – Mendeley Data](https://data.mendeley.com/datasets/8gx2fvg2k6/5)
- [DataCo Dataset – Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

## 🎓 Skills Demonstrated

- Business Process and Supply Chain Analysis
- Data Cleaning and Transformation
- SQL Querying and Data Analysis
- Database Design and Data Modelling
- KPI Development and Performance Monitoring
- Power BI Dashboard Development
- Business Problem Identification
- Data-Driven Decision Making
- Analytical Thinking and Business Recommendations

## 📌 Project Outcome

This project demonstrates how business data can be transformed into actionable insights to identify operational challenges, evaluate business performance and support informed decision-making.

It provides practical exposure to supply chain analytics, database management, business intelligence and process improvement through a structured, end-to-end analytical approach.

## 👩‍💻 Author

**Vedika Dherange**

Computer Engineering Student | Aspiring Business Systems Analyst | Data Analytics Enthusiast

- **GitHub:** [VedikaDherange](https://github.com/VedikaDherange)

Feel free to connect with me or explore my other projects!
