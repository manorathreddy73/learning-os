# Kafka: Producers and Consumers

> How producers send records and consumers read them.

---

## Overview

**Producers** write records to Kafka topics; **consumers** read records from topics and track their position (offset). This file covers their roles, main configuration options, and how they interact with partitions and brokers.

---

## Core Explanation

### Producers

- Send records (key, value, optional headers, timestamp) to a topic.
- Choose partition by key (if provided) or round-robin if key is null.
- Can send synchronously (block until ack) or asynchronously (callback).
- **Batching**: Records are batched by partition before send; improves throughput.
- **Acknowledgments**: `acks=0` (fire and forget), `acks=1` (leader only), `acks=all` (leader + in-sync replicas). Use `all` for durability.

**Typical settings:**
- `acks=all` for critical data
- `retries` and idempotence for at-least-once / exactly-once
- `linger.ms` and `batch.size` to tune batching

### Consumers

- **Pull model**: Consumer asks the broker for records (no broker push).
- Reads from one or more partitions; maintains offset per partition.
- **Commit**: After processing, consumer commits offset (to Kafka or elsewhere). On restart, it resumes from the last committed offset.
- **Fetch**: Consumer fetches in batches; can control `max.poll.records`, timeouts, etc.

**Typical settings:**
- `enable.auto.commit` true/false (false if you commit only after processing)
- `auto.offset.reset`: `earliest` (from beginning) or `latest` (only new) when no offset exists
- `group.id` for consumer group (next file)

### Flow (Simplified)

```
Producer                          Broker (partition)
   │                                    │
   │  send(record) ──────────────────►  │  append to log
   │  ◄──────────────── ack            │
   │                                    │

Consumer                          Broker (partition)
   │                                    │
   │  fetch(partition, offset) ──────►  │  return records
   │  ◄──────────────── records        │
   │  process(); commit(offset)         │
   │  commit offset ─────────────────►  │
```

---

## Examples

### Example 1: Producer with Key

```text
// Pseudocode
producer.send(topic="orders", key=order_id, value=order_json);
// All records with same order_id go to same partition → order preserved.
```

### Example 2: Consumer Commit Strategy

- **Auto-commit**: Kafka commits periodically. Simple but risk of processing a message then crashing before commit → reprocessing (at-least-once).
- **Manual commit after process**: Process record, then commit offset. If you commit before processing and crash, you skip the message; if you commit after and crash, you may reprocess. Often "commit after" is used with idempotent handling.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Consumers are "pushed" messages | Consumers pull (poll/fetch); they control read rate |
| Commit means "message is done" | Commit means "I've read up to this offset"; processing might fail after commit |
| Producer always waits for ack | Producer can fire-and-forget (acks=0) or wait for leader/replicas (acks=all) |

---

## Practice Questions

1. Why is batching important for producer throughput?
2. What does `auto.offset.reset=latest` do for a new consumer?
3. If a consumer processes a message but crashes before committing, what happens when it restarts?

<details>
<summary>Click to reveal answers</summary>

1. Fewer network round-trips; many records sent in one request per partition.
2. If there is no committed offset (e.g. new group), start reading only new records (from "now"), not from the beginning of the log.
3. It will read the same message again (reprocess). That's at-least-once; handle with idempotency if needed.

</details>

---

## Connections

- **Related to**: Topics/partitions, consumer groups (next)
- **Builds on**: Partitions, offsets
- **Leads to**: Consumer groups, delivery semantics, tuning

---

## Key Takeaways

- Producers batch and can use acks and retries for durability; key selects partition.
- Consumers pull, process, and commit offsets; commit policy affects at-least-once vs exactly-once behavior.
- Pull model lets consumers control rate and avoid overload.

## Things to Revisit

- Idempotent producer and transactional producer (exactly-once)
- Tuning batch size and linger for producers

## One-Sentence Summary

Producers send batched records and choose partition by key; consumers pull records, process them, and commit offsets to track progress.

---

*Last reviewed: 2026-02-13*
