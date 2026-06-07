# Project 3: Advanced Sales Data Analytics (SQL)

## Project Overview
This project focuses on performing end-to-end sales data analysis using SQL. The dataset was first loaded into a relational database, followed by schema setup, data transformation, and advanced analytical queries to extract meaningful business insights.

## Objectives
- Load and structure raw CSV data into a relational database
- Clean and standardize dataset using SQL operations
- Perform exploratory and advanced business analysis
- Generate KPI-driven insights using SQL queries

## Tech Stack & Tools
- MySQL / PostgreSQL
- SQL (Structured Query Language)
- SQL Workbench / DB Client
- CSV Dataset (`Dataset For Projects.csv`)

## Dataset Information
- Source File: `Dataset For Projects.csv`
- Final Table: `sales`
- Database: `intern`

## Data Preparation & Setup
- Created database schema (`intern`)
- Imported raw CSV dataset into SQL table
- Modified column data types (e.g., converted date fields to `DATE`)
- Renamed and structured table as `sales` for analysis readiness

## Key SQL Operations Performed

### 1. Data Cleaning & Setup
- Schema creation and table setup
- Data type correction (especially date fields)
- Basic validation of imported dataset

### 2. Data Filtering
- Filtered orders based on conditions like:
  - `OrderStatus = 'Shipped'`
  - `PaymentMethod = 'Credit Card'`

### 3. Aggregation & KPIs
- Total Revenue calculation
- Average Order Value (AOV)
- Total Units Sold
- Product-wise revenue and quantity analysis

### 4. Business Analysis Queries
- Identified top-performing products using `GROUP BY`
- Applied `HAVING` clause to filter high revenue products (> 50,000)
- Monthly revenue trend analysis using time-based grouping
- Identified top 3 payment methods
- Most frequently used coupon codes

## Key Insights
- High-performing products contribute significantly to overall revenue
- Certain payment methods dominate transaction volume
- Coupon usage patterns influence sales distribution
- Revenue trends show seasonal or monthly variations

## How to Run This Project
1. Open MySQL / PostgreSQL Workbench
2. Create database:
   ```sql
   CREATE DATABASE intern;
   ```
3. Import `Dataset For Projects.csv` into your SQL environment
4. Open and execute `Project 3.sql` step-by-step
5. Analyze output tables and results

## Outcome
This project demonstrates strong SQL skills in:
- Data cleaning
- Business problem solving
- KPI extraction
- Real-world sales analytics

## Author
Ansh Pandey

## Project Type
Advanced SQL-Based Sales Data Analysis
