# Unit 07 — Database Design Patterns

## What This Unit Is
Advanced schema design: when to break normalization rules, common patterns for complex domains, and anti-patterns to avoid.

## Why It Matters
A good schema makes queries natural, fast, and maintainable. A bad schema forces every query to work around it, makes indexing awkward, and breeds subtle bugs.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-design-patterns.md` | EAV, polymorphic associations, soft deletes, temporal tables |
| `02-antipatterns.md` | The most common schema mistakes and how to fix them |
| `03-schema-for-scale.md` | Denormalization patterns, materialized aggregates, event sourcing |

## Learning Goals
- Recognize EAV and explain its tradeoffs
- Implement soft deletes without breaking queries
- Design a temporal table (bi-temporal or append-only) for audit history
- Know which common anti-patterns you're already using (and why)
