# 04 — When Indexes Hurt

## The Myth: More Indexes = Better Performance

A common mistake is to index every column that appears in a WHERE clause. Indexes are not free — they trade write performance and storage for read performance. At scale, over-indexing is a real problem that causes measurable slowdowns.

---

## Write Overhead: The Hidden Cost

Every index on a table adds work to every `INSERT`, `UPDATE`, and `DELETE`:

```sql
-- Table with 8 indexes
INSERT INTO orders (customer_id, status, created_at, total_amount, ...)
VALUES (...);

-- What actually happens:
-- 1. Write the row to the heap (data pages)
-- 2. Update index on customer_id
-- 3. Update index on status
-- 4. Update index on created_at
-- 5. Update index on (customer_id, created_at) composite
-- 6. Update index on total_amount
-- 7. Update index on status WHERE status != 'closed' (partial index)
-- 8. Update index on LOWER(email) (expression index)
-- 9. Update GIN index on metadata JSONB
```

For a write-heavy table (an events log, an audit trail, a payment transactions table), having 8+ indexes can make inserts 3–5x slower than a table with 2–3 essential indexes.

**Rule of thumb:** Every index adds roughly the cost of one additional small write operation per DML statement. Profile write latency before adding indexes to high-write tables.

---

## Index Bloat

Indexes accumulate dead tuples just like tables do. When a row is updated or deleted, the old index entries aren't immediately removed — they become **dead entries** that waste space.

```sql
-- Check index bloat
SELECT
  indexrelname,
  pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
  idx_tup_read,
  idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### What causes bloat

1. `UPDATE` creates a new row version — both old and new index entries exist until `VACUUM` removes the old one
2. `DELETE` marks the row dead — the index entry remains until `VACUUM`
3. If autovacuum can't keep up (high churn tables), bloat accumulates

### Bloat consequences

- Index occupies more pages → less fits in `shared_buffers` (the memory cache)
- More I/Os needed per lookup, even for the same number of live rows
- Index becomes less effective until rebuilt

### Fix

```sql
-- Reclaim space (requires lock for brief moments):
VACUUM (ANALYZE) orders;

-- Full rebuild — reclaims all space, acquires lock:
REINDEX INDEX idx_orders_customer;

-- Rebuild without locking table (PostgreSQL 12+):
REINDEX INDEX CONCURRENTLY idx_orders_customer;
```

---

## Write Amplification on Hot Tables

Some tables are written to so frequently that even well-chosen indexes become bottlenecks:

- **Events / audit log tables**: Append-only — only need one or two indexes
- **Session tables**: High insert rate — prefer a hash index on session_token over B-tree
- **Queue tables**: Frequently polled and deleted — index bloat can be severe

**Pattern:** For append-only tables, BRIN indexes over large timestamp ranges have near-zero write cost. For queue-style tables, consider whether an index is needed at all — sometimes a partial index on `status = 'pending'` with minimal rows is enough.

---

## The Sequential Scan Threshold

Indexes are skipped by the planner when the condition is not selective enough:

```sql
-- Table with 1 million orders. status distribution:
-- 'closed':  950,000 rows  (95%)
-- 'active':   40,000 rows   (4%)
-- 'pending':  10,000 rows   (1%)

CREATE INDEX ON orders(status);

WHERE status = 'pending'   -- 1% of rows → planner uses index ✅
WHERE status = 'active'    -- 4% of rows → planner may use index
WHERE status = 'closed'    -- 95% of rows → planner uses seq scan 🚫
```

An index on `status` wastes writes for 95% of your data to support a case the planner won't use anyway.

**Fix:** Use a partial index:

```sql
-- Index only the rows actually queried via index
CREATE INDEX ON orders(status, created_at)
WHERE status IN ('active', 'pending');
```

---

## Over-Indexing Symptoms

Signs you have too many indexes:

1. **Write latency increasing over time** without a corresponding increase in data volume
2. **`pg_stat_user_indexes` shows many indexes with `idx_scan = 0`** after weeks of operation
3. **Index total size approaches or exceeds table size** — healthy ratio is usually 10–30% of table size
4. **Autovacuum constantly running** on a write-heavy table — index bloat overwhelming it

```sql
-- Total index size vs table size
SELECT
  relname AS table,
  pg_size_pretty(pg_total_relation_size(oid)) AS total_size,
  pg_size_pretty(pg_relation_size(oid)) AS table_size,
  pg_size_pretty(pg_indexes_size(oid)) AS index_size,
  ROUND(100 * pg_indexes_size(oid)::numeric / pg_total_relation_size(oid), 1) AS index_pct
FROM pg_class
WHERE relkind = 'r'
  AND pg_total_relation_size(oid) > 1024 * 1024  -- tables > 1MB
ORDER BY pg_total_relation_size(oid) DESC;
```

---

## Duplicate and Redundant Indexes

Easy to accumulate, especially after many migrations:

```sql
-- Redundant: the second covers all cases of the first
CREATE INDEX idx_a ON orders(customer_id);
CREATE INDEX idx_b ON orders(customer_id, created_at);
-- idx_a is redundant for any query also filtering by created_at.
-- But idx_a is still useful for queries on customer_id alone — may be justified.

-- Actually redundant (exact duplicate, just different names):
CREATE INDEX idx_c ON orders(customer_id, status);
CREATE INDEX idx_d ON orders(customer_id, status);  -- exact duplicate — drop this
```

```sql
-- Find duplicate indexes (same columns in same order on same table)
SELECT
  indrelid::regclass AS table,
  array_agg(indexrelid::regclass) AS indexes,
  array_agg(indexdef) AS definitions
FROM pg_index
JOIN pg_indexes ON indexrelid = (schemaname || '.' || indexname)::regclass
GROUP BY indrelid, indkey
HAVING COUNT(*) > 1;
```

---

## Indexes That Survive But Shouldn't

### Constraint indexes
`PRIMARY KEY` and `UNIQUE` constraints automatically create indexes. You can't drop these without dropping the constraint. They're necessary — don't confuse them with application indexes.

### Foreign key indexes
Foreign keys don't automatically create indexes in PostgreSQL (unlike MySQL). If you frequently join on a foreign key or cascade deletes, you want an index. But if the table is small and always loaded in full, you don't.

### Indexes on low-cardinality columns
A boolean column has two values. An index on it is almost never used — the planner knows a `WHERE is_deleted = false` condition matches 90% of rows and won't touch your index.

---

## The Discipline: Index Audit Process

1. Check `pg_stat_user_indexes` after the system has run for at least 2 weeks under real load
2. List all indexes with `idx_scan = 0` — these are candidates for removal
3. Verify they're not constraint indexes (UNIQUE, PK, FK)
4. Drop in staging first, monitor for query regression, then drop in production
5. Repeat quarterly on high-write tables

```sql
-- Unused indexes (excluding constraint indexes)
SELECT
  ui.schemaname,
  ui.tablename,
  ui.indexname,
  ui.idx_scan,
  pg_size_pretty(pg_relation_size(ui.indexrelid)) AS wasted_size
FROM pg_stat_user_indexes ui
JOIN pg_index i ON ui.indexrelid = i.indexrelid
WHERE ui.idx_scan = 0
  AND NOT i.indisprimary        -- exclude primary keys
  AND NOT i.indisunique         -- exclude unique constraints
ORDER BY pg_relation_size(ui.indexrelid) DESC;
```

---

## Key Takeaways
- Every index adds write overhead to every INSERT/UPDATE/DELETE on that table
- Index bloat from dead tuples wastes memory and slows reads — VACUUM or REINDEX to fix
- The planner ignores low-selectivity indexes anyway — a partial index is more efficient
- Over-indexing is diagnosable: check index:table size ratio and `idx_scan = 0` indexes
- Redundant and duplicate indexes accumulate silently — audit regularly
- A good index strategy means choosing the minimum set of indexes that covers the actual query patterns

## Things to Revisit
- `pg_stat_bgwriter` — vacuum/checkpoint activity; high numbers indicate bloat pressure
- HOT updates: if an update only changes non-indexed columns, PostgreSQL avoids index maintenance entirely

## One-Sentence Summary
Indexes are a write-read tradeoff — every index you add slows writes, bloats over time, and may never be used, so the discipline of removing bad indexes matters as much as adding good ones.
