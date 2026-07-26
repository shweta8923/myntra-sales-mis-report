# Myntra Sales – MIS Report

A complete MIS (Management Information System) report built in Excel, analyzing Myntra sales data across orders, customers, products, and returns — using only live formulas (no pivot tables, no external tools).

## Overview

This project takes raw transactional data (Orders, Customers, Products, Returns) and turns it into a single-page MIS dashboard covering key business metrics — sales performance, customer behavior, product trends, and return patterns — all computed via dynamic Excel formulas that auto-update if the underlying data changes.

## What's Inside the Report

**Key Performance Indicators (KPIs)**
- Total Sales, Total Orders, Total Quantity Sold
- Average Order Value
- Total Customers, Total Products
- Total Returns, Return Rate (%)

**Monthly Sales Trend**
- Month-wise Total Sales, Orders, Average Order Value, and % of Total Sales (Jan–May 2023)

**Category-wise Performance**
- Total Sales and Orders by product category (Accessories, Apparel, Footwear)

**Brand-wise Performance**
- Total Sales and Orders by brand (HRX, Adidas, Roadster, Nike, Puma)

**State-wise Performance**
- Total Sales and Orders by customer state

**Top 10 Products & Top 10 Customers**
- Ranked by total sales

**Returns Analysis**
- Return count and % breakdown by return reason (Late Delivery, Size Issue, Quality Issue, Wrong Product)

## How the Data Connects

The raw data lives across four separate sheets — Orders, Customers, Products, and Returns — each holding only its own information (no duplication). Helper columns were added to the Orders sheet to pull in related details from the other sheets:

| Helper Column | Pulled From | Purpose |
|---|---|---|
| Category | Products sheet | Enables category-wise analysis |
| Brand | Products sheet | Enables brand-wise analysis |
| Customer_State | Customers sheet | Enables state-wise analysis |
| Return_Reason | Returns sheet | Enables return-reason analysis |

## Excel Functions Used

- `SUMIF` / `COUNTIF` — conditional totals and counts
- `INDEX` + `MATCH` — pulling related data across sheets
- `IFERROR` — handling non-matches gracefully
- `SUM` / `COUNTA` — KPI-level aggregations

## Files

- `Myntra_MIS_Report.xlsx` — The complete MIS report workbook

## How to Use

1. Download `Myntra_MIS_Report.xlsx`
2. Open in Excel
3. Explore the **MIS Summary** sheet for the full dashboard
4. Update the raw data in Orders/Customers/Products/Returns — all KPIs and tables recalculate automatically
