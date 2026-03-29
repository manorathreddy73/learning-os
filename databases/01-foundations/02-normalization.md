# 02 — Normalization

## What It Is and Why It Exists

Normalization is a process of organizing a schema to **reduce redundancy** and **prevent update anomalies**.

The insight: if the same fact is stored in multiple places, those copies can fall out of sync. Normalization restructures schemas so each fact is stored exactly once.

There are three primary failure modes normalization eliminates:

| Anomaly | What Goes Wrong |
|---------|----------------|
| **Update anomaly** | Changing one fact requires updating multiple rows; miss one → inconsistency |
| **Insert anomaly** | Can't insert data without inserting unrelated data first |
| **Delete anomaly** | Deleting one thing accidentally deletes other unrelated facts |

---

## First Normal Form (1NF)

**Rule:** Every column must hold a single, atomic value. No repeating groups, no arrays, no comma-separated lists.

### Violation Example
```
orders
+----------+----------------------------+
| order_id | items                      |
+----------+----------------------------+
| 1        | 'widget,gadget,doohickey'  |
| 2        | 'widget'                   |
+----------+----------------------------+
```
Problems:
- You can't query "find all orders containing widget" without string parsing
- You can't count items without parsing
- There's no way to associate a price with each item

### Fixed
```
order_items
+----------+-----------+----------+
| order_id | item_name | quantity |
+----------+-----------+----------+
| 1        | widget    | 1        |
| 1        | gadget    | 1        |
| 1        | doohickey | 1        |
| 2        | widget    | 1        |
+----------+-----------+----------+
```

**Modern note:** PostgreSQL arrays and JSON columns technically violate 1NF. They're useful in specific cases but require you to consciously accept the tradeoff.

---

## Second Normal Form (2NF)

**Rule:** Must be in 1NF, and every non-key attribute must depend on the **whole** primary key — not just part of it.

This only applies when the primary key is **composite** (multiple columns).

### Violation Example
```
order_items (composite PK: order_id + product_id)
+----------+------------+--------------+-------------------+
| order_id | product_id | quantity     | product_name      |
+----------+------------+--------------+-------------------+
| 1        | 42         | 3            | 'Widget Pro'      |
| 2        | 42         | 1            | 'Widget Pro'      |
| 3        | 99         | 2            | 'Gadget Plus'     |
+----------+------------+--------------+-------------------+
```

`product_name` depends only on `product_id`, not on the full `(order_id, product_id)` key.
This is a **partial dependency**.

Update anomaly: rename 'Widget Pro' → update every row that references product 42.

### Fixed
```
order_items: (order_id, product_id, quantity)
products:    (product_id, product_name)
```

---

## Third Normal Form (3NF)

**Rule:** Must be in 2NF, and no non-key attribute may depend on another non-key attribute (no transitive dependencies).

### Violation Example
```
employees
+----+----------+-----------+---------------+
| id | name     | dept_id   | dept_name     |
+----+----------+-----------+---------------+
| 1  | Alice    | 10        | Engineering   |
| 2  | Bob      | 10        | Engineering   |
| 3  | Carol    | 20        | Marketing     |
+----+----------+-----------+---------------+
```

`dept_name` depends on `dept_id`, which depends on `id`.
That's a **transitive dependency**: `id → dept_id → dept_name`.

Update anomaly: rename 'Engineering' to 'Platform Engineering' → update every employee row.

### Fixed
```
employees:   (id, name, dept_id)
departments: (dept_id, dept_name)
```

---

## Boyce-Codd Normal Form (BCNF)

**Rule:** For every non-trivial functional dependency `X → Y`, X must be a superkey.

BCNF is a stricter version of 3NF. It catches edge cases 3NF misses when there are multiple overlapping candidate keys.

### When 3NF Passes but BCNF Fails

```
course_teacher
+--------+----------+----------+
| course | teacher  | room     |
+--------+----------+----------+
Each teacher teaches only one course.
Each course can be taught by multiple teachers in different rooms.
Candidate keys: (course, teacher) and (teacher, room)
```

Functional dependencies:
- `teacher → course` (each teacher teaches only one course)
- `(course, room) → teacher` (a room+course combo pins a specific teacher)

`teacher → course` violates BCNF because `teacher` is not a superkey.

BCNF decomposition often forces lossy splits — this is a known tradeoff. In practice, BCNF is rarely enforced mechanically; 3NF is the common target.

---

## When NOT to Normalize

Normalization is a default, not a law. Denormalization is a deliberate choice for performance:

| Situation | Reason to Denormalize |
|-----------|-----------------------|
| Read-heavy reporting tables | Fewer joins = faster queries |
| Data warehouses | Star/snowflake schemas intentionally store redundancy |
| Hot lookup paths | Embedding a foreign value avoids a join on every read |
| Caching materialized views | Precomputed aggregates are stored redundantly by design |

**Rule of thumb:** Normalize first, then denormalize where you have measured evidence of a problem.

---

## Dependency Cheat Sheet

| Violation Type | Normal Form Broken | Description |
|----------------|--------------------|-------------|
| Multi-valued column | 1NF | Column stores a list or set |
| Partial dependency | 2NF | Non-key depends on part of composite PK |
| Transitive dependency | 3NF | Non-key depends on another non-key |
| Non-superkey determines attribute | BCNF | Applies with multiple candidate keys |

---

## Key Takeaways
- Normalization eliminates update/insert/delete anomalies by storing each fact once
- 1NF: atomic values. 2NF: full key dependency. 3NF: no transitive dependencies. BCNF: every determinant is a superkey.
- In practice, normalize to 3NF by default; consciously denormalize when you have performance evidence

## Things to Revisit
- 4NF (multi-valued dependencies) and 5NF (join dependencies) — relevant in complex schemas
- Denormalization patterns used in data warehouses: star schema, snowflake schema

## One-Sentence Summary
Normalization is the discipline of storing each fact exactly once, eliminating the update anomalies that emerge when the same data lives in multiple places.
