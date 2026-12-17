# E-Commerce-Order-Management-System
E-Commerce Order Management System using MySQL 8.0

# 🛒 E-Commerce Order Management System

## 📌 Project Overview

The **E-Commerce Order Management System** is a relational database project developed using **MySQL 8.0** to manage and organize the core operations of an online shopping platform.

The project focuses on managing customer information, delivery addresses, product categories, products, orders, order items, payments, and shipments through a structured relational database.

It demonstrates the practical implementation of SQL concepts such as database design, primary keys, foreign keys, constraints, CRUD operations, joins, aggregate functions, views, stored procedures, and triggers.

## 🎯 Project Objectives

- Design and implement a relational database for an e-commerce platform.
- Maintain customer, product, order, payment, and shipment information.
- Establish relationships between tables using primary and foreign keys.
- Retrieve meaningful information using SQL queries and JOIN operations.
- Automate database operations using stored procedures and triggers.
- Maintain data accuracy and consistency using constraints.

## 🗂️ Database Structure

The project consists of **8 main tables**:

| Table | Description |
|---|---|
| Customer | Stores customer details and contact information. |
| Address | Maintains customer delivery addresses. |
| Category | Stores product categories. |
| Product | Maintains product details, prices, and stock quantities. |
| Orders | Stores customer order information and order status. |
| Order_Item | Connects orders with products and maintains quantities and prices. |
| Payment | Stores payment details, methods, and payment status. |
| Shipment | Maintains shipment tracking and delivery information. |

## ⚙️ Operations Implemented

### 1. Database and Table Management
- Create and manage databases.
- Create tables with appropriate data types.
- Define primary keys and foreign keys.
- Establish relationships between tables.
- Apply constraints such as NOT NULL, UNIQUE, DEFAULT, and CHECK.

### 2. CRUD Operations
- **CREATE:** Insert new customers, products, orders, and payment records.
- **READ:** Retrieve customer, product, order, and shipment information.
- **UPDATE:** Modify product details, stock quantities, payment status, and order status.
- **DELETE:** Remove records while maintaining referential integrity.

### 3. SQL Queries and Filtering
- Retrieve records using SELECT.
- Filter records using WHERE.
- Sort results using ORDER BY.
- Remove duplicate results using DISTINCT.
- Perform calculations using aggregate functions.
- Group records using GROUP BY.
- Filter grouped results using HAVING.

### 4. JOIN Operations

Implemented JOIN operations to retrieve related information from multiple tables:

- **INNER JOIN:** Retrieve matching records from related tables.
- **LEFT JOIN:** Retrieve all records from the left table and matching records from the right table.
- **RIGHT JOIN:** Retrieve all records from the right table and matching records from the left table.
- **Multiple-table JOIN:** Combine Customer, Orders, Order_Item, Product, and other related tables to generate detailed reports.

### 5. Aggregate Functions

Used SQL aggregate functions to perform calculations and generate useful insights:

- COUNT() – Count records.
- SUM() – Calculate total sales and payments.
- AVG() – Calculate average product prices.
- MIN() – Find the minimum value.
- MAX() – Find the maximum value.

## 👁️ Views Implemented

Views are created to simplify complex queries and retrieve frequently required information.

- **Customer_Order_View:** Displays customer details along with their order information.
- **Product_Category_View:** Displays products with their corresponding categories, prices, and stock quantities.

## 🔄 Stored Procedures

Implemented reusable stored procedures using IN, OUT, and INOUT parameters.

| Procedure | Functionality |
|---|---|
| GetCustomerOrders | Retrieves all orders belonging to a particular customer using an IN parameter. |
| GetTotalSales | Calculates total successful payments using an OUT parameter. |
| UpdateOrderStatus | Updates an order's status using an INOUT parameter. |

## ⚡ Triggers Implemented

Implemented database triggers to automate important operations.

1. **CheckProductStock:** A BEFORE INSERT trigger that checks product availability before inserting an order item. It prevents orders exceeding the available stock.

2. **ReduceProductStock:** An AFTER INSERT trigger that automatically reduces the available product stock when a new order item is inserted.

3. **ConfirmOrderAfterPayment:** An AFTER UPDATE trigger that automatically changes a pending order's status to CONFIRMED when its payment status becomes PAID.

## 🛠️ Technologies Used

- **Database:** MySQL 8.0
- **Interface:** MySQL 8.0 Command Line Client
- **Language:** SQL
- **Database Design:** Entity Relationship (ER) Diagram

## 📚 SQL Concepts Demonstrated

- Relational Database Management System (RDBMS)
- Entity Relationship Modelling
- Primary Keys and Foreign Keys
- Referential Integrity
- Constraints
- CRUD Operations
- Filtering and Sorting
- Aggregate Functions
- GROUP BY and HAVING
- Subqueries
- INNER JOIN, LEFT JOIN and RIGHT JOIN
- Multiple-table JOINs
- Views
- Stored Procedures
- IN, OUT and INOUT Parameters
- Triggers
- Automatic Stock Management
- Order and Payment Status Management

## 🚀 Project Outcome

This project provides practical experience in designing and implementing a relational database for an e-commerce application.

It demonstrates how multiple related tables work together, how SQL queries retrieve meaningful information, and how views, stored procedures, and triggers simplify and automate database operations.

The project helped strengthen my understanding of MySQL, relational database concepts, database management, and real-world SQL implementation.

---

**Developed as a SQL Database Management Project | MySQL 8.0**
