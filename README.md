# BigQuery SQL Data Analysis Project: TARGET (Business Case)

# Project Overview
This is a Case study contains the data from the company called TARGET. The requirement is to solve various business-related problems using SQL (Big query). The Data is ranged between September 2016 to October 2018 with approximately 1 lakh records (99441 rows). 

# Dataset Description
Source: Custom Data FROM Institute
Size: 99441 rows and 5 columns
Tables Used: customers, geolocation, order_items, order_reviews, orders, payments, products, sellers.

# Business Problem Statement
This SQL case study simulates the role of a Data Analyst at Target, where the goal is to analyze a real-world e-commerce dataset using SQL and generate actionable business insights. The analysis includes data exploration, customer distribution, order trends, seasonality, payment analysis, state-wise sales and freight performance, delivery time evaluation, and year-over-year business growth. The project demonstrates how SQL can be used to solve practical business problems and support strategic decision-making.

## 🛠️ Tech Stack & SQL Concepts Used
Platform:Google BigQuery, SQL. 
Key concepts applied: CTEs, INNER JOINs, Aggregate Functions, Date & Time Functions, CASE Statements, 
Data Aggregation, Exploratory Data Analysis (EDA), Business Analytics.

## 📈 Key Insights & Solutions
In-depth Exploration:
Is there a growing trend in the no. of orders placed over the past years?
The trend in the number of orders was increasing year by year. Which indicates that the business performance was going well. The total orders were 329 in the year 2016, whereas the orders 54011 in the year 2018. This can be further segregated by only the delivered order to get absolute sale
performance of the business. i.e., 2016-267, 2017-43428, 2018-52783.

## Actionable Insights & Recommendations.
Through the analysis I have found that the state SP appeared in many queried such as highest orders, 
number of customers etc. I could see there are many orders were delivered before estimated date. 
From the last query I can see that credit card is most used among all payment type.
Recommendations:
Delivery Time: Since we can see that many deliveries are done early and the estimation is far. 
This gap can be re calculated so that the customer expects for a sooner delivery estimation. 
Taking a long estimation on delivery is safe for business but there is also a psychological factor that customer may feel it is too long, 
let’s go with instant orders.
Freight Cost: I could see some states have higher freight cost. The company must review the contract regarding the freight and other facts for delivery. 
There are deliveries with lesser days but the freight cost is not accordingly reduced.
Payment options: There are good number of options for payment like UPI, Credit Card etc. 
the most preferred payment option is Credit card. Also, when I see the number of orders in UPI transaction it is close to 20K. 
so which is indicating there are customers who prefer instant order placing, improvisation on this aspect can help company for more business.

