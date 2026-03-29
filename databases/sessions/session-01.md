# Session 01 — Setup and Orientation

**Date:** 2026-03-17
**Units covered:** Overview, Unit 01, Unit 02

---

### Question
I want to deepen my knowledge of databases, starting from beginner-to-intermediate and working up to advanced engineering topics. Can you structure a comprehensive learning guide?

### Answer
Created a 10-unit learning guide covering:
1. Foundations (relational model, normalization, SQL execution order)
2. Advanced SQL (window functions, CTEs, set ops, LATERAL)
3. Indexing
4. Query Optimization
5. Transactions & Concurrency
6. Storage Internals
7. Database Design Patterns
8. Scaling & Architecture
9. NoSQL & Modern Databases
10. Performance Tuning

Units 01 and 02 are fully written. Units 03–10 have README roadmaps and are ready to be populated.

---

## Key Takeaways from This Session
- The relational model is a mathematical framework (sets of typed tuples), not just "tables"
- Normalization eliminates update anomalies by storing each fact once
- SQL executes in logical order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
- Window functions keep all rows while computing aggregates across related rows
- CTEs in PostgreSQL 12+ are inlined by default (not an optimization fence)
- LATERAL allows subqueries in FROM to reference preceding table columns

## Things to Revisit
- Relational algebra operators — the mathematical foundation of SQL
- GROUPING SETS, ROLLUP, CUBE — multi-dimensional aggregation
- Named window definitions (WINDOW clause)

## One-Sentence Summary
A comprehensive database learning guide has been structured, with foundations and advanced SQL fully written, and roadmaps laid for all advanced topics.
