# PowerBi-Sales-performance-dashboard
An interactive 1-page Power BI Sales Performance Dashboard built using Sales, Customers, Products, Stores, and Promotions datasets. This project demonstrates data modeling, DAX measures, date table creation, sales and profit analysis, YoY growth, and professional dashboard design to generate actionable business insights.


# 📊 Power BI Sales Performance Dashboard

## 📌 Project Overview

This project focuses on building a professional **1-page Power BI Sales Performance Dashboard** using multiple sales-related datasets.

The dashboard provides an overview of business performance through key performance indicators (KPIs), sales trends, profitability analysis, product performance, customer segmentation, and store performance.

The project demonstrates practical skills in **Power BI, Data Modeling, DAX, Data Analysis, and Data Visualization**.

## 🎯 Project Objectives

- Build a clean and interactive 1-page Power BI dashboard.
- Create a proper data model using Fact and Dimension tables.
- Establish logical relationships between datasets.
- Develop essential DAX measures for business analysis.
- Analyze sales, profit, products, customers, and store performance.
- Present actionable insights through professional visualizations.

## 📂 Dataset Description

The project uses five CSV files:

| Dataset | Description | Table Type |
|---|---|---|
| Sales | Transaction-level sales data | Fact Table |
| Customers | Customer details and segments | Dimension |
| Products | Product and category information | Dimension |
| Stores | Store and regional information | Dimension |
| Promotions | Promotional campaign details | Dimension |

## 🏗️ Data Modeling

The data model follows a **Star Schema** approach.

### Fact Table
- Sales

### Dimension Tables
- Customers
- Products
- Stores
- Promotions
- Date (created using DAX)

### Relationships

The Sales fact table is connected to the respective dimension tables using appropriate keys.

- Sales → Customers
- Sales → Products
- Sales → Stores
- Sales → Promotions
- Sales → Date (Order Date)

Relationships are designed to support accurate filtering and aggregation across the dashboard.

## 📅 Date Table

A dedicated Date Table is created using DAX and connected to the Order Date column in the Sales table.

The Date Table supports:
- Year
- Quarter
- Month
- Month Name
- Day
- Date-based filtering
- Year-over-Year analysis

The Date Table is marked as a Date Table in Power BI.

## 📐 DAX Measures

The following DAX measures are developed for the dashboard:

### 1. Total Sales
Calculates the overall sales revenue.

### 2. Total Profit
Calculates the total profit generated.

### 3. Total Orders
Calculates the total number of orders.

### 4. Profit %
Measures profitability as a percentage of total sales.

### Bonus Measures

- **YoY Growth:** Measures sales growth compared with the previous year.
- **Running Total:** Calculates cumulative sales over time.

## 📊 Dashboard Design

The dashboard is designed as a single-page interactive report.

### 🔹 Top Section – Key Performance Indicators (KPIs)

- Total Sales
- Total Profit
- Total Orders
- Profit %

### 🔹 Middle Section – Sales Analysis

- Monthly Sales Trend 
- Sales by Category 
- Sales by Region 

### 🔹 Bottom Section – Performance Analysis

- Top 10 Products 
- Sales by Customer Segment 
- Store Performance 

### 🎛️ Interactive Filters (Slicers)

- Date (from Date Table)
- Region
- Category

All visuals interact through the established data model and slicers.

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated measures and Date Table creation
- **CSV** – Dataset source files
- **GitHub** – Project documentation and version control

## 💡 Key Skills Demonstrated

- Data Cleaning and Transformation
- Star Schema Data Modeling
- Fact and Dimension Table Design
- One-to-Many Relationships
- DAX Measures and Calculations
- Date Table Creation using DAX
- Time Intelligence
- KPI Development
- Interactive Dashboard Design
- Business Intelligence and Data Visualization

## 📌 Important Project Guidelines

- Only one dashboard page is created.
- Proper relationships between fact and dimension tables are maintained.
- All KPIs are calculated using DAX measures.
- Dashboard design follows a clean and professional layout.
- Visual clutter is avoided to improve readability.

## 🚀 Expected Outcome

The final Power BI dashboard provides a consolidated view of sales and profitability performance.

It enables users to:
- Monitor overall business performance.
- Identify monthly sales trends.
- Understand category and regional contributions.
- Identify top-performing products.
- Analyze customer segment performance.
- Compare store-level performance.
- Track profitability and sales growth.

## 👨‍💻 Author

SUSHANT MEHTA

Aspiring Analyst | Data, Business & Product Analytics | Power BI | SQL | Excel | Data Visualization

---

⭐ If you find this project useful, feel free to star this repository!
