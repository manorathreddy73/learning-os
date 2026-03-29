# Kafka Connect and Kafka Streams

> Moving data in/out of Kafka and processing streams with the Kafka ecosystem.

---

## Overview

**Kafka Connect** is a framework for **ingesting** data into Kafka and **sinking** data from Kafka to external systems (databases, search engines, cloud storage). **Kafka Streams** is a Java/Kotlin library for **stream processing**: reading from topics, transforming/aggregating, and writing back to Kafka or elsewhere.

---

## Core Explanation

### Kafka Connect

- **Connectors**: Plugins that know how to talk to a source (e.g. MySQL, CDC) or sink (e.g. Elasticsearch, S3).
- **Source connector**: Pulls or receives data from an external system and writes to Kafka topics.
- **Sink connector**: Reads from Kafka topics and writes to an external system.
- **Distributed vs standalone**: Connect can run as a cluster (distributed) for scale and fault tolerance, or standalone for dev/simple cases.
- **Offsets**: Connectors track their position (e.g. which row or file was last read) so they can resume.

**Typical use**: Sync DB → Kafka (CDC), Kafka → data warehouse, Kafka → search index.

### Kafka Streams

- **Library** (not a separate cluster): You write a Java/Kotlin app that uses the Streams API; the app runs in your own processes.
- **Concepts**: **KStream** (stream of key-value), **KTable** (changelog stream, latest per key), **windowed aggregations**, **joins**.
- **State**: Streams can keep state (e.g. counts, windows) in local stores (backed by a Kafka changelog topic for recovery).
- **Scaling**: Same as Kafka consumers: parallelism is driven by input topic partitions and consumer groups.

**Typical use**: Enrich events, aggregate by key or time window, join streams/tables, build real-time metrics or alerts.

### ksqlDB

- **Streaming SQL** on top of Kafka: define streams and tables with SQL, run queries. Built on Kafka Streams. Useful for ad-hoc or SQL-friendly stream processing.

---

## Examples

### Example 1: Database to Kafka (Connect)

**Scenario**: Debezium (a source connector) reads the MySQL binlog and publishes row changes to Kafka topics (one per table or one topic with schema). Downstream services consume change events without polling the DB.

### Example 2: Stream Processing (Streams)

**Scenario**: Topic `clicks` has (user_id, page_id, timestamp). You want "clicks per user per hour." Streams app reads `clicks`, groups by user_id, windows by hour, counts, and writes to topic `clicks-per-user-hour`. State for the aggregation is stored in a local store (and its changelog in Kafka).

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|--------------------------|
| Kafka Connect is for real-time transforms | Connect is for ingest/egress; transforms are usually in Streams or other processors |
| Kafka Streams needs a separate cluster | Streams is a library; your app is the "cluster" (multiple instances = consumer group) |
| ksqlDB replaces Kafka Streams | ksqlDB is built on Streams; it's a SQL interface to similar concepts |

---

## Practice Questions

1. When would you use a source connector instead of writing a custom producer?
2. What is the main benefit of Kafka Streams keeping state in a changelog topic?
3. Name one source and one sink you might use with Kafka Connect.

<details>
<summary>Click to reveal answers</summary>

1. When you want standardized, reusable ingestion (e.g. DB CDC, log files) without coding and maintaining custom producers. Connectors handle offset tracking and scaling.
2. If the Streams instance fails, a new instance can replay the changelog and rebuild state, then continue processing.
3. Source: MySQL (Debezium), PostgreSQL, S3, etc. Sink: Elasticsearch, S3, JDBC (e.g. data warehouse), etc.

</details>

---

## Connections

- **Related to**: Producers/consumers, consumer groups, retention/compaction
- **Builds on**: Topics, partitions, consumer groups
- **Leads to**: Exactly-once, operations, data pipelines

---

## Key Takeaways

- Kafka Connect: framework for source/sink connectors to move data in and out of Kafka.
- Kafka Streams: library for stream processing with state, windows, and joins; runs in your app.
- ksqlDB: SQL over Kafka streams/tables, built on Streams.

## Things to Revisit

- Exactly-once semantics with Connect and Streams
- Connector offset management and failure recovery

## One-Sentence Summary

Kafka Connect moves data in and out of Kafka via connectors; Kafka Streams lets you build stateful stream processing apps that read from and write to Kafka.

---

*Last reviewed: 2026-02-13*
