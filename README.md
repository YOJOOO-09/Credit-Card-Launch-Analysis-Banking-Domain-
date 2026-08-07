# 💳 Credit Card Launch Analysis (Banking Domain)

## 📌 Overview

This project analyzes customer spending behavior to support the launch of a new credit card for a legacy Indian bank. The objective is to identify high-value customer segments, determine the optimal launch period, analyze spending patterns, and recommend product features using historical transaction data.

The analysis was performed using **SQL** for data exploration and aggregation and **Power BI** for interactive visualization and business insights.

---

# 🏦 Business Context

A leading Indian bank plans to introduce a new credit card to expand its product portfolio. Before a nationwide rollout, management requested a pilot analysis to answer key business questions:

- Who are the ideal customers for the new credit card?
- How and where do they spend?
- When is the best time to launch?
- Which features are most likely to drive adoption and encourage repeat usage?

---

# 🎯 Objectives

- Analyze customer demographics and spending behavior.
- Measure income utilization to assess credit readiness.
- Identify high-value customer segments.
- Discover key spending categories.
- Recommend an effective launch strategy based on historical data.

---

# 🗂️ Dataset Description

The dataset contains information for approximately **4,000 customers** across five major Indian cities and consists of two relational tables.

## 📋 `dim_customers`

Customer-level attributes:

- Customer ID
- Age Group
- Gender
- Occupation
- City
- Monthly Income

---

## 💳 `fact_spends`

Transaction-level details:

- Customer ID
- Spending Category
- Transaction Amount
- Transaction Month

Both tables are linked using **Customer ID**, enabling customer-level spending analysis across different demographics and regions.

---

# 🛠️ Tools & Technologies

- SQL (PostgreSQL/MySQL)
- Power BI
- Power Query
- DAX
- Data Modeling
- Microsoft Excel

---

# 🔍 Analysis Approach

## 1. Data Preparation

- Joined customer and transaction tables using Customer ID.
- Validated data consistency.
- Cleaned and transformed raw data.
- Created aggregated views by:
  - Age Group
  - Occupation
  - City
  - Spending Category
  - Transaction Month

---

## 2. Key Metrics

- Total Spend
- Average Spend
- Monthly Income
- Income Utilization (%)

### Income Utilization Formula

```text
Income Utilization =
Average Monthly Spend ÷ Average Monthly Income
```

Additional metrics included:

- Category-wise Spending Distribution
- Monthly Spending Trends
- City-wise Spending Contribution

---

# 📊 Dashboard Features

The Power BI dashboard enables stakeholders to:

- Analyze customer demographics.
- Compare spending across cities.
- Monitor category-wise expenditure.
- Track monthly spending trends.
- Evaluate income utilization.
- Identify high-value customer segments.
- Support data-driven business decisions.

---

# 📈 Key Insights

## 👥 Customer Segments

- Customers aged **25–34 years** have the highest spending.
- Customers aged **35–45 years** are the second highest contributors.
- Salaried IT professionals represent the highest-value customer segment.

---

## 💰 Spending Behavior

Top spending categories include:

- Bills
- Groceries
- Electronics

Bills account for the largest share of recurring transactions, indicating strong potential for recurring cashback and rewards programs.

---

## 📈 Income Utilization

- Salaried IT professionals have the highest income utilization.
- This segment demonstrates strong purchasing power and higher potential for sustained credit card usage.

---

## 📅 Launch Timing

Transaction volume peaks during:

- September
- August

These months are the most suitable for a pilot launch or soft rollout.

---

## 🌍 Geographic Insights

The highest contribution to total spending comes from:

- Mumbai
- Delhi NCR
- Bangalore

Together, these cities account for nearly **70% of total spending**, making them ideal launch markets.

---

# 💡 Business Recommendations

## 🎯 Target Customers

Focus on:

- Salaried IT Professionals
- Age Group: **25–34 Years**

---

## 🚀 Launch Strategy

Begin with a phased rollout in:

- Mumbai
- Delhi NCR
- Bangalore

Launch during **August–September** to maximize customer engagement.

---

## 💳 Recommended Card Features

- Cashback on bill payments
- Auto-pay incentives
- Higher credit limits for salaried professionals
- Reward points for frequent transactions
- Lifestyle and shopping benefits

---

## 📲 UPI Strategy

Support **RuPay Credit Cards on UPI** to increase digital payment adoption.

Additionally, offer attractive reward points and cashback to encourage customers to choose credit cards over direct UPI payments.

---

# 📊 Business Impact

This analysis helps the bank:

- Identify high-value customer segments.
- Optimize marketing efforts.
- Select the most profitable launch locations.
- Improve customer acquisition strategies.
- Design competitive credit card features.
- Increase long-term customer engagement.

---

# 🧠 Skills Demonstrated

- SQL Joins
- Aggregate Functions
- GROUP BY
- Common Table Expressions (CTEs)
- Data Cleaning
- Data Transformation
- Business Analysis
- KPI Development
- Power BI Dashboard Design
- DAX
- Data Visualization
- Business Storytelling

---

# 📂 Repository Structure

```text
Credit-Card-Launch-Analysis/
│
├── Dashboard.pbix
├── Dashboard.png
├── Customer_Data.xlsx
├── SQL_Queries.sql
├── Business_Insights.pdf
├── Project_Report.pdf
└── README.md
```

---

# 🚀 Project Workflow

```text
Raw Customer & Transaction Data
            │
            ▼
      Data Cleaning
            │
            ▼
      SQL Analysis
            │
            ▼
      Data Modeling
            │
            ▼
      DAX Measures
            │
            ▼
 Interactive Power BI Dashboard
            │
            ▼
 Business Insights & Recommendations
```

---

# 👨‍💻 Author

## Priyanshu Birla

**Aspiring Data Analyst | SQL | Power BI | Excel | Python**

Passionate about transforming raw data into meaningful business insights through analytics, visualization, and data-driven decision-making.


⭐ **If you found this project useful, consider giving it a star on GitHub!**
