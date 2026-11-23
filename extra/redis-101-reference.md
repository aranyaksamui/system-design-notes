# Redis 101 - Complete Reference

A single-file reference for learning Redis: what it is, how it works internally, every core data structure, the commands for each, and the operational features (persistence, replication, clustering, security).

> **Version note.** This reference targets **Redis Open Source 8.x** (Redis 8.8 is the current release at the time of writing). Redis 8 merged the old *Redis Stack* modules (JSON, Search, Time Series, probabilistic structures) into the main distribution. Commands that need a newer version than Redis 7.0 are marked with the version (for example *(7.4+)*). Always confirm exact syntax with `COMMAND DOCS <name>` or at <https://redis.io/docs/latest/commands/>.

---

## Table of Contents

1. [What Redis Is (The System)](#1-what-redis-is-the-system)
2. [Getting Started: Install, Connect, First Commands](#2-getting-started-install-connect-first-commands)
3. [Core Concepts](#3-core-concepts)
4. [Keys and Generic Commands](#4-keys-and-generic-commands)
5. [Strings](#5-strings)
6. [Lists](#6-lists)
7. [Hashes](#7-hashes)
8. [Sets](#8-sets)
9. [Sorted Sets](#9-sorted-sets)
10. [Streams](#10-streams)
11. [Geospatial](#11-geospatial)
12. [Bitmaps and Bitfields](#12-bitmaps-and-bitfields)
13. [HyperLogLog](#13-hyperloglog)
14. [JSON](#14-json)
15. [Time Series](#15-time-series)
16. [Probabilistic Data Structures](#16-probabilistic-data-structures)
17. [Vector Sets](#17-vector-sets)
18. [Redis Query Engine (Search)](#18-redis-query-engine-search)
19. [Pub/Sub](#19-pubsub)
20. [Transactions](#20-transactions)
21. [Pipelining](#21-pipelining)
22. [Lua Scripting and Functions](#22-lua-scripting-and-functions)
23. [Expiration and Eviction](#23-expiration-and-eviction)
24. [Persistence: RDB and AOF](#24-persistence-rdb-and-aof)
25. [Replication](#25-replication)
26. [Sentinel (High Availability)](#26-sentinel-high-availability)
27. [Redis Cluster (Sharding)](#27-redis-cluster-sharding)
28. [Security: AUTH, ACL, TLS](#28-security-auth-acl-tls)
29. [Protocol (RESP) and Client-Side Caching](#29-protocol-resp-and-client-side-caching)
30. [Monitoring and Administration Commands](#30-monitoring-and-administration-commands)
31. [Configuration Cheat Sheet](#31-configuration-cheat-sheet)
32. [Internals: Encodings and Memory](#32-internals-encodings-and-memory)
33. [Common Patterns](#33-common-patterns)
34. [Best Practices and Pitfalls](#34-best-practices-and-pitfalls)
35. [Big-O Cheat Sheet](#35-big-o-cheat-sheet)
36. [Hands-On Mini Lab](#36-hands-on-mini-lab)
37. [Glossary](#37-glossary)

---

## 1. What Redis Is (The System)

**Redis** (REmote DIctionary Server) is an **in-memory data structure server**. You connect to it over the network, send commands, and it stores and manipulates data **in RAM**. The data is not just flat key → string pairs: each key can hold a *data structure* (list, set, sorted set, hash, stream, and more) and Redis gives you commands that operate directly on that structure on the server side.

### 1.1 What makes it different from a typical database

| Property | What it means in Redis |
|---|---|
| **In-memory** | The working dataset lives in RAM, so reads and writes take microseconds. Dataset size is limited by available memory. |
| **Data-structure server** | Instead of "SELECT rows", you call `LPUSH`, `ZADD`, `HINCRBY`, etc. The server does the work, so clients send less data. |
| **Single-threaded command execution** | One main thread executes commands one at a time. Every command is therefore **atomic** with no locks needed. |
| **Optional durability** | Persistence (RDB snapshots, AOF log) is configurable, and can be off. |
| **Key-based access** | You always address data by key. There are no joins and no ad-hoc queries on plain keys (the Query Engine adds secondary indexing, see §18). |
| **Network protocol** | Clients talk RESP (REdis Serialization Protocol) over TCP (default port **6379**) or a Unix socket. |

### 1.2 Typical uses

- **Cache** (the most common): store computed results, database query results, HTML fragments, API responses.
- **Session store**: user sessions with automatic expiry.
- **Rate limiting and counters**: atomic `INCR`.
- **Leaderboards and rankings**: sorted sets.
- **Queues and job processing**: lists and streams.
- **Real-time messaging**: Pub/Sub and streams.
- **Geospatial lookups**: "find stores within 5 km".
- **Unique counting at scale**: HyperLogLog, bitmaps.
- **Document store, search, vector database**: JSON + Query Engine + vector search (used for AI features such as semantic search and RAG).

### 1.3 Architecture at a glance

```text
 ┌───────────────┐   TCP :6379 (RESP)   ┌──────────────────────────────────────────┐
 │  Client app   │ ───────────────────▶ │                REDIS SERVER              │
 │ (Node, Python,│                      │                                          │
 │  Java, C# …)  │ ◀─────────────────── │  I/O threads (optional): read/write      │
 └───────────────┘      replies         │  sockets, parse protocol                 │
                                        │            │                             │
                                        │            ▼                             │
                                        │  Main thread: EVENT LOOP                 │
                                        │  executes commands ONE AT A TIME         │
                                        │            │                             │
                                        │            ▼                             │
                                        │  In-memory keyspace (hash table)         │
                                        │  key ─▶ string | list | hash | set | …   │
                                        └───────┬───────────────────────┬──────────┘
                                                │                       │
                                      background persistence     replication stream
                                                │                       │
                                      ┌─────────▼────────┐     ┌────────▼─────────┐
                                      │ RDB snapshot file│     │  Replica servers │
                                      │ AOF append log   │     │  (read copies)   │
                                      └──────────────────┘     └──────────────────┘
```

### 1.4 Request flow, start to end

1. The client opens a TCP connection (optionally authenticates with `AUTH`/`HELLO`).
2. The client sends a command encoded in RESP, e.g. `*3\r\n$3\r\nSET\r\n$5\r\nhello\r\n$5\r\nworld\r\n`.
3. Redis reads the bytes (I/O threads can do this in parallel on multi-core machines, **but command execution stays on one thread**).
4. The main thread looks the command up, checks ACL permissions, then executes it against the in-memory dataset.
5. If persistence is enabled, the write is appended to the AOF buffer (and, if replicas exist, to the replication stream).
6. The reply is written back to the client.

Because step 4 is single-threaded, a **slow command blocks everyone**. This is why `KEYS *`, huge `SMEMBERS`, or long Lua scripts are dangerous in production.

### 1.5 Editions and naming

- **Redis Open Source**: the free server you install locally or via Docker. From Redis 8, it contains JSON, time series, probabilistic structures, the Query Engine and vector sets in the core build. It is available under the AGPLv3 license as well as the earlier RSALv2/SSPLv1 licenses.
- **Redis Software / Redis Cloud**: commercial self-managed and managed offerings.
- **Redis Insight**: free GUI for browsing keys and running commands.
- **Valkey**: a separate open-source fork of Redis 7.2; protocol-compatible for most core commands.

---

## 2. Getting Started: Install, Connect, First Commands

### 2.1 Run Redis with Docker

```bash
# Redis Open Source (includes JSON, Search, TimeSeries, probabilistic types in v8)
docker run -d --name redis -p 6379:6379 redis:latest

# With persistence to a local folder
docker run -d --name redis -p 6379:6379 -v redis-data:/data redis:latest redis-server --appendonly yes

# Open the CLI inside the container
docker exec -it redis redis-cli
```

### 2.2 `redis-cli` essentials

```bash
redis-cli                          # connect to localhost:6379
redis-cli -h 10.0.0.5 -p 6380      # host and port
redis-cli -a 'password'            # authenticate (warns about password on command line)
redis-cli --user alice --pass 'x'  # ACL user
redis-cli -n 2                     # select database 2
redis-cli --tls --cacert ca.crt    # TLS connection
redis-cli SET greeting hello       # run one command and exit
redis-cli --scan --pattern 'user:*'  # safe key iteration (uses SCAN)
redis-cli --bigkeys                # sample the keyspace to find the biggest keys
redis-cli --memkeys                # like bigkeys but by memory
redis-cli --latency                # continuous latency measurement
redis-cli --stat                   # rolling stats
redis-cli --pipe < commands.txt    # mass insert in raw protocol
redis-cli -x SET mykey < file.txt  # last argument read from stdin
redis-cli -r 5 -i 1 INFO clients   # repeat 5 times, 1 s apart
```

Inside the interactive prompt:

```text
127.0.0.1:6379> PING
PONG
127.0.0.1:6379> SET greeting "hello"
OK
127.0.0.1:6379> GET greeting
"hello"
127.0.0.1:6379> HELP SET        # show syntax for a command
127.0.0.1:6379> HELP @list      # show all commands in a group
127.0.0.1:6379> CLEAR           # clear the screen
127.0.0.1:6379> QUIT
```

### 2.3 Using Redis from Node.js (`node-redis`)

```js
// npm install redis
import { createClient } from 'redis';

const client = createClient({ url: 'redis://localhost:6379' });
client.on('error', (err) => console.error('Redis error', err));
await client.connect();

await client.set('greeting', 'hello', { EX: 60 });    // SET greeting hello EX 60
console.log(await client.get('greeting'));            // "hello"

await client.hSet('user:1', { name: 'Asha', age: '21' });
console.log(await client.hGetAll('user:1'));          // { name: 'Asha', age: '21' }

await client.quit();
```

Client libraries exist for virtually every language (Python `redis-py`, Java `Jedis`/`Lettuce`, C# `StackExchange.Redis`, Go `go-redis`, and so on). They map each Redis command to a method.

---

## 3. Core Concepts

### 3.1 Keys

- A key is a **binary-safe string** (any bytes, up to 512 MB, though keys should be short).
- Keys are **case-sensitive**: `User:1` and `user:1` are different. Commands are **not** case-sensitive: `get`, `GET` and `Get` are the same.
- **Naming convention**: use colon-separated namespaces, such as `object-type:id:field`.

```text
user:1001
user:1001:sessions
order:2026:11:07:pending
cache:product:42:v3
```

- Keep keys readable and reasonably short. Very long keys waste memory and slow comparisons.

### 3.2 Values and data types

| Type | `TYPE` reply | One-line description |
|---|---|---|
| String | `string` | Bytes: text, numbers, serialized objects, images (up to 512 MB). |
| List | `list` | Ordered sequence, fast push/pop at both ends. |
| Hash | `hash` | Map of field → value (like a small object). |
| Set | `set` | Unordered collection of unique strings. |
| Sorted set | `zset` | Unique members ordered by a floating-point score. |
| Stream | `stream` | Append-only log of entries with IDs, with consumer groups. |
| Geospatial | `zset` | Sorted set with geohash scores (no separate type). |
| Bitmap | `string` | Bit operations on a string. |
| Bitfield | `string` | Packed integers inside a string. |
| HyperLogLog | `string` | Probabilistic unique counter. |
| JSON | `ReJSON-RL` | Native JSON document (Redis 8 built in). |
| Time series | `TSDB-TYPE` | Timestamped samples (Redis 8 built in). |
| Bloom / Cuckoo / CMS / Top-K / t-digest | module-specific names | Probabilistic structures (Redis 8 built in). |
| Vector set | `vectorset` | Vector similarity search over embeddings (beta in 8.0). |
| Array | *new in 8.8* | Ordered, indexable collection. Check the 8.8 docs for its commands. |

> A key has **exactly one type** at a time. Running `LPUSH` on a key that holds a string returns a `WRONGTYPE` error.

### 3.3 Databases

A standalone Redis server has **16 numbered databases** (`0`–`15`, controlled by the `databases` setting). Use `SELECT n` to switch. They share the same process and memory; they are only separate keyspaces. **Redis Cluster supports only database 0**, so most modern applications use key prefixes instead of multiple databases.

### 3.4 Atomicity

Every single command is atomic. For multi-step logic you can group commands with `MULTI/EXEC` (§20) or run a Lua script / Function (§22).

### 3.5 Command syntax notation used in this document

```text
COMMAND required [optional] {choice1 | choice2} repeated...
```

- `[ ]` optional
- `a | b` choose one
- `...` can repeat

### 3.6 Return types you will see

| Reply | Meaning |
|---|---|
| `OK` | Simple success |
| `(integer) n` | Number (counts, 0/1 flags, lengths) |
| `"text"` | Bulk string |
| `(nil)` | Missing key/field |
| `1) … 2) …` | Array |
| `(error) …` | Error such as `WRONGTYPE`, `ERR syntax error`, `OOM` |

### 3.7 Glob-style patterns (used by `KEYS`, `SCAN MATCH`, `PSUBSCRIBE`, ACL patterns)

| Pattern | Matches |
|---|---|
| `h?llo` | `hello`, `hallo`, `hxllo` (`?` = any one character) |
| `h*llo` | `hllo`, `heeeello` (`*` = any characters) |
| `h[ae]llo` | `hello`, `hallo` (one of the set) |
| `h[^e]llo` | `hallo`, `hbllo`, not `hello` |
| `h[a-b]llo` | `hallo`, `hbllo` |
| `\*` | literal `*` |

---

## 4. Keys and Generic Commands

### 4.1 Existence, deletion, type

| Command | Syntax | Description |
|---|---|---|
| `EXISTS` | `EXISTS key [key ...]` | Returns how many of the given keys exist (counts duplicates). |
| `DEL` | `DEL key [key ...]` | Deletes keys synchronously. Cost grows with value size. |
| `UNLINK` | `UNLINK key [key ...]` | Like `DEL`, but frees memory in a **background thread**. Prefer for big values. |
| `TYPE` | `TYPE key` | Returns the type name (`string`, `list`, `hash`, …) or `none`. |
| `RENAME` | `RENAME key newkey` | Renames; overwrites `newkey` if it exists. Error if `key` is missing. |
| `RENAMENX` | `RENAMENX key newkey` | Renames only if `newkey` does not exist. |
| `COPY` | `COPY source dest [DB n] [REPLACE]` | Copies a key's value. |
| `MOVE` | `MOVE key db` | Moves a key to another database. |
| `TOUCH` | `TOUCH key [key ...]` | Updates last-access time (affects LRU/LFU). Returns count of existing keys. |
| `RANDOMKEY` | `RANDOMKEY` | Returns a random key, or nil if the DB is empty. |
| `DBSIZE` | `DBSIZE` | Number of keys in the current database. |

```text
127.0.0.1:6379> SET a 1
OK
127.0.0.1:6379> EXISTS a b
(integer) 1
127.0.0.1:6379> UNLINK a
(integer) 1
```

### 4.2 Expiration (TTL) commands

| Command | Syntax | Description |
|---|---|---|
| `EXPIRE` | `EXPIRE key seconds [NX\|XX\|GT\|LT]` | Sets a time-to-live in seconds. |
| `PEXPIRE` | `PEXPIRE key ms [NX\|XX\|GT\|LT]` | Same in milliseconds. |
| `EXPIREAT` | `EXPIREAT key unix-seconds [NX\|XX\|GT\|LT]` | Expire at an absolute Unix timestamp. |
| `PEXPIREAT` | `PEXPIREAT key unix-ms [NX\|XX\|GT\|LT]` | Same in milliseconds. |
| `TTL` | `TTL key` | Remaining seconds. **`-1`** = key exists with no expiry, **`-2`** = key does not exist. |
| `PTTL` | `PTTL key` | Remaining milliseconds (same `-1`/`-2` rules). |
| `EXPIRETIME` | `EXPIRETIME key` | Absolute Unix expiry time in seconds (7.0+). |
| `PEXPIRETIME` | `PEXPIRETIME key` | Same in milliseconds (7.0+). |
| `PERSIST` | `PERSIST key` | Removes the expiry so the key lives forever. |

Option meanings (7.0+): `NX` set only if no expiry exists, `XX` only if an expiry exists, `GT` only if new expiry is greater than current, `LT` only if less.

> Overwriting a key with `SET` **clears** its TTL unless you pass `KEEPTTL`. Commands that only modify the value (`INCR`, `LPUSH`, `HSET`) keep the TTL.

### 4.3 Finding keys

| Command | Syntax | Description |
|---|---|---|
| `KEYS` | `KEYS pattern` | Returns **all** matching keys in one blocking call, O(N). **Do not use in production.** |
| `SCAN` | `SCAN cursor [MATCH pattern] [COUNT n] [TYPE type]` | Incremental iteration. Start with cursor `0`; continue with the returned cursor until it returns `0`. |
| `SSCAN` / `HSCAN` / `ZSCAN` | `SSCAN key cursor [MATCH p] [COUNT n]` | Same idea inside a set / hash / sorted set. |

`SCAN` guarantees: every element that existed for the **whole** iteration is returned at least once; an element may be returned more than once; `COUNT` is a hint, not an exact page size.

```text
127.0.0.1:6379> SCAN 0 MATCH user:* COUNT 100
1) "17"             <- next cursor (0 means finished)
2) 1) "user:1"
   2) "user:2"
```

### 4.4 Inspecting keys

| Command | Description |
|---|---|
| `OBJECT ENCODING key` | Internal encoding (`int`, `embstr`, `listpack`, `hashtable`, `skiplist`, …). |
| `OBJECT FREQ key` | LFU access frequency (only when an LFU policy is active). |
| `OBJECT IDLETIME key` | Seconds since last access (when an LRU policy or no LFU is active). |
| `OBJECT REFCOUNT key` | Reference count of the value. |
| `MEMORY USAGE key [SAMPLES n]` | Bytes used by the key and its value. |
| `DUMP key` | Serialized (RDB-format) value, for `RESTORE`. |
| `RESTORE key ttl serialized [REPLACE] [ABSTTL] [IDLETIME s] [FREQ f]` | Recreates a key from `DUMP` output. |

### 4.5 Sorting

```text
SORT key [BY pattern] [LIMIT offset count] [GET pattern [GET pattern ...]]
         [ASC|DESC] [ALPHA] [STORE destination]
```

Sorts a list, set, or sorted set numerically (or lexicographically with `ALPHA`), optionally looking up external keys (`BY`, `GET`). `SORT_RO` is the read-only variant. It is O(N + M log M), so use with care.

### 4.6 Waiting for durability/replication

| Command | Description |
|---|---|
| `WAIT numreplicas timeout-ms` | Blocks until the preceding writes are acknowledged by that many replicas. |
| `WAITAOF numlocal numreplicas timeout-ms` | Blocks until writes are fsynced to the local AOF and/or replica AOFs (7.2+). |

---

## 5. Strings

The most basic type. A string value is a sequence of bytes of up to **512 MB**. Use it for text, serialized JSON, binary blobs, counters, and flags.

### 5.1 Set and get

| Command | Syntax | Description |
|---|---|---|
| `SET` | `SET key value [NX\|XX] [GET] [EX s\|PX ms\|EXAT ts\|PXAT ts-ms\|KEEPTTL]` | Stores a value. |
| `GET` | `GET key` | Returns the value or `(nil)`. |
| `MSET` | `MSET key value [key value ...]` | Sets many keys atomically. |
| `MGET` | `MGET key [key ...]` | Gets many keys in one round trip (nil for missing). |
| `MSETNX` | `MSETNX key value [key value ...]` | Sets all only if **none** exist (all-or-nothing). |
| `GETSET` | `GETSET key value` | *Deprecated.* Use `SET key value GET`. |
| `GETDEL` | `GETDEL key` | Returns the value and deletes the key. |
| `GETEX` | `GETEX key [EX s\|PX ms\|EXAT ts\|PXAT ts\|PERSIST]` | Returns the value and changes its expiry. |
| `SETNX` | `SETNX key value` | *Deprecated.* Use `SET key value NX`. |
| `SETEX` / `PSETEX` | `SETEX key seconds value` | *Deprecated.* Use `SET key value EX s`. |

`SET` options explained:

| Option | Meaning |
|---|---|
| `NX` | Set only if the key does **not** exist. Basis of simple locks. |
| `XX` | Set only if the key **already** exists. |
| `GET` | Return the old value (nil if none) while setting the new one. |
| `EX` / `PX` | Expire after seconds / milliseconds. |
| `EXAT` / `PXAT` | Expire at a Unix timestamp (seconds / ms). |
| `KEEPTTL` | Keep the existing TTL instead of clearing it. |

```text
127.0.0.1:6379> SET session:abc "user-42" EX 1800 NX
OK
127.0.0.1:6379> SET session:abc "other" NX
(nil)
127.0.0.1:6379> GET session:abc
"user-42"
```

### 5.2 Counters (atomic numeric operations)

Strings that look like 64-bit signed integers can be incremented atomically. A missing key is treated as `0`.

| Command | Description |
|---|---|
| `INCR key` | +1 |
| `DECR key` | −1 |
| `INCRBY key n` | + n |
| `DECRBY key n` | − n |
| `INCRBYFLOAT key x` | + floating-point x |

```text
127.0.0.1:6379> INCR views
(integer) 1
127.0.0.1:6379> INCRBY views 10
(integer) 11
127.0.0.1:6379> SET name "bob"
OK
127.0.0.1:6379> INCR name
(error) ERR value is not an integer or out of range
```

### 5.3 Substring operations

| Command | Syntax | Description |
|---|---|---|
| `APPEND` | `APPEND key value` | Appends; returns new length. Creates the key if missing. |
| `STRLEN` | `STRLEN key` | Length in bytes. |
| `GETRANGE` | `GETRANGE key start end` | Substring; **both indexes inclusive**; negatives count from the end (`-1` = last). |
| `SETRANGE` | `SETRANGE key offset value` | Overwrites part of the string starting at `offset` (pads with zero bytes if needed). |
| `LCS` | `LCS key1 key2 [LEN] [IDX] [MINMATCHLEN n] [WITHMATCHLEN]` | Longest common subsequence of two strings (7.0+). |

### 5.4 Limits and encodings

- Max size: 512 MB.
- Integers are stored in an `int` encoding (8 bytes).
- Short strings (≤ 44 bytes) use `embstr` (one allocation); longer use `raw`. Check with `OBJECT ENCODING`.

---

## 6. Lists

A **list** is an ordered sequence of strings, implemented as a linked list of compact nodes (a *quicklist* of *listpacks*). Insertion at the **head or tail is O(1)**. Access by index in the middle is O(N).

Use for: queues, stacks, recent-activity feeds, simple task lists.

```text
head ◀─────────────────────────────▶ tail
 [ "c" ] ⇄ [ "b" ] ⇄ [ "a" ] ⇄ [ "x" ] ⇄ [ "y" ]
   ▲                                          ▲
 LPUSH / LPOP                          RPUSH / RPOP
```

### 6.1 Adding and removing

| Command | Syntax | Description |
|---|---|---|
| `LPUSH` | `LPUSH key element [element ...]` | Push at head. With several elements, the **last** ends up first. |
| `RPUSH` | `RPUSH key element [element ...]` | Push at tail. |
| `LPUSHX` / `RPUSHX` | `LPUSHX key element ...` | Push only if the list already exists. |
| `LPOP` | `LPOP key [count]` | Remove and return from head (count since 6.2). |
| `RPOP` | `RPOP key [count]` | Remove and return from tail. |
| `LINSERT` | `LINSERT key BEFORE\|AFTER pivot element` | Insert next to the first occurrence of `pivot`. |
| `LSET` | `LSET key index element` | Overwrite the element at `index`. |
| `LREM` | `LREM key count element` | Remove occurrences: `count > 0` head→tail, `< 0` tail→head, `0` all. |
| `LTRIM` | `LTRIM key start stop` | Keep only the given range, drop the rest (great for capped lists). |

### 6.2 Reading

| Command | Syntax | Description |
|---|---|---|
| `LLEN` | `LLEN key` | Length. |
| `LRANGE` | `LRANGE key start stop` | Elements in range (inclusive, negatives allowed). `LRANGE key 0 -1` = everything. |
| `LINDEX` | `LINDEX key index` | Element at index. |
| `LPOS` | `LPOS key element [RANK r] [COUNT n] [MAXLEN m]` | Index of matching element(s). |

### 6.3 Moving between lists

| Command | Description |
|---|---|
| `LMOVE source destination LEFT\|RIGHT LEFT\|RIGHT` | Atomically pop from one list and push to another (6.2+). Replaces `RPOPLPUSH` (deprecated). |
| `LMPOP numkeys key [key ...] LEFT\|RIGHT [COUNT n]` | Pop from the first non-empty list among several (7.0+). |

### 6.4 Blocking variants (for queues)

Blocking commands wait until an element is available instead of returning nil. A timeout of `0` means **wait forever** (in seconds, decimals allowed).

| Command | Description |
|---|---|
| `BLPOP key [key ...] timeout` | Blocking `LPOP`. |
| `BRPOP key [key ...] timeout` | Blocking `RPOP`. |
| `BLMOVE src dst LEFT\|RIGHT LEFT\|RIGHT timeout` | Blocking `LMOVE`. |
| `BLMPOP timeout numkeys key ... LEFT\|RIGHT [COUNT n]` | Blocking `LMPOP`. |
| `BRPOPLPUSH` | *Deprecated.* Use `BLMOVE`. |

### 6.5 Example: a work queue

```text
# Producer
127.0.0.1:6379> LPUSH jobs '{"id":1,"task":"email"}'
(integer) 1

# Worker (waits up to 5 seconds for a job)
127.0.0.1:6379> BRPOP jobs 5
1) "jobs"
2) "{\"id\":1,\"task\":\"email\"}"

# Reliable variant: move to a processing list so a crash does not lose the job
127.0.0.1:6379> BLMOVE jobs jobs:processing RIGHT LEFT 5
```

### 6.6 Example: keep only the latest 100 events

```text
LPUSH events:user:1 "login"
LTRIM events:user:1 0 99
```

---

## 7. Hashes

A **hash** maps **field → value** inside one key. Think of it as one object or row: `user:1 → {name, email, age}`. All field values are strings. Compact for small hashes (stored in a *listpack*).

### 7.1 Core commands

| Command | Syntax | Description |
|---|---|---|
| `HSET` | `HSET key field value [field value ...]` | Set one or more fields. Returns number of **new** fields added. |
| `HGET` | `HGET key field` | Get a field. |
| `HMGET` | `HMGET key field [field ...]` | Get several fields. |
| `HGETALL` | `HGETALL key` | All fields and values. O(N). |
| `HDEL` | `HDEL key field [field ...]` | Delete fields. |
| `HEXISTS` | `HEXISTS key field` | 1 if the field exists. |
| `HLEN` | `HLEN key` | Number of fields. |
| `HKEYS` / `HVALS` | `HKEYS key` | All field names / all values. |
| `HSETNX` | `HSETNX key field value` | Set only if the field does not exist. |
| `HSTRLEN` | `HSTRLEN key field` | Length of a field's value. |
| `HINCRBY` | `HINCRBY key field n` | Atomic integer increment of a field. |
| `HINCRBYFLOAT` | `HINCRBYFLOAT key field x` | Atomic float increment. |
| `HRANDFIELD` | `HRANDFIELD key [count [WITHVALUES]]` | Random field(s). |
| `HSCAN` | `HSCAN key cursor [MATCH p] [COUNT n]` | Incremental iteration. |
| `HMSET` | `HMSET key field value ...` | *Deprecated.* `HSET` accepts multiple pairs. |

```text
127.0.0.1:6379> HSET user:1 name "Asha" email "asha@example.com" visits 0
(integer) 3
127.0.0.1:6379> HINCRBY user:1 visits 1
(integer) 1
127.0.0.1:6379> HGET user:1 name
"Asha"
127.0.0.1:6379> HGETALL user:1
1) "name"
2) "Asha"
3) "email"
4) "asha@example.com"
5) "visits"
6) "1"
```

### 7.2 Field-level expiration *(7.4+)*

Before 7.4 only whole keys could expire. Now **individual hash fields** can have their own TTL.

| Command | Description |
|---|---|
| `HEXPIRE key seconds [NX\|XX\|GT\|LT] FIELDS numfields field [field ...]` | Set TTL (seconds) on fields. |
| `HPEXPIRE` | Same, in milliseconds. |
| `HEXPIREAT` / `HPEXPIREAT` | Absolute Unix time (seconds / ms). |
| `HTTL` / `HPTTL` | Remaining TTL of fields (seconds / ms). |
| `HEXPIRETIME` / `HPEXPIRETIME` | Absolute expiry time of fields. |
| `HPERSIST key FIELDS numfields field [field ...]` | Remove field expiry. |

### 7.3 Redis 8 hash additions

| Command | Description |
|---|---|
| `HGETDEL key FIELDS numfields field ...` | Get field values and delete those fields. |
| `HGETEX key [EX\|PX\|EXAT\|PXAT\|PERSIST] FIELDS numfields field ...` | Get field values and optionally set/clear their expiry. |
| `HSETEX key [FNX\|FXX] [EX\|PX\|EXAT\|PXAT\|KEEPTTL] FIELDS numfields field value ...` | Set fields and optionally set their expiry in one step. |

Redis 8.8 also adds **field-level keyspace notifications** for hash fields.

### 7.4 When to use hashes vs JSON strings

- **Hash**: flat objects, you update single fields often, you want per-field atomic counters or TTLs.
- **JSON string** (`SET` + serialized JSON): you always read/write the whole object.
- **JSON type** (§14): nested documents with partial updates and indexing.

---

## 8. Sets

A **set** is an **unordered collection of unique strings**. Adding an existing member does nothing. Membership checks and add/remove are O(1).

Use for: tags, unique visitors, "who liked this", relationships, deduplication.

### 8.1 Commands

| Command | Syntax | Description |
|---|---|---|
| `SADD` | `SADD key member [member ...]` | Add members; returns count of new ones. |
| `SREM` | `SREM key member [member ...]` | Remove members. |
| `SMEMBERS` | `SMEMBERS key` | All members. O(N), avoid on big sets (use `SSCAN`). |
| `SISMEMBER` | `SISMEMBER key member` | 1 if member exists. |
| `SMISMEMBER` | `SMISMEMBER key member [member ...]` | Check several members at once (6.2+). |
| `SCARD` | `SCARD key` | Number of members. |
| `SPOP` | `SPOP key [count]` | Remove and return random member(s). |
| `SRANDMEMBER` | `SRANDMEMBER key [count]` | Return random member(s) without removing. A **negative** count allows repeats. |
| `SMOVE` | `SMOVE source dest member` | Atomically move a member. |
| `SSCAN` | `SSCAN key cursor [MATCH p] [COUNT n]` | Incremental iteration. |

### 8.2 Set algebra

| Command | Description |
|---|---|
| `SINTER key [key ...]` | Members present in **all** sets (intersection). |
| `SINTERSTORE dest key [key ...]` | Same, stored in `dest`. |
| `SINTERCARD numkeys key [key ...] [LIMIT n]` | Only the **size** of the intersection (7.0+). |
| `SUNION key [key ...]` | Members present in **any** set (union). |
| `SUNIONSTORE dest key [key ...]` | Union stored in `dest`. |
| `SDIFF key [key ...]` | Members in the first set but not in the others. |
| `SDIFFSTORE dest key [key ...]` | Difference stored in `dest`. |

```text
127.0.0.1:6379> SADD tags:post:1 redis cache database
(integer) 3
127.0.0.1:6379> SADD tags:post:2 redis streams
(integer) 2
127.0.0.1:6379> SINTER tags:post:1 tags:post:2
1) "redis"
127.0.0.1:6379> SUNION tags:post:1 tags:post:2
1) "redis"
2) "cache"
3) "database"
4) "streams"
```

---

## 9. Sorted Sets

A **sorted set** (ZSET) holds **unique members**, each with a **floating-point score**. Members are kept ordered by score (ties broken lexicographically). Internally a **skip list + hash table** (or listpack when small), giving **O(log N)** insert/update and range queries.

Use for: leaderboards, priority queues, time-ordered indexes (score = timestamp), rate limiters (sliding window), auto-complete (same score, lex order).

### 9.1 Adding, updating, removing

| Command | Syntax | Description |
|---|---|---|
| `ZADD` | `ZADD key [NX\|XX] [GT\|LT] [CH] [INCR] score member [score member ...]` | Add or update members. |
| `ZINCRBY` | `ZINCRBY key increment member` | Add to a member's score. |
| `ZREM` | `ZREM key member [member ...]` | Remove members. |
| `ZREMRANGEBYRANK` | `ZREMRANGEBYRANK key start stop` | Remove by rank range. |
| `ZREMRANGEBYSCORE` | `ZREMRANGEBYSCORE key min max` | Remove by score range. |
| `ZREMRANGEBYLEX` | `ZREMRANGEBYLEX key min max` | Remove by lexicographic range. |
| `ZPOPMIN` / `ZPOPMAX` | `ZPOPMIN key [count]` | Pop lowest / highest scored. |
| `BZPOPMIN` / `BZPOPMAX` | `BZPOPMIN key [key ...] timeout` | Blocking pops. |
| `ZMPOP` / `BZMPOP` | `ZMPOP numkeys key ... MIN\|MAX [COUNT n]` | Pop from first non-empty zset (7.0+). |

`ZADD` options: `NX` add only new, `XX` update only existing, `GT` update only if new score is **greater**, `LT` only if **less**, `CH` return count of **changed** (not just added), `INCR` act like `ZINCRBY`.

### 9.2 Reading

| Command | Syntax | Description |
|---|---|---|
| `ZCARD` | `ZCARD key` | Number of members. |
| `ZCOUNT` | `ZCOUNT key min max` | Members with score in range. |
| `ZLEXCOUNT` | `ZLEXCOUNT key min max` | Members in lex range. |
| `ZSCORE` | `ZSCORE key member` | Score of a member. |
| `ZMSCORE` | `ZMSCORE key member [member ...]` | Scores of several members. |
| `ZRANK` | `ZRANK key member [WITHSCORE]` | 0-based rank, lowest score first. |
| `ZREVRANK` | `ZREVRANK key member [WITHSCORE]` | Rank, highest score first. |
| `ZRANGE` | `ZRANGE key start stop [BYSCORE\|BYLEX] [REV] [LIMIT offset count] [WITHSCORES]` | Unified range query (6.2+). |
| `ZRANGESTORE` | `ZRANGESTORE dest src min max [BYSCORE\|BYLEX] [REV] [LIMIT o c]` | Store the result of a range. |
| `ZRANDMEMBER` | `ZRANDMEMBER key [count [WITHSCORES]]` | Random member(s). |
| `ZSCAN` | `ZSCAN key cursor [MATCH p] [COUNT n]` | Incremental iteration. |
| `ZREVRANGE`, `ZRANGEBYSCORE`, `ZREVRANGEBYSCORE`, `ZRANGEBYLEX`, `ZREVRANGEBYLEX` | | *Deprecated* since 6.2. Use `ZRANGE` with options. |

**Range syntax.**

- By rank: `0 -1` = all, `0 9` = top 10 (lowest scores first; add `REV` for highest first).
- By score: `ZRANGE key 50 100 BYSCORE`. `(50` means **exclusive**. `-inf` and `+inf` are allowed.
- By lex: `[a` inclusive, `(a` exclusive, `-` min, `+` max (only meaningful when scores are equal).

### 9.3 Set algebra on sorted sets

| Command | Description |
|---|---|
| `ZUNION numkeys key ... [WEIGHTS w ...] [AGGREGATE SUM\|MIN\|MAX] [WITHSCORES]` | Union (6.2+). |
| `ZUNIONSTORE dest numkeys key ... [WEIGHTS ...] [AGGREGATE ...]` | Union stored. |
| `ZINTER` / `ZINTERSTORE` / `ZINTERCARD` | Intersection variants. |
| `ZDIFF` / `ZDIFFSTORE` | Difference variants. |

Redis 8.8 adds a `COUNT` aggregator to `ZUNION`, `ZINTER`, `ZUNIONSTORE`, `ZINTERSTORE`.

```text
127.0.0.1:6379> ZADD leaderboard 1500 "alice" 2300 "bob" 1800 "carol"
(integer) 3
127.0.0.1:6379> ZINCRBY leaderboard 200 "alice"
"1700"
127.0.0.1:6379> ZRANGE leaderboard 0 2 REV WITHSCORES
1) "bob"
2) "2300"
3) "carol"
4) "1800"
5) "alice"
6) "1700"
127.0.0.1:6379> ZRANK leaderboard "alice" WITHSCORE
1) (integer) 0
2) "1700"
127.0.0.1:6379> ZREVRANK leaderboard "alice"
(integer) 2
```

---

## 10. Streams

A **stream** is an **append-only log** of entries. Each entry has a unique, auto-generated **ID** and a set of field-value pairs. Streams support **consumer groups**: multiple workers share a stream, each entry is delivered to one consumer in the group, and entries stay *pending* until acknowledged.

Use for: event sourcing, durable message queues, activity feeds, log/metric ingestion.

### 10.1 Entry IDs

An ID looks like `1699353000000-0`: **millisecond timestamp + sequence number**. IDs are strictly increasing.

- `*` in `XADD` = auto-generate the ID.
- `-` and `+` mean smallest and largest possible IDs.
- `$` (in `XREAD`/`XGROUP`) = "only entries added after now".
- `>` (in `XREADGROUP`) = "entries never delivered to any consumer in this group".

### 10.2 Writing, reading, trimming

| Command | Syntax | Description |
|---|---|---|
| `XADD` | `XADD key [NOMKSTREAM] [MAXLEN\|MINID [=\|~] threshold [LIMIT n]] *\|id field value [field value ...]` | Append an entry. |
| `XLEN` | `XLEN key` | Number of entries. |
| `XRANGE` | `XRANGE key start end [COUNT n]` | Entries in an ID range (ascending). |
| `XREVRANGE` | `XREVRANGE key end start [COUNT n]` | Same, descending. |
| `XREAD` | `XREAD [COUNT n] [BLOCK ms] STREAMS key [key ...] id [id ...]` | Read entries with ID greater than the given ID(s); `BLOCK` waits for new data. |
| `XDEL` | `XDEL key id [id ...]` | Delete specific entries. |
| `XTRIM` | `XTRIM key MAXLEN\|MINID [=\|~] threshold [LIMIT n]` | Cap the stream. `~` allows approximate (faster) trimming. |
| `XSETID` | `XSETID key last-id ...` | Set the stream's last ID (advanced). |

```text
127.0.0.1:6379> XADD orders * customer alice total 49.90
"1731000000000-0"
127.0.0.1:6379> XADD orders MAXLEN ~ 10000 * customer bob total 12.00
"1731000000001-0"
127.0.0.1:6379> XRANGE orders - + COUNT 10
127.0.0.1:6379> XREAD COUNT 5 BLOCK 5000 STREAMS orders $
```

### 10.3 Consumer groups

| Command | Description |
|---|---|
| `XGROUP CREATE key group id\|$ [MKSTREAM] [ENTRIESREAD n]` | Create a group. `$` = start from new entries, `0` = from the beginning. |
| `XGROUP CREATECONSUMER key group consumer` | Explicitly create a consumer. |
| `XGROUP DELCONSUMER key group consumer` | Delete a consumer. |
| `XGROUP DESTROY key group` | Delete the group. |
| `XGROUP SETID key group id\|$` | Move the group's last-delivered ID. |
| `XREADGROUP GROUP group consumer [COUNT n] [BLOCK ms] [NOACK] STREAMS key [key ...] id [id ...]` | Read as a consumer. Use `>` for new messages, or an explicit ID (like `0`) to re-read this consumer's pending messages. |
| `XACK key group id [id ...]` | Acknowledge processed entries (removes from pending list). |
| `XNACK` | *(8.8+)* Lets a consumer explicitly release pending messages. |
| `XPENDING key group [[IDLE ms] start end count [consumer]]` | Inspect the Pending Entries List (PEL). |
| `XCLAIM key group consumer min-idle-time id [id ...]` | Take over pending messages idle longer than the threshold. |
| `XAUTOCLAIM key group consumer min-idle-time start [COUNT n]` | Scan and claim idle pending messages automatically (6.2+). |
| `XINFO STREAM key` / `XINFO GROUPS key` / `XINFO CONSUMERS key group` | Metadata and diagnostics. |

### 10.4 Consumer-group flow

```text
Producer ──XADD──▶  [ stream: 1-0, 2-0, 3-0, 4-0, 5-0 ... ]
                         │
                  XGROUP CREATE (group "workers")
                         │
        ┌────────────────┴───────────────┐
 XREADGROUP (consumer A)          XREADGROUP (consumer B)
   gets 1-0, 3-0                    gets 2-0, 4-0
        │                                │
   process, XACK 1-0 3-0            crashes before XACK
        │                                │
        ▼                                ▼
   removed from PEL            2-0, 4-0 stay in PEL
                                       │
                         consumer A: XAUTOCLAIM … min-idle 60000
                                 (takes over and reprocesses)
```

**Streams vs Pub/Sub vs Lists**: Pub/Sub forgets messages (§19). Lists remove an item once popped. Streams **retain** history, support multiple independent groups, replay, and acknowledgments.

---

## 11. Geospatial

Geo commands store coordinates inside a **sorted set**, using a **52-bit geohash** as the score. Because it is a sorted set, you can use `ZREM`, `ZRANGE`, `ZCARD`, etc. on a geo key too.

Valid ranges: longitude −180 to 180, latitude about −85.05112878 to 85.05112878.

| Command | Syntax | Description |
|---|---|---|
| `GEOADD` | `GEOADD key [NX\|XX] [CH] longitude latitude member [...]` | Add locations. |
| `GEOPOS` | `GEOPOS key member [member ...]` | Coordinates of members. |
| `GEODIST` | `GEODIST key m1 m2 [M\|KM\|FT\|MI]` | Distance between two members. |
| `GEOHASH` | `GEOHASH key member [...]` | Geohash string of members. |
| `GEOSEARCH` | `GEOSEARCH key FROMMEMBER m \| FROMLONLAT lon lat  BYRADIUS r unit \| BYBOX w h unit  [ASC\|DESC] [COUNT n [ANY]] [WITHCOORD] [WITHDIST] [WITHHASH]` | Find members within a circle or box (6.2+). |
| `GEOSEARCHSTORE` | `GEOSEARCHSTORE dest src ... [STOREDIST]` | Store search results. |
| `GEORADIUS`, `GEORADIUSBYMEMBER` | | *Deprecated.* Use `GEOSEARCH`. |

```text
127.0.0.1:6379> GEOADD stores 77.5946 12.9716 "bengaluru" 72.8777 19.0760 "mumbai" 77.2090 28.6139 "delhi"
(integer) 3
127.0.0.1:6379> GEODIST stores bengaluru mumbai KM
"845.5"        (approximate; value depends on the model used)
127.0.0.1:6379> GEOSEARCH stores FROMLONLAT 77.6 13.0 BYRADIUS 50 km WITHDIST
```

---

## 12. Bitmaps and Bitfields

Bitmaps are **not a separate type**; they are bit-level operations on a **string**. A string of $N$ bytes holds $8N$ bits. Setting bit offset $i$ grows the string as needed.

Use for: daily-active-user flags (bit offset = user ID), feature flags, presence, bloom-style structures.

### 12.1 Bitmap commands

| Command | Syntax | Description |
|---|---|---|
| `SETBIT` | `SETBIT key offset 0\|1` | Set a bit; returns the previous value. |
| `GETBIT` | `GETBIT key offset` | Read a bit. |
| `BITCOUNT` | `BITCOUNT key [start end [BYTE\|BIT]]` | Number of bits set to 1. |
| `BITPOS` | `BITPOS key 0\|1 [start [end [BYTE\|BIT]]]` | Position of the first 0 or 1 bit. |
| `BITOP` | `BITOP AND\|OR\|XOR\|NOT dest key [key ...]` | Bitwise operation across strings, result stored in `dest`. |

**Memory estimate.** For user IDs up to $10{,}000{,}000$ one bit each:

$$
\frac{10{,}000{,}000 \text{ bits}}{8 \text{ bits/byte}} = 1{,}250{,}000 \text{ bytes} \approx 1.19\ \text{MB}
$$

```text
# Mark user 1234 as active on 2026-11-07
SETBIT active:2026-11-07 1234 1
# How many users were active that day?
BITCOUNT active:2026-11-07
# Users active on BOTH days
BITOP AND active:both active:2026-11-06 active:2026-11-07
```

### 12.2 Bitfields

`BITFIELD` treats a string as an array of arbitrary-width integers (1–64 bits signed `i` or 63 bits unsigned `u`), packed back to back. Signed types `i1`–`i64`, unsigned types `u1`–`u63`.

```text
BITFIELD key [GET type offset] [SET type offset value]
             [INCRBY type offset increment] [OVERFLOW WRAP|SAT|FAIL]
```

- `type`: `u8`, `i16`, `u4`, etc.
- `offset`: a bit offset, or `#n` to mean "n-th item of that width".
- `OVERFLOW`: `WRAP` (default, wraps around), `SAT` (saturates at min/max), `FAIL` (returns nil, no change).

`BITFIELD_RO` is the read-only form (`GET` only).

---

## 13. HyperLogLog

A **probabilistic** structure that estimates the **number of distinct elements** using a tiny, fixed amount of memory.

| Command | Description |
|---|---|
| `PFADD key element [element ...]` | Add elements; returns 1 if the estimate changed. |
| `PFCOUNT key [key ...]` | Estimated unique count (union if several keys). |
| `PFMERGE destkey sourcekey [sourcekey ...]` | Merge several HyperLogLogs into one. |

**Accuracy and memory (with the math).**
Redis uses $m = 2^{14} = 16{,}384$ registers of 6 bits each.

$$
\text{memory} = 16{,}384 \times 6\ \text{bits} = 98{,}304\ \text{bits} = 12{,}288\ \text{bytes} = 12\ \text{KB}
$$

The standard error of the HyperLogLog estimate is:

$$
\text{SE} \approx \frac{1.04}{\sqrt{m}} = \frac{1.04}{\sqrt{16{,}384}} = \frac{1.04}{128} \approx 0.0081 = 0.81\%
$$

So counting a billion unique visitors costs at most 12 KB with about 0.81% typical error. You **cannot** list the elements back or remove one.

```text
127.0.0.1:6379> PFADD visitors:2026-11-07 "u1" "u2" "u3" "u1"
(integer) 1
127.0.0.1:6379> PFCOUNT visitors:2026-11-07
(integer) 3
```

---

## 14. JSON

Built into Redis 8. Stores a **native JSON document** under a key and lets you read and update **parts** of it atomically using **JSONPath**.

### 14.1 JSONPath cheat sheet

| Path | Meaning |
|---|---|
| `$` | Root of the document |
| `$.name` | Field `name` at root |
| `$.address.city` | Nested field |
| `$.skills[0]` | First array element |
| `$.skills[*]` | All array elements |
| `$..price` | Recursive descent: every `price` anywhere |
| `$.items[?(@.qty>2)]` | Filter expression |

With `$`-style paths, results come back as an **array** (a path can match multiple values).

### 14.2 Commands

| Command | Description |
|---|---|
| `JSON.SET key path value [NX\|XX]` | Set a value at a path (`$` for the whole doc). |
| `JSON.GET key [path ...]` | Read values. |
| `JSON.MGET key [key ...] path` | Read the same path from many keys. |
| `JSON.MSET key path value [key path value ...]` | Set many at once. |
| `JSON.DEL key [path]` | Delete a path or the whole key. |
| `JSON.TYPE key [path]` | JSON type at path. |
| `JSON.MERGE key path value` | Merge-patch semantics. |
| `JSON.CLEAR key [path]` | Empty arrays/objects, set numbers to 0. |
| `JSON.TOGGLE key path` | Flip a boolean. |
| `JSON.NUMINCRBY key path n` | Add to a number. |
| `JSON.NUMMULTBY key path n` | Multiply a number. |
| `JSON.STRAPPEND key [path] value` | Append to a string. |
| `JSON.STRLEN key [path]` | String length. |
| `JSON.ARRAPPEND key path value [value ...]` | Append to an array. |
| `JSON.ARRINSERT key path index value ...` | Insert into an array. |
| `JSON.ARRINDEX key path value` | Find the index of a value. |
| `JSON.ARRLEN key [path]` | Array length. |
| `JSON.ARRPOP key [path [index]]` | Pop from an array. |
| `JSON.ARRTRIM key path start stop` | Trim an array. |
| `JSON.OBJKEYS key [path]` | Object keys. |
| `JSON.OBJLEN key [path]` | Number of keys. |
| `JSON.RESP key [path]` | Document in RESP form. |
| `JSON.DEBUG MEMORY key [path]` | Memory used. |

Redis 8.8 adds an `FPHA` argument to `JSON.SET` for choosing the floating-point type of homogeneous float arrays.

```text
127.0.0.1:6379> JSON.SET user:1 $ '{"name":"Asha","age":21,"skills":["node","redis"]}'
OK
127.0.0.1:6379> JSON.GET user:1 $.name
"[\"Asha\"]"
127.0.0.1:6379> JSON.NUMINCRBY user:1 $.age 1
"[22]"
127.0.0.1:6379> JSON.ARRAPPEND user:1 $.skills '"docker"'
1) (integer) 3
```

JSON documents can be indexed with the Query Engine (§18).

---

## 15. Time Series

Built into Redis 8. Stores **(timestamp, value)** samples with compression, retention policies, labels for filtering, and **downsampling rules**. Use for IoT sensors, metrics, prices.

### 15.1 Commands

| Command | Description |
|---|---|
| `TS.CREATE key [RETENTION ms] [ENCODING COMPRESSED\|UNCOMPRESSED] [DUPLICATE_POLICY policy] [LABELS label value ...]` | Create a series. |
| `TS.ALTER key ...` | Change settings of an existing series. |
| `TS.ADD key timestamp value [options]` | Add one sample. `*` as timestamp = now (server time). Creates the series if missing. |
| `TS.MADD key ts value [key ts value ...]` | Add to several series. |
| `TS.INCRBY` / `TS.DECRBY key value [TIMESTAMP ts]` | Increment/decrement the latest sample. |
| `TS.DEL key from to` | Delete samples in a range. |
| `TS.GET key` | Latest sample. |
| `TS.MGET FILTER label=value ...` | Latest sample of every matching series. |
| `TS.RANGE key from to [AGGREGATION type bucket] [COUNT n] [FILTER_BY_TS ...] [FILTER_BY_VALUE min max]` | Range query (`-` and `+` mean min/max). |
| `TS.REVRANGE` | Same, newest first. |
| `TS.MRANGE` / `TS.MREVRANGE ... FILTER label=value ...` | Range query across many series (optionally `GROUPBY label REDUCE fn`). |
| `TS.CREATERULE source dest AGGREGATION type bucket` | Automatic compaction (downsampling) into another series. |
| `TS.DELETERULE source dest` | Remove a rule. |
| `TS.INFO key` | Series metadata. |
| `TS.QUERYINDEX FILTER ...` | List series keys matching label filters. |

Aggregation types: `avg`, `sum`, `min`, `max`, `range`, `count`, `first`, `last`, `std.p`, `std.s`, `var.p`, `var.s`, `twa`.

`DUPLICATE_POLICY` (for samples with an existing timestamp): `BLOCK`, `FIRST`, `LAST`, `MIN`, `MAX`, `SUM`.

```text
127.0.0.1:6379> TS.CREATE temp:room1 RETENTION 86400000 LABELS room 1 type temp
OK
127.0.0.1:6379> TS.ADD temp:room1 * 22.5
(integer) 1731000000000
127.0.0.1:6379> TS.RANGE temp:room1 - + AGGREGATION avg 60000
127.0.0.1:6379> TS.CREATE temp:room1:hourly LABELS room 1 type temp-hourly
127.0.0.1:6379> TS.CREATERULE temp:room1 temp:room1:hourly AGGREGATION avg 3600000
```

---

## 16. Probabilistic Data Structures

Built into Redis 8 (in addition to HyperLogLog, §13). They trade **exactness for tiny memory** and speed.

| Structure | Question it answers | Errors possible |
|---|---|---|
| **Bloom filter** | "Have I **probably** seen this item?" | False positives (never false negatives) |
| **Cuckoo filter** | Same as Bloom, but supports **deletion** | False positives |
| **Count-Min Sketch** | "About how many times has this item appeared?" | Over-estimates only |
| **Top-K** | "Which are the K most frequent items?" | Approximate counts |
| **t-digest** | "What is the median / 99th percentile of this stream?" | Small rank error |

### 16.1 Bloom filter

Uses a bit array of $m$ bits and $k$ hash functions. After inserting $n$ items, the false-positive probability is approximately:

$$
p \approx \left(1 - e^{-kn/m}\right)^k
$$

Reading it piece by piece:

- $kn$ = total number of bits that were set (each of $n$ items sets $k$ bits, some overlap).
- $kn/m$ = average number of times each bit was hit.
- $e^{-kn/m}$ = chance that one particular bit is still 0.
- $1 - e^{-kn/m}$ = chance that one particular bit is 1.
- Raising to the power $k$ = chance that **all** $k$ bits checked for a never-inserted item happen to be 1.

The best $k$ for given $m, n$ is $k = \frac{m}{n}\ln 2$.

| Command | Description |
|---|---|
| `BF.RESERVE key error_rate capacity [EXPANSION n] [NONSCALING]` | Create with a target error rate and expected size. |
| `BF.ADD key item` / `BF.MADD key item ...` | Add one / many (creates the filter if missing). |
| `BF.EXISTS key item` / `BF.MEXISTS key item ...` | Check one / many. |
| `BF.INSERT key [CAPACITY c] [ERROR e] [NOCREATE] ITEMS item ...` | Add many with options. |
| `BF.CARD key` | Number of items added (approx). |
| `BF.INFO key` | Filter details. |
| `BF.SCANDUMP` / `BF.LOADCHUNK` | Incremental backup/restore. |

```text
127.0.0.1:6379> BF.RESERVE seen:urls 0.01 1000000
OK
127.0.0.1:6379> BF.ADD seen:urls "https://example.com/a"
(integer) 1
127.0.0.1:6379> BF.EXISTS seen:urls "https://example.com/a"
(integer) 1
```

### 16.2 Cuckoo filter

| Command | Description |
|---|---|
| `CF.RESERVE key capacity [BUCKETSIZE n] [MAXITERATIONS n] [EXPANSION n]` | Create. |
| `CF.ADD key item` / `CF.ADDNX key item` | Add (the `NX` form only if not already present). |
| `CF.INSERT` / `CF.INSERTNX` | Add many with options. |
| `CF.EXISTS` / `CF.MEXISTS` | Check. |
| `CF.DEL key item` | Delete one occurrence. |
| `CF.COUNT key item` | Approximate occurrences. |
| `CF.INFO key`, `CF.SCANDUMP`, `CF.LOADCHUNK` | Details and backup. |

### 16.3 Count-Min Sketch

| Command | Description |
|---|---|
| `CMS.INITBYDIM key width depth` | Create with explicit dimensions. |
| `CMS.INITBYPROB key error probability` | Create from an error bound and its probability. |
| `CMS.INCRBY key item increment [item increment ...]` | Count items. |
| `CMS.QUERY key item [item ...]` | Estimated counts. |
| `CMS.MERGE dest numkeys src [src ...] [WEIGHTS w ...]` | Merge sketches of identical dimensions. |
| `CMS.INFO key` | Details. |

### 16.4 Top-K

| Command | Description |
|---|---|
| `TOPK.RESERVE key topk [width depth decay]` | Create. |
| `TOPK.ADD key item [item ...]` | Add items (returns any item evicted from the top-K). |
| `TOPK.INCRBY key item increment ...` | Add with weights. |
| `TOPK.QUERY key item ...` | Is the item currently in the top-K? |
| `TOPK.COUNT key item ...` | Estimated counts. |
| `TOPK.LIST key [WITHCOUNT]` | List the top-K items. |
| `TOPK.INFO key` | Details. |

### 16.5 t-digest

| Command | Description |
|---|---|
| `TDIGEST.CREATE key [COMPRESSION c]` | Create. |
| `TDIGEST.ADD key value [value ...]` | Add observations. |
| `TDIGEST.QUANTILE key q [q ...]` | Value at quantile(s), e.g. `0.5`, `0.99`. |
| `TDIGEST.CDF key value ...` | Fraction of observations ≤ value. |
| `TDIGEST.RANK` / `REVRANK` / `BYRANK` / `BYREVRANK` | Rank-based queries. |
| `TDIGEST.MIN` / `MAX` / `TRIMMED_MEAN` | Summary stats. |
| `TDIGEST.MERGE` / `RESET` / `INFO` | Merge, clear, details. |

---

## 17. Vector Sets

> **Status:** introduced as **beta** in Redis 8.0. The API may change, so check the current docs before relying on exact options.

A **vector set** stores **elements with vector embeddings** (arrays of numbers produced by an AI model) and finds the **most similar** elements to a query vector (approximate nearest neighbor search, HNSW-based). It was designed by Salvatore Sanfilippo (Redis's creator) and is inspired by sorted sets. It complements vector search in the Query Engine (§18).

| Command | Description |
|---|---|
| `VADD key [REDUCE dim] FP32\|VALUES num vector element [CAS] [NOQUANT\|Q8\|BIN] [EF n] [SETATTR json] [M n]` | Add an element with its vector. |
| `VSIM key ELE element \| FP32 blob \| VALUES num v1 v2 ... [WITHSCORES] [COUNT n] [FILTER expr] ...` | Find elements most similar to a given element or vector. |
| `VCARD key` | Number of elements. |
| `VDIM key` | Vector dimension. |
| `VEMB key element` | Get an element's vector. |
| `VREM key element` | Remove an element. |
| `VISMEMBER key element` | Membership check. |
| `VSETATTR` / `VGETATTR key element` | Attach/read JSON attributes (usable in `FILTER`). |
| `VRANDMEMBER key [count]` | Random elements. |
| `VLINKS key element` | Graph neighbors in the HNSW index. |
| `VINFO key` | Index details. |

Vector similarity metrics (used by most vector systems, including the Query Engine):

$$
\text{cosine\_similarity}(a,b)=\frac{a\cdot b}{\lVert a\rVert\,\lVert b\rVert}
\qquad
\text{L2}(a,b)=\sqrt{\sum_i (a_i-b_i)^2}
\qquad
\text{IP}(a,b)=\sum_i a_i b_i
$$

- $a\cdot b = \sum_i a_i b_i$ multiplies matching components and adds them.
- $\lVert a\rVert = \sqrt{\sum_i a_i^2}$ is the vector's length. Dividing by the lengths in cosine similarity removes the effect of magnitude, so only direction matters.

---

## 18. Redis Query Engine (Search)

Built into Redis 8 (previously "RediSearch"). It lets you create **secondary indexes** over **hashes and JSON documents** and then run **full-text search, exact filters, aggregations, and vector similarity queries**.

### 18.1 Index management

| Command | Description |
|---|---|
| `FT.CREATE index [ON HASH\|JSON] [PREFIX n prefix ...] [FILTER expr] SCHEMA field [AS alias] type [options] ...` | Create an index; matching keys are indexed automatically (and kept in sync). |
| `FT.ALTER index SCHEMA ADD ...` | Add fields to an index. |
| `FT.DROPINDEX index [DD]` | Delete an index (`DD` also deletes documents). |
| `FT.INFO index` | Index details and stats. |
| `FT._LIST` | List all indexes. |
| `FT.ALIASADD` / `ALIASUPDATE` / `ALIASDEL` | Index aliases. |
| `FT.TAGVALS index field` | Distinct values of a TAG field. |
| `FT.SYNUPDATE` / `FT.SYNDUMP` | Synonym groups. |
| `FT.DICTADD` / `DICTDEL` / `DICTDUMP` | Dictionaries (for spell check, stop words). |
| `FT.SPELLCHECK`, `FT.SUGADD`/`SUGGET`/`SUGDEL`/`SUGLEN` | Spell-check and auto-suggest. |
| `FT.EXPLAIN`, `FT.EXPLAINCLI`, `FT.PROFILE` | Query plan and profiling. |

### 18.2 Field types

| Type | Use |
|---|---|
| `TEXT` | Full-text search (tokenized, stemmed, ranked by relevance). |
| `TAG` | Exact-match categorical values (ids, categories, enums). |
| `NUMERIC` | Range queries on numbers. |
| `GEO` | Radius queries on longitude/latitude. |
| `GEOSHAPE` | Polygon / point shape queries. |
| `VECTOR` | Similarity search (algorithms `FLAT` or `HNSW`; metrics `L2`, `IP`, `COSINE`). |

### 18.3 Querying

```text
# Index hashes whose keys start with "product:"
FT.CREATE idx:products ON HASH PREFIX 1 product:
  SCHEMA name TEXT SORTABLE  category TAG  price NUMERIC SORTABLE

HSET product:1 name "Gaming Laptop" category "electronics" price 1299
HSET product:2 name "Office Laptop" category "electronics" price 699

# Full text + numeric filter + sort + limit
FT.SEARCH idx:products "@name:laptop @price:[500 1000]" SORTBY price ASC LIMIT 0 10

# Tag filter
FT.SEARCH idx:products "@category:{electronics}"

# Aggregation: count products per category, average price
FT.AGGREGATE idx:products "*"
  GROUPBY 1 @category
  REDUCE COUNT 0 AS n
  REDUCE AVG 1 @price AS avg_price
  SORTBY 2 @n DESC
```

Redis 8.8 adds a new `FT.AGGREGATE` reducer to unwind grouped documents after `GROUPBY` and sort within each group.

### 18.4 Vector search (KNN)

```text
FT.CREATE idx:docs ON HASH PREFIX 1 doc:
  SCHEMA title TEXT
         embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 384 DISTANCE_METRIC COSINE

# Query: 5 nearest neighbours to a query vector (passed as a binary blob parameter)
FT.SEARCH idx:docs "*=>[KNN 5 @embedding $vec AS score]"
  PARAMS 2 vec "<binary-float32-blob>"
  SORTBY score  RETURN 2 title score  DIALECT 2
```

This is the core of **RAG (retrieval-augmented generation)** pipelines: embed documents, store embeddings in Redis, embed the user's question, run KNN, pass the top matches to an LLM.

---

## 19. Pub/Sub

Publish/Subscribe messaging: publishers send messages to **channels**; every client currently subscribed to that channel receives the message.

**Delivery guarantee: at-most-once, fire-and-forget.** If a subscriber is offline or slow, it misses the message. Nothing is stored. If you need durability and replay, use **Streams** (§10).

| Command | Description |
|---|---|
| `PUBLISH channel message` | Send a message; returns the number of subscribers that received it. |
| `SUBSCRIBE channel [channel ...]` | Listen to channels. |
| `UNSUBSCRIBE [channel ...]` | Stop listening. |
| `PSUBSCRIBE pattern [pattern ...]` | Subscribe by glob pattern (`news.*`). |
| `PUNSUBSCRIBE [pattern ...]` | Unsubscribe from patterns. |
| `SSUBSCRIBE` / `SUNSUBSCRIBE` / `SPUBLISH` | **Sharded** Pub/Sub (7.0+): messages stay within the shard that owns the channel's hash slot, which scales in Cluster. |
| `PUBSUB CHANNELS [pattern]` | Active channels. |
| `PUBSUB NUMSUB [channel ...]` | Subscriber counts per channel. |
| `PUBSUB NUMPAT` | Number of pattern subscriptions. |
| `PUBSUB SHARDCHANNELS` / `SHARDNUMSUB` | Sharded equivalents. |

Under **RESP2**, a connection that has subscribed can only run subscribe-family commands (plus `PING`/`QUIT`), so use a dedicated connection for subscribing. **RESP3** removes that restriction.

```text
# Terminal A
127.0.0.1:6379> SUBSCRIBE news
1) "subscribe"
2) "news"
3) (integer) 1

# Terminal B
127.0.0.1:6379> PUBLISH news "hello"
(integer) 1

# Terminal A now prints:
1) "message"
2) "news"
3) "hello"
```

### 19.1 Keyspace notifications

Redis can publish events when keys change (expired, deleted, modified). Disabled by default.

```text
CONFIG SET notify-keyspace-events KEA      # K=keyspace, E=keyevent, A=all classes
PSUBSCRIBE __keyevent@0__:expired
```

Flags include `g` generic, `$` string, `l` list, `s` set, `h` hash, `z` zset, `x` expired, `e` evicted, `t` stream, `d` module, `m` key-miss. Notifications are as unreliable as Pub/Sub (fire-and-forget).

---

## 20. Transactions

A **transaction** executes a block of commands **in order, without any other client's command in between** (isolation).

| Command | Description |
|---|---|
| `MULTI` | Start queuing commands. |
| `EXEC` | Run all queued commands atomically; returns an array of replies. |
| `DISCARD` | Abort and clear the queue. |
| `WATCH key [key ...]` | Optimistic lock: if any watched key changes before `EXEC`, the transaction is aborted and `EXEC` returns nil. |
| `UNWATCH` | Forget all watched keys. |

```text
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379(TX)> DECRBY balance:alice 100
QUEUED
127.0.0.1:6379(TX)> INCRBY balance:bob 100
QUEUED
127.0.0.1:6379(TX)> EXEC
1) (integer) 400
2) (integer) 600
```

### 20.1 Important behaviors

- **No rollback.** If a command fails at *runtime* (for example `INCR` on a non-numeric string), the other commands still run. Redis does not undo them.
- **Syntax errors** found while queuing (wrong command name, wrong argument count) cause `EXEC` to fail with `EXECABORT`, and nothing runs.
- **Check-and-set with `WATCH`:**

```text
WATCH balance:alice
GET balance:alice            # read current value in the client
MULTI
SET balance:alice <new>      # computed by the client
EXEC                         # returns (nil) if balance:alice changed meanwhile → retry
```

For complex read-modify-write logic, a Lua script/Function (§22) is usually simpler and faster than `WATCH` loops.

---

## 21. Pipelining

**Pipelining** means sending many commands **without waiting for each reply**, then reading all replies at once. It removes network round-trip latency, which is usually the dominant cost.

If a round trip takes $R$ ms and you send $N$ commands, then:

$$
T_{\text{no pipeline}} \approx N \times R
\qquad
T_{\text{pipeline}} \approx R + N \times t_{\text{exec}}
$$

where $t_{\text{exec}}$ is the tiny per-command server time. With $N = 1000$ and $R = 1\ \text{ms}$: about $1000\ \text{ms}$ versus roughly $1\ \text{ms}$ plus execution time.

Notes:

- Pipelined commands are **not atomic** (other clients' commands can interleave). Wrap in `MULTI/EXEC` if you need atomicity.
- The server buffers all replies in memory, so send in batches (for example, 1,000–10,000 commands at a time).
- In `node-redis`, use `client.multi()...exec()` or `Promise.all([...])` on one connection (commands are auto-pipelined); with `redis-cli`, use `--pipe`.

---

## 22. Lua Scripting and Functions

Run **custom logic on the server**, atomically (no other command runs while a script executes). Scripts are written in **Lua**.

### 22.1 `EVAL`

```text
EVAL script numkeys [key [key ...]] [arg [arg ...]]
```

- Inside the script, `KEYS[1]`, `KEYS[2]`… are the key names and `ARGV[1]`… are other arguments.
- Call Redis with `redis.call('CMD', ...)` (raises an error on failure) or `redis.pcall` (returns the error as a value).
- **Always pass key names via `KEYS`**, never hard-code them. Redis Cluster needs it to route the script.

```text
# Atomic "increment only if below limit"
EVAL "local v = tonumber(redis.call('GET', KEYS[1]) or '0')
      if v < tonumber(ARGV[1]) then
        return redis.call('INCR', KEYS[1])
      else
        return -1
      end" 1 counter:api 100
```

| Command | Description |
|---|---|
| `EVAL` / `EVAL_RO` | Run a script (the `_RO` form can only read; usable on replicas). |
| `EVALSHA sha1 numkeys ...` / `EVALSHA_RO` | Run a cached script by its SHA1 digest. |
| `SCRIPT LOAD script` | Cache a script and get its SHA1. |
| `SCRIPT EXISTS sha1 [sha1 ...]` | Check if scripts are cached. |
| `SCRIPT FLUSH` | Clear the script cache. |
| `SCRIPT KILL` | Stop a long-running read-only script. |

### 22.2 Functions *(7.0+)*

Functions are **named, persisted, replicated** libraries (unlike `EVAL` scripts, which live only in the server's cache).

```text
FUNCTION LOAD "#!lua name=mylib
redis.register_function('incr_if_below', function(keys, args)
  local v = tonumber(redis.call('GET', keys[1]) or '0')
  if v < tonumber(args[1]) then return redis.call('INCR', keys[1]) end
  return -1
end)"

FCALL incr_if_below 1 counter:api 100
```

| Command | Description |
|---|---|
| `FUNCTION LOAD [REPLACE] code` | Load a library. |
| `FCALL name numkeys ...` / `FCALL_RO` | Call a function. |
| `FUNCTION LIST [LIBRARYNAME pattern] [WITHCODE]` | List libraries. |
| `FUNCTION DELETE library` | Remove a library. |
| `FUNCTION DUMP` / `RESTORE` | Backup / restore all functions. |
| `FUNCTION STATS`, `FUNCTION FLUSH`, `FUNCTION KILL` | Monitor and control. |

**Rule of thumb:** keep scripts **short and fast**; a long script blocks the entire server.

---

## 23. Expiration and Eviction

### 23.1 How keys expire

Redis expires keys using two cooperating mechanisms:

1. **Passive (lazy) expiration**: when a key is accessed and its TTL has passed, it is deleted and treated as missing.
2. **Active expiration**: a background cycle (run `hz` times per second, default 10) samples random keys that have TTLs, deletes the expired ones, and repeats if more than about 25% of the sample was expired.

On **replicas**, keys do not expire independently; the primary sends an explicit `DEL` when a key expires.

### 23.2 Eviction when memory is full

Set a memory limit and choose what happens when it is reached:

```text
CONFIG SET maxmemory 2gb
CONFIG SET maxmemory-policy allkeys-lru
```

| Policy | Behavior |
|---|---|
| `noeviction` | Writes that need more memory return an `OOM` error; reads continue. (Default for plain Redis.) |
| `allkeys-lru` | Evict the **least recently used** key among **all** keys. Good general cache policy. |
| `allkeys-lfu` | Evict the **least frequently used** key among all keys. |
| `allkeys-random` | Evict random keys. |
| `volatile-lru` | LRU among keys **with a TTL** only. |
| `volatile-lfu` | LFU among keys with a TTL only. |
| `volatile-random` | Random among keys with a TTL. |
| `volatile-ttl` | Evict keys with the **shortest remaining TTL** first. |

- LRU/LFU in Redis are **approximated** by sampling: `maxmemory-samples` (default 5) keys are examined and the best candidate is evicted. Higher values are more accurate and cost more CPU.
- LFU tuning: `lfu-log-factor` (default 10) and `lfu-decay-time` (default 1 minute).
- If you use a `volatile-*` policy but no keys have TTLs, it behaves like `noeviction`.

Cache hit ratio from `INFO stats`:

$$
\text{hit ratio}=\frac{\text{keyspace\_hits}}{\text{keyspace\_hits}+\text{keyspace\_misses}}
$$

For example, 9,500 hits and 500 misses give $\frac{9500}{9500+500}=\frac{9500}{10000}=0.95 = 95\%$.

---

## 24. Persistence: RDB and AOF

Redis keeps data in RAM, so persistence controls how much you can recover after a restart or crash.

### 24.1 Options

| Mode | What it does | Pros | Cons |
|---|---|---|---|
| **None** | Pure cache | Fastest | Everything lost on restart |
| **RDB** (snapshots) | Point-in-time binary snapshot file (`dump.rdb`) | Compact, fast restart, good for backups | Can lose the writes since the last snapshot |
| **AOF** (append-only file) | Logs every write command | Much better durability | Bigger files, slightly slower |
| **RDB + AOF** | Both | Best safety (recommended when data matters) | More disk I/O |

### 24.2 RDB snapshots

How it works: Redis calls `fork()`; the **child process** writes the dataset to disk while the parent keeps serving clients (copy-on-write memory pages).

```text
# redis.conf
save 3600 1 300 100 60 10000   # snapshot if: 1 change in 1 h, or 100 in 5 min, or 10000 in 1 min
dbfilename dump.rdb
dir /data
rdbcompression yes
rdbchecksum yes
stop-writes-on-bgsave-error yes
```

| Command | Description |
|---|---|
| `BGSAVE` | Snapshot in the background (use this). |
| `SAVE` | Snapshot **in the foreground**, blocking all clients (avoid). |
| `LASTSAVE` | Unix time of the last successful save. |
| `SHUTDOWN [SAVE\|NOSAVE]` | Stop the server, optionally forcing/skipping a save. |

### 24.3 AOF

Every write command is appended to a log; on restart Redis replays it.

```text
# redis.conf
appendonly yes
appendfilename "appendonly.aof"
appenddirname "appendonlydir"      # 7.0+: multi-part AOF directory
appendfsync everysec               # always | everysec | no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-use-rdb-preamble yes           # rewritten AOF starts with an RDB-format snapshot
```

| `appendfsync` | Durability | Speed |
|---|---|---|
| `always` | fsync after every write; lose at most the last command | Slowest |
| `everysec` | fsync once per second; lose up to ~1 second (**default, good trade-off**) | Fast |
| `no` | OS decides when to flush (often every ~30 s) | Fastest |

**AOF rewrite** (`BGREWRITEAOF`): the log grows forever, so Redis rewrites it into the shortest sequence of commands that rebuilds the current data. From Redis 7.0 the AOF is **multi-part**: a *base* file (RDB or AOF format), one or more *incremental* files, and a *manifest* file.

If **both** RDB and AOF are enabled, Redis loads the **AOF** at startup because it is more complete.

### 24.4 Related commands

| Command | Description |
|---|---|
| `BGREWRITEAOF` | Start an AOF rewrite. |
| `INFO persistence` | Status of RDB/AOF (`rdb_last_bgsave_status`, `aof_enabled`, `aof_last_write_status`, …). |
| `redis-check-rdb`, `redis-check-aof` | Command-line tools to inspect/repair files. |

---

## 25. Replication

**Replication** copies data from one **primary** (master) to one or more **replicas**. It provides read scaling and a hot copy of the data for failover.

- **Asynchronous by default**: the primary acknowledges writes to clients before replicas confirm, so a failover can lose the latest writes.
- Replicas are **read-only** by default (`replica-read-only yes`).
- Replicas can have their own replicas (chains).

```text
# On the replica (redis.conf or at runtime)
REPLICAOF 10.0.0.5 6379       # start replicating
REPLICAOF NO ONE              # stop replicating, become a primary
```

### 25.1 How synchronization works

```text
Replica connects ──▶ PSYNC <replication-id> <offset>
        │
        ├── Partial resync possible? (id matches AND the offset is still in the
        │      primary's replication backlog)
        │         └─▶ YES: primary sends only the missing commands
        │
        └── NO: full resync
                 1. Primary starts BGSAVE (RDB) – or streams the RDB over the socket
                    when repl-diskless-sync is enabled
                 2. Meanwhile it buffers new writes
                 3. Replica loads the RDB, then receives the buffered writes
                 4. From then on: a continuous command stream
```

Key settings:

| Setting | Meaning |
|---|---|
| `replicaof <host> <port>` | Make this node a replica. |
| `masterauth` / `masteruser` | Credentials to authenticate to the primary. |
| `repl-backlog-size` | Size of the replication backlog (bigger = more disconnects survivable via partial resync). |
| `repl-diskless-sync yes` | Primary streams the RDB straight to replicas. |
| `min-replicas-to-write` / `min-replicas-max-lag` | Primary refuses writes if too few replicas are in sync. |
| `replica-serve-stale-data` | Whether replicas answer while out of sync. |

Commands: `REPLICAOF`, `ROLE`, `INFO replication`, `WAIT`, `WAITAOF`, `FAILOVER` (coordinated manual failover, 6.2+).

---

## 26. Sentinel (High Availability)

**Redis Sentinel** is a separate set of processes that **monitors** a primary and its replicas and performs **automatic failover**.

Sentinel provides:

1. **Monitoring** – checks whether instances are up.
2. **Notification** – can alert via scripts/Pub/Sub.
3. **Automatic failover** – promotes a replica when the primary is down.
4. **Configuration provider** – clients ask Sentinel "who is the current primary?".

```text
                 ┌────────────┐  ┌────────────┐  ┌────────────┐
                 │ Sentinel 1 │  │ Sentinel 2 │  │ Sentinel 3 │   (run ≥ 3, on separate machines)
                 └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
                       └───────────────┼───────────────┘
                            monitor / vote / failover
                                       │
                ┌──────────────────────┼──────────────────────┐
                ▼                      ▼                      ▼
          ┌──────────┐  replicates ┌──────────┐ replicates ┌──────────┐
          │ Primary  │────────────▶│ Replica 1│            │ Replica 2│
          └──────────┘             └──────────┘            └──────────┘
```

**Failure detection.** One Sentinel marking the primary unreachable is **SDOWN** (subjectively down). When at least *quorum* Sentinels agree, it becomes **ODOWN** (objectively down). A failover then needs a **majority** of all Sentinels to authorize it.

```text
# sentinel.conf
sentinel monitor mymaster 10.0.0.5 6379 2      # name, host, port, quorum
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

| Command | Description |
|---|---|
| `SENTINEL GET-MASTER-ADDR-BY-NAME name` | Current primary address (what clients use). |
| `SENTINEL MASTERS` / `REPLICAS name` / `SENTINELS name` | Inspect topology. |
| `SENTINEL FAILOVER name` | Force a failover. |
| `SENTINEL CKQUORUM name` | Check that quorum can be reached. |

Sentinel does **not** shard data. For horizontal scaling use Redis Cluster.

---

## 27. Redis Cluster (Sharding)

**Redis Cluster** splits data across multiple primaries (**shards**) and also gives built-in replication and automatic failover.

### 27.1 Hash slots

The keyspace is divided into **16,384 hash slots**. A key's slot is:

$$
\text{slot}(key) = \text{CRC16}(key) \bmod 16384
$$

- $\text{CRC16}(key)$ turns the key into a 16-bit number (0–65,535).
- $\bmod\ 16384$ maps that number onto one of 16,384 slots.
- Each primary owns a range of slots. With 3 primaries, a typical split is `0–5460`, `5461–10922`, `10923–16383`.

```text
                        ┌────────────────────────────────────────────┐
  key "user:1001" ─────▶│ CRC16("user:1001") mod 16384  =  slot 7432 │
                        └──────────────────────┬─────────────────────┘
                                               ▼
      ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
      │ Primary A   │        │ Primary B   │        │ Primary C   │
      │ slots 0–5460│        │ 5461–10922  │        │ 10923–16383 │
      └──────┬──────┘        └──────┬──────┘        └──────┬──────┘
             │ replica              │ replica              │ replica
      ┌──────▼──────┐        ┌──────▼──────┐        ┌──────▼──────┐
      │ Replica A'  │        │ Replica B'  │        │ Replica C'  │
      └─────────────┘        └─────────────┘        └─────────────┘
      Slot 7432 falls in 5461–10922, so the key is stored on Primary B.
         (all nodes talk over the "cluster bus" on port = client port + 10000)
```

### 27.2 Behavior to know

- **Redirections.** If you ask the wrong node, it replies `-MOVED slot host:port` (permanent: update your slot map) or `-ASK slot host:port` (temporary, during a slot migration). Cluster-aware clients handle this automatically.
- **Multi-key commands** (`MGET`, `SUNION`, transactions, Lua) only work when **all keys are in the same slot**; otherwise you get `CROSSSLOT`.
- **Hash tags**: only the part inside `{...}` is hashed, so you can force related keys into one slot.

```text
user:{1001}:profile      ┐ same slot,
user:{1001}:cart         ┘ so they can be used together in MULTI or Lua
```

- Only **database 0** exists in cluster mode.
- A minimum of **3 primaries** is required. Add at least 1 replica per primary for failover.
- When a primary is unreachable, its replicas hold an election and one is promoted. With `cluster-require-full-coverage yes`, the cluster stops serving if any slot is uncovered.

### 27.3 Setup and commands

```bash
# Six nodes (3 primaries + 3 replicas) already running with cluster-enabled yes
redis-cli --cluster create 10.0.0.1:6379 10.0.0.2:6379 10.0.0.3:6379 \
                           10.0.0.4:6379 10.0.0.5:6379 10.0.0.6:6379 \
                           --cluster-replicas 1

redis-cli -c -h 10.0.0.1 -p 6379      # -c = follow redirections
```

```text
# redis.conf per node
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
```

| Command | Description |
|---|---|
| `CLUSTER INFO` | Cluster state summary. |
| `CLUSTER NODES` | All nodes, roles, slots. |
| `CLUSTER SHARDS` | Shard-oriented topology (7.0+). |
| `CLUSTER SLOTS` | Slot → node map (older form). |
| `CLUSTER KEYSLOT key` | Which slot a key belongs to. |
| `CLUSTER COUNTKEYSINSLOT slot` / `GETKEYSINSLOT slot count` | Keys in a slot. |
| `CLUSTER MEET ip port` | Add a node to the cluster. |
| `CLUSTER ADDSLOTS` / `DELSLOTS` / `ADDSLOTSRANGE` | Assign/unassign slots. |
| `CLUSTER SETSLOT slot IMPORTING\|MIGRATING\|NODE\|STABLE ...` | Slot migration control. |
| `CLUSTER REPLICATE node-id` | Make this node a replica. |
| `CLUSTER FAILOVER [FORCE\|TAKEOVER]` | Manual failover (run on a replica). |
| `CLUSTER FORGET node-id`, `CLUSTER RESET`, `READONLY`, `READWRITE` | Maintenance and read-from-replica mode. |

**Cluster vs Sentinel:** Sentinel = failover for one dataset that fits on one primary. Cluster = shard across many primaries (plus failover).

---

## 28. Security: AUTH, ACL, TLS

### 28.1 Baseline protections

- **Never expose Redis directly to the internet.** Bind to private interfaces: `bind 127.0.0.1 ::1` (or specific private IPs).
- `protected-mode yes` (default): if no password/ACL is configured and no explicit `bind`, Redis only accepts connections from loopback.
- Use a firewall / security group / private network.
- Disable or restrict dangerous commands (`FLUSHALL`, `CONFIG`, `DEBUG`, `KEYS`, `SHUTDOWN`) using ACLs.

### 28.2 Passwords

```text
requirepass "a-long-random-password"     # sets the password of the 'default' user
```

```text
AUTH password                  # authenticate as 'default'
AUTH username password         # authenticate as an ACL user (6.0+)
```

### 28.3 ACLs (Access Control Lists) *(6.0+)*

Create **users** with specific permissions on commands, keys, and Pub/Sub channels.

```text
ACL SETUSER cache_app on >S3cretPass ~cache:* &none +@read +@write +@connection -@dangerous
```

| Rule | Meaning |
|---|---|
| `on` / `off` | Enable / disable the user. |
| `>password` / `<password` | Add / remove a password. |
| `nopass` | No password required. |
| `~pattern` | Key patterns the user may access (`~*` = all). |
| `%R~pattern` / `%W~pattern` | Read-only / write-only access to matching keys. |
| `&pattern` | Pub/Sub channel patterns (`&*` = all, `resetchannels` = none). |
| `+command` / `-command` | Allow / deny a command. |
| `+@category` / `-@category` | Allow / deny a whole category. |
| `+command\|subcommand` | Allow one subcommand only (for example `+client\|id`). |
| `allkeys`, `allchannels`, `allcommands`, `reset` | Shortcuts. |

Command categories include `@read`, `@write`, `@admin`, `@dangerous`, `@fast`, `@slow`, `@keyspace`, `@string`, `@list`, `@set`, `@sortedset`, `@hash`, `@stream`, `@pubsub`, `@transaction`, `@scripting`, `@connection`, `@geo`, `@bitmap`, `@hyperloglog`, and in Redis 8 also categories for JSON, time series, vector, and probabilistic commands (the `@read`/`@write` categories now include these too, so existing users may need explicit rules to keep their access).

| Command | Description |
|---|---|
| `ACL SETUSER name rule ...` | Create or modify a user. |
| `ACL GETUSER name` | Show a user's rules. |
| `ACL LIST` / `ACL USERS` | List users. |
| `ACL DELUSER name` | Delete a user. |
| `ACL WHOAMI` | Current connection's user. |
| `ACL CAT [category]` | List categories or commands in a category. |
| `ACL GENPASS [bits]` | Generate a random password. |
| `ACL LOG [count\|RESET]` | Recent denied commands/auth failures. |
| `ACL SAVE` / `ACL LOAD` | Persist/reload users from the ACL file (`aclfile`). |
| `ACL DRYRUN user command [args]` | Test whether a user could run a command. |

### 28.4 TLS

```text
tls-port 6379
port 0                                   # disable plain TCP
tls-cert-file /etc/redis/redis.crt
tls-key-file  /etc/redis/redis.key
tls-ca-cert-file /etc/redis/ca.crt
tls-auth-clients yes                     # require client certificates (mutual TLS)
tls-replication yes
tls-cluster yes
```

---

## 29. Protocol (RESP) and Client-Side Caching

### 29.1 RESP

Redis clients and servers talk **RESP** (REdis Serialization Protocol): a simple, text-prefixed, binary-safe protocol.

| First byte | Type | Example |
|---|---|---|
| `+` | Simple string | `+OK\r\n` |
| `-` | Error | `-ERR unknown command\r\n` |
| `:` | Integer | `:1000\r\n` |
| `$` | Bulk string (length-prefixed) | `$5\r\nhello\r\n` |
| `*` | Array | `*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n` |
| `_` | Null (RESP3) | `_\r\n` |
| `#` | Boolean (RESP3) | `#t\r\n` |
| `,` | Double (RESP3) | `,3.14\r\n` |
| `%` | Map (RESP3) | key/value pairs |
| `~` | Set (RESP3) | unordered collection |
| `>` | Push (RESP3) | out-of-band messages (Pub/Sub, invalidations) |

Commands are sent as an array of bulk strings. `SET a b` is:

```text
*3\r\n$3\r\nSET\r\n$1\r\na\r\n$1\r\nb\r\n
```

`HELLO 3` switches a connection to **RESP3**, which has richer types and lets one connection receive push messages while still running commands. `HELLO` can also authenticate: `HELLO 3 AUTH user pass`.

### 29.2 Client-side caching (server-assisted)

Clients can keep a **local in-process copy** of hot keys, and Redis **tells them when a key changes** (invalidation), so they avoid network calls without serving stale data.

| Command | Description |
|---|---|
| `CLIENT TRACKING ON\|OFF [REDIRECT id] [PREFIX p ...] [BCAST] [OPTIN] [OPTOUT] [NOLOOP]` | Enable key tracking for this connection. |
| `CLIENT CACHING YES\|NO` | Per-command opt-in/opt-out (with `OPTIN`/`OPTOUT`). |
| `CLIENT GETREDIR` | Show which connection receives invalidations. |
| `CLIENT TRACKINGINFO` | Tracking status. |

Modes: **default** (server remembers keys each client read, memory on server) and **broadcasting** (`BCAST` with prefixes; no per-key memory, more invalidation traffic).

---

## 30. Monitoring and Administration Commands

### 30.1 `INFO`

```text
INFO [section ...]       # sections: server clients memory persistence stats replication cpu
                         #           modules commandstats errorstats cluster keyspace
INFO all | INFO everything | INFO default
```

Key fields to know:

| Field | Section | Meaning |
|---|---|---|
| `redis_version`, `uptime_in_seconds` | server | Version, uptime. |
| `connected_clients`, `blocked_clients` | clients | Connections. |
| `used_memory_human`, `used_memory_peak_human`, `maxmemory_human` | memory | Memory usage. |
| `mem_fragmentation_ratio` | memory | RSS / used memory; much greater than 1 = fragmentation, less than 1 = swapping. |
| `rdb_last_bgsave_status`, `aof_enabled`, `aof_last_write_status` | persistence | Persistence health. |
| `total_commands_processed`, `instantaneous_ops_per_sec` | stats | Throughput. |
| `keyspace_hits`, `keyspace_misses` | stats | For the cache hit ratio. |
| `expired_keys`, `evicted_keys` | stats | Expiry/eviction counts. |
| `role`, `connected_slaves`, `master_repl_offset` | replication | Replication state. |
| `db0:keys=…,expires=…` | keyspace | Keys per database. |

### 30.2 Diagnostics

| Command | Description |
|---|---|
| `PING [msg]` | Health check; replies `PONG`. |
| `ECHO msg` | Echo a string. |
| `TIME` | Server time (unix seconds + microseconds). |
| `DBSIZE` | Keys in the current DB. |
| `SLOWLOG GET [n]` / `LEN` / `RESET` | Log of commands that exceeded `slowlog-log-slower-than` (default 10,000 µs = 10 ms; `slowlog-max-len` default 128). |
| `MONITOR` | Live stream of every command the server receives. **Heavy; for debugging only.** |
| `LATENCY LATEST` / `HISTORY event` / `DOCTOR` / `RESET` | Latency monitoring (enable with `latency-monitor-threshold`). |
| `MEMORY USAGE key` / `STATS` / `DOCTOR` / `PURGE` / `MALLOC-STATS` | Memory analysis. |
| `COMMAND` / `COMMAND COUNT` / `COMMAND INFO name` / `COMMAND DOCS name` / `COMMAND LIST` / `COMMAND GETKEYS ...` | Introspect the command table. |
| `DEBUG ...` | Low-level debugging (disable in production). |

### 30.3 Clients

| Command | Description |
|---|---|
| `CLIENT LIST [TYPE ...]` | All connections and their state. |
| `CLIENT INFO` | Current connection's info. |
| `CLIENT ID` | Current connection ID. |
| `CLIENT SETNAME name` / `GETNAME` | Name a connection (easier debugging). |
| `CLIENT SETINFO LIB-NAME\|LIB-VER value` | Client library metadata. |
| `CLIENT KILL ...` | Disconnect clients (by addr, id, user, type…). |
| `CLIENT PAUSE ms [WRITE\|ALL]` / `UNPAUSE` | Temporarily pause clients (used in failover). |
| `CLIENT NO-EVICT ON\|OFF`, `CLIENT NO-TOUCH ON\|OFF` | Protect connection from client eviction / stop touching key access times. |
| `CLIENT REPLY ON\|OFF\|SKIP` | Control replies for this connection. |
| `CLIENT UNBLOCK id` | Unblock a client stuck in a blocking command. |
| `RESET` | Reset connection state. |
| `SELECT db` | Choose database. |
| `AUTH`, `HELLO` | Authenticate / negotiate protocol. |
| `QUIT` | Close connection. |

### 30.4 Server and config

| Command | Description |
|---|---|
| `CONFIG GET pattern` | Read settings (`CONFIG GET maxmemory*`). |
| `CONFIG SET param value [param value ...]` | Change settings at runtime. |
| `CONFIG REWRITE` | Write the current runtime config back to `redis.conf`. |
| `CONFIG RESETSTAT` | Reset `INFO` counters. |
| `FLUSHDB [ASYNC\|SYNC]` | Delete all keys in the current DB. |
| `FLUSHALL [ASYNC\|SYNC]` | Delete all keys in all DBs. |
| `SHUTDOWN [NOSAVE\|SAVE]` | Stop the server. |
| `MODULE LIST` / `LOAD` / `UNLOAD` | Manage loadable modules. |
| `LOLWUT` | Prints ASCII art and the version (an Easter egg). |

---

## 31. Configuration Cheat Sheet

Settings live in `redis.conf` (pass its path as `redis-server /path/redis.conf`) and most can be changed at runtime with `CONFIG SET`.

| Setting | Default | Purpose |
|---|---|---|
| `port` | `6379` | TCP port. |
| `bind` | `127.0.0.1 -::1` | Network interfaces to listen on. |
| `protected-mode` | `yes` | Restrict access when no auth is configured. |
| `requirepass` | *(none)* | Password for the default user. |
| `databases` | `16` | Number of logical databases. |
| `maxclients` | `10000` | Max simultaneous connections. |
| `timeout` | `0` | Close idle clients after N seconds (0 = never). |
| `tcp-keepalive` | `300` | TCP keepalive interval. |
| `hz` | `10` | Background task frequency (expiry, etc.). |
| `io-threads` | `1` | Extra threads for socket I/O (command execution stays single-threaded). |
| `maxmemory` | `0` (no limit) | Memory cap. |
| `maxmemory-policy` | `noeviction` | What to evict when full. |
| `maxmemory-samples` | `5` | Sampling size for LRU/LFU. |
| `save` | `3600 1 300 100 60 10000` | RDB snapshot rules. |
| `appendonly` | `no` | Enable AOF. |
| `appendfsync` | `everysec` | AOF flush policy. |
| `slowlog-log-slower-than` | `10000` | Slow-command threshold in microseconds. |
| `slowlog-max-len` | `128` | Entries kept in slowlog. |
| `latency-monitor-threshold` | `0` | Latency monitor (ms; 0 = off). |
| `notify-keyspace-events` | `""` | Keyspace notifications. |
| `lazyfree-lazy-eviction`, `lazyfree-lazy-expire`, `lazyfree-lazy-server-del`, `replica-lazy-flush` | varies | Free memory in a background thread. |
| `repl-backlog-size` | `1mb` | Replication backlog. |
| `cluster-enabled` | `no` | Run in cluster mode. |
| `loglevel` | `notice` | `debug`, `verbose`, `notice`, `warning`. |
| `logfile` | `""` | Log destination (empty = stdout). |
| `daemonize` | `no` | Run in the background (not needed with Docker/systemd). |

---

## 32. Internals: Encodings and Memory

Redis picks a **compact encoding** for small values and switches to a larger structure as they grow. Check with `OBJECT ENCODING key`.

| Type | Small encoding | Large encoding | Switch thresholds (defaults) |
|---|---|---|---|
| String | `int` (number), `embstr` (≤ 44 bytes) | `raw` | 44 bytes |
| List | `listpack` | `quicklist` (linked list of listpacks) | `list-max-listpack-size -2` (about 8 KB per node) |
| Hash | `listpack` | `hashtable` | `hash-max-listpack-entries 128`, `hash-max-listpack-value 64` |
| Set | `intset` (all small integers), `listpack` | `hashtable` | `set-max-intset-entries 512`, `set-max-listpack-entries 128` |
| Sorted set | `listpack` | `skiplist` + hash table | `zset-max-listpack-entries 128`, `zset-max-listpack-value 64` |

What the encodings are:

- **listpack**: a single contiguous memory block of entries. Very compact, O(N) to search, fast for small N.
- **quicklist**: a doubly linked list where each node is a listpack. Combines cheap pushes at the ends with low per-element overhead.
- **hashtable**: a standard hash table, O(1) lookups, more memory per entry.
- **skiplist**: a layered linked list that gives O(log N) search/insert, used with a hash table for O(1) member→score lookup.
- **intset**: a sorted array of integers of one width (16/32/64 bit).

Memory tips:

- Many **small hashes** can be more memory-efficient than many separate string keys.
- Use short key names for huge key counts.
- Use `MEMORY USAGE`, `redis-cli --bigkeys`, and `INFO memory` to find waste.
- Memory fragmentation: a `mem_fragmentation_ratio` far above 1 may be improved with `activedefrag yes`.
- **Copy-on-write**: during `BGSAVE` or AOF rewrite, writes make the OS copy pages, so peak memory can be higher; leave headroom (for example, do not use more than about 60–70% of the machine's RAM for `maxmemory` when persistence is on).

---

## 33. Common Patterns

### 33.1 Cache-aside

```text
1. GET cache:product:42            ── hit  → return it
2. ── miss → read from the database
3. SET cache:product:42 <json> EX 300   (store with a TTL)
4. return it
```

Add random jitter to the TTL (`EX 300 + random(0..60)`) to avoid many keys expiring at the same instant (a *cache stampede*). On writes, either delete the cache key (`DEL`) or update it.

### 33.2 Session store

```text
HSET session:abc user_id 42 role admin
EXPIRE session:abc 1800
# On each request, refresh the sliding expiry:
EXPIRE session:abc 1800
```

### 33.3 Fixed-window rate limiter

```text
# Allow 100 requests per user per minute
INCR rate:user:42:202611071205        # key includes the minute bucket
# if the result == 1 → EXPIRE rate:user:42:202611071205 60
# if the result > 100 → reject
```

To make "INCR then EXPIRE" atomic, use a small Lua script (§22). For a **sliding window**, use a sorted set with timestamps as scores: `ZADD`, `ZREMRANGEBYSCORE key 0 (now-window)`, `ZCARD`.

### 33.4 Leaderboard

```text
ZADD game:lb 1500 alice
ZINCRBY game:lb 50 alice
ZRANGE game:lb 0 9 REV WITHSCORES                       # top 10
ZREVRANK game:lb alice                                  # alice's position (0 = first)
```

### 33.5 Distributed lock (single Redis instance)

```text
# Acquire: unique token, only if free, auto-expires
SET lock:invoice:77 <random-token> NX PX 30000

# Release: delete only if you still own it (must be atomic → Lua)
EVAL "if redis.call('GET', KEYS[1]) == ARGV[1]
      then return redis.call('DEL', KEYS[1])
      else return 0 end" 1 lock:invoice:77 <random-token>
```

The token check prevents deleting someone else's lock after yours expired. For stronger guarantees across multiple independent Redis nodes there is the *Redlock* algorithm, which has well-known debate around its safety assumptions; use fencing tokens if correctness is critical.

### 33.6 Reliable job queue

- Simple: `LPUSH jobs` / `BRPOP jobs 0`.
- Safer: `BLMOVE jobs jobs:processing RIGHT LEFT 0`, then `LREM jobs:processing 1 <job>` when done.
- Best for scale and replay: **Streams + consumer groups** with `XACK` and `XAUTOCLAIM`.

### 33.7 Unique counting

- Exact and small: `SADD` + `SCARD`.
- Huge scale, about 1% error: `PFADD` + `PFCOUNT`.
- Per-user daily flags: bitmaps (`SETBIT` + `BITCOUNT`).

### 33.8 Activity feed / timeline

```text
LPUSH feed:user:1 "post:991"
LTRIM feed:user:1 0 999            # keep latest 1000
LRANGE feed:user:1 0 19            # first page
```

For time-based or scored feeds use a sorted set with timestamps.

### 33.9 Deduplication / "already processed?"

```text
SET processed:event:12345 1 NX EX 86400     # returns OK the first time only
# or use a Bloom filter for very large volumes: BF.ADD / BF.EXISTS
```

### 33.10 Autocomplete

Add every prefix → sorted set with score 0 and lex range: `ZRANGEBYLEX`-style queries via `ZRANGE key "[ap" "[ap\xff" BYLEX`. Or use `FT.SUGADD`/`FT.SUGGET`.

---

## 34. Best Practices and Pitfalls

**Do**

- Use **`SCAN`**-family commands for iteration, never `KEYS` in production.
- Set a **TTL** on cache keys, and configure `maxmemory` + an eviction policy.
- Use **`UNLINK`** instead of `DEL` for big values.
- Use **pipelining** or multi-key commands (`MGET`, `MSET`) to cut round trips.
- Reuse connections (a **connection pool**, or one multiplexed connection) instead of connecting per request.
- Use **namespaced key names** (`app:entity:id`).
- Run Redis on a private network, with ACL users, and TLS where traffic crosses networks.
- Monitor `used_memory`, `evicted_keys`, `keyspace_misses`, slowlog, latency, replication lag.
- Test your **backup and restore**; keep RDB files off the machine.

**Avoid**

- **Big keys** (a set or list with millions of members, strings of many MB): they cause latency spikes on read, delete, and replication. Split them.
- **Hot keys** that receive a disproportionate share of traffic (in Cluster all traffic hits one shard). Consider replicating reads or sharding the key.
- `SMEMBERS`, `HGETALL`, `LRANGE 0 -1` on large collections.
- `FLUSHALL`/`FLUSHDB`/`DEBUG`/`CONFIG` exposed to application users.
- Long-running Lua scripts and `MONITOR` in production.
- Treating Redis as the only copy of important data without persistence and replication.
- Using multiple databases (`SELECT`) as a multi-tenant strategy (not supported in Cluster).
- Assuming Pub/Sub or keyspace notifications are reliable.

**Common errors**

| Error | Cause |
|---|---|
| `WRONGTYPE Operation against a key holding the wrong kind of value` | Command used on a key of a different type. |
| `ERR value is not an integer or out of range` | `INCR`-family on a non-numeric string. |
| `OOM command not allowed when used memory > 'maxmemory'` | Memory full with `noeviction` (or no evictable keys). |
| `NOAUTH Authentication required` | Missing `AUTH`. |
| `NOPERM ...` | ACL denies the command, key, or channel. |
| `READONLY You can't write against a read only replica` | Writing to a replica. |
| `MISCONF Redis is configured to save RDB snapshots, but it's currently unable to persist to disk` | `BGSAVE` failing (disk full/permissions) with `stop-writes-on-bgsave-error yes`. |
| `CROSSSLOT Keys in request don't hash to the same slot` | Multi-key operation across slots in Cluster. |
| `MOVED …` / `ASK …` | Cluster redirection; use a cluster-aware client. |
| `BUSY Redis is busy running a script` | A long script is blocking the server. |
| `LOADING Redis is loading the dataset in memory` | Server is starting and reading its persistence files. |

---

## 35. Big-O Cheat Sheet

$N$ = number of elements in the collection, $M$ = number of elements returned or touched, $K$ = number of keys.

| Command | Complexity |
|---|---|
| `GET`, `SET`, `INCR`, `EXISTS`, `TTL`, `EXPIRE` | $O(1)$ |
| `DEL` (one key) | $O(1)$ for strings; $O(N)$ for a collection of $N$ elements |
| `UNLINK` | $O(1)$ on the main thread (the memory is freed in the background) |
| `KEYS pattern` | $O(N)$ over **all keys** (blocks) |
| `SCAN` (per call) | $O(1)$ per call, $O(N)$ over the full iteration |
| `MGET` / `MSET` ($K$ keys) | $O(K)$ |
| `LPUSH`/`RPUSH`/`LPOP`/`RPOP` | $O(1)$ per element |
| `LINDEX`, `LSET`, `LINSERT`, `LREM` | $O(N)$ |
| `LRANGE start stop` | $O(S + M)$ (S = offset to start) |
| `HSET`/`HGET`/`HDEL`/`HINCRBY` | $O(1)$ per field |
| `HGETALL`, `HKEYS`, `HVALS` | $O(N)$ |
| `SADD`/`SREM`/`SISMEMBER`/`SCARD` | $O(1)$ per member |
| `SMEMBERS` | $O(N)$ |
| `SINTER` | $O(N \cdot K)$ worst case ($N$ = smallest set) |
| `SUNION`/`SDIFF` | $O(N)$ total elements |
| `ZADD`/`ZREM`/`ZINCRBY`/`ZRANK` | $O(\log N)$ |
| `ZSCORE` | $O(1)$ |
| `ZRANGE` | $O(\log N + M)$ |
| `ZUNIONSTORE`/`ZINTERSTORE` | $O(N \cdot K) + O(M \log M)$ |
| `XADD` | $O(1)$ (plus trimming cost) |
| `XRANGE`/`XREAD` | $O(\log N + M)$ |
| `GEOADD` | $O(\log N)$ per item |
| `GEOSEARCH` | $O(N + \log M)$ ($N$ = elements in the area) |
| `PFADD`/`PFCOUNT` (one key) | $O(1)$ |
| `SETBIT`/`GETBIT` | $O(1)$ |
| `BITCOUNT` | $O(N)$ over the byte range |
| `PUBLISH` | $O(N + M)$ ($N$ = channel subscribers, $M$ = matching patterns) |
| `SORT` | $O(N + M \log M)$ |

---

## 36. Hands-On Mini Lab

Paste these into `redis-cli` to practice each concept. Use a throwaway Redis (Docker) since the lab ends with `FLUSHDB`.

```text
# --- Strings and expiry ---
SET lab:greeting "hello" EX 120
GET lab:greeting
TTL lab:greeting
INCR lab:counter
INCRBY lab:counter 9
APPEND lab:greeting " world"
GETRANGE lab:greeting 0 4

# --- Lists ---
RPUSH lab:queue "job1" "job2" "job3"
LRANGE lab:queue 0 -1
LPOP lab:queue
LLEN lab:queue

# --- Hashes ---
HSET lab:user:1 name "Asha" email "asha@example.com" visits 0
HINCRBY lab:user:1 visits 1
HGETALL lab:user:1

# --- Sets ---
SADD lab:tags:a redis cache db
SADD lab:tags:b redis streams
SINTER lab:tags:a lab:tags:b
SUNION lab:tags:a lab:tags:b

# --- Sorted set ---
ZADD lab:lb 100 alice 250 bob 175 carol
ZRANGE lab:lb 0 -1 REV WITHSCORES
ZRANK lab:lb carol

# --- Stream + consumer group ---
XADD lab:stream * event signup user 1
XADD lab:stream * event login user 1
XGROUP CREATE lab:stream workers 0
XREADGROUP GROUP workers c1 COUNT 10 STREAMS lab:stream >
XPENDING lab:stream workers
# (copy an ID from the read output)
# XACK lab:stream workers <id>

# --- Geo ---
GEOADD lab:geo 77.5946 12.9716 bengaluru 78.4867 17.3850 hyderabad
GEODIST lab:geo bengaluru hyderabad KM

# --- HyperLogLog and bitmap ---
PFADD lab:hll a b c a
PFCOUNT lab:hll
SETBIT lab:bits 7 1
BITCOUNT lab:bits

# --- Transaction ---
MULTI
SET lab:a 1
INCR lab:a
EXEC

# --- JSON (Redis 8) ---
JSON.SET lab:doc $ '{"name":"Asha","skills":["node"]}'
JSON.ARRAPPEND lab:doc $.skills '"redis"'
JSON.GET lab:doc $

# --- Inspect ---
TYPE lab:user:1
OBJECT ENCODING lab:user:1
SCAN 0 MATCH lab:* COUNT 100
INFO memory

# --- Clean up ---
FLUSHDB
```

---

## 37. Glossary

| Term | Meaning |
|---|---|
| **AOF** | Append-Only File; a log of every write used for durability. |
| **Atomic** | Executes completely or not at all, with no interleaving from other clients. |
| **Cache-aside** | App checks the cache first, loads from the DB on a miss, then fills the cache. |
| **Cluster bus** | Node-to-node gossip channel (client port + 10000) used by Redis Cluster. |
| **Consumer group** | A set of consumers that share the entries of a stream. |
| **Copy-on-write (COW)** | OS technique that lets a forked child share memory with the parent until pages are modified. |
| **Eviction** | Removing keys to stay under `maxmemory`. |
| **Hash slot** | One of 16,384 buckets that partitions the key space in Cluster. |
| **Hash tag** | `{...}` part of a key used to choose the slot, forcing related keys together. |
| **HNSW** | Hierarchical Navigable Small World; a graph index for approximate nearest-neighbor search. |
| **Keyspace** | The set of all keys in a database. |
| **Listpack** | Compact contiguous encoding for small collections. |
| **LFU / LRU** | Least Frequently / Least Recently Used eviction strategies. |
| **ODOWN / SDOWN** | Sentinel states: objectively down (quorum agrees) / subjectively down (one Sentinel thinks so). |
| **PEL** | Pending Entries List; stream messages delivered but not yet acknowledged. |
| **Pipelining** | Sending multiple commands without waiting for individual replies. |
| **Primary / Replica** | The writable node and its read-only copies (older terms: master / slave). |
| **PSYNC** | Replication handshake supporting partial resynchronization. |
| **Quorum** | Number of Sentinels that must agree a primary is down. |
| **RDB** | Redis Database file; a binary point-in-time snapshot. |
| **RESP** | REdis Serialization Protocol. |
| **Shard** | One primary (plus its replicas) owning part of the keyspace in Cluster. |
| **Skip list** | Probabilistic layered linked list used for sorted sets. |
| **TTL** | Time To Live; remaining lifetime of a key before it expires. |
| **WATCH** | Optimistic locking for transactions. |

---

### Where to go next

- Official docs and command reference: <https://redis.io/docs/latest/>
- Per-command help inside the CLI: `HELP <command>` and `COMMAND DOCS <command>`
- Redis University: <https://university.redis.io/>
- Tool for exploring data visually: Redis Insight
