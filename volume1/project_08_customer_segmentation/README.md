# Project 8: Customer Segmentation with RFM

**Level:** Intermediate  
**Primary Tool:** Python  
**Time:** 90-120 minutes

---

## 🎯 Business Goal

Segment customers using RFM (Recency, Frequency, Monetary) analysis to identify high-value customers, at-risk customers, and create targeted marketing strategies.

---

## 📁 Dataset

| File | Rows | Description |
|------|------|-------------|
| `customers.csv` | 2,000 | Customer transaction history |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| customer_id | INT | Unique customer identifier |
| first_purchase_date | DATETIME | First purchase timestamp |
| last_purchase_date | DATETIME | Most recent purchase |
| total_orders | INT | Lifetime order count (1-49) |
| total_spent | DECIMAL | Lifetime value ($51 - $9,997) |
| avg_order_value | DECIMAL | Average per order |
| days_since_last_order | INT | Recency (1-364 days) |
| purchase_frequency | DECIMAL | Orders per month |
| preferred_category | TEXT | Electronics, Sports, Clothing, Beauty, Home |
| preferred_channel | TEXT | Online, In-Store, Mobile App |
| age_group | TEXT | 18-24, 25-34, 35-44, 45-54, 55-64, 65+ |
| gender | TEXT | M, F, Other |

---

## ✅ Skills Practiced

- Pandas data manipulation
- RFM score calculation
- Customer segmentation logic
- Quartile-based scoring
- Visualization with matplotlib/seaborn
- Segment labeling (Champions, At Risk, etc.)

---

## 📂 Files

| File | Description |
|------|-------------|
| `customers.csv` | Dataset |

---

*📘 Full tutorial in the book: Chapter 8*
