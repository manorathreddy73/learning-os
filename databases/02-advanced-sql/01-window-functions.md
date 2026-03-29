# 01 — Window Functions

## What Window Functions Are

A window function performs a calculation **across a set of rows related to the current row**, without collapsing those rows into a single output row.

This is the key difference from `GROUP BY + aggregate`:

```sql
-- GROUP BY: collapses rows — you lose the individual rows
SELECT dept_id, AVG(salary)
FROM employees
GROUP BY dept_id;

-- Window function: keeps all rows, adds the aggregate alongside each
SELECT name, dept_id, salary,
       AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
FROM employees;
```

Output of the window version:
```
name   | dept_id | salary | dept_avg
-------|---------|--------|----------
Alice  |      10 |  80000 |    85000
Bob    |      10 |  90000 |    85000
Carol  |      20 |  70000 |    72500
Dave   |      20 |  75000 |    72500
```

---

## Anatomy of a Window Function

```sql
function_name(expression)
  OVER (
    PARTITION BY column(s)   -- optional: divides rows into groups
    ORDER BY column(s)       -- optional: defines row order within partition
    ROWS BETWEEN ... AND ... -- optional: defines the frame
  )
```

### PARTITION BY
Divides rows into independent groups. The function resets for each partition.
Without `PARTITION BY`, the entire result set is one partition.

### ORDER BY (inside OVER)
Defines the order within each partition. Required for ranking and running calculations.

### Frame Clause
Defines *which rows within the partition* are included in the calculation relative to the current row. Only meaningful when `ORDER BY` is specified.

---

## Ranking Functions

```sql
SELECT name, dept_id, salary,
  RANK()       OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank,
  DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dense_rank,
  ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS row_num
FROM employees;
```

| Function | Ties Behavior | Example output for tied rows |
|----------|--------------|------------------------------|
| `ROW_NUMBER()` | Assigns unique numbers, arbitrary tie-breaking | 1, 2, 3, 4 |
| `RANK()` | Tied rows get same rank, next rank skips | 1, 1, 3, 4 |
| `DENSE_RANK()` | Tied rows get same rank, no gap | 1, 1, 2, 3 |

### Common Pattern: Top-N Per Group

```sql
-- Get the top 2 earners in each department
WITH ranked AS (
  SELECT name, dept_id, salary,
         ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees
)
SELECT name, dept_id, salary
FROM ranked
WHERE rn <= 2;
```

---

## Navigation Functions: LAG and LEAD

Access values from other rows in the window without a self-join.

```sql
LAG(column, offset, default)   -- look backward
LEAD(column, offset, default)  -- look forward
```

```sql
-- Month-over-month revenue change
SELECT
  month,
  revenue,
  LAG(revenue, 1, 0) OVER (ORDER BY month)          AS prev_month,
  revenue - LAG(revenue, 1, 0) OVER (ORDER BY month) AS change,
  ROUND(
    100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
           / LAG(revenue) OVER (ORDER BY month),
    2
  ) AS pct_change
FROM monthly_revenue
ORDER BY month;
```

```sql
-- Days until next event (LEAD example)
SELECT
  event_name,
  event_date,
  LEAD(event_date) OVER (ORDER BY event_date) AS next_event_date,
  LEAD(event_date) OVER (ORDER BY event_date) - event_date AS days_until_next
FROM events;
```

---

## Aggregate Functions as Window Functions

Any aggregate can be used as a window function:

```sql
SELECT
  order_date,
  amount,
  SUM(amount)   OVER (ORDER BY order_date)                    AS running_total,
  AVG(amount)   OVER (ORDER BY order_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rolling_7day_avg,
  COUNT(*)      OVER (PARTITION BY customer_id)               AS customer_order_count,
  MAX(amount)   OVER (PARTITION BY EXTRACT(YEAR FROM order_date)) AS yearly_max
FROM orders;
```

---

## Window Frames: ROWS vs RANGE

The frame clause controls which rows are included in the window relative to the current row.

```
ROWS BETWEEN  -- physical row offsets
RANGE BETWEEN -- logical value range (based on ORDER BY column)
```

### ROWS BETWEEN
```sql
-- 3-row moving average (current row + 2 preceding)
AVG(amount) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)

-- Cumulative sum (all rows from start to current)
SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- Entire partition
SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

### RANGE vs ROWS — The Subtle Difference

```sql
-- With tied dates, RANGE includes ALL rows with the same date value
SUM(amount) OVER (ORDER BY date RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- ROWS only includes rows up to the physical current row
SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

If `ORDER BY` has duplicates, `RANGE` and `ROWS` produce different results.

**Default frame** when `ORDER BY` is present: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`
**Default frame** when no `ORDER BY`: `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` (entire partition)

---

## FIRST_VALUE, LAST_VALUE, NTH_VALUE

```sql
SELECT
  name,
  salary,
  FIRST_VALUE(name) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS highest_earner,
  LAST_VALUE(name)  OVER (
    PARTITION BY dept_id ORDER BY salary DESC
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING  -- important!
  ) AS lowest_earner
FROM employees;
```

**LAST_VALUE gotcha:** With the default frame, `LAST_VALUE` only sees up to the current row — not the last row in the partition. You must explicitly extend the frame to `UNBOUNDED FOLLOWING`.

---

## NTILE — Dividing Into Buckets

```sql
-- Divide employees into salary quartiles
SELECT
  name, salary,
  NTILE(4) OVER (ORDER BY salary) AS quartile
FROM employees;
```

---

## Performance Note

Window functions run in step 7 (SELECT), after GROUP BY but before ORDER BY.
They can be expensive — each `OVER()` clause can trigger a separate sort pass.

```sql
-- These may share the same sort pass (same OVER clause)
SELECT
  salary,
  RANK()       OVER (PARTITION BY dept_id ORDER BY salary DESC),
  DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC)
FROM employees;

-- These require separate sort passes (different OVER clauses)
SELECT
  salary,
  RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC),
  RANK() OVER (ORDER BY salary DESC)   -- different partition
FROM employees;
```

---

## Key Takeaways
- Window functions compute across related rows without collapsing them — unlike GROUP BY
- PARTITION BY divides the window; ORDER BY defines row order within it; frame defines the range
- RANK/DENSE_RANK/ROW_NUMBER differ in how they handle ties
- LAG/LEAD access other rows without self-joins
- LAST_VALUE requires explicit `ROWS BETWEEN ... UNBOUNDED FOLLOWING` to work as expected

## Things to Revisit
- `PERCENT_RANK()` and `CUME_DIST()` — statistical ranking functions
- Named windows: `WINDOW w AS (PARTITION BY dept_id ORDER BY salary)` — reuse OVER definitions

## One-Sentence Summary
Window functions let you compute aggregates, rankings, and cross-row comparisons while keeping every individual row in your result — the most powerful SQL feature most developers underuse.
