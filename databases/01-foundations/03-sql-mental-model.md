# 03 — SQL Mental Model: Logical Order of Operations

## The Problem With How SQL Looks

SQL reads like a sentence: `SELECT name FROM employees WHERE dept = 'Eng'`

But the database doesn't execute it in that order. The mismatch between **written order** and **execution order** is the source of many subtle bugs and errors.

---

## Logical Order of Execution

This is the order the database *logically evaluates* a query (not necessarily physical execution — the optimizer may reorder things, but the result must be as if these ran in this order):

```
1.  FROM          -- identify and join source tables
2.  ON            -- apply join conditions
3.  JOIN          -- perform the join (repeat 1-3 for each join)
4.  WHERE         -- filter rows (before grouping)
5.  GROUP BY      -- group rows
6.  HAVING        -- filter groups (after grouping)
7.  SELECT        -- compute output columns, apply expressions
8.  DISTINCT      -- remove duplicates
9.  ORDER BY      -- sort results
10. LIMIT/OFFSET  -- return a subset
```

---

## Why This Order Matters: Common Bug Patterns

### Bug 1: Using a SELECT alias in WHERE

```sql
-- ERROR: column "annual_salary" does not exist
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 50000;
```

`WHERE` runs at step 4. `SELECT` runs at step 7. The alias `annual_salary` doesn't exist yet when `WHERE` is evaluated.

**Fix:**
```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 50000;

-- or with a subquery/CTE:
WITH computed AS (
  SELECT salary * 12 AS annual_salary FROM employees
)
SELECT * FROM computed WHERE annual_salary > 50000;
```

### Bug 2: Filtering aggregates in WHERE instead of HAVING

```sql
-- ERROR: aggregates not allowed in WHERE
SELECT dept_id, COUNT(*) AS headcount
FROM employees
WHERE COUNT(*) > 5      -- wrong: WHERE runs before GROUP BY
GROUP BY dept_id;

-- Correct:
SELECT dept_id, COUNT(*) AS headcount
FROM employees
GROUP BY dept_id
HAVING COUNT(*) > 5;    -- HAVING runs after GROUP BY
```

### Bug 3: Using SELECT alias in GROUP BY (sometimes)

```sql
-- Works in MySQL and PostgreSQL, but not SQL Server or Oracle
SELECT dept_id, salary * 12 AS annual
FROM employees
GROUP BY annual;        -- alias not yet defined in standard SQL

-- Safe version (always works):
GROUP BY salary * 12
```

---

## FROM and JOINs: Building the Working Set

The `FROM` clause builds a working set of rows. Every JOIN adds more rows (or filters them for INNER joins).

```sql
FROM orders o
  INNER JOIN customers c ON o.customer_id = c.id    -- step 1+2
  LEFT JOIN order_items oi ON oi.order_id = o.id    -- step 3
```

After all JOINs complete, you have a potentially large virtual table. `WHERE` then filters it down.

**Key insight:** `ON` vs `WHERE` for OUTER JOINs behaves differently.

```sql
-- These are NOT equivalent for LEFT JOIN:

-- Version A: filter in ON (preferred for outer join conditions)
SELECT o.id, c.name
FROM orders o
  LEFT JOIN customers c ON o.customer_id = c.id AND c.country = 'US';

-- Version B: filter in WHERE (turns LEFT JOIN into INNER JOIN!)
SELECT o.id, c.name
FROM orders o
  LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.country = 'US';
```

In Version A: orders without a matching US customer still appear (with NULL for `c.name`).
In Version B: rows where `c.country IS NULL` are filtered out by WHERE — you've lost the LEFT JOIN's purpose.

---

## GROUP BY: What You Can and Cannot SELECT

After `GROUP BY`, each group collapses to a single row. You can only `SELECT`:
1. Columns that appear in `GROUP BY`
2. Aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`)
3. Expressions fully determined by (1)

```sql
-- ERROR in standard SQL (and PostgreSQL/SQL Server):
SELECT dept_id, name, COUNT(*)  -- 'name' is not in GROUP BY and not aggregated
FROM employees
GROUP BY dept_id;

-- MySQL allows this (picks an arbitrary value for 'name') — a footgun
```

---

## SELECT: Later Than You Think

`SELECT` runs 7th. This means:
- Window functions (which appear in SELECT) run after GROUP BY
- DISTINCT runs after all SELECT expressions are computed
- You cannot reference an alias defined in SELECT anywhere before ORDER BY

`ORDER BY` is special — it *can* reference SELECT aliases because it runs last.

```sql
-- This works:
SELECT salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;   -- ORDER BY sees SELECT aliases
```

---

## LIMIT / OFFSET: A Warning

`LIMIT` runs last (step 10), but the database must still evaluate everything above it first — unless the query planner can use an index to avoid a full scan.

`OFFSET` is expensive for large values:
```sql
-- This reads and discards 10,000 rows before returning 10
SELECT * FROM events ORDER BY created_at DESC LIMIT 10 OFFSET 10000;
```

**Better pattern for pagination:**
```sql
-- Keyset pagination: remember the last seen value
SELECT * FROM events
WHERE created_at < :last_seen_timestamp
ORDER BY created_at DESC
LIMIT 10;
```

---

## Quick Reference

```
Written order:    SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
Execution order:  FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

This table explains:
- Why aliases defined in SELECT can't be used in WHERE
- Why aggregates can't appear in WHERE
- Why LEFT JOIN + WHERE on the joined table becomes an INNER JOIN

---

## Key Takeaways
- SQL executes in logical order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
- SELECT aliases are not visible until ORDER BY — use CTEs/subqueries for earlier access
- ON and WHERE filter at different stages — critical difference for OUTER JOINs
- OFFSET-based pagination reads and discards rows; prefer keyset pagination for large datasets

## Things to Revisit
- Window functions: they appear in SELECT but have their own evaluation frame
- Query planner: the *physical* execution order can differ from logical order (but results must match)

## One-Sentence Summary
SQL is written in one order but evaluated in a different order, and knowing that sequence prevents an entire class of common bugs.
