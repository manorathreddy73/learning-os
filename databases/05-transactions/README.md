# Unit 05 — Transactions and Concurrency

## What This Unit Is
ACID guarantees, isolation levels, how MVCC works internally, locking strategies, and deadlocks. This is where most data integrity bugs live.

## Why It Matters
Concurrency bugs are the hardest class of database bugs: they're intermittent, hard to reproduce, and often silently corrupt data. Understanding what isolation levels actually guarantee (and don't) is essential for any serious application.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-acid.md` | What each ACID property actually means and costs |
| `02-isolation-levels.md` | Read uncommitted → Serializable; dirty reads, phantoms, anomalies |
| `03-mvcc.md` | Multi-Version Concurrency Control: how reads don't block writes |
| `04-locks-and-deadlocks.md` | Row locks, table locks, advisory locks, deadlock detection |

## Learning Goals
- Explain what each ACID property protects against with a concrete example
- Describe the anomalies possible at each isolation level
- Explain how MVCC allows readers and writers not to block each other
- Identify and prevent deadlock patterns in application code
