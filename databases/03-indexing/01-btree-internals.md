# 01 — B-Tree Internals

## What a B-Tree Actually Is

An index is a separate data structure the database maintains alongside your table. Its sole job: answer "where on disk is the row with this value?" without reading the entire table.

A **B-tree** (Balanced Tree) is the default index structure in PostgreSQL, MySQL, SQLite, SQL Server — nearly every relational database. "Balanced" means every leaf node is at the same depth, so every lookup takes the same number of steps regardless of which value you're searching for.

---

## The Structure

```
                     ┌─────────────────┐
                     │   ROOT NODE     │
                     │   [50 | 100]    │
                     └──────┬──────────┘
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
       ┌────────────┐ ┌────────────┐ ┌────────────┐
       │  INTERNAL  │ │  INTERNAL  │ │  INTERNAL  │
       │ [20 | 35]  │ │ [65 | 80]  │ │ [110| 130] │
       └──┬──────┬──┘ └──┬──────┬──┘ └──┬──────┬──┘
          │      │        │      │        │      │
         ...    ...      ...    ...      ...    ...
                           ▼             ▼
                   ┌─────────────┐ ┌─────────────┐
                   │  LEAF NODE  │ │  LEAF NODE  │
                   │ 65→(pg12,3) │ │ 80→(pg7, 2) │
                   │ 70→(pg4, 1) │ │ 90→(pg9, 5) │
                   │ 75→(pg3, 8) │→│ 95→(pg1, 2) │→ ...
                   └─────────────┘ └─────────────┘
```

Three levels:
- **Root node**: single entry point; almost always in memory
- **Internal nodes**: routing nodes — store key values and child pointers
- **Leaf nodes**: actual index data — key values paired with row pointers (`ctid` in PostgreSQL: page number + row offset within that page)

Leaf nodes are **doubly linked** → range scans are fast (no need to traverse back up the tree).

---

## How a Point Lookup Works

Query: `SELECT * FROM employees WHERE id = 75`

1. Read root node → 75 is between 50 and 100 → go to middle child
2. Read internal node → 75 is between 65 and 80 → go to first leaf in that subtree
3. Read leaf node → find entry `75 → (page 3, row 8)`
4. **Heap fetch**: jump directly to page 3, row 8 in the main table (the heap)

Total: 3–4 I/Os regardless of table size. A full table scan of 10 million rows requires millions of I/Os.

---

## How a Range Scan Works

Query: `SELECT * FROM employees WHERE salary BETWEEN 65000 AND 90000`

1. Traverse the tree to the leaf containing `65000`
2. Follow the linked list across leaves until a value exceeding `90000` is found
3. Heap-fetch each row pointer collected along the way

This is why B-trees are efficient for range queries and `ORDER BY` — the values are already sorted in the leaf level.

---

## Tree Height and Why It Stays Small

A B-tree with branching factor ~400 (typical for a 4-byte integer key on an 8KB page):

| Height | Approximate rows indexed |
|--------|--------------------------|
| 1 (root only) | ~400 |
| 2 | ~160,000 |
| 3 | ~64,000,000 |
| 4 | ~25,600,000,000 |

**Most production tables use height 3–4.** This is why index lookups cost 3–5 I/Os even on hundred-million-row tables.

---

## What the Index Actually Stores

For each row in your table, the index stores:
- The indexed column value(s) — the **key**
- The physical row address — `ctid` in PostgreSQL (heap page + row offset)

It does **not** store the full row. The key points you to the heap, where the full row lives.

---

## Inserts, Updates, and Page Splits

Every write to the table also updates every index on that table:

1. Traverse to the correct leaf node
2. Insert the new key+pointer in sorted order
3. If the leaf is full → **page split**: create a new leaf, redistribute keys, push the median key up to the parent
4. If the parent overflows → propagate the split upward (rarely reaches the root)

**Implication:** A table with 8 indexes pays 8× the index-maintenance cost on every insert/update. More indexes = slower writes.

---

## Why the Planner Sometimes Ignores Your Index

The planner won't always use an index even when one exists. Sequential I/O is faster than random I/O — even on SSDs. If your query matches a large fraction of the table, reading pages sequentially is cheaper than:
1. Traversing the B-tree
2. Doing scattered random heap fetches for each row pointer

Rough threshold: below ~5–10% of rows → index scan likely chosen; above ~15–20% → sequential scan likely. The planner uses table statistics (`pg_statistic`) to estimate how many rows match, then compares costs.

---

## Common Misconceptions

**"Adding an index always makes queries faster"**
False. For queries returning many rows, random heap fetches are slower than a sequential scan. The planner will choose correctly — but a useless index still hurts writes.

**"The index stores a copy of all column data"**
Only the indexed key and the row pointer. The full row lives in the heap.

**"B-tree and B+tree are the same"**
PostgreSQL uses a **B+tree** variant where all data lives in leaf nodes. Internal nodes store only routing keys. This matters because linked leaf nodes make range scans efficient without re-traversing the tree.

---

## Key Takeaways
- B-tree is balanced: every lookup costs the same depth (3–5 levels for most tables)
- Leaf nodes store key + row pointer and are linked for range scans
- Tree height grows logarithmically — stays small even for billions of rows
- Every insert/update pays maintenance cost on every index — more indexes = slower writes
- The planner chooses index vs sequential scan based on estimated row selectivity

## Things to Revisit
- `EXPLAIN (ANALYZE, BUFFERS)` — see actual buffer hits per node; shows whether your index is used
- Index bloat: dead tuples leave gaps in leaf pages; `VACUUM` reclaims them; `REINDEX` rebuilds from scratch

## One-Sentence Summary
A B-tree index is a sorted, balanced tree where linked leaf nodes hold column values mapped to physical row addresses — enabling 3–5 I/O lookups instead of full-table sequential scans.
