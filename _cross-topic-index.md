# Cross-Topic Index

> Concepts that span multiple topics. Use this when something you learn in one area connects to another.

---

## Async / Event-Driven Thinking

The same mental model appears in three different forms across the topics here:

| Topic | Concept | Analogy |
|-------|---------|---------|
| JavaScript | `addEventListener` + callback | "Tell me when something happens, then run this" |
| JavaScript | Promises / async-await | "I'll give you a ticket; call me when it's ready" |
| Kafka | Producer → Consumer | "Post a message; whoever is subscribed will react" |
| Kafka | Consumer groups | "Multiple workers share the load of the same event stream" |

**Connection:** JavaScript events and Kafka messages both represent the same idea — decoupled, reactive programming. Code that reacts to events rather than polling for state.

→ See: `javascript/04-async-javascript.md`, `kafka-and-queuing/01-queuing-fundamentals.md`, `kafka-and-queuing/06-kafka-consumer-groups.md`

---

## Exactly-Once Guarantees

The hardest problem in distributed systems: how do you guarantee something happens exactly once?

| Topic | Problem | Solution |
|-------|---------|---------|
| JavaScript | Async fetch fired twice (double-click, race condition) | Debouncing, request deduplication |
| Databases | Transaction executed twice on retry | Idempotent operations, unique constraints |
| Kafka | Message delivered more than once (at-least-once) | Exactly-once semantics, idempotent producers, transactional API |

**Connection:** This tradeoff is fundamental across all three areas. The right answer always involves either idempotency (making the operation safe to repeat) or coordination (ensuring it only runs once).

→ See: `databases/05-transactions/` (coming), `kafka-and-queuing/09-reliability-and-delivery-semantics.md`

---

## Ordering Guarantees

| Topic | What's ordered | What breaks order |
|-------|---------------|-------------------|
| SQL | Rows in a result set | No `ORDER BY` → undefined order |
| SQL | Window function rows | Missing `ORDER BY` in `OVER()` → undefined |
| Kafka | Messages within a partition | Messages across partitions have NO ordering guarantee |

**Connection:** Both SQL and Kafka give you ordering within a defined scope (a query result with ORDER BY; a single Kafka partition) but make no guarantees across that scope (different queries, different partitions).

→ See: `databases/01-foundations/01-relational-model.md`, `kafka-and-queuing/04-kafka-topics-partitions-offsets.md`

---

## Tradeoffs: Read Performance vs Write Performance

| Topic | Read optimization | Write cost |
|-------|------------------|-----------|
| Databases | Add more indexes | Every index slows INSERT/UPDATE/DELETE |
| Databases | Denormalize (redundant data) | Updates must touch multiple places |
| Kafka | More partitions → more parallelism | More partitions → more broker coordination overhead |

**Connection:** Optimizing for reads always costs writes. This tradeoff is architectural, not incidental — it's a first principle across storage systems.

→ See: `databases/03-indexing/04-when-indexes-hurt.md`, `kafka-and-queuing/04-kafka-topics-partitions-offsets.md`

---

## CQRS / Event Sourcing

A pattern that uses all three topics together:

```
User Action (JavaScript)
    │
    ▼
Write to Kafka topic (event log)
    │
    ▼
Consumer reads from Kafka → writes to Database
    │
    ▼
Query Database for read (SQL)
```

This is CQRS: Commands (writes) go through Kafka; Queries (reads) go through the database. The event log in Kafka is the source of truth; the database is a read-optimized projection.

→ See: `kafka-and-queuing/11-advanced-patterns-and-ecosystem.md`, `databases/05-transactions/` (coming)

---

## Debugging Mindset Across Topics

| Topic | What to check first |
|-------|---------------------|
| JavaScript async bug | Is the Promise settling? Is there an unhandled rejection? |
| SQL wrong results | Is it a NULL comparison? Is it a WHERE vs HAVING issue? |
| SQL slow query | Run `EXPLAIN (ANALYZE, BUFFERS)` — what's the scan type? |
| Kafka consumer lag | Is the consumer group rebalancing? Is the offset committed correctly? |

---

*Last updated: 2026-03-29*
