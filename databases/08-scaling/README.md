# Unit 08 — Scaling and Architecture

## What This Unit Is
How to scale beyond a single database: partitioning, replication, sharding, and the distributed systems tradeoffs that govern all of these choices.

## Why It Matters
Single-node databases have real limits. Understanding when and how to cross those limits — and what guarantees you lose when you do — is essential for building systems at scale.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-partitioning.md` | Range, list, hash partitioning; partition pruning |
| `02-replication.md` | Primary-replica, logical vs physical, replication lag |
| `03-sharding.md` | Application-side vs middleware sharding, consistent hashing |
| `04-cap-and-distributed.md` | CAP theorem, consistency models, distributed transactions |

## Learning Goals
- Implement table partitioning and explain how it affects queries
- Describe the tradeoffs of sync vs async replication
- Explain consistent hashing and why naive modulo sharding is dangerous
- Describe what CAP theorem actually says (and what it doesn't)
