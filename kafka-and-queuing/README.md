# 📚 Kafka and Queuing

> From message queues and brokers to Apache Kafka: fundamentals through advanced patterns.

---

## What Is This?

This topic covers **message queuing** and **event streaming**, with a focus on **Apache Kafka**. You'll learn why systems use queues, how message brokers work, and how Kafka's log-based architecture enables high-throughput, durable event streaming at scale.

## Why Learn This?

- **Practical value**: Design and debug distributed systems, microservices communication, and real-time data pipelines.
- **Foundation for**: Event-driven architecture, stream processing, data lakes, and real-time analytics.
- **Career relevance**: Kafka is widely used in tech; queuing concepts apply to RabbitMQ, SQS, Redis, and more.

---

## Learning Roadmap

### Phase 1: Foundations
- [ ] Understand what a queue is and why we need it
- [ ] Learn message brokers vs. simple queues
- [ ] Get the big picture of Apache Kafka

### Phase 2: Core Concepts
- [ ] Topics, partitions, offsets, and brokers
- [ ] Producers and consumers
- [ ] Consumer groups and scaling

### Phase 3: Deep Dive
- [ ] Storage, retention, and log compaction
- [ ] Kafka Connect and Kafka Streams
- [ ] Delivery semantics and reliability

### Phase 4: Mastery
- [ ] Operations, monitoring, and tuning
- [ ] Advanced patterns (event sourcing, CQRS)
- [ ] When to use Kafka vs. other queues

---

## Files in This Topic

| File | Description | Status |
|------|-------------|--------|
| `01-queuing-fundamentals.md` | What is a queue, why queues exist | 🔴 Not started |
| `02-message-brokers-and-patterns.md` | Brokers, pub/sub, point-to-point | 🔴 Not started |
| `03-kafka-introduction.md` | What is Kafka, high-level architecture | 🔴 Not started |
| `04-kafka-topics-partitions-offsets.md` | Topics, partitions, offsets, brokers | 🔴 Not started |
| `05-kafka-producers-and-consumers.md` | How producers and consumers work | 🔴 Not started |
| `06-kafka-consumer-groups.md` | Consumer groups, scaling, rebalancing | 🔴 Not started |
| `07-kafka-storage-and-retention.md` | Log compaction, retention policies | 🔴 Not started |
| `08-kafka-connect-and-streams.md` | Kafka Connect, Kafka Streams | 🔴 Not started |
| `09-reliability-and-delivery-semantics.md` | At-most-once, at-least-once, exactly-once | 🔴 Not started |
| `10-operations-and-monitoring.md` | Operations, monitoring, tuning | 🔴 Not started |
| `11-advanced-patterns-and-ecosystem.md` | Event sourcing, CQRS, Kafka vs others | 🔴 Not started |

---

## Prerequisites

- Basic programming (any language)
- Familiarity with client–server and APIs helps
- Optional: some exposure to databases or distributed systems

## Related Topics

- Distributed systems
- Microservices
- Event-driven architecture
- Stream processing

---

## Quick Reference

**Core Kafka terms:**
- **Topic**: Named stream of records (like a channel)
- **Partition**: Ordered, immutable log within a topic
- **Offset**: Position of a record in a partition
- **Consumer group**: Set of consumers that share workload

**Start learning:**
```
"Start learning: Kafka and queuing"
```

---

*Last updated: 2026-02-13*
