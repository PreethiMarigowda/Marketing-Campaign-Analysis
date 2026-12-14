# Project 7: Marketing Campaign ROI Dashboard

**Level:** Intermediate  
**Primary Tool:** Power BI  
**Time:** 90 minutes

---

## 🎯 Business Goal

Analyze marketing campaign performance to identify the most effective channels, calculate ROI, and optimize ad spend allocation.

---

## 📁 Dataset

| File | Rows | Description |
|------|------|-------------|
| `campaign_performance.csv` | 100 | Campaign metrics by channel and period |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| campaign_id | INT | Primary key |
| campaign_name | TEXT | Campaign name |
| channel | TEXT | Email, Social, Search, Display, Affiliate |
| start_date | DATE | Campaign start |
| end_date | DATE | Campaign end |
| budget | DECIMAL | Budget allocated (USD) |
| spend | DECIMAL | Actual spend (USD) |
| impressions | INT | Total impressions |
| clicks | INT | Total clicks |
| conversions | INT | Total conversions |
| revenue | DECIMAL | Revenue generated (USD) |
| target_audience | TEXT | Target segment |
| status | TEXT | Active, Completed, Paused |

---

## ✅ Skills Practiced

- ROI calculation ((Revenue - Spend) / Spend)
- Click-through rate (CTR)
- Conversion rate
- Cost per acquisition (CPA)
- Channel comparison
- DAX: DIVIDE, FORMAT, conditional measures

---

## 📂 Files

| File | Description |
|------|-------------|
| `campaign_performance.csv` | Dataset |
| `solution.sql` | SQL queries |
| `dashboard.pbit` | Power BI template |
| `analysis.ipynb` | Python notebook |

---

*📘 Full tutorial in the book: Chapter 7*
