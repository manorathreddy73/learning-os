# Databases — Advanced Learning Guide

## What This Topic Is
A structured, progressive deep-dive into how databases work — not just how to use them, but how they think, store, and execute. This guide takes you from confident SQL writer to someone who can design schemas, tune queries, reason about concurrency, and make architectural decisions.

## Why It Matters
Most performance problems, data integrity bugs, and scaling failures trace back to misunderstanding the database. Knowing *why* a query is slow, *what* a transaction actually protects, and *how* indexes work internally changes how you write every query and design every schema.

## Prerequisites
- Comfortable writing SELECT, JOIN, GROUP BY, basic subqueries
- Familiar with basic schema design (tables, primary keys, foreign keys)
- Some exposure to at least one RDBMS (PostgreSQL, MySQL, SQLite, SQL Server)

---

## Learning Roadmap

| Unit | Topic | Focus |
|------|-------|-------|
| 01 | Foundations | Relational model, normalization, SQL mental model |
| 02 | Advanced SQL | Window functions, CTEs, lateral joins, analytical queries |
| 03 | Indexing | B-tree internals, index types, when indexes hurt |
| 04 | Query Optimization | EXPLAIN plans, the query planner, statistics, rewrites |
| 05 | Transactions | ACID, isolation levels, MVCC, locks, deadlocks |
| 06 | Storage Internals | Pages, buffer pool, WAL, storage engines |
| 07 | Database Design | Normal forms revisited, patterns, anti-patterns |
| 08 | Scaling | Partitioning, sharding, replication, CAP theorem |
| 09 | NoSQL & Modern DBs | Document, key-value, columnar, graph — and when to use each |
| 10 | Performance Tuning | Profiling, slow query logs, caching, connection pooling |

---

## How to Use This Guide
- Work through units in order — later units build on earlier ones
- Each unit has its own `README.md` with a mini-roadmap
- Numbered files within each unit are meant to be read in sequence
- After each file, write your own summary before moving on (Feynman technique)
- Log questions and answers in `sessions/`

---

## Key Themes Throughout
- **Tradeoffs are everywhere** — every optimization costs something else
- **Understand the engine's perspective** — think like the query planner
- **Measure before optimizing** — intuition is often wrong
- **Design for reads or writes, not both equally**
- **Concurrency is hard** — most subtle bugs live here
