# Grocery Store Sales Analysis — SQL Project

## Project Overview

This project focuses on analyzing **Reliance Retail Store** sales data using **SQL** to extract meaningful business insights. The database is designed using an **ER diagram** that represents key entities such as stores, customers, products, and sales transactions.

Various SQL queries are implemented to analyze sales performance across stores, cities, and product categories.

---

##  Objectives

- Retrieve and filter sales records
- Calculate total and average sales per store and category
- Identify top-performing stores and products
- Rank stores based on revenue
- Analyze customer and city-wise sales trends
- Compute running totals of sales by date

---

##  Database Design

The project uses an **Entity-Relationship (ER) Diagram** with the following key entities:

- **Stores** — store details and location
- **Customers** — customer information including city
- **Products** — product name, category, and price
- **Sales Transactions** — sales records linking stores, customers, and products

---

##  SQL Queries Covered

| # | Query Description |
|---|-------------------|
| Q1 | Display all sales records |
| Q2 | Show all sales where total amount is greater than 500 |
| Q3 | Find total sales amount per store |
| Q4 | Show stores whose total sales are greater than 1,00,000 |
| Q5 | Display distinct product categories |
| Q6 | Show top 5 highest sales transactions |
| Q7 | List customers from Mumbai, sorted by name |
| Q8 | Show top 3 stores with highest total sales |
| Q9 | Find total sales amount by product category |
| Q10 | Find total sales by store name |
| Q11 | Find total quantity sold for each product |
| Q12 | Find total sales by city |
| Q13 | Rank stores based on total sales |
| Q14 | Calculate running total of sales by date |
| Q15 | Find products whose price is higher than average price |

---

##  SQL Concepts Used

- **Aggregation** — `SUM()`, `AVG()`, `COUNT()`
- **Filtering** — `WHERE`, `HAVING`
- **Grouping** — `GROUP BY`
- **Sorting** — `ORDER BY`
- **Ranking** — `RANK()`, `DENSE_RANK()` window functions
- **Running Totals** — `SUM() OVER (ORDER BY date)`
- **Subqueries** — for price comparison against average

---

##  Key Insights

- Identified **top-performing stores** by total revenue
- Analyzed **product category-wise sales distribution**
- Tracked **city-wise revenue trends** including Mumbai customers
- Generated **running totals** to understand daily revenue growth
- Filtered **high-value transactions** above ₹500

---

##  Conclusion

This project successfully demonstrates how SQL can be used as a powerful tool for retail sales analysis. By designing a structured database with an ER diagram and applying various SQL queries, meaningful insights were extracted related to store performance, product sales, customer behavior, and city-wise trends.

These insights can help management make **data-driven decisions**, optimize inventory, improve sales strategies, and enhance overall business performance. This project highlights the practical application of SQL in business analytics and proves its importance in transforming raw data into actionable insights.

---

##  Tools & Technologies

- **SQL** (MySQL / PostgreSQL / any RDBMS)
- **ER Diagram** for database design
- **Microsoft PowerPoint** for project presentation


