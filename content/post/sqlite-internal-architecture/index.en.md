---
title: "SQLite's Internal Architecture: How to Protect Transactions with Just One File"
description: "A practical guide explaining how SQLite implements B-trees, WAL, and locks in a single file to achieve secure transactions."
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## Introduction

In modern software development, databases are indispensable. Among them, "SQLite" is arguably one of the most widely used database engines in the world, spanning from smartphone apps and embedded systems to web browsers and even small-scale web servers.

SQLite is a library that runs in the application process instead of a separately managed database server. The main database is usually stored in one file, but auxiliary files such as a rollback journal or WAL may also be used while the database is open. This operating model differs from client-server systems such as MySQL and PostgreSQL.

SQLite supports ACID transactions and coordinates concurrent connections when used with supported settings and local filesystems. Available concurrency and durability after power loss depend on the journal mode, synchronization settings, VFS, and filesystem.

In this article, we will delve deep into the internal architecture of SQLite (B-tree, WAL, locking mechanisms) and explain from a practical perspective how this magical mechanism is realized.

---

## 1. The Magic of a Single File: Pages and B-tree Architecture

From the OS's perspective, an SQLite data file is nothing more than a simple binary file. However, internally, SQLite manages this file by dividing it into fixed-size blocks (usually 4KB) called "pages".

### Page Structure

The entire file is indexed by page numbers starting from 1. Page 1 is a special page containing the database header information (version, page size, encoding, etc.) and the root node of a special table (`sqlite_schema`) that stores the database schema information.

Pages serve different roles in the database file, including:
- **B-tree pages**: Store table or index keys and records
- **Overflow pages**: Store portions of large records or keys that do not fit on a B-tree page
- **Freelist pages**: Track pages that can be reused after deletion
- **Pointer-map pages**: Track page references for auto-vacuum-related features

### Data Management with B-tree

SQLite uses page-oriented **B-trees** for both tables and indexes. In a table B-tree, row data is stored on leaf pages, while interior pages contain child-page pointers and integer keys that guide searches. In an index B-tree, keys are stored on both leaf and interior pages.

```mermaid
graph TD
    Root["Root Page (Page N)"] --> Internal1["Internal Page (Page X)"]
    Root --> Internal2["Internal Page (Page Y)"]
    Internal1 --> Leaf1["Leaf Page (Data 1-10)"]
    Internal1 --> Leaf2["Leaf Page (Data 11-20)"]
    Internal2 --> Leaf3["Leaf Page (Data 21-30)"]
    Internal2 --> Leaf4["Leaf Page (Data 31-40)"]
```

Because B-tree height grows logarithmically with the amount of data, searches can use a limited number of pages even for large tables. The actual number of disk reads depends on tree height, caching, page size, and the search being performed.

---

## 2. Mechanisms to Protect Transactions: From Rollback Journal to WAL

One of the most important tasks in a database is "crash resilience". It is essential to ensure that data does not fall into an inconsistent state even if a power outage or OS freeze occurs during a write operation.

SQLite provides two journal modes: rollback journaling and WAL. WAL was added in SQLite 3.7.0 and improves reader-writer concurrency, with constraints and tradeoffs that depend on the environment and workload.

### Old Method: Rollback Journal

In the Rollback Journal method, before rewriting data, the "pre-change state" of the pages to be modified is copied to a separate file (the journal file).
If a transaction fails or a crash occurs, this journal file is used upon the next startup to "rollback" (rewind) the changes and restore consistency.

With rollback journaling, other connections can continue reading while a writer holds a RESERVED lock. The writer needs an EXCLUSIVE lock to apply changes to the main database file, temporarily preventing other access. If pages spill from cache before commit, this lock can be held until the transaction commits.

### New Method: WAL (Write-Ahead Logging)

Introduced in SQLite 3.7.0, WAL mode improved reader-writer concurrency.

In WAL mode, modified pages are not directly written to the original database file, but are instead **appended to a separate sidecar file, usually named by adding "-wal" to the database filename**.

```mermaid
sequenceDiagram
    participant App as Application
    participant DB as db file
    participant WAL as db-wal file
    
    App->>WAL: Start Transaction
    App->>WAL: Append changed pages (Write)
    Note over WAL: Data exists<br/>only in WAL
    App->>WAL: Commit
    App->>DB: Read
    Note over App, DB: Latest data is fetched<br/>by referencing both WAL and DB
```

**Advantages of WAL:**
1. **Improved Concurrency**: Since writes are appended to the `-wal` file, they do not block "read operations" that reference the original database file. This means **one write and multiple reads can proceed simultaneously**. WAL still allows only one writer at a time and normally requires all connections to be on the same host because it uses shared memory; it should not be used for databases on network filesystems.
2. **Write behavior**: WAL writes are mostly append-only and can be faster than rollback journaling in some workloads. Read performance also depends on WAL size and checkpointing.

A "**checkpoint**" copies changes accumulated in the WAL back into the main database file. Automatic checkpoints normally run when the WAL reaches 1,000 pages, though configuration or explicit checkpoints can change the timing. Long-running read transactions can prevent a checkpoint from advancing and allow the WAL to remain large.

---

## 3. Controlling Concurrent Access: Locking Mechanism

When multiple processes (or threads) access SQLite, which is a single file, simultaneously, a locking mechanism is indispensable to prevent data conflicts.

### SQLite Lock States

In rollback-journal mode, OS file locking uses the following five states to protect the main database file. WAL mode uses a different concurrency mechanism.

1. **UNLOCKED**: The connection is not accessing the database.
2. **SHARED**: A lock for reading data. Multiple connections can acquire a SHARED lock at the same time (concurrent reads are possible).
3. **RESERVED**: A lock declaring the intention to write data in the future. Only one connection in the entire database can acquire this. Even in this state, other connections can continue to acquire SHARED locks.
4. **PENDING**: A state where preparation for writing is complete, waiting for currently active SHARED locks to be released. The acquisition of new SHARED locks is blocked.
5. **EXCLUSIVE**: A lock for performing the actual write. In this state, no other connections can read or write.

### Lock Escalation

With a default deferred transaction in rollback-journal mode, `BEGIN` alone acquires no lock. The first read acquires SHARED; the first write acquires RESERVED. SQLite may need PENDING and then EXCLUSIVE when it must write pages to the main database or commit. If pages spill from cache, this can happen before commit. This five-state description does not apply directly to WAL mode.

- Executing a `SELECT` acquires a **SHARED** lock.
- In a deferred transaction, the first write statement acquires a **RESERVED** lock in rollback-journal mode.
- When pages must be written to the main database file, SQLite attempts to acquire **EXCLUSIVE** via **PENDING**. A cache spill can trigger this before commit.

If another process holds a SHARED lock for a long time, the writing process cannot acquire an EXCLUSIVE lock, resulting in an `SQLITE_BUSY` (database is locked) error.

### Busy Timeout Setting

In application development, the simplest and most effective way to handle this `SQLITE_BUSY` error is to set a **timeout (`busy_timeout`)**.

```sql
PRAGMA busy_timeout = 5000; -- Wait for 5000 milliseconds (5 seconds)
```

For lock conflicts handled by the busy handler, SQLite retries until the timeout expires. If the conflict remains, it returns `SQLITE_BUSY`; a timeout does not prevent every locking error. Applications should still decide which operations can safely be retried.

---

## 4. Best Practices for Maximizing Performance

Having understood SQLite's internal structure, here are some practical settings (PRAGMA) to maximize application performance and safety.

### 1. Enabling WAL Mode
WAL is an option when multiple connections need to read and write concurrently. It has constraints, including same-host access, and it does not allow multiple simultaneous writers.
```sql
PRAGMA journal_mode = WAL;
```

### 2. Optimizing Synchronous Mode
In WAL mode, `NORMAL` can improve write performance by avoiding a sync on every transaction. Database consistency is preserved, but recent commits may be lost after an OS crash or power failure (reduced durability). Compare this with `FULL` against the application's requirements.
```sql
PRAGMA synchronous = NORMAL;
```

### 3. Increasing Memory Cache
Tune the page-cache limit to the workload and memory budget. A common default suggestion is about 2,000,000 bytes (roughly 2 MB), not a fixed 2,000 pages. A `cache_size` PRAGMA setting applies to the current connection.
```sql
-- A negative value sets the limit in KiB. The following is about 64 MiB.
PRAGMA cache_size = -65536; -- Example: about 64 MiB maximum for this connection
```

### 4. Fast Reading with mmap
Memory-mapped I/O (mmap) reads the database through the OS virtual-memory system. Its effect depends on the platform and workload, so it does not always make reads faster. SQLite builds and runtime settings impose limits; measure before enabling it.
```sql
PRAGMA mmap_size = 268435456; -- Example: maximum 256 MiB, subject to runtime limits
```

---

## Conclusion

Behind the extremely simple appearance of a "single file", SQLite hides an intricate data structure with B-trees, advanced transaction management with WAL, and a sophisticated locking mechanism.

The idea that "it cannot be used for serious purposes because it's lightweight" is a major misconception. By correctly understanding its internal architecture and applying appropriate settings (such as enabling WAL mode and setting timeouts), SQLite delivers astonishing performance and stability.

For a single-host application or embedded use case, SQLite may be a sensible database choice for your next project.

## References

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)
