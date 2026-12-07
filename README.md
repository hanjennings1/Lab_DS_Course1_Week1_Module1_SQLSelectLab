# SQL Select Lab: Getting Started with Databases and SQL

This lab uses SQL in Python to retrieve and transform employee and order data from the fictional **Northwind** company's database. It's written from the point of view of an HR data analyst.

## Skills Practiced

- Connecting to a SQLite database with `sqlite3`
- Loading query results into DataFrames with `pandas.read_sql()`
- Selecting and reordering columns with `SELECT`
- Renaming columns with aliases (`AS`)
- Binning values into categories with `CASE` expressions
- String functions: `LENGTH()`, `SUBSTR()`
- Numeric functions: `ROUND()`, plus aggregation with `.sum()`
- Date functions: `strftime()` to split dates into day, month and year

## Repository Contents

| File | Description |
|------|-------------|
| `SQLSelectLab.ipynb` | Jupyter notebook with all lab steps and solutions |
| `data.sqlite` | SQLite database with employees, orders, orderdetails, customers, products and more |

## Highlights

**Labeling executives with `CASE`**
```sql
SELECT *,
    CASE
        WHEN jobTitle = 'President' OR jobTitle = 'VP Sales' OR jobTitle = 'VP Marketing'
            THEN 'Executive'
        ELSE 'Not Executive'
    END AS role
FROM employees
```

**Splitting dates into Day/Month/Year with `strftime()`**
```sql
SELECT orderDate,
       strftime('%d', orderDate) AS day,
       strftime('%m', orderDate) AS month,
       strftime('%Y', orderDate) AS year
FROM orders
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/hanjennings1/Lab_DS_Course1_Week1_Module1_SQLSelectLab.git
   cd Lab_DS_Course1_Week1_Module1_SQLSelectLab
   ```
2. Make sure `pandas` and Jupyter are installed (`sqlite3` comes with Python).
3. Open `SQLSelectLab.ipynb` in Jupyter or VS Code and run all cells.

## Lessons Learned

- The order of columns after `SELECT` sets the order of columns in the result.
- SQL string positions start at **1**, not 0 like Python, so `SUBSTR(jobTitle, 1, 2)` returns the first two characters.
- Check a table's real columns before writing a query. `PRAGMA table_info(table_name)` lists them. Order dates are in `orders`, not `orderdetails`.

## Tools

Python 3.12 · pandas · SQLite · Jupyter · VS Code (WSL Ubuntu)

---
*Part of the Flatiron School Data Science program.*
