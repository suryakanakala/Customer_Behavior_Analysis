# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, product performance, discount dependency, and subscription trends.

The project uses an end-to-end data analytics workflow involving **Python, MySQL, and Power BI** to transform raw customer data into meaningful business insights.

The dataset contains **3,900 purchase records and 18 columns**, providing information about customer demographics, shopping habits, product details, and purchasing behavior.

## 🎯 Project Objectives

- Analyze customer purchasing patterns and spending behavior.
- Understand revenue distribution across different customer segments.
- Identify popular products and highly rated products.
- Analyze the impact of discounts on customer purchases.
- Compare subscribers and non-subscribers.
- Understand customer segmentation based on previous purchases.
- Build an interactive dashboard to communicate business insights.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data Cleaning and Exploratory Data Analysis |
| Pandas | Data Manipulation |
| MySQL | SQL Queries and Business Analysis |
| Power BI | Data Visualization and Dashboard Development |

## 📂 Project Workflow

### 1. Python – Data Cleaning & Exploratory Data Analysis

Performed initial data exploration and preprocessing using Python.

**Tasks performed:**

- Imported and explored the dataset using Pandas.
- Inspected dataset structure using `info()` and `describe()`.
- Checked and handled missing values.
- Identified 37 missing values in the Review Rating column.
- Handled missing ratings using category-wise median imputation.
- Renamed columns into snake_case format.
- Created age groups for customer segmentation.
- Created purchase frequency features.
- Checked redundant columns and removed unnecessary fields.
- Connected Python with MySQL and transferred the cleaned dataset.

### 2. MySQL – Business Analysis

Used MySQL to perform business-oriented analysis and answer 10 important business questions.

**Business questions explored:**

1. Revenue Analysis by Gender – Compared total purchase revenue between male and female customers.

2. Discount and Purchase Behavior – Identified customers who used discounts and made purchases above or equal to the average purchase amount.

3. Product Rating Analysis – Identified the top 5 products based on average customer ratings.

4. Shipping Type Analysis – Compared average purchase amounts across different shipping types.

5. Subscription Analysis – Compared customer count, average spending, and total revenue between subscribers and non-subscribers.

6. Discount Dependency Analysis – Identified products with the highest percentage of purchases involving discounts.

7. Customer Segmentation – Classified customers into New, Returning, and Loyal segments based on previous purchases.

8. Product Popularity Analysis – Identified the top 3 most purchased products within each category.

9. Repeat Buyer Analysis – Analyzed subscription behavior among customers with more than 5 previous purchases.

10. Revenue Analysis by Age Group – Evaluated revenue contribution across different customer age groups.

### 3. Power BI – Interactive Dashboard

Developed an interactive Power BI dashboard to visualize customer shopping behavior and business performance.

**Dashboard highlights:**

- Total Purchase Records
- Total Revenue
- Average Purchase Amount
- Average Review Rating
- Revenue by Gender
- Revenue by Age Group
- Top Performing Products
- Subscription Analysis
- Customer Segmentation
- Discount Impact Analysis

Interactive filters were included to explore customer and purchase patterns from different perspectives.

## 📊 Key Business Insights

### Overall Performance

| Metric | Value |
|---|---:|
| Total Purchase Records | 3,900 |
| Total Revenue | $233,081 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

### Revenue by Gender

| Gender | Total Revenue |
|---|---:|
| Male | $157,890 |
| Female | $75,191 |

### Subscription Analysis

| Subscription Status | Customers | Average Spend | Total Revenue |
|---|---:|---:|---:|
| Subscribers | 1,053 | $59.49 | $62,645 |
| Non-Subscribers | 2,847 | $59.87 | $170,436 |

### Customer Segmentation

| Customer Segment | Customer Count |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

### Top 5 Products by Average Rating

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Performing data cleaning and preprocessing using Python.
- Handling missing values using statistical techniques.
- Creating new features for better analysis.
- Connecting Python with MySQL.
- Writing SQL queries to solve business problems.
- Performing customer segmentation and revenue analysis.
- Building interactive dashboards using Power BI.
- Translating raw data into meaningful business insights.

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Python/
│   └── Data_Cleaning_and_EDA.ipynb
│
├── SQL/
│   └── Business_Analysis.sql
│
├── PowerBI/
│   └── Customer_Shopping_Dashboard.pbix
│
├── Images/
│   └── Dashboard.png
│
└── README.md
```

## 🚀 Conclusion

This project demonstrates an end-to-end data analytics workflow, starting from raw data exploration and cleaning to SQL-based business analysis and interactive dashboard development.

It helped me strengthen my technical skills while developing a better understanding of how data analytics can support business decision-making.

**This is another step forward in my journey toward becoming a Data Analyst.**

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

#Python #SQL #MySQL #PowerBI #DataAnalytics #BusinessIntelligence
