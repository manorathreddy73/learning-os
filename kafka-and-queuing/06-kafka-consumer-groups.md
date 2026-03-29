# Kafka: Consumer Groups

> How consumer groups share partitions, scale, and rebalance.

---

## Overview

A **consumer group** is a set of consumers that work together to consume one or more topics. Each partition of a topic is consumed by **at most one** consumer in the group. This gives you both parallelism (multiple consumers) and "each message once per group" semantics.

---

## Core Explanation

### How It Works

- Consumers join a group by using the same `group.id`.
- Kafka assigns **partitions** to consumers in the group. Each partition is assigned to exactly one consumer in that group.
- So: **max parallelism** for that group = number of partitions. If you have 6 partitions and 6 consumers, each gets 1 partition. If you have 3 consumers, each gets 2 partitions.

```
Topic: orders (3 partitions)

Consumer Group "order-processors"
   Consumer A ← Partition 0
   Consumer B ← Partition 1
   Consumer C ← Partition 2
```

### Multiple Groups = Pub/Sub

- **Different consumer groups** each get a full copy of the stream (each group has its own offsets).
- So: one topic can serve many "subscribers" (groups). Group 1 might do real-time alerts, Group 2 might load into a warehouse. Both read the same topic from their own offsets.

### Rebalancing

- When consumers join or leave the group, Kafka **rebalances**: reassigns partitions to the remaining consumers.
- During rebalance, consumption can pause. Minimize rebalances by keeping membership stable.
- **Trigger**: new consumer, consumer leaves (shutdown, timeout), new partition added to topic.

### Offset Storage

- Offsets for the group are stored (e.g. in `__consumer_offsets` topic). When a consumer takes over a partition after rebalance, it continues from that group's committed offset.

---

## Examples

### Example 1: Scaling Out

**Scenario**: Topic `orders` has 12 partitions. You start with 3 consumers (each gets 4 partitions). You add 3 more consumers; after rebalance, each gets 2 partitions. Throughput can increase if the bottleneck was consumer CPU.

### Example 2: Two Use Cases, One Topic

**Scenario**: Topic `user-events`. Consumer group `real-time-dashboard` reads for live metrics. Consumer group `data-warehouse` reads for nightly ETL. Both read the same topic; each maintains its own offsets and processing.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| One consumer can read multiple groups | A consumer process has one group.id; to "subscribe" twice you run two processes (or two group IDs) |
| Rebalancing is instant and free | Rebalancing pauses consumption briefly and can cause duplicate processing if not handled carefully |
| More consumers than partitions helps | Extra consumers in the same group are idle; parallelism cap = partitions |

---

## Practice Questions

1. You have a topic with 5 partitions and a consumer group with 7 consumers. How many consumers are busy, and how many are idle?
2. Why would you use two consumer groups on the same topic?
3. What typically triggers a consumer group rebalance?

<details>
<summary>Click to reveal answers</summary>

1. 5 consumers are busy (one per partition); 2 are idle.
2. To implement different use cases (e.g. real-time vs batch) that each need the full stream with their own offset and processing.
3. Consumer joins, consumer leaves (shutdown or session timeout), or new partitions added to a subscribed topic.

</details>

---

## Connections

- **Related to**: Producers and consumers, topics and partitions
- **Builds on**: Partitions, offsets, pull model
- **Leads to**: Reliability, scaling, operations

---

## Key Takeaways

- Consumer group = set of consumers sharing partition assignment; each partition has one consumer in the group.
- More groups = multiple independent "subscribers" (pub/sub); more consumers in one group = more parallelism up to partition count.
- Rebalancing happens on membership or partition changes; design for stability and idempotent processing.

## Things to Revisit

- Session timeout and heartbeat; avoiding unnecessary rebalances
- Static membership to reduce rebalances in some setups

## One-Sentence Summary

Consumer groups assign partitions to consumers so work is shared; each group has its own offsets, and rebalancing updates assignment when membership or partitions change.

---

*Last reviewed: 2026-02-13*
