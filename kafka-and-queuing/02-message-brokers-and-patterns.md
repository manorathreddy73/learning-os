# Message Brokers and Patterns

> From simple queues to brokers: pub/sub, point-to-point, and why Kafka is different.

---

## Overview

A **message broker** is a system that receives messages from producers and delivers them to consumers. It often supports multiple **messaging patterns** (e.g. point-to-point vs. publish–subscribe) and can persist messages, route them, and handle many producers and consumers.

---

## Core Explanation

### Point-to-Point (Queue)

- One message is consumed by **one** consumer.
- Competing consumers: multiple consumers share one queue; each message goes to only one of them.
- Use case: task distribution (e.g. "process this order").

```
[Producer] ──► [Queue] ──► [Consumer A]  (message 1)
                  │
                  └──────► [Consumer B]  (message 2)
```

### Publish–Subscribe (Pub/Sub)

- One message is delivered to **all** subscribers.
- Each subscriber has its own "copy" of the stream (conceptually).
- Use case: events that multiple systems need (e.g. "order created" → analytics, inventory, notifications).

```
[Producer] ──► [Topic/Channel] ──► [Subscriber 1]
                        │
                        ├─────────► [Subscriber 2]
                        │
                        └─────────► [Subscriber 3]
```

### Brokers You Might Meet

| System | Style | Typical use |
|--------|--------|-------------|
| RabbitMQ | Queue + exchanges (routing) | Task queues, RPC, flexible routing |
| AWS SQS | Simple queue (point-to-point) | Decoupling services in AWS |
| Redis (Lists/Streams) | Queue or stream | Simple queues, real-time streams |
| **Apache Kafka** | Log / event stream | High-throughput events, streaming, replay |

---

## How Kafka Fits In

Kafka is often called a "distributed log" or "event streaming platform," not just a message queue:

- **Log**: Messages are appended to ordered, partitioned logs (topics). Consumers read from a position (offset) and can **replay** from the past.
- **Persistence**: Data is stored on disk with configurable retention (hours to forever).
- **Scale**: Topics are split into **partitions**; many brokers can hold different partitions.

So: Kafka supports both "one consumer per partition" (like a queue) and "many consumer groups each reading the full stream" (like pub/sub with replay).

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Kafka is "just" a queue | Kafka is a durable, replayable log; consumers track offset and can reread |
| Pub/sub and queue are the same | Queue: one consumer per message. Pub/sub: every subscriber gets a copy. |
| You must choose one broker for everything | Different systems (Kafka, RabbitMQ, SQS) suit different use cases |

---

## Practice Questions

1. When would you use point-to-point instead of pub/sub?
2. What does "replay" mean in the context of Kafka, and why is it useful?
3. Give an example where one event should go to multiple consumers (pub/sub).

<details>
<summary>Click to reveal answers</summary>

1. When each unit of work should be done once (e.g. charge payment, update inventory). One consumer should process each message.
2. Replay: consumers can reset their offset and read past messages again. Useful for new consumers, reprocessing, debugging, or new use cases on the same data.
3. "Order created" event → fraud check, inventory reservation, email service, analytics. Each system subscribes and gets the event.

</details>

---

## Connections

- **Related to**: Queuing fundamentals (previous file), Kafka introduction (next)
- **Builds on**: Queues, producers, consumers
- **Leads to**: Kafka topics, consumer groups, and partitioning

---

## Key Takeaways

- Message brokers support patterns: point-to-point (one consumer per message) and pub/sub (many subscribers get the same event).
- Kafka is a durable, partition-based log; consumers use offsets and can replay.
- Different brokers (RabbitMQ, SQS, Kafka) suit different needs.

## Things to Revisit

- When to choose Kafka vs. RabbitMQ vs. SQS
- How consumer groups in Kafka map to "queue" vs "pub/sub" behavior

## One-Sentence Summary

Message brokers implement patterns like point-to-point and pub/sub; Kafka adds a durable, replayable log and partitioning for scale.

---

*Last reviewed: 2026-02-13*
