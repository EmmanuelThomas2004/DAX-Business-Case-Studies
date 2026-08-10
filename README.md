# DAX Business Case Studies – Sales Analytics

A practical collection of business-driven DAX case studies designed to demonstrate Power BI and DAX skills through real-world analytical requirements.

## 📊 Project Overview

This project uses a Sales and Products dataset to solve 10 business problems using DAX.

The case studies cover:

- Basic aggregations
- DISTINCTCOUNT
- Calculated columns
- CALCULATE
- Filter context
- Time intelligence
- ALL
- RANKX
- SUMX
- RELATED
- DATEDIFF
- Dynamic measures

## 🗂️ Dataset

The project contains two related tables:

### Sales
- SalesID
- OrderDate
- ProductID
- Region
- Quantity
- SalesAmount

### Products
- ProductID
- ProductName
- Category
- CostPrice

A Calendar table is also used for time-intelligence calculations.

## 💼 Business Case Studies

| # | Business Requirement | DAX Concept |
|---|---|---|
| 1 | Calculate overall company sales | SUM |
| 2 | Count unique products sold | DISTINCTCOUNT |
| 3 | Calculate transaction-level total cost | RELATED + Calculated Column |
| 4 | Calculate Electronics sales | CALCULATE + Filter Context |
| 5 | Average quantity for high-value transactions | CALCULATE |
| 6 | Calculate Year-to-Date sales | TOTALYTD |
| 7 | Calculate regional contribution to total sales | ALL + DIVIDE |
| 8 | Rank products by sales | RANKX |
| 9 | Calculate dynamic gross profit | SUMX + RELATED |
| 10 | Calculate days since last sale | MAX + DATEDIFF |

## 🧠 Key DAX Concepts Demonstrated

### Filter Context
Understanding how filters affect DAX calculations and how `CALCULATE()` modifies filter context.

### Row Context
Using calculated columns and iterators to perform row-level calculations.

### Iterators
Using `SUMX()` to calculate profit dynamically across filtered Sales rows.

### Relationships
Using `RELATED()` to retrieve product cost information from the Products table.

### Time Intelligence
Using `TOTALYTD()` with a dedicated Calendar table.

### Ranking
Using `RANKX()` to dynamically rank products based on sales.

### Dynamic Analysis
Creating measures that automatically respond to Region, Date, Category, and other report filters.

## 📁 Project Structure

```text
DAX-Business-Case-Studies/
│
├── README.md
│
├── Sales_Product_Dataset.xlsx
│
└── DAX/
    └── DAX_Measures.dax
