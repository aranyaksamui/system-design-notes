# 15 - Database Scaling

A single database server eventually runs out of something: CPU for queries, disk for data, or simply **availability** (one machine means one point of failure). This document covers the four standard tools for going beyond one server, in the order you should reach for them:

1. **Replication**: keep copies of the same data on several servers (read scaling, failover).
2. **Partitioning**: split one big table into smaller physical pieces *inside one server* (maintenance, pruning, retention).
3. **Sharding**: split the data across *several servers*, each holding a different slice (write and storage scaling).
4. **Distributed databases**: what becomes true (and unavoidable) the moment data lives on more than one machine: the CAP theorem, PACELC, distributed transactions (two-phase commit) and the basics of consensus.

Depends on: doc 11 (SQL, keys), doc 12 (WAL, which replication ships), doc 13 (transactions, ACID), doc 14 (locks and MVCC), doc 02 (OS basics) and doc 05 (TCP: the network these servers talk over). Raft and Paxos are only introduced here; they get full treatment in doc 47. Multi-leader and leaderless replication are deferred to doc 34, and the Saga pattern (an alternative to two-phase commit) to doc 35.

> **How the examples were checked.** Everything below that is shown as output was actually run.
>
> - SQL sessions ran on a real **PostgreSQL 16** server. Replication experiments used a real **primary with two streaming replicas** (three separate server processes with separate data directories on one machine, talking over loopback TCP). Because they share a machine, network round-trip time is almost zero; the *shape* of the results (who waits for whom, what is lost) is what matters, and real networks only make the waits longer.
> - Lag was made visible on purpose with `recovery_min_apply_delay` (the replica waits before applying received changes). Without it, loopback replication is so fast that lag is invisible. Every use of it is labeled.
> - **Sharding** was demonstrated with four databases (`shard0`…`shard3`) on one PostgreSQL server standing in for four servers. The router, the scatter-gather queries and the two-phase commit logic are identical to a multi-server setup (they use real `PREPARE TRANSACTION`, including a real server restart), only the network is missing.
> - The consistent-hashing program was written in **Python, JavaScript, C++ and C**; all four produce byte-identical output (shown once). The C and C++ programs were compiled with `gcc`/`g++` 13. The C# version is **illustrative only** (no .NET runtime was available to run it).
> - Lines starting with `--` in transcripts are annotations printed by the script, not server output.

---

# 15.0 Why One Server Is Not Enough

## 15.0.1 Scaling Up vs Scaling Out

| Approach | What you do | Limit |
| --- | --- | --- |
| **Vertical** (scale up) | Buy a bigger machine: more cores, RAM, faster disks | There is a biggest machine; cost grows faster than capacity; still one point of failure |
| **Horizontal** (scale out) | Add more machines and spread the work | Complexity: data is now in several places, and several machines can fail independently |

Always **scale up first** while it is cheap: add RAM so the working set fits in memory, add the right indexes (doc 12), fix slow queries. Horizontal scaling solves problems that tuning cannot, and costs you things a single server gave for free (joins, transactions, a single consistent view).

## 15.0.2 Which Problem Needs Which Tool

| Symptom | Real problem | Tool | Section |
| --- | --- | --- | --- |
| Read queries saturate the server; writes are fine | Read throughput | **Read replicas** | 15.1 |
| One server failure means downtime | Availability | **Replication + failover** | 15.1.7 |
| One huge table: maintenance slow, old data hard to delete, queries scan too much | Table size on one server | **Partitioning** | 15.2 |
| Writes or total data exceed what one machine can handle | Write throughput, storage | **Sharding** | 15.3 |
| Several machines must agree on something | Coordination | **Distributed transactions, consensus** | 15.4 |

## 15.0.3 Why Replication Scales Reads but Not Writes

Suppose each server can perform $C$ operations per second, where applying a write costs about the same as serving one read (a simplifying assumption). Writes arrive at rate $W$. With plain replication **every server must apply every write**, so each server has only $C - W$ operations per second left for reads. With $n$ servers:

$$\text{read capacity} = n\,(C - W)$$

For $C = 10{,}000$, $W = 2{,}000$: one server serves $8{,}000$ reads/s, three servers serve $3 \times 8{,}000 = 24{,}000$ reads/s. But the write capacity is still capped at $C = 10{,}000$ (one primary takes all writes), and as $W \to C$ the read capacity of every server shrinks toward zero. **Replication scales reads. Only partitioning the *data* (sharding) scales writes.**

---

# 15.1 Replication

## 15.1.1 What Replication Is

**Replication** means keeping **copies of the same data on multiple servers**, kept up to date by shipping changes from one server to the others. It is used for:

- **Availability**: if one server dies, another has the data and can take over (failover).
- **Read scaling**: spread read queries across several copies.
- **Geographic proximity**: a copy near each group of users reduces latency.
- **Offloading**: run reports or analytics on a copy so they do not slow the main database.

It is **not a backup** (15.1.8).

## 15.1.2 Primary–Replica (Leader–Follower) Replication

The most common design has one server that accepts writes and any number that follow it:

```text
                    writes
   Application ───────────────►  PRIMARY (leader)
        │                           │  stream of changes
        │                           │  (the WAL, doc 12)
        │                ┌──────────┴──────────┐
        │                ▼                     ▼
        │            REPLICA 1             REPLICA 2
        └───────────►  (read-only)         (read-only)
            reads
```

- The **primary** (also called leader or master) is the only server that accepts writes. Every change is first written to its **write-ahead log (WAL)** (doc 12) as usual.
- Each **replica** (follower, standby, secondary) connects to the primary, receives the WAL records as a **stream**, and **replays** them, so it applies the same changes in the same order. It therefore converges to the same data.
- Replicas are **read-only**: if they accepted writes they would diverge from the primary.

PostgreSQL's built-in version is called **streaming replication**. A replica is created from a base copy of the primary plus a note saying "follow that primary". This is exactly what the lab used:

```bash
# take a base copy of the primary and stream WAL while copying; -R writes the "follow the primary" settings
pg_basebackup -D /var/lib/postgresql/lab/replica1 -h 127.0.0.1 -p 5433 -U postgres -X stream -R
```

`-R` creates a `standby.signal` file (meaning "start as a replica") and puts the connection string in `postgresql.auto.conf`:

```ini
primary_conninfo = 'host=127.0.0.1 port=5433 user=postgres application_name=replica1'
```

`application_name` is how the primary names this replica in its monitoring views. Here is the primary's view of its two replicas, and a replica rejecting a write:

```text
-- 1. The primary's view of its replicas
primary=# SELECT application_name, state, sync_state, sent_lsn, replay_lsn FROM pg_stat_replication ORDER BY application_name;
 application_name |   state   | sync_state |  sent_lsn | replay_lsn
------------------+-----------+------------+-----------+------------
 replica1         | streaming | async      | 0/5440788 | 0/5440788
 replica2         | streaming | async      | 0/5440788 | 0/5440788
(2 rows)

-- 2. Replicas are read-only
replica1=# SELECT pg_is_in_recovery();
 pg_is_in_recovery
-------------------
 t
(1 row)
replica1=# INSERT INTO posts VALUES (99, 'written on a replica');
ERROR:  cannot execute INSERT in a read-only transaction

-- 3. Write on the primary, read on the replica (no artificial delay yet)
primary=# INSERT INTO posts VALUES (1, 'hello');
INSERT 0 1
replica1=# SELECT * FROM posts;
 id |  body
----+-------
  1 | hello
(1 row)
```

Notes on this transcript:

- `sync_state = async` is the default (15.1.6). `sent_lsn` is how much WAL the primary has sent; `replay_lsn` is how much the replica has *applied*. An **LSN** (log sequence number) is a position in the WAL, written like `0/5440788`; a larger LSN means a later point in history.
- A replica reports `pg_is_in_recovery() = t`: "recovery" is the PostgreSQL word for "continuously replaying WAL from another server".
- The write on the replica fails with `cannot execute INSERT in a read-only transaction`.

### Physical vs logical replication (brief)

| | Physical (streaming) | Logical |
| --- | --- | --- |
| What is shipped | The WAL itself: byte-level changes to pages | Decoded row changes (INSERT/UPDATE/DELETE) per table |
| What is copied | The **entire** server, every database | Chosen tables |
| Replica | Exact copy, same major version, read-only | A normal writable database, may differ in version, indexes or even be another system |
| Typical use | High availability, read replicas | Upgrades between versions, feeding other systems, selective copies |

This document uses physical replication. Logical replication is also the basis of *change data capture*, which turns database changes into a stream of events for message queues (doc 25).

## 15.1.3 Read Replicas and Read/Write Splitting

A **read replica** is a replica used to serve read-only queries. The application keeps two connection pools and routes by statement type:

```text
    INSERT / UPDATE / DELETE / DDL / transaction that writes  ──►  primary pool
    SELECT (when slightly stale data is acceptable)           ──►  replica pool(s)
```

Two practical points:

- **Not every SELECT is safe to send to a replica**, because the replica may be behind the primary (15.1.4). Reads that must see the user's own just-made write need extra care (15.1.5).
- A long-running query on a replica can conflict with the changes being replayed from the primary (for example, replay wants to remove row versions the query still needs). PostgreSQL then either delays replay or cancels the query with `canceling statement due to conflict with recovery`; the settings `max_standby_streaming_delay` and `hot_standby_feedback` choose which trade-off you get.

## 15.1.4 Replication Lag

**Replication lag** is the delay between a change being committed on the primary and becoming visible on a replica. It is measured two ways: **in bytes** of WAL (`sent_lsn` minus `replay_lsn`) or **in time**. In a healthy local network it is milliseconds or less, but it is never zero, and it can grow large:

- the replica is slower than the primary at applying changes,
- a long query on the replica holds back replay (15.1.3),
- a burst of writes, a big batch job, or a network slowdown.

If the replica can apply $A$ bytes of WAL per second but the primary produces $W_b$ bytes per second with $W_b > A$, the backlog grows by $W_b - A$ bytes every second, indefinitely, until the load drops.

To make the lag visible on a fast loopback network, the lab told `replica1` to **wait 2 seconds before applying** each change (`recovery_min_apply_delay = '2s'`, an artificial delay normally used to build a "delayed replica", 15.1.8):

```text
-- 4. Make lag visible: replica1 now waits 2 s before applying received WAL (recovery_min_apply_delay)
replica1=# ALTER SYSTEM SET recovery_min_apply_delay = '2s';
ALTER SYSTEM
primary=# INSERT INTO posts VALUES (2, 'my second post');
INSERT 0 1
replica1=# SELECT * FROM posts WHERE id = 2;
 id | body
----+------
(0 rows)
primary=# SELECT application_name, pg_wal_lsn_diff(sent_lsn, replay_lsn) AS lag_bytes, replay_lag IS NOT NULL AS has_replay_lag FROM pg_stat_replication WHERE application_name = 'replica1';
 application_name | lag_bytes | has_replay_lag
------------------+-----------+----------------
 replica1         |       184 | t
(1 row)
-- 2.3 s after the write:
replica1=# SELECT * FROM posts WHERE id = 2;
 id |      body
----+----------------
  2 | my second post
(1 row)
```

The primary knew the replica was 184 bytes of WAL behind; the replica really did not show the row until the delay passed. Everything in the next section follows from this one fact: **a read from a replica may return the past.**

## 15.1.5 Consistency Problems Caused by Lag

With asynchronous replicas and read/write splitting, three anomalies appear. Each has a standard remedy.

### Read-your-writes

A user posts a comment (written to the primary), the page reloads (read from a replica), and the comment is **missing**: the user sees their own write vanish. The guarantee that a client always sees its own earlier writes is called **read-your-writes** (or read-after-write) consistency.

Remedies, from simplest to most precise:

1. **Read from the primary** for data the user just changed, or for a short time (for example 5 s) after any write by that user ("session pinning").
2. **Wait for the replica to catch up to the write.** After the write, remember the primary's WAL position (an LSN) as a token. Before reading from a replica, wait until the replica has replayed at least that LSN. If it does not get there within a timeout, read from the primary instead.
3. Use a **synchronous** replica with `remote_apply` (15.1.6), which makes the *commit itself* wait. Correct but expensive: every commit pays the wait, not only the reads that need it.

Remedy 2, as a small Node.js read/write router (using the `pg` library; ran against a real primary and a replica that applies WAL 1 s late):

```js
const { Pool } = require("pg");
const opts = { host: "127.0.0.1", user: "postgres", database: "demo" };
const primary = new Pool({ ...opts, port: 5433 });
const replica = new Pool({ ...opts, port: 5434 });
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Write on the primary. Return the WAL position (LSN) after the commit: a "token" for read-your-writes.
async function write(sql, params) {
  await primary.query(sql, params);
  const { rows } = await primary.query("SELECT pg_current_wal_insert_lsn() AS lsn");
  return rows[0].lsn;
}

// Read from the replica. With a token, first wait until the replica has replayed that position;
// if it has not caught up within timeoutMs, fall back to the primary instead of returning stale data.
async function read(sql, params, { afterLsn = null, timeoutMs = 3000 } = {}) {
  if (afterLsn) {
    const deadline = Date.now() + timeoutMs;
    while (Date.now() < deadline) {
      const { rows } = await replica.query("SELECT pg_last_wal_replay_lsn() >= $1::pg_lsn AS caught_up", [afterLsn]);
      if (rows[0].caught_up) return { from: "replica", rows: (await replica.query(sql, params)).rows };
      await sleep(25);
    }
    return { from: "primary (replica too slow)", rows: (await primary.query(sql, params)).rows };
  }
  return { from: "replica", rows: (await replica.query(sql, params)).rows };
}

async function main() {
  const lsn0 = await write("CREATE TABLE posts (id INTEGER PRIMARY KEY, body TEXT)");
  await read("SELECT 1", [], { afterLsn: lsn0 });                       // wait until the replica has the table

  console.log("replica applies WAL 1 s late (recovery_min_apply_delay = 1s)\n");

  let t = Date.now();
  await write("INSERT INTO posts VALUES ($1, $2)", [1, "hello"]);
  let r = await read("SELECT * FROM posts WHERE id = 1");
  console.log(`1. naive read from the replica right after the write: ${r.from}, rows=${JSON.stringify(r.rows)}   (${Date.now() - t} ms)`);

  t = Date.now();
  const token = await write("INSERT INTO posts VALUES ($1, $2)", [2, "second post"]);
  r = await read("SELECT * FROM posts WHERE id = 2", [], { afterLsn: token });
  console.log(`2. read with the write's LSN token:                  ${r.from}, rows=${JSON.stringify(r.rows)}   (${Date.now() - t} ms, waited for the replica)`);

  t = Date.now();
  const token3 = await write("INSERT INTO posts VALUES ($1, $2)", [3, "third post"]);
  r = await read("SELECT * FROM posts WHERE id = 3", [], { afterLsn: token3, timeoutMs: 200 });
  console.log(`3. same, but we only wait 200 ms:                    ${r.from}, rows=${JSON.stringify(r.rows)}   (${Date.now() - t} ms)`);

  await primary.end(); await replica.end();
}
main();
```

Output:

```text
replica applies WAL 1 s late (recovery_min_apply_delay = 1s)

1. naive read from the replica right after the write: replica, rows=[]   (2 ms)
2. read with the write's LSN token:                  replica, rows=[{"id":2,"body":"second post"}]   (1012 ms, waited for the replica)
3. same, but we only wait 200 ms:                    primary (replica too slow), rows=[{"id":3,"body":"third post"}]   (209 ms)
```

Reading the three cases:

1. A naive replica read right after the write returns **nothing** in 2 ms: the lagging-replica problem.
2. With the LSN token, the read **waited 1012 ms** for the replica to replay the write and then returned the row. It was correct, and it cost the full lag, but only for this read.
3. With a 200 ms patience limit, the router gave up on the replica and **fell back to the primary**: correct again, and the latency is bounded.

`pg_current_wal_insert_lsn()` read right after the commit is at or after the commit's own position, so waiting for it is slightly conservative, never too weak.

### Monotonic reads

A user reads from replica B (up to date) and the next request goes to replica A (behind). The data **goes back in time**: something seen a moment ago has disappeared. The lab reproduces it with two replicas of different lag:

```text
-- 6. 'Time travel': two replicas with different lag. A user reads from replica2, then the next request goes to replica1
primary=# INSERT INTO posts VALUES (4, 'fourth post');
INSERT 0 1
-- request 1 is routed to replica2:
replica2=# SELECT id, body FROM posts WHERE id = 4;
 id |     body
----+-------------
  4 | fourth post
(1 row)
-- request 2 is routed to replica1:
replica1=# SELECT id, body FROM posts WHERE id = 4;
 id | body
----+------
(0 rows)
```

**Remedy:** route each user (or session) to the **same replica every time** (for example by hashing the user id), so that, while the replica is behind, the user at least sees a consistent timeline that only moves forward. If that replica dies, the user is moved and may see a one-time step backwards.

### Consistent prefix reads

If two writes happen in order (a question, then its answer) and are stored on different partitions with different lag, a reader can see the **answer without the question**. Within one primary–replica pair this cannot happen, because the WAL is replayed in order. It appears in sharded systems, where there is no single log; the remedy is to make causally related writes go to the same shard (15.3).

## 15.1.6 Synchronous vs Asynchronous Replication

When does the primary tell the client "committed"?

| Mode | The primary acknowledges a commit when... | Cost | Risk |
| --- | --- | --- | --- |
| **Asynchronous** (default) | its **own** WAL is safely on disk | Fast | If the primary is lost, acknowledged commits that had not yet reached a replica are **lost** |
| **Synchronous** | at least one **replica** has also confirmed | Every commit waits at least one network round trip | If the confirming replica is unavailable, commits **stop** |

In PostgreSQL this is controlled by two settings: `synchronous_standby_names` (which replicas must confirm; empty means asynchronous) and `synchronous_commit` (how far the confirmation must go). The lab measured the commit latency of a one-row insert at each level, with `replica1` as the synchronous standby:

```text
synchronous_commit   waits until...                                  mean ms   min ms   max ms
off                  nothing (not even the local WAL flush)              0.2      0.1      0.5
local                the primary's own WAL is flushed to disk            0.3      0.1      0.7
remote_write         the standby has received and written the WAL        0.5      0.4      0.7
on                   the standby has flushed the WAL to disk             0.4      0.2      0.6
remote_apply         the standby has APPLIED it (visible to reads)    1002.5   1000.7   1002.8
```

| `synchronous_commit` | Meaning | If the primary crashes right after the acknowledgment... |
| --- | --- | --- |
| `off` | Acknowledge before the local WAL is flushed | The last few transactions may be lost (no corruption) |
| `local` | Local WAL flush only; ignore the standby | Lost if the standby never received them |
| `remote_write` | The standby has received the WAL and handed it to its OS | Safe unless the standby's operating system also crashes |
| `on` (default) | The standby has **flushed** the WAL to disk | Safe on the standby |
| `remote_apply` | The standby has **applied** the change | Also **visible to reads** on the standby |

All levels except `remote_apply` finish in well under a millisecond here, because this is loopback: the costs are a disk flush and almost no network. `remote_apply` took the full **1 second** because that is how long the replica was told to delay applying. This is why `remote_apply` gives read-your-writes at the price of waiting for the *slowest* part of the replica.

On a real network the standby adds at least one **round-trip time** (RTT) to every commit: $t_{\text{commit}} \approx t_{\text{local flush}} + \text{RTT} + t_{\text{standby flush}}$. With a standby in another region at $\text{RTT} = 70$ ms, a single connection running one transaction after another can commit at most $\lfloor 1000/70 \rfloor = 14$ transactions per second. Synchronous replication across regions is therefore used sparingly, usually to a nearby standby in the same region.

### When the synchronous standby disappears

With `synchronous_standby_names = 'replica1'`, the primary **refuses to acknowledge a commit that `replica1` has not confirmed**. If `replica1` goes away, writes **block** until it returns (or the setting is changed). The lab stopped `replica1`, started an insert, then looked at what the server was doing and cancelled it from another session:

```text
primary=# SELECT application_name, sync_state FROM pg_stat_replication ORDER BY 1;
 application_name | sync_state
------------------+------------
 replica2         | async
(1 row)
primary=# INSERT INTO ledger (v) VALUES (777);
-- primary's statement is still WAITING (blocked)  [WAL is flushed locally, but the commit cannot be acknowledged without the sync standby]
monitor=# SELECT state, wait_event_type, wait_event, left(query, 36) AS query FROM pg_stat_activity WHERE pid = 3185;
 state  | wait_event_type | wait_event |                query
--------+-----------------+------------+-------------------------------------
 active | IPC             | SyncRep    | INSERT INTO ledger (v) VALUES (777)
(1 row)
monitor=# SELECT pg_cancel_backend(3185);
 pg_cancel_backend
-------------------
 t
(1 row)
INSERT 0 1
WARNING:  canceling wait for synchronous replication due to user request
DETAIL:  The transaction has already committed locally, but might not have been replicated to the standby.
monitor=# SELECT count(*) AS rows_with_v_777 FROM ledger WHERE v = 777;
 rows_with_v_777
-----------------
               1
(1 row)
```

Important details:

- The wait is shown as `wait_event = SyncRep`. The transaction is **already committed locally**: after cancelling the wait, the row is visible on the primary, but the warning says the standby may not have it. **A cancelled wait is a decision to continue without the guarantee.**
- `statement_timeout = '2s'` did **not** end this wait. In a first attempt with exactly this setup and a 2-second statement timeout, the insert stayed blocked far beyond 2 seconds (the script had to be killed). PostgreSQL stops the statement timer before it starts the commit, and the wait for the standby happens inside the commit. A stuck commit therefore needs its own monitoring (`wait_event = SyncRep`).
- The practical fix for "one standby failing halts all writes" is **quorum** configuration: `synchronous_standby_names = 'ANY 1 (replica1, replica2)'` means any one of the two is enough, so a single failure does not block commits. `FIRST 1 (replica1, replica2)` means "prefer `replica1`; use `replica2` only if it is down".

## 15.1.7 Failover

**Failover** is promoting a replica to be the new primary when the old primary fails. It involves four steps, and every one of them is a place where things go wrong:

```text
   1. DETECT     the primary is down (or unreachable: these look identical from outside)
   2. DECIDE     pick the replica that has the most data; make sure exactly one is chosen
   3. PROMOTE    the chosen replica stops replaying and starts accepting writes
   4. REDIRECT   clients (and the other replicas) are pointed at the new primary
```

Two numbers define what a failover costs the business:

- **RTO** (recovery time objective): how long the service may be unavailable.
- **RPO** (recovery point objective): how much recent data may be lost. RPO $= 0$ means "none".

### Data loss with asynchronous replication

The lab cut the network between primary and standby (a partition), let a client write a payment, then killed the primary and promoted the standby:

```text
primary=# INSERT INTO payments VALUES (1, 'before the partition');
INSERT 0 1
ops=# SELECT application_name, state, sync_state FROM pg_stat_replication;
 application_name |   state   | sync_state
------------------+-----------+------------
 fs               | streaming | async
(1 row)

-- network partition: the primary can no longer reach the standby
ops=# SELECT count(*) AS replicas_connected FROM pg_stat_replication;
 replicas_connected
--------------------
                  0
(1 row)

-- a client writes to the primary (async replication)
primary=# INSERT INTO payments VALUES (2, 'paid 500 - acknowledged to the client');
INSERT 0 1
-- the client received 'INSERT 0 1': the payment is confirmed to the customer
-- the primary's machine dies (kill -9)

-- failover: promote the standby and look at what the new primary has
-- fs promoted
new primary=# SELECT pg_is_in_recovery() AS still_a_replica;
 still_a_replica
-----------------
 f
(1 row)
new primary=# SELECT * FROM payments ORDER BY id;
 id |         note
----+----------------------
  1 | before the partition
(1 row)
```

The client received `INSERT 0 1`: the customer was told "paid". The new primary **does not have the row**. The acknowledged payment is gone. This is the cost of asynchronous replication: **RPO > 0**. (Here the partition made the loss certain; in real life the loss is whatever was in flight at the moment of failure.)

### Synchronous replication: no acknowledged data is lost

Same experiment with `synchronous_standby_names = 'fs'`:

```text
primary=# INSERT INTO payments VALUES (1, 'before the partition');
INSERT 0 1
ops=# SELECT application_name, state, sync_state FROM pg_stat_replication;
 application_name |   state   | sync_state
------------------+-----------+------------
 fs               | streaming | sync
(1 row)

-- network partition: the primary can no longer reach the standby
ops=# SELECT count(*) AS replicas_connected FROM pg_stat_replication;
 replicas_connected
--------------------
                  0
(1 row)

-- a client writes to the primary (sync replication)
primary=# INSERT INTO payments VALUES (2, 'paid 500 - never acknowledged');
-- primary's statement is still WAITING (blocked)  [the commit is held back until the standby confirms]
-- the primary's machine dies (kill -9)
ERROR:  consuming input failed: server closed the connection unexpectedly
 This probably means the server terminated abnormally
 before or while processing the request.

-- failover: promote the standby and look at what the new primary has
-- fs promoted
new primary=# SELECT pg_is_in_recovery() AS still_a_replica;
 still_a_replica
-----------------
 f
(1 row)
new primary=# SELECT * FROM payments ORDER BY id;
 id |         note
----+----------------------
  1 | before the partition
(1 row)
```

The insert **never returned**: the commit was held back waiting for the standby, and then the connection died. The new primary does not have the row, and **nobody was told it was saved**. RPO is 0 *for acknowledged commits*.

One subtlety: the client got an *error*, not a clear "failed". It cannot know whether the transaction committed. If the old primary had been restarted instead of replaced, the row would have appeared (it had been committed locally; see the `already committed locally` warning above). Synchronous replication guarantees "**acknowledged ⇒ on the standby**". It does not guarantee "unacknowledged ⇒ not committed". Applications must treat a connection error during commit as **unknown outcome** and check (or use an idempotency key, a unique id that lets the server recognize a repeated request) before retrying.

### Split brain

If the old primary was only *unreachable* (a network partition) and not dead, then after promotion **two servers believe they are primary** and both accept writes. The data diverges and cannot be merged automatically. This is **split brain**. Defenses:

- **Fencing**: make sure the old primary is truly stopped or cut off from clients and storage (the technique is often called *STONITH*, "shoot the other node in the head") **before** promoting.
- **A single authority** decides who is leader, using a consensus system with majority voting (15.4.5, and doc 47). The old leader, finding it can no longer reach a majority, must step down.
- Never automatically promote based on a single health check from one place.

When the old primary returns, it cannot simply rejoin as a replica: it may contain writes the new primary never saw. It must be rebuilt from the new primary, or rewound with `pg_rewind`, which undoes the diverging changes.

Production systems do not do this by hand: tools such as Patroni, or managed cloud databases, automate detection, election, promotion and redirection.

## 15.1.8 A Replica Is Not a Backup

Replication copies **everything the primary does**, including mistakes. The lab dropped a table on the primary and looked at a replica:

```text
-- 7. A replica is not a backup: a mistake replicates
replica1=# ALTER SYSTEM RESET recovery_min_apply_delay;
ALTER SYSTEM
primary=# DROP TABLE posts;
DROP TABLE
replica2=# SELECT * FROM posts;
ERROR:  relation "posts" does not exist
```

The replica applied the `DROP TABLE` within a fraction of a second. Replication protects against **hardware failure**; it does not protect against **human error, bugs, or malicious deletion**. Use real backups plus **point-in-time recovery** (restore a base backup, then replay archived WAL up to just before the mistake). A **delayed replica** (`recovery_min_apply_delay = '1h'`, the same setting used above) gives a window to stop replay before a bad change arrives, but it is a convenience and not a replacement for backups.

## 15.1.9 Other Replication Topologies (Preview)

Single-leader replication has one write point. **Multi-leader** (several nodes accept writes, with conflict resolution) and **leaderless** (any node accepts writes, reads and writes use quorums) designs trade simplicity for write availability across regions. They are covered in doc 34.

---

# 15.2 Partitioning

## 15.2.1 What Partitioning Is

**Partitioning** splits **one logical table into several smaller physical tables** (partitions) according to a rule on the data. Queries and inserts still use the single table name; the database decides which partition holds each row.

```text
   SELECT ... FROM events WHERE created_at = '2026-03-05'
                    │
                    ▼
          ┌──────────────────────────────┐
          │  events  (logical table)     │
          └──┬──────┬──────┬──────┬──────┘
             ▼      ▼      ▼      ▼
          events  events  events  events        physical tables (files on disk)
          _01     _02     _03     _04   ...
                           ▲
                           └─ the only one this query needs to read
```

Partitioning vs sharding, which are often confused:

| | Partitioning (15.2) | Sharding (15.3) |
| --- | --- | --- |
| Where the pieces live | **Same server** | **Different servers** |
| Main benefit | Faster maintenance, pruning, cheap deletion of old data | Scale writes and storage beyond one machine |
| Application sees | One table, no change | Must know (or a router must know) which shard holds the data |
| Transactions and joins | Normal, fully supported | Hard across shards (15.3.7) |

There are two directions in which a table can be cut:

- **Horizontal partitioning**: split by **rows** (each partition has all columns, some rows). 15.2.2.
- **Vertical partitioning**: split by **columns** (each piece has some columns, all rows). 15.2.3.

## 15.2.2 Horizontal Partitioning

### Range partitioning

Each partition holds a **contiguous range** of the partition key. The classic key is a date, so that each month (or day) is a partition:

```text
demo=# CREATE TABLE events (
    id         BIGINT GENERATED ALWAYS AS IDENTITY,
    created_at DATE NOT NULL,
    user_id    INTEGER NOT NULL,
    payload    TEXT,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);
CREATE TABLE
demo=# CREATE TABLE events_2026_01 PARTITION OF events FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE
-- (events_2026_02 .. events_2026_06 created the same way)
```

Notes on the definition:

- `PARTITION BY RANGE (created_at)` makes `events` a *partitioned table*: it stores no rows itself.
- `FOR VALUES FROM ('2026-01-01') TO ('2026-02-01')`: the lower bound is **inclusive**, the upper bound is **exclusive**, so consecutive months tile the timeline with no gap and no overlap.
- The primary key is `(id, created_at)`, not just `id`. This is not optional (see "Unique constraints" below).

The lab inserted 600,000 events spread over six months. `tableoid` is a hidden column naming the physical table a row came from, which shows where each row actually went:

```text
-- 1. Where did the rows go? (tableoid names the physical partition holding each row)
demo=# SELECT tableoid::regclass AS partition, count(*) AS row_count, min(created_at) AS first_day, max(created_at) AS last_day FROM events GROUP BY 1 ORDER BY 1;
   partition    | row_count | first_day  |  last_day
----------------+-----------+------------+------------
 events_2026_01 |    102764 | 2026-01-01 | 2026-01-31
 events_2026_02 |     92820 | 2026-02-01 | 2026-02-28
 events_2026_03 |    102765 | 2026-03-01 | 2026-03-31
 events_2026_04 |     99450 | 2026-04-01 | 2026-04-30
 events_2026_05 |    102765 | 2026-05-01 | 2026-05-31
 events_2026_06 |     99436 | 2026-06-01 | 2026-06-30
(6 rows)
```

### Partition pruning

**Partition pruning** is the planner skipping partitions that cannot contain matching rows. If a query filters on the partition key, only the relevant partitions are read:

```text
-- 2. Partition pruning: a query on the partition key touches only the partitions that can match
demo=# EXPLAIN (COSTS OFF) SELECT count(*) FROM events WHERE created_at >= '2026-03-05' AND created_at < '2026-03-10';
                                         QUERY PLAN
--------------------------------------------------------------------------------------------
 Aggregate
   ->  Seq Scan on events_2026_03 events
         Filter: ((created_at >= '2026-03-05'::date) AND (created_at < '2026-03-10'::date))
(3 rows)
```

The plan reads **only `events_2026_03`**. With $P$ equally sized partitions, a filter that selects one partition reads about $1/P$ of the table: $1/6 \approx 17\%$ here, and $1/365$ with daily partitions over a year.

The benefit exists **only when the query mentions the partition key**. A query on another column must visit every partition:

```text
-- ...but a query that does not mention the partition key must look in every partition
demo=# EXPLAIN (COSTS OFF) SELECT count(*) FROM events WHERE user_id = 42;
                              QUERY PLAN
----------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Append
                     ->  Parallel Seq Scan on events_2026_03 events_3
                           Filter: (user_id = 42)
                     ->  Parallel Seq Scan on events_2026_05 events_5
                           Filter: (user_id = 42)
                     ->  Parallel Seq Scan on events_2026_01 events_1
                           Filter: (user_id = 42)
                     ->  Parallel Seq Scan on events_2026_04 events_4
                           Filter: (user_id = 42)
                     ->  Parallel Seq Scan on events_2026_06 events_6
                           Filter: (user_id = 42)
                     ->  Parallel Seq Scan on events_2026_02 events_2
                           Filter: (user_id = 42)
(17 rows)
```

All six partitions appear in the plan (the `Parallel Append` node). This is no worse than one big table, but it is also no better: partitioning on `created_at` does not help queries on `user_id`. **Choose the partition key from the filters your important queries actually use.**

### A row must belong to some partition

```text
-- 3. A row that belongs to no partition is rejected
demo=# INSERT INTO events (created_at, user_id) VALUES ('2027-01-15', 1);
ERROR:  no partition of relation "events" found for row
DETAIL:  Partition key of the failing row contains (created_at) = (2027-01-15).
```

An insert whose key falls outside every defined range **fails**. Two ways to handle this: create partitions ahead of time with a scheduled job (the extension `pg_partman` automates this), and/or define a `DEFAULT` partition to catch everything else (shown under list partitioning below). A missed "create next month's partition" job otherwise becomes an outage on the first day of the month.

### Unique constraints must include the partition key

```text
-- 4. A unique constraint must include the partition key (each partition enforces uniqueness only inside itself)
demo=# ALTER TABLE events ADD CONSTRAINT one_event_per_user UNIQUE (user_id);
ERROR:  unique constraint on partitioned table must include all partitioning columns
DETAIL:  UNIQUE constraint on table "events" lacks column "created_at" which is part of the partition key.
```

Each partition has its own indexes, and PostgreSQL has no single index spanning all partitions. A unique index per partition can only guarantee uniqueness **inside** that partition. A rule that is only enforced per partition is not a unique constraint, so PostgreSQL requires every `PRIMARY KEY` and `UNIQUE` constraint to include the partition key, where it can be checked locally. If you need `user_id` to be globally unique, partitioning by date is the wrong layout for that table, or the uniqueness must be enforced elsewhere (a separate lookup table, or the application). The same limitation shows up again, more strongly, in sharding (15.3.6).

### Retention: dropping old data is nearly free

This is often the best reason to partition. Deleting a month of rows from a normal table must find every row, write a delete marker for each, and write each deletion to the WAL, leaving dead row versions that `VACUUM` must clean up later (doc 14). Dropping a partition removes a file. The lab compared the two on the same 600,000 rows:

```text
-- 5. Retention: removing January. DELETE from a normal table vs DROP of a partition (same 600,000 rows)
demo=# DELETE FROM events_flat WHERE created_at < '2026-02-01';
DELETE 102764
demo=# DROP TABLE events_2026_01;
DROP TABLE
-- DELETE of one month from the single table:     59.4 ms   |   DROP of the January partition:    3.0 ms
demo=# SELECT count(*) AS rows_left FROM events;
 rows_left
-----------
    497236
(1 row)
```

$$\text{DELETE: } O(\text{rows deleted}) \qquad \text{DROP PARTITION: } O(1)$$

The 59.4 ms vs 3.0 ms difference here would be minutes vs milliseconds on billions of rows, and the `DELETE` additionally leaves bloat behind. Related operations: `ALTER TABLE ... DETACH PARTITION` (turn a partition into a standalone table, for example to archive it, and optionally `CONCURRENTLY` without blocking queries) and `ATTACH PARTITION` (the reverse, which is how bulk-loaded data is added quickly).

### Hash partitioning

When no natural range exists, **hash partitioning** assigns a row to partition $h(\text{key}) \bmod M$ (PostgreSQL spells it `MODULUS M, REMAINDER r`). It spreads rows evenly and prunes on equality:

```text
-- 6. Hash partitioning spreads rows evenly by a key (4 partitions)
demo=# SELECT tableoid::regclass AS partition, count(*) FROM sessions GROUP BY 1 ORDER BY 1;
  partition  | count
-------------+-------
 sessions_h0 | 25126
 sessions_h1 | 24978
 sessions_h2 | 24971
 sessions_h3 | 24925
(4 rows)
demo=# EXPLAIN (COSTS OFF) SELECT * FROM sessions WHERE user_id = 12345;
                         QUERY PLAN
-----------------------------------------------------------
 Index Scan using sessions_h0_pkey on sessions_h0 sessions
   Index Cond: (user_id = 12345)
(2 rows)
```

The four partitions hold 25126, 24978, 24971 and 24925 rows (ideal: 25,000 each), and a lookup by `user_id` goes to one partition (`sessions_h0`). Hash partitioning **cannot prune range predicates** (`user_id BETWEEN 100 AND 200` touches every partition), and it has no cheap "drop the oldest" operation.

### List partitioning

**List partitioning** assigns rows by explicit values of a category column, useful for regions, tenants, or status. A `DEFAULT` partition catches values nobody listed:

```text
-- 7. List partitioning by a category
demo=# SELECT tableoid::regclass AS partition, count(*) FROM customers GROUP BY 1 ORDER BY 1;
    partition    | count
-----------------+-------
 customers_in    |     2
 customers_eu    |     2
 customers_other |     1
(3 rows)
```

### Choosing a method

| Method | Best when | Prunes | Typical key | Weak spot |
| --- | --- | --- | --- | --- |
| **Range** | Time series, logs, events, anything you expire by age | Equality and ranges | `created_at` | Newest partition takes all the writes (hot partition); partitions must be created ahead |
| **List** | Few, known categories | Equality, `IN` | `region`, `tenant_id` | Uneven sizes; new values need a partition or `DEFAULT` |
| **Hash** | Even spread, lookups by one key | Equality only | `user_id` | No range pruning, no cheap deletion |

### When partitioning is worth it, and when it is not

Worth it: the table is large (rule of thumb: bigger than the server's RAM), queries usually filter on one key, and you need cheap deletion of old data or faster maintenance (`VACUUM`, index builds work per partition).

Not worth it: small tables (the planner pays an extra cost per partition), queries that mostly do not use the key, and **too many partitions** (every partition is separate files and planning work; thousands of partitions slow planning). Partitioning is also **not a substitute for an index**: a query that filters on the key and a non-key column still wants an index inside the partition.

## 15.2.3 Vertical Partitioning

**Vertical partitioning** splits a table by **columns**: frequently used, small columns stay in one table ("hot"), rarely used or large columns move to another ("cold"). Both keep the same primary key and are joined when both parts are needed.

Why it helps comes straight from how storage works (doc 12): a table is read in **8 kB pages**, and every page read brings in *whole rows*. If each row is large because it carries a big body column, only a few rows fit in a page, and a query that needs only two small columns still has to read all those pages.

The lab stored the same 100,000 articles two ways: one wide table, and a hot table (`id, title, views`) plus a body table (`id, body`). The body text is 1,280 characters per row; text values this small are stored **inline** in the row (PostgreSQL moves a value out of the row only when the row grows beyond about 2 kB; this automatic out-of-line storage is called TOAST):

```text
-- 1. Same 100,000 articles, stored two ways
demo=# SELECT relname AS table_name, pg_size_pretty(pg_relation_size(oid)) AS size, relpages AS pages, reltuples::int AS rows,
         round(reltuples / relpages) AS rows_per_page
         FROM pg_class WHERE relname IN ('articles_wide', 'articles_hot', 'articles_body') ORDER BY relname;
   table_name  |   size  | pages |  rows  | rows_per_page
---------------+---------+-------+--------+---------------
 articles_body | 131 MB  | 16704 | 100000 |           6.0
 articles_hot  | 5120 kB |   640 | 100000 |         156.0
 articles_wide | 130 MB  | 16667 | 100000 |           6.0
(3 rows)

-- 2. 'Top-level' query that needs only id, title and views: SELECT sum(views)
articles_wide  best of 4 runs:    21.4 ms   buffers: hit=13442 read=3225 written=32
articles_hot   best of 4 runs:     5.9 ms   buffers: hit=640

-- 3. Page view that needs the body: a join on the primary key for ONE article (the price of the split)
articles_wide  best of 4 runs:   0.016 ms   buffers: hit=3
hot + body    best of 4 runs:   0.021 ms   buffers: hit=6
```

Reading the result:

- **Rows per page.** The wide table fits 6 rows in a page, so 100,000 rows need $\lceil 100000 / 6 \rceil \approx 16{,}667$ pages (130 MB). The hot table fits 156 rows per page, so it needs only $\approx 640$ pages (5 MB), **26 times fewer**.
- **`SELECT sum(views)`** (touches only the small columns) read all 16,667 buffers (`hit=13442 read=3225`) from the wide table and just 640 (all in memory) from the hot one: **21.4 ms vs 5.9 ms**. The hot table is also small enough to stay cached permanently.
- **The price of the split.** Fetching one article *with* its body needs a join: 6 buffers instead of 3 and 0.021 ms instead of 0.016 ms. For a single primary-key lookup the cost is negligible; for a query returning thousands of full articles it is a join per row.
- The queries ran with parallel workers disabled (`max_parallel_workers_per_gather = 0`) so the comparison is about pages read, not about how many workers helped.

Use vertical partitioning when a table has **a small set of hot columns read by many queries** and **large or rarely read columns** (long text, JSON documents, images, audit data) that are *not already* moved out-of-line automatically. If the large values are big enough to be TOASTed, PostgreSQL already does this separation for you and a manual split gains much less. Also consider simply creating an index on the hot columns, which allows the same query to be answered from a compact index structure (an index-only scan).

> **Functional partitioning** is the same idea one level up: put *whole tables or features* on different servers (users on one database, orders on another, search events on a third). It is the first, simplest step of scaling out and is sometimes called vertical sharding. Each database keeps its own full transactions; only joins and transactions *between* those databases become application-level work.

---

# 15.3 Sharding

## 15.3.1 What Sharding Is and Why

**Sharding** (horizontal partitioning *across servers*) splits the data into **shards**; each shard lives on a different server and holds a **different subset of the rows**. Unlike replication, no server has all the data, so both the **storage** and the **write load** are divided.

```text
                          ┌────────────► shard 0  (users A–F)   own primary (+ its replicas)
   Application ──►  ROUTER ├────────────► shard 1  (users G–M)   own primary (+ its replicas)
                   "which  ├────────────► shard 2  (users N–S)   own primary (+ its replicas)
                   shard?" └────────────► shard 3  (users T–Z)   own primary (+ its replicas)
```

Each shard is normally itself a replicated primary–replica group (15.1), so sharding and replication are combined: replication for availability, sharding for capacity.

**What sharding costs**, and why it is the last resort:

- A query that does not say which shard it needs must ask **all** shards (15.3.5).
- **Joins** across shards, **foreign keys** across shards, and **unique constraints** across shards are no longer database features (15.3.6).
- **Transactions** touching several shards need distributed coordination (15.3.7, 15.4.4).
- Adding a server means **moving data** (15.3.8).
- Operations multiply: backups, schema changes and monitoring are per shard.

## 15.3.2 Choosing the Shard Key

The **shard key** is the column (or columns) whose value decides which shard a row lives on. It is the most important and least reversible decision in a sharded design. A good key:

1. **High cardinality**: many distinct values, so data can be spread finely. A boolean or a country code cannot spread over 100 shards.
2. **Even distribution** of both data volume and traffic (15.3.4).
3. **Present in most queries**, so most queries touch one shard.
4. **Never (or rarely) changes**: changing a row's key means moving the row to another shard.
5. Keeps **related data together**: rows that are read or updated together should share a shard (see co-location, 15.3.6).

| Candidate | Verdict |
| --- | --- |
| `user_id` in a consumer app | Good: queries are almost always "for this user"; high cardinality |
| `tenant_id` in a B2B SaaS app | Good for isolation and co-location; risk: one huge tenant becomes a hot shard |
| `order_id` for an orders table | Even spread, but "all orders of this customer" becomes scatter-gather; consider `customer_id` |
| `country` | Bad: few values, very uneven |
| `created_at` (timestamp) | Bad as a range key: all new writes go to the newest shard (15.3.3) |
| `is_active` (boolean) | Bad: two values |

## 15.3.3 Sharding Strategies

### Range sharding

Each shard owns a **contiguous range of key values** (users `A–F`, ids `0–249,999`, and so on). It makes **range queries efficient**, because a contiguous range lives on one or a few shards. Its weakness is the **hot spot with ever-increasing keys**. The lab simulated 100,000 newest inserts into four range shards of 250,000 ids each, versus choosing the shard by a hash of the id:

```text
== 2. Range-based sharding with an ever-increasing key (auto-increment id or timestamp) ==
newest 100,000 inserts, 4 range shards of 250,000 ids each: {0: 0, 1: 0, 2: 0, 3: 100000}  -> every write lands on the last shard
the same inserts with the shard chosen by hash(id) % 4        : {0: 25150, 1: 25144, 2: 24813, 3: 24893}
but a range query for ids 400000..449999: range sharding contacts 1 shard(s), hash sharding contacts 4 shards
```

Every one of the 100,000 new rows went to shard 3: the other three shards sit idle while one takes the entire write load, which defeats the purpose of sharding. The cost of the hash alternative is also visible in the last line: a range query that range sharding answers from **one shard** must go to **all four** with hash sharding.

### Hash sharding: `hash(key) mod N`

Compute `shard = hash(key) mod N`. It spreads data and traffic evenly and needs no directory, but there is a trap: **changing $N$ moves almost everything**.

A key stays on its shard after $N \to N+1$ only if $h \bmod N = h \bmod (N+1)$. Because $N$ and $N+1$ share no factor, the pair of remainders $(h \bmod N,\ h \bmod (N+1))$ cycles through all $N(N+1)$ combinations equally often over each period of $N(N+1)$ consecutive hash values (Chinese Remainder Theorem). Exactly $N$ of those combinations have equal remainders, so:

$$P(\text{key stays}) = \frac{N}{N(N+1)} = \frac{1}{N+1} \qquad\Longrightarrow\qquad P(\text{key moves}) = \frac{N}{N+1}$$

Going from 4 to 5 servers moves $80\%$ of all data; from 9 to 10 moves $90\%$. The correct number to move is only $1/(N+1)$ (the new server's fair share). The next two strategies achieve it.

### Directory-based sharding with many small logical shards

Decouple "which shard is this key in" from "which server holds that shard":

1. Fix a **large, constant number of logical shards**, e.g. 64 (or 1,024), chosen once: `logical = hash(key) mod 64`. This never changes, so a key's logical shard never changes.
2. Keep a small **directory** (a lookup table): logical shard $\to$ physical server.
3. To add a server, **reassign some logical shards** to it and copy only those.

The lab ran 64 logical shards on 3 servers, then added a fourth:

```text
== 3. Many small logical shards + a directory: adding a 4th server ==
logical shards per server before: [22, 21, 21]
logical shards per server after : [16, 16, 16, 16] (16 logical shards were copied to the new server)
keys that must move: 25113 of 100000 (25.11%)   vs hash(key) mod N going from 3 to 4 servers: 75078 (75.08%)
```

Only the 16 logical shards given to the new server moved: **25.11%** of keys (the ideal $1/4 = 25\%$) instead of the **75.08%** that `mod N` would move going from 3 to 4. The cost: a directory that every router must read, and that must itself be highly available and consistent (it is small, so it is usually kept in a consensus-based store, 15.4.5). This is the approach of Redis Cluster (16,384 "hash slots"), Elasticsearch (primary shard count fixed at index creation) and many others.

### Consistent hashing

**Consistent hashing** achieves the same without a directory. Imagine the hash space $[0, 2^{64})$ bent into a **ring**:

```text
                       0 / 2^64
                         ●────────────── position of a key's hash
                  B·2 ╱     ╲ A·1
                    ●         ●
         C·1 ●                   ● B·1          · = a point (a virtual node); letter = which server owns it
                    ●         ●                 A key is owned by the FIRST point
                  A·2 ╲     ╱ C·2               found going clockwise from the key's position
                         ●
```

- Each server is hashed to one or more **points** on the ring (`hash("node-A#0")`, `hash("node-A#1")`, …). With $V$ points per server these are called **virtual nodes** (vnodes).
- A key is hashed to a position and belongs to the **first point at or after it, going clockwise** (wrapping past the end).
- **Adding a server** adds new points. Each new point takes over only the arc between itself and the previous point, so keys move **only to the new server**, and only about $1/(N+1)$ of them.
- **Removing a server** hands only *its* keys to the remaining servers.

Lookup is a **binary search** over the sorted points, $O(\log(NV))$. The same program in four languages (the hash is FNV-1a 64-bit followed by the *splitmix64* finalizer, so that similar keys such as `user:1` and `user:2` land far apart; `h ^= h >> 30` and friends mix the bits):

**Python**

```python
import bisect
from math import sqrt

MASK = (1 << 64) - 1

def hash64(text):
    """FNV-1a (64-bit) followed by the splitmix64 finalizer, so that similar keys ('user:1', 'user:2') spread out."""
    h = 0xcbf29ce484222325
    for byte in text.encode():
        h ^= byte
        h = (h * 0x100000001b3) & MASK
    h ^= h >> 30; h = (h * 0xbf58476d1ce4e5b9) & MASK
    h ^= h >> 27; h = (h * 0x94d049bb133111eb) & MASK
    h ^= h >> 31
    return h

def build_ring(labels, vnodes):
    """Every server owns `vnodes` points on a circle of 2^64 positions; returns (sorted positions, owner index per position)."""
    points = sorted((hash64(f"{label}#{i}"), idx) for idx, label in enumerate(labels) for i in range(vnodes))
    return [p for p, _ in points], [o for _, o in points]

def owner_of(ring, h):
    positions, owners = ring
    i = bisect.bisect_left(positions, h)          # first point at or after the key's position
    return owners[i % len(owners)]                # past the last point: wrap around to the first

def pct(part, whole):
    return f"{100 * part / whole:.2f}%"

NAMES = ["node-A", "node-B", "node-C", "node-D", "node-E"]
NKEYS = 100000
hashes = [hash64(f"user:{i}") for i in range(NKEYS)]

print("== 1. Growing from 4 to 5 servers: how many keys change servers? ==")
moved_mod = 0
for h in hashes:
    if h % 4 != h % 5:
        moved_mod += 1
print(f"hash(key) mod N      : {moved_mod:6d} of {NKEYS} keys move ({pct(moved_mod, NKEYS)})   theory N/(N+1) = 80.00%")
old, new = build_ring(NAMES[:4], 200), build_ring(NAMES[:5], 200)
moved_ring = to_new = 0
for h in hashes:
    a, b = owner_of(old, h), owner_of(new, h)
    if a != b:
        moved_ring += 1
        if b == 4:
            to_new += 1
print(f"consistent hashing   : {moved_ring:6d} of {NKEYS} keys move ({pct(moved_ring, NKEYS)})   theory 1/(N+1) = 20.00%")
print(f"  ...of which moved to the new server node-E: {to_new} (every moved key went to the newcomer)")

print("\n== 2. Load balance with 5 servers vs virtual nodes per server ==")
print("(100000 keys, ideal share 20.00%; every row averages 20 independently salted rings, because one ring of 5 servers is too noisy to read)")
print("vnodes   avg std-dev/mean   theory sqrt((N-1)/(N*V+1))   avg max/ideal")
N = len(NAMES)
for v in (1, 10, 100, 1000):
    cv_total = max_total = 0.0
    for seed in range(20):
        ring = build_ring([f"{n}@{seed}" for n in NAMES], v)
        counts = [0] * N
        for h in hashes:
            counts[owner_of(ring, h)] += 1
        mean = NKEYS / N
        var = 0.0
        biggest = 0
        for c in counts:
            var += (c - mean) * (c - mean)
            biggest = max(biggest, c)
        cv_total += sqrt(var / N) / mean
        max_total += biggest / mean
    print(f"{v:6d}   {cv_total / 20:16.3f}   {sqrt((N - 1) / (N * v + 1)):26.3f}   {max_total / 20:13.2f}")

print("\n== 3. Removing node-C from 5 servers (200 vnodes each) ==")
names4 = [n for n in NAMES if n != "node-C"]
five, four = build_ring(NAMES, 200), build_ring(names4, 200)
owned_by_c = moved = 0
for h in hashes:
    a, b = NAMES[owner_of(five, h)], names4[owner_of(four, h)]
    if a == "node-C":
        owned_by_c += 1
    if a != b:
        moved += 1
print(f"keys owned by node-C: {owned_by_c}   keys that moved after removing it: {moved}   (equal: {owned_by_c == moved})")
```

**JavaScript** (Node.js; `BigInt` is needed because JavaScript numbers are 53-bit floating point, so 64-bit arithmetic would silently lose bits)

```js
const MASK = (1n << 64n) - 1n;

function hash64(text) {
  // FNV-1a (64-bit) followed by the splitmix64 finalizer, so that similar keys ('user:1', 'user:2') spread out.
  let h = 0xcbf29ce484222325n;
  for (const byte of Buffer.from(text, "utf8")) {
    h ^= BigInt(byte);
    h = (h * 0x100000001b3n) & MASK;
  }
  h ^= h >> 30n; h = (h * 0xbf58476d1ce4e5b9n) & MASK;
  h ^= h >> 27n; h = (h * 0x94d049bb133111ebn) & MASK;
  h ^= h >> 31n;
  return h;
}

// Every server owns `vnodes` points on a circle of 2^64 positions; returns sorted positions and the owner index per position.
function buildRing(labels, vnodes) {
  const points = [];
  labels.forEach((label, idx) => { for (let i = 0; i < vnodes; i++) points.push([hash64(`${label}#${i}`), idx]); });
  points.sort((a, b) => (a[0] < b[0] ? -1 : a[0] > b[0] ? 1 : a[1] - b[1]));
  return { positions: points.map((p) => p[0]), owners: points.map((p) => p[1]) };
}

function ownerOf(ring, h) {
  let lo = 0, hi = ring.positions.length;           // lower bound: first point at or after the key's position
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (ring.positions[mid] < h) lo = mid + 1; else hi = mid;
  }
  return ring.owners[lo % ring.owners.length];       // past the last point: wrap around to the first
}

const pct = (part, whole) => `${((100 * part) / whole).toFixed(2)}%`;
const NAMES = ["node-A", "node-B", "node-C", "node-D", "node-E"];
const NKEYS = 100000;
const hashes = Array.from({ length: NKEYS }, (_, i) => hash64(`user:${i}`));

console.log("== 1. Growing from 4 to 5 servers: how many keys change servers? ==");
let movedMod = 0;
for (const h of hashes) if (h % 4n !== h % 5n) movedMod++;
console.log(`hash(key) mod N      : ${String(movedMod).padStart(6)} of ${NKEYS} keys move (${pct(movedMod, NKEYS)})   theory N/(N+1) = 80.00%`);
const oldRing = buildRing(NAMES.slice(0, 4), 200), newRing = buildRing(NAMES.slice(0, 5), 200);
let movedRing = 0, toNew = 0;
for (const h of hashes) {
  const a = ownerOf(oldRing, h), b = ownerOf(newRing, h);
  if (a !== b) { movedRing++; if (b === 4) toNew++; }
}
console.log(`consistent hashing   : ${String(movedRing).padStart(6)} of ${NKEYS} keys move (${pct(movedRing, NKEYS)})   theory 1/(N+1) = 20.00%`);
console.log(`  ...of which moved to the new server node-E: ${toNew} (every moved key went to the newcomer)`);

console.log("\n== 2. Load balance with 5 servers vs virtual nodes per server ==");
console.log("(100000 keys, ideal share 20.00%; every row averages 20 independently salted rings, because one ring of 5 servers is too noisy to read)");
console.log("vnodes   avg std-dev/mean   theory sqrt((N-1)/(N*V+1))   avg max/ideal");
const N = NAMES.length;
for (const v of [1, 10, 100, 1000]) {
  let cvTotal = 0, maxTotal = 0;
  for (let seed = 0; seed < 20; seed++) {
    const ring = buildRing(NAMES.map((n) => `${n}@${seed}`), v);
    const counts = new Array(N).fill(0);
    for (const h of hashes) counts[ownerOf(ring, h)]++;
    const mean = NKEYS / N;
    let variance = 0, biggest = 0;
    for (const c of counts) { variance += (c - mean) * (c - mean); biggest = Math.max(biggest, c); }
    cvTotal += Math.sqrt(variance / N) / mean;
    maxTotal += biggest / mean;
  }
  console.log(`${String(v).padStart(6)}   ${(cvTotal / 20).toFixed(3).padStart(16)}   ${Math.sqrt((N - 1) / (N * v + 1)).toFixed(3).padStart(26)}   ${(maxTotal / 20).toFixed(2).padStart(13)}`);
}

console.log("\n== 3. Removing node-C from 5 servers (200 vnodes each) ==");
const names4 = NAMES.filter((n) => n !== "node-C");
const five = buildRing(NAMES, 200), four = buildRing(names4, 200);
let ownedByC = 0, moved = 0;
for (const h of hashes) {
  const a = NAMES[ownerOf(five, h)], b = names4[ownerOf(four, h)];
  if (a === "node-C") ownedByC++;
  if (a !== b) moved++;
}
console.log(`keys owned by node-C: ${ownedByC}   keys that moved after removing it: ${moved}   (equal: ${ownedByC === moved ? "True" : "False"})`);
```

**C++** (compile: `g++ -O2 -std=c++17 ring.cpp -o ring_cpp`; unsigned overflow in C and C++ is defined to wrap modulo $2^{64}$, which is exactly what the hash needs)

```cpp
#include <algorithm>
#include <cmath>
#include <cstdint>
#include <cstdio>
#include <string>
#include <utility>
#include <vector>

// FNV-1a (64-bit) followed by the splitmix64 finalizer, so that similar keys ("user:1", "user:2") spread out.
uint64_t hash64(const std::string& text) {
    uint64_t h = 0xcbf29ce484222325ULL;
    for (unsigned char byte : text) { h ^= byte; h *= 0x100000001b3ULL; }      // unsigned overflow wraps modulo 2^64
    h ^= h >> 30; h *= 0xbf58476d1ce4e5b9ULL;
    h ^= h >> 27; h *= 0x94d049bb133111ebULL;
    h ^= h >> 31;
    return h;
}

struct Ring {
    std::vector<uint64_t> positions;   // sorted points on the circle of 2^64 positions
    std::vector<int> owners;           // owners[i] = index of the server that owns positions[i]

    Ring(const std::vector<std::string>& labels, int vnodes) {
        std::vector<std::pair<uint64_t, int>> points;
        for (size_t idx = 0; idx < labels.size(); ++idx)
            for (int i = 0; i < vnodes; ++i)
                points.emplace_back(hash64(labels[idx] + "#" + std::to_string(i)), static_cast<int>(idx));
        std::sort(points.begin(), points.end());
        for (auto& [pos, owner] : points) { positions.push_back(pos); owners.push_back(owner); }
    }
    int ownerOf(uint64_t h) const {
        size_t i = std::lower_bound(positions.begin(), positions.end(), h) - positions.begin();   // first point at or after h
        return owners[i % owners.size()];                                                          // wrap around past the end
    }
};

static std::string pct(long part, long whole) {
    char buf[32];
    std::snprintf(buf, sizeof buf, "%.2f%%", 100.0 * part / whole);
    return buf;
}

int main() {
    const std::vector<std::string> NAMES = {"node-A", "node-B", "node-C", "node-D", "node-E"};
    const int NKEYS = 100000;
    std::vector<uint64_t> hashes(NKEYS);
    for (int i = 0; i < NKEYS; ++i) hashes[i] = hash64("user:" + std::to_string(i));

    std::puts("== 1. Growing from 4 to 5 servers: how many keys change servers? ==");
    long movedMod = 0;
    for (uint64_t h : hashes) if (h % 4 != h % 5) ++movedMod;
    std::printf("hash(key) mod N      : %6ld of %d keys move (%s)   theory N/(N+1) = 80.00%%\n", movedMod, NKEYS, pct(movedMod, NKEYS).c_str());
    Ring oldRing({NAMES.begin(), NAMES.begin() + 4}, 200), newRing(NAMES, 200);
    long movedRing = 0, toNew = 0;
    for (uint64_t h : hashes) {
        int a = oldRing.ownerOf(h), b = newRing.ownerOf(h);
        if (a != b) { ++movedRing; if (b == 4) ++toNew; }
    }
    std::printf("consistent hashing   : %6ld of %d keys move (%s)   theory 1/(N+1) = 20.00%%\n", movedRing, NKEYS, pct(movedRing, NKEYS).c_str());
    std::printf("  ...of which moved to the new server node-E: %ld (every moved key went to the newcomer)\n", toNew);

    std::puts("\n== 2. Load balance with 5 servers vs virtual nodes per server ==");
    std::puts("(100000 keys, ideal share 20.00%; every row averages 20 independently salted rings, because one ring of 5 servers is too noisy to read)");
    std::puts("vnodes   avg std-dev/mean   theory sqrt((N-1)/(N*V+1))   avg max/ideal");
    const int N = static_cast<int>(NAMES.size());
    for (int v : {1, 10, 100, 1000}) {
        double cvTotal = 0, maxTotal = 0;
        for (int seed = 0; seed < 20; ++seed) {
            std::vector<std::string> labels;
            for (const auto& n : NAMES) labels.push_back(n + "@" + std::to_string(seed));
            Ring ring(labels, v);
            std::vector<long> counts(N, 0);
            for (uint64_t h : hashes) ++counts[ring.ownerOf(h)];
            double mean = static_cast<double>(NKEYS) / N, var = 0;
            long biggest = 0;
            for (long c : counts) { var += (c - mean) * (c - mean); biggest = std::max(biggest, c); }
            cvTotal += std::sqrt(var / N) / mean;
            maxTotal += biggest / mean;
        }
        std::printf("%6d   %16.3f   %26.3f   %13.2f\n", v, cvTotal / 20, std::sqrt(static_cast<double>(N - 1) / (N * v + 1)), maxTotal / 20);
    }

    std::puts("\n== 3. Removing node-C from 5 servers (200 vnodes each) ==");
    std::vector<std::string> names4;
    for (const auto& n : NAMES) if (n != "node-C") names4.push_back(n);
    Ring five(NAMES, 200), four(names4, 200);
    long ownedByC = 0, moved = 0;
    for (uint64_t h : hashes) {
        const std::string& a = NAMES[five.ownerOf(h)];
        const std::string& b = names4[four.ownerOf(h)];
        if (a == "node-C") ++ownedByC;
        if (a != b) ++moved;
    }
    std::printf("keys owned by node-C: %ld   keys that moved after removing it: %ld   (equal: %s)\n", ownedByC, moved, ownedByC == moved ? "True" : "False");
}
```

**C** (compile: `gcc -O2 -std=c11 ring.c -o ring_c -lm`)

```c
#include <math.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* FNV-1a (64-bit) followed by the splitmix64 finalizer, so that similar keys ("user:1", "user:2") spread out. */
static uint64_t hash64(const char *text) {
    uint64_t h = 0xcbf29ce484222325ULL;
    for (const unsigned char *p = (const unsigned char *)text; *p; ++p) { h ^= *p; h *= 0x100000001b3ULL; }
    h ^= h >> 30; h *= 0xbf58476d1ce4e5b9ULL;
    h ^= h >> 27; h *= 0x94d049bb133111ebULL;
    h ^= h >> 31;
    return h;
}

typedef struct { uint64_t pos; int owner; } Point;
typedef struct { Point *points; size_t count; } Ring;

static int cmp_point(const void *a, const void *b) {
    const Point *x = a, *y = b;
    if (x->pos != y->pos) return x->pos < y->pos ? -1 : 1;
    return x->owner - y->owner;
}

/* Every server owns `vnodes` points on a circle of 2^64 positions. */
static Ring build_ring(const char *const *labels, int nlabels, int vnodes) {
    Ring r = { malloc(sizeof(Point) * (size_t)nlabels * (size_t)vnodes), 0 };
    char buf[96];
    for (int idx = 0; idx < nlabels; ++idx)
        for (int i = 0; i < vnodes; ++i) {
            snprintf(buf, sizeof buf, "%s#%d", labels[idx], i);
            r.points[r.count].pos = hash64(buf);
            r.points[r.count].owner = idx;
            r.count++;
        }
    qsort(r.points, r.count, sizeof(Point), cmp_point);
    return r;
}

static int owner_of(const Ring *r, uint64_t h) {
    size_t lo = 0, hi = r->count;                 /* lower bound: first point at or after the key's position */
    while (lo < hi) {
        size_t mid = (lo + hi) / 2;
        if (r->points[mid].pos < h) lo = mid + 1; else hi = mid;
    }
    return r->points[lo % r->count].owner;        /* past the last point: wrap around to the first */
}

static void pct(char *out, size_t n, long part, long whole) { snprintf(out, n, "%.2f%%", 100.0 * (double)part / (double)whole); }

#define NKEYS 100000
static uint64_t hashes[NKEYS];

int main(void) {
    const char *NAMES[5] = {"node-A", "node-B", "node-C", "node-D", "node-E"};
    char buf[96], p[32];
    for (int i = 0; i < NKEYS; ++i) { snprintf(buf, sizeof buf, "user:%d", i); hashes[i] = hash64(buf); }

    puts("== 1. Growing from 4 to 5 servers: how many keys change servers? ==");
    long moved_mod = 0;
    for (int i = 0; i < NKEYS; ++i) if (hashes[i] % 4 != hashes[i] % 5) ++moved_mod;
    pct(p, sizeof p, moved_mod, NKEYS);
    printf("hash(key) mod N      : %6ld of %d keys move (%s)   theory N/(N+1) = 80.00%%\n", moved_mod, NKEYS, p);
    Ring old_ring = build_ring(NAMES, 4, 200), new_ring = build_ring(NAMES, 5, 200);
    long moved_ring = 0, to_new = 0;
    for (int i = 0; i < NKEYS; ++i) {
        int a = owner_of(&old_ring, hashes[i]), b = owner_of(&new_ring, hashes[i]);
        if (a != b) { ++moved_ring; if (b == 4) ++to_new; }
    }
    pct(p, sizeof p, moved_ring, NKEYS);
    printf("consistent hashing   : %6ld of %d keys move (%s)   theory 1/(N+1) = 20.00%%\n", moved_ring, NKEYS, p);
    printf("  ...of which moved to the new server node-E: %ld (every moved key went to the newcomer)\n", to_new);
    free(old_ring.points); free(new_ring.points);

    puts("\n== 2. Load balance with 5 servers vs virtual nodes per server ==");
    puts("(100000 keys, ideal share 20.00%; every row averages 20 independently salted rings, because one ring of 5 servers is too noisy to read)");
    puts("vnodes   avg std-dev/mean   theory sqrt((N-1)/(N*V+1))   avg max/ideal");
    const int N = 5, sizes[4] = {1, 10, 100, 1000};
    for (int s = 0; s < 4; ++s) {
        int v = sizes[s];
        double cv_total = 0, max_total = 0;
        for (int seed = 0; seed < 20; ++seed) {
            char labels_buf[5][32];
            const char *labels[5];
            for (int n = 0; n < N; ++n) { snprintf(labels_buf[n], sizeof labels_buf[n], "%s@%d", NAMES[n], seed); labels[n] = labels_buf[n]; }
            Ring ring = build_ring(labels, N, v);
            long counts[5] = {0, 0, 0, 0, 0};
            for (int i = 0; i < NKEYS; ++i) counts[owner_of(&ring, hashes[i])]++;
            double mean = (double)NKEYS / N, var = 0;
            long biggest = 0;
            for (int n = 0; n < N; ++n) { var += (counts[n] - mean) * (counts[n] - mean); if (counts[n] > biggest) biggest = counts[n]; }
            cv_total += sqrt(var / N) / mean;
            max_total += biggest / mean;
            free(ring.points);
        }
        printf("%6d   %16.3f   %26.3f   %13.2f\n", v, cv_total / 20, sqrt((double)(N - 1) / (N * v + 1)), max_total / 20);
    }

    puts("\n== 3. Removing node-C from 5 servers (200 vnodes each) ==");
    const char *names4[4] = {"node-A", "node-B", "node-D", "node-E"};
    Ring five = build_ring(NAMES, 5, 200), four = build_ring(names4, 4, 200);
    long owned_by_c = 0, moved = 0;
    for (int i = 0; i < NKEYS; ++i) {
        const char *a = NAMES[owner_of(&five, hashes[i])], *b = names4[owner_of(&four, hashes[i])];
        if (strcmp(a, "node-C") == 0) ++owned_by_c;
        if (strcmp(a, b) != 0) ++moved;
    }
    printf("keys owned by node-C: %ld   keys that moved after removing it: %ld   (equal: %s)\n", owned_by_c, moved, owned_by_c == moved ? "True" : "False");
    free(five.points); free(four.points);
    return 0;
}
```

**C#** (illustrative only, not run; the same algorithm with `Array.BinarySearch`)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

static class Ring
{
    // FNV-1a (64-bit) followed by the splitmix64 finalizer (same function as the other languages).
    public static ulong Hash64(string text)
    {
        unchecked                                            // ulong arithmetic wraps modulo 2^64
        {
            ulong h = 0xcbf29ce484222325UL;
            foreach (byte b in Encoding.UTF8.GetBytes(text)) { h ^= b; h *= 0x100000001b3UL; }
            h ^= h >> 30; h *= 0xbf58476d1ce4e5b9UL;
            h ^= h >> 27; h *= 0x94d049bb133111ebUL;
            h ^= h >> 31;
            return h;
        }
    }

    // Every server owns `vnodes` points on the circle. Returns the points sorted by position, with their owner.
    public static (ulong[] Positions, int[] Owners) Build(string[] labels, int vnodes)
    {
        var points = new List<(ulong Pos, int Owner)>();
        for (int s = 0; s < labels.Length; s++)
            for (int i = 0; i < vnodes; i++)
                points.Add((Hash64($"{labels[s]}#{i}"), s));
        points.Sort((a, b) => a.Pos.CompareTo(b.Pos));
        return (points.Select(p => p.Pos).ToArray(), points.Select(p => p.Owner).ToArray());
    }

    public static int OwnerOf((ulong[] Positions, int[] Owners) ring, ulong h)
    {
        int i = Array.BinarySearch(ring.Positions, h);       // exact hit, or the bitwise complement of the insertion point
        if (i < 0) i = ~i;                                   // first point at or after the key's position
        return ring.Owners[i % ring.Owners.Length];          // past the last point: wrap around to the first
    }
}

class Program
{
    static void Main()
    {
        var names = new[] { "node-A", "node-B", "node-C", "node-D", "node-E" };
        var oldRing = Ring.Build(names.Take(4).ToArray(), 200);
        var newRing = Ring.Build(names, 200);
        int moved = 0, total = 100000;
        for (int i = 0; i < total; i++)
        {
            ulong h = Ring.Hash64($"user:{i}");
            if (Ring.OwnerOf(oldRing, h) != Ring.OwnerOf(newRing, h)) moved++;
        }
        Console.WriteLine($"consistent hashing: {moved} of {total} keys move ({100.0 * moved / total:F2}%)");
    }
}
```

All four runnable versions print the same output:

```text
== 1. Growing from 4 to 5 servers: how many keys change servers? ==
hash(key) mod N      :  80090 of 100000 keys move (80.09%)   theory N/(N+1) = 80.00%
consistent hashing   :  19582 of 100000 keys move (19.58%)   theory 1/(N+1) = 20.00%
  ...of which moved to the new server node-E: 19582 (every moved key went to the newcomer)
```

Section 1 is the central result. Going from 4 to 5 servers, `mod N` moved **80.09%** of 100,000 keys (theory $N/(N+1) = 80\%$) while consistent hashing moved **19.58%** (theory $1/(N+1) = 20\%$), and **every moved key went to the new server**: nothing was shuffled between the existing four.

### How many virtual nodes?

With one point per server the ring is cut into arcs of very unequal length, and the servers get very unequal shares. With many points per server the many arcs average out. The lab measured the spread of load (standard deviation of the per-server share divided by the mean, averaged over 20 independently salted rings), next to a theoretical prediction:

```text
== 2. Load balance with 5 servers vs virtual nodes per server ==
(100000 keys, ideal share 20.00%; every row averages 20 independently salted rings, because one ring of 5 servers is too noisy to read)
vnodes   avg std-dev/mean   theory sqrt((N-1)/(N*V+1))   avg max/ideal
     1              0.773                        0.816            2.28
    10              0.288                        0.280            1.42
   100              0.084                        0.089            1.13
  1000              0.029                        0.028            1.04
```

**Where the prediction comes from.** Throw $NV$ points uniformly on the ring. The ring is cut into $NV$ arcs. A given server owns the sum of $V$ of those arcs. By a standard property of random cuts of an interval, that sum follows a Beta distribution with parameters $V$ and $(N-1)V$. Its mean and variance are

$$\mu = \frac{V}{NV} = \frac{1}{N}, \qquad \sigma^2 = \frac{V\,(N-1)V}{(NV)^2\,(NV+1)} = \frac{N-1}{N^2\,(NV+1)}$$

so the **coefficient of variation** (spread relative to the ideal share) is

$$\frac{\sigma}{\mu} = \sqrt{\frac{N-1}{NV+1}}$$

For $N=5$: $V=1$ gives $0.816$, $V=100$ gives $0.089$, $V=1000$ gives $0.028$, matching the measured $0.773$, $0.084$, $0.029$. The spread shrinks like $1/\sqrt{V}$: **10 times fewer imbalance requires 100 times more points**. The last column says what that means in practice: with one point per server the busiest server carries on average $2.28\times$ its fair share; with 100–200 points per server, about $1.1\times$. Typical systems use 100 to a few hundred vnodes per server (the cost is only ring size, $N \cdot V$ entries, and a slightly larger rebalance bookkeeping).

Virtual nodes also allow **heterogeneous hardware**: give a server with twice the capacity twice as many points.

### Removing a server

```text
== 3. Removing node-C from 5 servers (200 vnodes each) ==
keys owned by node-C: 18313   keys that moved after removing it: 18313   (equal: True)
```

Node-C owned 18,313 keys; after its removal exactly those 18,313 moved (and no others), spread over the four remaining servers.

> **Two alternatives you will meet.** *Rendezvous (highest-random-weight) hashing*: for each key compute $h(\text{key}, \text{server})$ for every server and pick the largest; no ring state, same minimal movement, but $O(N)$ per lookup. *Jump consistent hash*: a compact function from a key and a bucket count to a bucket, no memory at all, but servers can only be added and removed at the end of a numbered list.

## 15.3.4 Hot Shards and Hot Keys

Even a perfect hash spreads **keys** evenly, not **traffic**. Real access is skewed: a few keys (a celebrity account, a viral post, a popular product) get a large share of requests, and the shard that holds them overheats while others idle.

The lab modeled this with a **Zipf distribution**, the usual model for popularity: the $r$-th most popular key gets traffic proportional to $1/r$. 1,000,000 requests over 100,000 keys and 8 shards (ideal: $12.5\%$ each):

```text
== 1. Hot keys: skewed traffic over 8 shards (hash-based sharding) ==
the single most popular key receives 8.27% of all requests
plain hash sharding                            busiest shard: 19.14% of traffic (1.53x the ideal 12.50%)   quietest:  8.92%
hot keys split into  4 salted copies           busiest shard: 15.75% of traffic (1.26x the ideal 12.50%)   quietest:  9.65%
hot keys split into 16 salted copies           busiest shard: 14.50% of traffic (1.16x the ideal 12.50%)   quietest: 10.57%
hot keys split into 64 salted copies           busiest shard: 13.39% of traffic (1.07x the ideal 12.50%)   quietest: 11.11%
```

- One key alone receives **8.27%** of all traffic, so the shard holding it cannot go below that. With plain hashing the busiest shard takes **19.14%**, 1.53 times its fair share, so the cluster must be provisioned for the hot shard, not the average.
- **Salting** fixes this for the hottest keys: split a hot key `K` into `K#0 … K#(s-1)`, each hashed to a different place, and send each request to a random copy. With the 10 hottest keys split into 4, 16 and 64 copies, the busiest shard drops to 15.75%, 14.50% and 13.39% of traffic (1.26×, 1.16×, 1.07×).

Salting has a price that depends on what the key is:

| Hot key is... | Each copy holds... | Write | Read |
| --- | --- | --- | --- |
| **Read-hot** (a popular profile) | a full copy of the value | must update **all** copies | any **one** copy |
| **Write-hot** (a like counter) | a partial value (partial count) | update **one** random copy | must read **all** copies and combine (sum) |

So salting is applied **only to the few keys known to be hot**, usually found by monitoring. For read-hot keys, a **cache** in front of the database (covered with caching in a later doc) is often the cheaper first answer. Also watch for a hot *tenant* (one customer much larger than the others): sharding by `tenant_id` makes that tenant one hot shard.

## 15.3.5 Routing, Scatter-Gather and the Lab

The **router** maps a key to a shard. It lives either in a **client library** inside the application, in a **proxy** layer that applications connect to as if it were one database, or in the database itself (Vitess and Citus for MySQL and PostgreSQL, `mongos` in MongoDB, built into Redis Cluster clients). It needs the sharding function and, for directory-based schemes, the directory.

To show real behavior, the lab built a small sharded bank: **4 databases (`shard0`–`shard3`) holding 1,000 accounts**, with the router `shard = hash64("acct:<id>") mod 4` (using the same hash as the ring program), plus a `coord` database used as a coordinator log in 15.4.4. The complete program (Python with `psycopg`) is below; the results shown in this and the next sections come from running it:

```python
import random, subprocess, time, psycopg
exec(open("ring.py").read().split("NAMES =")[0])               # hash64
PORT, NSHARDS = 5433, 4
def conn(db): return psycopg.connect(f"host=127.0.0.1 port={PORT} user=postgres dbname={db}", autocommit=True)
def admin(sql):
    with conn("postgres") as c: c.execute(sql)

def shard_of(account_id): return hash64(f"acct:{account_id}") % NSHARDS        # the router: hash-based sharding on the account id

def setup(n_accounts=1000):
    for i in range(NSHARDS):
        admin(f"DROP DATABASE IF EXISTS shard{i} WITH (FORCE)"); admin(f"CREATE DATABASE shard{i}")
    admin("DROP DATABASE IF EXISTS coord WITH (FORCE)"); admin("CREATE DATABASE coord")
    with conn("coord") as c: c.execute("CREATE TABLE tx_log (gid TEXT PRIMARY KEY, decision TEXT NOT NULL)")
    rng = random.Random(5)
    cs = [conn(f"shard{i}") for i in range(NSHARDS)]
    for c in cs: c.execute("CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance INTEGER NOT NULL CHECK (balance >= 0))")
    for a in range(1, n_accounts + 1):
        cs[shard_of(a)].execute("INSERT INTO accounts VALUES (%s, %s, %s)", (a, f"owner{a}", rng.choice([100, 1000, 5000])))
    for c in cs: c.close()

class Cluster:
    def __init__(self): self.reconnect()
    def reconnect(self): self.shards = [conn(f"shard{i}") for i in range(NSHARDS)]; self.coord = conn("coord")
    def total(self): return sum(c.execute("SELECT coalesce(sum(balance), 0) FROM accounts").fetchone()[0] for c in self.shards)
    def balance(self, a): return self.shards[shard_of(a)].execute("SELECT balance FROM accounts WHERE id = %s", (a,)).fetchone()[0]
    def prepared(self):
        out = []
        for i, c in enumerate(self.shards):
            out += [(i, g) for (g,) in c.execute("SELECT gid FROM pg_prepared_xacts WHERE database = current_database() ORDER BY gid")]
        return out

class Crash(Exception): pass

def transfer_naive(cl, src, dst, amount, crash_between=False):
    """Two independent local transactions: debit, then credit. Nothing ties them together."""
    cl.shards[shard_of(src)].execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (amount, src))   # commits immediately
    if crash_between: raise Crash("application server dies after the debit")
    cl.shards[shard_of(dst)].execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (amount, dst))

def transfer_2pc(cl, gid, src, dst, amount, crash=None):
    """Two-phase commit across the shards that hold src and dst. `crash` injects a coordinator failure at a chosen point."""
    legs = [(shard_of(src), "UPDATE accounts SET balance = balance - %s WHERE id = %s", (amount, src)),
            (shard_of(dst), "UPDATE accounts SET balance = balance + %s WHERE id = %s", (amount, dst))]
    prepared, ok = [], True
    for sh, sql, params in legs:                                   # ---- phase 1: every participant must vote YES (= PREPARE succeeds)
        c = cl.shards[sh]
        try:
            c.execute("BEGIN")
            if c.execute(sql, params).rowcount != 1: raise ValueError("no such account")
            c.execute(f"PREPARE TRANSACTION '{gid}@shard{sh}'")              # durable promise: 'I can commit this, whatever happens next'
            prepared.append(sh)
        except Exception as e:
            ok = False
            try: c.execute("ROLLBACK")
            except Exception: pass
            print(f"   participant shard{sh} votes NO: {type(e).__name__}: {str(e).splitlines()[0]}")
            break
    if crash == "after_prepare": raise Crash("coordinator dies after phase 1, before deciding")
    decision = "commit" if ok else "abort"
    cl.coord.execute("INSERT INTO tx_log VALUES (%s, %s)", (gid, decision))            # THE COMMIT POINT: the decision is durable
    if crash == "after_decision": raise Crash(f"coordinator dies after logging '{decision}', before phase 2")
    for n, sh in enumerate(prepared):                              # ---- phase 2: tell everyone the decision
        cl.shards[sh].execute(f"COMMIT PREPARED '{gid}@shard{sh}'" if ok else f"ROLLBACK PREPARED '{gid}@shard{sh}'")
        if crash == "mid_phase2" and n == 0: raise Crash("coordinator dies after telling the FIRST participant to commit")
    return decision

def recover(cl):
    """Finish every in-doubt transaction according to the coordinator's log; no logged decision means abort (presumed abort)."""
    for sh, pgid in cl.prepared():
        gid = pgid.split("@")[0]
        row = cl.coord.execute("SELECT decision FROM tx_log WHERE gid = %s", (gid,)).fetchone()
        decision = row[0] if row else "abort"
        if not row: cl.coord.execute("INSERT INTO tx_log VALUES (%s, 'abort')", (gid,))
        cl.shards[sh].execute(f"COMMIT PREPARED '{pgid}'" if decision == "commit" else f"ROLLBACK PREPARED '{pgid}'")
        print(f"   recovery: shard{sh} {pgid}: {decision.upper()}   (coordinator log says: {'nothing, so presumed abort' if not row else decision})")

def state(cl, tag, a, b):
    print(f"   [{tag}] balance({a}) = {cl.balance(a)}, balance({b}) = {cl.balance(b)}, TOTAL = {cl.total()}, prepared transactions: {cl.prepared() or 'none'}")

if __name__ == "__main__":
    print("max_prepared_transactions =", conn("postgres").execute("SHOW max_prepared_transactions").fetchone()[0])
    setup(); cl = Cluster()
    print("\n== 0. Routing: which shard holds which account ==")
    print("accounts per shard:", [cl.shards[i].execute("SELECT count(*) FROM accounts").fetchone()[0] for i in range(NSHARDS)])
    print("account 17 lives on shard", shard_of(17), "-> single-shard query:", cl.shards[shard_of(17)].execute("SELECT id, owner, balance FROM accounts WHERE id = 17").fetchone())

    print("\n== 1. Scatter-gather: queries without the shard key must ask every shard ==")
    parts = [c.execute("SELECT count(*), sum(balance), round(avg(balance), 2), max(balance) FROM accounts").fetchone() for c in cl.shards]
    for i, p in enumerate(parts): print(f"   shard{i}: count={p[0]}  sum={p[1]}  avg={p[2]}  max={p[3]}")
    cnt, tot = sum(p[0] for p in parts), sum(p[1] for p in parts)
    print(f"   merged: count={cnt}  sum={tot}  correct avg = sum/count = {tot / cnt:.2f}   WRONG avg = mean of shard averages = {sum(float(p[2]) for p in parts) / NSHARDS:.2f}")
    top = sorted((r for c in cl.shards for r in c.execute("SELECT id, balance FROM accounts ORDER BY balance DESC, id LIMIT 3").fetchall()), key=lambda r: (-r[1], r[0]))[:3]
    print("   global top 3 = merge of each shard's top 3:", top)

    # pick two accounts on different shards, and two on the same shard
    A = next(a for a in range(1, 1001) if shard_of(a) == 0); B = next(a for a in range(1, 1001) if shard_of(a) == 2)
    C = next(a for a in range(1, 1001) if shard_of(a) == 0 and a != A)
    print(f"\nusing account {A} (shard{shard_of(A)}) and account {B} (shard{shard_of(B)}); account {C} is also on shard{shard_of(C)}")

    print("\n== 2. Naive cross-shard transfer: debit shard, then credit shard, no coordination ==")
    state(cl, "before", A, B)
    try: transfer_naive(cl, A, B, 100, crash_between=True)
    except Crash as e: print("  ", e)
    state(cl, "after ", A, B); print("   -> 100 disappeared: the debit committed on one shard, the credit never happened on the other")
    for acct in (A, B): cl.shards[shard_of(acct)].execute("UPDATE accounts SET balance = 1000 WHERE id = %s", (acct,))     # reset the two demo accounts

    print("\n== 3. Two-phase commit: the four outcomes ==")
    print("3a. everything works"); state(cl, "before", A, B)
    print("   decision:", transfer_2pc(cl, "t3a", A, B, 100)); state(cl, "after ", A, B)
    print("3b. a participant votes NO (the destination account does not exist)")
    print("   decision:", transfer_2pc(cl, "t3b", A, 999999, 100)); state(cl, "after ", A, B)
    print("3c. the source has insufficient funds (the CHECK constraint fails before PREPARE is reached -> vote NO)")
    print("   decision:", transfer_2pc(cl, "t3c", A, B, 10**9)); state(cl, "after ", A, B)
    print("3d. coordinator crashes after both participants prepared, before deciding")
    try: transfer_2pc(cl, "t3d", A, B, 100, crash="after_prepare")
    except Crash as e: print("  ", e)
    state(cl, "in doubt", A, B)
    blocker = conn("shard%d" % shard_of(A)); blocker.execute("SET lock_timeout = '500ms'")
    try: blocker.execute("UPDATE accounts SET balance = balance + 1 WHERE id = %s", (A,))
    except psycopg.Error as e: print(f"   another client trying to update account {A} while it is in doubt: {e.diag.message_primary}")
    print("   ...now the whole database server restarts (all connections lost; prepared transactions are in the WAL)")
    subprocess.run(["../cluster.sh", "stop", "primary"], capture_output=True); subprocess.run(["../cluster.sh", "start", "primary"], capture_output=True); time.sleep(1)
    cl.reconnect(); state(cl, "after restart", A, B)
    recover(cl); state(cl, "recovered", A, B)
    print("3e. coordinator crashes after logging COMMIT but after telling only the first participant")
    try: transfer_2pc(cl, "t3e", A, B, 100, crash="mid_phase2")
    except Crash as e: print("  ", e)
    state(cl, "half done", A, B); recover(cl); state(cl, "recovered", A, B)

    print("\n== 4. What 2PC costs: 300 same-shard transfers vs 300 cross-shard transfers (loopback network, durable commits) ==")
    rng = random.Random(9); by = {i: [a for a in range(1, 1001) if shard_of(a) == i] for i in range(NSHARDS)}
    t0 = time.time()
    for _ in range(300):
        s = rng.randrange(NSHARDS); a, b = rng.sample(by[s], 2); c = cl.shards[s]
        c.execute("BEGIN"); c.execute("UPDATE accounts SET balance = balance - 1 WHERE id = %s", (a,)); c.execute("UPDATE accounts SET balance = balance + 1 WHERE id = %s", (b,)); c.execute("COMMIT")
    local = (time.time() - t0) / 300 * 1000
    t0 = time.time()
    for n in range(300):
        s1, s2 = rng.sample(range(NSHARDS), 2); a, b = rng.choice(by[s1]), rng.choice(by[s2])
        transfer_2pc(cl, f"bench{n}", a, b, 1)
    two = (time.time() - t0) / 300 * 1000
    print(f"   single-shard transaction: {local:5.2f} ms each   |   two-phase commit across 2 shards: {two:5.2f} ms each   ({two / local:.1f}x)")
    print("   TOTAL money after everything:", cl.total())
```

First the routing and the two kinds of query:

```text
== 0. Routing: which shard holds which account ==
accounts per shard: [236, 236, 253, 275]
account 17 lives on shard 1 -> single-shard query: (17, 'owner17', 1000)

== 1. Scatter-gather: queries without the shard key must ask every shard ==
   shard0: count=236  sum=466300  avg=1975.85  max=5000
   shard1: count=236  sum=427500  avg=1811.44  max=5000
   shard2: count=253  sum=472900  avg=1869.17  max=5000
   shard3: count=275  sum=535300  avg=1946.55  max=5000
   merged: count=1000  sum=1902000  correct avg = sum/count = 1902.00   WRONG avg = mean of shard averages = 1900.75
   global top 3 = merge of each shard's top 3: [(1, 5000), (3, 5000), (5, 5000)]
```

**Single-shard query** (the shard key is in the query): the router computes the shard (account 17 is on shard 1) and asks only it. This is the fast path every well-designed sharded schema aims for.

**Scatter-gather** (the shard key is **not** in the query): ask every shard, then **merge** the partial results. Merging needs care, because not every function can be combined from per-shard results of the same kind:

| Query | Per-shard answer | Correct merge |
| --- | --- | --- |
| `COUNT`, `SUM` | count $c_i$, sum $s_i$ | add them: $\sum c_i$, $\sum s_i$ |
| `MIN`, `MAX` | min, max | min of mins, max of maxes |
| `AVG` | **sum and count** (not the average) | $\displaystyle \text{avg} = \frac{\sum_i s_i}{\sum_i c_i}$ |
| Top-$k$ | each shard's top $k$ | the top $k$ of the merged lists (any global top-$k$ row must be in its own shard's top $k$) |

The output shows why averages need sum and count. The correct average is $1{,}902{,}000 / 1000 = 1902.00$, but the **average of the four shard averages** is $(1975.85 + 1811.44 + 1869.17 + 1946.55)/4 = 1900.75$, which is **wrong** because the shards hold different numbers of rows (236, 236, 253, 275): the mean of means ignores the weights.

Two more costs of scatter-gather:

- **Tail latency.** A scatter-gather query is as slow as its **slowest** shard. If each shard is slow (above some threshold) with probability $p$, the chance that at least one of $S$ shards is slow is $1 - (1-p)^S$. For $p = 0.01$ and $S = 100$ shards: $1 - 0.99^{100} \approx 63\%$ of queries hit at least one slow shard.
- **Deep pagination.** To return rows $o+1 \ldots o+L$ of a global ordering, each shard must return its top $o+L$ rows, and the router merges $S(o+L)$ rows to throw most of them away. The cost grows with the page number. Use **keyset pagination** (`WHERE id > last_seen_id ORDER BY id LIMIT L`) so that each shard returns only $L$ rows.

## 15.3.6 What You Lose: Joins, Constraints, Auto-Increment IDs

- **Joins.** A join between rows on different shards cannot be done by any one database. Remedies: **co-location** (shard related tables by the *same* key, e.g. shard `orders` and `order_items` by `customer_id`, so that a customer's rows are on one shard and the join is local), and **reference tables** (small tables that every shard needs, such as countries or currencies, are **copied to every shard**).
- **Foreign keys and unique constraints** only work **within a shard**. "Email must be unique" cannot be enforced by 4 independent databases that each see only their own rows; use a separate lookup structure sharded *by email* (a **global secondary index**), or make the key part of the shard key.
- **Queries on a non-shard column** (find the user with this email) need scatter-gather or a global secondary index. The index is itself a sharded table, written separately from the main row, so keeping both consistent is a distributed-transaction problem (15.3.7), usually solved by letting the index lag slightly.
- **Auto-increment ids** collide (every shard starts counting at 1). Use **UUIDs**, or a **Snowflake-style id**: a 64-bit integer made of a timestamp, a shard or machine number, and a per-millisecond sequence, for example

$$\underbrace{41\text{ bits}}_{\text{milliseconds}} \;|\; \underbrace{10\text{ bits}}_{\text{machine}} \;|\; \underbrace{12\text{ bits}}_{\text{sequence}}$$

  which generates ids **without coordination**, sortable by time, and unique because the machine number differs. (When range sharding on such an id, remember the hot-spot problem above.)

## 15.3.7 Transactions Across Shards

Inside one shard, a transaction is an ordinary ACID transaction (docs 13, 14). A **money transfer between accounts on different shards** is a different matter: it is two local transactions, and **nothing ties them together**. The lab did the obvious thing (debit one shard, then credit the other, each committing independently) and crashed the application between the two steps. The accounts are account 11 (on shard 0) and account 3 (on shard 2), and 100 units are transferred:

```text
== 2. Naive cross-shard transfer: debit shard, then credit shard, no coordination ==
   [before] balance(11) = 100, balance(3) = 5000, TOTAL = 1902000, prepared transactions: none
   application server dies after the debit
   [after ] balance(11) = 0, balance(3) = 5000, TOTAL = 1901900, prepared transactions: none
   -> 100 disappeared: the debit committed on one shard, the credit never happened on the other
```

**100 units vanished.** The total of all balances fell from 1,902,000 to 1,901,900. The debit committed on shard 0; the credit on shard 2 never happened. The reverse order (credit first) would *create* money instead of destroying it. No retry logic inside the application fixes this in general, because the application itself can die between any two statements.

What is needed is **atomic commit across shards**: either both changes happen or neither. That is the problem the next section solves with the **two-phase commit** protocol (15.4.4), at a real cost in latency and availability. Many designs avoid cross-shard transactions entirely, by choosing the shard key so that a transaction's rows are on one shard, or by using a **saga** (a sequence of local transactions with compensating actions, doc 35).

## 15.3.8 Rebalancing and Resharding

Sooner or later a shard grows too large or too busy and data must move. Two kinds of change exist:

- **Rebalancing**: move *some* shards (or key ranges, or vnode arcs) to a new server; the sharding function does not change. This is what logical shards and consistent hashing make cheap.
- **Resharding**: change the sharding function itself (a new key, a different number of logical shards). It requires copying nearly all data and is the painful one. It is the reason to start with **more logical shards than servers** (64 or 1,024 logical shards on 3 servers) from day one.

The safe online procedure for moving a slice of data without downtime:

1. **Copy** a consistent snapshot of the slice to the new location.
2. **Stream** the changes made since the snapshot (using replication or change capture, 15.1) until the copy is almost caught up.
3. **Verify** the copy (counts, checksums).
4. **Cut over**: briefly block writes to the slice, apply the last changes, update the directory so the router sends the slice to its new home.
5. **Delete** the old copy after a safety period.

Throughout, the directory must be changed atomically and routers must not act on a stale one: a request sent to the old location after cutover must be **rejected**, not served.

## 15.3.9 Before You Shard

Sharding is a one-way door. Climb this ladder and stop at the first rung that is enough:

1. **Tune**: indexes, query plans, connection pooling, enough RAM (docs 12, 13).
2. **Cache** hot reads (covered in a later doc).
3. **Scale up**: a bigger server.
4. **Read replicas** for read-heavy load (15.1).
5. **Partition** big tables, drop old data cheaply (15.2).
6. **Functional split**: move unrelated features to separate databases (15.2.3).
7. **Shard** only when write throughput or data size exceeds what a single primary can do.

---

# 15.4 Distributed Databases

## 15.4.1 What Changes When Data Lives on Many Machines

A single server either works or is down, and all its parts share one clock and one memory. A distributed database loses all of that:

- **Partial failure**: some machines fail while others keep running. From one machine, a slow peer and a dead peer **look identical** (no reply yet).
- **Unreliable network**: messages are delayed, duplicated, reordered or lost (doc 05).
- **No shared clock**: two machines cannot agree exactly on "now", so "which write happened first" cannot be answered by comparing timestamps alone.

Everything in this section (CAP, PACELC, two-phase commit, consensus) is a consequence of these three facts.

## 15.4.2 The CAP Theorem

CAP names three properties of a replicated data store:

- **Consistency (C)** in CAP means **linearizability**: every read returns the value of the most recent completed write, as if there were a single copy of the data. (This is *not* the "C" of ACID, which means that a transaction preserves the database's rules, doc 13.)
- **Availability (A)**: every request received by a **non-failed** node gets a (non-error) response, without waiting for the failure to be repaired.
- **Partition tolerance (P)**: the system keeps operating even when the network **loses messages** between groups of nodes (a **partition**).

**Theorem** (conjectured by Brewer, proved by Gilbert and Lynch): in the presence of a network partition, a system **cannot provide both C and A**.

*Why, in three sentences.* Two replicas $n_1, n_2$ are cut off from each other. A client writes $x = 1$ to $n_1$. Another client now reads $x$ from $n_2$. $n_2$ can answer with its old value (it is **available** but not **consistent**), or refuse/wait until the partition heals (it is **consistent** but not **available**). There is no third option, because $n_2$ has no way to learn about the write.

**Partitions are not optional.** Networks do fail, so a system spread over several machines must tolerate P. The real decision is therefore what to give up **while a partition lasts**: that is "CP or AP", not "pick any two of three". When there is no partition, a system can offer both C and A.

The lab simulated three replicas, split into `{n1, n2}` and `{n3}`, and ran the same scenario against a **CP** store (a write needs a majority) and an **AP** store (every side accepts writes and merges later):

```text
== 2. A partition splits 3 replicas into {n1, n2} and {n3}: a CP store vs an AP store (simulation) ==

-- CP (writes need a majority)
   before the partition: write x=0 to all replicas
   PARTITION. client 1 (majority side) writes x=1 -> accepted
   client 2 (minority side) writes x=2         -> REFUSED (unavailable)
   client 1 reads: x=1    client 2 reads: UNAVAILABLE
   HEAL. all replicas now hold: ['x=1'] -> consistent, nothing lost, but client 2 was unavailable during the partition

-- AP (always accept, merge later)
   before the partition: write x=0 to all replicas
   PARTITION. client 1 (majority side) writes x=1 -> accepted;  client 2 (minority side) writes x=2 -> accepted
   client 1 reads: x=1    client 2 reads: x=2   <- the two clients now see different values
   HEAL (last-writer-wins). all replicas now hold: x=2 -> available throughout, but client 1's accepted write x=1 was silently discarded
```

| | CP | AP |
| --- | --- | --- |
| Minority side during the partition | **Refuses** writes and reads (unavailable) | Keeps accepting both |
| Do clients see one history? | Yes | No: the two sides diverged (`x=1` vs `x=2`) |
| After the partition heals | All replicas identical, nothing lost | A merge rule must resolve the conflict. **Last-writer-wins** kept `x=2` and **silently discarded the accepted write `x=1`** |
| Fits | Money, inventory, leader election, anything where a wrong answer is worse than no answer | Shopping carts, feeds, presence, counters where staying up matters more |

Typical CP systems: those built on majority consensus (etcd, ZooKeeper, Google Spanner, a PostgreSQL primary with synchronous replication and fencing). Typical AP systems: Dynamo-style stores (Cassandra, Riak, DynamoDB with eventually consistent reads). Many systems are **tunable** per request (15.4.5), so the label describes a configuration, not a product. Safer merge rules than last-writer-wins (version vectors, CRDTs) are in doc 34.

## 15.4.3 PACELC: The Trade-Off Without a Partition

CAP says nothing about normal operation, yet there is a trade-off then too. **PACELC** (Abadi) states it:

> If there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse (normal operation), choose **L**atency or **C**onsistency.

The "else" half exists because **keeping replicas consistent requires waiting for them**. 15.1.6 measured it: a commit that waits for the standby's disk flush took about 0.4 ms on loopback, and a commit that waits until the standby has *applied* the change took 1,002 ms in that experiment (by construction, because of the 1 s artificial delay). Across real regions the wait is the network round trip: for $\text{RTT} = 70$ ms every consistent write is at least 70 ms slower. A system that answers from the nearest replica without waiting is fast and may be stale.

| System (as classified by Abadi, approximately) | During a partition | Else | Meaning |
| --- | --- | --- | --- |
| Dynamo-style stores (Cassandra, Riak) | A | L | Always available and fast; consistency is eventual |
| MongoDB (default settings) | A | C | Keeps accepting writes during a partition; consistent reads otherwise |
| VoltDB / H-Store, Megastore | C | C | Consistent always; pays in latency and availability |
| PNUTS | C | L | Refuses to diverge during a partition; fast local reads otherwise |

Treat the table as a classification of default designs from the original paper. Real products can be configured to move: for example, Cassandra with quorum reads and writes behaves much more consistently, at the cost of latency.

## 15.4.4 Distributed Transactions and Two-Phase Commit

15.3.7 showed that independent commits on two shards can leave the system half-done. We need an **atomic commit protocol**: all participants commit or all abort, even when machines crash. The standard one is **two-phase commit (2PC)**.

Roles: a **coordinator** (the router or an application server) and several **participants** (the shards involved in the transaction).

```text
   Coordinator                    Participant 1               Participant 2
       │  ── PREPARE ────────────────►│                          │
       │  ── PREPARE ───────────────────────────────────────────►│      PHASE 1
       │                              │ do the work, write       │      (voting)
       │                              │ it durably, KEEP LOCKS   │
       │  ◄─────────── YES / NO ──────│                          │
       │  ◄─────────── YES / NO ─────────────────────────────────│
       │
       │  all YES  → write "COMMIT" to its own durable log   ◄── THE COMMIT POINT
       │  any NO   → write "ABORT"  to its own durable log
       │
       │  ── COMMIT (or ABORT) ──────►│                          │      PHASE 2
       │  ── COMMIT (or ABORT) ─────────────────────────────────►│      (decision)
       │                              │ finish, release locks    │
       │  ◄─────────── ACK ───────────│                          │
```

The two promises that make it work:

1. **A YES vote is a binding promise.** After voting YES a participant *must* be able to commit, whatever happens next (including crashing and restarting), so it writes everything needed to its log **before** voting, and it holds the transaction's locks until told the outcome. It can no longer decide on its own.
2. **The coordinator's log entry is the decision.** The moment the coordinator durably records COMMIT, the transaction **is** committed, even if no participant has been told yet. Recovery always follows that log.

### PostgreSQL's building blocks

PostgreSQL exposes the participant side directly. `PREPARE TRANSACTION 'id'` ends phase 1 for the current transaction: it is made durable and detached from the connection; `COMMIT PREPARED 'id'` or `ROLLBACK PREPARED 'id'` is phase 2. It requires `max_prepared_transactions` to be greater than zero (the default is 0, so it must be enabled). A raw session:

```text
A=# BEGIN;
BEGIN
A=# UPDATE accounts SET balance = balance - 100 WHERE id = 11;
UPDATE 1
A=# PREPARE TRANSACTION 'xfer-42@shard0';
PREPARE TRANSACTION

-- A's session is no longer inside a transaction; the transaction now lives in the server, not in the connection
A=# SELECT gid, database, owner FROM pg_prepared_xacts;
      gid       | database |  owner
----------------+----------+----------
 xfer-42@shard0 | demo     | postgres
(1 row)
A=# SELECT balance FROM accounts WHERE id = 11;
 balance
---------
    1000
(1 row)
B=# UPDATE accounts SET balance = balance + 1 WHERE id = 11;
ERROR:  canceling statement due to lock timeout

-- the connection can disappear, any session can finish the transaction
C=# SELECT count(*) AS prepared_transactions FROM pg_prepared_xacts;
 prepared_transactions
-----------------------
                     1
(1 row)
C=# COMMIT PREPARED 'xfer-42@shard0';
COMMIT PREPARED
C=# SELECT balance FROM accounts WHERE id = 11;
 balance
---------
     900
(1 row)
B=# UPDATE accounts SET balance = balance + 1 WHERE id = 11;
UPDATE 1
```

What this shows:

- After `PREPARE TRANSACTION`, session `A` is no longer inside a transaction. The transaction now lives **in the server**, listed in `pg_prepared_xacts`, but is still invisible: the balance still reads `1000`.
- It **still holds its row lock**: session `B`'s update of the same row timed out (`lock timeout`). This is the price of 2PC (the "in doubt" problem below).
- The connection that prepared it can disappear. A **different session** (`C`) completed it with `COMMIT PREPARED`, after which the balance was `900` and `B` could proceed.

### A complete 2PC coordinator, tested against crashes

The program in 15.3.5 (`transfer_2pc` and `recover`) implements the coordinator on top of these commands. The coordinator keeps its decision in a table `coord.tx_log`, and gives each participant a transaction identifier of the form `"{gid}@shard{N}"` (prepared-transaction identifiers are unique per **server**, and in the lab all four shards live on one server). It then injects crashes at the three dangerous moments. The transfer is between account 11 (shard 0) and account 3 (shard 2), 100 units each time:

```text
== 3. Two-phase commit: the four outcomes ==
3a. everything works
   [before] balance(11) = 1000, balance(3) = 1000, TOTAL = 1898900, prepared transactions: none
   decision: commit
   [after ] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: none
3b. a participant votes NO (the destination account does not exist)
   participant shard1 votes NO: ValueError: no such account
   decision: abort
   [after ] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: none
3c. the source has insufficient funds (the CHECK constraint fails before PREPARE is reached -> vote NO)
   participant shard0 votes NO: CheckViolation: new row for relation "accounts" violates check constraint "accounts_balance_check"
   decision: abort
   [after ] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: none
3d. coordinator crashes after both participants prepared, before deciding
   coordinator dies after phase 1, before deciding
   [in doubt] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: [(0, 't3d@shard0'), (2, 't3d@shard2')]
   another client trying to update account 11 while it is in doubt: canceling statement due to lock timeout
   ...now the whole database server restarts (all connections lost; prepared transactions are in the WAL)
   [after restart] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: [(0, 't3d@shard0'), (2, 't3d@shard2')]
   recovery: shard0 t3d@shard0: ABORT   (coordinator log says: nothing, so presumed abort)
   recovery: shard2 t3d@shard2: ABORT   (coordinator log says: abort)
   [recovered] balance(11) = 900, balance(3) = 1100, TOTAL = 1898900, prepared transactions: none
3e. coordinator crashes after logging COMMIT but after telling only the first participant
   coordinator dies after telling the FIRST participant to commit
   [half done] balance(11) = 800, balance(3) = 1100, TOTAL = 1898800, prepared transactions: [(2, 't3e@shard2')]
   recovery: shard2 t3e@shard2: COMMIT   (coordinator log says: commit)
   [recovered] balance(11) = 800, balance(3) = 1200, TOTAL = 1898900, prepared transactions: none
```

**3a. Success.** Both vote YES, the decision `commit` is logged, both commit. Total unchanged: $1{,}898{,}900$.

**3b. A participant votes NO** (destination account does not exist) and **3c** (insufficient funds: the `CHECK` constraint rejects the update before `PREPARE` is reached). One NO makes the decision `abort`; a participant that had already prepared is rolled back. Balances unchanged. Money is never created or destroyed.

**3d. The coordinator dies after both prepared, before deciding.** Both participants are **in doubt**: they promised to commit, hold the locks and **cannot decide alone**. The other client's update of account 11 simply **waits** (here a `lock timeout` after 500 ms), so the accounts are blocked until someone resolves the transaction. The whole database server was then restarted: the prepared transactions **survived the restart**, because they are in the WAL. Recovery asks the coordinator's log; with **no entry**, the rule is **presumed abort**: since a coordinator only sends COMMIT *after* logging it, no log entry proves nothing was ever committed, so abort is safe. Balances unchanged.

**3e. The coordinator dies after logging COMMIT and telling only the first participant.** The `half done` line is the most important output of the section: account 11 shows `800` (debited) while account 3 still shows `1100` (not yet credited), total $1{,}898{,}800$. For a moment a reader can see **half of the transaction**. 2PC guarantees **atomic outcome** (both will commit), not **instant visibility** on all participants at the same instant. Recovery read `commit` from the log and finished the second participant: account 3 became `1200`, total back to $1{,}898{,}900$.

### The costs of 2PC

1. **Blocking.** In 3d, participants wait for the coordinator while holding locks. If the coordinator is gone for a long time, so is access to those rows. The coordinator is a critical component: production designs replicate it (typically with a consensus protocol, 15.4.5).
2. **Latency.** Two sequential network round trips (prepare, then commit), and **three durable disk flushes in sequence** on the critical path (the participants' flush at PREPARE, the coordinator's log write, the participants' flush at COMMIT PREPARED). The lab measured 300 same-shard transfers against 300 transfers through 2PC:

```text
== 4. What 2PC costs: 300 same-shard transfers vs 300 cross-shard transfers (loopback network, durable commits) ==
   single-shard transaction:  0.39 ms each   |   two-phase commit across 2 shards:  1.07 ms each   (2.8x)
   TOTAL money after everything: 1898900
```

   A transaction took **0.39 ms** on one shard and **1.07 ms** with 2PC (2.8 times as long) on a loopback network. On a real network each round trip adds the RTT, so $T_{2PC} \gtrsim 2\,\text{RTT} + 3\,t_{\text{flush}}$.
3. **Lower throughput on hot rows.** Locks are held for the whole 2PC. If that takes $T$ seconds, **updates to one hot row are limited to $1/T$ per second**: with $T = 2$ ms, at most 500 per second, however large the cluster.
4. **Reduced availability.** A 2PC transaction needs *all* participants up: the chance that all participants are up is the product of their individual availabilities, so each additional shard involved lowers the chance that the transaction can succeed.

### Alternatives

- **Avoid cross-shard transactions**: pick a shard key so a transaction's rows live together (15.3.2).
- **Sagas** (doc 35): a chain of local transactions where each step has a compensating undo step; no locks held across steps, but intermediate states are visible and compensation logic is yours to write.
- **Replicate the participants and the coordinator with consensus** (Google Spanner, CockroachDB): a variant of two-phase commit, but a "participant" is a whole replica group that survives machine failures, which removes most of the blocking.
- Standards: the **XA** protocol and Microsoft's **MSDTC** (used by .NET's `TransactionScope` when a transaction spans several resources) are standardized forms of 2PC. *Three-phase commit* adds a step to avoid blocking but only works if the network never partitions, so it is rarely used.

## 15.4.5 Consensus Basics

Several parts of this document needed a group of machines to **agree on one thing despite failures**: who is the primary (15.1.7), which server owns which shard (the directory in 15.3.3), whether a transaction committed (15.4.4's coordinator). **Consensus** is the problem of getting nodes to agree on a value (or a sequence of values, a **log**) such that:

- **Agreement**: no two nodes decide differently.
- **Validity**: the decided value was proposed by someone.
- **Termination**: nodes eventually decide.

The **FLP result** shows that in a fully asynchronous network, even one crash makes it impossible to *guarantee* termination. Practical algorithms (**Paxos**, **Raft**, Zab) therefore always guarantee **safety** (never two different decisions), and guarantee **progress** only when the network behaves well enough for timeouts to work. Their full details are in doc 47. Here are the two ideas that every one of them rests on.

### Idea 1: majorities always overlap

A **quorum** is a group of nodes whose agreement counts as the group's agreement. Using a **majority** of $N$ nodes:

$$\text{majority}(N) = \left\lfloor \frac{N}{2} \right\rfloor + 1$$

**Any two majorities share at least one node.** Proof: two majorities together contain at least $2\,\text{majority}(N) \ge N+1 > N$ node-slots, but there are only $N$ nodes, so some node is counted in both (the pigeonhole principle). More generally, two quorums of sizes $q_1, q_2$ must overlap whenever $q_1 + q_2 > N$.

That shared node is what carries information from one decision to the next: whatever one majority agreed on, any later majority contains someone who knows it. The number of failures survivable is what remains after reserving a majority:

$$f = N - \text{majority}(N) = \left\lfloor \frac{N-1}{2} \right\rfloor \qquad\Longleftrightarrow\qquad N = 2f + 1$$

The lab verified this by brute force: for each $N$, every pair of majority-sized subsets shares a node, while two subsets **one node smaller** can miss each other:

```text
== 1. Majority quorums always intersect (brute force over every pair of quorums) ==
 N   majority   failures tolerated   every two majorities share a node?   two quorums of size (majority-1) can miss each other?
 1          1                    0   True                                 -
 2          2                    0   True                                 True
 3          2                    1   True                                 True
 4          3                    1   True                                 True
 5          3                    2   True                                 True
 6          4                    2   True                                 True
 7          4                    3   True                                 True
 8          5                    3   True                                 True
 9          5                    4   True                                 True
```

Observations: $N=3$ tolerates 1 failure, $N=5$ tolerates 2, $N=7$ tolerates 3. **$N=4$ tolerates only 1, the same as $N=3$**, and $N=2$ tolerates none: a fourth node adds cost and one more thing to fail without adding fault tolerance. This is why consensus clusters have an **odd** number of nodes, typically 3 or 5. The last column shows that the quorum must be *exactly* big enough: with one fewer, two groups can each believe they hold a majority, which is a split brain (15.1.7).

### Idea 2: at most one leader per term

Most consensus algorithms elect a **leader** that orders all changes. Elections are numbered by a **term** (a logical counter that only increases, replacing clocks). The rules:

- A node **votes for at most one candidate per term**.
- A candidate becomes leader of that term only with votes from a **majority**.

By Idea 1, two candidates cannot both gather a majority in the same term: the node in the overlap would have had to vote twice. The lab simulated 100,000 elections for 5 nodes, with random 1 to 3 candidates, shuffled message order and **20% of vote messages lost**, once with the correct rule (3 votes) and once with a broken rule (2 of 5 is enough):

```text
== 3. Leader election: at most one leader per term, because two majorities share a voter ==
majority of 5 = 3 votes            100,000 elections:  no leader (split vote)  17183   exactly one leader  82817   TWO or more leaders      0
BROKEN rule: only 2 of 5 votes     100,000 elections:  no leader (split vote)    234   exactly one leader  60492   TWO or more leaders  39274
```

- With the **majority rule**, in 17,183 elections nobody got 3 votes (a **split vote**; the nodes simply try again in a new term after a randomized timeout), 82,817 produced exactly one leader, and **in none were there two**. Safety held under heavy message loss; only progress was delayed.
- With the **broken rule**, 39,274 of the 100,000 elections produced **two leaders at once**: two nodes each believing they lead, the split-brain scenario of 15.1.7.

Once a leader exists, **log replication** works the same way: the leader appends an entry, sends it to followers, and the entry is **committed** when stored on a majority; then it is applied. If the leader fails, a new leader is elected by a majority, and that majority overlaps the one that committed the entry, so the new leader can be required to have every committed entry (Raft only lets a candidate win if its log is at least as up-to-date as the voter's).

### Quorum reads and writes in leaderless stores

Dynamo-style systems apply the overlap idea to reads and writes with $N$ replicas of each item: a write must reach $W$ replicas and a read must ask $R$ replicas. If

$$W + R > N$$

then every read set shares at least one replica with every write set, so a read sees the latest acknowledged write (by taking the newest version it receives). For $N=3$, $W=2$, $R=2$: $2+2=4>3$. Setting $W=1, R=1$ gives speed but only eventual consistency ($1+1 \not> 3$). This is the tunable consistency mentioned in 15.4.2. On its own it is **not** full linearizability (concurrent writes, sloppy quorums and failed partial writes need more machinery, doc 34).

### The consensus simulation program

```python
import random
from itertools import combinations

print("== 1. Majority quorums always intersect (brute force over every pair of quorums) ==")
print(" N   majority   failures tolerated   every two majorities share a node?   two quorums of size (majority-1) can miss each other?")
for n in range(1, 10):
    nodes = range(n)
    m = n // 2 + 1
    quorums = [set(q) for q in combinations(nodes, m)]
    always = all(a & b for a in quorums for b in quorums)
    small = [set(q) for q in combinations(nodes, m - 1)] if m > 1 else []
    miss = any(not (a & b) for a in small for b in small)
    print(f"{n:2d}   {m:8d}   {n - m:18d}   {str(always):34}   {str(miss) if small else '-'}")

print("\n== 2. A partition splits 3 replicas into {n1, n2} and {n3}: a CP store vs an AP store (simulation) ==")
class Replica:
    def __init__(self, name): self.name, self.value, self.version = name, None, 0
def cp_write(group, all_n, value, clock):
    if len(group) < all_n // 2 + 1: return False                # a minority side cannot reach a majority: refuse
    clock[0] += 1
    for r in group: r.value, r.version = value, clock[0]
    return True
def cp_read(group, all_n):
    if len(group) < all_n // 2 + 1: return "UNAVAILABLE"
    return max(group, key=lambda r: r.version).value
def ap_write(group, value, clock):
    clock[0] += 1
    for r in group: r.value, r.version = value, clock[0]        # always accepts, replicates only to the replicas it can reach
    return True

for mode in ("CP (writes need a majority)", "AP (always accept, merge later)"):
    reps = [Replica("n1"), Replica("n2"), Replica("n3")]; clock = [0]
    majority, minority = reps[:2], reps[2:]
    print(f"\n-- {mode}")
    if mode.startswith("CP"):
        cp_write(reps, 3, "x=0", clock)
        print("   before the partition: write x=0 to all replicas")
        print("   PARTITION. client 1 (majority side) writes x=1 ->", "accepted" if cp_write(majority, 3, "x=1", clock) else "REFUSED")
        print("   client 2 (minority side) writes x=2         ->", "accepted" if cp_write(minority, 3, "x=2", clock) else "REFUSED (unavailable)")
        print("   client 1 reads:", cp_read(majority, 3), "   client 2 reads:", cp_read(minority, 3))
        for r in minority: r.value, r.version = max(majority, key=lambda q: q.version).value, max(q.version for q in majority)   # heal: catch up
        print("   HEAL. all replicas now hold:", sorted({r.value for r in reps}), "-> consistent, nothing lost, but client 2 was unavailable during the partition")
    else:
        ap_write(reps, "x=0", clock)
        print("   before the partition: write x=0 to all replicas")
        print("   PARTITION. client 1 (majority side) writes x=1 -> accepted;  client 2 (minority side) writes x=2 -> accepted")
        ap_write(majority, "x=1", clock); ap_write(minority, "x=2", clock)
        print("   client 1 reads:", majority[0].value, "   client 2 reads:", minority[0].value, "  <- the two clients now see different values")
        winner = max(reps, key=lambda r: r.version)              # heal with last-writer-wins
        for r in reps: r.value, r.version = winner.value, winner.version
        print(f"   HEAL (last-writer-wins). all replicas now hold: {winner.value} -> available throughout, but client 1's accepted write x=1 was silently discarded")

print("\n== 3. Leader election: at most one leader per term, because two majorities share a voter ==")
def election(n, needed, rng, drop=0.2):
    votes_given, tally = {}, {}
    candidates = rng.sample(range(n), rng.randint(1, 3))
    order = [(c, v) for c in candidates for v in range(n)]
    rng.shuffle(order)                                           # the vote requests arrive in a random order, some are lost
    for c, v in order:
        if rng.random() < drop: continue
        if v not in votes_given:                                 # each node votes for at most ONE candidate per term
            votes_given[v] = c; tally[c] = tally.get(c, 0) + 1
    return [c for c, t in tally.items() if t >= needed]
for label, needed in (("majority of 5 = 3 votes", 3), ("BROKEN rule: only 2 of 5 votes", 2)):
    rng = random.Random(42); outcome = {0: 0, 1: 0, 2: 0, 3: 0}
    for _ in range(100000): outcome[len(election(5, needed, rng))] += 1
    print(f"{label:34} 100,000 elections:  no leader (split vote) {outcome[0]:6d}   exactly one leader {outcome[1]:6d}   TWO or more leaders {outcome[2] + outcome[3]:6d}")
```

### Where consensus is used in what we built

| Need | Done by consensus |
| --- | --- |
| Who is the primary of a shard after a failure (15.1.7) | A consensus store holds the leader record; the old leader loses it when it loses its majority (fencing) |
| The shard directory (15.3.3) | Small, rarely changed, must never be inconsistent: kept in etcd or ZooKeeper |
| The 2PC coordinator's decision log (15.4.4) | Replicated with consensus so the coordinator is not a single point of failure |
| Replicated shards in Spanner or CockroachDB | Each shard's replicas run Raft or Paxos |

---

# Key Takeaways

- **Scale up first.** Replication scales **reads** (each server must still apply every write: read capacity $n(C-W)$); only splitting the *data* scales writes.
- **Replication**: the primary streams its **WAL** to replicas, which replay it. Replicas are read-only. **Lag is never zero**, so a replica read can return the past; fix **read-your-writes** with the LSN-token pattern (or reading from the primary) and **monotonic reads** by sticking a user to one replica.
- **Asynchronous** replication is fast but an acknowledged commit can be **lost** on failover (the lab lost an acknowledged payment); **synchronous** replication prevents that at the cost of a round trip per commit and of **writes blocking** when the standby is gone (use quorum `ANY 1 (...)`). A commit error is an **unknown outcome**.
- **Failover** needs detection, a single decision, promotion and redirection, with **fencing** against **split brain**. **A replica is not a backup**: a `DROP TABLE` replicates instantly.
- **Partitioning** splits a table inside one server by **range** (time series, cheap `DROP` of old data: 3 ms vs 59 ms `DELETE`), **list** or **hash**. Queries are faster only when they filter on the **partition key** (**pruning**), and unique keys must include it. **Vertical** partitioning separates hot small columns from big cold ones (640 pages vs 16,667 for the same scan).
- **Sharding** splits data across servers; it is the last resort because it breaks joins, constraints, auto-increment ids and transactions across shards. Choose a **high-cardinality, evenly distributed shard key that appears in most queries**.
- **`hash mod N`** moves $N/(N+1)$ of the data when $N$ changes (80% for 4→5). **Logical shards + a directory** or **consistent hashing** move only about $1/(N+1)$ (all of it to the new server). With $V$ virtual nodes per server, the imbalance is $\approx \sqrt{(N-1)/(NV+1)}$.
- **Range sharding on increasing keys** creates a hot shard; **skewed traffic** creates hot keys even with perfect hashing (fix: salting, caching). **Scatter-gather** needs the right merge (average = total sum / total count, not the mean of averages), has tail-latency amplification $1-(1-p)^S$ and expensive deep pagination.
- **CAP**: during a partition choose **consistency (CP, unavailable on the minority side)** or **availability (AP, diverging replicas to merge)**; partitions cannot be avoided. **PACELC** adds that even without partitions you trade **latency for consistency**.
- **Two-phase commit** gives atomic commit across shards: **prepare** (durable YES vote, locks held) then **decide** (the coordinator's log entry is the commit point). It survives crashes and restarts (**presumed abort**), but **blocks** while the coordinator is down, shows half-done state briefly, and cost 2.8× the latency of a single-shard commit in the lab. Prefer designs that avoid cross-shard transactions, or sagas.
- **Consensus** rests on **majorities overlap** ($\lfloor N/2 \rfloor + 1$; tolerate $f=\lfloor (N-1)/2 \rfloor$ failures; use odd $N$) and **one vote per term**, which gives **at most one leader per term**. Raft and Paxos are developed in doc 47.
