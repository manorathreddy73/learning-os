# Advanced Patterns and Ecosystem

> Event sourcing, CQRS, when to use Kafka vs other systems, and where to go next.

---

## Overview

Kafka fits into larger **architectural patterns** (event sourcing, CQRS) and sits in an **ecosystem** of queues and streams. This file ties concepts together and helps you choose the right tool and pattern.

---

## Core Explanation

### Event Sourcing

- **Idea**: Store the sequence of **events** (what happened) instead of only current state. Current state is derived by replaying or reducing events.
- **Kafka's role**: The event log *is* the source of truth. Topics hold events; services can replay to rebuild state or project new views. Retention and compaction (for "current state" topics) support this.

### CQRS (Command Query Responsibility Segregation)

- **Idea**: Separate **writes** (commands, event publishing) from **reads** (queries, read models). Read models are updated by consuming events (e.g. from Kafka).
- **Kafka's role**: Events flow from write side to read-side consumers that maintain denormalized views (e.g. in a DB or search index). Multiple read models can subscribe to the same stream.

### Saga (Distributed Transactions)

- **Idea**: Instead of a single distributed transaction, use a sequence of local steps and **compensating actions** if something fails. Each step can publish events; other services react.
- **Kafka's role**: Events can signal "order placed," "payment done," "inventory reserved." Failures trigger compensating events (e.g. "cancel payment," "release inventory"). Kafka delivers events; your services implement the saga logic.

### When to Use Kafka vs Others

| Need | Often a good fit |
|------|-------------------|
| High-throughput event stream, replay, many consumers | Kafka |
| Task queue, complex routing, request/reply | RabbitMQ |
| Simple decoupling in AWS | SQS |
| Very simple in-memory queue | Redis list/stream |
| Exactly-once ordered processing per key at scale | Kafka with care (partitions, idempotence, transactions) |

**Kafka strengths**: Replay, retention, many consumer groups, high throughput, ecosystem (Connect, Streams). **Kafka trade-offs**: Operational complexity, partition count and key design matter, not ideal for "one task, one worker" RPC-style patterns.

---

## Examples

### Example 1: Event Sourcing with Kafka

**Scenario**: "Orders" service stores every state change (Created, Paid, Shipped) in topic `order-events`. To get "current order status," you either read the compacted "order-current" topic (latest per order_id) or replay `order-events` for that order and reduce. New features can be built by consuming the same events.

### Example 2: CQRS Read Model

**Scenario**: Write side publishes to `order-events`. A consumer builds a "orders by customer" read model in a DB or search index. Another consumer builds "orders by product." Both subscribe to the same topic; Kafka delivers to both groups independently.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Event sourcing requires Kafka | Event sourcing is a pattern; Kafka is one way to store and distribute the event log |
| CQRS means two databases only | CQRS means separate write path and read path; read side can be multiple stores (DB, search, cache) fed by events |
| Kafka replaces all other queues | Kafka is best for event streaming and replay; other systems excel at task queues, routing, RPC |

---

## Practice Questions

1. How does Kafka support event sourcing?
2. In CQRS, what role does Kafka play between write and read side?
3. When might you choose RabbitMQ over Kafka?

<details>
<summary>Click to reveal answers</summary>

1. Kafka stores events in a durable, ordered log. Services can publish events as the source of truth and replay them to rebuild state or build new views.
2. Kafka carries events from the write side to one or more read-side consumers that update read models (e.g. DB, search). Each consumer group can maintain its own view.
3. When you need complex routing (exchanges, bindings), request/reply, or traditional task queues with "one consumer per message" and no need for long retention or replay.

</details>

---

## Connections

- **Related to**: All previous files—topics, consumers, retention, Streams, reliability
- **Builds on**: Queuing fundamentals, brokers, Kafka architecture
- **Leads to**: Design docs, system design interviews, further reading (Kafka docs, books, courses)

---

## Key Takeaways

- Event sourcing: store events; derive state by replay. Kafka is a natural event log.
- CQRS: separate write and read; Kafka can feed multiple read models from one event stream.
- Choose Kafka for streaming, replay, scale; choose other brokers for task queues, routing, or simpler ops.

## Things to Revisit

- Saga patterns (orchestration vs choreography)
- Schema evolution (Avro, Schema Registry) and compatibility

## One-Sentence Summary

Kafka fits event sourcing and CQRS by acting as the durable event log; choose Kafka for streaming and replay, and other systems for task queues and complex routing.

---

*Last reviewed: 2026-02-13*
