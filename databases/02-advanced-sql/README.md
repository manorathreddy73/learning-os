# Unit 02 — Advanced SQL

## What This Unit Is
SQL features that go far beyond basic SELECT/JOIN/GROUP BY. These tools let you express complex analytical and hierarchical queries without resorting to application-level loops or multiple round trips.

## Why It Matters
Window functions, CTEs, and lateral joins are the difference between a query that takes one database round trip and application code that makes hundreds. They're also where you'll see the most dramatic query simplification once you learn them.

## Files in This Unit

| File | Topic |
|------|-------|
| `01-window-functions.md` | OVER, PARTITION BY, RANK, LAG/LEAD, running totals |
| `02-ctes-and-subqueries.md` | WITH clauses, recursive CTEs, correlated subqueries |
| `03-set-ops-and-lateral.md` | UNION/INTERSECT/EXCEPT, LATERAL joins, CROSS JOIN LATERAL |

## Learning Goals
By the end of this unit you should be able to:
- Write window functions with custom frames (ROWS BETWEEN, RANGE BETWEEN)
- Use recursive CTEs for hierarchical/tree data
- Know when to use a CTE vs subquery vs temp table
- Write a LATERAL join and explain how it differs from a regular join
- Use DISTINCT ON (PostgreSQL) to get the latest-per-group efficiently
