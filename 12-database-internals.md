# 12 - Database Internals

Doc 11 showed **what** you can ask a database. This document explains **how** it answers: how rows are laid out on disk, how a page cache hides disk latency, how **indexes** turn $O(n)$ scans into $O(\log n)$ lookups, and how the **query planner** picks a strategy that you can inspect with `EXPLAIN`.

Depends on: doc 00 (trees, hashing, Big-O, binary search), doc 01 (memory hierarchy, disk vs RAM), doc 11 (SQL and the sample shop schema).

> **How the examples were checked.** SQL results, query plans, page headers and index-page statistics in this document are **real PostgreSQL 18 output** from a generated table of 200,000 orders (defined in 12.1.3). The toy programs (slotted page, buffer pool, B+tree, hash index, executor) were compiled or run and their output is shown unchanged. Planner estimates are based on a random sample of the table, so exact estimated row counts differ slightly from run to run; the *shape* of each plan does not. Other databases use different names for the same ideas; section 12.3.4 maps them.

---

# 12.1 Storage: Pages, Records and the Buffer Pool

## 12.1.1 Why Layout Matters: Disk Is Slow, and It Works in Blocks

| Medium | Typical access time | Note |
| --- | --- | --- |
| CPU cache | ~1 ns | |
| RAM | ~100 ns | |
| NVMe / SSD (random 4 KB read) | ~100 µs | about $1000\times$ slower than RAM |
| Spinning disk (random read) | ~5–10 ms | seek time dominates |

(Approximate orders of magnitude; see doc 01.) Two facts shape everything a database does:

1. **Storage devices transfer fixed-size blocks, not single bytes.** Reading one 50-byte row costs the same as reading the whole block that holds it.
2. **Sequential access is cheaper than random access** (hugely so on spinning disks, noticeably so on SSDs and in the OS read-ahead cache).

So a database organizes data into **pages** and tries to (a) touch as few pages as possible and (b) keep recently used pages in memory.

## 12.1.2 Pages (Blocks)

A **page** (also called a **block**) is the fixed-size unit in which a database reads, writes and caches data. Everything stored (table rows, index nodes) lives inside pages.

| System | Default page size |
| --- | --- |
| PostgreSQL | 8 KB |
| MySQL InnoDB | 16 KB |
| SQL Server | 8 KB |
| Oracle | 8 KB |
| SQLite | 4 KB |

The page size is fixed when the database is created. Larger pages favor scans and wide rows; smaller pages favor random access and waste less memory per cached row.

Consequence: **the cost of a query is measured mostly in pages touched**, not rows.

## 12.1.3 The Experiment Table

All PostgreSQL output below comes from this data set: 200,000 orders spread evenly over 10,000 customers, with a skewed `status` column (90% PAID).

```sql
CREATE EXTENSION pageinspect;

CREATE TABLE customers_big (
    id   INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders_big (
    id          INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    status      TEXT    NOT NULL,
    amount      INTEGER NOT NULL,
    created_at  DATE    NOT NULL
);

INSERT INTO customers_big
SELECT g, 'customer-' || g FROM generate_series(1, 10000) AS g;

-- 200,000 deterministic rows: 20 orders for each of 10,000 customers
INSERT INTO orders_big
SELECT g,
       (g * 7919) % 10000 + 1,
       CASE WHEN g % 100 < 90 THEN 'PAID'
            WHEN g % 100 < 98 THEN 'PENDING'
            ELSE 'CANCELLED' END,
       (g * 37) % 5000,
       DATE '2025-01-01' + (g % 365)
FROM generate_series(1, 200000) AS g;

ANALYZE;
```

PostgreSQL reports how its first table (the **heap**) is stored:

```sql
SELECT current_setting('block_size')                    AS page_bytes,
       relpages                                         AS pages,
       reltuples::bigint                                AS rows,
       ROUND(reltuples / relpages)                      AS rows_per_page,
       pg_size_pretty(pg_relation_size('orders_big'))   AS table_size
FROM pg_class
WHERE relname = 'orders_big';
```

Result:

```text
 page_bytes | pages | rows   | rows_per_page | table_size
------------+-------+--------+---------------+------------
 8192       |  1283 | 200000 |           156 | 10 MB
(1 row)
```

The table occupies 1283 pages of 8 KB (about 10 MB) with about 156 rows per page. Reading all of it means reading all 1283 pages.

## 12.1.4 Records and the Slotted Page

Variable-length rows (text columns) must be packed into fixed-size pages, and rows must be able to grow, shrink, be deleted and be located quickly. The standard layout is the **slotted page**:

```text
 one page (8 KB in PostgreSQL)
 ┌──────────┬────────┬────────┬────────┬─────────── free ──────────┬────────┬────────┬────────┐
 │  header  │ slot 0 │ slot 1 │ slot 2 │ →                       ← │ rec 2  │ rec 1  │ rec 0  │
 └──────────┴────────┴────────┴────────┴───────────────────────────┴────────┴────────┴────────┘
   lower ─────────────────────► grows up          grows down ◄───────────────── upper
```

- The **slot array** (also called item pointers or line pointers) grows from the front. Each slot stores the **offset and length** of one record.
- Record bytes grow from the **back**. Free space is the gap in the middle: $\text{free} = \text{upper} - \text{lower}$.
- A record's address is **(page number, slot number)**. Indexes store this address. Because other code refers to the **slot number**, a record can be moved *inside* the page (for example during compaction) without invalidating any index entry: only its slot's offset changes.
- Deleting a record just marks its slot dead; space is reclaimed later by compaction or vacuuming.

PostgreSQL exposes this address as the hidden column **`ctid`** = `(page, slot)`:

```sql
SELECT ctid, id, customer_id, status FROM orders_big ORDER BY id LIMIT 5;
```

Result:

```text
 ctid  | id | customer_id | status
-------+----+-------------+--------
 (0,1) |  1 |        7920 | PAID
 (0,2) |  2 |        5839 | PAID
 (0,3) |  3 |        3758 | PAID
 (0,4) |  4 |        1677 | PAID
 (0,5) |  5 |        9596 | PAID
(5 rows)
```

The header of page 0 and its first slots (offsets count down from 8192 because records are filled from the back; every row here occupies 48 bytes):

```sql
SELECT lower, upper, special, pagesize
FROM page_header(get_raw_page('orders_big', 0));
```

Result:

```text
 lower | upper | special | pagesize
-------+-------+---------+----------
   648 |   688 |    8192 |     8192
(1 row)
```

```sql
SELECT lp AS slot, lp_off AS offset_in_page, lp_len AS bytes, t_ctid
FROM heap_page_items(get_raw_page('orders_big', 0))
ORDER BY lp
LIMIT 4;
```

Result:

```text
 slot | offset_in_page | bytes | t_ctid
------+----------------+-------+--------
    1 |           8144 |    48 | (0,1)
    2 |           8096 |    48 | (0,2)
    3 |           8048 |    48 | (0,3)
    4 |           8000 |    48 | (0,4)
(4 rows)
```

Check: the header is 24 bytes and each slot is 4 bytes, so `lower` $= 24 + 4\cdot156 = 648$, which matches. `upper` is 688, so only $688-648=40$ bytes remain: not enough for another 48-byte row plus its 4-byte slot, so the page is full at 156 rows.

### A toy slotted page

This implements the structure above in a 128-byte page, including delete and compaction.

**Python:**

```python
import struct

class SlottedPage:
    """A toy 128-byte page.
    Layout:  [header: lower, upper][slot 0][slot 1] ... free space ... [record 1][record 0]
    The slot array grows UP from the front; record bytes grow DOWN from the back.
    A slot is (offset, length). offset == 0 marks a deleted record.
    """
    HEADER = struct.Struct("<HH")      # lower, upper
    SLOT = struct.Struct("<HH")        # offset, length

    def __init__(self, size=128):
        self.size = size
        self.buf = bytearray(size)
        self._set_header(lower=self.HEADER.size, upper=size)

    def _header(self):
        return self.HEADER.unpack_from(self.buf, 0)

    def _set_header(self, lower, upper):
        self.HEADER.pack_into(self.buf, 0, lower, upper)

    def free_space(self):
        lower, upper = self._header()
        return upper - lower

    def insert(self, record: bytes) -> int:
        lower, upper = self._header()
        need = len(record) + self.SLOT.size          # record bytes + one new slot
        if upper - lower < need:
            raise MemoryError("page full")
        upper -= len(record)
        self.buf[upper:upper + len(record)] = record
        slot_no = (lower - self.HEADER.size) // self.SLOT.size
        self.SLOT.pack_into(self.buf, lower, upper, len(record))
        self._set_header(lower + self.SLOT.size, upper)
        return slot_no                                # (page, slot_no) is the record's address

    def get(self, slot_no: int):
        offset, length = self.SLOT.unpack_from(self.buf, self.HEADER.size + slot_no * self.SLOT.size)
        return None if offset == 0 else bytes(self.buf[offset:offset + length])

    def delete(self, slot_no: int):
        # Only the slot is marked dead; other slot numbers (and so all addresses) stay valid.
        self.SLOT.pack_into(self.buf, self.HEADER.size + slot_no * self.SLOT.size, 0, 0)

    def compact(self):
        """Squeeze out the holes left by deletions; slot numbers do not change."""
        lower, _ = self._header()
        n = (lower - self.HEADER.size) // self.SLOT.size
        live = [(i, self.get(i)) for i in range(n)]
        upper = self.size
        for i, rec in live:
            if rec is None:
                continue
            upper -= len(rec)
            self.buf[upper:upper + len(rec)] = rec
            self.SLOT.pack_into(self.buf, self.HEADER.size + i * self.SLOT.size, upper, len(rec))
        self._set_header(lower, upper)


page = SlottedPage()
print("empty page, free bytes :", page.free_space())
a = page.insert(b"Asha|Bengaluru")      # 14 bytes
b = page.insert(b"Ravi|Chennai")        # 12 bytes
c = page.insert(b"Meera|Bengaluru")     # 15 bytes
print("after 3 inserts, free  :", page.free_space(), "(each record also costs a 4-byte slot)")
print("slot", b, "->", page.get(b))

page.delete(b)
print("after delete, slot", b, "->", page.get(b), "| free bytes still", page.free_space())
page.compact()
print("after compact, free    :", page.free_space(), "| slot", c, "still ->", page.get(c))

try:
    while True:
        page.insert(b"x" * 20)
except MemoryError as e:
    print("insert failed:", e, "| free bytes:", page.free_space())
```

Output:

```text
empty page, free bytes : 124
after 3 inserts, free  : 71 (each record also costs a 4-byte slot)
slot 1 -> b'Ravi|Chennai'
after delete, slot 1 -> None | free bytes still 71
after compact, free    : 83 | slot 2 still -> b'Meera|Bengaluru'
insert failed: page full | free bytes: 11
```

**C++** (the same idea with the page header and slots as real structs inside a raw byte array, as a storage engine writes it):

```cpp
#include <cstdint>
#include <cstring>
#include <iostream>
#include <optional>
#include <stdexcept>
#include <string>

// A toy 128-byte slotted page. Slots grow up from the front, record bytes grow down from the back.
class SlottedPage {
    static constexpr std::uint16_t kSize = 128;
    struct Header { std::uint16_t lower, upper; };
    struct Slot   { std::uint16_t offset, length; };     // offset == 0 means deleted

    alignas(4) std::uint8_t buf_[kSize]{};

    Header&       header()       { return *reinterpret_cast<Header*>(buf_); }
    const Header& header() const { return *reinterpret_cast<const Header*>(buf_); }
    Slot*         slots()        { return reinterpret_cast<Slot*>(buf_ + sizeof(Header)); }
    const Slot*   slots()  const { return reinterpret_cast<const Slot*>(buf_ + sizeof(Header)); }

public:
    SlottedPage() { header() = {sizeof(Header), kSize}; }

    std::size_t freeSpace() const { return header().upper - header().lower; }

    int insert(const std::string& rec) {
        const std::size_t need = rec.size() + sizeof(Slot);
        if (freeSpace() < need) throw std::length_error("page full");
        Header& h = header();
        h.upper = static_cast<std::uint16_t>(h.upper - rec.size());
        std::memcpy(buf_ + h.upper, rec.data(), rec.size());
        const int slotNo = (h.lower - sizeof(Header)) / sizeof(Slot);
        slots()[slotNo] = {h.upper, static_cast<std::uint16_t>(rec.size())};
        h.lower = static_cast<std::uint16_t>(h.lower + sizeof(Slot));
        return slotNo;                                    // (page, slotNo) is the record's address
    }

    std::optional<std::string> get(int slotNo) const {
        const Slot s = slots()[slotNo];
        if (s.offset == 0) return std::nullopt;
        return std::string(reinterpret_cast<const char*>(buf_ + s.offset), s.length);
    }

    void remove(int slotNo) { slots()[slotNo] = {0, 0}; }
};

int main() {
    SlottedPage page;
    std::cout << "empty page, free bytes : " << page.freeSpace() << "\n";
    int a = page.insert("Asha|Bengaluru");
    int b = page.insert("Ravi|Chennai");
    std::cout << "after 2 inserts, free  : " << page.freeSpace() << "\n";
    std::cout << "slot " << b << " -> " << *page.get(b) << "\n";
    page.remove(b);
    std::cout << "after delete, slot " << b << " -> " << (page.get(b) ? "present" : "deleted") << "\n";
    std::cout << "slot " << a << " still -> " << *page.get(a) << "\n";
}
```

Output:

```text
empty page, free bytes : 124
after 2 inserts, free  : 90
slot 1 -> Ravi|Chennai
after delete, slot 1 -> deleted
slot 0 still -> Asha|Bengaluru
```

**C**: a page header is just a struct and its `sizeof` is the on-disk layout. This file also contains the one operation every B-tree node performs, a binary search for the first key $\ge$ target (used in 12.2):

```c
#include <stdint.h>
#include <stdio.h>

/* A page header and an index node are plain structs: the layout IS the on-disk format. */
typedef struct {
    uint16_t lower;     /* end of the slot array   */
    uint16_t upper;     /* start of record data    */
    uint16_t special;   /* start of index-specific area (unused for heap pages) */
    uint16_t flags;
} PageHeader;

/* The core step inside every B-tree node: binary search for the first key >= target. */
static int lower_bound(const int *keys, int n, int target) {
    int lo = 0, hi = n;                      /* search in [lo, hi) */
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;        /* never (lo + hi) / 2: that can overflow */
        if (keys[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

int main(void) {
    printf("sizeof(PageHeader) = %zu bytes\n", sizeof(PageHeader));

    int node_keys[] = {10, 20, 30, 40, 50, 60, 70};      /* one node: 7 sorted keys */
    printf("lower_bound(35) = index %d\n", lower_bound(node_keys, 7, 35));   /* 3 -> key 40 */
    printf("lower_bound(70) = index %d\n", lower_bound(node_keys, 7, 70));   /* 6 */
    printf("lower_bound(99) = index %d (past the end)\n", lower_bound(node_keys, 7, 99));
    return 0;
}
```

Output:

```text
sizeof(PageHeader) = 8 bytes
lower_bound(35) = index 3
lower_bound(70) = index 6
lower_bound(99) = index 7 (past the end)
```

### Rows that do not fit, and rows that change

- **Large values** (long text, JSON, bytes) that would not fit in a page are stored **out of line**: PostgreSQL's mechanism is called **TOAST** (values over roughly 2 KB are compressed and/or moved to a side table); InnoDB keeps a prefix in the row and puts the rest in overflow pages. This is one reason to avoid `SELECT *` on tables with big columns.
- **Updates under MVCC.** PostgreSQL never overwrites a row in place: an `UPDATE` writes a **new row version** and marks the old one dead, so concurrent readers can still see the old version (doc 14). The new version gets a new address:

```sql
SELECT ctid, id, amount FROM orders_big WHERE id = 1;
UPDATE orders_big SET amount = amount + 1 WHERE id = 1;
SELECT ctid, id, amount FROM orders_big WHERE id = 1;
```

Result:

```text
 ctid  | id | amount
-------+----+--------
 (0,1) |  1 |     37
(1 row)

 ctid     | id | amount
----------+----+--------
 (1282,9) |  1 |     38
(1 row)
```

The row moved from `(0,1)` to `(1282,9)`. Dead versions are removed later by **vacuum**. Indexes must be given an entry for the new address, which is part of why updates are more expensive than they look. (PostgreSQL has an optimization, *HOT updates*, that skips this when no indexed column changed and the new version fits in the same page; here the page was full, so the row moved to another page.) InnoDB instead updates in place and keeps old versions in a separate **undo log**.

## 12.1.5 Heap Files and Table Organization

How the pages of a table relate to each other is the **file organization**:

| Organization | Rows stored | Used by |
| --- | --- | --- |
| **Heap** | In no particular order, wherever there is space | PostgreSQL tables; SQL Server tables without a clustered index |
| **Clustered (index-organized)** | Physically sorted by a key, **inside the leaves of a B+tree** | MySQL InnoDB (always, by primary key); SQL Server clustered index; SQLite `WITHOUT ROWID` tables; Oracle index-organized tables |

12.2.5 covers what this means for secondary indexes.

## 12.1.6 Row Store vs Column Store (brief)

Everything above is a **row store**: all the columns of a row sit together, which is ideal for transactional work ("fetch or change this order"). A **column store** keeps each column's values together, which is ideal for analytics that read few columns across billions of rows and compress well. This document describes row stores; column stores come up again under data warehousing in later documents.

## 12.1.7 The Buffer Pool

Disk pages are read into a region of RAM called the **buffer pool** (PostgreSQL: *shared buffers*; InnoDB: *buffer pool*). All access goes through it:

```text
 query needs page P
      │
      ▼
 is P in the buffer pool? ──yes──► use it (a HIT: ~100 ns)
      │ no (a MISS)
      ▼
 pick a victim frame (evict a page; if it is DIRTY, write it to disk first)
      │
      ▼
 read P from disk into the frame (~100 µs on SSD) ──► use it
```

- A page changed in memory but not yet written back is **dirty**. Writes normally go to the buffer pool and to the **write-ahead log** first; dirty pages are flushed to the data files later in the background (the log is what makes this safe, doc 13 durability and doc 49).
- **Replacement policy:** when the pool is full, a victim is chosen. **LRU** (least recently used) is the classic policy; PostgreSQL uses a cheaper approximation called **clock sweep**, and MySQL uses an LRU split into a "young" and an "old" region. A **pinned** page (currently in use) can never be evicted.
- **Scan resistance:** a single large sequential scan would sweep every hot page out of an LRU cache. Databases protect against this: PostgreSQL reads big sequential scans through a small ring buffer instead of the main pool.
- The operating system also caches file pages ("double caching"), so PostgreSQL's pool is usually sized to a fraction of RAM and relies on the OS cache for the rest.

### Why the hit ratio matters

With hit ratio $h$, memory time $t_m$ and disk time $t_d$, the average page access time is

$$T = h\,t_m + (1-h)\,t_d$$

With $t_m = 100$ ns, $t_d = 100\,000$ ns (SSD) and $h = 0.99$:

$$T = 0.99\cdot 100 + 0.01\cdot 100\,000 = 1099 \text{ ns}$$

A **99%** hit ratio is still about $11\times$ slower than all-RAM, because the 1% of misses dominates the total. This is why "keep the working set in memory" is the first rule of database performance.

### A toy buffer pool

**Python** (LRU with an `OrderedDict`; shows hits, eviction, scan flooding and write-back of dirty pages):

```python
from collections import OrderedDict

class BufferPool:
    """Fixed number of in-memory frames over a 'disk' (dict page_id -> data). LRU replacement."""
    def __init__(self, disk, capacity):
        self.disk, self.capacity = disk, capacity
        self.frames = OrderedDict()            # page_id -> [data, dirty]; order = least -> most recently used
        self.hits = self.misses = self.disk_reads = self.disk_writes = 0

    def get(self, page_id):
        if page_id in self.frames:             # HIT: no disk access
            self.hits += 1
            self.frames.move_to_end(page_id)
            return self.frames[page_id][0]
        self.misses += 1                       # MISS: must read the page from disk
        if len(self.frames) >= self.capacity:
            victim, (data, dirty) = self.frames.popitem(last=False)     # evict least recently used
            if dirty:                          # a dirty page must be written back before its frame is reused
                self.disk[victim] = data
                self.disk_writes += 1
        self.disk_reads += 1
        self.frames[page_id] = [self.disk[page_id], False]
        return self.frames[page_id][0]

    def update(self, page_id, new_data):
        self.get(page_id)
        self.frames[page_id][0] = new_data
        self.frames[page_id][1] = True         # dirty: changed in memory, not yet on disk

    def hit_ratio(self):
        total = self.hits + self.misses
        return self.hits / total if total else 0.0


disk = {i: f"page-{i}" for i in range(100)}

# 1) A hot set that fits in the pool: after the first pass everything hits.
pool = BufferPool(disk, capacity=10)
for _ in range(50):
    for p in range(8):
        pool.get(p)
print(f"hot set of 8 pages, pool of 10 : hit ratio {pool.hit_ratio():.3f}, disk reads {pool.disk_reads}")

# 2) A big sequential scan pushes the hot pages out ("cache flooding").
for p in range(100):
    pool.get(p)
before = pool.disk_reads
for p in range(8):
    pool.get(p)
print(f"after scanning all 100 pages   : re-reading the hot 8 cost {pool.disk_reads - before} disk reads")

# 3) Dirty pages are written back only when evicted.
pool = BufferPool(disk, capacity=2)
pool.update(0, "page-0 (modified)")
print("disk still has old page 0      :", disk[0], "| writes so far:", pool.disk_writes)
pool.get(1); pool.get(2)                       # evicts page 0
print("after eviction                 :", disk[0], "| writes so far:", pool.disk_writes)
```

Output:

```text
hot set of 8 pages, pool of 10 : hit ratio 0.980, disk reads 8
after scanning all 100 pages   : re-reading the hot 8 cost 8 disk reads
disk still has old page 0      : page-0 | writes so far: 0
after eviction                 : page-0 (modified) | writes so far: 1
```

The hot set (8 pages) fits in a pool of 10 frames, so only the first touch of each page misses: $392$ hits out of $400$ accesses, a hit ratio of $0.98$. After one scan over 100 pages every hot page was evicted, so all 8 had to be read again. Page 0 was written to disk only when evicted, not when modified.

**C++** (a doubly linked list gives $O(1)$ "move to front"; a hash map gives $O(1)$ lookup of a page's list node):

```cpp
#include <iostream>
#include <list>
#include <string>
#include <unordered_map>
#include <vector>

// LRU buffer pool: a list keeps recency order (front = most recent), a map finds a frame in O(1).
class BufferPool {
    struct Frame { int pageId; std::string data; bool dirty; };
    std::size_t capacity_;
    std::vector<std::string>& disk_;
    std::list<Frame> lru_;
    std::unordered_map<int, std::list<Frame>::iterator> index_;
public:
    long hits = 0, misses = 0, writes = 0;

    BufferPool(std::vector<std::string>& disk, std::size_t capacity) : capacity_(capacity), disk_(disk) {}

    std::string& get(int pageId) {
        auto it = index_.find(pageId);
        if (it != index_.end()) {                       // hit
            ++hits;
            lru_.splice(lru_.begin(), lru_, it->second);   // move to front in O(1)
            return lru_.front().data;
        }
        ++misses;                                       // miss: load from "disk"
        if (lru_.size() >= capacity_) {
            Frame& victim = lru_.back();
            if (victim.dirty) { disk_[victim.pageId] = victim.data; ++writes; }
            index_.erase(victim.pageId);
            lru_.pop_back();
        }
        lru_.push_front({pageId, disk_[pageId], false});
        index_[pageId] = lru_.begin();
        return lru_.front().data;
    }

    void markDirty(int pageId) { get(pageId); lru_.front().dirty = true; }
};

int main() {
    std::vector<std::string> disk;
    for (int i = 0; i < 100; ++i) disk.push_back("page-" + std::to_string(i));

    BufferPool pool(disk, 10);
    for (int round = 0; round < 50; ++round)
        for (int p = 0; p < 8; ++p) pool.get(p);
    std::cout << "hits=" << pool.hits << " misses=" << pool.misses
              << " ratio=" << static_cast<double>(pool.hits) / (pool.hits + pool.misses) << "\n";

    BufferPool small(disk, 2);
    small.get(0) = "page-0 (modified)";
    small.markDirty(0);
    small.get(1); small.get(2);                        // evicts page 0 -> written back
    std::cout << "disk[0] = " << disk[0] << ", writes = " << small.writes << "\n";
}
```

Output:

```text
hits=392 misses=8 ratio=0.98
disk[0] = page-0 (modified), writes = 1
```

**C#** (illustrative; the same structure with `LinkedList` and `Dictionary`):

```csharp
public sealed class LruCache<TKey, TValue> where TKey : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<TKey, LinkedListNode<(TKey Key, TValue Value)>> _map = new();
    private readonly LinkedList<(TKey Key, TValue Value)> _order = new();   // first = most recently used

    public LruCache(int capacity) => _capacity = capacity;

    public bool TryGet(TKey key, out TValue value)
    {
        if (_map.TryGetValue(key, out var node))
        {
            _order.Remove(node);
            _order.AddFirst(node);                 // O(1) move to front
            value = node.Value.Value;
            return true;
        }
        value = default!;
        return false;
    }

    public void Put(TKey key, TValue value)
    {
        if (_map.TryGetValue(key, out var existing))
        {
            _order.Remove(existing);
            _map.Remove(key);
        }
        else if (_map.Count >= _capacity)
        {
            var last = _order.Last!;               // least recently used
            _order.RemoveLast();
            _map.Remove(last.Value.Key);
        }
        _map[key] = _order.AddFirst((key, value));
    }
}
```

The same LRU structure is what application-level caches use (doc 29).

---

# 12.2 Indexes

## 12.2.1 What an Index Is and Why It Exists

Without an index, finding rows that match a condition means reading **every page**: a **full table scan**, $O(n)$.

```sql
EXPLAIN SELECT * FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Seq Scan on orders_big  (cost=0.00..3783.00 rows=20 width=21)
  Filter: (customer_id = 4242)
```

With `EXPLAIN ANALYZE` the same query shows what that cost:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT * FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Seq Scan on orders_big (actual rows=20.00 loops=1)
  Filter: (customer_id = 4242)
  Rows Removed by Filter: 199980
```

The scan read 200,000 rows to return 20: **199,980 rows were read and thrown away**.

An **index** is a separate, sorted data structure that maps column values to row addresses (`ctid`), so the database can jump to the right rows. It is the "index at the back of a book": sorted terms, each pointing to pages.

```sql
CREATE INDEX idx_orders_customer ON orders_big (customer_id);
ANALYZE orders_big;
```

```sql
EXPLAIN SELECT * FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=4.45..77.21 rows=20 width=21)
  Recheck Cond: (customer_id = 4242)
  ->  Bitmap Index Scan on idx_orders_customer  (cost=0.00..4.45 rows=20 width=0)
        Index Cond: (customer_id = 4242)
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT * FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Bitmap Heap Scan on orders_big (actual rows=20.00 loops=1)
  Recheck Cond: (customer_id = 4242)
  Heap Blocks: exact=20
  ->  Bitmap Index Scan on idx_orders_customer (actual rows=20.00 loops=1)
        Index Cond: (customer_id = 4242)
        Index Searches: 1
```

The database now touched only a few index pages and 20 table pages. (It chose a **bitmap** plan: it collects all matching addresses from the index, sorts them into page order, then reads each table page once. This is explained in 12.3.3.) Looking up by primary key uses the automatically created unique index, and a single row needs just one table page:

```sql
EXPLAIN SELECT * FROM orders_big WHERE id = 123456;
```

Plan:

```text
Index Scan using orders_big_pkey on orders_big  (cost=0.42..8.44 rows=1 width=21)
  Index Cond: (id = 123456)
```

The price: an index takes disk space, must be updated on every write (12.2.10), and the planner decides whether to use it (12.3).

## 12.2.2 Why Not a Sorted Array or a Binary Search Tree?

| Structure | Lookup | Insert | Problem for a database |
| --- | --- | --- | --- |
| Sorted array (file) | $O(\log n)$ | $O(n)$ (shift everything) | Inserts are far too costly; each binary-search step is a separate page read |
| Binary search tree | $O(\log_2 n)$ | $O(\log_2 n)$ | Very tall: 1 billion keys need about 30 levels, each potentially a disk read. Nodes are tiny, but a disk read returns a whole page |
| **B-tree / B+tree** | $O(\log_f n)$ with fanout $f$ in the hundreds | $O(\log_f n)$ | Each node **is a page** holding hundreds of keys, so the tree is only 3–4 levels deep |

The design principle: **make one node as big as one page, so one disk read narrows the search by a factor of hundreds instead of 2.**

## 12.2.3 B-tree and B+tree

A **B-tree** of fanout $f$ is a balanced, sorted tree in which every node (page) holds many keys and many child pointers. All leaves are at the **same depth**, so every lookup costs the same number of page reads.

A **B+tree** is the variant that almost every database actually uses (even when its documentation says "B-tree"):

| | B-tree | B+tree |
| --- | --- | --- |
| Where the data/row pointers live | In every node (internal and leaf) | **Only in the leaves** |
| Internal nodes hold | Keys + data + child pointers | **Only separator keys + child pointers** (so more keys fit per page: higher fanout, shorter tree) |
| Leaves linked together | No | **Yes** (a linked list of leaf pages in key order) |
| Range scan (`BETWEEN`, `ORDER BY`) | Needs a tree traversal back and forth | Find the first leaf, then **follow the leaf links** |
| Cost of any lookup | Varies (a key may be found early) | Always root-to-leaf, **uniform** |

```text
                      ┌───────────────────────┐
   root (internal)    │   20                  │          separators only
                      └─────┬───────────┬─────┘
                  ┌─────────┘           └──────────┐
              ┌───┴────────┐                  ┌────┴───┐
   internal   │  6    10   │                  │   30   │
              └─┬────┬───┬─┘                  └──┬───┬─┘
        ┌───────┘    │   └────────┐        ┌─────┘   └─────┐
   ┌────┴───┐  ┌─────┴─────┐ ┌────┴──────┐ ┌──┴─────┐ ┌────┴───┐
   │ 3  5   │→ │ 6  7  8   │→│10 12 17   │→│ 20 25  │→│ 30 40  │   leaves hold the keys
   └────────┘  └───────────┘ └───────────┘ └────────┘ └────────┘   (+ row addresses), linked →
```

### Search

Start at the root; in each node binary-search the keys to choose which child covers the target; repeat until a leaf; binary-search the leaf. At each node the child $i$ holds keys $\ge k_{i-1}$ and $< k_i$.

### Height

If a page holds up to $f$ child pointers (the **fanout**), a tree of height $h$ (number of levels, counting root and leaves) can address about $f^{h}$ keys, so

$$h = \lceil \log_f N \rceil$$

How large is $f$ for a real index? PostgreSQL's integer primary key index stores about 16 bytes per entry (8-byte header + key, plus a 4-byte item pointer); with 8 KB pages filled to 90% (the default `fillfactor`), $f \approx 8192\cdot0.9/20 \approx 368$. The real index below confirms it: 368 entries on a leaf page.

| Rows $N$ | $\log_{367} N$ | Levels $h$ |
| --- | --- | --- |
| 200,000 | 2.07 | 3 |
| $10^6$ | 2.34 | 3 |
| $10^9$ | 3.51 | 4 |
| $10^{12}$ | 4.68 | 5 |

**A lookup among a billion rows reads about 4 pages.** The root and the next level are always cached in the buffer pool, so in practice only the last one or two reads touch disk. That is the entire reason indexes work.

Inspecting the real primary key index of our 200,000-row table (`pageinspect` is a PostgreSQL extension for looking inside pages):

```sql
SELECT level AS tree_height_above_leaves, fastroot AS root_page FROM bt_metap('orders_big_pkey');
```

Result:

```text
 tree_height_above_leaves | root_page
--------------------------+-----------
                        2 |       412
(1 row)
```

"Level 2" means the root is two levels above the leaves: **3 levels in total**, as the formula predicted. The root page:

```sql
SELECT type, live_items, free_size
FROM bt_page_stats('orders_big_pkey', (SELECT root FROM bt_metap('orders_big_pkey')));
```

Result:

```text
 type | live_items | free_size
------+------------+-----------
 r    |          2 |      8116
(1 row)
```

The root has only **2 children**. Each of those is an internal page with hundreds of children, which point to about 545 leaf pages ($200\,000/367$). A leaf page:

```sql
SELECT type, live_items, avg_item_size, free_size
FROM bt_page_stats('orders_big_pkey', 1);
```

Result:

```text
 type | live_items | avg_item_size | free_size
------+------------+---------------+-----------
 l    |        368 |            16 |       788
(1 row)
```

(One of the entries on a non-rightmost leaf is the **high key**: an upper bound for the page, used by search.) The first entries of a leaf show what an index stores: **a key and the table address (`ctid`) of its row**:

```sql
SELECT itemoffset, ctid, data FROM bt_page_items('orders_big_pkey', 1) LIMIT 4;
```

Result:

```text
 itemoffset | ctid     | data
------------+----------+-------------------------
          1 | (2,1)    | 6f 01 00 00 00 00 00 00
          2 | (0,1)    | 01 00 00 00 00 00 00 00
          3 | (1282,9) | 01 00 00 00 00 00 00 00
          4 | (0,2)    | 02 00 00 00 00 00 00 00
(4 rows)
```

Entry 1 is the high key (`0x16f` = 367, the first key of the *next* leaf; the hex bytes are little-endian integers). Entries 2 and 3 **both have key 1**: one points to the original row version at `(0,1)` and one to the new version at `(1282,9)` that the `UPDATE` in 12.1.4 created. A PostgreSQL index entry for an old row version stays until vacuum is able to remove it, which it can only do once no running transaction can still see that version. Entry 4 is key 2, pointing at `(0,2)`. The root's entries are separator keys with page numbers of children:

```sql
SELECT itemoffset, ctid AS child_page, data FROM bt_page_items('orders_big_pkey', (SELECT root FROM bt_metap('orders_big_pkey')));
```

Result:

```text
 itemoffset | child_page | data
------------+------------+-------------------------
          1 | (3,0)      |
          2 | (411,1)    | 77 97 01 00 00 00 00 00
(2 rows)
```

(The first item has no key: it means "everything smaller than the next separator".)

Index sizes (the primary key index on 200,000 integers, and the single-column index on `customer_id`):

```sql
SELECT pg_size_pretty(pg_relation_size('orders_big'))             AS table_size,
       pg_size_pretty(pg_relation_size('orders_big_pkey'))        AS pk_index_size,
       pg_size_pretty(pg_relation_size('idx_orders_customer'))    AS customer_index_size;
```

Result:

```text
 table_size | pk_index_size | customer_index_size
------------+---------------+---------------------
 10 MB      | 4408 kB       | 1528 kB
(1 row)
```

### Inserting and splitting

An insert finds the target leaf and adds the key in sorted position. If the leaf is full it **splits** into two half-full leaves, and the middle key is pushed up into the parent as a new separator. If the parent is full it splits too, and so on. If the **root** splits, a new root is created: **the tree only ever grows at the top**, which is why all leaves stay at the same depth.

```text
 leaf [10 12 17]  full (max 3 keys); insert 15  → [10 12 15 17] is too big
 split:   [10 12]   [15 17]          copy-up the separator 15
 parent:  ... | 15 | ...            (in a B+tree the separator is COPIED up and also stays in the leaf)
```

Consequences:

- Random inserts leave pages about 50–70% full on average, so an index is typically larger than the minimum possible.
- **Sequential keys** (auto-increment ids, time-ordered UUIDs) always insert at the right-most leaf: no scattered splits, good cache behavior. **Random keys** (UUID v4) insert all over the tree, touching and splitting random pages: more I/O and bigger indexes (this is the practical reason for the UUID advice in doc 11).
- Deletes may leave pages sparse; vacuuming or `REINDEX` reclaims the space.

### A working B+tree

This implementation has insertion with leaf and internal splits, point search, and a range scan along the leaf chain. It is checked against a plain sorted list on 5000 random keys.

```python
from bisect import bisect_left, bisect_right
import random

class Leaf:
    def __init__(self):
        self.keys, self.vals, self.next = [], [], None      # vals[i] = record address (e.g. a row id)

class Inner:
    def __init__(self):
        self.keys, self.children = [], []                   # children[i] holds keys in [keys[i-1], keys[i])

class BPlusTree:
    def __init__(self, max_keys=3):
        self.max_keys = max_keys          # a node splits when it would hold more than max_keys keys
        self.root = Leaf()

    # ---------- search: walk down one path, then binary-search the leaf ----------
    def _find_leaf(self, key):
        node = self.root
        while isinstance(node, Inner):
            node = node.children[bisect_right(node.keys, key)]
        return node

    def search(self, key):
        leaf = self._find_leaf(key)
        i = bisect_left(leaf.keys, key)
        return leaf.vals[i] if i < len(leaf.keys) and leaf.keys[i] == key else None

    def range(self, lo, hi):
        """All (key, value) with lo <= key <= hi: find the first leaf, then follow the leaf chain."""
        leaf, out = self._find_leaf(lo), []
        while leaf:
            for k, v in zip(leaf.keys, leaf.vals):
                if k > hi:
                    return out
                if k >= lo:
                    out.append((k, v))
            leaf = leaf.next
        return out

    # ---------- insert: insert in a leaf; a full node splits and pushes a separator upward ----------
    def insert(self, key, val):
        split = self._insert(self.root, key, val)
        if split:                                            # the root itself split: the tree grows one level
            sep, right = split
            new_root = Inner()
            new_root.keys, new_root.children = [sep], [self.root, right]
            self.root = new_root

    def _insert(self, node, key, val):
        if isinstance(node, Leaf):
            i = bisect_left(node.keys, key)
            if i < len(node.keys) and node.keys[i] == key:
                node.vals[i] = val                           # key already present: overwrite
                return None
            node.keys.insert(i, key); node.vals.insert(i, val)
            if len(node.keys) <= self.max_keys:
                return None
            mid = len(node.keys) // 2                        # split the leaf in two halves
            right = Leaf()
            right.keys, right.vals = node.keys[mid:], node.vals[mid:]
            node.keys, node.vals = node.keys[:mid], node.vals[:mid]
            right.next, node.next = node.next, right
            return right.keys[0], right                      # B+ tree: separator is COPIED up (it stays in the leaf)
        i = bisect_right(node.keys, key)
        split = self._insert(node.children[i], key, val)
        if not split:
            return None
        sep, right_child = split
        node.keys.insert(i, sep); node.children.insert(i + 1, right_child)
        if len(node.keys) <= self.max_keys:
            return None
        mid = len(node.keys) // 2
        up = node.keys[mid]                                  # inner split: middle key MOVES up (it leaves this level)
        right = Inner()
        right.keys, right.children = node.keys[mid + 1:], node.children[mid + 1:]
        node.keys, node.children = node.keys[:mid], node.children[:mid + 1]
        return up, right

    # ---------- inspection ----------
    def height(self):
        h, node = 1, self.root
        while isinstance(node, Inner):
            node, h = node.children[0], h + 1
        return h

    def levels(self):
        out, level = [], [self.root]
        while level:
            out.append("  ".join(str(n.keys) for n in level))
            level = [c for n in level if isinstance(n, Inner) for c in n.children]
        return out


tree = BPlusTree(max_keys=3)
for k in [10, 20, 5, 6, 12, 30, 7, 17, 3, 25, 40, 8]:
    tree.insert(k, f"row{k}")

print("height:", tree.height())
for depth, line in enumerate(tree.levels()):
    print(f"level {depth}:", line)
print("search(17)       ->", tree.search(17))
print("search(18)       ->", tree.search(18))
print("range(6..20)     ->", [k for k, _ in tree.range(6, 20)])

# Randomised check against a plain dict + sorted list
random.seed(1)
keys = random.sample(range(100000), 5000)
big = BPlusTree(max_keys=8)
for k in keys:
    big.insert(k, k * 2)
assert all(big.search(k) == k * 2 for k in keys)
assert big.search(-1) is None
expected = sorted(k for k in keys if 20000 <= k <= 30000)
assert [k for k, _ in big.range(20000, 30000)] == expected
print("5000 random keys, max_keys=8: height", big.height(), "- all lookups and the range scan verified")
```

Output:

```text
height: 3
level 0: [20]
level 1: [6, 10]  [30]
level 2: [3, 5]  [6, 7, 8]  [10, 12, 17]  [20, 25]  [30, 40]
search(17)       -> row17
search(18)       -> None
range(6..20)     -> [6, 7, 8, 10, 12, 17, 20]
5000 random keys, max_keys=8: height 5 - all lookups and the range scan verified
```

The small tree matches the diagram above: the leaves are linked, `range(6..20)` finds the first leaf for key 6 and walks right, and the root `[20]` separates keys $<20$ from keys $\ge 20$.

### What a B+tree can answer

| Query | Uses the index? |
| --- | --- |
| `col = 5` | Yes |
| `col < 5`, `col BETWEEN 5 AND 9`, `col >= 5` | Yes (range along the leaves) |
| `ORDER BY col`, `MIN(col)`, `MAX(col)` | Yes (already sorted; first or last leaf entry) |
| `col LIKE 'abc%'` | Yes (a prefix is a range) |
| `col LIKE '%abc'` | **No** (not a range) |
| `f(col) = 5`, e.g. `lower(col) = 'a'` | **No**, unless there is an index on `f(col)` (12.2.9) |

## 12.2.4 Hash Index

A **hash index** applies a hash function to the key and uses the result to pick a bucket (doc 00). Equality lookup is **expected $O(1)$**: one bucket, then a short chain.

```js
// A hash index: key -> list of row ids, using separate chaining with automatic growth.
class HashIndex {
  constructor(buckets = 4) {
    this.buckets = Array.from({ length: buckets }, () => []);
    this.size = 0;
  }
  static hash(key) {                       // FNV-1a over the key's characters (32-bit)
    let h = 0x811c9dc5;
    for (const ch of String(key)) {
      h ^= ch.charCodeAt(0);
      h = Math.imul(h, 0x01000193) >>> 0;
    }
    return h;
  }
  insert(key, rowId) {
    if (this.size / this.buckets.length > 0.75) this.#grow();    // keep chains short: load factor <= 0.75
    const bucket = this.buckets[HashIndex.hash(key) % this.buckets.length];
    const entry = bucket.find((e) => e.key === key);
    if (entry) entry.rows.push(rowId);
    else bucket.push({ key, rows: [rowId] });
    this.size++;
  }
  lookup(key) {                            // expected O(1): one bucket, then a short scan of the chain
    const bucket = this.buckets[HashIndex.hash(key) % this.buckets.length];
    return bucket.find((e) => e.key === key)?.rows ?? [];
  }
  #grow() {
    const old = this.buckets.flat();
    this.buckets = Array.from({ length: this.buckets.length * 2 }, () => []);
    for (const e of old) this.buckets[HashIndex.hash(e.key) % this.buckets.length].push(e);
  }
}

const idx = new HashIndex();
const rows = [
  [1, "asha@example.com"], [2, "ravi@example.com"], [3, "meera@example.com"],
  [4, "kabir@example.com"], [5, "asha@example.com"],
];
for (const [rowId, email] of rows) idx.insert(email, rowId);

console.log("lookup asha :", idx.lookup("asha@example.com"));     // equality: fast
console.log("lookup nobody:", idx.lookup("nobody@example.com"));
console.log("buckets now :", idx.buckets.length);

// There is no order inside a hash index, so "emails between a... and m..." cannot use it:
// the only option is to look at every entry.
const inRange = idx.buckets.flat().filter((e) => e.key >= "a" && e.key < "m").map((e) => e.key).sort();
console.log("range query needs a full pass over all entries:", inRange);
```

Output:

```text
lookup asha : [ 1, 5 ]
lookup nobody: []
buckets now : 8
range query needs a full pass over all entries: [ 'asha@example.com', 'kabir@example.com' ]
```

| | B+tree | Hash |
| --- | --- | --- |
| `=` | $O(\log_f n)$ | $O(1)$ expected |
| Range (`<`, `BETWEEN`), `ORDER BY`, prefix `LIKE` | **Yes** | **No** (hash destroys order) |
| Multi-column prefix use | Yes | No (needs all columns) |
| Support | Default everywhere | PostgreSQL (`USING hash`), MySQL MEMORY engine; InnoDB builds an automatic internal "adaptive hash index" you do not control |

Because the B+tree is only a few levels deep and does everything the hash index does, it is the default. Explicit hash indexes are a niche choice.

## 12.2.5 Clustered and Non-clustered Indexes

**Non-clustered (secondary) index:** a separate structure whose leaves point to rows stored elsewhere.

**Clustered index:** the table's rows themselves are stored **in the leaves of the B+tree, sorted by the key**. There can be only one, since rows can only be physically sorted one way.

```text
 PostgreSQL (heap + secondary indexes)       InnoDB / SQL Server clustered index
 index leaf ──► (page, slot) ──► heap row     secondary index leaf ──► primary key value
                                                                          │ second lookup
                                              clustered index (PK) leaf ──► the full row
```

| | Heap + secondary indexes (PostgreSQL) | Clustered (InnoDB, SQL Server) |
| --- | --- | --- |
| Rows stored | Heap, in insertion order | In the B+tree, sorted by primary key |
| Index entry points to | Physical address (`ctid`) | The **primary key value** |
| Primary key lookup | Index → heap (2 steps) | Tree gives the row directly (1 step) |
| Secondary index lookup | Index → heap | Secondary index → primary key → clustered tree (**two tree walks**) |
| Range scan on the PK | Row fetches scatter over the heap | Rows are **physically adjacent**: very fast |
| Effect of a wide or random PK | Only the PK index suffers | **Every secondary index** stores the PK, so a fat key (e.g. a long string or random UUID) bloats all of them |
| Row moves | Index entries must change if the row moves (MVCC updates create new addresses) | Row stays in its leaf |

Notes by system:

- **MySQL InnoDB:** the table *is* the clustered index on the primary key. With no primary key it uses the first `NOT NULL UNIQUE` index, else a hidden 6-byte row id. Hence "keep the primary key small and sequential".
- **SQL Server:** a table may have one clustered index (by default the primary key); without one it is a heap.
- **PostgreSQL:** every index is non-clustered. `CLUSTER table USING index` re-sorts the heap **once**; later inserts are not kept in order.
- **SQLite:** each table is a B-tree keyed by the hidden `rowid`; `WITHOUT ROWID` tables are clustered on the declared primary key.

## 12.2.6 Composite (Multi-column) Indexes

An index on `(a, b, c)` sorts entries by `a`, then by `b` within equal `a`, then by `c`, like a phone book sorted by last name then first name.

```text
 index on (customer_id, created_at)
   (1,  2025-01-03) → row     (1,  2025-02-20) → row     (2,  2025-01-01) → row  ...
   └── all of customer 1 are adjacent, and within them sorted by date
```

**Leftmost-prefix rule.** The index helps a query only when the predicate constrains a **leading prefix** of the columns: `a`, `a,b`, or `a,b,c`, but not `b` alone or `c` alone. Equality on the leading columns narrows the search to one contiguous slice of the index; a range condition on a column stops the narrowing for the columns after it.

```sql
CREATE INDEX idx_orders_cust_date ON orders_big (customer_id, created_at);
ANALYZE orders_big;
```

Both columns used (equality, then a range on the second):

```sql
EXPLAIN SELECT id FROM orders_big
WHERE customer_id = 4242 AND created_at >= DATE '2025-06-01';
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=4.54..49.24 rows=12 width=4)
  Recheck Cond: ((customer_id = 4242) AND (created_at >= '2025-06-01'::date))
  ->  Bitmap Index Scan on idx_orders_cust_date  (cost=0.00..4.54 rows=12 width=0)
        Index Cond: ((customer_id = 4242) AND (created_at >= '2025-06-01'::date))
```

`ORDER BY created_at DESC LIMIT 3` for one customer: because entries for that customer are already sorted by date, the database reads **just the last three index entries**, scanning the index backward, with **no sort step**:

```sql
EXPLAIN SELECT id, created_at FROM orders_big
WHERE customer_id = 4242
ORDER BY created_at DESC
LIMIT 3;
```

Plan:

```text
Limit  (cost=0.42..13.07 rows=3 width=8)
  ->  Index Scan Backward using idx_orders_cust_date on orders_big  (cost=0.42..84.76 rows=20 width=8)
        Index Cond: (customer_id = 4242)
```

A query on only the leading column also works. Here the single-column index was dropped first, so the composite index is used:

```sql
DROP INDEX idx_orders_customer;
```

```sql
EXPLAIN SELECT * FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=4.58..77.33 rows=20 width=21)
  Recheck Cond: (customer_id = 4242)
  ->  Bitmap Index Scan on idx_orders_cust_date  (cost=0.00..4.57 rows=20 width=0)
        Index Cond: (customer_id = 4242)
```

A query on only the **second** column cannot use it, because matching entries are scattered all through the index:

```sql
EXPLAIN SELECT * FROM orders_big WHERE created_at = DATE '2025-06-01';
```

Plan:

```text
Seq Scan on orders_big  (cost=0.00..3783.00 rows=545 width=21)
  Filter: (created_at = '2025-06-01'::date)
```

(PostgreSQL 18 added *skip scan*, which can still use such an index when the leading column has very few distinct values. With 10,000 distinct customers it is not worthwhile, so the planner falls back to a sequential scan.)

**Choosing the column order** (a good starting rule):

1. Columns compared with **equality** first.
2. Then the column used in a **range** condition or in `ORDER BY`.
3. Among equality columns, put those that appear in **most queries** first, so one index serves several queries.

An index on `(a, b)` makes a separate index on `(a)` redundant. An index on `(b, a)` is a **different** index.

## 12.2.7 Covering Indexes and Index-Only Scans

Normally an index lookup finds addresses, then fetches each row from the table (a **heap fetch**: one random page read). If an index **contains every column the query needs**, the table is never touched: that is a **covering index**, answered by an **index-only scan**.

Currently, with a plain index on `customer_id`, a query that also wants `amount` must visit the table:

```sql
EXPLAIN SELECT customer_id, amount FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=4.45..77.21 rows=20 width=8)
  Recheck Cond: (customer_id = 4242)
  ->  Bitmap Index Scan on idx_orders_customer  (cost=0.00..4.45 rows=20 width=0)
        Index Cond: (customer_id = 4242)
```

An index can carry extra, non-searchable **payload columns** with `INCLUDE` (PostgreSQL 11+, SQL Server). They are stored in the leaf entries but not used for ordering:

```sql
CREATE INDEX idx_orders_cust_cover ON orders_big (customer_id) INCLUDE (amount);
DROP INDEX idx_orders_customer;
```

```sql
VACUUM ANALYZE orders_big;
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT customer_id, amount FROM orders_big WHERE customer_id = 4242;
```

Plan:

```text
Index Only Scan using idx_orders_cust_cover on orders_big (actual rows=20.00 loops=1)
  Index Cond: (customer_id = 4242)
  Heap Fetches: 0
  Index Searches: 1
```

`Index Only Scan` with `Heap Fetches: 0`: no table page was read at all. (PostgreSQL must also check that each row is visible to the current transaction; it keeps a *visibility map* of pages whose rows are all visible, maintained by `VACUUM`. That is why the plan shows `Heap Fetches`, and why index-only scans only pay off on tables that are vacuumed regularly.)

Trade-offs: a covering index is bigger and slower to maintain, so create one only for hot queries. In MySQL there is no `INCLUDE`; instead you add the columns to the key, and every secondary index automatically contains the primary key. Using `SELECT *` defeats covering indexes.

## 12.2.8 Selectivity and Cardinality

Two related ideas decide whether an index is worth using.

**Predicate selectivity** is the fraction of rows a condition keeps:

$$\text{selectivity}(p) = \frac{|\sigma_p(R)|}{|R|}$$

A small value is *highly selective* (few rows); a value near 1 selects almost everything.

**Cardinality** of a column is its number of distinct values, $n_d$. Assuming values are evenly spread, an equality condition on that column is expected to return

$$\text{rows} \approx \frac{N}{n_d}$$

```sql
SELECT COUNT(*)                                AS total_rows,
       COUNT(DISTINCT customer_id)                 AS distinct_customers,
       ROUND(COUNT(DISTINCT customer_id)::numeric / COUNT(*), 4) AS customer_distinct_ratio,
       COUNT(DISTINCT status)                      AS distinct_statuses
FROM orders_big;
```

Result:

```text
 total_rows | distinct_customers | customer_distinct_ratio | distinct_statuses
------------+--------------------+-------------------------+-------------------
     200000 |              10000 |                  0.0500 |                 3
(1 row)
```

$N = 200\,000$ and $n_d = 10\,000$ distinct customers give $200\,000/10\,000 = 20$ rows per customer: the planner's estimate of `rows=20` in the plans above. The distinct ratio $n_d/N$ is $0.05$ for `customer_id` and almost $0$ for `status`, which has 3 values.

Values are rarely uniform, so the database also keeps **statistics**: a list of the most common values with their frequencies, plus a histogram, collected by `ANALYZE` (autovacuum runs it periodically):

```sql
SELECT status, COUNT(*) AS n, ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct
FROM orders_big GROUP BY status ORDER BY n DESC;
```

Result:

```text
 status    | n      | pct
-----------+--------+------
 PAID      | 180000 | 90.0
 PENDING   |  16000 |  8.0
 CANCELLED |   4000 |  2.0
(3 rows)
```

```sql
SELECT attname, n_distinct, most_common_vals::text AS most_common_vals, most_common_freqs::text AS freqs
FROM pg_stats
WHERE tablename = 'orders_big' AND attname IN ('status', 'customer_id');
```

Result:

```text
 attname     | n_distinct | most_common_vals         | freqs
-------------+------------+--------------------------+---------------------------------
 customer_id |       9993 | {722,9123}               | {0.00033333333,0.00033333333}
 status      |          3 | {PAID,PENDING,CANCELLED} | {0.90216666,0.0784,0.019433333}
(2 rows)
```

(The statistics come from a random sample, so `n_distinct` is a close estimate, not exactly 10,000.)

### When does an index help?

An index scan costs a few page reads to find entries, then **one random page read per matching row** (in the worst case); a full scan reads all $P$ pages sequentially. With $N$ rows, $P$ pages, selectivity $s$, and a random-to-sequential cost ratio $r$ (PostgreSQL's default `random_page_cost` is 4 versus `seq_page_cost` 1):

$$s\,N\,r < P \quad\Longleftrightarrow\quad s < \frac{P}{N\,r} = \frac{1}{(N/P)\,r}$$

For our table, $N/P = 156$ and $r = 4$, so a plain index scan loses once it fetches more than about $1/(156\cdot4) \approx 0.16\%$ of the rows. Bitmap scans (which read each page at most once, in order) push the break-even higher, to a few percent. The experiment confirms the pattern. First an index on `status`:

```sql
CREATE INDEX idx_orders_status ON orders_big (status);
ANALYZE orders_big;
```

`status = 'PAID'` matches 90% of rows, so the planner **ignores the index**:

```sql
EXPLAIN SELECT * FROM orders_big WHERE status = 'PAID';
```

Plan:

```text
Seq Scan on orders_big  (cost=0.00..3783.00 rows=179673 width=21)
  Filter: (status = 'PAID'::text)
```

`status = 'CANCELLED'` matches 2%, so a bitmap index plan wins:

```sql
EXPLAIN SELECT * FROM orders_big WHERE status = 'CANCELLED';
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=48.38..1383.13 rows=4140 width=21)
  Recheck Cond: (status = 'CANCELLED'::text)
  ->  Bitmap Index Scan on idx_orders_status  (cost=0.00..47.34 rows=4140 width=0)
        Index Cond: (status = 'CANCELLED'::text)
```

A narrow range on the primary key uses the index; a range covering 75% of the table does not:

```sql
EXPLAIN SELECT * FROM orders_big WHERE id BETWEEN 1000 AND 1010;
```

Plan:

```text
Index Scan using orders_big_pkey on orders_big  (cost=0.42..8.66 rows=12 width=21)
  Index Cond: ((id >= 1000) AND (id <= 1010))
```

```sql
EXPLAIN SELECT * FROM orders_big WHERE id BETWEEN 1 AND 150000;
```

Plan:

```text
Seq Scan on orders_big  (cost=0.00..4283.00 rows=150236 width=21)
  Filter: ((id >= 1) AND (id <= 150000))
```

Rules that follow:

- Index columns that are **highly selective** in the queries you run (ids, emails, foreign keys, timestamps used in narrow ranges).
- An index on a low-cardinality column such as a boolean or a status flag is usually **useless on its own**: it helps only when you search for the **rare** value, for which a **partial index** is better (12.2.9).
- Selectivity is about **the query**, not just the column: `status = 'CANCELLED'` is selective, `status = 'PAID'` is not.

## 12.2.9 Other Useful Index Types

**Partial index** (PostgreSQL, SQLite; "filtered index" in SQL Server): indexes only the rows matching a condition. Smaller, cheaper to maintain, perfect for a rare status:

```sql
CREATE INDEX idx_orders_pending ON orders_big (created_at) WHERE status = 'PENDING';
ANALYZE orders_big;
```

```sql
EXPLAIN SELECT id FROM orders_big WHERE status = 'PENDING' AND created_at = DATE '2025-03-01';
```

Plan:

```text
Bitmap Heap Scan on orders_big  (cost=4.63..156.84 rows=44 width=4)
  Recheck Cond: ((created_at = '2025-03-01'::date) AND (status = 'PENDING'::text))
  ->  Bitmap Index Scan on idx_orders_pending  (cost=0.00..4.62 rows=44 width=0)
        Index Cond: (created_at = '2025-03-01'::date)
```

```sql
SELECT pg_size_pretty(pg_relation_size('idx_orders_pending')) AS partial_index,
       pg_size_pretty(pg_relation_size('idx_orders_status'))  AS full_status_index;
```

Result:

```text
 partial_index | full_status_index
---------------+-------------------
 128 kB        | 1368 kB
(1 row)
```

The partial index (8% of rows) is a fraction of the size of a full index on `status`. It is only used when the query's `WHERE` implies the index's condition (`status = 'PENDING'`).

**Expression index** (PostgreSQL, SQLite, MySQL 8.0.13+; SQL Server via a computed column): indexes the *result* of an expression. A function applied to a column in `WHERE` normally **prevents** index use, because the index is sorted by the raw column value:

```sql
EXPLAIN SELECT * FROM orders_big WHERE customer_id + 0 = 4242;
```

Plan:

```text
Seq Scan on orders_big  (cost=0.00..4283.00 rows=1000 width=21)
  Filter: ((customer_id + 0) = 4242)
```

(`customer_id + 0` is the same value, but the planner cannot see through the expression, so it scans everything: note the extra cost of evaluating it for each of the 200,000 rows.) The usual fix is to compare the **bare column** to a constant. When the function is genuinely needed, index the expression:

```sql
EXPLAIN SELECT * FROM customers_big WHERE lower(name) = 'customer-77';
```

Plan:

```text
Seq Scan on customers_big  (cost=0.00..214.00 rows=50 width=17)
  Filter: (lower(name) = 'customer-77'::text)
```

```sql
CREATE INDEX idx_customers_lower_name ON customers_big (lower(name));
ANALYZE customers_big;
```

```sql
EXPLAIN SELECT * FROM customers_big WHERE lower(name) = 'customer-77';
```

Plan:

```text
Index Scan using idx_customers_lower_name on customers_big  (cost=0.29..8.30 rows=1 width=17)
  Index Cond: (lower(name) = 'customer-77'::text)
```

Common patterns that stop a plain index from being used, and their fixes:

| Query | Problem | Fix |
| --- | --- | --- |
| `WHERE lower(email) = 'a@x.com'` | Function on the column | Expression index, or store normalized data |
| `WHERE date(created_at) = '2026-01-01'` | Function on the column | `WHERE created_at >= '2026-01-01' AND created_at < '2026-01-02'` |
| `WHERE amount + 10 > 100` | Arithmetic on the column | `WHERE amount > 90` |
| `WHERE phone = 12345` (phone is text) | Implicit type conversion | Use the right type: `'12345'` |
| `WHERE name LIKE '%son'` | Leading wildcard | Full-text / trigram index (doc 50) |
| `WHERE a = 1 OR b = 2` | `OR` over different columns | Index both columns (a bitmap OR can combine them), or rewrite as `UNION` |

**Unique indexes** enforce `UNIQUE` / `PRIMARY KEY` (the constraint is implemented *by* a unique index). **Other index structures** exist for other data: GIN (inverted index for `JSONB`, arrays, full-text), GiST/SP-GiST (geometry, ranges), BRIN (tiny summaries for huge, naturally ordered tables such as time series), and **LSM-trees** (used by write-heavy stores such as RocksDB, Cassandra; see the NoSQL documents).

## 12.2.10 The Cost of Indexes

Every index is a copy of some columns in sorted order, and it must stay consistent with the table.

| Operation | Effect of each additional index |
| --- | --- |
| `INSERT` | One more B+tree insert (possible page split) |
| `DELETE` | One more entry to remove |
| `UPDATE` of an indexed column | Remove + insert in that index (and, in PostgreSQL, **a new entry for every index** whenever the row's address changes) |
| Disk and RAM | Index pages compete with table pages in the buffer pool |
| Planning | More candidate plans to consider |

So a table with 8 indexes does roughly 9 writes per insert. **Do not index every column.** Index for the queries you actually run, check with `EXPLAIN`, and drop unused indexes (PostgreSQL's `pg_stat_user_indexes.idx_scan` shows which ones are never read).

**Foreign key columns** deserve an index on the child side (`orders.customer_id`): PostgreSQL does not create one for you (doc 11), and without it every join to the parent and every parent delete scans the child table.

---

# 12.3 Query Processing

## 12.3.1 The Pipeline

```text
  SQL text
     │
 1. Parser          check syntax → parse tree
     │
 2. Analyzer        resolve names and types against the catalog (does table "orders" exist? is "amount" numeric?)
     │
 3. Rewriter        expand views, apply rules
     │
 4. Planner /       enumerate ways to execute (access paths, join orders, join algorithms),
    Optimizer       estimate the cost of each from statistics, pick the cheapest
     │                                                              ──► the query PLAN
 5. Executor        run the plan: pull rows through a tree of operators
     │
  rows to the client
```

Steps 1–4 happen for every statement unless the plan is reused. A **prepared statement** (doc 11.4) parses once and can reuse plans, saving this work on repeated queries.

## 12.3.2 The Executor: A Tree of Operators

A plan is a **tree of operators**. Each operator produces rows for its parent: a *scan* reads a table, a *filter* drops rows, a *join* combines two inputs, a *sort* orders them. Most engines use the **iterator (Volcano) model**: each operator implements `next()`, which asks its child(ren) for one row, processes it, and returns it. Rows stream upward one at a time, so a `LIMIT 1` can stop the whole tree after the first match without reading the rest of the table.

```text
 Limit
   └── Project (name)
         └── Filter (city = 'Bengaluru')
               └── SeqScan (customers)
```

```python
# The "iterator" (Volcano) execution model: every operator is a generator that pulls rows from its child.
customers = [(1, "Asha", "Bengaluru"), (2, "Ravi", "Chennai"), (3, "Meera", "Bengaluru"), (4, "Kabir", "Mumbai")]
orders    = [(10, 1, 500), (11, 2, 1200), (12, 1, 700), (13, 3, 300), (14, 2, 150)]    # (id, customer_id, amount)

def seq_scan(table, name):
    for row in table:
        print(f"  {name}: read row {row}")
        yield row

def filter_(child, predicate):
    for row in child:
        if predicate(row):
            yield row

def project(child, cols):
    for row in child:
        yield tuple(row[i] for i in cols)

def limit(child, n):
    if n == 0:
        return
    for count, row in enumerate(child, 1):
        yield row
        if count == n:
            return                      # stop pulling: the scan below never reads the remaining rows

def hash_join(build, probe, build_key, probe_key):
    table = {}
    for row in build:                   # 1) build phase: hash the (smaller) input fully
        table.setdefault(row[build_key], []).append(row)
    for row in probe:                   # 2) probe phase: stream the other input
        for match in table.get(row[probe_key], []):
            yield match + row

print("SELECT name FROM customers WHERE city = 'Bengaluru' LIMIT 1")
plan = limit(project(filter_(seq_scan(customers, "scan"), lambda r: r[2] == "Bengaluru"), [1]), 1)
print("  result:", list(plan))

print("\nSELECT c.name, o.amount FROM customers c JOIN orders o ON o.customer_id = c.id WHERE o.amount >= 500")
join = hash_join(customers, filter_(orders, lambda r: r[2] >= 500), build_key=0, probe_key=1)
for row in project(join, [1, 5]):       # columns: customers (0..2) then orders (3..5)  -> name, amount
    print("  ", row)
```

Output:

```text
SELECT name FROM customers WHERE city = 'Bengaluru' LIMIT 1
  scan: read row (1, 'Asha', 'Bengaluru')
  result: [('Asha',)]

SELECT c.name, o.amount FROM customers c JOIN orders o ON o.customer_id = c.id WHERE o.amount >= 500
   ('Asha', 500)
   ('Ravi', 1200)
   ('Asha', 700)
```

The first query's scan read **one row** and stopped: `LIMIT 1` was satisfied as soon as the first matching row flowed up. The hash join consumed (built a hash table from) all of `customers` first, then streamed the filtered `orders` through it. Operators like sort and hash-build are **blocking**: they must consume their whole input before producing any output.

## 12.3.3 Ways to Read a Table

| Method | How it works | Best when |
| --- | --- | --- |
| **Sequential (full table) scan** | Read every page in order | Many rows needed, tiny tables, no useful index |
| **Index scan** | Walk the B+tree to the first matching entry, then for each entry fetch the row from the table | Few rows (high selectivity); also gives rows **in index order** |
| **Index-only scan** | Answer from the index alone | Covering index (12.2.7) |
| **Bitmap scan** (PostgreSQL) | Collect all matching row addresses from the index into a bitmap, then read the table pages in physical order, each once | Moderate selectivity; combining several indexes with AND/OR |

### Scan versus seek

Some systems (notably SQL Server) distinguish:

- **Index seek**: use the tree to jump **directly** to the first matching entry, then read only the needed range: $O(\log n + k)$.
- **Index scan**: read the **whole** index (leaf level) from start to end: $O(n)$. It is still cheaper than a table scan when the index is narrower than the table.
- **Table scan**: read all of the table's pages: $O(n)$.

Always aim for seeks in queries that return few rows. (Do not confuse the words: a PostgreSQL "Index Scan" is a *seek* in SQL Server terms.)

## 12.3.4 Reading Plans in Different Databases

| Concept | PostgreSQL | MySQL (`EXPLAIN` → `type`) | SQL Server | SQLite (`EXPLAIN QUERY PLAN`) |
| --- | --- | --- | --- | --- |
| Full table scan | `Seq Scan` | `ALL` | `Table Scan` / `Clustered Index Scan` | `SCAN t` |
| Index lookup | `Index Scan`, `Bitmap Heap Scan` | `const`, `eq_ref`, `ref`, `range` | `Index Seek` (+ `Key Lookup` for missing columns) | `SEARCH t USING INDEX i (col=?)` |
| Full index scan | `Index Scan` without a condition | `index` | `Index Scan` | `SCAN t USING INDEX i` |
| Covering index | `Index Only Scan` | `Extra: Using index` | `Index Seek` without a lookup | `USING COVERING INDEX` |
| Sort | `Sort` | `Extra: Using filesort` | `Sort` | `USE TEMP B-TREE FOR ORDER BY` |

SQLite's plans, run on a 20,000-row table (real output). The sequence shows a scan becoming a search, a covering index, a function defeating an index, the leftmost-prefix rule, and an index that makes the sort disappear:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.executescript("""
    CREATE TABLE orders (id INTEGER PRIMARY KEY, customer_id INTEGER, status TEXT, amount INTEGER, created_at TEXT);
""")
conn.executemany(
    "INSERT INTO orders VALUES (?,?,?,?,?)",
    [(i, (i * 7919) % 1000 + 1, "PAID" if i % 10 else "CANCELLED", (i * 37) % 5000, f"2026-{(i % 12) + 1:02d}-01")
     for i in range(1, 20001)],
)
conn.execute("ANALYZE")

def plan(sql):
    print(sql)
    for row in conn.execute("EXPLAIN QUERY PLAN " + sql):
        print("   ->", row[3])

plan("SELECT * FROM orders WHERE customer_id = 42")                        # no index: full scan
conn.execute("CREATE INDEX idx_cust ON orders (customer_id)")
plan("SELECT * FROM orders WHERE customer_id = 42")                        # index search
plan("SELECT * FROM orders WHERE id = 500")                                # primary key (rowid) search
plan("SELECT customer_id FROM orders WHERE customer_id = 42")              # covering: index alone answers it
plan("SELECT * FROM orders WHERE customer_id + 0 = 42")                    # expression on the column: no index
conn.execute("CREATE INDEX idx_cust_date ON orders (customer_id, created_at)")
plan("SELECT * FROM orders WHERE customer_id = 42 AND created_at = '2026-05-01'")
plan("SELECT * FROM orders WHERE created_at = '2026-05-01'")               # not the leftmost column
plan("SELECT * FROM orders WHERE customer_id = 42 ORDER BY created_at")    # index already gives the order
```

Output:

```text
SELECT * FROM orders WHERE customer_id = 42
   -> SCAN orders
SELECT * FROM orders WHERE customer_id = 42
   -> SEARCH orders USING INDEX idx_cust (customer_id=?)
SELECT * FROM orders WHERE id = 500
   -> SEARCH orders USING INTEGER PRIMARY KEY (rowid=?)
SELECT customer_id FROM orders WHERE customer_id = 42
   -> SEARCH orders USING COVERING INDEX idx_cust (customer_id=?)
SELECT * FROM orders WHERE customer_id + 0 = 42
   -> SCAN orders
SELECT * FROM orders WHERE customer_id = 42 AND created_at = '2026-05-01'
   -> SEARCH orders USING INDEX idx_cust_date (customer_id=? AND created_at=?)
SELECT * FROM orders WHERE created_at = '2026-05-01'
   -> SCAN orders
SELECT * FROM orders WHERE customer_id = 42 ORDER BY created_at
   -> SEARCH orders USING INDEX idx_cust_date (customer_id=?)
```

## 12.3.5 Join Algorithms

A join pairs rows from two inputs. The planner chooses among three algorithms. Let the inputs have $|R|$ and $|S|$ rows.

| Algorithm | Idea | Cost | Best when |
| --- | --- | --- | --- |
| **Nested loop** | For each row of $R$, find matching rows in $S$ | $O(\lvert R\rvert\cdot\lvert S\rvert)$ with a plain scan; $O(\lvert R\rvert\log\lvert S\rvert)$ if $S$ has an **index** on the join column | The outer side is small and the inner side is indexed |
| **Hash join** | Build a hash table on the smaller input, then probe it with the other | $O(\lvert R\rvert+\lvert S\rvert)$ | Large inputs, equality joins, no useful index |
| **Merge join** | Sort both inputs by the join key, then merge them like merging two sorted lists | $O(\lvert R\rvert\log\lvert R\rvert+\lvert S\rvert\log\lvert S\rvert)$, or $O(\lvert R\rvert+\lvert S\rvert)$ when both are already sorted (e.g. by an index) | Both inputs sorted already; also supports `<`/`>` joins |

If the hash table does not fit in memory (`work_mem`), the hash join **partitions** both inputs to disk and joins the partitions one at a time.

Real plans for the same two tables, each algorithm chosen for a different situation. Many order rows with a large amount, joined to all customers: **hash join** (both inputs large, no index helps):

```sql
EXPLAIN SELECT c.name, o.amount
FROM orders_big AS o
JOIN customers_big AS c ON c.id = o.customer_id
WHERE o.amount > 4900;
```

Plan:

```text
Hash Join  (cost=289.00..4082.04 rows=3826 width=17)
  Hash Cond: (o.customer_id = c.id)
  ->  Seq Scan on orders_big o  (cost=0.00..3783.00 rows=3826 width=8)
        Filter: (amount > 4900)
  ->  Hash  (cost=164.00..164.00 rows=10000 width=17)
        ->  Seq Scan on customers_big c  (cost=0.00..164.00 rows=10000 width=17)
```

One specific customer's orders: a **nested loop** with an index lookup on each side (one customer row, then its 20 orders through the covering index):

```sql
EXPLAIN SELECT c.name, o.amount
FROM customers_big AS c
JOIN orders_big AS o ON o.customer_id = c.id
WHERE c.id = 4242;
```

Plan:

```text
Nested Loop  (cost=0.71..17.27 rows=20 width=17)
  ->  Index Scan using customers_big_pkey on customers_big c  (cost=0.29..8.30 rows=1 width=17)
        Index Cond: (id = 4242)
  ->  Index Only Scan using idx_orders_cust_cover on orders_big o  (cost=0.42..8.77 rows=20 width=8)
        Index Cond: (customer_id = 4242)
```

A **merge join**. The planner prefers the other algorithms for this query, so hash joins and nested loops were switched off for the session to force it. The first input comes out already sorted (index on `customers_big.id`); the other is sorted explicitly:

```sql
SET enable_hashjoin = off;
SET enable_nestloop = off;
EXPLAIN SELECT o.id, c.name
FROM orders_big AS o
JOIN customers_big AS c ON c.id = o.customer_id
WHERE o.id < 50000;
```

Plan:

```text
Merge Join  (cost=5714.73..6833.69 rows=50464 width=17)
  Merge Cond: (c.id = o.customer_id)
  ->  Index Scan using customers_big_pkey on customers_big c  (cost=0.29..337.29 rows=10000 width=17)
  ->  Sort  (cost=5714.45..5840.61 rows=50464 width=8)
        Sort Key: o.customer_id
        ->  Index Scan using orders_big_pkey on orders_big o  (cost=0.42..1772.46 rows=50464 width=8)
              Index Cond: (id < 50000)
```

(Never disable planner features in production code; this is a diagnostic technique to see a plan.)

**Join order** also matters: with $n$ tables there are factorially many orders. Planners use dynamic programming to search them (PostgreSQL switches to a genetic algorithm beyond about 12 tables), which is another reason to keep joins reasonable.

## 12.3.6 Sorting and Aggregation

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT * FROM orders_big ORDER BY amount DESC LIMIT 5;
```

Plan:

```text
Limit (actual rows=5.00 loops=1)
  ->  Sort (actual rows=5.00 loops=1)
        Sort Key: amount DESC
        Sort Method: top-N heapsort  Memory: 17kB
        ->  Seq Scan on orders_big (actual rows=200000.00 loops=1)
```

`ORDER BY ... LIMIT 5` does not sort 200,000 rows: a **top-N heapsort** keeps only the 5 best seen so far, using 17 kB of memory. A full sort of the same rows:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT * FROM orders_big ORDER BY amount;
```

Plan:

```text
Sort (actual rows=200000.00 loops=1)
  Sort Key: amount
  Sort Method: external merge  Disk: 6680kB
  ->  Seq Scan on orders_big (actual rows=200000.00 loops=1)
```

The data did not fit in the sort memory (`work_mem`, 4 MB by default), so the sort went **external**: it sorted chunks, wrote them to disk, and merged them. An index in the right order avoids the sort entirely (12.2.6). Grouping uses a hash table or a sort:

```sql
EXPLAIN SELECT status, COUNT(*) FROM orders_big GROUP BY status;
```

Plan:

```text
HashAggregate  (cost=4283.00..4283.03 rows=3 width=13)
  Group Key: status
  ->  Seq Scan on orders_big  (cost=0.00..3283.00 rows=200000 width=5)
```

## 12.3.7 The Planner and Its Cost Model

The planner cannot run every candidate plan, so it **estimates** the cost of each and picks the cheapest. Cost is measured in abstract units, not milliseconds, built from page reads and CPU work. PostgreSQL's parameters:

```sql
SELECT name, setting, unit
FROM pg_settings
WHERE name IN ('seq_page_cost', 'random_page_cost', 'cpu_tuple_cost', 'cpu_index_tuple_cost', 'cpu_operator_cost', 'work_mem', 'effective_cache_size')
ORDER BY name;
```

Result:

```text
 name                 | setting | unit
----------------------+---------+------
 cpu_index_tuple_cost | 0.005   | NULL
 cpu_operator_cost    | 0.0025  | NULL
 cpu_tuple_cost       | 0.01    | NULL
 effective_cache_size | 524288  | 8kB
 random_page_cost     | 4       | NULL
 seq_page_cost        | 1       | NULL
 work_mem             | 4096    | kB
(7 rows)
```

For a sequential scan with one filter condition:

$$\text{cost} = P\cdot \text{seq\_page\_cost} + N\cdot \text{cpu\_tuple\_cost} + N\cdot \text{cpu\_operator\_cost}$$

For our table with $P = 1283$, $N = 200\,000$:

$$1283\cdot 1 + 200\,000\cdot 0.01 + 200\,000\cdot 0.0025 = 1283 + 2000 + 500 = 3783$$

which is exactly `cost=0.00..3783.00` in the first plan. A range of two conditions costs $1283+2000+2\cdot500 = 4283$, which is exactly the range plan above. So the numbers in a plan are not mysterious: they come from page counts, row counts, and these constants.

The estimates depend on **statistics** (row count, distinct values, most-common values, histograms, correlation between column order and physical order). They go stale after large data changes; `ANALYZE` refreshes them. Wrong estimates are the most common cause of bad plans (12.3.8).

Because `random_page_cost` defaults to 4 (tuned for spinning disks), many SSD deployments lower it to about 1.1 so indexes are chosen more readily. Changing it affects every plan in the database, so measure before and after.

## 12.3.8 EXPLAIN and EXPLAIN ANALYZE

| Command | What it does |
| --- | --- |
| `EXPLAIN query` | Shows the chosen plan with **estimates**. The query is **not run** |
| `EXPLAIN ANALYZE query` | **Runs** the query and shows estimates **and** actual rows, loops, (optionally) time |
| `EXPLAIN (ANALYZE, BUFFERS) query` | Also shows page counts: buffer hits (cache) vs reads (disk) |

`EXPLAIN ANALYZE` really executes the statement. For `INSERT`, `UPDATE` or `DELETE`, wrap it in `BEGIN; ... ROLLBACK;` to keep the data unchanged.

### How to read a plan

```text
 Bitmap Heap Scan on orders_big  (cost=4.45..77.21 rows=20 width=21)
   Recheck Cond: (customer_id = 4242)
   ->  Bitmap Index Scan on idx_orders_customer  (cost=0.00..4.45 rows=20 width=0)
         Index Cond: (customer_id = 4242)
```

- The plan is a **tree**, printed with children indented below their parent. Read from the **innermost, most indented** node outward: the child's output feeds its parent.
- `cost=A..B`: **A** = estimated cost before the first row can be returned (start-up), **B** = estimated total cost.
- `rows=`: estimated number of output rows. `width=`: estimated average row size in bytes.
- With `ANALYZE`: `actual rows=` and `loops=` (how many times this node ran; **multiply** per-loop numbers by loops).
- `Index Cond` is evaluated inside the index; `Filter` is evaluated after fetching rows. `Rows Removed by Filter` counts rows read and discarded: a big number means wasted work (an index could help).
- `Heap Fetches` / `Buffers: shared hit=... read=...`: table pages touched, from cache or from disk.

### A checklist

1. **Estimated vs actual rows.** Orders-of-magnitude differences mean stale or insufficient statistics. Run `ANALYZE` first.
2. **Seq Scan on a large table returning few rows**, with a large `Rows Removed by Filter`: a missing index, or a condition that cannot use one (12.2.9).
3. **Sort with `external merge`/`Disk:`**: not enough sort memory, or an index could provide the order.
4. **Nested loop with a large outer side and an unindexed inner side**: this is $O(n\cdot m)$. Add an index on the inner join column.
5. **Many `loops`** on an expensive inner node: the N+1 pattern inside the database.
6. **Joins that return far more rows than expected**: fan-out (doc 11.3.6).

MySQL: `EXPLAIN` (and `EXPLAIN ANALYZE` since 8.0.18); watch `type = ALL`, `key`, `rows`, and `Extra: Using filesort / Using temporary`. SQL Server: the graphical or XML execution plan, looking for `Table Scan`, `Key Lookup` and thick arrows. SQLite: `EXPLAIN QUERY PLAN`.

---

# 12.4 A Practical Indexing Workflow

1. **Find slow queries** with real data volumes (slow query log, `pg_stat_statements`, APM; doc 36). Tiny test tables hide missing indexes, because full scans of small tables are fast.
2. Run `EXPLAIN (ANALYZE, BUFFERS)` on the query. Look for the symptoms in 12.3.8.
3. Design an index from the query: **equality columns first, then range/sort column** (12.2.6); consider `INCLUDE` for a hot read path (12.2.7); consider a **partial** index for a rare status (12.2.9).
4. Create it (in PostgreSQL on a live system use `CREATE INDEX CONCURRENTLY`, which avoids blocking writes) and run `ANALYZE`.
5. **Re-run `EXPLAIN`** and confirm the plan changed and the time improved. Never assume.
6. Check the write side: how much slower did inserts and updates get, and how large is the index?
7. **Drop indexes that nothing uses.** Review periodically.

---

# Key Takeaways

- Databases read and write **pages** (8–16 KB), not rows. A **slotted page** stores variable-length rows with a slot array pointing at them, so a row's address `(page, slot)` stays valid when the row moves inside the page.
- The **buffer pool** caches pages in RAM. Even a 99% hit ratio leaves misses dominating total time: $T = h\,t_m + (1-h)\,t_d$. Large scans must not flush the hot set.
- An **index** is a separate sorted structure from key to row address. The **B+tree** has hundreds of keys per page, so $h=\lceil\log_f N\rceil$ is only 3–4 levels even for billions of rows, and its linked leaves make range scans and `ORDER BY` cheap. Hash indexes handle only equality.
- **Clustered** indexes store rows in the primary key's B+tree (InnoDB, SQL Server); heap-based systems (PostgreSQL) keep every index separate. In clustered systems a large or random primary key bloats all secondary indexes.
- **Composite indexes** follow the **leftmost-prefix rule**: equality columns first, then range or sort column. A **covering index** (`INCLUDE`) lets the query be answered without touching the table.
- An index pays off only when the query is **selective**. Low-cardinality columns, functions on columns (`lower(x)`, `x + 0`), leading wildcards and type mismatches prevent index use. Every extra index slows writes.
- A query goes **parse → analyze → rewrite → plan → execute**. The planner picks the cheapest plan using **statistics** and a **cost model** (page reads + CPU); the executor runs a tree of streaming operators.
- Know the three join algorithms (**nested loop**, **hash**, **merge**) and the three access paths (**full scan**, **index scan/seek**, **index-only scan**).
- Use **`EXPLAIN` / `EXPLAIN ANALYZE`**: compare estimated and actual rows, look for large `Rows Removed by Filter`, sequential scans of big tables, external sorts and expensive nested loops. Always verify that a new index is actually used.
