# Project 9: Sales Forecasting & Trend Analysis

**Level:** Intermediate  
**Primary Tool:** Python  
**Time:** 90-120 minutes

---

## 🎯 Business Goal

Analyze 3 years of daily sales data to identify trends, seasonality patterns, and the impact of promotions and holidays. Build simple baseline forecasts for future planning using moving averages.

---

## 📁 Dataset

| File | Rows | Description |
|------|------|-------------|
| `daily_sales.csv` | 1,096 | 3 years of daily sales data (Jan 2022 - Dec 2024) |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| date | DATE | Transaction date |
| daily_sales | DECIMAL | Daily revenue (USD) |
| units_sold | INT | Number of units sold |
| transactions | INT | Number of transactions |
| avg_basket_size | DECIMAL | Average basket value |
| promo_active | BOOL | 1 = promotion running |
| holiday | BOOL | 1 = holiday |
| day_of_week | INT | 0=Monday to 6=Sunday |
| is_weekend | BOOL | 1 = Saturday/Sunday |

---

## ✅ Skills Practiced

- Time series analysis
- Trend identification (rolling averages)
- Seasonality detection
- Moving averages (7-day, 30-day)
- Year-over-Year comparison
- Basic forecasting (naive, moving average)
- Visualization of time series

---

## 📂 Files

| File | Description |
|------|-------------|
| `daily_sales.csv` | Dataset |

---

*📘 Full tutorial in the book: Chapter 9*
