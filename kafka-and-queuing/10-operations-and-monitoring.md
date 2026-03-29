# Operations and Monitoring

> Running Kafka in production: health, metrics, tuning, and common operations.

---

## Overview

Operating Kafka well means understanding **broker health**, **replication**, **metrics**, and **tuning**. This file outlines what to monitor, how to reason about performance, and how to perform common operational tasks safely.

---

## Core Explanation

### Key Metrics

- **Broker**: Request rate, byte in/out, disk usage, under-replicated partitions (should be 0 in healthy cluster), offline partitions.
- **Producer**: Record send rate, batch size, retries, errors, latency (e.g. request latency percentiles).
- **Consumer**: Lag (difference between latest offset and current consumer offset). **Consumer lag** is critical: high lag means consumers can't keep up.
- **JVM**: GC pauses, heap usage (important for brokers and Streams apps).

### Replication and Health

- **In-sync replicas (ISR)**: Replicas that are sufficiently caught up. Leader only considers a write committed when it's in the ISR (for acks=all).
- **Under-replicated partition**: Replica is behind or offline. Indicates broker issues or network problems; can affect availability if leader fails.
- **Leader election**: When leader fails, a replica in ISR is chosen as new leader. Prefer **unclean.leader.election.enable=false** so only in-sync replicas become leader (no data loss from out-of-sync replica).

### Common Operations

- **Adding brokers**: Assign new partitions to new brokers or rebalance (tools like kafka-reassign-partitions).
- **Adding partitions**: Increases parallelism but triggers consumer rebalance; plan for key distribution change.
- **Upgrading**: Rolling restart of brokers; ensure replication factor and min.insync.replicas allow one broker down.
- **Changing config**: Many topic/broker configs can be updated dynamically; some require restart.

### Tuning Hints

- **Producer**: `batch.size`, `linger.ms` for batching; `compression.type` (e.g. lz4, zstd) for throughput; `acks` for durability vs latency.
- **Consumer**: `fetch.min.bytes`, `max.poll.records`; ensure processing time < `max.poll.interval.ms` to avoid unnecessary rebalances.
- **Broker**: Disk throughput and retention size; num.network.threads, num.io.threads; replication and min.insync.replicas.

---

## Examples

### Example 1: Consumer Lag Alert

**Scenario**: You alert when consumer lag for group `order-processors` on topic `orders` is > 10,000 for more than 5 minutes. High lag suggests consumers are slow or stuck; you scale consumers or fix processing.

### Example 2: Safe Broker Restart

**Scenario**: Replication factor 3, min.insync.replicas 2. You can stop one broker; remaining 2 can still form ISR and accept writes. Restart the broker, then repeat for next broker (rolling restart).

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Zero under-replicated partitions means no risk | It means replicas are in sync *now*; still need to monitor and plan for broker failure |
| More consumers always reduce lag | Only up to number of partitions; then add partitions or optimize consumer code |
| Restarting a broker is always safe | With replication factor 1, restart loses availability; with RF≥2 and min.insync.replicas, rolling restart is typically safe |

---

## Practice Questions

1. Why is consumer lag an important metric?
2. What does "under-replicated partition" indicate?
3. What is the purpose of min.insync.replicas?

<details>
<summary>Click to reveal answers</summary>

1. Lag shows how far behind the consumer is. Growing lag means the consumer can't keep up; you may need to scale or optimize. Lag near zero means healthy throughput.
2. One or more replicas for that partition are not in sync (slow or down). If the leader fails, you might lose data or availability if no in-sync replica can take over.
3. Minimum number of replicas that must acknowledge a write for it to be considered committed (for acks=all). Ensures durability: you don't lose writes if one replica is lost (e.g. broker failure).

</details>

---

## Connections

- **Related to**: Brokers, replication, producers, consumers, retention
- **Builds on**: Partitions, replication, consumer groups
- **Leads to**: Advanced patterns, capacity planning

---

## Key Takeaways

- Monitor broker health, replication (ISR, under-replicated), producer/consumer metrics, and consumer lag.
- Replication factor and min.insync.replicas determine durability and safe rolling restarts.
- Tuning involves batching, compression, fetch size, and matching partition count to consumer parallelism.

## Things to Revisit

- Kafka security (SSL, SASL, ACLs)
- Multi-datacenter and mirroring

## One-Sentence Summary

Operations focus on replication health, consumer lag, and key producer/consumer metrics; tuning and safe procedures depend on replication and partition design.

---

*Last reviewed: 2026-02-13*
