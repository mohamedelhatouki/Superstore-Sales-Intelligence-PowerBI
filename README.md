# 📊 Superstore Sales Intelligence Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)

## 📌 Project Overview

An end-to-end **Business Intelligence & Sales Analytics** solution built in **Power BI** using the Retail Superstore dataset. The dashboard evaluates **$2.30M** in total sales and **$286.40K** in net profit across 4 years, diagnosing hidden margin erosion caused by aggressive discounting and regional pricing inefficiencies.

---

## 🖥️ Dashboard Preview

### 1. Executive Overview

High-level KPI cards, monthly sales & profit trends, category performance, geographic distribution across US states, and customer segment breakdown.

![Executive Overview](screenshots/01_executive_overview.png)

### 2. Profit & Product Analysis (with Custom Report Tooltip)

Deep-dive into sub-category profitability, discount-to-margin correlation scatter analysis, shipping mode performance, and dynamic hover tooltips.

![Profit & Product Analysis](screenshots/02_profit_product_analysis.png)

### 3. Customers & Loss-Making Products

Dynamic `Top N` & `Bottom N` filtering identifying top revenue-generating customers (including unprofitable high-volume accounts) and the top 10 loss-making SKUs.

![Customers & Loss Products](screenshots/03_customers_loss_products.png)

---

## 🗂️ Data Modeling (Star Schema)

Transformed raw transactional data in **Power Query** and architected a clean **Star Schema** model consisting of:

* **Fact Table:** `Sales_Data` (Orders, Sales, Profit, Quantity, Discount, Shipping metrics)
* **Dimension Tables:** `Dim_Calendar` (Dynamic DAX date table), `Dim_Customers`, `Dim_Products`
* **Measures Table:** `_Measures` (Dedicated container for 12+ explicit DAX measures)

![Data Model](screenshots/04_data_model.png)

---

## 🧮 Key DAX Measures Engineered

```dax
Total Sales = SUM(Sales_Data[Sales])

Total Profit = SUM(Sales_Data[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Sales YoY % =
VAR PreviousYearSales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Calendar[Date]))
RETURN DIVIDE([Total Sales] - PreviousYearSales, PreviousYearSales, 0)

Loss Transactions = CALCULATE(COUNTROWS(Sales_Data), Sales_Data[Profit] < 0)

Loss Rate % = DIVIDE([Loss Transactions], [Total Orders], 0)
```
