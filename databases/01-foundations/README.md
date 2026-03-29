# Unit 01 — Foundations

## What This Unit Is
A precise re-examination of concepts you already know loosely. The goal is to sharpen vague intuitions into solid mental models that will carry you through every advanced unit.

## Why It Matters
Advanced topics like indexing, MVCC, and query planning only make sense if you understand *why* the relational model was designed the way it was. Gaps here become load-bearing bugs later.

## Files in This Unit

| File | Topic |
|------|-------|
| `01-relational-model.md` | What "relational" actually means; sets, tuples, keys |
| `02-normalization.md` | 1NF through BCNF explained precisely, with failure examples |
| `03-sql-mental-model.md` | How SQL evaluates queries (logical order of operations) |

## Learning Goals
By the end of this unit you should be able to:
- Explain the relational model without using the word "table"
- Identify 1NF/2NF/3NF/BCNF violations by inspection
- Trace the logical evaluation order of any SQL query
- Explain why `WHERE` runs before `HAVING` and why that matters
