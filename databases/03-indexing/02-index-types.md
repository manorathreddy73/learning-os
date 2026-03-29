# 02 — Index Types

## Why Multiple Index Types Exist

B-trees are optimal for equality and range queries on orderable data. But not all data is orderable, not all queries are ranges, and not all access patterns are the same. PostgreSQL offers several index types — each a different data structure optimized for a different class of queries.

---

## B-Tree (Default)

Best for: equality, range queries, `ORDER BY`, inequality comparisons on any orderable type.

```sql
CREATE INDEX idx_employees_salary ON employees(salary);  -- B-tree by default

-- B-tree handles all of these:
WHERE salary = 80000
WHERE salary BETWEEN 60000 AND 100000
WHERE salary > 90000
ORDER BY salary DESC
WHERE name LIKE 'Alice%'   -- prefix match only
```

Supported operators: `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `IN`, `LIKE 'prefix%'`

**LIKE gotcha:** B-tree only supports `prefix%` patterns. `%suffix` or `%middle%` require a trigram (pg_trgm) index.

---

## Hash Index

Best for: exact equality lookups only. O(1) lookup vs O(log n) for B-tree.

```sql
CREATE INDEX idx_sessions_token ON sessions USING HASH (session_token);

WHERE session_token = 'abc123xyz'   -- perfect use case

WHERE session_token > 'abc'         -- cannot use hash index (no ordering)
```

**When to use:** High-cardinality columns used exclusively for equality — session tokens, UUIDs, API keys, correlation IDs.

**PostgreSQL note:** Before PostgreSQL 10, hash indexes weren't WAL-logged and required rebuilding after a crash. PostgreSQL 10+ fixed this — they're now production-safe.

---

## GIN — Generalized Inverted Index

Best for: full-text search, JSONB containment, array containment, `hstore`.

```sql
-- Full-text search
CREATE INDEX idx_articles_body ON articles USING GIN (to_tsvector('english', body));
SELECT * FROM articles
WHERE to_tsvector('english', body) @@ to_tsquery('database & performance');

-- JSONB containment
CREATE INDEX idx_orders_metadata ON orders USING GIN (metadata);
SELECT * FROM orders WHERE metadata @> '{"status": "shipped"}';

-- Array contains
CREATE INDEX idx_products_tags ON products USING GIN (tags);
SELECT * FROM products WHERE tags @> ARRAY['electronics', 'portable'];
```

**How it works:** GIN inverts the relationship. Instead of "row → values", it stores "value → list of rows containing that value." For a document containing the words "database" and "performance", GIN creates entries: `database → [row3, row7, row12]`, `performance → [row3, row15]`. A search for "database AND performance" intersects those two lists — much faster than scanning every row.

**Trade-off:** GIN indexes are slow to build and update. PostgreSQL batches updates into a "pending list" and merges them during `VACUUM`. This means very recent inserts may not appear in index-only lookups until `VACUUM` runs (a `RECHECK` step handles this safely).

---

## GiST — Generalized Search Tree

Best for: geometric types, range types, nearest-neighbor queries.

```sql
-- Geometric: find restaurants within 5km
CREATE INDEX idx_restaurants_loc ON restaurants USING GIST (location);
SELECT * FROM restaurants
WHERE location <-> point(40.7128, -74.0060) < 5.0;

-- Range type overlap: bookings that overlap a given period
CREATE INDEX idx_bookings_period ON bookings USING GIST (during);
SELECT * FROM bookings WHERE during && '[2026-03-01, 2026-04-01)';
```

**GiST vs GIN for full-text:**
| | GIN | GiST |
|--|-----|------|
| Query speed | Faster | Slower |
| Build speed | Slower | Faster |
| Update speed | Slower | Faster |
| Exactness | Exact | Lossy (recheck step) |

GiST is lossy — it may return false positives, which PostgreSQL rechecks against the heap. For full-text search, GIN is almost always the better choice unless you're updating the index very frequently.

---

## BRIN — Block Range Index

Best for: very large tables with **naturally ordered** data (timestamps, sequential IDs, log data).

```sql
CREATE INDEX idx_events_created ON events USING BRIN (created_at);
-- Optional: tune granularity (default is 128 pages per range)
CREATE INDEX idx_events_created ON events USING BRIN (created_at)
  WITH (pages_per_range = 64);
```

**How it works:** Instead of indexing every value, BRIN stores only the **min and max** of each range of consecutive pages.

```
Blocks   1–128:  min=2024-01-01, max=2024-01-15
Blocks 129–256:  min=2024-01-15, max=2024-02-01
Blocks 257–384:  min=2024-02-01, max=2024-02-15
...
Query: WHERE created_at = '2026-03-10'
→ Only scan the block range whose min/max covers that date
```

**Size:** Tiny. A BRIN index on a 100GB table might be a few hundred kilobytes.

**Requirement:** The data must be physically ordered (or close to it) on disk. For an append-only events table, new rows always have newer timestamps — BRIN works perfectly. For a table that's been heavily updated, correlation between physical order and timestamp breaks down — BRIN loses its advantage.

---

## Partial Index

Not a different data structure — it's a B-tree (or other type) built on a **filtered subset of rows**.

```sql
-- Only index active orders
CREATE INDEX idx_orders_active ON orders(customer_id, created_at)
WHERE status = 'active';

-- Only index non-null emails
CREATE INDEX idx_users_verified_email ON users(email)
WHERE email IS NOT NULL AND email_verified = true;
```

**Benefits:**
- Smaller index → more fits in memory → faster lookups
- Less write overhead (only matching rows update the index)
- The planner uses it only when the query's WHERE clause is compatible with the index predicate

**Classic use case:** A `status` column where 99% of rows are `'closed'` and 1% are `'active'`. A regular index includes all 100% of rows. A partial index covers only the 1% you actually query.

---

## Expression (Functional) Index

Index the **result of an expression**, not a raw column.

```sql
-- Case-insensitive email lookup
CREATE INDEX idx_users_email_lower ON users(LOWER(email));
SELECT * FROM users WHERE LOWER(email) = 'test@example.com';  -- uses index

-- Date part extraction
CREATE INDEX idx_orders_year ON orders(EXTRACT(YEAR FROM created_at));
SELECT * FROM orders WHERE EXTRACT(YEAR FROM created_at) = 2025;

-- Stored computation
CREATE INDEX idx_full_name ON users((first_name || ' ' || last_name));
SELECT * FROM users WHERE (first_name || ' ' || last_name) = 'Alice Smith';
```

**Rule:** The planner uses an expression index only when your query's WHERE clause uses the **exact same expression**. `LOWER(email) = 'x'` uses the index. `email = 'x'` does not.

---

## Quick Reference

| Type | Best For | Operators | Write Cost |
|------|----------|-----------|------------|
| B-tree | Equality, ranges, ORDER BY | `=`, `<`, `>`, `LIKE 'x%'` | Low |
| Hash | Equality only | `=` | Low |
| GIN | JSONB, arrays, full-text | `@>`, `@@`, `&&` | High |
| GiST | Geometry, ranges, nearest-neighbor | `<->`, `&&`, `@>` | Medium |
| BRIN | Large ordered tables | `=`, `<`, `>` | Very low |
| Partial | Any type, filtered rows | same as base type | Lower than full |
| Expression | Computed values | same as base type | Same as B-tree |

---

## Key Takeaways
- B-tree is the right default for ~90% of use cases
- Hash is faster for equality-only, but cannot handle ranges or sorting
- GIN handles containment (JSONB, arrays, full-text) — expect slow writes
- GiST handles geometry and ranges — faster to build than GIN, slightly lossy
- BRIN is tiny and free for append-only time-ordered data
- Partial indexes shrink the index by excluding irrelevant rows
- Expression indexes let you index the output of a function — query must use the exact same expression

## Things to Revisit
- `pg_stat_user_indexes` — which indexes are being scanned and how often
- SP-GiST — for non-balanced structures (tries, quadtrees) — uncommon but useful for phone numbers, IP ranges

## One-Sentence Summary
PostgreSQL provides seven index types because equality, range, containment, geometry, and text-search queries all have different access patterns that no single data structure handles efficiently.
