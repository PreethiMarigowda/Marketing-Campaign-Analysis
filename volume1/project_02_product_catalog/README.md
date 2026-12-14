# Project 2: Product Catalog Cleanup & Pricing Audit

**Level:** Beginner  
**Primary Tool:** SQL  
**Time:** 45-60 minutes

---

## 🎯 Business Goal

Analyze the product catalog to identify inventory issues, find products in specific price ranges, and calculate profit margins.

---

## 📁 Dataset

| File | Rows | Description |
|------|------|-------------|
| `product_catalog.csv` | 200 | Product catalog with pricing, stock, ratings |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| product_id | INT | Primary key |
| product_name | TEXT | Product name |
| category | TEXT | Electronics, Clothing, Home & Garden, Sports, Books, Toys |
| subcategory | TEXT | Premium, Standard, Budget, Clearance |
| unit_price | DECIMAL | Selling price (USD) |
| cost_price | DECIMAL | Cost price (USD) |
| stock_quantity | INT | Current inventory |
| supplier_id | INT | Supplier reference |
| rating | DECIMAL | Customer rating (1-5) |
| launch_date | DATE | Product launch date |
| is_active | BOOL | Active or discontinued |

---

## ✅ Skills Practiced

- BETWEEN for ranges
- IN for multiple values
- IS NULL for missing data
- Calculated columns (profit margin)
- Multiple conditions with AND/OR

---

## 📂 Files

| File | Description |
|------|-------------|
| `product_catalog.csv` | Dataset |
| `solution.sql` | SQL queries |
| `dashboard.pbit` | Power BI template |
| `analysis.ipynb` | Python notebook |

---

*📘 Full tutorial in the book: Chapter 2*
