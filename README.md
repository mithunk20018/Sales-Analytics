# Northwind Traders Sales Analytics

## About the project

I worked on this project using the Northwind Traders dataset. The aim was to understand the company's sales, customers, products, orders, employees and suppliers by analysing the data and presenting the results in Power BI.

I used PostgreSQL for SQL queries, Excel for data checking and exploratory analysis, and Power BI to create the final report.

## Files in this project

CSV Files

This folder has the eight CSV files used in the project: Categories, Customers, Employees, Order Details, Orders, Products, Shippers and Suppliers.

SQL Files

This folder contains the SQL scripts supplied with the dataset for the eight tables.

Excel

The Excel workbook contains the source data, data dictionary, analysis sheets and dashboard. I used it while working through the 15 EDA questions.

Power BI

The Power BI report contains six pages:

1. Sales Overview
2. Customers
3. Orders and Shipping
4. Employees
5. Products
6. Suppliers

Reports

The Detailed Project Report explains the project, data preparation, analysis and findings. The MECE Insights document brings the EDA questions together into four main areas and summarises the results.

Presentations

The Midterm Presentation covers the project and the initial analysis. The Final Presentation covers the main findings and the Power BI report.

## Dataset

The dataset has eight tables. The number of records in each table is:

- Customers: 91
- Employees: 9
- Orders: 830
- Order Details: 2,155
- Products: 77
- Categories: 8
- Suppliers: 29
- Shippers: 3

## Main results

- Total sales revenue is 1,265,793.04.
- There are 830 orders and 2,155 order lines.
- There are 91 customers, and 89 of them placed orders.
- A total of 51,317 units were sold.
- The dataset contains 77 products, 8 categories, 29 suppliers and 9 employees.
- Beverages and Dairy Products together contribute about 39.7% of sales revenue.
- The Medium Value customer group contributes about 54.4% of revenue.
- Four customers in the High Value group contribute about 29.3% of revenue.
- Five products are out of stock, and 17 products are marked as needing reorder.

I calculated revenue using unit price, quantity and discount. Product cost is not available in the dataset, so I have not calculated profit or profit margin.

## Work I completed

I started by reviewing the tables and checking the data. I imported the data into PostgreSQL, checked the record counts and relationships, and cleaned extra spaces in supplier country names.

I used SQL queries with joins, filters, grouping, date functions, CTEs and ranking to answer the analysis questions. I also used Excel for the EDA work and dashboard. After that, I created the Power BI model and report to show the results.

## Things to keep in mind

- The available data ends on 5 June 1996, so June 1996 is only a partial month.
- Product cost is not included, so the results show sales revenue and not profit.
- The inventory information is a snapshot and does not show how stock changed over time.
- The dataset does not include supplier delivery times or product quality details.
- The employee table contains information about nine employees, but it does not directly measure their performance.
- Customer groups are based on spending thresholds.
- Supplier comparisons can be affected by the types and number of products supplied by each supplier.

## Opening the Power BI report

Open `Northwind Traders Power BI Report.pbix` in Power BI Desktop. The report uses PostgreSQL, so refreshing it on another computer requires the database to be set up and the connection details to be updated if needed.
