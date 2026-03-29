# Kafka: Topics, Partitions, and Offsets

> The core data model: topics, partitions, offsets, and how brokers store them.

---

## Overview

Kafka's data model is built on **topics**, **partitions**, and **offsets**. Understanding these is essential for designing topics, tuning performance, and reasoning about ordering and scaling.

---

## Core Explanation

### Topics

- A **topic** is a named stream of records (e.g. `orders`, `page-views`).
- Producers send records to a topic; consumers read from it.
- A topic is divided into one or more **partitions**.

### Partitions

- Each **partition** is an ordered, immutable sequence of records (a log).
- Records in a partition get a unique **offset** (0, 1, 2, …). Order is guaranteed only **within** a partition.
- Partitions are spread across **brokers** in the cluster. More partitions ⇒ more parallelism and throughput.

```
Topic: orders
├── Partition 0  [rec0, rec1, rec2, ...]  (Broker 1)
├── Partition 1  [rec0, rec1, rec2, ...]  (Broker 2)
└── Partition 2  [rec0, rec1, rec2, ...]  (Broker 3)
```

### Partitioning: Where Does a Record Go?

- Producer can send a **key** with the record. Kafka hashes the key and does `key_hash % num_partitions` to choose the partition.
- Same key ⇒ same partition ⇒ **ordering for that key**.
- No key (null) ⇒ round-robin over partitions (ordering only per partition, not globally).

### Offsets

- **Offset**: Position of a record in its partition (0-based index). Immutable once written.
- **Consumer offset**: The position up to which a consumer (or group) has read. Stored in Kafka (e.g. `__consumer_offsets` topic) or externally.
- Consumers "commit" their offset to remember progress. On restart, they resume from the last committed offset.

### Brokers and Replication

- Each partition has one **leader** broker (handles reads/writes) and **replicas** on other brokers.
- Replication factor (e.g. 3) = how many copies exist. If the leader fails, a replica is promoted.
- This gives durability and availability.

---

## Examples

### Example 1: Ordering by User

**Scenario**: You need all events for a given `user_id` in order. Use `user_id` as the message key. All events for that user go to the same partition, so they're read in order by any consumer of that partition.

### Example 2: Adding Partitions Later

**Scenario**: Topic `orders` has 3 partitions; load grows. You add more partitions (e.g. 6). New records use the new layout; existing keys might now map to different partitions. Ordering for a key is still guaranteed, but partition count change can trigger consumer rebalancing.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Offsets are global per topic | Offsets are per partition; each partition has 0, 1, 2, … |
| More partitions always better | More partitions = more overhead (files, connections, rebalancing). Match to consumer parallelism. |
| Changing partition count is free | It triggers rebalancing; key→partition mapping changes for new records |

---

## Practice Questions

1. Why would you send a key with a Kafka record?
2. How do you get global order across a topic?
3. What is the relationship between partition count and max consumer parallelism in a group?

<details>
<summary>Click to reveal answers</summary>

1. To get ordering and grouping: all records with the same key go to the same partition, so they're read in order.
2. Use a single partition. Then all records are in one ordered log. (Trade-off: no parallelism for that topic.)
3. In a consumer group, each partition is consumed by at most one consumer. So max parallelism = number of partitions. More consumers than partitions means some sit idle.

</details>

---

## Connections

- **Related to**: Kafka introduction, producers and consumers (next files)
- **Builds on**: Topics, logs, brokers
- **Leads to**: Producer/consumer APIs, consumer groups, tuning

---

## Key Takeaways

- Topic = named stream; partition = ordered log shard; offset = position in that log.
- Key determines partition (ordering per key); no key ⇒ round-robin.
- Consumer offset is committed per partition; replication gives durability and failover.

## Things to Revisit

- Replication protocol (ISR, leader election)
- How to choose number of partitions in practice

## One-Sentence Summary

Topics are split into ordered partitions; keys choose the partition for ordering; offsets identify position and consumer progress.

---

*Last reviewed: 2026-02-13*
