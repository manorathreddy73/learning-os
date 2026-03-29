# Unit 04 — Query Optimization

## What This Unit Is
How the database decides how to execute your query, how to read and interpret EXPLAIN plans, and how to rewrite queries for performance.

## Why It Matters
Writing a query that returns the right result is step one. Writing one that does so efficiently — especially at scale — requires understanding what the query planner is doing and why.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-query-planner.md` | Cost-based planning, statistics, plan nodes |
| `02-explain-plans.md` | Reading EXPLAIN and EXPLAIN ANALYZE output |
| `03-query-rewrites.md` | Pattern rewrites that change execution plans |
| `04-statistics.md` | Table statistics, ANALYZE, histogram buckets, correlation |

## Learning Goals
- Read an EXPLAIN ANALYZE output and identify bottlenecks
- Understand what "cost" means in a query plan
- Know which query patterns consistently produce bad plans
- Understand when and why the planner makes wrong estimates
