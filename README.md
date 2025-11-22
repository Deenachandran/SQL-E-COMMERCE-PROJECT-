📦 E-Commerce Data Management System
SQL Project | Data Engineering | End-to-End Database Operations

This project demonstrates end-to-end SQL skills by designing and implementing an E-Commerce Data Management System capable of managing customer data, orders, loyalty points, product stock, sales classification, and automated workflows using stored procedures, triggers, joins, pivoting, and ranking techniques.

The goal of this project is to create optimized SQL-based solutions that automate business logic, enhance data quality, and support analytical reporting for an online retail platform.

🏗️ Tech Stack

SQL (MySQL / PostgreSQL / SQL Server compatible)

Stored Procedures

Triggers

Joins & Subqueries

Ranking Functions

Pivoting Techniques

Data Aggregation & Classification

📘 Project Overview
✔️ Task 1: Loyalty Points Update

Update customer loyalty points based on age category:

< 25 years → +10 points

25–40 years → +20 points

> 40 years → +5 points

✔️ Task 2: Country-wise Order Value & Sales Category

Compute total order value per country and classify:

> 100000 → High

50000–100000 → Medium

< 50000 → Low

✔️ Task 3: Pivot Order Quantity by Payment Method

Generate pivot-style summary:

credit_card_qty

paypal_qty

cash_qty

**✔️ Task 4: Top 3 Customers by Spending (Using RANK)`

Find top 3 highest-spending customers using ranking functions.

✔️ Task 5: High-Demand Products

Identify products ordered more than the average order quantity.

✔️ Task 6: Stored Procedure – Orders by Customer

Create a stored procedure to fetch all orders by a given customer_id.

✔️ Task 7: Stored Procedure – Customer Total Spending (IN OUT Parameter)

Return the total spending of a customer using IN OUT parameters.

✔️ Task 8: Trigger – Default Loyalty Points

Automatically set loyalty points to 0 if NULL during insertion.

✔️ Task 9: Trigger – Auto Deduct Stock on New Order

After inserting a new order:

Reduce stock in the product table.

Ensure real-time inventory updates.

📊 Project Highlights

Real-world SQL concepts applied for business operations

Automated workflows using triggers

Reusable stored procedures

Clean analytical outputs for each task

Covers beginner → intermediate → advanced SQL topics

Ideal for Data Engineer / SQL Developer portfolio
