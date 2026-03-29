# Unit 03 — Indexing

## What This Unit Is
How indexes actually work internally, what types exist, when they help, and when they hurt. Most query performance problems are index problems.

## Why It Matters
An index can turn a sequential scan of millions of rows into a sub-millisecond lookup. A missing index silently kills performance at scale. A wrong index wastes writes and memory.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-btree-internals.md` | How B-tree indexes work: structure, splits, traversal |
| `02-index-types.md` | Hash, GIN, GiST, BRIN, partial, expression indexes |
| `03-index-strategy.md` | Covering indexes, composite index order, index-only scans |
| `04-when-indexes-hurt.md` | Write overhead, bloat, unused indexes, over-indexing |

## Learning Goals
- Explain how a B-tree index finds a value without scanning the table
- Choose the right column order for a composite index
- Recognize when the query planner will skip your index and why
- Identify indexes that are hurting write performance
