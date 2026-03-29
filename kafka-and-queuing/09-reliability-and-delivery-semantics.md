# Reliability and Delivery Semantics

> At-most-once, at-least-once, exactly-once, and how to get there with Kafka.

---

## Overview

**Delivery semantics** define how many times a message can be processed: **at-most-once** (0 or 1), **at-least-once** (1 or more), or **exactly-once** (effectively 1). Kafka supports all three; choice depends on configuration (producer acks, consumer commit strategy, idempotence, transactions).

---

## Core Explanation

### At-Most-Once

- Producer doesn't wait for ack (or ignores failures); consumer commits offset before or without processing.
- **Risk**: Message can be lost (producer or broker) or skipped (consumer committed then crashed before processing). Each message processed at most once, possibly zero times.
- **Use**: When loss is acceptable (e.g. metrics where occasional gap is OK).

### At-Least-Once

- Producer uses acks and retries; consumer commits offset **after** processing.
- **Risk**: If consumer crashes after processing but before commit, on restart it reprocesses the same records. So duplicates are possible. Each message processed at least once, possibly more.
- **Use**: Default for many apps; combine with **idempotent** processing (e.g. "set balance to X" or "upsert by ID") so duplicates don't cause wrong state.

### Exactly-Once (Effectively-Once)

- **Producer**: Idempotent producer (same key/dedup on broker) and/or **transactions** (atomic write to multiple partitions).
- **Consumer**: Read-process-write in a **transaction**: consume, process, produce to output topic(s), commit offsets, all in one transactional commit. On failure, whole transaction aborts; no duplicate offset commit or output.
- **Kafka Streams**: Supports exactly-once with transactional state and output.
- **Use**: When duplicates are not acceptable (e.g. financial debits, critical aggregations).

### Summary Table

| Semantics     | Producer behavior     | Consumer commit      | Duplicates? | Loss?   |
|--------------|------------------------|----------------------|-------------|--------|
| At-most-once | Fire-and-forget / no retry | Before process       | No          | Yes    |
| At-least-once| Acks + retries         | After process        | Yes         | No*    |
| Exactly-once | Idempotent/transactional | In transaction with output | No  | No**   |

*Assuming broker and replication are healthy.  
**Within the guarantees of the implementation (e.g. transactional commit).

---

## Examples

### Example 1: At-Least-Once + Idempotency

**Scenario**: Order service publishes "OrderPaid." Payment consumer updates "payments" table: `INSERT ... ON CONFLICT (order_id) DO UPDATE`. Even if the same event is processed twice, the final state is correct (idempotent by order_id).

### Example 2: Exactly-Once with Transactions

**Scenario**: Streams app reads from `A`, aggregates, writes to `B`, and commits consumer offset in one transaction. If the process crashes after writing to `B` but before commit, on restart it will not have committed the offset, so it will reprocess and rewrite. With idempotent producer and transactional commit, the output topic and offset topic see the update only once.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Kafka "is" exactly-once by default | Default is at-least-once; exactly-once requires idempotence/transactions and careful consumer commit |
| Exactly-once means no retries | Exactly-once uses idempotence and transactions so that retries and replays don't create duplicate effects |
| Consumer commit "after process" avoids duplicates | It avoids *loss* (at-least-once); duplicates can still happen if you crash after process and before commit, so you reprocess |

---

## Practice Questions

1. What is the main trade-off between at-most-once and at-least-once?
2. How does idempotent processing help with at-least-once?
3. What role do transactions play in exactly-once for Kafka?

<details>
<summary>Click to reveal answers</summary>

1. At-most-once: no duplicates but possible message loss. At-least-once: no loss but possible duplicates.
2. If the same message is processed more than once (e.g. after restart), idempotent logic (e.g. upsert by key) ensures the final state is correct, so duplicates are harmless.
3. Transactions let you atomically write to multiple partitions (e.g. output topic + offset commit). Either all succeed or all roll back, so you don't commit an offset without writing output or vice versa, which would cause duplicates or gaps.

</details>

---

## Connections

- **Related to**: Producers, consumers, consumer groups, Streams/Connect
- **Builds on**: Acks, retries, offset commit
- **Leads to**: Operations, monitoring, design patterns

---

## Key Takeaways

- At-most-once: may lose, no duplicates. At-least-once: may duplicate, no loss. Exactly-once: no loss, no duplicates (with the right setup).
- At-least-once + idempotent processing is a common, practical pattern.
- Exactly-once in Kafka uses idempotent producer, transactions, and transactional commit of consumer offset with output.

## Things to Revisit

- Transactional producer and consumer API usage
- Exactly-once with Kafka Connect and Kafka Streams

## One-Sentence Summary

Delivery semantics range from at-most-once to exactly-once; Kafka supports all three via producer acks, commit strategy, idempotence, and transactions.

---

*Last reviewed: 2026-02-13*
