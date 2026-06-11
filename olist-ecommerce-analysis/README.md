# Olist E-Commerce Sales & Profitability Analysis

![Dashboard Preview](screenshots/page1_executive_overview.png)

## Overview
End-to-end analysis of 100K+ real orders from the Olist Brazilian 
E-Commerce dataset to uncover revenue trends, product profitability, 
and customer retention patterns.

**Tools:** MySQL · Excel · Power BI · Python  
**Dataset:** Olist Brazilian E-Commerce (Kaggle) — 100K+ orders

---

## Key Findings
- 97% of customers never repurchase — structural retention risk
  hidden beneath 22% YoY revenue growth
- Top 15 categories drive 80% of total R$13.2M revenue
- November 2017 peak revenue driven by Black Friday demand
- On-time delivery rate of 89.48% across all orders
- Large furniture category has lowest profit margin at 26.8%

---

## Project Structure
olist-ecommerce-analysis/
│
├── sql/                  # 6 MySQL analytical queries
├── excel/                # Excel analytical workbook
├── powerbi/              # Power BI dashboard (.pbix)
├── screenshots/          # Dashboard page previews
└── README.md

---

## Dashboard Pages

### Page 1 — Executive Overview
![Executive Overview](screenshots/page1_executive_overview.png)

### Page 2 — Product Analysis
![Product Analysis](screenshots/page2_product_analysis.png)

### Page 3 — What-If Scenario
![What-If Scenario](screenshots/page3_whatif_scenario.png)

---

## SQL Queries
| Query | Description |
|---|---|
| 01_monthly_revenue | Monthly revenue, orders, and AOV trends |
| 02_category_profit | Category-level revenue and profit margins |
| 03_cohort_analysis | Customer cohort revenue analysis |
| 04_repeat_purchase | Customer repeat purchase rate |
| 05_state_revenue | Revenue distribution by state |
| 06_delivery_performance | On-time delivery vs revenue correlation |

---

## How to Run
1. Import Olist dataset CSVs into MySQL
2. Run queries from `/sql` folder in order
3. Open `/excel/Olist_excel_workbook.xlsx` for analysis
4. Open `/powerbi/Olist_Ecommerce_Analysis.pbix` in Power BI Desktop


