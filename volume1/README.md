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
| first_name | TEXT | First name |
| last_name | TEXT | Last name |
| email | TEXT | Email address |
| registration_date | DATETIME | Registration date |
| country | TEXT | Country |
| state | TEXT | State/Province |
| city | TEXT | City |
| age_group | TEXT | 18-24, 25-34, 35-44, etc. |
| gender | TEXT | M, F, Other |
| customer_segment | TEXT | VIP, Active, New, At Risk, Churned |
| acquisition_channel | TEXT | Organic, Paid Search, Social, etc. |
| lifetime_value | DECIMAL | Total customer spend |

### products.csv

| Column | Type | Description |
|--------|------|-------------|
| product_id | INT | Primary key |
| product_name | TEXT | Product name |
| category | TEXT | 8 categories |
| subcategory | TEXT | Detailed category |
| brand | TEXT | Brand name |
| unit_price | DECIMAL | Selling price |
| cost | DECIMAL | Cost price |
| rating | DECIMAL | Product rating (1-5) |
| review_count | INT | Number of reviews |
| stock_quantity | INT | Current stock |
| supplier_id | INT | Supplier ID |
| launch_date | DATE | Product launch date |
| is_active | BOOL | Active status |

### orders.csv

| Column | Type | Description |
|--------|------|-------------|
| order_id | INT | Primary key |
| customer_id | INT | FK → customers |
| order_date | DATETIME | Order timestamp |
| ship_date | DATETIME | Ship timestamp |
| delivery_date | DATETIME | Delivery timestamp |
| status | TEXT | Delivered, Shipped, Processing, etc. |
| shipping_method | TEXT | Standard, Express, Same Day, Free |
| payment_method | TEXT | Credit Card, PayPal, etc. |
| subtotal | DECIMAL | Order subtotal |
| shipping_cost | DECIMAL | Shipping fee |
| discount | DECIMAL | Order discount |
| tax | DECIMAL | Tax amount |
| total | DECIMAL | Order total |

### order_items.csv

| Column | Type | Description |
|--------|------|-------------|
| order_item_id | INT | Primary key |
| order_id | INT | FK → orders |
| product_id | INT | FK → products |
| quantity | INT | Quantity ordered |
| unit_price | DECIMAL | Price at time of order |
| discount_pct | DECIMAL | Item discount % |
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

---

*📘 Full tutorial in the book: Chapter 10 (Capstone)*
