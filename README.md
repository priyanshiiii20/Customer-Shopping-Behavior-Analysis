# Customer Shopping Behavior Analysis
<img width="1774" height="887" alt="Project Overview and Shopping Insights" src="https://github.com/user-attachments/assets/3570ef2e-69b7-4141-8681-6bd4ad4a2c46" />

### End-to-End Data Analytics Project | Python | PostgreSQL | Power BI

## 📌 Project Overview

This project focuses on analyzing customer shopping behavior using a dataset containing 3,900 purchase records and 18 columns. The objective is to understand customer preferences, purchasing patterns, product performance, revenue trends, and subscription behavior.

Python was used for data cleaning and preparation, PostgreSQL for SQL-based business analysis, and Power BI for interactive dashboard development.

## 🛠️ Tools & Technologies

- **Python:** Data cleaning and preprocessing.
- **Pandas & NumPy:** Data manipulation and analysis.
- **Jupyter Notebook:** Python development environment.
- **PostgreSQL:** Database management.
- **SQL:** Business queries and data analysis.
- **SQLAlchemy & Psycopg2:** Connecting Python with PostgreSQL.
- **Power BI:** Dashboard development and visualization.
- **GitHub:** Project documentation and version control.

## 🔄 Project Workflow

### 1. Data Cleaning & Preparation – Python

- Imported and explored the dataset using Pandas.
- Checked missing values and data inconsistencies.
- Handled 37 missing Review Rating values using category-wise median imputation.
- Standardized column names into snake_case.
- Created new features such as `age_group` and `purchase_frequency_days`.
- Removed the redundant `promo_code_used` column.
- Prepared the cleaned dataset for database integration.

### 2. Database Integration – PostgreSQL

- Created a PostgreSQL database.
- Connected Python to PostgreSQL using SQLAlchemy and Psycopg2.
- Transferred the cleaned Pandas DataFrame into a PostgreSQL table.
- Verified the imported records and prepared the database for SQL analysis.

### 3. Business Analysis – SQL

Wrote and executed SQL queries in PostgreSQL to answer important business questions:

- Revenue analysis by gender.
- High-spending customers using discounts.
- Top 5 products based on customer ratings.
- Comparison of Standard and Express shipping.
- Subscribers vs. non-subscribers analysis.
- Discount-dependent product identification.
- Customer segmentation (New, Returning, and Loyal).
- Top 3 products in each category.
- Repeat buyers and subscription analysis.
- Revenue contribution by age group.

**SQL Concepts Used:** SELECT, WHERE, GROUP BY, ORDER BY, SUM, AVG, COUNT, CASE WHEN, Subqueries, CTEs, and Window Functions.

### 4. Dashboard Development – Power BI

Created an interactive Power BI dashboard to visualize customer shopping behavior and business performance.

**Key Dashboard Metrics:**
- Total Customers
- Total Revenue
- Average Purchase Amount
- Average Review Rating
- Revenue by Gender
- Revenue by Category
- Revenue by Age Group
- Top 10 Products by Revenue
- Customer Distribution by Subscription Status

**Interactive Slicers:** Subscription Status, Gender, Category, Shipping Type, and Payment Method.

## 📊 Key Insights

- Male customers generated higher total revenue than female customers.
- Non-subscribers contributed more total revenue than subscribers.
- Loyal customers represented the largest customer segment.
- Young Adult customers generated the highest revenue among age groups.
- Express shipping had a higher average purchase amount than Standard shipping.

## 💡 Business Recommendations

- Improve subscription programs with exclusive customer benefits.
- Strengthen customer loyalty through personalized offers.
- Optimize discount strategies.
- Promote products with strong sales and customer ratings.
- Develop targeted marketing campaigns based on customer demographics.

## 🎓 Key Learnings

- Practical experience in data cleaning and preprocessing.
- Connecting Python with PostgreSQL.
- Writing SQL queries to solve business problems.
- Performing customer segmentation and revenue analysis.
- Creating interactive Power BI dashboards.
- Converting raw data into meaningful business insights.

## 👩‍💻 Author

**Priyanshi Prakash Deoghare**

BCA Student | Aspiring Data Analyst

**Skills:** Python | SQL | PostgreSQL | Power BI | Excel

---

⭐ If you find this project useful, feel free to explore the repository!
