# Customer Shopping Behavior Analysis

An end-to-end data analytics project that uses **Python**, **PostgreSQL** and **Power BI** to analyze customer shopping behavior and turn it into business insights.

![Customer Shopping Behavior Dashboard](<img width="913" height="513" alt="Customer Behaviour Dashboard" src="https://github.com/user-attachments/assets/a60d49c5-3deb-4760-aeeb-777fe98960cf" />
)

[View the full dashboard image](https://github.com/sarita-tanwar/Customer-Shopping-Behavior-Analysis/blob/main/Customer%20Behaviour%20Dashboard.png)

## Overview
A retail company wants to understand how customer demographics, product preferences, discounts, shipping methods, reviews and subscription status relate to purchasing behavior and revenue.

**Main business question:** How can the company use customer shopping data to identify purchasing trends, improve customer engagement, and optimize marketing and product strategies?

**Project deliverables:**
- Data loading, exploratory data analysis and cleaning in Python
- Business analysis with SQL queries in PostgreSQL
- An interactive Power BI dashboard
- Business insights and recommendations
- A project report

## Dataset
- **Records:** 3,900 purchases
- **Columns:** 18
- **Customer demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method
- **Missing data:** 37 values in the Review Rating column

## Tools and Technologies
| Tool | Purpose |
|------|---------|
| Python (pandas, NumPy, Matplotlib, Seaborn) | Data loading, exploratory analysis, cleaning |
| PostgreSQL | Business analysis with SQL |
| Power BI | Interactive dashboard and visualization |
| GitHub | Version control and documentation |

## Project Workflow
**1. Data loading and exploratory data analysis (Python)**
- Loaded the dataset with pandas
- Checked structure and summary statistics with `df.info()` and `df.describe()`

**2. Data cleaning and processing (Python)**
- Imputed 37 missing review ratings using the median rating of each product category
- Standardized column names to lowercase `snake_case`
- Created an `age_group` column (four age groups) and a `purchase_frequency_days` column
- Removed `promo_code_used` after confirming it matched `discount_applied` in every record
- Confirmed no missing values remained
- Loaded the cleaned data into PostgreSQL

**3. Business analysis (SQL)**
- Revenue by gender
- High-spending discount users
- Top 5 products by average rating
- Standard vs. Express shipping comparison
- Subscribers vs. non-subscribers
- Top 5 discount-dependent products
- Customer segmentation (New, Returning, Loyal)
- Top 3 products per category
- Repeat buyers and subscription status
- Revenue by age group

**4. Dashboard (Power BI)**
- Built an interactive dashboard with KPIs, charts and slicers

**5. Documentation**
- Wrote the project report with findings and recommendations

## Dashboard
[View the dashboard image](https://github.com/sarita-tanwar/Customer-Shopping-Behavior-Analysis/blob/main/Customer%20Behaviour%20Dashboard.png)

**KPIs:** Total Customers, Total Revenue, Average Purchase Amount, Average Review Rating

**Visuals:**
- Customer distribution by subscription status
- Revenue by gender
- Revenue by category
- Revenue by age group
- Top 7 products by revenue

**Slicers:** Subscription status, Gender, Category, Shipping type, Payment method, plus a Reset button to clear all filters

## Results
**Overall:** 3,900 customers | $233,081 total revenue | $59.76 average purchase | 3.75 average review rating

- **Revenue by gender:** Male $157,890 | Female $75,191
- **Subscription status:**

  | Status | Customers | Avg. spend | Total revenue |
  |--------|-----------|-----------|---------------|
  | Subscribers | 1,053 | $59.49 | $62,645 |
  | Non-subscribers | 2,847 | $59.87 | $170,436 |

- **Revenue by category:** Clothing about $104K | Accessories $74K | Footwear $36K | Outerwear $19K
- **Revenue by age group:** Young Adult $62,143 | Middle-aged $59,197 | Adult $55,978 | Senior $55,763
- **Average purchase by shipping type:** Standard $58.46 | Express $60.48
- **Customer segments:** Loyal 3,116 | Returning 701 | New 83
- **Top 5 products by rating:** Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78)
- **Top 5 discount-dependent products:** Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%)

## Business Recommendations
- **Grow subscriptions:** test clear member benefits, such as exclusive offers or early access, and track subscription rate, repeat purchases and revenue per customer.
- **Strengthen customer loyalty:** use the New, Returning and Loyal segments to tailor follow-ups and rewards, and monitor repeat-purchase rate and time between purchases.
- **Optimize discount strategy:** identify products frequently bought with discounts, then compare sales and profit to avoid unnecessary markdowns.
- **Improve product positioning:** promote products that combine strong sales with high ratings, and investigate lower-rated products before increasing promotion.
- **Refine targeted marketing:** use age-group, category and gender views to design campaign tests, and compare conversion, average order value and profit before shifting budget.

## Skills Demonstrated
- Data cleaning and preparation with Python (pandas, NumPy)
- Exploratory data analysis and data visualization (Matplotlib, Seaborn)
- Feature engineering and missing-value treatment
- SQL analysis: aggregations, ranking, segmentation and comparisons in PostgreSQL
- Interactive dashboard design with slicers in Power BI
- KPI tracking and business storytelling
- Turning data into actionable business recommendations
- Project documentation and version control with GitHub

## Author
**Sarita Tanwar** | Data Analyst

- [LinkedIn](https://www.linkedin.com/in/saritatanwar/)
- [GitHub](https://github.com/sarita-tanwar)
