# 01 — The Relational Model

## The Actual Definition

Most people think "relational" means "tables that relate to each other via foreign keys." That's a consequence, not the definition.

**The relational model** (E.F. Codd, 1970) is a mathematical framework for representing data as **relations** — where a relation is a set of tuples, each sharing the same attributes.

Key words: **set**, **tuple**, **attribute**. Not row, column, table. The terminology matters because the math it implies drives every design decision.

---

## Sets, Tuples, and Relations

### Set
- A collection with **no duplicates** and **no inherent order**
- This is why SQL results have no guaranteed order without `ORDER BY`
- This is why primary keys must be unique — a relation is a set

### Tuple
- An ordered list of typed values, one per attribute
- In a relation, every tuple has the same number and type of attributes
- Equivalent to a "row" in a table

### Attribute
- A named, typed column — `(employee_id: INT, name: VARCHAR, salary: DECIMAL)`
- The **domain** of an attribute is the set of valid values it can hold

### Relation
- A set of tuples that share the same attribute schema
- Has a **heading** (the schema: attribute names + types)
- Has a **body** (the set of tuples currently in the relation)

```
Relation: employees
Heading: (id: INT, name: VARCHAR, dept_id: INT)
Body:
  (1, 'Alice', 10)
  (2, 'Bob',   10)
  (3, 'Carol', 20)
```

---

## Keys

### Superkey
Any set of attributes that uniquely identifies every tuple in the relation.
`{id}`, `{id, name}`, `{id, name, dept_id}` are all superkeys if `id` is unique.

### Candidate Key
A **minimal** superkey — no attribute can be removed without losing uniqueness.
`{id}` is a candidate key. `{id, name}` is not (minimal) because `{id}` alone is sufficient.

A relation can have **multiple candidate keys**.

### Primary Key
The candidate key you designate as the "official" identifier. Convention, not theory.
The relational model doesn't privilege one candidate key over another — SQL does.

### Foreign Key
An attribute (or set) in one relation whose values must match the primary key of another relation.
This enforces **referential integrity** — the database prevents orphan records.

```sql
-- dept_id in employees must exist in departments.id
ALTER TABLE employees
  ADD CONSTRAINT fk_dept FOREIGN KEY (dept_id) REFERENCES departments(id);
```

---

## NULL: The Relational Model's Awkward Stepchild

Codd actually introduced NULL, but it's controversial. NULL doesn't mean zero, empty string, or unknown in a consistent way — it means **the absence of a value**.

This breaks three-valued logic:
```
TRUE  AND NULL = NULL  (not FALSE)
FALSE AND NULL = FALSE
NULL  = NULL   = NULL  (not TRUE — use IS NULL instead)
```

**Practical consequence:** Aggregations, JOINs, and comparisons all treat NULL differently. Never assume `column != 'x'` catches NULLs — it doesn't.

```sql
-- This returns rows where dept_id IS NULL too? No. It doesn't.
SELECT * FROM employees WHERE dept_id != 10;

-- To include NULLs:
SELECT * FROM employees WHERE dept_id != 10 OR dept_id IS NULL;
```

---

## Why This Matters for Engineering

| Concept | Engineering Consequence |
|---------|------------------------|
| Relations are sets | No guaranteed row order without ORDER BY |
| Tuples share a schema | Schema changes affect all rows (migrations are heavy) |
| Foreign keys | Cascading deletes/updates; constraint violations on insert |
| NULL semantics | Silent bugs in WHERE clauses and aggregations |
| Candidate keys | You can have multiple unique indexes with different purposes |

---

## Common Misconceptions

**"Relational means tables relate to each other"**
Close, but the model is about mathematical relations (sets of tuples), not about inter-table relationships.

**"Primary keys are special in the relational model"**
They're special in SQL, not in the relational model. The model only requires candidate keys.

**"NULL means empty"**
NULL means absent. `''` (empty string) and `0` are real values. NULL is not.

---

## Key Takeaways
- The relational model is a mathematical framework: data = sets of typed tuples
- Keys come in a hierarchy: superkey → candidate key → primary key
- NULL breaks two-valued logic — always handle it explicitly
- SQL is an imperfect implementation of relational algebra

## Things to Revisit
- Relational algebra operators (project, select, join, union) — these map directly to SQL
- Codd's 12 rules — most databases violate several; knowing which tells you the limits

## One-Sentence Summary
The relational model treats all data as sets of typed tuples, and understanding that foundation explains why SQL behaves the way it does — including the parts that surprise you.
