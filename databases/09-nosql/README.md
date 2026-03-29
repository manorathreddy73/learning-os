# Unit 09 — NoSQL and Modern Databases

## What This Unit Is
The landscape beyond relational databases: document stores, key-value stores, columnar databases, graph databases, and time-series databases — and the architectural reasons they exist.

## Why It Matters
NoSQL databases exist not because SQL is bad, but because different data shapes and access patterns favor different storage models. Knowing which model fits which problem prevents both the "use a relational DB for everything" trap and the "use NoSQL because it's modern" trap.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-document-stores.md` | MongoDB, Firestore — flexible schemas, embedding vs referencing |
| `02-key-value-and-columnar.md` | Redis, DynamoDB; Apache Cassandra, BigQuery column layout |
| `03-graph-databases.md` | Neo4j, graph traversal, when graph beats relational |
| `04-choosing-a-database.md` | Decision framework: access patterns drive data model choice |

## Learning Goals
- Explain why document stores denormalize by default
- Describe how a columnar store achieves compression and fast aggregations
- Identify workloads that naturally fit graph traversal
- Use access patterns (not data shape) as the primary selection criterion
