# 03 — Index Strategy

## Covering Indexes and Index-Only Scans

When a query can be answered entirely from the index — without touching the main table — that's an **index-only scan**. No heap fetch. Significantly faster.

```sql
-- Table: orders(id, customer_id, created_at, status, total_amount, ...)

-- Query: sum orders for a customer
SELECT customer_id, SUM(total_amount)
FROM orders
WHERE customer_id = 42
GROUP BY customer_id;
```

An index on `(customer_id)` alone finds the matching rows — but then fetches each one from the heap to get `total_amount`.

A **covering index** includes all columns the query needs:

```sql
-- INCLUDE puts total_amount in leaf nodes (not in the key)
CREATE INDEX idx_orders_customer_cover
ON orders(customer_id)
INCLUDE (total_amount);
```

Now the planner reads only the index. Zero heap access.

### INCLUDE vs Key Column

```sql
-- Option A: total_amount in the key
CREATE INDEX ON orders(customer_id, total_amount);

-- Option B: total_amount in INCLUDE
CREATE INDEX ON orders(customer_id) INCLUDE (total_amount);
```

`INCLUDE` is preferred when `total_amount` is only in SELECT (not in WHERE/ORDER BY):
- Key columns are duplicated in internal nodes + leaf nodes
- INCLUDE columns only appear in leaf nodes → smaller internal nodes → better cache utilization
- INCLUDE accepts non-orderable types (arrays, JSON) that can't be index keys

---

## Composite Index Column Order

Getting this wrong is one of the most common performance mistakes.

### Rule 1: Equality Before Range

```sql
-- Query: WHERE customer_id = 42 AND created_at > '2025-01-01'

-- Correct:
CREATE INDEX ON orders(customer_id, created_at);

-- Wrong:
CREATE INDEX ON orders(created_at, customer_id);
```

Why the order matters:

```
Index sorted by (customer_id, created_at):
  customer_id=1: 2024-01-01, 2024-06-01, 2025-03-01 ...
  customer_id=42: 2024-01-01, 2024-06-01, 2025-03-01 ...  ← jump here
  customer_id=99: 2024-01-01 ...

→ Seek to customer_id=42, then scan dates > 2025-01-01. Fast.

Index sorted by (created_at, customer_id):
  2024-01-01: customer_id=1, customer_id=42, customer_id=99 ...
  2024-06-01: customer_id=1, customer_id=42, customer_id=99 ...

→ Must scan ALL dates to find customer_id=42 within each date range. Useless.
```

### Rule 2: Match ORDER BY Direction

```sql
-- Query: WHERE customer_id = 42 ORDER BY created_at DESC

-- Perfect alignment — planner uses index for both filter AND sort:
CREATE INDEX ON orders(customer_id, created_at DESC);
```

If index order doesn't match ORDER BY direction, PostgreSQL must sort the output after the index scan — an extra operation.

### Rule 3: Leftmost Prefix Rule

A composite index `(a, b, c)` is usable for:

| Query condition | Uses index? |
|----------------|-------------|
| `WHERE a = 1` | Yes (leftmost prefix) |
| `WHERE a = 1 AND b = 2` | Yes |
| `WHERE a = 1 AND b = 2 AND c = 3` | Yes (full key) |
| `WHERE b = 2` | No (skips leftmost column) |
| `WHERE b = 2 AND c = 3` | No |
| `WHERE a = 1 AND c = 3` | Partial (uses a, skips to c only if b is equality) |

---

## When the Planner Ignores Your Index

### 1. Type mismatch

```sql
CREATE INDEX ON users(age);   -- age is INTEGER

WHERE age = '25'   -- '25' is TEXT → implicit cast breaks index usage
WHERE age = 25     -- works ✅
```

**Especially common** when ORMs pass string parameters for integer columns.

### 2. Function wrapping the indexed column

```sql
CREATE INDEX ON users(email);

WHERE LOWER(email) = 'test@example.com'  -- function applied to column → index unusable
-- Fix: CREATE INDEX ON users(LOWER(email))

WHERE DATE(created_at) = '2025-01-01'   -- index on created_at is unusable
-- Fix: WHERE created_at >= '2025-01-01' AND created_at < '2025-01-02'
```

### 3. Leading wildcard in LIKE

```sql
CREATE INDEX ON products(name);

WHERE name LIKE '%phone'   -- leading wildcard → B-tree can't help
WHERE name LIKE 'iphone%'  -- prefix → B-tree works ✅
```

For substring search, use `pg_trgm` extension + GIN index.

### 4. Low selectivity

If your condition matches 40% of the table, a sequential scan is cheaper. The planner calculates this from statistics. You can check with:

```sql
-- How selective is status='active'?
SELECT status, COUNT(*) * 100.0 / SUM(COUNT(*)) OVER () AS pct
FROM orders GROUP BY status;
```

### 5. Stale statistics

After a large bulk load, run:

```sql
ANALYZE orders;  -- refresh statistics for the planner
```

The autovacuum daemon does this automatically, but not immediately after a huge insert.

---

## Index-Only Scans and the Visibility Map

PostgreSQL can't always do an index-only scan even with a covering index. It needs to check **tuple visibility** (which rows are visible to the current transaction — MVCC).

It uses the **visibility map**: a separate file with one bit per heap page, indicating whether all tuples on that page are visible to all current transactions.

```
Page marked "all-visible":
  → Index-only scan works. No heap fetch needed.

Page not "all-visible" (recently modified):
  → Must fetch the heap page to check visibility.
  → Degrades to a regular index scan.
```

**Implication:** Right after a large bulk insert, pages are "dirty" — index-only scans degrade. After `VACUUM` runs, pages get marked all-visible and index-only scans become effective.

---

## Reading EXPLAIN Output

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, SUM(total_amount)
FROM orders WHERE customer_id = 42
GROUP BY customer_id;
```

Key node types:

| Node | Meaning |
|------|---------|
| `Seq Scan` | Full table scan — no index |
| `Index Scan` | Used index, fetched rows from heap |
| `Index Only Scan` | Used index, no heap access |
| `Bitmap Index Scan` | Built bitmap of matching pages |
| `Bitmap Heap Scan` | Heap access from bitmap (batched random I/O) |

**Bitmap scans** are the middle ground: too many rows for a clean index scan, but better than a full seq scan. PostgreSQL builds a bitmap of matching pages, then reads those pages in sequential order to minimize random I/O.

---

## Single-Column vs Composite Index

```sql
-- Option A: composite
CREATE INDEX ON orders(customer_id, status);

-- Option B: two separate
CREATE INDEX ON orders(customer_id);
CREATE INDEX ON orders(status);
```

**Composite wins** when both columns always appear together in queries.

**Separate indexes win** when each column is also queried independently. PostgreSQL can combine two indexes via **BitmapAnd**:

```
Bitmap Index Scan on idx_customer  → set of pages where customer_id=42
Bitmap Index Scan on idx_status    → set of pages where status='active'
BitmapAnd                          → intersection
Bitmap Heap Scan                   → read those pages
```

This is slower than a composite index scan but can still vastly outperform a seq scan.

---

## Unused Index Detection

```sql
-- Find indexes with zero scans since last stats reset
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan,
  pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

An index with 0 scans is wasting disk space and slowing down every write. Drop it unless it exists for a constraint (UNIQUE, PRIMARY KEY, FOREIGN KEY).

---

## Key Takeaways
- Covering indexes (INCLUDE) eliminate heap fetches — huge for read-heavy queries
- Composite index column order: equality before range, match ORDER BY direction, leftmost prefix rule
- The planner rejects indexes on type mismatches, function-wrapped columns, leading wildcards, and low selectivity
- Index-only scans require the visibility map to be current — `VACUUM` makes them effective
- `EXPLAIN (ANALYZE, BUFFERS)` shows exactly whether and how your index is used
- Unused indexes hurt writes — detect and drop them with `pg_stat_user_indexes`

## Things to Revisit
- `SET enable_seqscan = off` — force index usage in dev to test your index design
- `work_mem` — affects sort operations that can replace index scans for ORDER BY
- Concurrent index creation: `CREATE INDEX CONCURRENTLY` — builds without locking the table

## One-Sentence Summary
Index strategy is about understanding column order, covering SELECT columns, recognizing why the planner rejects indexes, and measuring with EXPLAIN — not guessing.
