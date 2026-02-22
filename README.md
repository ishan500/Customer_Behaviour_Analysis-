# Customer_Behaviour_Analysis-
1. Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories.

The objective is to uncover insights into:

. Customer spending patterns

. Demographic-based revenue trends

. Subscription behavior

. Product performance

. Discount impact on revenue

The analysis combines Python (EDA & data cleaning), SQL (business queries), and Power BI (dashboard visualization) to generate actionable business recommendations.

2. Dataset

Dataset Size

Rows: 3,900

Columns: 18

Key Features

Customer Demographics: Age, Gender, Location, Subscription Status

Purchase Details: Item Purchased, Category, Purchase Amount, Season, Size, Color

Shopping Behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

Data Quality

37 missing values in Review Rating

Redundant column identified (Promo Code Used)

Column names standardized to snake_case

3. Tools & Technologies

Python (Pandas, NumPy, Matplotlib/Seaborn) – Data Cleaning & EDA

PostgreSQL / MySQL / SQL Server – Business Query Analysis

Power BI – Interactive Dashboard

Jupyter Notebook – Analysis Workflow

Git/GitHub – Version Control

4. Project Steps
Step 1: Data Preparation (Python)

Loaded dataset using pandas

Used df.info() and df.describe() for initial exploration

Handled missing values in review_rating using median rating by category

Renamed columns to snake_case

Created new features:

age_group (age binning)

purchase_frequency_days

Removed redundant column (promo_code_used)

Exported cleaned dataset to PostgreSQL for SQL analysis .
Step 2: Business Analysis (SQL)

Performed structured queries to answer key business questions:

Revenue comparison by gender

High-spending customers using discounts

Top 5 highest-rated products

Shipping type impact on purchase amount

Subscribers vs non-subscribers revenue comparison

Discount-dependent products

Customer segmentation (New, Returning, Loyal)

Top 3 products per category

Repeat buyers and subscription likelihood

Revenue contribution by age group .
5. Dashboard (Power BI)

An interactive Power BI dashboard was created to visualize:

Revenue by gender

Revenue by age group

Subscription performance

Customer segmentation distribution

Top-rated and top-selling products

Discount usage trends

Shipping type comparison

The dashboard enables stakeholders to quickly identify growth opportunities and revenue drivers.

6. Results & Key Insights

Subscribers generate higher average revenue than non-subscribers

Loyal customers significantly contribute to total revenue

Certain products are heavily discount-dependent

Express shipping users show higher average purchase value

Specific age groups contribute more to total revenue

Top-rated products align with best-selling categories .

7. Business Recommendations

Boost Subscriptions: Promote exclusive benefits for subscribers

Loyalty Programs: Incentivize repeat buyers to move into Loyal segment

Optimize Discounts: Monitor discount-heavy products to protect margins

Targeted Marketing: Focus campaigns on high-revenue age groups

Product Positioning: Highlight top-rated and best-selling products . 

Conclusion

This project demonstrates an end-to-end data analytics workflow — from data cleaning and exploratory analysis to SQL-based business insights and dashboard storytelling — showcasing strong skills in data analysis, business thinking, and visualization.

