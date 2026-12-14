# Project 1: HR Employee Directory & Headcount Insights

**Level:** Beginner  
**Primary Tool:** SQL  
**Time:** 45-60 minutes

---

## 🎯 Business Goal

Build an employee directory that HR can query to find headcount by department, identify tenure patterns, and generate salary reports.

---

## 📁 Dataset

| File | Rows | Description |
|------|------|-------------|
| `employee_directory.csv` | 100 | Employee records with salary, department, hire date |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| employee_id | INT | Primary key |
| first_name | TEXT | First name |
| last_name | TEXT | Last name |
| department | TEXT | Sales, Marketing, IT, HR, Finance, Operations |
| job_title | TEXT | Job title |
| hire_date | DATE | Hire date (YYYY-MM-DD) |
| salary | INT | Annual salary (USD) |
| email | TEXT | Company email |
| city | TEXT | Office location |
| is_active | BOOL | TRUE = currently employed |

---

## ✅ Skills Practiced

- SELECT, WHERE, ORDER BY
- GROUP BY, COUNT, AVG
- Filtering active employees
- Sorting by salary/date
- Basic aggregations

---

## 📂 Files

| File | Description |
|------|-------------|
| `employee_directory.csv` | Dataset |
| `solution.sql` | SQL queries |
| `dashboard.pbit` | Power BI template |
| `analysis.ipynb` | Python notebook |

---

*📘 Full tutorial in the book: Chapter 1*
