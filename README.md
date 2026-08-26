# Power BI Amazon Sales Dashboard Project

## Project Overview

An end-to-end business intelligence project analysing Amazon India sales data to surface actionable insights on revenue performance, order fulfilment, product demand, and regional sales distribution. The project covers the full BI workflow — from cleaning raw transactional data to building an interactive Power BI dashboard that lets stakeholders explore sales trends and operational metrics at a glance.

## Dataset

The dataset contains **128,975 order records** from an Amazon India clothing retailer, spanning **March–June 2022**.

| Attribute | Detail |
|-----------|--------|
| Records | ~129K transactions |
| Time period | 31 Mar 2022 – 29 Jun 2022 |
| Currency | INR |
| Product categories | 9 |
| Geographic coverage | 69 Indian states / union territories |
| Total sales value | ~₹78.6M |

**Key fields:** `Order ID`, `Date`, `Status`, `Fulfilment` (Amazon vs Merchant), `Sales Channel`, `Category`, `Size`, `SKU`, `ASIN`, `Qty`, `Amount`, `ship-city`, `ship-state`, `ship-postal-code`, and `B2B` flag.

## Key Insights

- **Revenue concentration**: Just 3 of 9 categories — *Set*, *Kurta*, and *Western Dress* — drive the vast majority of the ₹78.47M revenue, with Set alone contributing close to half.
- **Promotion impact**: 68.18% of revenue is tied to promotional orders, with the *Set* category showing the widest gap between promoted and non-promoted sales (~3x).
- **Fulfilment reliability**: Amazon-fulfilled orders hit a near-100% successful order rate across both Expedited and Standard shipping, while Merchant-fulfilled orders lag behind — a clear signal for fulfilment strategy.
- **Revenue trend**: Monthly revenue declined from ~₹28M in April to ~₹24M in June, suggesting a cooling trend worth investigating (seasonality vs. demand shift).
- **Pricing spread**: Average selling price varies widely by category — from ₹305 (Dupatta) to ₹815 (Saree) — with *Set* balancing high volume and mid-range price to become the top revenue driver.
- **Overall performance**: 90.44% successful order rate across 116K units sold, at an average order value of ₹695.34.

**Sales Summary**
![Sales Summary](Summary.png)

**Product Performance**
![Product Performance](Product_Performance.png)

**Order Fulfilment & Success Rate**
![Successful Order Rate](Successful_Order_Rate.png)

## Tools Used

- **Power BI Desktop** — data modeling, DAX, and dashboard development
- **Power Query** — data cleaning and transformation (ETL)
- **DAX** — calculated measures and KPIs

## Project Workflow

### 1. Data Preparation
- Imported the raw CSV into Power Query
- Removed redundant columns (e.g. blank `Unnamed: 22` index column)
- Handled missing values in `Courier Status`, `Amount`, and `ship-postal-code`
- Standardised data types (dates, numeric amounts, postal codes)
- Cleaned and trimmed text fields (state and city names, status labels)
- Filtered out cancelled and invalid orders where appropriate for revenue analysis

### 2. Data Modeling
- Structured the cleaned table into a usable model for reporting
- Created supporting lookup/dimension fields (Category, Fulfilment, Geography, Order Status)
- Established a Date table to enable time-based analysis and trend reporting

### 3. DAX Calculations
Key measures built to drive the dashboard, including:
- **Total Revenue** — sum of order amount
- **Total Orders** — distinct count of orders
- **Average Order Value (AOV)**
- **Total Quantity Sold**
- **Cancellation / Return Rate** — share of orders by status
- **Fulfilment Split** — Amazon-fulfilled vs Merchant-fulfilled performance

### 4. Dashboard Visualization
An interactive dashboard presenting:
- **KPI cards** — total revenue, total orders, AOV, units sold
- **Revenue trend** over the reporting period
- **Sales by category** — top-performing product lines
- **Geographic breakdown** — sales by state
- **Order status analysis** — delivered, shipped, cancelled, returned
- **Fulfilment comparison** — Amazon vs Merchant
- Interactive **slicers** for category, fulfilment type, and region

## Repository Contents

| File | Description |
|------|-------------|
| `AmazonSale_Visualizations.pbix` | Power BI Desktop file containing the data model, DAX measures, and interactive dashboard |
| `Amazon_Sale_Report.csv` | Raw source dataset (~129K Amazon India sales records) |
| `README.md` | Project documentation |

## How to Use

1. Clone or download this repository
2. Open `AmazonSale_Visualizations.pbix` in **Power BI Desktop**
3. If prompted, update the data source path to point to `Amazon_Sale_Report.csv`
4. Refresh the data and explore the dashboard using the slicers and filters

---

*Built as a portfolio project to demonstrate end-to-end data analytics and business intelligence skills using Power BI.*
