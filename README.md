# Retail Business Analytics System

A multi-store retail sales analytics project: **ETL + SQL + Power BI**, built
on a synthetic point-of-sale dataset covering 10 stores across India,
5 categories, and 3 years of daily sales (54,800 records).

## Problem
A retail chain wants to know: which stores/regions/categories are
outperforming, how do weekends and festive seasons affect sales, and which
stores risk running out of stock.

## Tech Stack
Python (Pandas) · SQL (SQLite, window functions: `RANK`, `LAG`, rolling averages) · Power BI

## Project Structure
```
retail-sales-analytics/
├── data/
│   └── retail_sales.csv              # 54.8K synthetic daily sales records
├── scripts/
│   ├── 01_generate_data.py           # synthetic dataset generator
│   ├── 02_etl_and_sql_analysis.py    # ETL + SQL analysis (SQLite)
│   └── 03_visualize.py               # summary charts
├── sql/
│   └── analysis_queries.sql          # standalone SQL: RANK, LAG, rolling avg
├── outputs/
│   ├── monthly_store_ranking.csv
│   ├── category_by_region.csv
│   ├── top_stores_by_region.csv
│   ├── revenue_by_category.png
│   └── top_stores_chart.png
├── powerbi/
│   └── POWER_BI_GUIDE.md
└── requirements.txt
```

## How to Run
```bash
pip install -r requirements.txt
cd scripts
python 01_generate_data.py
python 02_etl_and_sql_analysis.py
python 03_visualize.py
```

## Data Note
Dataset is synthetically generated (`scripts/01_generate_data.py`) with
realistic weekend sales lift, festive-season (Oct-Nov) and January-sale
demand boosts, and per-store performance variance — matching the structure
of a real point-of-sale export, without any real customer/store data.

## Methodology
1. **ETL**: CSV → SQLite, null/zero-value filtering.
2. **SQL**: `RANK()` for monthly store leaderboard, `LAG()` for month-over-month
   growth, 7-day rolling average for a low-inventory / stockout-risk query.
3. **Optimization**: Indexed queries on `(store_id, date)` for faster
   aggregation on the full 3-year table.
4. **Dashboard**: Power BI report built on the aggregated CSVs (see
   `powerbi/POWER_BI_GUIDE.md`).

## Key Insights
- Weekend revenue is consistently ~20-25% higher than weekday revenue across
  all categories.
- October–November (festive season) shows a ~30% revenue spike vs. baseline months.
- Electronics has the highest revenue-per-unit but the most volatile monthly
  ranking across stores — most sensitive to regional demand shifts.
- 3 stores (Mumbai Andheri, Bengaluru Koramangala, Delhi Rohini) consistently
  rank in the regional top 3 by revenue.

## What I'd Improve Next
- Swap in a real dataset (e.g., a Kaggle retail/superstore dataset) to
  validate against real-world noise.
- Automate the stockout-risk query into a daily alert (email/Slack webhook).
- Add basket-level analysis (market basket / association rules) if
  transaction-level (not daily-aggregate) data becomes available.

## Author
Umesh Kumar — [GitHub](https://github.com/Umeshkumar0924) · [LinkedIn](https://linkedin.com/in/umesh-kumar-gupta90)
