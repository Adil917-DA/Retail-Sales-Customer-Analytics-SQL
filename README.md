# 🛒 Retail Sales & Customer Analytics using SQL
Retail Sales & Customer Analytics using PostgreSQL | Revenue Analysis, Customer Behaviour, Product Performance and Business Insights.
## 📌 Project Overview

This project focuses on analyzing retail sales and customer purchasing behaviour using **PostgreSQL**. The objective is to extract meaningful business insights from retail transaction data by writing SQL queries and applying various analytical techniques.

The project demonstrates how SQL can be used to analyze sales performance, identify top-performing products, understand customer behaviour, and evaluate business performance through data-driven insights.

### 📄 SQL Source Code

The complete SQL script containing database creation, table creation, sample data and analytical queries is available below.

[View SQL Script](./Retail_Analytics.sql)

## 🎯 Project Objectives

- Analyze overall retail sales and revenue performance.
- Identify top-selling and least-selling products.
- Evaluate customer purchasing behaviour.
- Calculate total revenue and customer-wise spending.
- Analyze monthly sales trends.
- Identify valuable customers based on purchasing activity.
- Generate meaningful business insights using SQL queries.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Database management and SQL analysis |
| SQL | Data querying and manipulation |
| pgAdmin | Database administration and query execution |
| GitHub | Project documentation and version control |

## Database Schema

The database contains six tables:

| Table | Purpose |
|---|---|
| `Customers` | Customer details and signup information |
| `Products` | Product names, categories, prices, and stock |
| `Employees` | Employee and branch information |
| `Orders` | Order dates, customers, employees, and status |
| `Order_Items` | Products, quantities, sale prices, and discounts per order |
| `Returns` | Return dates and reasons linked to orders |

### Entity Relationship Diagram

![Retail Analytics ER Diagram](01_ER_Diagram/Retail_Analytics_ER_Diagram.png)

## Project Screenshots

### 1. Database Schema
![Database Schema](02_Screenshots/Database_Schema.png)

### 2. Sales Analysis
![Sales Analysis](02_Screenshots/Sales_Analysis.png)

### 3. Customer Analysis
![Customer Analysis](02_Screenshots/Customer_Analysis.png)

### 4. Product Analysis
![Product Analysis](02_Screenshots/Product_Analysis.png)

## 📚 SQL Concepts & Techniques Used

This project demonstrates practical applications of the following SQL concepts:

- **DDL (Data Definition Language):** CREATE
- **DML (Data Manipulation Language):** INSERT, UPDATE, DELETE
- **Filtering & Sorting:** WHERE, ORDER BY, LIMIT
- **Aggregate Functions:** SUM(), AVG(), COUNT(), MIN(), MAX()
- **Joins:** INNER JOIN, LEFT JOIN
- **Subqueries:** Nested queries for advanced data retrieval
- **CTEs:** Common Table Expressions for structured queries
- **Window Functions:** RANK()
- **Conditional Logic:** CASE WHEN
- **Date Functions:** DATE_TRUNC(), EXTRACT(), INTERVAL
- **Data Analysis:** GROUP BY, HAVING, DISTINCT

## 📊 Business Questions & Analysis

The following business questions are addressed through SQL queries:

1. Delivered orders within a specified date range.
2. Delivered orders with customer and employee details.
3. Category-wise units sold and net revenue.
4. Customers with at least two delivered orders.
5. All customers, including those with zero delivered orders.
6. Products priced above the overall average.
7. Customers who have never placed a delivered order.
8. Monthly delivered-order count and net revenue.
9. Product stock-level classification.
10. Employee-wise delivered, returned, and cancelled order counts.
11. Product ranking within each category by delivered net revenue, including products with zero delivered sales.
12. Monthly delivered net revenue and cumulative running total.
13. Returned-order details and pre-discount item value.
14. Customers whose delivered net revenue is above the average customer net revenue.

_Note_: The average net revenue is calculated across customers who have at least one delivered purchase, excluding customers with no delivered orders.

15. Top three customers by delivered net spend and their contribution to total delivered net revenue.

## 💡 Key Analytical Areas

### 1. Sales Performance Analysis
- Calculate total revenue and sales performance.
- Evaluate product-wise sales contributions.
- Identify high-performing products.

### 2. Customer Analytics
- Calculate customer-wise total spending.
- Identify high-value customers.
- Analyze customer contribution to total revenue.

### 3. Product Performance Analysis
- Rank products based on sales quantity and revenue.
- Identify the top 3 most ordered products.
- Compare product performance.

### 4. Time-Based Analysis
- Analyze monthly revenue trends.
- Compare sales performance across different periods.
- Identify changes in business performance.

## 📂 Project Structure

```text
Retail-Sales-Customer-Analytics-SQL/
│
├── README.md
├── Retail_Analytics.sql
│
├── 01_ER_Diagram/
│   └── Retail_Analytics_ER_Diagram.png
│
└── 02_Screenshots/
    ├── Database_Schema.png
    ├── Sales_Analysis.png
    ├── Customer_Analysis.png
    └── Product_Analysis.png
```

## 🚀 How to Run This Project

1. Clone this repository:

   ```bash
   git clone https://github.com/Adil917-DA/Retail-Sales-Customer-Analytics-SQL.git
   ```

2. Open PostgreSQL or pgAdmin.

3. Create a new database for the project.

4. Open the SQL script in pgAdmin Query Tool.

5. Execute the SQL statements in the appropriate sequence.

6. Run the analytical queries and review the results.



## 📈 Business Value

This project demonstrates how relational databases and SQL queries can support retail business decision-making.

The analysis helps businesses:

- Understand revenue and sales performance.
- Identify products that drive business growth.
- Recognize high-value customers.
- Evaluate customer revenue contribution.
- Monitor monthly sales trends.
- Make informed decisions using data insights.

## 🎓 Skills Demonstrated

- PostgreSQL Database Management
- SQL Query Writing
- Data Analysis
- Customer Segmentation
- Sales & Revenue Analysis
- Business Intelligence Fundamentals
- Analytical Problem Solving

## 👨‍💻 Author

**Adil Ahamad**

Aspiring Data Analyst | PostgreSQL | Power BI | Excel | Python

GitHub: https://github.com/Adil917-DA

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
