# Unit 10 — Performance Tuning

## What This Unit Is
The practical workflow for finding and fixing slow queries: profiling tools, slow query logs, caching strategies, connection pooling, and configuration tuning.

## Why It Matters
Knowing the theory of indexes and query plans is not enough — you need a systematic methodology for diagnosing what's actually slow in a live system and fixing it without breaking anything.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-profiling-workflow.md` | Systematic slow query investigation process |
| `02-slow-query-logs.md` | pg_stat_statements, slow query logs, identifying top offenders |
| `03-caching-strategies.md` | Query result caching, materialized views, application-level cache |
| `04-connection-pooling.md` | Why connection count matters, PgBouncer, pool sizing |
| `05-configuration-tuning.md` | Key PostgreSQL settings: shared_buffers, work_mem, autovacuum |

## Learning Goals
- Run a structured performance investigation from symptom to root cause
- Use pg_stat_statements to identify the costliest queries
- Choose between query cache, materialized view, and app-level cache
- Size a connection pool correctly and explain why too many connections is worse
