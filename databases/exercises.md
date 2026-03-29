# Exercises — Databases

> Active recall questions covering foundations, normalization, SQL mental model, window functions, and CTEs. Attempt each answer before expanding.

---

## Foundations

### Q1: Why does SQL not guarantee row order without `ORDER BY`?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

Because a **relation in the relational model is a set**, and sets have no inherent order.

A SQL table maps to a mathematical relation — a set of tuples. Sets by definition are unordered. The database is free to return rows in whatever physical order is cheapest (the order data was stored, the order an index was traversed, the output of a hash join, etc.).

Without `ORDER BY`, you might get consistent ordering in development (small table, single sequential scan) and random ordering in production (parallel workers, different query plans, buffer pool state). This has caused real production bugs.

**Always add `ORDER BY` when row order matters to the caller.**

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q2: What is the difference between a candidate key and a primary key?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

A **candidate key** is a minimal superkey — the smallest set of attributes that uniquely identifies every tuple in the relation. A table can have multiple candidate keys.

A **primary key** is simply the candidate key you designate as the "official" one in SQL. The designation is a SQL convention, not a relational model concept.

```
Table: employees(id, email, name, dept_id)

Candidate keys:
  {id}     — id alone is unique
  {email}  — email alone is unique (if enforced)

Primary key: {id}   ← you chose this one
```

The relational model treats all candidate keys equally. SQL's PRIMARY KEY just controls which one gets used in foreign key references and often creates the clustered index.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q3: Explain what this query returns and why it might surprise you.
**Difficulty**: 🟡 Medium

```sql
SELECT * FROM employees WHERE dept_id != 10;
```

<details>
<summary>✅ Answer</summary>

This query returns all rows where `dept_id` is not 10 — **but it excludes rows where `dept_id` is NULL**.

Because of NULL's three-valued logic:
- `NULL != 10` evaluates to `NULL`, not `TRUE`
- A `WHERE` clause only keeps rows where the condition is `TRUE`
- `NULL` conditions evaluate to unknown and get filtered out

```sql
-- To also include NULL dept_id rows:
SELECT * FROM employees WHERE dept_id != 10 OR dept_id IS NULL;
```

This is one of the most common silent bugs in SQL — writing a "not equal" condition and silently excluding NULLs from the result.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Normalization

### Q4: What violation is in this table and how do you fix it?
**Difficulty**: 🟡 Medium

```
orders(order_id, customer_id, customer_name, customer_email, product_id, quantity)
```

<details>
<summary>✅ Answer</summary>

**Violation: Transitive dependency (3NF violation)**

`customer_name` and `customer_email` depend on `customer_id`, not on `order_id` directly. The dependency chain is:
```
order_id → customer_id → customer_name, customer_email
```

This causes:
- **Update anomaly**: Changing a customer's name requires updating every order row for that customer
- **Insert anomaly**: You can't store a customer without creating an order
- **Delete anomaly**: Deleting the last order for a customer loses their contact info

**Fix: Separate into two tables**
```sql
customers(customer_id PK, customer_name, customer_email)
orders(order_id PK, customer_id FK, product_id, quantity)
```

Now customer info lives in one place. Changing a name means one row update.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## SQL Mental Model

### Q5: Why does this query fail? How do you fix it?
**Difficulty**: 🟡 Medium

```sql
SELECT customer_id, SUM(total_amount) AS total
FROM orders
WHERE total > 1000
GROUP BY customer_id;
```

<details>
<summary>✅ Answer</summary>

**Error:** Column `total` does not exist at the point WHERE is evaluated.

The SQL logical execution order is:
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

`WHERE` runs **before** `SELECT`, so the alias `total` defined in SELECT doesn't exist yet when `WHERE total > 1000` is evaluated.

**Two correct approaches:**

```sql
-- Fix 1: HAVING (runs after GROUP BY, can reference aggregates)
SELECT customer_id, SUM(total_amount) AS total
FROM orders
GROUP BY customer_id
HAVING SUM(total_amount) > 1000;

-- Fix 2: Subquery / CTE
WITH customer_totals AS (
  SELECT customer_id, SUM(total_amount) AS total
  FROM orders
  GROUP BY customer_id
)
SELECT * FROM customer_totals WHERE total > 1000;
```

Use `HAVING` for filtering aggregated results. Use `WHERE` for filtering individual rows before aggregation.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q6: What is the difference between `WHERE` and `HAVING`?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

**`WHERE`** filters rows **before** grouping — it operates on individual rows. You can't use aggregate functions here.

**`HAVING`** filters groups **after** `GROUP BY` — it operates on the result of aggregation. You can use aggregate functions here.

```sql
-- WHERE: filters rows before the group is formed
SELECT dept_id, AVG(salary)
FROM employees
WHERE hire_date > '2020-01-01'   -- only consider employees hired after 2020
GROUP BY dept_id;

-- HAVING: filters the resulting groups
SELECT dept_id, AVG(salary) AS avg_sal
FROM employees
GROUP BY dept_id
HAVING AVG(salary) > 80000;      -- only show departments with high avg salary
```

A query can use both: WHERE removes rows first, GROUP BY aggregates the remaining rows, HAVING filters the resulting groups.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Window Functions

### Q7: What does `PARTITION BY` do inside a window function? How is it different from `GROUP BY`?
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

**`GROUP BY`** collapses rows into groups — you get one output row per group, and individual rows are gone.

**`PARTITION BY`** divides the rows into groups for the window calculation but **keeps all rows in the output**. Each row still appears; it just gets a calculated value based on its partition.

```sql
-- GROUP BY: 2 output rows (one per dept)
SELECT dept_id, AVG(salary)
FROM employees
GROUP BY dept_id;

-- PARTITION BY: all 4 rows remain, each with its dept avg alongside
SELECT name, dept_id, salary,
       AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
FROM employees;

-- Output:
-- Alice | 10 | 80000 | 85000
-- Bob   | 10 | 90000 | 85000
-- Carol | 20 | 70000 | 72500
-- Dave  | 20 | 75000 | 72500
```

Window functions are used when you need both the individual row AND the aggregate side by side.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q8: Write a query to get the top 2 earners in each department.
**Difficulty**: 🔴 Hard

```sql
-- Table: employees(id, name, dept_id, salary)
-- Write the query:
```

<details>
<summary>💡 Hint</summary>

You need to rank employees within each department, then filter to keep only those with rank ≤ 2. You can't use WHERE on a window function directly — use a CTE or subquery.

</details>

<details>
<summary>✅ Answer</summary>

```sql
WITH ranked AS (
  SELECT
    name,
    dept_id,
    salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees
)
SELECT name, dept_id, salary
FROM ranked
WHERE rn <= 2;
```

**Why `ROW_NUMBER()` over `RANK()`?**

If two employees tie for the highest salary, `RANK()` gives both rank 1 and the next person rank 3 — you'd get 1 or 3 people, not exactly 2. `ROW_NUMBER()` assigns unique ranks even to ties, so you always get exactly 2 results. The tie-breaking is arbitrary but the count is predictable. Choose based on your requirement.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## CTEs

### Q9: When would you use a CTE instead of a subquery?
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

CTEs and subqueries are often interchangeable in PostgreSQL (the optimizer inlines CTEs in PostgreSQL 12+). But CTEs are preferable when:

**1. The same subquery is referenced more than once:**
```sql
-- Without CTE: compute customer_totals twice
SELECT * FROM orders
WHERE total_amount > (SELECT AVG(total_amount) FROM orders)
  AND customer_id IN (SELECT customer_id FROM orders GROUP BY customer_id HAVING COUNT(*) > 5);

-- With CTE: cleaner and the logic is named
WITH customer_stats AS (
  SELECT customer_id, COUNT(*) AS order_count, SUM(total_amount) AS total
  FROM orders GROUP BY customer_id
)
SELECT o.*
FROM orders o
JOIN customer_stats cs ON o.customer_id = cs.customer_id
WHERE cs.order_count > 5
  AND o.total_amount > (SELECT AVG(total) FROM customer_stats);
```

**2. Readability — long nested subqueries become unreadable:**
```sql
-- Hard to follow nested version
SELECT * FROM (SELECT ... FROM (SELECT ... FROM ...) t1) t2 WHERE ...;

-- CTE version reads top-to-bottom like steps
WITH step1 AS (...), step2 AS (...), step3 AS (...)
SELECT * FROM step3;
```

**3. Recursive queries — only possible with CTEs:**
```sql
WITH RECURSIVE org_tree AS (
  SELECT id, name, manager_id FROM employees WHERE manager_id IS NULL  -- root
  UNION ALL
  SELECT e.id, e.name, e.manager_id
  FROM employees e JOIN org_tree ot ON e.manager_id = ot.id           -- recursive step
)
SELECT * FROM org_tree;
```

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Coding Challenge

### Challenge: Month-over-Month Revenue Change

**Task:** Given a `monthly_revenue(month DATE, revenue DECIMAL)` table, write a query returning each month's revenue, the previous month's revenue, and the percentage change. Show nulls for the first month (no previous month to compare).

```sql
-- Expected output:
-- month       | revenue | prev_revenue | pct_change
-- 2025-01-01  | 10000   | null         | null
-- 2025-02-01  | 12000   | 10000        | 20.00
-- 2025-03-01  | 11000   | 12000        | -8.33
```

<details>
<summary>💡 Hint</summary>

`LAG()` window function accesses the previous row's value. `ROUND()` and division handle the percentage.

</details>

<details>
<summary>✅ Answer</summary>

```sql
SELECT
  month,
  revenue,
  LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
  ROUND(
    100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
           / LAG(revenue) OVER (ORDER BY month),
    2
  ) AS pct_change
FROM monthly_revenue
ORDER BY month;
```

**Notes:**
- `LAG(revenue)` defaults to `LAG(revenue, 1, NULL)` — looks 1 row back, returns NULL if no previous row
- The first row gets `NULL` for both `prev_revenue` and `pct_change` automatically
- Division by `LAG(revenue)` is safe because only rows with a prev_revenue will produce a non-null result
- If you need to guard against prev_revenue = 0: wrap in `NULLIF(LAG(revenue) OVER (...), 0)`

</details>

---

## Score Tracker

| Section | Questions | Got It | Partially | Missed |
|---------|-----------|--------|-----------|--------|
| Foundations | 3 | | | |
| Normalization | 1 | | | |
| SQL Mental Model | 2 | | | |
| Window Functions | 2 | | | |
| CTEs | 1 | | | |
| Coding Challenge | 1 | | | |
| **Total** | **10** | | | |

---

*Last practiced: —*
