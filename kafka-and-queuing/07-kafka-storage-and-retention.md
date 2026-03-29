# Kafka: Storage and Retention

> How Kafka stores data on disk and how retention and log compaction work.

---

## Overview

Kafka stores each partition as a set of **segment files** on disk. Records are not deleted when consumed; they are removed or compacted based on **retention** (time or size) or **log compaction** (keep latest per key). This makes replay and multiple consumers possible.

---

## Core Explanation

### Segment Files

- A partition is implemented as a directory of **segments**. Each segment has:
  - A **log file** (`.log`): the actual records.
  - An **index file** (`.index`): offset → file position for fast lookup.
- When a segment is "full" (by size or time), a new segment is created. Old segments can be deleted or compacted according to policy.

### Retention by Time or Size

- **retention.ms**: Delete segments older than this (e.g. 7 days). Default is to keep forever (e.g. -1 in some configs).
- **retention.bytes**: Max total size per partition; oldest segments deleted when over limit.
- Use when you want a "sliding window" of data (e.g. last 7 days). Consumers can only replay within the retained window.

### Log Compaction

- **log.cleanup.policy=compact**: For each key, Kafka keeps only the **latest** value (by offset). Older values with the same key are removed during compaction.
- Good for **changelog**-style topics: e.g. "current state of user X" or "current config." New consumers get the latest state per key; you can still have a full history until compaction runs.
- Compaction runs in the background; the log remains append-only from the producer's view.

### Order of Operations

- Writes are always appended. Deletion and compaction are background tasks. Reads see a consistent view: all records up to the high water mark.

---

## Examples

### Example 1: Event Log (Time Retention)

**Scenario**: Topic `page-views` with `retention.ms=604800000` (7 days). Use for analytics and replay of recent behavior. Data older than 7 days is dropped to save space.

### Example 2: Table Changelog (Compaction)

**Scenario**: Topic `user-profiles`. Each message key = `user_id`, value = latest profile JSON. Compaction keeps only the latest profile per user. New services can read the topic and build "current profile" cache without a separate DB dump.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Compaction deletes by time | Compaction keeps latest value per key; time/size retention deletes whole segments |
| Compacted topic has only one record per key ever | Compaction keeps the latest; older versions are removed over time; order per key is preserved in the log until then |
| Consumers see deleted data | Once a segment is deleted or compacted, that data is no longer readable |

---

## Practice Questions

1. When would you use time-based retention instead of "keep forever"?
2. What is the main use case for log compaction?
3. Can you replay from the beginning of a topic if retention.ms is 1 day?

<details>
<summary>Click to reveal answers</summary>

1. When you only need recent data (e.g. metrics, recent events) and want to bound storage and cost.
2. Changelog / "current state" topics where you care about latest value per key and may want to rebuild state from the topic.
3. Only for data written in the last day. Older segments are deleted, so replay from "beginning" only goes back to the retention boundary.

</details>

---

## Connections

- **Related to**: Topics/partitions, consumer offsets, replay
- **Builds on**: Partitions, offsets, durability
- **Leads to**: Kafka Streams state stores, operations (disk usage)

---

## Key Takeaways

- Partitions are stored as segment files on disk; retention removes old segments by time or size.
- Log compaction keeps the latest value per key; good for changelogs and current-state topics.
- Retention and compaction determine how far back consumers can replay.

## Things to Revisit

- Compaction guarantees (no ordering across keys; only latest per key)
- Tiered storage (Kafka can offload old segments to cheaper storage in some setups)

## One-Sentence Summary

Kafka keeps partition data in segment files; retention deletes by time/size, and log compaction keeps the latest value per key for changelog-style topics.

---

*Last reviewed: 2026-02-13*
