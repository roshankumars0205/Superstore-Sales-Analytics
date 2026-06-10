# 📊 Superstore Sales Analytics Dashboard
### Data Analytics & Business Intelligence — Task 1
**Maincrafts Technology Company Internship | June 2026**

---

## 🧑‍💼 About This Project

This project is a complete end-to-end data analytics case study completed as part of the **Data Analytics & Business Intelligence Internship at Maincrafts Technology Company**. Starting from raw sales data, the project covers every stage of the analytics workflow — data cleaning, exploratory analysis, SQL querying, interactive dashboard development, and professional business reporting.

**Intern:** Roshan Kumar S  
**College:** Guru Nanak College, Chennai — BSc Data Analytics (Batch 2024–27)  
**Internship:** Maincrafts Technology Company  
**Task:** Task 1 — Data Cleaning, EDA & Basic Business Reporting  
**Period:** June 2026  

---

## 🎯 Project Objective

To analyse 9,993 Superstore sales transactions across four US regions and three product categories (FY 2014–2017) and deliver actionable business insights to support management decision-making.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Data cleaning, EDA, Pivot Tables, Dashboard |
| **MySQL Workbench** | SQL queries and data extraction |
| **Power BI Desktop** | Interactive business dashboard |
| **Kaggle** | Dataset source |

---

## 📁 Project Structure

```
Maincrafts_Task1_Roshan_Kumar/
│
├── README.md                                          # Project overview (this file)
├── cleaned_sales_data.xlsx                            # Cleaned dataset + Pivot Table EDA
├── superstore_queries.sql                             # 4 SQL queries — MySQL Workbench
├── Superstore_Sales_Dashboard_Roshan_Kumar.pbix       # Interactive Power BI dashboard
├── Dashboard_Screenshot.png                           # Dashboard preview image
└── Business_Insights_Report_Roshan_Kumar_Maincrafts_June2026.pdf  # Full business report
```

---

## 📊 Dataset

- **Source:** Kaggle Superstore Sales Dataset
- **Records:** 9,993 transactions
- **Period:** January 2014 – December 2017
- **Columns Used:** Order ID, Order Date, Customer Name, Region, Category, Sales, Quantity, Discount, Profit

---

## 🔧 Part A — Data Cleaning (Excel)

Performed the following cleaning steps on the raw dataset:

- ✅ Removed 1 duplicate record (9,994 → 9,993 unique records)
- ✅ Checked for missing values — none found
- ✅ Standardised date formats to YYYY-MM-DD
- ✅ Verified text consistency in Region and Category columns
- ✅ Validated numeric formatting for Sales, Profit, Discount, Quantity columns
- ✅ Retained 9 relevant columns from original 21

**Output:** `cleaned_sales_data.xlsx`

---

## 📈 Part B — Exploratory Data Analysis (Excel)

Created the following Pivot Table analyses:

| Analysis | Key Finding |
|----------|-------------|
| Summary Metrics | Total Revenue: $2,296,919 | Profit: $286,409 | Orders: 9,993 |
| Sales by Region | West leads at $725,458 (31.6%) |
| Profit by Category | Technology most profitable at $145,455 (17.4% margin) |
| Sales by Month | November peak at $269,372 |
| Top 10 Customers | Sean Miller tops at $25,043 |
| Top 5 Products | Cisco TelePresence leads at $22,638 |

---

## 🗄️ Part C — SQL Data Extraction (MySQL)

Four SQL queries written and executed in MySQL Workbench:

```sql
-- 1. Total Sales by Region
SELECT region, SUM(sales) AS total_sales
FROM sales
GROUP BY region;

-- 2. Top 5 Profitable Categories
SELECT category, SUM(profit) AS total_profit
FROM sales
GROUP BY category
ORDER BY total_profit DESC
LIMIT 5;

-- 3. Monthly Sales Trend
SELECT MONTH(order_date) AS month,
       SUM(sales) AS total_sales
FROM sales
GROUP BY month
ORDER BY month;

-- 4. Discount Impact on Profit
SELECT discount, AVG(profit) AS avg_profit
FROM sales
GROUP BY discount
ORDER BY discount;
```

**Output:** `superstore_queries.sql`

---

## 📉 Part D — Power BI Dashboard

Built an interactive dashboard featuring:

- 📌 **KPI Cards** — Total Sales ($2.30M), Total Profit ($286K), Total Orders (9,993)
- 📊 **Bar Chart** — Sales by Region (West leads)
- 📈 **Line Chart** — Monthly Sales Trend (2014–2017)
- 🥧 **Pie Chart** — Sales by Category distribution
- 👥 **Table** — Top 10 Customers by Revenue
- 🔽 **Slicers** — Region, Category, Order Date filters

**Output:** `Superstore_Sales_Dashboard_Roshan_Kumar.pbix`

![Dashboard Preview](Dashboard_Screenshot.png)

---

## 📝 Part E — Business Insights Report

A professional 2-page business insights report covering:

- ✅ Which region generates highest sales?
- ✅ Which category is most profitable?
- ✅ Are discounts affecting profit?
- ✅ Which month performs best?
- ✅ Top 10 customers by revenue
- ✅ 5 strategic recommendations for management

**Output:** `Business_Insights_Report_Roshan_Kumar_Maincrafts_June2026.pdf`

---

## 🔍 Key Business Findings

| Finding | Insight |
|---------|---------|
| **Best Region** | West — $725,458 (31.6% of total sales) |
| **Worst Region** | South — $391,722 (17.1%) — needs targeted investment |
| **Most Profitable Category** | Technology — $145,455 profit (17.4% margin) |
| **Least Profitable Category** | Furniture — $18,463 profit (2.5% margin) — urgent review needed |
| **Peak Month** | November — $269,372 |
| **Weakest Month** | February — $131,774 |
| **Critical Finding** | Discounts above 20% cause financial losses (30% = −$45.83/order avg) |
| **Top Customer** | Sean Miller — $25,043 |

---

## 💡 Top 5 Recommendations

1. **Cap discounts at 20%** — discounts above 20% generate per-order losses
2. **Invest in South region** — 17.1% share shows significant growth potential
3. **Review Furniture margins** — 2.5% margin is commercially unsustainable
4. **Maximise Q4 readiness** — prepare inventory and campaigns ahead of November peak
5. **Launch VIP customer programme** — top 10 customers = 6.7% of total revenue

---

## 🏆 Key Learning Outcomes

Through this project I developed hands-on proficiency in:

- Real-world data cleaning and validation techniques
- Pivot Table analysis and business EDA
- SQL aggregation queries (GROUP BY, ORDER BY, SUM, AVG, LIMIT)
- Power BI dashboard development with interactive filters
- Professional business report writing with data-driven recommendations

---

## 📜 Certification

This project was completed as **Task 1** of the **Data Analytics & Business Intelligence Virtual Internship** at **Maincrafts Technology Company**, June 2026.

---

## 🔗 Connect With Me

- **LinkedIn:** [Roshan Kumar S](https://linkedin.com/in/roshankumars)
- **GitHub:** [github.com/roshankumars](https://github.com/roshankumars)
- **Email:** roshankumars0205@gmail.com

---

*⭐ If you found this project useful, feel free to star the repository!*
