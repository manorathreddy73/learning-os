# Unit 06 — Storage Internals

## What This Unit Is
How data is physically stored on disk, how pages and the buffer pool work, what WAL (Write-Ahead Log) is, and how storage engines differ.

## Why It Matters
Understanding storage explains why certain operations are expensive (full scans, random I/O), why vacuum/autovacuum matters, and why a crash doesn't corrupt your data.

## Files in This Unit (coming next)

| File | Topic |
|------|-------|
| `01-pages-and-storage.md` | Pages, heap files, tuple layout, TOAST |
| `02-buffer-pool.md` | Buffer pool management, dirty pages, eviction policies |
| `03-wal.md` | Write-Ahead Logging, checkpoints, crash recovery, replication |
| `04-storage-engines.md` | InnoDB vs PostgreSQL heap vs LSM trees (RocksDB) |

## Learning Goals
- Explain why sequential I/O is faster than random I/O for databases
- Describe what happens to data between a write and an fsync
- Explain what WAL is and why crash recovery works
- Compare row-store vs column-store layouts and their tradeoffs
