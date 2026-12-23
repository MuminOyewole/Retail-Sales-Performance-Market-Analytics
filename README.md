# AI-Powered Excel Analytics Project: From Raw Data to Business Intelligence

**Transforming raw retail sales data into meaningful business insights using Microsoft Excel, Power Query, Power Pivot, DAX, and AI-assisted tools.**

## 📌 Project Overview

Businesses generate large volumes of sales data, but extracting meaningful insights from that data can be challenging.

This project explores how Microsoft Excel and its analytical capabilities can be used to organise retail sales data, investigate business performance, identify trends, and develop an interactive reporting framework.

It also demonstrates how AI-assisted tools can support the analytical process, including formula development, troubleshooting, and understanding Excel functions.

## 🎯 Business Problem

Retail businesses need reliable information to understand their sales performance and make informed decisions.

This project focuses on answering the following business questions:

- Which products generate the highest revenue?
- Which regions contribute most to sales?
- How does sales performance change over time?
- Which sales representatives perform best?
- Which products or markets require management attention?

**Project Objective:** To demonstrate how Excel can transform raw sales information into an organised analytical reporting system that supports business decision-making.

## 📂 Dataset Overview

The project uses an illustrative, multi-table retail sales dataset containing transaction-level information and related business details.

| Dataset | Key Information |
|---|---|
| Sales | Order ID, Order Date, Product ID, Customer ID, Quantity Sold, Unit Price |
| Products | Product ID, Product Name, Product Category |
| Customers | Customer ID, Customer Name, Customer Details |
| Sales Representatives | Representative ID, Names, Assigned Branches |
| Locations | Branch Names, Cities, Regions |

## 🛠️ Tools and Technologies

- **Microsoft Excel:** Data analysis and reporting.
- **Power Query:** Data cleaning and transformation.
- **Power Pivot:** Data modelling and table relationships.
- **DAX:** Creating analytical measures and KPIs.
- **PivotTables:** Summarising and exploring data.
- **PivotCharts:** Visualising sales performance.
- **AI-Assisted Tools:** Supporting formula development, troubleshooting, and analytical workflows.
- **GitHub:** Project documentation and portfolio presentation.

## ⚙️ Project Workflow

### 1. Data Inspection and Cleaning

- Reviewed column names, data types, and dataset structure.
- Checked for missing values and duplicate records.
- Standardised dates, text entries, and numerical fields.
- Identified inconsistencies across related tables.
- Prepared the data for analysis.

### 2. Data Transformation with Power Query

Power Query was used as the data preparation approach, covering activities such as:

- Removing unnecessary columns.
- Renaming columns for clarity.
- Handling blank rows.
- Correcting data types.
- Preparing related tables for integration.

### 3. Data Modelling with Power Pivot

The project explores the use of the Excel Data Model to support analysis across related business dimensions.

Common identifiers, such as Product ID and Customer ID, provide the basis for establishing relationships between tables.

### 4. Exploratory Data Analysis (EDA)

The analysis framework focuses on:

- Overall sales and revenue performance.
- Sales by product and product category.
- Regional sales contribution.
- Monthly sales trends.
- Sales representative performance.

### 5. KPI Development with Excel and DAX

Calculated columns, Excel formulas, and DAX measures support the development of key business performance indicators.

**Calculated Sales**

`=[@Quantity]*[@[Unit Price]]`

**Total Revenue**

`Total Revenue := SUM(Sales[Total Sales])`

**Total Quantity Sold**

`Total Quantity Sold := SUM(Sales[Quantity])`

**Total Orders**

`Total Orders := DISTINCTCOUNT(Sales[Order ID])`

**Average Order Value**

`Average Order Value := DIVIDE([Total Revenue], [Total Orders], 0)`

## 📊 Dashboard Design and Reporting

The dashboard framework focuses on presenting important business metrics and sales trends in an accessible format.

### Key Performance Indicators (KPIs)

- Total Revenue
- Total Orders
- Total Quantity Sold
- Average Order Value

### Data Visualisations

- Sales by Product Category
- Monthly Sales Trend
- Regional Sales Performance
- Sales Representative Performance

### Interactive Filters

- Order Year
- Order Month
- Product Category
- Region
- Sales Representative

## 🖼️ Dashboard Screenshots

### Dashboard Overview

![Dashboard Overview](Images/dashboard-screenshot-1.png)

### Sales Performance Analysis

![Sales Performance Analysis](Images/dashboard-screenshot-2.png)

## 📈 Illustrative Results and Insights

The accompanying Medium article presents illustrative figures to demonstrate how analytical findings can be communicated. These figures are examples, not independently validated results from an audited dataset.

| Metric | Illustrative Result |
|---|---:|
| Total Revenue | $49,134,250 |
| Revenue Growth | 110.5% |
| Total Quantity Sold | 4,805 |
| Total Transactions | 246 |
| Average Order Value | $199,732.72 |

The illustrative analysis also explores differences in regional revenue contribution, product performance, and sales channel activity.

## 💡 Business Recommendations

1. **Inventory Planning:** Prioritise products with consistently strong sales performance.
2. **Regional Performance:** Investigate markets with weaker sales contribution.
3. **Sales Monitoring:** Use monthly trends to support promotions and resource allocation.
4. **Sales Representative Evaluation:** Monitor performance while considering differences in assigned territories.
5. **Data Quality:** Maintain consistent data preparation and reporting processes.

## 🎓 Skills Demonstrated

- Microsoft Excel for Data Analysis
- Data Cleaning and Transformation
- Power Query
- Power Pivot and Data Modelling
- DAX Measures and Calculated Columns
- Excel Formulas and Lookup Functions
- PivotTables and PivotCharts
- Exploratory Data Analysis
- KPI Development
- Dashboard Design
- Business Intelligence and Data Storytelling
- AI-Assisted Analytical Workflows

## 🔗 Project Resources

- **GitHub Repository:** [Retail Sales Performance & Market Analytics](https://github.com/MuminOyewole/Retail-Sales-Performance-Market-Analytics)
- **Excel Files:** [Explore Project Files](https://github.com/MuminOyewole/Retail-Sales-Performance-Market-Analytics/tree/main/Excel)
- **Dashboard Images:** [View Dashboard Images](https://github.com/MuminOyewole/Retail-Sales-Performance-Market-Analytics/tree/main/Images)
- **Medium Article:** [From Raw Data to Business Intelligence: My AI-Powered Excel Analytics Project](https://medium.com/@mutalibmumin870/from-raw-data-to-business-intelligence-my-ai-powered-excel-analytics-project-ae566bfc9b3d)

## 👨‍💻 Author

**Mutalib Mumin Oyewole**

Aspiring Data Analyst | Business Intelligence Enthusiast

I am passionate about using data analytics to uncover insights, solve business problems, and support informed decision-making.

---

*Thank you for visiting my project. Feel free to explore the repository and connect with me.*
