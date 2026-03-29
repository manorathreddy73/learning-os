# Mistakes & Misconceptions — Databases

> Pre-loaded with the most common SQL and database conceptual traps. Add your own as you encounter them.

---

## Common Pitfalls

### Pitfall 1: `!=` does not catch NULLs

**The trap:** Writing `WHERE column != 'value'` expecting it to return all other rows including NULLs.

**The fix:** Add `OR column IS NULL` explicitly.

```sql
-- Wrong: misses rows where status IS NULL
SELECT * FROM orders WHERE status != 'closed';

-- Right: includes NULL status rows
SELECT * FROM orders WHERE status != 'closed' OR status IS NULL;

-- Alternative: COALESCE
SELECT * FROM orders WHERE COALESCE(status, '') != 'closed';
```

**Why:** NULL comparisons always evaluate to NULL (unknown), not TRUE or FALSE. A WHERE clause only passes rows where the condition is TRUE.

---

### Pitfall 2: Using a SELECT alias in WHERE

**The trap:** Defining an alias in SELECT and trying to use it in WHERE.

**The fix:** Use HAVING for filtered aggregates, or wrap in a CTE/subquery.

```sql
-- Wrong: 'total' doesn't exist at WHERE evaluation time
SELECT customer_id, SUM(amount) AS total
FROM orders
WHERE total > 500
GROUP BY customer_id;

-- Right: use HAVING for post-aggregation filtering
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING SUM(amount) > 500;
```

**Why:** SQL's logical execution order: FROM → WHERE → GROUP BY → HAVING → SELECT. The alias is created in SELECT, which runs after WHERE.

---

### Pitfall 3: COUNT(*) vs COUNT(column)

**The trap:** Assuming `COUNT(column)` counts all rows the same way as `COUNT(*)`.

**The fix:** Know which you want. Use `COUNT(*)` to count rows, `COUNT(column)` to count non-NULL values.

```sql
SELECT
  COUNT(*)              AS total_rows,          -- 100
  COUNT(email)          AS rows_with_email,      -- 87 (13 NULLs excluded)
  COUNT(DISTINCT email) AS unique_emails         -- 85 (also deduplicates)
FROM users;
```

`COUNT(column)` ignores NULLs. `COUNT(*)` counts every row regardless of NULLs.

---

### Pitfall 4: JOIN order affects result with NULLs — INNER vs LEFT JOIN

**The trap:** Using INNER JOIN when you need LEFT JOIN, silently dropping rows with no match.

**The fix:** Think about whether you want rows with no match included or excluded.

```sql
-- INNER JOIN: only customers who have at least one order
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;

-- LEFT JOIN: all customers, including those with zero orders
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;
-- Customers with no orders: order_count = 0 (because COUNT(o.id) skips NULLs)
```

If you want "all X with their associated Y (if any)", use LEFT JOIN. If you only want "X that have Y", use INNER JOIN.

---

### Pitfall 5: `LAST_VALUE` with default window frame

**The trap:** Expecting `LAST_VALUE()` to return the last value in the partition, but getting the current row's value instead.

**The fix:** Always specify the frame explicitly for `LAST_VALUE`.

```sql
-- Wrong: returns current row's salary (default frame ends at current row)
SELECT name, LAST_VALUE(salary) OVER (PARTITION BY dept_id ORDER BY salary)
FROM employees;

-- Right: extend frame to end of partition
SELECT name, LAST_VALUE(salary) OVER (
  PARTITION BY dept_id ORDER BY salary
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
) FROM employees;
```

**Why:** When `ORDER BY` is present, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. `LAST_VALUE` at the current row = the current row's value.

---

### Pitfall 6: `RANK()` vs `ROW_NUMBER()` when you need exactly N results

**The trap:** Using `RANK()` for top-N-per-group queries and getting more or fewer results than expected.

**The fix:** Use `ROW_NUMBER()` when you need exactly N results; `RANK()` when ties should be included.

```sql
-- Using RANK(): if two employees tie for rank 1, you get 2 rows with rn=1 and none with rn=2
WITH ranked AS (
  SELECT name, dept_id, salary,
         RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees
)
SELECT * FROM ranked WHERE rn <= 2;  -- might return 3 rows in a dept (1, 1, 3)

-- Using ROW_NUMBER(): always returns exactly 2 rows per dept
WITH ranked AS (
  SELECT name, dept_id, salary,
         ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees
)
SELECT * FROM ranked WHERE rn <= 2;  -- always 2 rows per dept
```

---

### Pitfall 7: Forgetting that GROUP BY requires all non-aggregate columns in SELECT

**The trap:** Selecting a column in SELECT that isn't in GROUP BY and isn't an aggregate.

**The fix:** Every column in SELECT must either be in GROUP BY or wrapped in an aggregate function.

```sql
-- Wrong: 'name' is neither in GROUP BY nor an aggregate
SELECT dept_id, name, COUNT(*)
FROM employees
GROUP BY dept_id;  -- ERROR in PostgreSQL/SQL Server; MySQL may silently pick an arbitrary name

-- Right
SELECT dept_id, COUNT(*)
FROM employees
GROUP BY dept_id;

-- Or: use window function if you need both
SELECT dept_id, name, COUNT(*) OVER (PARTITION BY dept_id) AS dept_count
FROM employees;
```

---

## Misconceptions Log

### Misconception #1
**What I thought:** "Relational" means tables that relate to each other via foreign keys.

**What's actually true:** "Relational" refers to the mathematical concept of a **relation** — a set of tuples. Foreign keys are a consequence of this model, not the definition.

**Related file:** `01-foundations/01-relational-model.md`

---

### Misconception #2
**What I thought:** Window functions run before GROUP BY.

**What's actually true:** Window functions run **after** GROUP BY and HAVING, in the SELECT phase. You cannot window-function over rows that were collapsed by GROUP BY.

```sql
-- This fails: can't use window function before GROUP BY collapses rows
SELECT dept_id, AVG(salary), RANK() OVER (ORDER BY salary) FROM employees GROUP BY dept_id;
-- ERROR: column "employees.salary" must appear in GROUP BY or aggregate function

-- If you need both: use a subquery/CTE
WITH dept_avgs AS (
  SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id
)
SELECT dept_id, avg_sal, RANK() OVER (ORDER BY avg_sal DESC) FROM dept_avgs;
```

**Related file:** `01-foundations/03-sql-mental-model.md`

---

### Misconception #3
**What I thought:** Adding more indexes always makes the database faster.

**What's actually true:** Indexes speed up reads but slow down writes. Every index must be updated on every INSERT/UPDATE/DELETE. Over-indexing causes measurable write latency and index bloat.

**Related file:** `03-indexing/04-when-indexes-hurt.md`

---

## Debugging Checklist

When a query returns wrong results:

- [ ] Check for NULL comparisons — are you using `IS NULL` / `IS NOT NULL` where needed?
- [ ] Check JOIN type — should this be LEFT JOIN instead of INNER JOIN?
- [ ] Check execution order — is your alias or aggregate in the wrong clause?
- [ ] Run `EXPLAIN` — is the query plan what you expected?
- [ ] Test with a small dataset where you know the expected output
- [ ] Check GROUP BY — are all non-aggregate SELECT columns included?
- [ ] For window functions — is the PARTITION BY and ORDER BY correct?

---

## Mistakes by Category

### Syntax / Surface-Level
- `=` vs `IS NULL` for null comparisons
- Missing column in GROUP BY
- Using SELECT alias in WHERE

### Conceptual / Deep
- Three-valued logic (NULL handling)
- Execution order (WHERE before SELECT, etc.)
- LAST_VALUE default frame behavior
- RANK vs ROW_NUMBER for top-N

### Application / Real-World
- INNER vs LEFT JOIN silently dropping rows
- Not running ANALYZE after bulk loads (stale statistics)
- Indexing low-cardinality columns that the planner ignores anyway

---

*Last updated: 2026-03-29*
