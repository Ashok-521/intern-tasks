# Day 9 — Pandas Fundamentals

- **Date:** 31-12-26
- **Name:** Ashok Kumar K
- **College:** Paavai College of Engineering (AI & DS)
- **Repository:** [Ashok-521/intern-tasks](https://github.com/Ashok-521/intern-tasks)
- **File:** `Pandas_Practice_problems.ipynb`

---

## Objective

Complete 20 foundational Pandas practice problems covering DataFrame creation, data inspection, indexing/selection, and handling missing values.

---

## Topics Covered (20/20 Problems)

### 1. Creation (5/5)
- Creating Pandas `Series` and `DataFrame` objects from dictionaries and lists
- Loading and saving structured tabular data (`employees.csv`, `employees.xlsx`) — *local only, excluded from Git*

### 2. Inspection (5/5)
- Viewing records with `head()` and `tail()`
- Checking DataFrame dimensions (`shape`) and column names (`columns`)
- Inspecting column data types (`dtypes`) and structural summary (`info()`)
- Generating descriptive statistics (`describe()`)

### 3. Selection & Filtering (5/5)
- Label-based slicing with `loc[0:2, ["Name", "Salary"]]`
- Position-based slicing with `iloc[1:4, 1:4]`
- Single scalar lookups with `at[2, "Dept"]` and `iat[0, 3]`
- Conditional filtering using `query("Dept == 'CS' or Salary > 57000")`

### 4. Missing Data (5/5)
- Counting missing (`NaN`) values per column with `isnull().sum()`
- Filtering rows containing missing values using `isnull().any(axis=1)`
- Imputing missing `"Salary"` values with the column **mean**
- Imputing missing `"Experience"` values with the column **median**
- Dropping rows with missing values using `dropna()`

---

## Key Takeaways

- Use `loc`/`at` for **label-based** indexing and `iloc`/`iat` for **integer position-based** indexing.
- `at` and `iat` are faster than `loc`/`iloc` when accessing a single cell.
- Imputing numeric columns with `mean()` or `median()` preserves row count, whereas `dropna()` removes incomplete records cleanly.

---

## Status

Completed — 20/20 problems solved and pushed to `main`.