# Concept Map — Databases

> How the units in this folder connect to each other, and why the order matters.

---

## Overview Diagram

```
          ┌─────────────────────────────────────────┐
          │         RELATIONAL MODEL                │
          │   (sets, tuples, keys, NULL semantics)   │
          └──────────────────┬──────────────────────┘
                             │ foundation for everything
              ┌──────────────┼───────────────────┐
              ▼              ▼                   ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │   SQL Logic  │  │ Normalization│  │  Schema      │
    │ (exec order, │  │ (1NF/2NF/3NF)│  │  Design      │
    │  WHERE/HAVING│  │              │  │  (Unit 07)   │
    └──────┬───────┘  └──────────────┘  └──────────────┘
           │
           ▼
    ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
    │  Advanced    │     │   Indexing   │     │  Query       │
    │  SQL         │────▶│  (Unit 03)   │────▶│  Optimization│
    │  (Unit 02)   │     │              │     │  (Unit 04)   │
    └──────────────┘     └──────────────┘     └──────────────┘
                                                      │
                                ┌─────────────────────┤
                                ▼                     ▼
                       ┌──────────────┐      ┌──────────────┐
                       │ Transactions │      │  Storage     │
                       │  ACID, MVCC  │      │  Internals   │
                       │  (Unit 05)   │      │  (Unit 06)   │
                       └──────┬───────┘      └──────────────┘
                              │
                              ▼
                       ┌──────────────────────────────┐
                       │         SCALING              │
                       │ Partitioning, Sharding, CAP  │
                       │         (Unit 08)            │
                       └──────────────────────────────┘
```

---

## Concept Relationships

| Concept | Depends On | Leads To | Unit |
|---------|------------|----------|------|
| Relational model | — | All SQL reasoning | 01-foundations |
| Normalization | Relational model | Schema design, reducing anomalies | 01-foundations |
| SQL execution order | Relational model | Correct query writing | 01-foundations |
| Window functions | GROUP BY, aggregates | Analytics queries | 02-advanced-sql |
| CTEs | Basic SELECT | Recursive queries, readability | 02-advanced-sql |
| B-tree internals | — | Index types, strategy | 03-indexing |
| Index types | B-tree internals | Index strategy | 03-indexing |
| Index strategy | Index types, SQL execution | Query optimization | 03-indexing |
| EXPLAIN plans | Index knowledge | Query rewriting | 04-query-optimization |
| ACID properties | Transactions concept | Isolation levels | 05-transactions |
| MVCC | ACID, storage | Isolation, locking | 05-transactions |
| Pages, buffer pool | Storage concepts | WAL, crash recovery | 06-storage-internals |
| CAP theorem | Transactions, consistency | NoSQL tradeoffs | 08-scaling |

---

## How They Connect

### The "why is my query slow?" chain

```
Query is slow
    │
    ▼
Run EXPLAIN ANALYZE          (Unit 04)
    │
    ├── Seq Scan on large table → missing index  (Unit 03)
    │       └── Add correct index → understand B-tree, index types, strategy
    │
    ├── Index Scan but slow → wrong index type or column order  (Unit 03)
    │
    └── Correct plan but still slow → statistics stale, I/O bound  (Unit 04, 06)
```

### The "data integrity" chain

```
How do I guarantee my data is always correct?
    │
    ▼
Normalization — eliminate redundancy and anomalies  (Unit 01)
    │
    ▼
Constraints (PK, FK, UNIQUE, CHECK) — enforce rules at the DB level
    │
    ▼
Transactions — ACID guarantees for multi-step operations  (Unit 05)
    │
    ▼
Isolation levels — how much do concurrent transactions see each other?  (Unit 05)
```

### The "what happened to performance at scale?" chain

```
Fast at 1,000 rows → slow at 10,000,000 rows
    │
    ▼
Table scans become expensive → indexing strategy  (Unit 03)
    │
    ▼
Indexes become large → storage internals, buffer pool  (Unit 06)
    │
    ▼
Single machine limit → partitioning, read replicas  (Unit 08)
    │
    ▼
Horizontal scaling tradeoffs → CAP theorem, eventual consistency  (Unit 08)
```

---

## Learning Sequence

```
Start Here
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ Unit 01: FOUNDATIONS  ✅ Complete                     │
│    - Relational model, keys, NULL semantics           │
│    - Normalization (1NF, 2NF, 3NF)                   │
│    - SQL execution order mental model                 │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ Unit 02: ADVANCED SQL  ✅ Complete                    │
│    - Window functions (RANK, LAG, LEAD, frames)       │
│    - CTEs and recursive queries                       │
│    - Set operations, LATERAL joins                    │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ Unit 03: INDEXING  ✅ Complete                        │
│    - B-tree internals                                 │
│    - Index types (Hash, GIN, GiST, BRIN, Partial)    │
│    - Index strategy (column order, covering, EXPLAIN) │
│    - When indexes hurt                                │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ Units 04–10: COMING NEXT                              │
│    04 Query Optimization — EXPLAIN plans, rewrites    │
│    05 Transactions — ACID, isolation, locks           │
│    06 Storage — Pages, WAL, buffer pool               │
│    07 Design — Patterns, anti-patterns                │
│    08 Scaling — Partitioning, replication, CAP        │
│    09 NoSQL — When not to use an RDBMS               │
│    10 Performance Tuning — Profiling, caching         │
└───────────────────────────────────────────────────────┘
```

---

## Key Terms Quick Reference

| Term | Definition | First Seen |
|------|------------|------------|
| Relation | A set of tuples sharing the same attribute schema | `01-foundations/01-relational-model.md` |
| Candidate key | Minimal set of attributes that uniquely identifies a tuple | `01-foundations/01-relational-model.md` |
| NULL | Absence of a value — breaks two-valued logic | `01-foundations/01-relational-model.md` |
| 1NF | Atomic values, no repeating groups | `01-foundations/02-normalization.md` |
| 3NF | No transitive dependencies | `01-foundations/02-normalization.md` |
| Execution order | FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY | `01-foundations/03-sql-mental-model.md` |
| Window function | Aggregate computed across related rows without collapsing | `02-advanced-sql/01-window-functions.md` |
| PARTITION BY | Divides rows into groups for window calculation | `02-advanced-sql/01-window-functions.md` |
| CTE | Named temporary result set; WITH clause | `02-advanced-sql/02-ctes-and-subqueries.md` |
| B-tree | Balanced tree index; default in PostgreSQL | `03-indexing/01-btree-internals.md` |
| Covering index | Index includes all columns needed by a query (no heap fetch) | `03-indexing/03-index-strategy.md` |
| Index-only scan | Query answered entirely from index, no table access | `03-indexing/03-index-strategy.md` |
| Index bloat | Dead tuple accumulation in index pages | `03-indexing/04-when-indexes-hurt.md` |

---

## External Connections

- **JavaScript topic**: SQL queries are triggered by JavaScript (fetch/AJAX) — understanding query performance affects API response time
- **Kafka topic**: Database transactions (Unit 05) and Kafka delivery semantics both address the same underlying problem — how to guarantee exactly-once state changes in a distributed system

---

## Gaps to Fill

- [ ] Execution plan shape — nested loop vs hash join vs merge join
- [ ] MVCC internals — xmin/xmax, how PostgreSQL handles concurrent reads and writes
- [ ] Connection pooling — PgBouncer, why it matters before scaling vertically runs out

---

*Last updated: 2026-03-29*
