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

## Key Results

Answers to the SQL business questions above, computed against the cleaned 3,900-row dataset:

| Question | Result |
|---|---|
| Revenue by gender | Male \$157,890 (68% of customers) vs. Female \$75,191 |
| Discount users spending above average (\$59.76) | 839 customers |
| Top-rated products | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) avg. rating |
| Avg. purchase: Express vs. Standard shipping | \$60.48 vs. \$58.46 — a \$2.02 difference |
| Subscribers vs. non-subscribers | Non-subscribers: 2,847 customers, \$59.87 avg spend, \$170,436 total. Subscribers: 1,053 customers, \$59.49 avg spend, \$62,645 total |
| Highest discount-rate products | Hat (50.0%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%) |
| Customer segments (New / Returning / Loyal) | New: 83, Returning: 701, Loyal: 3,116 |
| Repeat buyers (>5 previous purchases) by subscription | 2,518 non-subscribers vs. 958 subscribers |
| Revenue by age group | Young Adult \$62,143 > Middle-aged \$59,197 > Adult \$55,978 > Senior \$55,763 |

**Takeaway:** subscription status barely moves average spend per transaction (\$59.49 vs. \$59.87) — subscriber revenue is lower mainly because there are fewer subscribers, not because they spend less per visit. That's a materially different story than "subscribers are more valuable," and it's the kind of thing a purely visual dashboard can hide.

---

## Power BI Dashboard

The `customer_behavior_dashboard.pbix` file contains an interactive dashboard visualizing key metrics including revenue breakdowns, customer segments, product performance, and purchasing patterns by season and location.

---

## Tools and Technologies

- **Python:** pandas, SQLAlchemy, psycopg2
- **SQL:** PostgreSQL
- **Visualization:** Power BI
- **Environment:** Jupyter Notebook
