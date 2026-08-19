# Bumby Wool Exploratory Data Analysis

## About the Project

This project presents an Exploratory Data Analysis (EDA) of Bumby Wool’s Shopify sales and customer data covering the period from April 1 to July 13, 2026.

The analysis examines:

* Revenue and order value trends
* Customer purchasing behavior
* Customer segmentation
* Product category performance
* Order fulfillment status
* Discount code usage
* Data anomalies and outliers

The goal is to identify meaningful business patterns, understand customer behavior, evaluate product performance, and uncover areas where Bumby Wool can improve sales, retention, and operational performance.

---

## My Role

In this project, I acted as a data analyst responsible for:

* Reviewing and analyzing cleaned Shopify transaction data
* Calculating descriptive statistics and key business metrics
* Identifying trends and patterns in customer and sales data
* Segmenting customers based on purchasing behavior
* Evaluating product category performance
* Investigating unusual transactions and data quality issues
* Creating visualizations to communicate key findings
* Developing preliminary business hypotheses and recommendations

---

## Skills & Tools

### Tools

* Python
* Shopify Data
* Microsoft Excel
* Data Visualization Tools

### Skills

* Exploratory Data Analysis (EDA)
* Data cleaning and preparation
* Descriptive statistics
* Customer segmentation
* Revenue analysis
* Product performance analysis
* Data visualization
* Outlier detection
* Business insight generation

---

## Project Highlights

### Revenue & Order Analysis

* Analyzed 151 valid orders after excluding flagged test and cancelled transactions
* Identified total revenue of approximately $27,617.85
* Calculated an average order value of $182.90
* Identified a median order value of $101.14
* Found that a small number of large orders significantly increased the average order value

**Key Insight:**

The median order value provides a more representative view of a typical customer purchase because the dataset contains several unusually large orders.

---

### Revenue Trend Analysis

* Examined monthly revenue from April through July 2026
* Identified strong revenue growth during the early months of the analysis period
* Compared monthly sales performance to identify emerging trends

**Key Insight:**

Revenue showed a positive early trajectory, with May and June among the strongest periods in the available data.

---

### Customer Segmentation

* Analyzed 2,341 customer records
* Segmented customers into:

  * Never Purchased / Lead / Subscriber
  * One-Time Customer
  * Repeat Customer
* Identified 2,213 customers who had never purchased
* Identified 110 one-time customers
* Identified 18 repeat customers

**Key Insight:**

Approximately 94.5% of customer records had never completed a purchase, while only about 14% of actual buyers became repeat customers, highlighting a significant opportunity for customer retention strategies.

---

### Product Performance Analysis

* Compared revenue across product categories
* Identified Tops and Diaper Covers as leading revenue-generating product types
* Found Sweaters and Bottoms to be additional strong-performing categories
* Considered catalog-matching limitations when interpreting product performance

**Key Insight:**

Tops and Diaper Covers appear to be important revenue drivers and may deserve greater marketing and inventory attention.

---

### Order Fulfillment Analysis

* Reviewed fulfillment status across customer orders
* Identified that approximately 80% of orders were fully fulfilled
* Found that roughly 20% were unfulfilled or partially fulfilled

**Key Insight:**

The proportion of unfulfilled and partially fulfilled orders may indicate an operational or fulfillment process issue that should be monitored.

---

### Discount Usage Analysis

* Compared order values between customers who used discount codes and those who did not
* Found that discounted orders had a slightly higher median order value
* Observed that discount codes may be associated with larger customer baskets

**Key Insight:**

Discounts do not appear to be reducing order value and may instead encourage customers to place larger orders.

---

### Outlier & Data Quality Analysis

* Identified 14 cancelled $0 orders likely associated with internal testing
* Detected a large $5,963 order containing 33 line items
* Identified a 360-unit draft order as an unusual transaction
* Found that approximately 46% of line items could not be matched to the current product catalog
* Documented unusual records rather than automatically removing them

**Key Insight:**

Maintaining transparency around anomalies and outliers improves the reliability and auditability of the analysis.

---

## Business Value

* Identified important revenue and purchasing patterns
* Highlighted high-performing product categories
* Established a baseline repeat-purchase rate for future comparison
* Identified opportunities for customer retention campaigns
* Highlighted potential fulfillment bottlenecks
* Evaluated the relationship between discounts and customer spending
* Identified data quality and catalog-matching issues that may affect future analysis
* Provided evidence-based insights to support marketing, inventory, customer retention, and operational decisions
