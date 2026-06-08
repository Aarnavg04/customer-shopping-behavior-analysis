# Customer Shopping Behavior Analysis

An end-to-end data analytics project examining retail customer purchasing patterns across 3,900 transactions. The analysis spans data cleaning and feature engineering in Python, structured business queries in SQL, and an interactive dashboard in Power BI.

---

## Project Files

| File | Description |
|---|---|
| `Data Analytics Project.ipynb` | Data cleaning, feature engineering, and PostgreSQL ingestion |
| `Customer beahvior analysis_2.sql` | Ten SQL business queries against the cleaned dataset |
| `customer_shopping_behavior.csv` | Raw dataset (3,900 rows, 18 columns) |
| `customer_behavior_dashboard.pbix` | Power BI dashboard |
| `Customer Behavior Dashboard.png` | Dashboard screenshot |
| `Customer_Shopping_Behavior_Analysis.pdf` | Final written report |
| `Customer_Shopping_Behavior_Analysis.pptx` | Presentation slides |
| `Business_Problem_Statement.pdf` | Project brief and problem definition |

---

## Dataset

The dataset contains 3,900 retail transactions with the following fields:

- **Demographics:** Customer ID, Age, Gender, Location
- **Transaction:** Item Purchased, Category, Purchase Amount (USD), Season
- **Behavior:** Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases
- **Feedback:** Review Rating

---

## Python: Data Cleaning and Preparation

Performed in `Data Analytics Project.ipynb`:

- Imputed 37 missing `Review Rating` values using category-level medians
- Standardized all column names to snake_case
- Engineered an `age_group` feature using quartile-based binning (Young Adult, Adult, Middle-aged, Senior)
- Engineered a `purchase_frequency_days` feature by mapping frequency labels to numeric day values
- Dropped `promo_code_used` after confirming it was 100% identical to `discount_applied`
- Loaded the cleaned DataFrame into a PostgreSQL database using SQLAlchemy

---

## SQL: Business Analysis

Ten queries written against the PostgreSQL table `customer_behavior.customer`:

1. Total revenue by gender
2. Discount users who spent above the average purchase amount
3. Top 5 products by average review rating
4. Average purchase amount by shipping type (Standard vs. Express)
5. Subscriber vs. non-subscriber spend and revenue comparison
6. Top 5 products by discount application rate
7. Customer segmentation by purchase history (New, Returning, Loyal)
8. Top 3 most purchased products per category using window functions
9. Subscription likelihood among repeat buyers (more than 5 previous purchases)
10. Revenue contribution by age group

---

## Power BI Dashboard

The `customer_behavior_dashboard.pbix` file contains an interactive dashboard visualizing key metrics including revenue breakdowns, customer segments, product performance, and purchasing patterns by season and location.

---

## Tools and Technologies

- **Python:** pandas, SQLAlchemy, psycopg2
- **SQL:** PostgreSQL
- **Visualization:** Power BI
- **Environment:** Jupyter Notebook
