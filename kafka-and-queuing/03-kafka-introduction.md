# Kafka Introduction

> What Apache Kafka is and its high-level architecture.

---

## Overview

**Apache Kafka** is an open-source **event streaming platform**. It lets you publish and subscribe to streams of events, store them durably, and process them in real time or later. It was built for high throughput, fault tolerance, and horizontal scaling.

---

## Core Explanation

### What Is Kafka?

- **Stream of records**: Producers write **records** (key, value, optional headers, timestamp) to **topics**.
- **Stored like a log**: Records are appended to **partitions** and kept for a configurable time (or forever with compaction).
- **Consumers read by position**: Each consumer (or consumer group) tracks an **offset** per partition and reads in order.

So: Kafka is not only "send and forget"—it's a **durable log** that many consumers can read from any point.

### High-Level Architecture

```
                    ┌─────────────────────────────────────┐
                    │           Kafka Cluster              │
  Producers ───────►│  Broker 1    Broker 2    Broker 3   │
                    │  (Topic A    (Topic A    (Topic B   │
                    │   Part 0)     Part 1)     Part 0)   │
                    └─────────────────────────────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              Consumer Group 1   Consumer Group 2   Consumer Group 3
```

- **Brokers**: Servers that store partitions and serve reads/writes. A cluster = multiple brokers.
- **Topics**: Named streams (e.g. `orders`, `clicks`). Split into **partitions** for parallelism.
- **ZooKeeper / KRaft**: Used for cluster metadata and coordination (Kafka is moving to KRaft to remove ZooKeeper).

### Why Kafka Is Popular

- **Throughput**: Millions of messages per second with batching and partitioning.
- **Durability**: Written to disk; replicated across brokers.
- **Replay**: New or repaired consumers can reprocess from the past.
- **Ecosystem**: Kafka Connect (ingest/egress), Kafka Streams (stream processing), ksqlDB.

---

## Examples

### Example 1: Click Stream

**Scenario**: Every click on a website is sent to a topic `user-clicks`. One consumer group computes real-time metrics; another loads clicks into a data warehouse. Both read the same stream from their own offsets.

### Example 2: Order Events

**Scenario**: Order service publishes "OrderCreated", "OrderPaid", "OrderShipped" to topic `orders`. Payment, inventory, and notifications each have their own consumer group. Each group processes the full stream independently.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Kafka deletes messages after consumption | Messages are retained by time/size; consumption just advances the consumer's offset |
| One topic = one partition | A topic has one or more partitions for parallelism |
| Kafka is only for real-time | You can also use it as a durable log and process in batch or replay |

---

## Practice Questions

1. In one sentence, what is the main difference between Kafka and a traditional message queue?
2. What is a partition, and why have more than one per topic?
3. Who decides the offset: the broker or the consumer?

<details>
<summary>Click to reveal answers</summary>

1. Kafka stores events in a durable, ordered log with retention; consumers read by offset and can replay. Traditional queues often remove a message once it's delivered.
2. A partition is an ordered, immutable log for a subset of a topic. More partitions = more parallelism for producers and consumers.
3. The consumer (or consumer group) commits its offset; the broker stores and serves the log. So the consumer decides "where I am" in the log.

</details>

---

## Connections

- **Related to**: Message brokers (previous), topics and partitions (next file)
- **Builds on**: Queues, pub/sub, logs
- **Leads to**: Topics, partitions, offsets, producer/consumer details

---

## Key Takeaways

- Kafka is an event streaming platform: publish/subscribe to durable, ordered logs (topics/partitions).
- Cluster = brokers; topics = named streams; partitions = shards for scale and order.
- Consumers track offsets and can replay; retention is configurable.

## Things to Revisit

- Role of ZooKeeper vs KRaft
- How replication and leaders work (covered in later files)

## One-Sentence Summary

Kafka is a distributed, durable log of events organized by topics and partitions, with consumers reading by offset and optional replay.

---

*Last reviewed: 2026-02-13*
