# Retail Sales Market Analytics

[![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Power Query](https://img.shields.io/badge/Power%20Query-742774?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/power-query/)
[![Power Pivot](https://img.shields.io/badge/Power%20Pivot-107C41?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://support.microsoft.com/office/power-pivot-overview-9d0e154e-2d5d-4468-9f2e-09f0d5f8b71a)
[![DAX](https://img.shields.io/badge/DAX-512BD4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/dax/)
[![Status](https://img.shields.io/badge/Status-Portfolio%20Documentation-blue?style=for-the-badge)](#conclusion)

An end-to-end retail sales analytics portfolio project that documents how raw business data can be prepared, modelled, analysed, and communicated through Microsoft Excel, Power Query, PivotTables, Power Pivot, DAX, AI-assisted workflows, and interactive dashboard design.

> **Source and scope note:** This repository is based on the project documentation in [“From Raw Data to Business Intelligence: My AI-Powered Excel Analytics Project”](https://medium.com/@mutalibmumin870/from-raw-data-to-business-intelligence-my-ai-powered-excel-analytics-project-ae566bfc9b3d). The article describes an illustrative retail sales project and reports dashboard values as illustrative findings. No original transaction workbook or exported dashboard image was included with the article, so this repository does not represent undocumented raw data as if it were available.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data Cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools Used](#tools-used)
- [Repository Contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source](#source)

## Project Overview

The project follows a practical analytics workflow: start with raw sales information, inspect and clean the available tables, connect related entities through shared identifiers, calculate business measures, explore performance patterns, and communicate the results through an interactive Excel dashboard.

The business problem is the difficulty of turning scattered sales information into a centralised reporting system that helps management understand product, market, time, and sales-representative performance.

![Documented analytics workflow](Images/analytics-workflow.svg)

## Objectives

The documented project is intended to:

- Transform raw business data into an organised reporting system.
- Answer questions about products, regions, time, sales representatives, and management attention areas.
- Demonstrate data preparation with Excel and Power Query.
- Use lookup functions, calculated fields, PivotTables, Power Pivot, DAX, and interactive visualisations.
- Present business performance in a dashboard that can be filtered from different perspectives.
- Build a practical data-analytics portfolio project from preparation through communication.

## Dataset

The article describes an illustrative retail sales dataset organised around transaction-level sales data and related business tables. The documented entities are:

- **Sales:** Order ID, Order Date, Product ID, Customer ID, Sales Representative ID, Quantity Sold, and Unit Price.
- **Products:** Product ID, Product Name, Product Category, and related product descriptions.
- **Customers:** Customer identifiers, customer names, and potentially demographic or location-related details.
- **Sales representatives:** Employee identities, assigned branches, and other relevant details.
- **Locations:** Branch names, cities, and regions.

The tables are connected through common identifiers such as `Product ID` and `Customer ID`. These relationships support analysis across products, customers, employees, and locations without repeatedly storing the same descriptive information.

## Data Cleaning

The documented preparation process begins by inspecting worksheets, headings, data types, table relationships, missing information, duplicate records, inconsistent entries, and formatting problems.

The cleaning workflow includes:

1. **Explore the source:** Review worksheets, column meanings, data types, and table structure.
2. **Validate AI-assisted suggestions:** Use AI to help with formulas, inconsistencies, unfamiliar functions, and possible analytical approaches, then check every suggestion against the data.
3. **Remove incorrect duplicates:** Distinguish accidental duplication from legitimate repeated transactions before using Excel’s Remove Duplicates feature.
4. **Handle missing values:** Correct values only when supported by a reliable source; retain blanks or exclude records from a specific analysis when appropriate.
5. **Standardise formats:** Align date formats, text entries, numerical values, and category labels.
6. **Check data types:** Ensure quantities and other numerical fields are stored as numbers rather than text.
7. **Transform with Power Query:** Remove unnecessary columns and blank rows, rename headings, change types, replace inconsistent values, split combined fields, merge related tables, and append similarly structured datasets.
8. **Model relationships:** Use the Excel Data Model and Power Pivot to connect tables through primary and foreign keys.

![Documented cleaning and modelling process](Images/data-preparation.svg)

## Analysis

The exploratory analysis described in the article examines performance from several perspectives:

- **Overall sales:** Review total revenue and how individual transactions contribute to business performance.
- **Product category:** Compare revenue contributions across categories to identify areas of strength or further investigation.
- **Regional performance:** Compare branches, cities, or regions to understand geographical differences.
- **Sales trends over time:** Examine monthly revenue to identify growth, decline, and possible seasonality.
- **Sales representative performance:** Compare revenue by representative while interpreting results in the context of territories, customer opportunities, and workload.

### Calculated Columns

The article documents a transaction-level revenue calculation:

```excel
=[@Quantity]*[@[Unit Price]]
```

It also documents an order-month helper field:

```excel
=TEXT([@[Order Date]],"mmm")
```

For chronological reporting, the article notes that a proper date or month-start field is preferable to a text-only month name.

### Power Pivot Measures

The documented DAX measures are:

```DAX
Total Revenue := SUM(Sales[Total Sales])
Total Quantity Sold := SUM(Sales[Quantity])
Total Orders := DISTINCTCOUNT(Sales[Order ID])
Average Order Value := DIVIDE([Total Revenue], [Total Orders], 0)
```

These measures are designed to respond dynamically to filters applied in PivotTables and dashboards.

## Pivot Tables

PivotTables provide the reporting layer between the cleaned data model and the dashboard. The documented analysis supports PivotTable views for:

- Revenue by product category.
- Monthly revenue trend.
- Revenue by region or branch.
- Revenue by sales representative.
- KPI summaries for total revenue, total orders, total quantity sold, and average order value.

The article also describes slicers for `Order Year`, `Order Month`, `Product Category`, `Region`, and `Sales Representative`. Selecting a region, for example, is intended to update revenue, order volume, and product-performance views together.

## Dashboard

The proposed dashboard is organised around KPI cards, comparison charts, trend analysis, and interactive filters:

- **KPI cards:** Total Revenue, Total Orders, Total Quantity Sold, and Average Order Value.
- **Sales by product category:** A bar chart for category-level revenue comparison.
- **Monthly sales trend:** A line chart for revenue changes over time.
- **Regional sales performance:** A column chart for branch or regional comparison.
- **Sales representative performance:** A horizontal bar chart for representative-level revenue comparison.
- **Interactive slicers:** Filters for year, month, category, region, and sales representative.

![Documentation-based dashboard specification](Images/dashboard-specification.svg)

This image is a documentation-based visual specification, not an export from the original Excel workbook.

## Key Insights

The article reports the following **illustrative dashboard findings**:

- **Total Revenue:** `$49,134,250`
- **YoY Growth:** `110.5%`
- **Total Quantity:** `4,805`
- **Total Transactions:** `246`
- **Product categories shown:** Beverages, Baking, Food, Household, and Personal Care.
- **Top products visible by revenue contribution:** Dangote Sugar 50 kg, Bournvita 500 g, Peak Milk 400 g, Power Oil 5 L, and Ariel Detergent 1 kg.
- **Top five countries by revenue:** India, South Africa, Nigeria, United States, and UK, with India described as the highest-revenue market.

The article interprets these illustrative values as showing revenue concentration in a few markets, strong year-over-year expansion, a high average revenue per transaction, and a product mix led by staple food and household items.

> **Interpretation guardrail:** The article explicitly describes these findings as illustrative and says they should be replaced with actual results after analysing the dataset. They are reproduced here for traceability to the source documentation, not presented as independently recalculated results.

## Recommendations

The documented recommendations are:

1. **Prioritise high-performing products:** Monitor high-contribution categories and align inventory with customer demand.
2. **Investigate low-performing regions:** Review operational challenges, demand differences, and distribution issues before allocating additional resources.
3. **Use sales trends for planning:** Apply monthly patterns to inventory, promotions, staffing, and marketing planning.
4. **Strengthen sales-performance monitoring:** Use relevant indicators while accounting for territory and responsibility differences.
5. **Adopt regular dashboard reporting:** Refresh the dashboard with new data to monitor changes early.
6. **Improve data-quality practices:** Maintain consistent data-entry standards, unique identifiers, and regular validation.

Revenue should not be treated as a profitability measure without cost information. Likewise, sales-representative rankings should be interpreted in context rather than used alone for performance decisions.

## Tools Used

- **Microsoft Excel:** Workbook-based preparation, calculations, PivotTables, and dashboard presentation.
- **Power Query:** Repeatable import and transformation steps.
- **Power Pivot and Data Model:** Relationships and model-based analysis.
- **DAX:** Dynamic measures such as revenue, orders, quantity, and average order value.
- **AI-assisted Excel workflows:** Formula support, issue identification, explanations, and analytical suggestions, with human validation.
- **Lookup functions and calculated fields:** Enrichment and transaction-level metrics.
- **Interactive visualisations and slicers:** Filterable reporting for management questions.

## Repository Contents

```text
.
├── Excel/
│   └── Retail_Sales_Market_Analytics_Documentation_Companion.xlsx
├── Images/
│   ├── analytics-workflow.svg
│   ├── data-preparation.svg
│   └── dashboard-specification.svg
└── README.md
```

The companion workbook is intentionally labelled as documentation-based. It contains the documented project structure, metrics, formulas, dashboard specification, and cleaning checklist. It is not a substitute for the original transaction-level workbook, which was not included with the source article.

## Conclusion

This project demonstrates an end-to-end Excel analytics approach: prepare the data carefully, connect related tables, calculate meaningful metrics, explore performance from multiple angles, and communicate the result through an interactive dashboard.

The central lesson is that the value of a dashboard depends on the quality of the data foundation and the analyst’s ability to validate formulas, interpret measures in context, and connect findings to practical decisions. The documented workflow also provides a foundation for extending the portfolio into SQL, Power BI, Python, and other analytics tools.

## Source

- [From Raw Data to Business Intelligence: My AI-Powered Excel Analytics Project](https://medium.com/@mutalibmumin870/from-raw-data-to-business-intelligence-my-ai-powered-excel-analytics-project-ae566bfc9b3d) — project documentation by Mutalib Mumin.
