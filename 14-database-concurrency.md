# 14 - Database Concurrency

A database that is correct for one user at a time is easy to build. The hard part is **many transactions running at the same time on the same data** and still producing results that make sense. This document covers:

1. **Isolation**: what can go wrong when transactions overlap (the *anomalies*), the four standard isolation levels, and the two anomalies the standard forgets (lost update and write skew).
2. **Concurrency control**: the machinery that implements isolation, namely **locks** (shared, exclusive, row, table) and **MVCC** (multi-version concurrency control).
3. **Deadlocks**: how transactions end up waiting for each other forever, how the database detects it, and how to prevent it.

Depends on: doc 13 (transactions, ACID, the first look at isolation in 13.4.3), doc 12 (pages, WAL, why old row versions occupy space) and doc 02 (mutexes, the four deadlock conditions).

> **How the examples were checked.** All SQL sessions in this document ran on a real **PostgreSQL 16.15** server (doc 13's transcripts were taken on a newer major version; everything shown here behaves the same in both, and the few version-sensitive details are flagged). Sessions labelled `A=#`, `B=#`, `C=#` are **separate connections** driven by a script that issues one statement at a time in the order shown, so the interleavings are exactly reproducible. Two conventions in the transcripts:
>
> - Lines starting with `--` are annotations added by the script, not server output.
> - When a statement **blocks** on a lock, its result is printed later, right after the command that released the lock (that is when the server actually returned it).
>
> The retry wrapper in 14.1.7 was run in **Python (psycopg), JavaScript (`pg`), C++ and C (libpq)** against that server and printed identical results in all four. The C and C++ programs were compiled against the real `libpq.so`; this sandbox has no `libpq-dev` headers, so they were built with a 25-line stand-in header declaring the same prototypes. With `libpq-dev` installed, `#include <libpq-fe.h>` is the only difference. The **C#** snippet is illustrative (no .NET runtime was available). The wait-for-graph detector in 14.3.2 and the serializability checker in 14.0 are pure programs and were run as shown. Behaviour of **other databases** (MySQL, SQL Server, Oracle) is taken from their documentation and is marked as not tested here.

---

# 14.0 Foundations: Schedules and Serializability

## 14.0.1 Why Not Just Run Transactions One at a Time?

Running transactions strictly one after another (a **serial** execution) is always correct, because each transaction sees a consistent database left by the previous one. It is also far too slow: while one transaction waits for the disk or for a user's network round trip, the CPU and every other client sit idle. Databases therefore **interleave** the operations of many transactions. The goal of concurrency control is:

> Allow interleaving for speed, but guarantee the result is **equivalent to some serial execution** (serializability), or, at weaker levels, equivalent except for a few precisely-defined anomalies.

## 14.0.2 Schedules

A **schedule** is the actual time-ordered sequence of operations of several transactions. Notation: $r_i(x)$ = transaction $T_i$ reads item $x$; $w_i(x)$ = $T_i$ writes $x$; $c_i$ = $T_i$ commits.

Two operations **conflict** when all three hold:

1. they belong to **different** transactions,
2. they access the **same** item,
3. **at least one** of them is a write.

Conflicting operations are the only ones whose relative order matters: two reads can be swapped freely; so can operations on different items.

A schedule is **conflict-serializable** when it can be turned into a serial schedule by swapping only adjacent *non-conflicting* operations. There is a simple test using the **precedence graph** (also called serialization graph) $G(S)$:

- one node per transaction,
- an edge $T_i \rightarrow T_j$ whenever an operation of $T_i$ conflicts with, **and comes before**, an operation of $T_j$.

$$S \text{ is conflict-serializable} \iff G(S) \text{ has no cycle}$$

If the graph is acyclic, any topological order of it is an equivalent serial order. If it has a cycle, no serial order can reproduce the same results: $T_i$ must come before $T_j$ and $T_j$ before $T_i$.

This program builds the graph and finds a cycle (or an equivalent serial order):

```python
import re
from itertools import permutations

def parse(schedule):
    """'r1(x) w2(x) c1' -> [('r', 1, 'x'), ('w', 2, 'x')]  (commit markers are ignored)"""
    return [(m[0], int(m[1]), m[2]) for m in re.findall(r"([rw])(\d+)\((\w+)\)", schedule)]

def precedence_graph(ops):
    """edge Ti -> Tj when an operation of Ti conflicts with a LATER operation of Tj:
       same item, different transactions, at least one of the two is a write."""
    edges = set()
    for i, (k1, t1, x1) in enumerate(ops):
        for k2, t2, x2 in ops[i + 1:]:
            if x1 == x2 and t1 != t2 and "w" in (k1, k2):
                edges.add((t1, t2))
    return edges

def find_cycle(nodes, edges):
    color, stack = {n: 0 for n in nodes}, []          # 0 = new, 1 = on current path, 2 = finished
    def dfs(n):
        color[n] = 1; stack.append(n)
        for a, b in sorted(edges):
            if a != n:
                continue
            if color[b] == 1:
                return stack[stack.index(b):] + [b]
            if color[b] == 0 and (c := dfs(b)):
                return c
        color[n] = 2; stack.pop()
    for n in sorted(nodes):
        if color[n] == 0 and (c := dfs(n)):
            return c

def analyse(name, schedule):
    ops = parse(schedule)
    txs = sorted({t for _, t, _ in ops})
    edges = precedence_graph(ops)
    cycle = find_cycle(txs, edges)
    print(f"{name}\n  schedule: {schedule}")
    print("  edges   :", ", ".join(f"T{a}->T{b}" for a, b in sorted(edges)) or "(none)")
    if cycle:
        print("  cycle   :", " -> ".join(f"T{t}" for t in cycle), " => NOT conflict-serializable")
    else:
        # a topological order of the acyclic graph is an equivalent serial order
        for order in permutations(txs):
            pos = {t: i for i, t in enumerate(order)}
            if all(pos[a] < pos[b] for a, b in edges):
                print("  cycle   : none => serializable, equivalent serial order:", " then ".join(f"T{t}" for t in order))
                break
    print()

analyse("Lost update (both read x, both write x)", "r1(x) r2(x) w1(x) w2(x)")
analyse("Non-repeatable read (T1 reads x twice, T2 writes x between)", "r1(x) w2(x) r1(x)")
analyse("Write skew (doctors: each reads x and y, writes a different one)", "r1(x) r1(y) r2(x) r2(y) w1(x) w2(y)")
analyse("Interleaved on different items", "r1(x) r2(y) w1(x) w2(y)")
analyse("Interleaved but equivalent to T1 then T2", "r1(x) w1(x) r2(x) r1(y) w1(y) w2(x)")
```

Output:

```text
Lost update (both read x, both write x)
  schedule: r1(x) r2(x) w1(x) w2(x)
  edges   : T1->T2, T2->T1
  cycle   : T1 -> T2 -> T1  => NOT conflict-serializable

Non-repeatable read (T1 reads x twice, T2 writes x between)
  schedule: r1(x) w2(x) r1(x)
  edges   : T1->T2, T2->T1
  cycle   : T1 -> T2 -> T1  => NOT conflict-serializable

Write skew (doctors: each reads x and y, writes a different one)
  schedule: r1(x) r1(y) r2(x) r2(y) w1(x) w2(y)
  edges   : T1->T2, T2->T1
  cycle   : T1 -> T2 -> T1  => NOT conflict-serializable

Interleaved on different items
  schedule: r1(x) r2(y) w1(x) w2(y)
  edges   : (none)
  cycle   : none => serializable, equivalent serial order: T1 then T2

Interleaved but equivalent to T1 then T2
  schedule: r1(x) w1(x) r2(x) r1(y) w1(y) w2(x)
  edges   : T1->T2
  cycle   : none => serializable, equivalent serial order: T1 then T2
```

Reading the first case: $r_1(x)$ comes before $w_2(x)$ (edge $T_1 \rightarrow T_2$) and $r_2(x)$ comes before $w_1(x)$ (edge $T_2 \rightarrow T_1$). That cycle **is** the lost update. Each of the anomalies in 14.1 is, formally, a schedule whose precedence graph contains a cycle (or, for dirty reads, a read of data from a transaction that later aborts). The isolation levels are different answers to the question "which of these cycles do we tolerate in exchange for speed?"

---

# 14.1 Isolation

## 14.1.1 The Anomalies

| Anomaly | What happens | Schedule |
| --- | --- | --- |
| **Dirty read** | $T_2$ reads a value written by $T_1$ **before $T_1$ commits**; $T_1$ then aborts, so $T_2$ acted on data that never existed | $w_1(x)\ r_2(x)\ a_1$ |
| **Non-repeatable read** | $T_1$ reads a row twice and gets different values because $T_2$ committed a change in between | $r_1(x)\ w_2(x)\ c_2\ r_1(x)$ |
| **Phantom read** | $T_1$ runs the same *query* twice and gets a different **set of rows** because $T_2$ inserted or deleted matching rows | $r_1(\text{pred})\ w_2(\text{insert})\ c_2\ r_1(\text{pred})$ |
| **Lost update** | $T_1$ and $T_2$ read the same value, each computes a new value from it, both write: one overwrites the other | $r_1(x)\ r_2(x)\ w_1(x)\ w_2(x)$ |
| **Write skew** | $T_1$ and $T_2$ read overlapping data, then write **different** rows; each write is valid alone, but together they break a rule | $r_1(x)\ r_1(y)\ r_2(x)\ r_2(y)\ w_1(x)\ w_2(y)$ |

The SQL standard defines the isolation levels using only the first three. Lost update and write skew are not in the standard's list, yet they cause the most real bugs. All five are demonstrated below on the table from doc 13:

```sql
CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance NUMERIC(12,2) NOT NULL CHECK (balance >= 0));
INSERT INTO accounts VALUES (1, 'Asha', 1000.00), (2, 'Ravi', 500.00);
CREATE TABLE orders_demo (id INTEGER PRIMARY KEY, amount INTEGER NOT NULL);
INSERT INTO orders_demo VALUES (1, 100), (2, 200), (3, 300);
```

### Dirty read: asked for, but never allowed by PostgreSQL

Session B requests the weakest level, **Read Uncommitted**, which in the standard permits dirty reads. A has changed Asha's balance to 0 but not committed:

```text
A=# BEGIN;
BEGIN
A=# UPDATE accounts SET balance = 0 WHERE id = 1;
UPDATE 1
B=# BEGIN ISOLATION LEVEL READ UNCOMMITTED;
BEGIN
B=# SHOW transaction_isolation;
 transaction_isolation
-----------------------
 read uncommitted
(1 row)
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)
B=# COMMIT;
COMMIT
A=# ROLLBACK;
ROLLBACK
```

B still saw 1000.00. PostgreSQL accepts `READ UNCOMMITTED` (and even reports it) but **implements it as Read Committed**: a dirty read is impossible in PostgreSQL at any level. If B had read 0 and then A rolled back, B would have acted on a balance that never existed.

### Non-repeatable read at Read Committed

```text
B=# BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)
A=# UPDATE accounts SET balance = balance + 100 WHERE id = 1;
UPDATE 1
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1100.00
(1 row)
B=# COMMIT;
COMMIT
```

Inside one transaction, the same `SELECT` returned 1000.00 and then 1100.00. (A ran in autocommit mode, so its update was committed immediately.) At Read Committed **every statement takes a fresh snapshot** of the committed data.

### Phantom read at Read Committed

```text
B=# BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
B=# SELECT COUNT(*), SUM(amount) FROM orders_demo WHERE amount >= 100;
 count | sum
-------+-----
     3 | 600
(1 row)
A=# INSERT INTO orders_demo VALUES (4, 400);
INSERT 0 1
B=# SELECT COUNT(*), SUM(amount) FROM orders_demo WHERE amount >= 100;
 count | sum
-------+------
     4 | 1000
(1 row)
B=# COMMIT;
COMMIT
A=# DELETE FROM orders_demo WHERE id = 4;
DELETE 1
```

No existing row changed (so no row-level lock or "re-read the row" fix can help); a **new row appeared** in the range that B's query describes. A report that sums an order range twice inside one transaction would show two different totals.

### Repeatable Read: a stable snapshot

```text
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1100.00
(1 row)
B=# SELECT COUNT(*) FROM orders_demo;
 count
-------
     3
(1 row)
A=# UPDATE accounts SET balance = balance + 100 WHERE id = 1;
UPDATE 1
A=# INSERT INTO orders_demo VALUES (5, 500);
INSERT 0 1
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1100.00
(1 row)
B=# SELECT COUNT(*) FROM orders_demo;
 count
-------
     3
(1 row)
```

A committed both a changed row and a new row; B saw neither. At Repeatable Read, PostgreSQL gives the transaction **one snapshot, taken at its first query, for its whole life**. That prevents non-repeatable reads **and** phantoms (stronger than the SQL standard requires at this level). The price appears when B tries to *write* a row that changed after its snapshot:

```text
B=# UPDATE accounts SET balance = balance - 50 WHERE id = 1;
ERROR:  could not serialize access due to concurrent update
B=# ROLLBACK;
ROLLBACK
```

B's decision (and any arithmetic) was based on a version of the row that is no longer the latest. Silently applying the change would be a lost update, so the database **aborts B** and expects the application to retry (14.1.7).

## 14.1.2 The Four Levels

The standard defines levels by the anomalies they must prevent:

| Level | Dirty read | Non-repeatable read | Phantom |
| --- | --- | --- | --- |
| **Read Uncommitted** | possible | possible | possible |
| **Read Committed** | prevented | possible | possible |
| **Repeatable Read** | prevented | prevented | possible (by the standard) |
| **Serializable** | prevented | prevented | prevented |

The standard says what is *allowed*, not how it is *built*, so real databases differ. What PostgreSQL does, verified by the sessions in this document:

| Level in PostgreSQL | Snapshot taken | Dirty read | Non-repeatable read | Phantom | Lost update (read-modify-write in the app) | Write skew |
| --- | --- | --- | --- | --- | --- | --- |
| Read Uncommitted | = Read Committed | no | yes | yes | yes | yes |
| **Read Committed** (default) | per **statement** | no | **yes** | **yes** | **yes** | **yes** |
| **Repeatable Read** | per **transaction** | no | no | **no** | no (second writer aborted, `40001`) | **yes** |
| **Serializable** | per transaction + dependency tracking | no | no | no | no | no (aborted with `40001`) |

Defaults and implementations elsewhere (from the vendors' documentation, **not tested here**):

| Database | Default level | Notes |
| --- | --- | --- |
| **PostgreSQL** | Read Committed | MVCC. Repeatable Read is snapshot isolation. Serializable is SSI (14.1.5) |
| **MySQL (InnoDB)** | **Repeatable Read** | MVCC for plain `SELECT`. Locking reads and writes use *next-key locks* (a record lock plus a lock on the gap before it), which also block phantoms for those statements. Read Uncommitted truly allows dirty reads |
| **SQL Server** | Read Committed, implemented with **locks** unless the `READ_COMMITTED_SNAPSHOT` option is on | Optional row-versioning (`SNAPSHOT` isolation). Serializable uses key-range locks |
| **Oracle** | Read Committed | MVCC. Offers only Read Committed, Serializable (which is really snapshot isolation, so write skew is possible) and Read Only |
| **SQLite** | Serializable | One writer at a time (doc 13) |

Always check what your own database means by a level name before relying on it.

The level is chosen per transaction:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
-- or: BEGIN; SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;   (must be before the first query)
-- default for all new transactions: SET default_transaction_isolation = 'repeatable read';
```

## 14.1.3 Lost Update, and Four Ways to Prevent It

The classic bug is **read, compute in the application, write back**. Two clients withdraw 100 and 200 from a balance of 1000 (expected result 700), with default Read Committed:

```text
A=# BEGIN;
BEGIN
B=# BEGIN;
BEGIN
A=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)

-- the application computes 1000 - 100 = 900 (A) and 1000 - 200 = 800 (B)
A=# UPDATE accounts SET balance = 900 WHERE id = 1;
UPDATE 1
B=# UPDATE accounts SET balance = 800 WHERE id = 1;
-- B's statement is still WAITING (blocked)  [needs A's row lock]
A=# COMMIT;
COMMIT
UPDATE 1
B=# COMMIT;
COMMIT
A=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
  800.00
(1 row)
```

The row lock made B **wait** for A, but once A committed, B simply wrote its own precomputed 800. A's withdrawal vanished. Locks protect a row *while it is being written*; they do not protect a value that was *read earlier* and is now stale. Four fixes:

**Fix 1: let the database do the arithmetic.** The expression `balance - 200` is evaluated *when B's statement actually runs*. After waiting, PostgreSQL re-reads the latest committed version of the row and recomputes:

```text
A=# BEGIN;
BEGIN
B=# BEGIN;
BEGIN
A=# UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE 1
B=# UPDATE accounts SET balance = balance - 200 WHERE id = 1;
-- B's statement is still WAITING (blocked)
A=# COMMIT;
COMMIT
UPDATE 1
B=# COMMIT;
COMMIT
A=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
  700.00
(1 row)
```

This is the best fix whenever the new value can be written as an expression of the old one (counters, balances, stock levels). It needs no extra locking and no retry. (In PostgreSQL at Read Committed the waiting `UPDATE` re-checks its `WHERE` clause against the new row version too, so a condition such as `WHERE balance >= 200` is evaluated against the up-to-date row.)

**Fix 2: lock the row when you read it** (`SELECT ... FOR UPDATE`, pessimistic locking). Anyone else who wants to lock or change the row waits until the transaction ends:

```text
A=# BEGIN;
BEGIN
B=# BEGIN;
BEGIN
A=# SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
 balance
---------
 1000.00
(1 row)
B=# SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
-- B's statement is still WAITING (blocked)  [the row is locked by A]
A=# UPDATE accounts SET balance = 900 WHERE id = 1;
UPDATE 1
A=# COMMIT;
COMMIT
 balance
---------
  900.00
(1 row)
B=# UPDATE accounts SET balance = 900 - 200 WHERE id = 1;
UPDATE 1
B=# COMMIT;
COMMIT
A=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
  700.00
(1 row)
```

B's blocked `SELECT ... FOR UPDATE` returned **900.00**, the value *after* A's commit, not the 1000.00 it would have seen without the lock. Use this when the new value depends on logic that cannot be expressed in one SQL statement.

**Fix 3: optimistic concurrency with a version column.** Read without locking, remember the version, and make the write conditional on the version still being the same. Zero updated rows means someone else got there first:

```sql
ALTER TABLE accounts ADD COLUMN version INTEGER NOT NULL DEFAULT 0;
```

```text
A=# SELECT balance, version FROM accounts WHERE id = 1;
 balance | version
---------+---------
 1000.00 |       0
(1 row)
B=# SELECT balance, version FROM accounts WHERE id = 1;
 balance | version
---------+---------
 1000.00 |       0
(1 row)
A=# UPDATE accounts SET balance = 900, version = version + 1 WHERE id = 1 AND version = 0;
UPDATE 1
B=# UPDATE accounts SET balance = 800, version = version + 1 WHERE id = 1 AND version = 0;
UPDATE 0

-- B's UPDATE reports 0 rows: its version is stale, so the application re-reads and retries
B=# SELECT balance, version FROM accounts WHERE id = 1;
 balance | version
---------+---------
  900.00 |       1
(1 row)
B=# UPDATE accounts SET balance = 700, version = version + 1 WHERE id = 1 AND version = 1;
UPDATE 1
A=# SELECT balance, version FROM accounts WHERE id = 1;
 balance | version
---------+---------
  700.00 |       2
(1 row)
```

No lock is held while the user or application thinks, so this suits **web forms and long "read, edit, save" flows** with rare conflicts. It is also how HTTP `ETag` + `If-Match` is implemented (doc 17). With frequent conflicts, optimistic retries waste work, and pessimistic locking is better.

**Fix 4: a higher isolation level.** At Repeatable Read (or Serializable) the second writer is aborted instead of overwriting:

```text
A=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)
B=# SELECT balance FROM accounts WHERE id = 1;
 balance
---------
 1000.00
(1 row)
A=# UPDATE accounts SET balance = 900 WHERE id = 1;
UPDATE 1
B=# UPDATE accounts SET balance = 800 WHERE id = 1;
-- B's statement is still WAITING (blocked)
A=# COMMIT;
COMMIT
ERROR:  could not serialize access due to concurrent update
B=# ROLLBACK;
ROLLBACK
```

This is correct but moves the work to the application: it **must** retry the whole transaction (14.1.7).

## 14.1.4 Write Skew

Lost update involves two transactions writing the **same** row, so row locks and "concurrent update" checks catch it. **Write skew** is subtler: the transactions write **different** rows, so there is no write-write conflict at all, yet together they violate a rule that spans rows.

Rule: **at least one doctor must stay on call.** Asha and Ravi are both on call and both try to go off call at the same moment:

```sql
CREATE TABLE doctors (name TEXT PRIMARY KEY, on_call BOOLEAN NOT NULL);
INSERT INTO doctors VALUES ('Asha', true), ('Ravi', true);
```

```text
A=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       2
(1 row)
B=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       2
(1 row)

-- each sees 2, so each concludes it is safe to leave
A=# UPDATE doctors SET on_call = false WHERE name = 'Asha';
UPDATE 1
B=# UPDATE doctors SET on_call = false WHERE name = 'Ravi';
UPDATE 1
A=# COMMIT;
COMMIT
B=# COMMIT;
COMMIT
A=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       0
(1 row)
```

Zero doctors on call. Each transaction was correct against its own snapshot; the combination is not serializable (the schedule is exactly the "write skew" case in 14.0.2, with a precedence-graph cycle). Snapshot isolation cannot see this, because the transactions never touched a common row. Typical real-world forms: double-booking a room or seat (check "free", then insert), enforcing a username or a limit across rows, keeping a sum within a budget.

### Fix A: Serializable

The same schedule at `SERIALIZABLE`:

```text
A=# BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
B=# BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
A=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       2
(1 row)
B=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       2
(1 row)
A=# UPDATE doctors SET on_call = false WHERE name = 'Asha';
UPDATE 1
B=# UPDATE doctors SET on_call = false WHERE name = 'Ravi';
UPDATE 1
A=# COMMIT;
COMMIT
B=# COMMIT;
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
-- SQLSTATE of B's failure: 40001
A=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       1
(1 row)
```

PostgreSQL's Serializable level, **Serializable Snapshot Isolation (SSI)**, runs transactions on snapshots (no blocking), but additionally records which transactions *read* data that a concurrent transaction *wrote*. Such a "read here, concurrently written there" link is called an **rw-antidependency**. A cycle in snapshot isolation always contains two consecutive rw-antidependencies between concurrent transactions, so SSI watches for that pattern and aborts one participant (the "pivot") when it appears. Properties worth knowing:

- Reads never block and writes do not wait because of it; conflicts are detected and resolved by **aborting** (optimistic), with SQLSTATE **`40001`**.
- It can occasionally abort a transaction although no real cycle would have formed (**false positives**), so retries must be expected even without "real" conflicts.
- The aborted transaction, when retried, now sees the other's committed changes:

```text
B=# BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
B=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       1
(1 row)

-- now B sees 1, so the application refuses to go off call
B=# ROLLBACK;
ROLLBACK
```

### Fix B: lock the rows the decision depends on

At a lower level, make the *reads that drive the decision* lock the rows, so the second transaction waits and then re-evaluates:

```text
A=# BEGIN;
BEGIN
B=# BEGIN;
BEGIN
A=# SELECT name FROM doctors WHERE on_call FOR UPDATE;
 name
------
 Asha
 Ravi
(2 rows)
B=# SELECT name FROM doctors WHERE on_call FOR UPDATE;
-- B's statement is still WAITING (blocked)
A=# UPDATE doctors SET on_call = false WHERE name = 'Asha';
UPDATE 1
A=# COMMIT;
COMMIT
 name
------
 Ravi
(1 row)
B=# SELECT COUNT(*) AS on_call FROM doctors WHERE on_call;
 on_call
---------
       1
(1 row)

-- B re-evaluated after A committed: only Ravi is on call, so B must not leave
B=# ROLLBACK;
ROLLBACK
```

This works when the rows involved already exist. It cannot protect against **phantoms** (a conflicting row that does not exist yet, such as two bookings for the same free slot). For those, use Serializable, a `UNIQUE`/exclusion constraint that makes the database itself reject the second row, or an explicit lock on a parent row that all competing transactions take first.

## 14.1.5 Which Level Should You Use?

| Situation | Choice |
| --- | --- |
| Typical web request: independent reads and single-row writes, counters via `UPDATE x = x + n` | **Read Committed** (default). Fast, no retries needed for most code |
| A report or export needs **one consistent view** across several queries | **Repeatable Read**, ideally `READ ONLY` (never aborted by conflicts) |
| Business rules spanning several rows, hard to express as constraints | **Serializable**, with a retry wrapper. Or explicit locks / constraints |
| Money, inventory, booking | Constraints (`CHECK`, `UNIQUE`, foreign keys) first, then atomic `UPDATE`s, then locks or Serializable for the rest |

Higher isolation is not free: more aborted work to retry, and (in lock-based systems) less concurrency. The pattern that scales is: **keep the default level, push rules into constraints and atomic statements, and use stronger isolation only for the few transactions whose correctness needs it.**

## 14.1.6 Everything Above in One Picture

```text
                         dirty    non-repeatable   phantom   lost update   write skew
                         read     read                       (app-side)
 Read Committed (PG)      no          YES            YES        YES           YES
 Repeatable Read (PG)     no          no             no         abort (40001) YES
 Serializable (PG)        no          no             no         abort (40001) abort (40001)
```

## 14.1.7 Retrying Aborted Transactions

Several outcomes above ended with "the application must retry". Two SQLSTATE codes mean "the database aborted this transaction, but running it again may succeed":

| SQLSTATE | Name | Cause |
| --- | --- | --- |
| **`40001`** | `serialization_failure` | Concurrent update at Repeatable Read, or SSI dependency at Serializable |
| **`40P01`** | `deadlock_detected` | The transaction was chosen as the victim of a deadlock (14.3) |

The rules for a correct retry wrapper:

1. Retry the **whole transaction** from `BEGIN`, re-reading everything (its earlier reads are stale).
2. Retry **only** these error codes; other errors are bugs or constraint violations and retrying only repeats them.
3. Limit attempts, and wait a **random, growing** delay (exponential backoff with jitter) so that the conflicting transactions do not collide again in lockstep.
4. The work inside must have **no external side effects** (emails, HTTP calls, queue publishes), or it will repeat them. Do those *after* commit, or record them in the same transaction (outbox pattern, later documents).
5. The failing statement may be the `COMMIT` itself (SSI checks at commit time, as in the example above), so the `COMMIT` belongs *inside* the retried block.

The test used for all five implementations below is the doctors scenario at Serializable: "Asha" starts first, "Ravi" 30 ms later; each decides after a 150 ms pause, so their transactions overlap. Asha commits first; Ravi is aborted with `40001`, retries, and (now seeing one doctor on call) correctly stays on call.

**Python** (psycopg 3; run):

```python
import random
import threading
import time

import psycopg
from psycopg import errors

DSN = "host=127.0.0.1 port=5433 user=postgres dbname=demo"
RETRYABLE = (errors.SerializationFailure, errors.DeadlockDetected)      # SQLSTATE 40001 and 40P01


def run_transaction(conn, work, isolation="SERIALIZABLE", max_attempts=5):
    """Run work(conn) inside BEGIN..COMMIT. If the database aborts it with a serialization
    failure or a deadlock, repeat the WHOLE transaction after a randomized, growing delay."""
    for attempt in range(1, max_attempts + 1):
        conn.execute(f"BEGIN ISOLATION LEVEL {isolation}")
        try:
            result = work(conn)
            conn.execute("COMMIT")
            return result, attempt
        except RETRYABLE:
            conn.execute("ROLLBACK")                        # the server already aborted; this just ends the block
            if attempt == max_attempts:
                raise
            time.sleep(random.uniform(0, 0.02 * 2 ** attempt))   # exponential backoff with jitter
        except Exception:
            conn.execute("ROLLBACK")
            raise


def go_off_call(conn, name):
    """Business rule: at least one doctor must remain on call."""
    on_call = conn.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
    time.sleep(0.15)                                        # the decision takes a moment, so the two transactions overlap
    if on_call < 2:
        return "stayed on call (someone else already left)"
    conn.execute("UPDATE doctors SET on_call = false WHERE name = %s", (name,))
    return "went off call"


def worker(name, delay, report):
    time.sleep(delay)
    conn = psycopg.connect(DSN, autocommit=True)
    outcome, attempts = run_transaction(conn, lambda c: go_off_call(c, name))
    report.append(f"{name}: {outcome}  (attempts: {attempts})")
    conn.close()


setup = psycopg.connect(DSN, autocommit=True)
setup.execute("DROP TABLE IF EXISTS doctors")
setup.execute("CREATE TABLE doctors (name TEXT PRIMARY KEY, on_call BOOLEAN NOT NULL)")
setup.execute("INSERT INTO doctors VALUES ('Asha', true), ('Ravi', true)")

report = []
threads = [threading.Thread(target=worker, args=("Asha", 0.00, report)),
           threading.Thread(target=worker, args=("Ravi", 0.03, report))]
[t.start() for t in threads]
[t.join() for t in threads]
print("\n".join(sorted(report)))
print("doctors still on call:", setup.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0])
```

**JavaScript** (`pg` 8.23; run):

```js
const { Client } = require("pg");

const CONN = { host: "127.0.0.1", port: 5433, user: "postgres", database: "demo" };
const RETRYABLE = new Set(["40001", "40P01"]);          // serialization_failure, deadlock_detected
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Run work(client) inside BEGIN..COMMIT; on a serialization failure or deadlock, repeat the WHOLE transaction.
async function runTransaction(client, work, { isolation = "SERIALIZABLE", maxAttempts = 5 } = {}) {
  for (let attempt = 1; ; attempt++) {
    await client.query(`BEGIN ISOLATION LEVEL ${isolation}`);
    try {
      const result = await work(client);
      await client.query("COMMIT");
      return { result, attempt };
    } catch (err) {
      await client.query("ROLLBACK");
      if (!RETRYABLE.has(err.code) || attempt === maxAttempts) throw err;
      await sleep(Math.random() * 20 * 2 ** attempt);   // exponential backoff with jitter
    }
  }
}

async function goOffCall(client, name) {
  const { rows } = await client.query("SELECT count(*)::int AS n FROM doctors WHERE on_call");
  await sleep(150);                                     // the decision takes a moment, so the transactions overlap
  if (rows[0].n < 2) return "stayed on call (someone else already left)";
  await client.query("UPDATE doctors SET on_call = false WHERE name = $1", [name]);
  return "went off call";
}

async function worker(name, delay, report) {
  await sleep(delay);
  const client = new Client(CONN);
  await client.connect();
  const { result, attempt } = await runTransaction(client, (c) => goOffCall(c, name));
  report.push(`${name}: ${result}  (attempts: ${attempt})`);
  await client.end();
}

(async () => {
  const setup = new Client(CONN);
  await setup.connect();
  await setup.query("DROP TABLE IF EXISTS doctors");
  await setup.query("CREATE TABLE doctors (name TEXT PRIMARY KEY, on_call BOOLEAN NOT NULL)");
  await setup.query("INSERT INTO doctors VALUES ('Asha', true), ('Ravi', true)");

  const report = [];
  await Promise.all([worker("Asha", 0, report), worker("Ravi", 30, report)]);
  console.log(report.sort().join("\n"));
  const { rows } = await setup.query("SELECT count(*)::int AS n FROM doctors WHERE on_call");
  console.log("doctors still on call:", rows[0].n);
  await setup.end();
})();
```

Why `err.code`: the `pg` driver puts the SQLSTATE of a server error in `err.code`. Note that Node's single thread does not make this safe: the two `worker`s are interleaved by the event loop at every `await`, exactly like two threads (doc 16).

**C++** (libpq; RAII wrappers close connections and free results automatically; run):

```cpp
#include <libpq-fe.h>

#include <algorithm>
#include <chrono>
#include <iostream>
#include <memory>
#include <mutex>
#include <random>
#include <stdexcept>
#include <string>
#include <thread>
#include <utility>
#include <vector>

using namespace std::chrono_literals;

struct SqlError : std::runtime_error {
    std::string sqlstate;
    SqlError(std::string state, const std::string& msg) : std::runtime_error(msg), sqlstate(std::move(state)) {}
};

using Conn = std::unique_ptr<PGconn, decltype(&PQfinish)>;       // RAII: the connection closes itself
using Result = std::unique_ptr<PGresult, decltype(&PQclear)>;     // RAII: the result is always freed

Result exec(PGconn* c, const std::string& sql, const std::vector<std::string>& params = {}) {
    std::vector<const char*> values;
    for (const auto& p : params) values.push_back(p.c_str());
    Result r(PQexecParams(c, sql.c_str(), static_cast<int>(values.size()), nullptr,
                          values.empty() ? nullptr : values.data(), nullptr, nullptr, 0), &PQclear);
    ExecStatusType st = PQresultStatus(r.get());
    if (st != PGRES_COMMAND_OK && st != PGRES_TUPLES_OK) {
        const char* state = PQresultErrorField(r.get(), PG_DIAG_SQLSTATE);
        throw SqlError(state ? state : "", PQerrorMessage(c));
    }
    return r;
}

// Run work(conn) inside BEGIN..COMMIT. A serialization failure (40001) or deadlock (40P01) repeats the WHOLE transaction.
template <class Work>
std::pair<std::string, int> runTransaction(PGconn* c, Work work, int maxAttempts = 5) {
    static thread_local std::mt19937 rng{std::random_device{}()};
    for (int attempt = 1;; ++attempt) {
        exec(c, "BEGIN ISOLATION LEVEL SERIALIZABLE");
        try {
            std::string result = work(c);
            exec(c, "COMMIT");                                    // a serialization failure can surface here, too
            return {result, attempt};
        } catch (const SqlError& e) {
            try { exec(c, "ROLLBACK"); } catch (const SqlError&) {}
            const bool retryable = e.sqlstate == "40001" || e.sqlstate == "40P01";
            if (!retryable || attempt == maxAttempts) throw;
            std::uniform_real_distribution<double> jitter(0.0, 20.0 * (1 << attempt));   // exponential backoff + jitter
            std::this_thread::sleep_for(std::chrono::milliseconds(static_cast<int>(jitter(rng))));
        }
    }
}

std::string goOffCall(PGconn* c, const std::string& name) {
    Result r = exec(c, "SELECT count(*) FROM doctors WHERE on_call");
    int onCall = std::stoi(PQgetvalue(r.get(), 0, 0));
    std::this_thread::sleep_for(150ms);                            // the decision takes a moment, so the transactions overlap
    if (onCall < 2) return "stayed on call (someone else already left)";
    exec(c, "UPDATE doctors SET on_call = false WHERE name = $1", {name});
    return "went off call";
}

int main() {
    const char* dsn = "host=127.0.0.1 port=5433 user=postgres dbname=demo";
    Conn setup(PQconnectdb(dsn), &PQfinish);
    exec(setup.get(), "DROP TABLE IF EXISTS doctors");
    exec(setup.get(), "CREATE TABLE doctors (name TEXT PRIMARY KEY, on_call BOOLEAN NOT NULL)");
    exec(setup.get(), "INSERT INTO doctors VALUES ('Asha', true), ('Ravi', true)");

    std::vector<std::string> report;
    std::mutex reportMutex;
    auto worker = [&](std::string name, std::chrono::milliseconds delay) {
        std::this_thread::sleep_for(delay);
        Conn c(PQconnectdb(dsn), &PQfinish);
        auto [outcome, attempts] = runTransaction(c.get(), [&](PGconn* conn) { return goOffCall(conn, name); });
        std::lock_guard<std::mutex> lock(reportMutex);
        report.push_back(name + ": " + outcome + "  (attempts: " + std::to_string(attempts) + ")");
    };
    std::thread t1(worker, "Asha", 0ms), t2(worker, "Ravi", 30ms);
    t1.join();
    t2.join();

    std::sort(report.begin(), report.end());
    for (const auto& line : report) std::cout << line << "\n";
    Result n = exec(setup.get(), "SELECT count(*) FROM doctors WHERE on_call");
    std::cout << "doctors still on call: " << PQgetvalue(n.get(), 0, 0) << "\n";
}
```

Build: `g++ -std=c++17 -Wall -Wextra -pthread retry.cpp -lpq` (with `libpq-dev` installed).

**C** (libpq; no exceptions, closures or destructors, so each result is checked and each cleanup written by hand; run):

```c
#include <libpq-fe.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#define DSN "host=127.0.0.1 port=5433 user=postgres dbname=demo"

/* Run one statement. Returns 0 on success; on failure returns -1 and copies the 5-character SQLSTATE into `state`.
   If `out` is not NULL the caller owns the result and must PQclear() it. */
static int exec_sql(PGconn *c, const char *sql, const char *param, PGresult **out, char state[6]) {
    PGresult *r = PQexecParams(c, sql, param ? 1 : 0, NULL, param ? &param : NULL, NULL, NULL, 0);
    ExecStatusType st = PQresultStatus(r);
    if (st != PGRES_COMMAND_OK && st != PGRES_TUPLES_OK) {
        const char *s = PQresultErrorField(r, PG_DIAG_SQLSTATE);
        snprintf(state, 6, "%s", s ? s : "");
        PQclear(r);
        return -1;
    }
    state[0] = '\0';
    if (out) *out = r; else PQclear(r);
    return 0;
}

typedef int (*work_fn)(PGconn *c, const char *name, const char **outcome, char state[6]);

static int is_retryable(const char *state) { return strcmp(state, "40001") == 0 || strcmp(state, "40P01") == 0; }

/* BEGIN .. work .. COMMIT. A serialization failure or deadlock repeats the WHOLE transaction (up to 5 attempts). */
static int run_transaction(PGconn *c, work_fn work, const char *name, const char **outcome, int *attempts) {
    unsigned seed = (unsigned)(size_t)name;
    char state[6] = "", ignore[6];
    for (int attempt = 1; attempt <= 5; attempt++) {
        *attempts = attempt;
        if (exec_sql(c, "BEGIN ISOLATION LEVEL SERIALIZABLE", NULL, NULL, state) != 0) return -1;
        if (work(c, name, outcome, state) == 0 && exec_sql(c, "COMMIT", NULL, NULL, state) == 0)
            return 0;
        exec_sql(c, "ROLLBACK", NULL, NULL, ignore);                 /* leave the aborted transaction block */
        if (!is_retryable(state)) return -1;
        usleep((useconds_t)(rand_r(&seed) % (20000 * (1 << attempt))));   /* exponential backoff with jitter */
    }
    return -1;
}

static int go_off_call(PGconn *c, const char *name, const char **outcome, char state[6]) {
    PGresult *r = NULL;
    if (exec_sql(c, "SELECT count(*) FROM doctors WHERE on_call", NULL, &r, state) != 0) return -1;
    int on_call = atoi(PQgetvalue(r, 0, 0));
    PQclear(r);
    usleep(150000);                                                   /* the decision takes a moment */
    if (on_call < 2) { *outcome = "stayed on call (someone else already left)"; return 0; }
    if (exec_sql(c, "UPDATE doctors SET on_call = false WHERE name = $1", name, NULL, state) != 0) return -1;
    *outcome = "went off call";
    return 0;
}

struct job { const char *name; int delay_ms; const char *outcome; int attempts; int rc; };

static void *worker(void *arg) {
    struct job *j = arg;
    usleep((useconds_t)j->delay_ms * 1000);
    PGconn *c = PQconnectdb(DSN);
    if (PQstatus(c) != CONNECTION_OK) { j->rc = -1; PQfinish(c); return NULL; }
    j->rc = run_transaction(c, go_off_call, j->name, &j->outcome, &j->attempts);
    PQfinish(c);
    return NULL;
}

int main(void) {
    PGconn *setup = PQconnectdb(DSN);
    char st[6];
    exec_sql(setup, "DROP TABLE IF EXISTS doctors", NULL, NULL, st);
    exec_sql(setup, "CREATE TABLE doctors (name TEXT PRIMARY KEY, on_call BOOLEAN NOT NULL)", NULL, NULL, st);
    exec_sql(setup, "INSERT INTO doctors VALUES ('Asha', true), ('Ravi', true)", NULL, NULL, st);

    struct job jobs[2] = {{"Asha", 0, NULL, 0, 0}, {"Ravi", 30, NULL, 0, 0}};
    pthread_t th[2];
    for (int i = 0; i < 2; i++) pthread_create(&th[i], NULL, worker, &jobs[i]);
    for (int i = 0; i < 2; i++) pthread_join(th[i], NULL);

    for (int i = 0; i < 2; i++)
        printf("%s: %s  (attempts: %d)\n", jobs[i].name, jobs[i].rc == 0 ? jobs[i].outcome : "FAILED", jobs[i].attempts);
    PGresult *r = NULL;
    exec_sql(setup, "SELECT count(*) FROM doctors WHERE on_call", NULL, &r, st);
    printf("doctors still on call: %s\n", PQgetvalue(r, 0, 0));
    PQclear(r);
    PQfinish(setup);
    return 0;
}
```

Build: `gcc -std=c11 -D_DEFAULT_SOURCE -Wall -Wextra -pthread retry.c -lpq`.

**C#** (Npgsql; illustrative, not run). Disposing a transaction that was not committed rolls it back, so the failed attempt needs no explicit `ROLLBACK`:

```csharp
using Npgsql;

public static async Task<(T Result, int Attempts)> RunTransactionAsync<T>(
    NpgsqlDataSource db,
    Func<NpgsqlConnection, NpgsqlTransaction, Task<T>> work,
    int maxAttempts = 5)
{
    for (int attempt = 1; ; attempt++)
    {
        await using var conn = await db.OpenConnectionAsync();
        await using var tx = await conn.BeginTransactionAsync(System.Data.IsolationLevel.Serializable);
        try
        {
            T result = await work(conn, tx);
            await tx.CommitAsync();                       // serialization failures can surface here
            return (result, attempt);
        }
        catch (PostgresException e) when (e.SqlState is PostgresErrorCodes.SerializationFailure      // 40001
                                                      or PostgresErrorCodes.DeadlockDetected)        // 40P01
        {
            if (attempt == maxAttempts) throw;
            await Task.Delay(Random.Shared.Next(0, 20 * (1 << attempt)));   // exponential backoff with jitter
        }
    }
}
```

Output of the Python, JavaScript, C++ and C programs (each run three times; the result was identical every time):

```text
Asha: went off call  (attempts: 1)
Ravi: stayed on call (someone else already left)  (attempts: 2)
doctors still on call: 1
```

Where the retry loop belongs: **at the transaction boundary**, i.e. the service-layer method that owns the `BEGIN`/`COMMIT` (doc 10's Unit of Work, doc 17's service layer), never inside a repository method that only runs one statement of a larger transaction.

---

# 14.2 Concurrency Control

Isolation is the *promise*; concurrency control is the *mechanism*. There are two families, and real databases combine them:

| Approach | Idea | Waiting | Conflict outcome |
| --- | --- | --- | --- |
| **Pessimistic (locking)** | Assume conflicts are likely: take a lock **before** touching data; others wait | Transactions block | Deadlocks possible |
| **Optimistic / multi-version** | Assume conflicts are rare: work on a private view and **check at the end** (or at the write) | Readers do not block | Losers are aborted and retried |

PostgreSQL, InnoDB and Oracle use **MVCC for reads** (so readers never wait for writers) plus **locks for writes** (so two writers of the same row are ordered). Serializable adds optimistic conflict detection on top (SSI in PostgreSQL).

## 14.2.1 Locks: Shared and Exclusive

The two basic lock modes:

| | Granted if another holds **Shared (S)** | Granted if another holds **Exclusive (X)** |
| --- | --- | --- |
| Request **S** (to read) | yes | **no** |
| Request **X** (to write) | **no** | **no** |

Many readers can share; a writer needs the item alone. Anything more elaborate (PostgreSQL's eight table-lock modes and four row-lock modes below) is a refinement of this table: more modes so that operations that do not really conflict (two `UPDATE`s of different rows) are allowed to run together.

## 14.2.2 Lock Granularity: Row, Page, Table

A lock can cover a **row**, a **page**, a **table**, or the whole **database**.

| Granularity | Concurrency | Lock bookkeeping |
| --- | --- | --- |
| Row | Highest: only the touched rows are locked | Highest: one lock per row touched |
| Table | Lowest: one writer blocks everything on the table | Lowest: one lock |

Because a table lock and a row lock on the same table must be able to see each other, databases use **hierarchical locking with intention locks**: before locking a row, the transaction takes a weak table-level "I intend to lock rows in here" lock (**IS** for shared row locks, **IX** for exclusive ones). A later request for a whole-table lock only has to check the table-level lock, not scan millions of row locks. PostgreSQL's `ROW SHARE` and `ROW EXCLUSIVE` table modes play exactly this role (below).

**Lock escalation** converts many fine locks into one coarse lock to save memory (SQL Server does this, after thousands of row locks). PostgreSQL and InnoDB do **not** escalate: PostgreSQL does not keep per-row locks in memory at all (14.2.4), and InnoDB stores lock information compactly.

## 14.2.3 PostgreSQL Table-Level Locks

Every statement locks the tables it uses, in one of eight modes. This is read directly from `pg_locks` after running each statement inside a transaction:

```text
SELECT * FROM t                            -> AccessShareLock
SELECT * FROM t FOR UPDATE                 -> RowShareLock
INSERT INTO t VALUES (100, 1)              -> RowExclusiveLock
UPDATE t SET v = v WHERE id = 1            -> RowExclusiveLock
DELETE FROM t WHERE id = 100               -> RowExclusiveLock
CREATE INDEX t_v_idx ON t (v)              -> ShareLock
ALTER TABLE t ADD COLUMN extra INTEGER     -> AccessExclusiveLock
```

The modes in order of strength, and which pairs conflict (generated by holding each mode in session A and asking for each mode in session B with `NOWAIT`; **X** = B is refused, **.** = both can hold the lock):

```text
       AS  RS  RX SUX   S SRX   X  AX   (columns = lock requested by B; rows = lock held by A)
   AS   .   .   .   .   .   .   .   X
   RS   .   .   .   .   .   .   X   X
   RX   .   .   .   .   X   X   X   X
  SUX   .   .   .   X   X   X   X   X
    S   .   .   X   X   .   X   X   X
  SRX   .   .   X   X   X   X   X   X
    X   .   X   X   X   X   X   X   X
   AX   X   X   X   X   X   X   X   X
```

| Abbreviation | Mode | Taken by |
| --- | --- | --- |
| AS | `ACCESS SHARE` | plain `SELECT` |
| RS | `ROW SHARE` | `SELECT ... FOR UPDATE / FOR SHARE` |
| RX | `ROW EXCLUSIVE` | `INSERT`, `UPDATE`, `DELETE` |
| SUX | `SHARE UPDATE EXCLUSIVE` | `VACUUM`, `CREATE INDEX CONCURRENTLY`, some `ALTER TABLE` forms |
| S | `SHARE` | `CREATE INDEX` (non-concurrent) |
| SRX | `SHARE ROW EXCLUSIVE` | `CREATE TRIGGER`, some `ALTER TABLE` forms |
| X | `EXCLUSIVE` | `REFRESH MATERIALIZED VIEW CONCURRENTLY` |
| AX | `ACCESS EXCLUSIVE` | `DROP TABLE`, most `ALTER TABLE`, `VACUUM FULL`, `TRUNCATE`, `LOCK TABLE` default |

(The table above lists the modes each *kind* of command is documented to take; the first block shows the ones checked on this server.) Three things to read from the matrix:

- **`RX` does not conflict with `RX`**: row `RX`, column `RX` is `.`. Many sessions can `INSERT`/`UPDATE`/`DELETE` the same table at once; conflicts are decided per row.
- **Plain reads (`AS`) conflict only with `AX`**: reads do not block writes and writes do not block reads. They stop only for DDL like `ALTER TABLE`.
- **Row `AX` is all `X`**: an `ACCESS EXCLUSIVE` lock is incompatible with everything, including plain reads. This is what makes DDL dangerous on busy tables (14.2.6).

Locks are held **until the end of the transaction**, not the end of the statement (this is what "two-phase locking" means, 14.2.5).

## 14.2.4 Row-Level Locks

Row locks are what serialize writers of the same row. Four modes, again tested pairwise (A holds a mode on row 1, B requests with `NOWAIT`):

```text
       KS  SH NKU UPD   (columns = requested by B; rows = held by A)
   KS   .   .   .   X
   SH   .   .   X   X
  NKU   .   X   X   X
  UPD   X   X   X   X
also: plain UPDATE of non-key columns behaves like FOR NO KEY UPDATE; DELETE / key update like FOR UPDATE
UPDATE (non-key col)   vs KS SH NKU UPD:   .   X   X   X
DELETE                 vs KS SH NKU UPD:   X   X   X   X
```

| Abbreviation | Mode | Meaning / taken by |
| --- | --- | --- |
| KS | `FOR KEY SHARE` | "I rely on this row's key not changing": taken automatically on the **referenced** row when you insert a child row with a foreign key |
| SH | `FOR SHARE` | Read lock: nobody may modify or delete the row |
| NKU | `FOR NO KEY UPDATE` | Taken by an ordinary `UPDATE` that does not change a key column |
| UPD | `FOR UPDATE` | Taken by `DELETE` and by updates that change a key. Excludes everything |

The finer modes exist for one practical reason, visible in the first row: an `UPDATE` of a non-key column (`NKU`) **does not conflict with `FOR KEY SHARE`**, so inserting child rows that reference a parent is not blocked while the parent's other columns are being updated.

### How a row lock actually looks

A updates row 1 (no commit). B tries to update the same row and blocks. A third session C looks at the lock table:

```text
A=# BEGIN;
BEGIN
A=# SELECT pg_backend_pid() AS a_pid, txid_current() AS a_xid;
 a_pid | a_xid
-------+-------
   700 |   903
(1 row)
A=# UPDATE t SET v = 99 WHERE id = 1;
UPDATE 1
B=# BEGIN;
BEGIN
B=# UPDATE t SET v = 100 WHERE id = 1;
-- B's statement is still WAITING (blocked)

C=# SELECT a.pid, l.locktype, l.mode, l.granted
    FROM pg_locks l JOIN pg_stat_activity a USING (pid)
    WHERE (l.locktype = 'relation' AND l.relation = 't'::regclass) OR l.locktype = 'transactionid'
    ORDER BY l.granted DESC, a.pid, l.locktype, l.mode;
 pid |    locktype   |       mode       | granted
-----+---------------+------------------+---------
 700 | relation      | RowExclusiveLock | t
 700 | transactionid | ExclusiveLock    | t
 701 | relation      | RowExclusiveLock | t
 701 | transactionid | ExclusiveLock    | t
 701 | transactionid | ShareLock        | f
(5 rows)
C=# SELECT pid, wait_event_type, wait_event, pg_blocking_pids(pid) AS blocked_by, left(query, 38) AS query
    FROM pg_stat_activity WHERE datname = 'demo' AND wait_event_type = 'Lock';
 pid | wait_event_type |   wait_event  | blocked_by |               query
-----+-----------------+---------------+------------+-----------------------------------
 701 | Lock            | transactionid | {700}      | UPDATE t SET v = 100 WHERE id = 1
(1 row)
A=# COMMIT;
COMMIT
UPDATE 1
```

How to read it:

- **There is no entry for "row 1"** in the lock table. PostgreSQL records the row lock **in the row version itself** (its `xmax` field, see 14.2.7), so locking a million rows costs no lock-table memory (which is why no escalation is needed).
- Both sessions hold `RowExclusiveLock` on the *table* (the intention-style lock; compatible with each other).
- Each running transaction holds an `ExclusiveLock` on **its own transaction id**. B, finding row 1 marked by transaction 903, cannot proceed, so it asks for a **`ShareLock` on A's transaction id** (`granted = f`). That is granted the moment A ends. In other words: *waiting for a row lock = waiting for the transaction that holds it to finish.*
- `pg_blocking_pids(pid)` answers "who is blocking me": `{700}`. This is the **wait-for graph** (14.3) available as a query.

### Controlling how long to wait

By default a lock request waits forever. Three tools change that (A holds a lock on row 1 in all three):

```text
B=# SELECT * FROM t WHERE id = 1 FOR UPDATE NOWAIT;
ERROR:  could not obtain lock on row in relation "t"
B=# SET lock_timeout = '300ms';
SET
B=# UPDATE t SET v = 0 WHERE id = 1;
ERROR:  canceling statement due to lock timeout
B=# SELECT id FROM t ORDER BY id LIMIT 2 FOR UPDATE SKIP LOCKED;
 id
----
  2
  3
(2 rows)
```

| Option | Behaviour | Use for |
| --- | --- | --- |
| `NOWAIT` | Fail immediately if the lock is not free | "Do it now or tell me" operations |
| `lock_timeout` | Wait up to a limit, then fail | Migrations, anything that must not queue (14.2.6) |
| `SKIP LOCKED` | **Silently skip** rows that are locked and return the others | Work queues |

### Work queues with `SKIP LOCKED`

Workers that each claim the next pending job must never claim the same one. Without `SKIP LOCKED` they would queue up behind the first worker's lock on the first row; with it each takes the next free row. Four concurrent workers, 40 jobs, each job holding its row lock for 20 ms:

```sql
UPDATE jobs SET status = 'done', worker = $1
WHERE id = (SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING id;
```

```text
jobs processed: 40, distinct jobs: 40  (exactly once each: True)
per worker: {'w0': 10, 'w1': 10, 'w2': 10, 'w3': 10}
elapsed 0.24s with 4 workers (40 jobs x 20 ms = 0.8 s if run by one worker)
[('done', 40)]
```

Every job ran exactly once, the work was spread evenly, and four workers took about a quarter of the single-worker time. (This pattern is a simple, transactional queue inside the database; dedicated message queues are covered in doc 25.)

### Advisory locks

For rules the database does not know about (such as "only one instance of this scheduled job may run"), PostgreSQL provides locks identified by an **application-chosen number**, which it tracks but attaches no meaning to:

```text
A=# SELECT pg_try_advisory_lock(42) AS got_it;
 got_it
--------
 t
(1 row)
B=# SELECT pg_try_advisory_lock(42) AS got_it;
 got_it
--------
 f
(1 row)
A=# SELECT pg_advisory_unlock(42);
 pg_advisory_unlock
--------------------
 t
(1 row)
B=# SELECT pg_try_advisory_lock(42) AS got_it;
 got_it
--------
 t
(1 row)
```

Session-level advisory locks last until released or the connection ends. The `pg_advisory_xact_lock` variants release automatically at transaction end, which is safer.

## 14.2.5 Two-Phase Locking (2PL)

Locking alone does not guarantee serializability; **when** locks are released matters. The **two-phase locking** protocol:

1. **Growing phase**: the transaction acquires locks and never releases any.
2. **Shrinking phase**: it releases locks and never acquires any.

Every schedule produced by 2PL is conflict-serializable. Sketch of why: suppose an edge $T_i \rightarrow T_j$ in the precedence graph. $T_i$ held a lock on the item first and $T_j$ could only get the conflicting lock after $T_i$ released it, so $T_i$ had already reached its shrinking phase, i.e. finished acquiring all of its locks, **before** $T_j$ acquired its last lock. Define the **lock point** of a transaction as the moment it holds all of its locks. The argument shows $\text{lockpoint}(T_i) < \text{lockpoint}(T_j)$ for every edge. A cycle would need $\text{lockpoint}(T_1) < \text{lockpoint}(T_2) < \dots < \text{lockpoint}(T_1)$, which is impossible. So the graph is acyclic.

Databases use **strict 2PL**: *exclusive* locks are held until commit or abort (never released early). That is why the row lock in the transcript above lasted until `COMMIT`. Releasing early would let others read data that might still be rolled back (a dirty read). The costs of 2PL are what the rest of this document deals with: **waiting** (lower throughput) and **deadlock** (two transactions each holding a lock the other needs).

## 14.2.6 The Lock Queue: How a Migration Freezes an Application

Lock requests are served **in order of arrival**. A request that *must wait* for an incompatible holder also makes every **later** request that conflicts with *it* wait, even if those later requests are compatible with the current holder. Three sessions show the consequence. A has an open transaction that has done one `SELECT` (it holds `ACCESS SHARE`) and has been forgotten ("idle in transaction"):

```text
A=# BEGIN;
BEGIN
A=# SELECT count(*) FROM orders;
 count
-------
     3
(1 row)

-- A now sits 'idle in transaction', still holding ACCESS SHARE on orders. Then a migration arrives:
B=# ALTER TABLE orders ADD COLUMN note TEXT;
-- B's statement is still WAITING (blocked)  [ACCESS EXCLUSIVE conflicts with A's ACCESS SHARE]

-- ...and now an ordinary read from the application. It does not conflict with A, but it queues behind B:
C=# SELECT * FROM orders WHERE id = 1;
-- C's statement is still WAITING (blocked)  [plain SELECT stuck behind the waiting ALTER TABLE]
D=# SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS blocked_by, left(query, 40) AS query
    FROM pg_stat_activity WHERE datname = 'demo' AND pid <> pg_backend_pid() ORDER BY pid;
 pid  |        state        | wait_event_type | blocked_by |                  query
------+---------------------+-----------------+------------+-----------------------------------------
 1012 | idle in transaction | Client          | {}         | SELECT count(*) FROM orders
 1013 | active              | Lock            | {1012}     | ALTER TABLE orders ADD COLUMN note TEXT
 1014 | active              | Lock            | {1013}     | SELECT * FROM orders WHERE id = 1
(3 rows)
A=# COMMIT;
COMMIT
ALTER TABLE
 id | total | note
----+-------+------
  1 |     1 | NULL
(1 row)
```

The chain: **C waits for B, B waits for A, and A is not waiting for anything**. A's `SELECT` and C's `SELECT` are perfectly compatible, but `ACCESS EXCLUSIVE` (B) is at the head of the queue, so C cannot jump ahead. The `ALTER TABLE` itself would take milliseconds, but while it waits **every query on the table piles up behind it**, which looks like an outage.

The fix is to make the migration refuse to wait:

```text
A=# BEGIN;
BEGIN
A=# SELECT count(*) FROM orders;
 count
-------
     3
(1 row)
B=# SET lock_timeout = '500ms';
SET
B=# ALTER TABLE orders ADD COLUMN note2 TEXT;
ERROR:  canceling statement due to lock timeout
C=# SELECT * FROM orders WHERE id = 1;
 id | total | note
----+-------+------
  1 |     1 | NULL
(1 row)
```

The migration fails fast (retry later), and the application is never blocked. Also set `idle_in_transaction_session_timeout` (default: off) so that forgotten transactions are terminated by the server.

## 14.2.7 MVCC: Multi-Version Concurrency Control

### The idea

Instead of overwriting a row in place (which forces readers to wait for writers), **keep every version of a row**. An `UPDATE` creates a **new version** and marks the old one as replaced; each transaction reads the versions that were current **as of its snapshot**. Consequences:

- **Readers never block writers, and writers never block readers.**
- Writers still conflict with other writers of the same row (locks, as shown).
- Old versions pile up and must be cleaned up later (**vacuum / purge**).

### Row versions in PostgreSQL

Each row version (**tuple**) in the heap page carries two transaction ids in its header: **`xmin`** = the transaction that created this version, and **`xmax`** = the transaction that deleted or replaced it (0 while none). Using the `pageinspect` extension to look at the real heap page (table `acct`, columns `id`, `balance`):

```text
A=# INSERT INTO acct VALUES (1, 1000);
INSERT 0 1
A=# SELECT xmin, xmax, ctid, * FROM acct;
 xmin | xmax |  ctid | id | balance
------+------+-------+----+---------
  913 |    0 | (0,1) |  1 |    1000
(1 row)
A=# SELECT lp, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('acct', 0)) ORDER BY lp;
 lp | t_xmin | t_xmax | t_ctid
----+--------+--------+--------
  1 |    913 |      0 | (0,1)
(1 row)
A=# BEGIN;
BEGIN
A=# SELECT txid_current() AS my_xid;
 my_xid
--------
    914
(1 row)
A=# UPDATE acct SET balance = 900 WHERE id = 1;
UPDATE 1
A=# COMMIT;
COMMIT
A=# SELECT xmin, xmax, ctid, * FROM acct;
 xmin | xmax |  ctid | id | balance
------+------+-------+----+---------
  914 |    0 | (0,2) |  1 |     900
(1 row)
A=# SELECT lp, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('acct', 0)) ORDER BY lp;
 lp | t_xmin | t_xmax | t_ctid
----+--------+--------+--------
  1 |    913 |    914 | (0,2)
  2 |    914 |      0 | (0,2)
(2 rows)
```

(`ctid` = (page, slot) = the physical position of the version; `lp` = the slot number in the page.) After the `UPDATE` there are **two physical versions** of the logical row `id = 1`:

| Slot | Version | `xmin` | `xmax` | Meaning |
| --- | --- | --- | --- | --- |
| 1 | `balance = 1000` | 913 (the inserter) | **914** (the updater) | Replaced by transaction 914; its `t_ctid` points to the **new** version (0,2) |
| 2 | `balance = 900` | 914 | 0 | Current version |

A `DELETE` does not remove anything either; it only sets `xmax`. And this is also where row locks live: `SELECT ... FOR UPDATE` and `UPDATE` stamp the locker's id into `xmax`, which is why 14.2.4 showed no per-row entry in `pg_locks`.

### Snapshots and visibility

A **snapshot** says which transactions count as "already committed" for the reader. PostgreSQL represents it as three things, printed as `xmin:xmax:xip_list`:

- $x_{\min}$: every transaction id below this is finished (committed or aborted),
- $x_{\max}$: every id at or above this had not started yet and is invisible,
- `xip`: the ids in between that were **still running** (invisible, even if they commit a moment later).

A transaction id $x$ is **seen** by snapshot $S$ when

$$\text{seen}(x, S) \iff x \text{ committed} \ \wedge\ x < S.x_{\max} \ \wedge\ x \notin S.\text{xip}$$

(plus the rule that a transaction always sees its own changes). A row version $v$ is **visible** to $S$ when its creator is seen and its deleter is not:

$$\text{visible}(v, S) \iff \text{seen}(v.\text{xmin}, S)\ \wedge\ \neg\big(v.\text{xmax} \neq 0 \ \wedge\ \text{seen}(v.\text{xmax}, S)\big)$$

Worked example from the real server. A (transaction 2292) updates row 1 and has **not** committed. B (2293) inserts row 2 and commits. Then session C takes a snapshot:

```text
A=# BEGIN;
BEGIN
A=# SELECT txid_current() AS a_xid;
 a_xid
-------
  2292
(1 row)
A=# UPDATE acct SET balance = 200 WHERE id = 1;
UPDATE 1
B=# BEGIN;
BEGIN
B=# SELECT txid_current() AS b_xid;
 b_xid
-------
  2293
(1 row)
B=# INSERT INTO acct VALUES (2, 50);
INSERT 0 1
B=# COMMIT;
COMMIT

-- C takes a snapshot now: A (still running) is in its in-progress list, B (committed) is not
C=# SELECT pg_current_snapshot() AS snapshot;
    snapshot
----------------
 2292:2294:2292
(1 row)
C=# SELECT id, balance, xmin, xmax FROM acct ORDER BY id;
 id | balance | xmin | xmax
----+---------+------+------
  1 |     100 | 2291 | 2292
  2 |      50 | 2293 |    0
(2 rows)
```

The snapshot `2292:2294:2292` means $x_{\min}=2292$, $x_{\max}=2294$, $\text{xip}=\{2292\}$. Apply the rule:

- **Row 1, old version** (`xmin` 2291, `xmax` 2292, balance 100): creator 2291 $< x_{\min}$ and committed, so seen. Deleter 2292 is in `xip`, so **not seen**. Visible: C reads **100**. (The new version with balance 200 has `xmin` 2292, which is not seen, so it is invisible.)
- **Row 2** (`xmin` 2293, `xmax` 0): 2293 is committed, below $x_{\max}$ and not in `xip`: seen. No deleter. Visible: **50**.

After A commits, a **new** snapshot is `2294:2294:` (nothing in progress), and C now reads 200:

```text
A=# COMMIT;
COMMIT
C=# SELECT pg_current_snapshot() AS snapshot;
  snapshot
------------
 2294:2294:
(1 row)
C=# SELECT id, balance, xmin, xmax FROM acct ORDER BY id;
 id | balance | xmin | xmax
----+---------+------+------
  1 |     200 | 2292 | 0
  2 |      50 | 2293 | 0
(2 rows)
```

**When is the snapshot taken?** This single mechanism produces the isolation levels' behaviour:

- **Read Committed**: a new snapshot **for every statement** (so a later statement sees newly committed data, the non-repeatable read of 14.1.1).
- **Repeatable Read / Serializable**: one snapshot **at the first statement** of the transaction, reused until the end.

Two snapshots, two answers, side by side (B holds a Repeatable Read snapshot; A commits a change; C is a new session):

```text
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# SELECT balance FROM acct WHERE id = 2;
 balance
---------
     500
(1 row)
A=# UPDATE acct SET balance = 450 WHERE id = 2;
UPDATE 1
B=# SELECT balance FROM acct WHERE id = 2;
 balance
---------
     500
(1 row)
C=# SELECT balance FROM acct WHERE id = 2;
 balance
---------
     450
(1 row)
```

### Readers and writers do not block each other

```text
A=# BEGIN;
BEGIN
A=# UPDATE acct SET balance = 1 WHERE id = 2;
UPDATE 1
B=# SELECT balance FROM acct WHERE id = 2;
 balance
---------
     450
(1 row)
-- B's read returned immediately (0 ms) with the last committed value; A's change is invisible to it
A=# ROLLBACK;
ROLLBACK
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# SELECT balance FROM acct WHERE id = 2;
 balance
---------
     450
(1 row)
A=# UPDATE acct SET balance = 460 WHERE id = 2;
UPDATE 1
-- A's write was not blocked by B's open read transaction (1 ms)
B=# COMMIT;
COMMIT
```

Compare this with a lock-only database, where B's read would wait for A's write lock (or A's write would wait for B's read lock). It is the reason MVCC databases handle read-heavy workloads so well.

### The price: dead versions, bloat and VACUUM

Old versions that no snapshot can see any more are **dead**. They still occupy space in pages and indexes until **`VACUUM`** removes them. A heap page before and after vacuum (row 1 was updated, row 9 deleted; `lp_flags`: 1 = in use, 2 = redirect, 0 = free slot):

```text
A=# SELECT lp, lp_flags, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('acct', 0)) ORDER BY lp;
 lp | lp_flags | t_xmin | t_xmax | t_ctid
----+----------+--------+--------+--------
  1 |        1 |    937 |    938 | (0,3)
  2 |        1 |    937 |    939 | (0,2)
  3 |        1 |    938 |      0 | (0,3)
(3 rows)
A=# VACUUM acct;
VACUUM
A=# SELECT lp, lp_flags, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('acct', 0)) ORDER BY lp;
 lp | lp_flags | t_xmin | t_xmax | t_ctid
----+----------+--------+--------+--------
  1 |        2 |   NULL |   NULL | NULL
  2 |        0 |   NULL |   NULL | NULL
  3 |        1 |    938 |      0 | (0,3)
(3 rows)
```

Slot 2 (the deleted row) became free (`lp_flags` 0). Slot 1 (the old version of row 1) became a **redirect** (2) to slot 3, the live version: because the update did not change any indexed column, PostgreSQL performed a *HOT* ("heap-only tuple") update, so index entries pointing at slot 1 keep working through the redirect and no index had to be modified.

How much space this wastes when rows are updated repeatedly, measured on a 10,000-row table with autovacuum disabled so the effect is visible (`size` = file size, `dead` = dead row versions):

```text
after insert                 size=  360 kB live= 10000 dead=     0 free=7380 bytes
after update round 1         size=  712 kB live= 10000 dead= 10000 free=6596 bytes
after update round 2         size= 1064 kB live= 10000 dead= 10000 free=  318 kB
after update round 3         size= 1416 kB live= 10000 dead= 10000 free=  624 kB
after update round 4         size= 1768 kB live= 10000 dead= 10000 free=  935 kB
after update round 5         size= 2120 kB live= 10000 dead= 10015 free= 1248 kB
after VACUUM                 size= 2120 kB live= 10000 dead=     0 free= 1758 kB
after update round 6         size= 2120 kB live= 10000 dead= 10000 free= 1407 kB
after update round 7         size= 2120 kB live= 10000 dead= 10111 free= 1364 kB
after update round 8         size= 2120 kB live= 10000 dead= 10092 free= 1328 kB
```

Each "update every row" round (one `UPDATE acct SET balance = balance + 1`) grew the file by about 352 kB, a full extra copy of the table, while the number of **live** rows never changed. `VACUUM` removed the dead versions (`dead` back to 0) and recorded the space as reusable; the file did **not** shrink (it stays 2120 kB), but the following rounds **reused** that space instead of growing the file. In production, **autovacuum** does this continuously and in the background; the experiment disables it only to make the effect visible. (Reading a page can also remove dead versions opportunistically, called *pruning*, so a `SELECT count(*)` between the updates would show far fewer dead tuples in the second column without shrinking the file.)

### Long transactions hold back cleanup

A dead version can be removed only when **no snapshot that could still see it exists**. One old, open transaction pins every version created after its snapshot:

```text
B=# BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B=# SELECT count(*) FROM acct;
 count
-------
 10000
(1 row)
A=# UPDATE acct SET balance = balance + 1;
UPDATE 10000
A=# VACUUM acct;
VACUUM
A=# SELECT dead_tuple_count FROM pgstattuple('acct');
 dead_tuple_count
------------------
            10000
(1 row)
B=# COMMIT;
COMMIT
A=# VACUUM acct;
VACUUM
A=# SELECT dead_tuple_count FROM pgstattuple('acct');
 dead_tuple_count
------------------
                0
(1 row)
```

`VACUUM` ran successfully while B was open, yet removed nothing (10,000 dead versions remained), because B's snapshot might still need them. After B ended, the same `VACUUM` cleaned all of them. Practical rules that follow:

- **Never leave transactions open** (idle in transaction, a forgotten REPL, a cursor, a long report on the primary): they cause bloat for the *whole database*, not just the tables they touched.
- Run long analytical queries on a **replica** (doc 15) or in short, chunked transactions.
- Watch `pg_stat_activity` for old `xact_start` values.

(PostgreSQL's transaction ids are 32-bit numbers that wrap around; vacuum also "freezes" very old row versions so they stay visible forever. Neglected vacuuming can therefore stop a database from accepting writes. This is one reason vacuum is mandatory, not optional housekeeping.)

### How other databases store the versions

| Database | Where old versions live | Cleanup |
| --- | --- | --- |
| **PostgreSQL** | In the table itself (the heap), next to the live version | `VACUUM` (autovacuum) |
| **MySQL InnoDB** | The table holds the newest version; older ones are rebuilt from the **undo log** | A background **purge** thread, once no snapshot needs the undo records |
| **Oracle** | Rebuilt from **undo segments** | Undo space is reused when no longer needed (`ORA-01555 snapshot too old` if overwritten too soon) |

The trade-off is the same everywhere: reads are non-blocking, and **long-running transactions are expensive**.

---

# 14.3 Database Deadlocks

## 14.3.1 How a Deadlock Happens

A deadlock needs four conditions at the same time (the same four from doc 02.5, applied to row locks):

| Condition | In a database |
| --- | --- |
| **Mutual exclusion** | A row can be locked exclusively by only one transaction |
| **Hold and wait** | A transaction keeps the locks it has while waiting for more |
| **No preemption** | A lock is released only when its owner ends; the database does not take it away |
| **Circular wait** | $T_1$ waits for $T_2$, which waits for $T_1$ (or a longer ring) |

The standard example is two transfers in **opposite directions**. A moves money from account 1 to 2; B moves money from 2 to 1. Each transaction updates its source row first, then its destination row:

```text
A=# BEGIN;
BEGIN
B=# BEGIN;
BEGIN
A=# UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE 1
B=# UPDATE accounts SET balance = balance - 50 WHERE id = 2;
UPDATE 1
A=# UPDATE accounts SET balance = balance + 100 WHERE id = 2;
B=# UPDATE accounts SET balance = balance + 50 WHERE id = 1;

-- both are now waiting: each holds a row the other needs. The wait-for graph, as seen by a third session:
C=# SELECT pid, pg_blocking_pids(pid) AS blocked_by, left(query, 48) AS query
    FROM pg_stat_activity WHERE datname = 'demo' AND wait_event_type = 'Lock' ORDER BY pid;
 pid | blocked_by |                      query
-----+------------+--------------------------------------------------
 744 | {745}      | UPDATE accounts SET balance = balance + 100 WHER
 745 | {744}      | UPDATE accounts SET balance = balance + 50 WHERE
(2 rows)
-- after about 3 s (deadlock_timeout = 3 s) the server found the cycle and aborted one transaction:
ERROR:  deadlock detected
DETAIL:  Process 744 waits for ShareLock on transaction 975; blocked by process 745.
         Process 745 waits for ShareLock on transaction 974; blocked by process 744.
HINT:  See server log for query details.
A=# ROLLBACK;
ROLLBACK
UPDATE 1
B=# COMMIT;
COMMIT
A=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |    1050
  2 | Ravi  |     450
(2 rows)
```

The two blocked sessions point at each other (`{745}` and `{744}`): without intervention they would wait forever. The database's reaction is to **choose a victim and abort it**; the other transaction then continues. Here A was aborted and rolled back (its −100 and the failed +100 are gone), and B completed its transfer, leaving 1050 and 450. The total is still 1500: the deadlock was *resolved without losing money*, but A's transfer must be **retried by the application** (14.1.7; SQLSTATE `40P01`).

(`deadlock_timeout` is set to 3 s in this demo so the cycle can be observed first. PostgreSQL's default is **1 s**.)

## 14.3.2 Detecting Deadlocks: the Wait-For Graph

The database maintains a **wait-for graph**: a node per transaction, and an edge $T_i \rightarrow T_j$ when $T_i$ is waiting for a lock held by $T_j$. **A deadlock exists exactly when this directed graph contains a cycle.** Finding a cycle is a depth-first search in $O(V+E)$ time:

```text
 T9 ──► T1 ──► T2
         ▲      │
         └──────┘        T1 and T2 deadlock. T9 is only waiting for them; it is not part of the cycle.
```

When the detector runs and which victim it picks differ per database:

| Database | When checked | Victim |
| --- | --- | --- |
| **PostgreSQL** | A transaction that has waited for `deadlock_timeout` (default 1 s) runs the check on its own behalf. Waits shorter than the timeout never pay for it | The transaction that ran the check and found the cycle aborts itself (above, A had waited longest, so its timer fired first) |
| **MySQL InnoDB** | On every lock wait (`innodb_deadlock_detect`, on by default) | Rolls back the transaction that modified the **fewest rows** (cheapest to undo) |
| **SQL Server** | A background lock monitor, about every 5 seconds, faster once deadlocks are frequent | The cheapest to roll back, unless `DEADLOCK_PRIORITY` says otherwise |

(The MySQL and SQL Server rows are from their documentation, not tested here.)

The detector in code. The input is "who is waiting for whom"; the output is one cycle or "no deadlock". The same four test graphs are used in all three languages, and the outputs are identical.

**Python:**

```python
def find_deadlock(waits_for):
    """waits_for: {transaction: [transactions it is waiting for]}. Returns one cycle, or None."""
    state, path = {}, []                       # state: 1 = on the current DFS path, 2 = fully explored
    def dfs(t):
        state[t] = 1
        path.append(t)
        for u in waits_for.get(t, []):
            if state.get(u) == 1:              # reached a transaction already on the path: a cycle
                return path[path.index(u):] + [u]
            if u not in state:
                cycle = dfs(u)
                if cycle:
                    return cycle
        path.pop()
        state[t] = 2
        return None
    for t in waits_for:
        if t not in state:
            cycle = dfs(t)
            if cycle:
                return cycle
    return None

cases = {
    "two-way (A<->B)":         {"A": ["B"], "B": ["A"]},
    "three-way ring":          {"T1": ["T2"], "T2": ["T3"], "T3": ["T1"]},
    "chain, no cycle":         {"T1": ["T2"], "T2": ["T3"], "T3": []},
    "cycle plus innocent waiter": {"T9": ["T1"], "T1": ["T2"], "T2": ["T1"]},
}
for name, graph in cases.items():
    cycle = find_deadlock(graph)
    print(f"{name:28} -> " + (" -> ".join(cycle) if cycle else "no deadlock"))
```

**JavaScript:**

```js
function findDeadlock(waitsFor) {
  // waitsFor: Map<transaction, transaction[]>. Returns one cycle, or null.
  const state = new Map();                   // 1 = on the current DFS path, 2 = fully explored
  const path = [];
  function dfs(t) {
    state.set(t, 1);
    path.push(t);
    for (const u of waitsFor.get(t) ?? []) {
      if (state.get(u) === 1) return [...path.slice(path.indexOf(u)), u];   // back to a transaction on the path
      if (!state.has(u)) {
        const cycle = dfs(u);
        if (cycle) return cycle;
      }
    }
    path.pop();
    state.set(t, 2);
    return null;
  }
  for (const t of waitsFor.keys()) {
    if (!state.has(t)) {
      const cycle = dfs(t);
      if (cycle) return cycle;
    }
  }
  return null;
}

const cases = {
  "two-way (A<->B)": { A: ["B"], B: ["A"] },
  "three-way ring": { T1: ["T2"], T2: ["T3"], T3: ["T1"] },
  "chain, no cycle": { T1: ["T2"], T2: ["T3"], T3: [] },
  "cycle plus innocent waiter": { T9: ["T1"], T1: ["T2"], T2: ["T1"] },
};
for (const [name, graph] of Object.entries(cases)) {
  const cycle = findDeadlock(new Map(Object.entries(graph)));
  console.log(`${name.padEnd(28)} -> ` + (cycle ? cycle.join(" -> ") : "no deadlock"));
}
```

**C++:**

```cpp
#include <algorithm>
#include <iomanip>
#include <iostream>
#include <map>
#include <optional>
#include <string>
#include <vector>

using Graph = std::map<std::string, std::vector<std::string>>;

class DeadlockDetector {
    const Graph& g_;
    std::map<std::string, int> state_;          // 1 = on the current DFS path, 2 = fully explored
    std::vector<std::string> path_;

    std::optional<std::vector<std::string>> dfs(const std::string& t) {
        state_[t] = 1;
        path_.push_back(t);
        if (auto it = g_.find(t); it != g_.end()) {
            for (const auto& u : it->second) {
                if (state_[u] == 1) {            // u is already on the path: found a cycle
                    auto start = std::find(path_.begin(), path_.end(), u);
                    std::vector<std::string> cycle(start, path_.end());
                    cycle.push_back(u);
                    return cycle;
                }
                if (state_[u] == 0)
                    if (auto cycle = dfs(u)) return cycle;
            }
        }
        path_.pop_back();
        state_[t] = 2;
        return std::nullopt;
    }
public:
    explicit DeadlockDetector(const Graph& g) : g_(g) {}
    std::optional<std::vector<std::string>> find() {
        for (const auto& [t, _] : g_)
            if (state_[t] == 0)
                if (auto cycle = dfs(t)) return cycle;
        return std::nullopt;
    }
};

int main() {
    // std::map iterates in sorted order, so the start vertex of each search is deterministic
    std::vector<std::pair<std::string, Graph>> cases = {
        {"two-way (A<->B)", {{"A", {"B"}}, {"B", {"A"}}}},
        {"three-way ring", {{"T1", {"T2"}}, {"T2", {"T3"}}, {"T3", {"T1"}}}},
        {"chain, no cycle", {{"T1", {"T2"}}, {"T2", {"T3"}}, {"T3", {}}}},
        {"cycle plus innocent waiter", {{"T9", {"T1"}}, {"T1", {"T2"}}, {"T2", {"T1"}}}},
    };
    for (const auto& [name, graph] : cases) {
        DeadlockDetector d(graph);
        auto cycle = d.find();
        std::cout << std::left << std::setw(28) << name << " -> ";
        if (!cycle) { std::cout << "no deadlock\n"; continue; }
        for (size_t i = 0; i < cycle->size(); ++i) std::cout << (i ? " -> " : "") << (*cycle)[i];
        std::cout << "\n";
    }
}
```

Output (identical for all three):

```text
two-way (A<->B)              -> A -> B -> A
three-way ring               -> T1 -> T2 -> T3 -> T1
chain, no cycle              -> no deadlock
cycle plus innocent waiter   -> T1 -> T2 -> T1
```

The `state` table is the standard three-colour DFS: a vertex that is *on the current path* and is reached again closes a cycle, while a vertex that is *fully explored* cannot lead to one. Note the last case: T9 is blocked but not deadlocked, and the detector correctly reports only the T1–T2 ring. Aborting T9 would not help anyone.

## 14.3.3 Preventing Deadlocks

Detection and retry make deadlocks survivable. These measures make them rare.

### 1. Acquire locks in a consistent global order

If every transaction locks resources in the **same order**, a cycle is impossible: a cycle needs one transaction to hold a "later" resource while waiting for an "earlier" one, and nobody does. For the transfer example: always update the **lower account id first**, regardless of direction.

Measured on the real server: two threads run 200 transfers each, in opposite directions between accounts 1 and 2, with a 2 ms pause between the two `UPDATE`s of each transfer. A deadlock is retried by the client (`deadlock_timeout` lowered to 20 ms for the test). "Deadlocks" is the server's own counter (`pg_stat_database.deadlocks`):

```text
naive (source first)        transfers=400  deadlocks reported by server=372  client retries=372  time=10.49s  total money=2000
ordered (lowest id first)   transfers=400  deadlocks reported by server=  0  client retries=  0  time= 2.48s  total money=2000
```

Same work, same final result (total money unchanged at 2000, so the retries were safe), but the naive order deadlocked on **372 of 400** transfers and was about four times slower, while the ordered version had none. (Absolute times vary per machine; the deadlock counts show the effect.) The two `UPDATE`s in the ordered version:

```python
first, second = sorted((src, dst))          # always lock the lower id first
# UPDATE ... WHERE id = first   -> then ->   UPDATE ... WHERE id = second
```

For many rows at once, lock them in a defined order up front:

```sql
SELECT id FROM accounts WHERE id IN (7, 3, 9) ORDER BY id FOR UPDATE;   -- sorted lock order
```

(`UPDATE ... WHERE id IN (...)` locks rows in whatever order the plan visits them, which is **not** guaranteed, so two such statements with overlapping rows can deadlock with each other.)

### 2. Keep transactions short and narrow

The window in which a deadlock can occur is the time locks are held. Do reads and computations **before** `BEGIN`, touch as few rows as possible, never wait for user input or a remote service inside a transaction, and `COMMIT` as soon as the writes are done.

### 3. Avoid unnecessary locks and unneeded escalation of work

Use `FOR SHARE` or no lock where `FOR UPDATE` is not needed; update only the columns that change; do not scan with `FOR UPDATE` more rows than you will modify.

### 4. Do not wait forever

`lock_timeout`, `NOWAIT` and `statement_timeout` turn a potentially unbounded wait into a fast, handleable error. `SKIP LOCKED` avoids waiting entirely for queue-like access (14.2.4).

### 5. Timestamp-based prevention (theory)

Instead of detecting cycles, a database can prevent them by giving each transaction a timestamp (its age) and deciding every conflict by age. Two classic schemes, where $T_r$ requests a lock held by $T_h$:

| Scheme | If $T_r$ is **older** than $T_h$ | If $T_r$ is **younger** than $T_h$ |
| --- | --- | --- |
| **Wait-die** | $T_r$ **waits** | $T_r$ **dies** (aborts and restarts with its original timestamp) |
| **Wound-wait** | $T_r$ **wounds** $T_h$ ($T_h$ is aborted) | $T_r$ **waits** |

In both, waiting only ever goes in one direction of age (always older-waits-for-younger in wait-die, always younger-waits-for-older in wound-wait), so a cycle cannot form. The price is aborting transactions that might not have deadlocked. PostgreSQL and InnoDB use **detection** rather than these prevention schemes, but the idea appears in distributed databases and lock services.

## 14.3.4 Handling Deadlocks in Application Code

A deadlock error is normal at scale, not a bug to eliminate completely:

1. **Always** wrap multi-statement transactions in a retry wrapper that retries `40P01` and `40001` (14.1.7).
2. Make the transaction **safe to repeat** (no external side effects inside).
3. **Log** deadlocks: PostgreSQL writes both queries involved to the server log (the `HINT: See server log for query details` above). A recurring pair of queries points at the ordering problem to fix.
4. Count them (`pg_stat_database.deadlocks`); a rising rate means a code path needs reordering.

---

# 14.4 Choosing the Right Tool

| Problem | Symptom | Preferred fix | Why |
| --- | --- | --- | --- |
| Counter or balance overwritten | Final value missing some updates | **Atomic `UPDATE x = x + n`** | No read-modify-write window |
| Edit form overwritten by a stale save | Two users save the same record | **Version column** (optimistic) | No lock held while a human thinks |
| Must decide from a row, then change it | Business logic between read and write | **`SELECT ... FOR UPDATE`** | Others wait, then re-read |
| Rule across several rows | Two writers pass the check, both write different rows | **Serializable + retry**, or a constraint, or lock a shared parent row | Only these see the dependency |
| One consistent report | Totals disagree between queries | **Repeatable Read, read only** | One snapshot |
| Several workers consuming a table | Same job processed twice, or workers serialize | **`FOR UPDATE SKIP LOCKED`** | Each takes a free row |
| Schema change on a busy table | Whole application stalls | **`SET lock_timeout`**, retry the migration | Do not join the lock queue |
| Deadlocks in transfers | `deadlock detected` errors | **Fixed lock order** + retry | Breaks circular wait |
| Table keeps growing though row count is stable | Bloat | **Autovacuum on**, no long-open transactions | Dead versions only removable when no snapshot needs them |

---

# Key Takeaways

- Concurrent execution is correct when it is **serializable**: equivalent to some serial order. A schedule is conflict-serializable exactly when its **precedence graph has no cycle**; every anomaly is such a cycle.
- Anomalies: **dirty read**, **non-repeatable read**, **phantom**, and the two the standard omits: **lost update** (read-modify-write overwrite) and **write skew** (different rows written, shared rule broken).
- Levels: Read Uncommitted < **Read Committed** < **Repeatable Read** < **Serializable**. Names mean different things in different databases: in PostgreSQL, Read Uncommitted is Read Committed, Repeatable Read is snapshot isolation (no phantoms, still write skew), Serializable is SSI.
- Prevent lost updates with **atomic `UPDATE`**, **`FOR UPDATE`**, a **version column**, or a higher level + retry. Prevent write skew with **Serializable**, **locking the rows the decision reads**, or **constraints**.
- **`40001` and `40P01` mean "retry the whole transaction"**, with a limit, backoff and jitter, no external side effects inside, and the `COMMIT` inside the retried block.
- Locks: **shared** (read) vs **exclusive** (write); **row** locks serialize writers of one row, **table** locks (8 modes) coordinate DML with DDL; **intention** locks connect the two. PostgreSQL stores row locks in the row version (`xmax`), and waiting for a row lock is waiting for the holder's transaction to end.
- **Strict two-phase locking** (hold exclusive locks until commit) guarantees serializability at the cost of waiting and deadlocks.
- **A waiting `ACCESS EXCLUSIVE` request (DDL) blocks every later query on the table** even if they are compatible with the current holder. Use `lock_timeout`, and kill idle-in-transaction sessions.
- **MVCC** keeps multiple row versions (`xmin`, `xmax`), and each transaction reads through a **snapshot** $(x_{\min}, x_{\max}, \text{xip})$. Readers never block writers and vice versa. The cost is **dead versions**, cleaned by **VACUUM**, and **long-running transactions prevent cleanup**.
- A **deadlock** is a cycle in the **wait-for graph**: all four Coffman conditions hold. The database detects it (DFS, $O(V+E)$) and aborts one victim. **Prevent** it with a consistent lock order (372 deadlocks became 0 in the measurement above), short transactions, and timeouts.
