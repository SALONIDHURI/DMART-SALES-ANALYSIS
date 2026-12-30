# DMart Sales Analysis Dashboard (Microsoft Excel)

An Excel-based sales analysis project that organizes retail transaction data into a raw-data sheet, Pivot Table summaries, and a visual dashboard. The project demonstrates how spreadsheet analysis can turn transactional records into a business-friendly overview of sales, profit, discounts, quantities, orders, and sales distribution.

## Project Overview

This project analyzes a DMart-style retail sales dataset covering orders placed between **1 January 2023 and 31 December 2024**. The supplied Excel workbook contains three worksheets:

1. **Raw data** – transaction-level records and calculated amount fields.
2. **Pivot Tables** – summary calculations and Pivot Table analyses.
3. **Dashboard** – visual presentation of key metrics and sales breakdowns.

The dashboard screenshot included with the project shows filters for region and month, KPI cards, and charts for payment mode, product category, region, month, and priority sales by city.

## Project Objectives

- Organize transaction-level sales data in Excel.
- Summarize sales and profit performance using Pivot Tables.
- Compare sales across regions, product categories, and payment modes.
- Present key performance indicators in a dashboard.
- Provide a visual overview that can support basic retail performance monitoring.

## Dataset Description

The workbook's `Raw data` sheet contains **15,345 records** and **14 columns**. No missing values were found in these records during inspection.

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `region` | Sales region |
| `category` | Product category |
| `sales` | Sales amount before discount |
| `discount` | Discount rate |
| `discount_amt` | Discount amount |
| `total_amt` | Amount after discount |
| `quantity` | Quantity recorded for the order |
| `order_date` | Date the order was placed |
| `delivery_date` | Delivery date |
| `customer_type` | Customer classification |
| `payment_mode` | Payment method |
| `profit` | Profit amount |
| `city` | City associated with the order |

**Coverage in the supplied data**

- **Order dates:** 2023–2024
- **Regions:** East, North, South, West
- **Categories:** Clothing, Electronics, Grocery, Home Care, Personal Care
- **Payment modes:** Card, Cash, UPI
- **Customer types:** New, Regular, Member
- **Cities:** Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune

> Dataset note: The workbook itself contains the raw data and analysis sheets. If you publish a separate source-data file as well, identify it clearly in the repository and update the file names in the usage instructions below.

## Tools and Excel Techniques

- **Microsoft Excel**
- Structured Excel Table references in calculated columns
- Formula-based calculations for `discount_amt` and `total_amt`
- Pivot Tables for aggregating sales by payment mode, category, and region
- `GETPIVOTDATA` formulas for retrieving KPI values from Pivot Table summaries
- Dashboard charts and visual KPI cards
- Region and month filter controls shown in the dashboard

## Key Features

- Transaction-level data organized in a dedicated worksheet.
- A Pivot Tables worksheet containing an overall KPI summary and sales summaries by payment mode, category, and region.
- A dashboard layout that brings key measures and sales breakdowns together.
- Region and month filters shown in the dashboard screenshot.

## Dashboard Highlights

The dashboard screenshot presents the following metrics and views:

### KPI cards
- Total sales
- Total profit
- Average discount
- Units sold
- Total orders

### Charts and breakdowns
- Sales by payment mode: Card, Cash, and UPI
- Total sales by category
- Total sales by region
- Total sales by month
- Top 3 priority sales by city

### Overall figures in the workbook's Pivot Table KPI summary

| Metric | Value |
|---|---:|
| Total amount (`Sum of total_amt`) | 29,388,622.50 |
| Total quantity (`Sum of quantity`) | 76,831 |
| Order ID count (`Count of order_id`) | 15,345 |
| Total profit (`Sum of profit`) | 6,872,139.81 |
| Average discount (`Average of discount`) | 25.04% |

Values above are the stored summary results in the supplied Pivot Tables sheet. The dashboard may display rounded versions.

## Repository Structure

A suggested GitHub repository layout:

```text
DMart-Sales-Analysis/
├── README.md
├── Dmart_dataset.xlsx
└── Screenshots/
    └── dashboard.png
```

Keep the workbook filename consistent with the file uploaded to the repository. Add the dashboard screenshot to the `Screenshots` folder and retain the relative path used in the image section below.

## How to Use the Project

1. Download or clone this repository.
2. Open `Dmart_dataset.xlsx` in Microsoft Excel.
3. Review the `Raw data` worksheet to explore the transaction-level fields.
4. Open `Pivot Tables` to review the KPI summary and sales aggregations.
5. Open `Dashboard` to view the dashboard.
6. Use the region and month filters shown in the dashboard to explore the available views, where supported by the workbook's Excel version.
7. If you modify the source records, refresh the Pivot Tables and confirm that the dashboard reflects the updated summaries before sharing results.

**Recommended software:** Microsoft Excel with support for Pivot Tables and the workbook's dashboard features. Some alternative spreadsheet applications may not preserve all Excel-specific functionality.

## Dashboard Preview

Add your dashboard screenshot to `Screenshots/dashboard.png`, then uncomment the following Markdown line:

```markdown
![DMart Sales Analysis Dashboard](Screenshots/dashboard.png)
```

## Business Value

The dashboard brings several retail performance dimensions into one view. It can help a viewer review sales and profit totals, compare regional and category-level sales, understand the distribution across payment methods, and inspect monthly movement. These summaries can support further questions about sales performance and areas that may need investigation.

## Notes and Limitations

- This repository documents the supplied workbook and its visible dashboard. It does not claim that the dashboard provides forecasting, automated data pipelines, or advanced statistical analysis.
- The `Pivot Tables` worksheet visibly contains the KPI summary and Pivot Table breakdowns by payment mode, category, and region. The monthly and city views are documented as dashboard visuals based on the supplied screenshot.
- Confirm that you have permission to redistribute the dataset before making the repository public. If the data is illustrative or synthetic, label it accordingly in the repository.

## Author

**[Your Name]**  
Aspiring Data Analyst | Excel | Data Visualization

Connect with me on [LinkedIn](https://www.linkedin.com/) and explore more projects on [GitHub](https://github.com/).
