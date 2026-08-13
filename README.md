# Retailer Sales Data Analysis

## Project Overview

This project focuses on analyzing retailer sales data using SQL to uncover meaningful business insights related to sales performance, customer behavior, product performance, and revenue trends.

The project demonstrates practical SQL skills commonly used in real-world Data Analyst roles, including data aggregation, joins, subqueries, Common Table Expressions (CTEs), and window functions.

## Business Objectives

- Analyze overall sales performance
- Identify top-performing products
- Analyze sales by category
- Identify high-value customers
- Analyze monthly and yearly sales trends
- Calculate key sales metrics
- Compare product and category performance
- Identify customer purchasing patterns
- Analyze regional sales performance

## Dataset

The dataset contains retailer sales transaction records with fields such as:

- Order ID
- Order Date
- Customer
- City
- State
- Region
- Category
- Product
- Quantity
- Sales
- Cost
- Discount
- Payment Mode

## Tools & Technologies

- **MySQL**
- **SQL**
- **GitHub**

## SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- Aggregate Functions
- CASE WHEN
- INNER JOIN
- LEFT JOIN
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- RANK()
- DENSE_RANK()
- ROW_NUMBER()
- LAG()
- Date Functions
- String Functions

## Analysis Performed

### 1. Sales Performance Analysis

Analyzed total sales, total orders, quantity sold, and overall revenue performance.

### 2. Product Analysis

Identified best-performing and lowest-performing products based on sales and quantity.

### 3. Category Analysis

Compared product categories to determine which categories generate the highest revenue.

### 4. Customer Analysis

Analyzed customer purchasing behavior and identified high-value customers based on total sales.

### 5. Regional Analysis

Analyzed sales performance across regions, states, and cities.

### 6. Time-Based Analysis

Analyzed sales trends by year, month, and order date to identify changes and patterns over time.

### 7. Ranking Analysis

Used SQL window functions to rank customers, products, categories, and regional sales performance.

## Example SQL Analysis

```sql
SELECT
    customer,
    SUM(sales) AS total_sales,
    RANK() OVER (ORDER BY SUM(sales) DESC) AS sales_rank
FROM retailer_sales
GROUP BY customer;
```

## Key Business Questions

The analysis answers questions such as:

- Which products generate the highest revenue?
- Which category performs the best?
- Who are the highest-value customers?
- Which region generates the most sales?
- How does sales performance change over time?
- Which products contribute most to overall revenue?
- What are the major customer purchasing patterns?

## Key Insights

The project can be used to identify:

- Top revenue-generating products and categories
- High-value customers
- Strong and weak-performing regions
- Monthly and yearly sales trends
- Products contributing significantly to total revenue
- Customer purchasing patterns

> **Note:** Replace the above generic insight statements with the exact numerical findings from your SQL analysis before publishing the repository.

## Project Structure

```text
Retailer-Sales-Data-Analysis/
│
├── README.md
│
├── data/
│   └── retailer_sales.csv
│
├── sql/
│   └── retailer_sales_analysis.sql
│
└── screenshots/
    └── query_results.png
```

## Skills Demonstrated

**SQL | MySQL | Data Analysis | Data Cleaning | Data Aggregation | Business Analysis | Data Interpretation**

## Conclusion

This project demonstrates how SQL can be used to transform raw retailer transaction data into meaningful business insights. The analysis focuses on sales performance, customer behavior, product performance, and regional trends to support data-driven decision-making.

## Author

**Shashwat**

Data Analyst Aspirant
