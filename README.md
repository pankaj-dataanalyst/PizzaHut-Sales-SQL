# Pizza Hut Sales Analysis using SQL
# Project Overview
This project focuses on analyzing Pizza Hut sales data using SQL to understand overall business performance, customer ordering patterns, and revenue generation.
The main objective is to extract meaningful business insights by writing SQL queries and analyzing pizza sales data.

# Project Objectives
- Calculate total orders and total revenue.
- Identify the highest-priced pizza.
- Analyze the most popular pizza sizes.
- Find the top 5 most ordered pizza types.
- Analyze category-wise pizza sales.
- Understand hourly order distribution.
- Calculate average pizzas ordered per day.
- Identify top-performing pizzas based on revenue.
- Calculate percentage contribution to total revenue.
- Analyze cumulative revenue over time.
- Find the top 3 revenue-generating pizzas in each category.

# Tools & Technologies
- SQL
- MySQL
- MySQL Workbench

# Dataset Description
The project uses four main tables:
1. **Orders** – Contains order ID, order date, and order time.
2. **Order Details** – Contains order details ID, order ID, pizza ID, and quantity.
3. **Pizzas** – Contains pizza ID, pizza type ID, size, and price.
4. **Pizza Types** – Contains pizza type ID, name, category, and ingredients.

# SQL Concepts Used
- SELECT, WHERE, ORDER BY
- GROUP BY and aggregate functions
- INNER JOIN
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- RANK() and PARTITION BY
- Date and Time Functions
- ROUND() and SUM()
- Percentage calculations
- Cumulative revenue analysis

# Business Questions Solved
1. Retrieve the total number of orders placed.
2. Calculate the total revenue generated from pizza sales.
3. Identify the highest-priced pizza.
4. Identify the most common pizza size ordered.
5. List the top 5 most ordered pizza types with their quantities.
6. Find the total quantity of each pizza category ordered.
7. Determine the distribution of orders by hour of the day.
8. Find the category-wise distribution of pizzas.
9. Calculate the average number of pizzas ordered per day.
10. Determine the top 3 pizza types based on revenue.
11. Calculate the percentage contribution of each pizza category to total revenue.
12. Analyze cumulative revenue generated over time.
13. Determine the top 3 revenue-generating pizza types for each category.

# Key Findings
- Total Orders: 21,350
- Total Revenue: $817,860.05
- Highest-Priced Pizza: The Greek Pizza ($35.95)
- Most Common Pizza Size: Large (L)
- Average Pizzas Ordered Per Day: 138

# Top 5 Most Ordered Pizza Types
- The Classic Deluxe Pizza
- The Barbecue Chicken Pizza
- The Hawaiian Pizza
- The Pepperoni Pizza
- The Thai Chicken Pizza

# Category-wise Revenue Contribution
- Classic: 26.9%
- Supreme: 25.5%
- Chicken: 24%
- Veggie: 23.7%

# Business Insights
- Large pizzas are the most frequently ordered size.
- Classic pizzas contribute the highest percentage of revenue.
- Chicken pizza varieties perform strongly in terms of revenue.
- Order patterns vary throughout the day, helping identify peak business hours.
- Revenue analysis helps identify high-performing pizza products and categories.

# Project Structure
```text
Pizza-Hut-Sales-Analysis-SQL/
│
├── Dataset/
│   └── pizza_sales_dataset.csv
│
├── SQL/
│   └── Pizza_Hut_Sales_Analysis.sql
│
├── Presentation/
│   └── Pizza_Hut_SQL_Project.pdf
│
└── README.md
```

# Conclusion
Through this project, I gained practical experience in SQL data analysis, joining multiple tables, using aggregate functions, writing subqueries, and applying window functions.
This project helped me understand how SQL can be used to solve real-world business problems and generate meaningful insights from sales data.

# Author
Pankaj Shinde

Aspiring Data Analyst

[LinkedIn Profile](https://www.linkedin.com/in/pankaj-shinde-analyst)
