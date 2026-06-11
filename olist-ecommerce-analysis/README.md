{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;\f1\froman\fcharset0 Times-Roman;\f2\froman\fcharset0 TimesNewRomanPSMT;
}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Olist E-Commerce Sales & Profitability Analysis\
\
![Dashboard Preview](screenshots/page1_executive_overview.png)\
\
## Overview\
End-to-end analysis of 100K+ real orders from the Olist Brazilian \
E-Commerce dataset to uncover revenue trends, product profitability, \
and customer retention patterns.\
\
**Tools:** MySQL \'b7 Excel \'b7 Power BI \'b7 Python  \
**Dataset:** Olist Brazilian E-Commerce (Kaggle) \'97 100K+ orders\
\
---\
\
## Key Findings\
- 97% of customers never repurchase \'97 structural retention risk\
  hidden beneath 22% YoY revenue growth\
- Top 15 categories drive 80% of total R$13.2M revenue\
- November 2017 peak revenue driven by Black Friday demand\
- On-time delivery rate of 89.48% across all orders\
- Large furniture category has lowest profit margin at 26.8%\
\
---\
\
## Project Structure\
\
\pard\pardeftab720\partightenfactor0

\f1 \cf0 \expnd0\expndtw0\kerning0
olist-ecommerce-analysis/\
 
\f2 \uc0\u9474 
\f1 \
 
\f2 \uc0\u9500 \u9472 \u9472 
\f1  sql/ # 6 MySQL analytical queries\
 
\f2 \uc0\u9500 \u9472 \u9472 
\f1  excel/ # Excel analytical workbook\
 
\f2 \uc0\u9500 \u9472 \u9472 
\f1  powerbi/ # Power BI dashboard (.pbix)\
 
\f2 \uc0\u9500 \u9472 \u9472 
\f1  screenshots/ # Dashboard page previews\
 
\f2 \uc0\u9492 \u9472 \u9472 
\f1  README.md\
\
\
---\
\
## Dashboard Pages\
\
### Page 1 \'97 Executive Overview\
![Executive Overview](screenshots/page1_executive_overview.png)\
\
### Page 2 \'97 Product Analysis\
![Product Analysis](screenshots/page2_product_analysis.png)\
\
### Page 3 \'97 What-If Scenario\
![What-If Scenario](screenshots/page3_whatif_scenario.png)\
\
---\
\
## SQL Queries\
| Query | Description |\
|---|---|\
| 01_monthly_revenue | Monthly revenue, orders, and AOV trends |\
| 02_category_profit | Category-level revenue and profit margins |\
| 03_cohort_analysis | Customer cohort revenue analysis |\
| 04_repeat_purchase | Customer repeat purchase rate |\
| 05_state_revenue | Revenue distribution by state |\
| 06_delivery_performance | On-time delivery vs revenue correlation |\
\
---\
\
## How to Run\
1. Import Olist dataset CSVs into MySQL\
2. Run queries from `/sql` folder in order\
3. Open `/excel/Olist_excel_workbook.xlsx` for analysis\
4. Open `/powerbi/Olist_Ecommerce_Analysis.pbix` in Power BI Desktop}