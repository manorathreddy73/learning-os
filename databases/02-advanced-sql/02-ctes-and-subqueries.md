# 02 — CTEs and Subqueries

## Three Ways to Nest Queries

When a query needs results from another query, you have three tools:

| Tool | Syntax | Best For |
|------|--------|----------|
| Inline subquery | In FROM, WHERE, or SELECT | One-off, simple references |
| CTE (Common Table Expression) | `WITH name AS (...)` | Named, reusable, readable steps |
| Recursive CTE | `WITH RECURSIVE name AS (...)` | Hierarchical / tree data |

---

## Subqueries

### Scalar Subquery (returns one value)
```sql
-- Compare each employee's salary to the company average
SELECT name, salary,
       salary - (SELECT AVG(salary) FROM employees) AS diff_from_avg
FROM employees;
```
Executes once, returns a single value. Efficient.

### Row Subquery (returns one row, multiple columns)
```sql
SELECT * FROM employees
WHERE (dept_id, salary) = (SELECT dept_id, MAX(salary) FROM employees WHERE name = 'Alice');
```

### Table Subquery / Derived Table (returns multiple rows)
```sql
-- Must be aliased in FROM
SELECT d.dept_name, sub.avg_salary
FROM departments d
  JOIN (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept_id
  ) sub ON d.id = sub.dept_id;
```

### Correlated Subquery
A subquery that references the outer query's current row. Runs once per outer row — can be slow.

```sql
-- Find employees who earn more than their department's average
SELECT name, salary, dept_id
FROM employees e
WHERE salary > (
  SELECT AVG(salary)
  FROM employees
  WHERE dept_id = e.dept_id  -- references outer row's dept_id
);
```

**Performance warning:** If the outer table has 100,000 rows, this subquery executes 100,000 times.
Usually rewritable with a JOIN or window function:

```sql
-- More efficient equivalent using window function
SELECT name, salary, dept_id
FROM (
  SELECT name, salary, dept_id,
         AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
  FROM employees
) sub
WHERE salary > dept_avg;
```

### EXISTS vs IN

```sql
-- IN: fetches all matching values, then checks membership
SELECT * FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE country = 'US');

-- EXISTS: stops at first match, better for large subquery results
SELECT * FROM orders o
WHERE EXISTS (
  SELECT 1 FROM customers c
  WHERE c.id = o.customer_id AND c.country = 'US'
);
```

**When to prefer EXISTS:**
- The subquery could return many rows (EXISTS short-circuits)
- The subquery result would have duplicates (IN deduplicates; EXISTS doesn't need to)
- NULLs in subquery: `IN` returns NULL (not FALSE) for unmatched rows when NULLs are present; `EXISTS` handles this correctly

---

## CTEs (Common Table Expressions)

```sql
WITH dept_stats AS (
  SELECT dept_id,
         AVG(salary)  AS avg_salary,
         MAX(salary)  AS max_salary,
         COUNT(*)     AS headcount
  FROM employees
  GROUP BY dept_id
)
SELECT e.name, e.salary, ds.avg_salary,
       e.salary - ds.avg_salary AS diff
FROM employees e
  JOIN dept_stats ds ON e.dept_id = ds.dept_id
ORDER BY diff DESC;
```

### CTE vs Subquery: When to Use Which

| Choose CTE when... | Choose subquery when... |
|--------------------|------------------------|
| You reference the same derived table more than once | It's a simple one-off reference |
| Readability matters — breaking down complex logic | The query is short and inline makes it clear |
| You need recursion | You don't |

**Performance note:** In PostgreSQL, a CTE is an "optimization fence" in versions < 12 — the planner couldn't push conditions into it. Since PostgreSQL 12, CTEs are inlined by default unless you use `WITH ... AS MATERIALIZED (...)`.

```sql
-- Force materialization (old behavior, creates a temp result):
WITH MATERIALIZED dept_stats AS ( ... )

-- Allow inlining (new default, planner can optimize):
WITH NOT MATERIALIZED dept_stats AS ( ... )
```

### Multiple CTEs

```sql
WITH
  active_users AS (
    SELECT id FROM users WHERE last_login > NOW() - INTERVAL '30 days'
  ),
  user_orders AS (
    SELECT user_id, COUNT(*) AS order_count, SUM(total) AS revenue
    FROM orders
    WHERE user_id IN (SELECT id FROM active_users)
    GROUP BY user_id
  )
SELECT u.name, uo.order_count, uo.revenue
FROM users u
  JOIN user_orders uo ON u.id = uo.user_id
ORDER BY uo.revenue DESC;
```

---

## Recursive CTEs

Recursive CTEs have two parts connected by `UNION ALL`:
1. **Anchor**: the base case (non-recursive starting rows)
2. **Recursive member**: refers to the CTE itself, adds rows each iteration

```sql
WITH RECURSIVE cte_name AS (
  -- Anchor: base case
  SELECT ...

  UNION ALL

  -- Recursive: references cte_name, runs until it returns no rows
  SELECT ... FROM source JOIN cte_name ON ...
)
SELECT * FROM cte_name;
```

### Example 1: Organizational Hierarchy

```sql
-- employees(id, name, manager_id)
-- Find all reports under employee 5, at any depth

WITH RECURSIVE org_tree AS (
  -- Anchor: start with the root employee
  SELECT id, name, manager_id, 0 AS depth
  FROM employees
  WHERE id = 5

  UNION ALL

  -- Recursive: find direct reports of current employees in tree
  SELECT e.id, e.name, e.manager_id, ot.depth + 1
  FROM employees e
    JOIN org_tree ot ON e.manager_id = ot.id
)
SELECT id, name, depth
FROM org_tree
ORDER BY depth, name;
```

### Example 2: Number Series Generation

```sql
-- Generate numbers 1 to 100
WITH RECURSIVE series AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM series WHERE n < 100
)
SELECT n FROM series;
```

### Example 3: Path Finding

```sql
-- Find the path from a node to the root
WITH RECURSIVE path AS (
  SELECT id, name, manager_id, ARRAY[name] AS path_names
  FROM employees
  WHERE id = 42  -- start node

  UNION ALL

  SELECT e.id, e.name, e.manager_id, path_names || e.name
  FROM employees e
    JOIN path p ON e.id = p.manager_id
)
SELECT path_names FROM path WHERE manager_id IS NULL;
```

### Cycle Prevention

Recursive CTEs can loop infinitely if the data has cycles (e.g., A → B → A).

```sql
WITH RECURSIVE tree AS (
  SELECT id, parent_id, ARRAY[id] AS visited
  FROM nodes WHERE parent_id IS NULL

  UNION ALL

  SELECT n.id, n.parent_id, visited || n.id
  FROM nodes n
    JOIN tree t ON n.parent_id = t.id
  WHERE NOT n.id = ANY(visited)  -- stop if we've seen this node
)
SELECT * FROM tree;
```

PostgreSQL 14+ also supports `WITH RECURSIVE ... CYCLE id SET is_cycle USING path` syntax.

---

## Choosing Between Tools: Decision Guide

```
Need to reference derived results multiple times?
  → CTE

Simple one-off filter?
  → Subquery (WHERE x IN (...) or WHERE EXISTS (...))

Building results step by step (complex logic)?
  → Chain of CTEs

Hierarchical/tree data?
  → Recursive CTE

Performance-critical path, same result used many times?
  → Consider a temp table or materialized CTE
```

---

## Key Takeaways
- Correlated subqueries run per outer row — usually replaceable with a JOIN or window function
- `EXISTS` short-circuits and handles NULLs more predictably than `IN`
- CTEs improve readability; in PostgreSQL 12+ they're inlined by default (not a performance fence)
- Recursive CTEs are the cleanest way to query hierarchical data — always include cycle detection

## Things to Revisit
- `LATERAL` subqueries (next file) — a subquery that can reference earlier FROM items
- Temp tables vs CTEs for complex multi-step transformations

## One-Sentence Summary
CTEs and subqueries let you decompose complex queries into named, reusable steps — and recursive CTEs unlock hierarchical queries that would otherwise require application code.
