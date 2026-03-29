# 03 — Set Operations and LATERAL Joins

## Set Operations

Set operations combine the results of two or more queries. Both queries must have the same number of columns with compatible types.

| Operator | Returns |
|----------|---------|
| `UNION ALL` | All rows from both queries, including duplicates |
| `UNION` | All rows, duplicates removed |
| `INTERSECT` | Only rows present in both queries |
| `EXCEPT` / `MINUS` | Rows in first query not in second |

### UNION vs UNION ALL

```sql
-- UNION ALL: fast, keeps duplicates
SELECT customer_id FROM orders_2023
UNION ALL
SELECT customer_id FROM orders_2024;

-- UNION: deduplicates — requires a sort/hash pass, slower
SELECT customer_id FROM orders_2023
UNION
SELECT customer_id FROM orders_2024;
```

**Default to `UNION ALL`** unless you specifically need deduplication. `UNION` is `UNION ALL` plus a `DISTINCT` step — pay for it only when needed.

### INTERSECT — Common Rows

```sql
-- Customers who ordered in both 2023 and 2024
SELECT customer_id FROM orders_2023
INTERSECT
SELECT customer_id FROM orders_2024;

-- Equivalent JOIN:
SELECT DISTINCT o23.customer_id
FROM orders_2023 o23
  JOIN orders_2024 o24 ON o23.customer_id = o24.customer_id;
```

### EXCEPT — Set Difference

```sql
-- Customers who ordered in 2023 but NOT in 2024 (lapsed customers)
SELECT customer_id FROM orders_2023
EXCEPT
SELECT customer_id FROM orders_2024;

-- Equivalent with NOT EXISTS:
SELECT DISTINCT customer_id FROM orders_2023 o23
WHERE NOT EXISTS (
  SELECT 1 FROM orders_2024 WHERE customer_id = o23.customer_id
);
```

### Set Operations and ORDER BY

`ORDER BY` applies to the entire result, not individual queries. It must appear at the end:

```sql
SELECT name, 'employee' AS type FROM employees
UNION ALL
SELECT name, 'contractor' AS type FROM contractors
ORDER BY name;  -- applies to combined result
```

### Practical Use: Combining Schemas

```sql
-- Consolidate data from sharded monthly tables
SELECT * FROM events_2024_01
UNION ALL SELECT * FROM events_2024_02
UNION ALL SELECT * FROM events_2024_03;
```

---

## LATERAL Joins

A `LATERAL` join allows a subquery in `FROM` to **reference columns from preceding tables** in the same `FROM` clause. Without `LATERAL`, subqueries in `FROM` are evaluated independently.

### The Problem LATERAL Solves

```sql
-- This DOESN'T WORK: subquery can't reference outer o.customer_id
SELECT o.id, recent.total
FROM orders o
  JOIN (
    SELECT total FROM order_items
    WHERE order_id = o.id    -- ERROR: o.id not in scope here
    ORDER BY created_at DESC
    LIMIT 1
  ) recent ON true;

-- With LATERAL it works:
SELECT o.id, recent.total
FROM orders o
  JOIN LATERAL (
    SELECT total FROM order_items
    WHERE order_id = o.id    -- o.id is now in scope
    ORDER BY created_at DESC
    LIMIT 1
  ) recent ON true;
```

Think of `LATERAL` as a for-each: for each row on the left, evaluate the subquery using that row's values.

### LEFT JOIN LATERAL

Use `LEFT JOIN LATERAL` when you want to keep rows even if the lateral subquery returns nothing:

```sql
-- Get the most recent order for each customer
-- (customers with no orders still appear)
SELECT c.name, recent_order.total, recent_order.order_date
FROM customers c
  LEFT JOIN LATERAL (
    SELECT total, created_at AS order_date
    FROM orders
    WHERE customer_id = c.id
    ORDER BY created_at DESC
    LIMIT 1
  ) recent_order ON true;
```

### LATERAL vs Correlated Subquery

Both can reference outer rows. Key differences:

| | Correlated Subquery | LATERAL |
|--|---------------------|---------|
| Location | WHERE, SELECT | FROM |
| Returns | Single value (scalar) or boolean | Multiple rows and columns |
| Can JOIN on | No | Yes |
| Can return multiple rows | No (scalar) | Yes |

```sql
-- Correlated subquery in SELECT (scalar):
SELECT name,
       (SELECT MAX(salary) FROM employees WHERE dept_id = d.id) AS top_salary
FROM departments d;

-- LATERAL equivalent (can return multiple columns):
SELECT d.name, top.salary AS top_salary, top.employee_name
FROM departments d
  LEFT JOIN LATERAL (
    SELECT salary, name AS employee_name
    FROM employees
    WHERE dept_id = d.id
    ORDER BY salary DESC
    LIMIT 1
  ) top ON true;
```

### Top-N Per Group with LATERAL

```sql
-- Top 3 products by revenue for each category
SELECT cat.name AS category, p.product_name, p.revenue
FROM categories cat
  JOIN LATERAL (
    SELECT product_name, revenue
    FROM products
    WHERE category_id = cat.id
    ORDER BY revenue DESC
    LIMIT 3
  ) p ON true;
```

This is often cleaner than the CTE + ROW_NUMBER pattern and can be more efficient when the limit is small and there's an index on `(category_id, revenue)`.

### CROSS JOIN LATERAL (unnesting arrays/functions)

```sql
-- Unnest an array column into rows
SELECT u.name, tag
FROM users u
  CROSS JOIN LATERAL unnest(u.tags) AS tag;

-- Equivalent shorthand (PostgreSQL allows this):
SELECT u.name, tag
FROM users u, unnest(u.tags) AS tag;
```

This is how you "explode" nested data (JSON arrays, PostgreSQL arrays) into rows.

---

## DISTINCT ON (PostgreSQL-specific)

Not a set operation, but solves the same "first-per-group" pattern elegantly:

```sql
-- Latest order per customer
SELECT DISTINCT ON (customer_id)
  customer_id, order_date, total
FROM orders
ORDER BY customer_id, order_date DESC;
```

`DISTINCT ON (customer_id)` keeps the first row for each `customer_id` — which, because of `ORDER BY customer_id, order_date DESC`, is the most recent order.

**Note:** `ORDER BY` must start with the same columns as `DISTINCT ON`.

This is generally more efficient than the ROW_NUMBER() CTE pattern for simple cases.

---

## Pattern Summary

| Problem | Best Tool |
|---------|-----------|
| Combine rows from multiple queries | `UNION ALL` |
| Rows in both results | `INTERSECT` |
| Rows in A but not B | `EXCEPT` |
| Subquery that references outer row, returns multiple rows | `LATERAL` |
| Top-N per group | `LATERAL` with LIMIT, or ROW_NUMBER() CTE |
| First row per group (PostgreSQL) | `DISTINCT ON` |
| Explode array/JSON into rows | `CROSS JOIN LATERAL unnest()` |

---

## Key Takeaways
- Default to `UNION ALL` — `UNION` adds a deduplicate step you often don't need
- `LATERAL` makes subqueries in FROM aware of preceding columns, enabling top-N and per-row logic
- `LEFT JOIN LATERAL ... ON true` is the standard pattern to preserve non-matching left rows
- PostgreSQL's `DISTINCT ON` is a clean, efficient alternative to ROW_NUMBER() for first-per-group

## Things to Revisit
- `TABLESAMPLE` — random sampling of a table without a full scan
- `GROUPING SETS`, `ROLLUP`, `CUBE` — multi-dimensional aggregation extensions

## One-Sentence Summary
Set operations combine query results mathematically, while LATERAL joins unlock per-row subqueries that return full result sets — together they cover patterns that would otherwise require multiple round trips or application-side logic.
