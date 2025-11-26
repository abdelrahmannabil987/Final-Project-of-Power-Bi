
***

# 🍕 Pizza Place Sales – Power BI Analytics

## 📌 Project Overview
This project analyzes one year of sales data for a fictitious pizza place (Pizza Place Sales dataset from Maven Analytics). The goal is to understand revenue, order behavior, and product performance and to practice building an end‑to‑end BI solution in Power BI.

## 🧱 Tech Stack
- **Power BI Desktop** – data modeling & dashboarding  
- **Power Query** – data cleaning, transformation, and feature engineering  
- **Data source** – Pizza Place Sales (orders, order_details, pizzas, pizza_types)

## 🗂 Data Modeling
A **star schema** was designed around the granular **order_details** fact table, with the following dimensions:

- `Date` (custom date table: day, month, quarter, year)  
- `orders` (order_id, order date, time, hour)  
- `pizzas` (pizza_id, price, size, pizza_type_id)  
- `pizza_types` (pizza_type_id, name, category, ingredients)

Key feature engineering steps:
- Created a **line revenue** column = pizza price × quantity.  
- Built a **calendar table for 2015** and linked it to orders.  
- Derived **time intelligence** columns (Year, Quarter, Month, Day, Hour).

## 🔍 Main Business Questions
- How much **total revenue** and **number of pizzas** were sold in 2015?  
- What are the **peak days and hours** for orders?  
- Which **pizza sizes, types, and categories** are best and worst sellers?  
- How do **monthly and daily trends** change over the year?

## 📊 Dashboard Highlights
The main Power BI report includes:

- **KPI cards** for total revenue and total pizzas sold.  
- Time‑series charts for **orders and revenue by day** and **by month**.  
- Bar and column charts for **quantity by size**, **category**, and **bestselling pizzas**.  
- Slicers for **month, day, and category** to filter the entire report.

## 🚀 How to Use
1. Download the `.pbix` file.  
2. Open it in **Power BI Desktop**.  
3. Explore the report using the slicers to focus on specific months, days, pizza types, or categories.

## ✅ Key Learnings
- Building a clean **star schema** for reporting.  
- Using **Power Query** for practical data cleaning and feature engineering.  
- Designing interactive **Power BI dashboards** that answer concrete business questions from transactional sales data.

***

