# 🍕 Pizza Sales Analytics — SQL Project

### 📊 MySQL | Data Analysis | Revenue Insights | Business Intelligence

---

## 📌 Project Overview

This project analyzes real-world pizza restaurant data to extract business insights using SQL. The goal is to understand what drives sales, which pizzas perform best, and when customers order the most. Data from multiple relational tables was joined to form a complete sales intelligence model.

---

## 🗂 Dataset Description

| Table               | Description                |
| ------------------- | -------------------------- |
| `pizzas.csv`        | Pizza size & price         |
| `pizza_types.csv`   | Pizza categories & names   |
| `orders.csv`        | Order timestamp            |
| `order_details.csv` | Pizza quantities per order |

SQL queries stored in: **Pizza_sales_queries.sql** 
Business questions documented in: **Questions.txt** 

---

## 🎯 Business Questions & Insights

### 🔹 Basic Insights

| Business Question              | Insight Derived                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------- |
| Total orders placed            | A high volume of orders indicates strong customer demand.                        |
| Total revenue from pizza sales | Substantial revenue generated → pizza sales drive the business core.             |
| Highest priced pizza           | *Deluxe or premium pizzas* command the highest pricing, boosting profit margins. |
| Most common pizza size ordered | **Large size pizzas** dominate, reflecting family/group customer behavior.       |
| Top 5 most ordered pizza types | Classic best-sellers and popular variants drive bulk of quantity sold.           |

---

### 🔸 Intermediate Insights

| Focus Area                  | Key Learning                                                             |
| --------------------------- | ------------------------------------------------------------------------ |
| Total quantity per category | **Classic & Supreme** categories lead in demand → focus inventory there. |
| Distribution by hour of day | Order spikes seen during **evenings** → optimize staff & delivery fleet. |
| Category-wise pizza variety | Wide category mix but uneven performance → promotional opportunity.      |
| Avg. pizzas ordered per day | Stable daily demand → reliable forecast for ingredient procurement.      |
| Top 3 revenue pizzas        | High-value pizzas in premium categories deliver **maximum revenue**.     |

---

### 🔹 Advanced Insights

| Analytical Output                 | Business Impact                                                             |
| --------------------------------- | --------------------------------------------------------------------------- |
| % revenue share by each category  | **Classic category** contributes largest sales share → core revenue driver. |
| Cumulative revenue over time      | Revenue steadily increases → positive business growth trend.                |
| Top 3 revenue pizzas per category | Helps **optimize menu**: retain high performers, revise low performers.     |

---

## 🛠 SQL Techniques Used

✔ Joins (INNER JOIN across 4 tables)
✔ Aggregations (SUM, COUNT)
✔ Window Functions (RANK, cumulative SUM)
✔ CTEs for modular analytics
✔ Date & time functions for demand patterns

---

## 📁 Project Structure

```
📦 Pizza-Sales-SQL-Project
 ┣ 📄 pizzas.csv
 ┣ 📄 pizza_types.csv
 ┣ 📄 orders.csv
 ┣ 📄 order_details.csv
 ┣ 📄 Pizza_sales_queries.sql
 ┣ 📄 Questions.txt
 ┗ 📄 README.md (this file)
```

---

## 🚀 Key Business Outcomes

✔ Identified top-selling pizzas that drive revenue
✔ Improved understanding of customer purchase timing
✔ Product portfolio guidance for menu engineering
✔ Data-driven plan for marketing and stock management

---

## 👨‍💻 Author

**Mandar Manjare** — SQL & Data Analyst
🔗 LinkedIn: *www.linkedin.com/in/mandar-manjare*
📧 Email: *mandar.manjare07@gmail.com*
