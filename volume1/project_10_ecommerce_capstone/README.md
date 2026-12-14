# Project 10: E-Commerce Executive Dashboard (Capstone)

**Level:** Portfolio  
**Primary Tool:** Power BI (with SQL + Python)  
**Time:** 2-3 hours

---

## 🎯 Business Goal

Build a complete executive dashboard for an e-commerce company, combining all skills learned: SQL for data extraction, Python for feature engineering, and Power BI for storytelling.

---

## 📁 Datasets

| File | Rows | Description |
|------|------|-------------|
| `customers.csv` | 5,000 | Customer master data |
| `products.csv` | 1,000 | Product catalog |
| `orders.csv` | 20,000 | Order headers |
| `order_items.csv` | 50,000 | Order line items |

### customers.csv

| Column | Type | Description |
|--------|------|-------------|
| customer_id | INT | Primary key |
| customer_name | TEXT | Name |
| email | TEXT | Email |
| segment | TEXT | Consumer, Corporate, Home Office |
| country | TEXT | Country |
| city | TEXT | City |
| registration_date | DATE | Registration date |

### products.csv

| Column | Type | Description |
|--------|------|-------------|
| product_id | INT | Primary key |
| product_name | TEXT | Name |
| category | TEXT | Category |
| subcategory | TEXT | Subcategory |
| unit_price | DECIMAL | Price (USD) |
| cost_price | DECIMAL | Cost (USD) |

### orders.csv

| Column | Type | Description |
|--------|------|-------------|
| order_id | INT | Primary key |
| customer_id | INT | FK → customers |
| order_date | DATE | Order date |
| ship_date | DATE | Ship date |
| ship_mode | TEXT | Shipping method |
| status | TEXT | Order status |
| total_amount | DECIMAL | Order total |

### order_items.csv

| Column | Type | Description |
|--------|------|-------------|
| order_item_id | INT | Primary key |
| order_id | INT | FK → orders |
| product_id | INT | FK → products |
| quantity | INT | Quantity |
| unit_price | DECIMAL | Price |
| discount | DECIMAL | Discount |
| line_total | DECIMAL | Line total |

---

## ✅ Skills Practiced

### SQL
- Multi-table JOINs
- CTEs for complex queries
- Revenue, profit, margin calculations

### Python
- Data preparation and cleaning
- Customer RFM scores
- Product performance metrics

### Power BI
- Star schema data model
- Executive KPI dashboard
- Drill-through reports
- Advanced DAX (CALCULATE, FILTER, ALL)
- Storytelling with data

---

## 🎯 Deliverables

1. **SQL script** with 10+ analytical queries
2. **Python notebook** with data preparation
3. **Power BI dashboard** with 3 report pages:
   - Executive Summary
   - Customer Analysis
   - Product Performance
4. **README** with business insights

---

## 📂 Files

| File | Description |
|------|-------------|
| `customers.csv` | Customer data |
| `products.csv` | Product catalog |
| `orders.csv` | Order headers |
| `order_items.csv` | Order details |
| `solution.sql` | SQL queries |
| `dashboard.pbit` | Power BI template |
| `analysis.ipynb` | Python notebook |

---

*📘 Full tutorial in the book: Chapter 10 (Capstone)*
