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
| Product categories | 9 (Set, Kurta, Western Dress, Top, Ethnic Dress, Bottom, Saree, Blouse, Dupatta) |
| Geographic coverage | 69 Indian states / union territories |
| Total sales value | ~₹78.6M |

**Key fields:** `Order ID`, `Date`, `Status`, `Fulfilment` (Amazon vs Merchant), `Sales Channel`, `Category`, `Size`, `SKU`, `ASIN`, `Qty`, `Amount`, `ship-city`, `ship-state`, `ship-postal-code`, and `B2B` flag.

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
