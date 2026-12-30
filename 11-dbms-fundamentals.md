# 11 - DBMS Fundamentals

Almost every backend system keeps its important data in a database. This document explains what a database management system is, how the **relational model** organizes data (tables, keys, constraints), and how to read and change data with **SQL**, including joins, subqueries, CTEs and window functions.

Depends on: doc 00 (data structures, hashing, complexity) and docs 03–07 (a database is a server your application reaches over TCP, doc 05).

> **How the examples were checked.** Every SQL statement and result table in section 11.3 was executed on **PostgreSQL 18** against the sample database defined in 11.1.6, and the output shown is the real output. A few statements differ in other databases; section 11.3.15 lists the main dialect differences. Application-code examples (11.4) use Python, JavaScript, C#, C and C++.

---

# 11.1 Database Fundamentals

## 11.1.1 Definitions

| Term | Meaning |
| --- | --- |
| **Data** | Raw facts: `"Asha Rao"`, `4999.00`, `2026-05-11` |
| **Database** | An organized collection of related data, stored so it can be retrieved, updated and managed efficiently |
| **DBMS** (Database Management System) | The **software** that stores the database and lets applications query and change it safely: PostgreSQL, MySQL/MariaDB, SQLite, SQL Server, Oracle, MongoDB, Redis |
| **RDBMS** (Relational DBMS) | A DBMS based on the **relational model** (E. F. Codd, 1970): data lives in **tables** linked by **keys** and is queried with **SQL**. PostgreSQL, MySQL, SQLite, SQL Server and Oracle are relational |

"The database" in everyday speech often means the DBMS server too. Precisely: the **DBMS** is the program; a **database** is the data it manages. One DBMS server can hold many databases.

NoSQL systems (documents, key-value, wide-column, graph) use other data models; they are covered in doc 48.

## 11.1.2 Why Not Just Use Files?

Storing data in a JSON or CSV file works for small, single-user programs. A DBMS exists because real systems need everything in the right-hand column:

| Concern | Plain files | DBMS |
| --- | --- | --- |
| **Concurrent access** | Two writers overwrite each other | Locking / MVCC lets many clients read and write safely (doc 14) |
| **Atomic updates** | A crash mid-write leaves a half-written file | Transactions are all-or-nothing (doc 13) |
| **Crash recovery** | You must build it yourself | Write-ahead log replays committed changes (doc 49) |
| **Fast lookup** | Scan the whole file: $O(n)$ | Indexes give $O(\log n)$ lookups (doc 12) |
| **Querying** | Write custom code per question | A declarative language (SQL), optimized automatically |
| **Integrity** | Nothing stops invalid data | Types, keys and constraints reject it |
| **Security** | File permissions only | Users, roles, per-table permissions |
| **Data independence** | Code depends on the file layout | Applications depend on the logical schema, not on how bytes are stored |

## 11.1.3 Where a DBMS Fits

```text
 Application (Node.js, Python, C# ...)
        │  SQL text over a TCP connection (PostgreSQL: port 5432, MySQL: 3306)
        ▼
 ┌─────────────────────────── DBMS server ───────────────────────────┐
 │  Parser → Planner/Optimizer → Executor        (query processing)  │
 │  Transaction manager · Lock manager · Write-ahead log             │
 │  Storage engine: buffer pool (RAM) · indexes · table files (disk) │
 └───────────────────────────────────────────────────────────────────┘
```

The application sends **SQL text**; the DBMS decides **how** to execute it. Everything inside the box is covered in docs 12–14 and 49. Connecting costs a TCP handshake plus authentication (docs 05, 06), so applications reuse connections from a **connection pool** instead of connecting per request (doc 07, 17).

## 11.1.4 The Building Blocks

| Term | Also called | Meaning |
| --- | --- | --- |
| **Table** | Relation | A named collection of rows that all have the same columns |
| **Row** | Tuple, **record** | One entry in a table: one customer, one order |
| **Column** | Attribute, field | A named, typed property: `email`, `price` |
| **Schema** | | The **definition** of the structure: tables, columns, types, keys, constraints. (In PostgreSQL and SQL Server a *schema* is also a namespace inside a database, such as `public`; in MySQL "schema" is a synonym for "database".) |
| **Instance** | | The actual data in the tables at one moment. The schema changes rarely; the instance changes constantly |

```text
 table: customers                       ← table name
 ┌────┬─────────────┬───────────────────┬───────────┐
 │ id │ name        │ email             │ city      │  ← columns (attributes)
 ├────┼─────────────┼───────────────────┼───────────┤
 │  1 │ Asha Rao    │ asha@example.com  │ Bengaluru │  ← a row (tuple / record)
 │  2 │ Ravi Iyer   │ ravi@example.com  │ Chennai   │
 └────┴─────────────┴───────────────────┴───────────┘
```

Two properties of the relational model that surprise beginners:

- **Rows have no inherent order.** `SELECT` without `ORDER BY` may return rows in any order, and the order can change between runs.
- **Strictly, a relation is a set; an SQL table is a bag.** SQL tables may contain duplicate rows unless a key forbids it.

## 11.1.5 Data Types, NULL and the Language of SQL

### Common types (PostgreSQL names)

| Type | Use | Notes |
| --- | --- | --- |
| `SMALLINT`, `INTEGER`, `BIGINT` | Whole numbers | 2, 4 and 8 bytes. `INTEGER` holds $-2^{31}$ to $2^{31}-1$ (about $\pm2.1\times10^9$); IDs of busy tables often need `BIGINT` |
| `NUMERIC(p, s)` / `DECIMAL` | **Exact** decimals: money | `p` total digits, `s` after the decimal point. `NUMERIC(10,2)` stores up to 99,999,999.99 |
| `REAL`, `DOUBLE PRECISION` | Approximate floating point | Never for money (doc 00: $0.1+0.2\ne0.3$) |
| `TEXT`, `VARCHAR(n)`, `CHAR(n)` | Text | In PostgreSQL `TEXT` and `VARCHAR` perform the same |
| `BOOLEAN` | true / false / unknown | |
| `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ` | Dates and times | Prefer `TIMESTAMPTZ`: it stores an absolute instant (UTC internally) and converts to the session's time zone for display |
| `UUID` | 128-bit identifier | 16 bytes; see keys in 11.2 |
| `JSONB` | Semi-structured data | Indexable binary JSON |
| `BYTEA` | Raw bytes | |

Money rule: use `NUMERIC` (or integer minor units such as paise or cents). Never `REAL` / `DOUBLE`.

### NULL: "unknown", not zero

**NULL marks a missing or unknown value.** It is not `0`, not `''`, and not equal to anything, **including another NULL**. Because comparisons with NULL are neither true nor false, SQL uses **three-valued logic**: `TRUE`, `FALSE`, `UNKNOWN`.

| $A$ | $B$ | $A \wedge B$ (AND) | $A \vee B$ (OR) |
| --- | --- | --- | --- |
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

$$\neg\,\text{UNKNOWN}=\text{UNKNOWN}$$

A `WHERE` clause keeps only rows where the condition is **TRUE**; `FALSE` **and** `UNKNOWN` rows are discarded. That is the source of most NULL bugs (demonstrated in 11.3.2).

### SQL is declarative, and has five sub-languages

You state **what** you want; the DBMS's optimizer decides **how** (which index, which join order). The same query can be fast or slow depending on the plan (doc 12).

| Sub-language | Purpose | Statements |
| --- | --- | --- |
| **DDL** (Data Definition) | Define structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** (Data Manipulation) | Change data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DQL** (Data Query) | Read data | `SELECT` |
| **DCL** (Data Control) | Permissions | `GRANT`, `REVOKE` |
| **TCL** (Transaction Control) | Group statements | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

Keywords are case-insensitive; the convention is UPPERCASE keywords and lowercase identifiers. Unquoted identifiers are folded to lowercase in PostgreSQL.

## 11.1.6 The Sample Database Used in This Document

A small online shop. The relationships:

```text
 customers ──< orders ──< order_items >── products
   1 customer has many orders;  1 order has many items;  1 product appears in many items
 employees ──┐ (manager_id points back to employees: a hierarchy)
     └───────┘
```

`order_items` is a **junction table** that implements the many-to-many relationship between orders and products (11.2.6).

**Schema (DDL):**

```sql
CREATE TABLE customers (
    id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       TEXT NOT NULL,
    email      TEXT NOT NULL UNIQUE,
    city       TEXT,
    created_at DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE products (
    id       INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name     TEXT NOT NULL,
    category TEXT NOT NULL,
    price    NUMERIC(10,2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE orders (
    id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers (id),
    status      TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'CANCELLED')),
    ordered_at  DATE NOT NULL
);

CREATE TABLE order_items (
    order_id   INTEGER NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    product_id INTEGER NOT NULL REFERENCES products (id),
    quantity   INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE employees (
    id         INTEGER PRIMARY KEY,
    name       TEXT NOT NULL,
    dept       TEXT NOT NULL,
    salary     INTEGER NOT NULL,
    manager_id INTEGER REFERENCES employees (id)
);
```

**Data (DML):**

```sql
INSERT INTO customers (name, email, city, created_at) VALUES
    ('Asha Rao',    'asha@example.com',  'Bengaluru', '2026-01-10'),
    ('Ravi Iyer',   'ravi@example.com',  'Chennai',   '2026-02-14'),
    ('Meera Nair',  'meera@example.com', 'Bengaluru', '2026-03-03'),
    ('Kabir Shah',  'kabir@example.com', 'Mumbai',    '2026-03-20'),
    ('Divya Menon', 'divya@example.com', NULL,        '2026-04-01');

INSERT INTO products (name, category, price) VALUES
    ('Mechanical Keyboard', 'accessories', 3499.00),
    ('Wireless Mouse',      'accessories',  999.00),
    ('USB-C Hub',           'accessories', 1799.00),
    ('27-inch Monitor',     'displays',   15999.00),
    ('Webcam',              'accessories', 2599.00),
    ('Headphones',          'audio',       4999.00);

INSERT INTO orders (customer_id, status, ordered_at) VALUES
    (1, 'PAID',      '2026-04-02'),
    (1, 'SHIPPED',   '2026-05-11'),
    (2, 'PAID',      '2026-05-20'),
    (3, 'CANCELLED', '2026-06-01'),
    (3, 'SHIPPED',   '2026-06-15'),
    (1, 'PENDING',   '2026-07-04'),
    (2, 'SHIPPED',   '2026-07-19'),
    (4, 'PAID',      '2026-08-30');

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1, 1,  3499.00), (1, 2, 2,   999.00),
    (2, 4, 1, 15999.00),
    (3, 6, 1,  4999.00), (3, 2, 1,   999.00),
    (4, 3, 1,  1799.00),
    (5, 1, 1,  3499.00), (5, 3, 2,  1799.00),
    (6, 2, 3,   999.00),
    (7, 4, 1, 15999.00), (7, 6, 1,  4999.00),
    (8, 5, 1,  2599.00);

INSERT INTO employees (id, name, dept, salary, manager_id) VALUES
    (1, 'Priya', 'Exec',  300000, NULL),
    (2, 'Arjun', 'Eng',   200000, 1),
    (3, 'Sneha', 'Sales', 180000, 1),
    (4, 'Karan', 'Eng',   150000, 2),
    (5, 'Leela', 'Eng',   150000, 2),
    (6, 'Manoj', 'Sales', 120000, 3);
```

You can inspect a schema with the standard `information_schema`:

```sql
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'customers'
ORDER BY ordinal_position;
```

Result:

```text
 column_name | data_type | is_nullable
-------------+-----------+-------------
 id          | integer   | NO
 name        | text      | NO
 email       | text      | NO
 city        | text      | YES
 created_at  | date      | NO
(5 rows)
```

Totals used later: order 1 = 5497.00, order 2 = 15999.00, order 3 = 5998.00, order 4 = 1799.00 (cancelled), order 5 = 7097.00, order 6 = 2997.00, order 7 = 20998.00, order 8 = 2599.00.

---

# 11.2 Relational Concepts

## 11.2.1 Relations Formally

A **relation schema** is a name with attributes, $R(A_1, A_2, \dots, A_n)$. Each attribute $A_i$ has a **domain** $D_i$ (its type). A **relation instance** is a set of tuples:

$$r \subseteq D_1 \times D_2 \times \cdots \times D_n$$

Relational algebra is the mathematical foundation of SQL. Its core operators and their SQL forms:

| Operator | Symbol | SQL |
| --- | --- | --- |
| Selection (filter rows) | $\sigma_{p}(R)$ | `WHERE p` |
| Projection (pick columns) | $\pi_{A_1,\dots,A_k}(R)$ | `SELECT A1, ..., Ak` (add `DISTINCT` for set semantics) |
| Cartesian product | $R \times S$ | `CROSS JOIN` |
| Join | $R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$ | `JOIN ... ON θ` |
| Union, intersection, difference | $R\cup S,\ R\cap S,\ R-S$ | `UNION`, `INTERSECT`, `EXCEPT` |
| Rename | $\rho_{x}(R)$ | `AS` |
| Grouping and aggregation | $\gamma_{G;\,F}(R)$ | `GROUP BY ...` with aggregate functions |

Example: "names of Bengaluru customers" is

$$\pi_{\text{name}}\big(\sigma_{\text{city}=\text{'Bengaluru'}}(\text{customers})\big)$$

which is `SELECT name FROM customers WHERE city = 'Bengaluru'`.

## 11.2.2 Keys

A **key** is a set of columns that identifies rows.

| Key | Definition | Example |
| --- | --- | --- |
| **Superkey** | Any set of columns whose values are **unique across all rows**. Formally, $K$ is a superkey of $r$ if $\forall\, t_1 \neq t_2 \in r:\ t_1[K] \neq t_2[K]$ | `{id}`, `{id, name}`, `{email}`, `{id, email, city}` |
| **Candidate key** | A **minimal** superkey: remove any column and it stops being unique | `{id}`, `{email}` |
| **Primary key (PK)** | The one candidate key you choose as the row's main identifier. Unique and **never NULL**. One per table | `id` |
| **Alternate key** | A candidate key not chosen as the PK; enforce with `UNIQUE` | `email` |
| **Composite key** | A key made of **two or more columns** | `(order_id, product_id)` in `order_items` |
| **Foreign key (FK)** | Columns in one table that **reference the primary (or unique) key of another table** | `orders.customer_id → customers.id` |

Candidate keys are a property of the **real-world meaning** of the data, not of the rows currently in the table. `city` might happen to be unique today, but it is not a key.

### Primary key choices: natural vs surrogate

- **Natural key:** real-world data such as email, ISBN or passport number. Problems: values can change (people change emails), may be reused, and can be long or sensitive.
- **Surrogate key:** a meaningless identifier generated by the database. Stable and small. The usual choice.

| Surrogate type | Size | Pros | Cons |
| --- | --- | --- | --- |
| Auto-increment integer (`IDENTITY`) | 4 or 8 bytes | Small, fast, **inserts go to the end of the index** (good locality, doc 12) | Guessable, reveals volume, hard to generate across several databases (docs 15, 34) |
| UUID v4 (random) | 16 bytes | Unguessable, can be generated by clients and in many places | Larger indexes; **random values scatter inserts** across the index and hurt cache behavior |
| UUID v7 / ULID (time-ordered) | 16 bytes | Unique everywhere **and** roughly sequential, so keeps index locality | Embeds creation time |

A good default: `BIGINT GENERATED ALWAYS AS IDENTITY` for internal tables, a time-ordered UUID when ids must be created outside the database or exposed publicly. Keep natural identifiers (email) as `UNIQUE` columns.

## 11.2.3 Constraints

Constraints are rules the **DBMS enforces on every write**, so no buggy application code can store invalid data.

| Constraint | Rule | Example (from the sample schema) |
| --- | --- | --- |
| `PRIMARY KEY` | Unique and not NULL; creates an index | `id INTEGER ... PRIMARY KEY` |
| `UNIQUE` | No two rows share the value. NULLs are allowed and are **not** considered equal to each other, so several NULLs can coexist (PostgreSQL 15+ accepts `UNIQUE NULLS NOT DISTINCT` to forbid that) | `email TEXT NOT NULL UNIQUE` |
| `NOT NULL` | A value is required | `name TEXT NOT NULL` |
| `CHECK (condition)` | A row-level condition must not be false | `CHECK (price >= 0)` |
| `FOREIGN KEY ... REFERENCES` | The value must exist in the parent table | `customer_id ... REFERENCES customers (id)` |
| `DEFAULT value` | Value used when none is given | `created_at DATE DEFAULT CURRENT_DATE` |

What a violation looks like (real PostgreSQL output, each statement is rejected and changes nothing):

**Duplicate unique value:**

```sql
INSERT INTO customers (name, email) VALUES ('Another Asha', 'asha@example.com');
```

Result:

```text
ERROR:  duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(asha@example.com) already exists.
```

**Foreign key to a row that does not exist:**

```sql
INSERT INTO orders (customer_id, status, ordered_at) VALUES (99, 'PAID', '2026-09-01');
```

Result:

```text
ERROR:  insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
DETAIL:  Key (customer_id)=(99) is not present in table "customers".
```

**CHECK violation (negative price):**

```sql
INSERT INTO products (name, category, price) VALUES ('Broken', 'misc', -5);
```

Result:

```text
ERROR:  new row for relation "products" violates check constraint "products_price_check"
```

**NOT NULL violation:**

```sql
INSERT INTO customers (name, email) VALUES (NULL, 'x@example.com');
```

Result:

```text
ERROR:  null value in column "name" of relation "customers" violates not-null constraint
```

**Value outside a CHECK list:**

```sql
UPDATE orders SET status = 'LOST' WHERE id = 1;
```

Result:

```text
ERROR:  new row for relation "orders" violates check constraint "orders_status_check"
```

Constraints can be added later: `ALTER TABLE orders ADD CONSTRAINT status_valid CHECK (...)`. Adding one to a large existing table scans the table to validate every row.

## 11.2.4 Referential Integrity and Foreign Key Actions

A foreign key guarantees **referential integrity**: every non-NULL foreign key value matches an existing parent key. Formally, for child relation $C$ with foreign key $F$ referencing parent $P$ with key $K$:

$$\pi_{F}\big(\sigma_{F \neq \text{NULL}}(C)\big)\ \subseteq\ \pi_{K}(P)$$

It also constrains the parent: you cannot delete a parent row that children still reference (unless you chose an action).

```sql
DELETE FROM customers WHERE id = 1;
```

Result:

```text
ERROR:  update or delete on table "customers" violates foreign key constraint "orders_customer_id_fkey" on table "orders"
DETAIL:  Key (id)=(1) is still referenced from table "orders".
```

The action to take when a referenced parent row is deleted (`ON DELETE`) or its key is updated (`ON UPDATE`):

| Action | Effect |
| --- | --- |
| `NO ACTION` (default) | Reject the change (checked at the end of the statement) |
| `RESTRICT` | Reject immediately |
| `CASCADE` | Delete (or update) the child rows too |
| `SET NULL` | Set the child's foreign key to NULL (column must allow NULL) |
| `SET DEFAULT` | Set it to the column's default |

`order_items.order_id` was declared `ON DELETE CASCADE`, so deleting an order removes its items (run inside a transaction that is rolled back, so the data is unchanged afterwards):

```sql
BEGIN;
SELECT COUNT(*) AS items_before FROM order_items WHERE order_id = 1;
DELETE FROM orders WHERE id = 1;
SELECT COUNT(*) AS items_after FROM order_items WHERE order_id = 1;
ROLLBACK;
```

Result:

```text
 items_before
--------------
            2
(1 row)

 items_after
-------------
           0
(1 row)
```

Guidelines: use `CASCADE` for rows that have no meaning without their parent (order items), `RESTRICT`/`NO ACTION` for things you must never lose silently (customers with orders). **Soft deletes** (a `deleted_at` column) are a common alternative when history matters.

**Performance warning:** PostgreSQL does **not** automatically index foreign key columns on the child side (MySQL InnoDB does). Joins on `orders.customer_id` and deletes of a customer (which must find that customer's orders) are slow on large tables without an index on the FK column (doc 12).

## 11.2.5 Entity-Relationship Thinking

Design starts by listing **entities** (things: customer, order, product), their **attributes**, and **relationships** with their **cardinality**:

| Cardinality | Meaning | Example |
| --- | --- | --- |
| **One-to-one** (1:1) | One row relates to at most one row | user ↔ user profile |
| **One-to-many** (1:N) | One row relates to many rows | customer → orders |
| **Many-to-many** (M:N) | Many on both sides | orders ↔ products |

## 11.2.6 Implementing Relationships With Keys

```text
 1:N   orders.customer_id ──► customers.id           FK on the "many" side

 1:1   profiles.user_id ──► users.id  + UNIQUE        FK plus UNIQUE (or share the primary key)

 M:N   order_items (order_id, product_id)             a junction table:
         order_id   ──► orders.id                       two FKs, composite primary key,
         product_id ──► products.id                     plus any attributes of the relationship
         quantity, unit_price                           (quantity, price at the time of purchase)
```

You cannot store an M:N relationship in a single column without breaking the first rule of the relational model (one atomic value per cell, doc 13). Design decisions (when to split, when to denormalize) are in doc 13.

Note `unit_price` is stored **on the order line**, not just looked up from `products.price`: prices change, but the price actually charged must never change retroactively.

---

# 11.3 SQL

All examples run against the sample database from 11.1.6.

## 11.3.1 How a SELECT Is Evaluated

You write `SELECT` first, but the database **logically** processes the clauses in this order:

```text
 1. FROM / JOIN       build the set of candidate rows
 2. WHERE             keep rows where the condition is TRUE         (before grouping)
 3. GROUP BY          form groups
 4. HAVING            keep groups where the condition is TRUE       (after grouping)
 5. SELECT            compute output expressions, window functions
 6. DISTINCT          remove duplicate output rows
 7. ORDER BY          sort
 8. LIMIT / OFFSET    cut off rows
```

(The optimizer may execute things in any order that gives the same result; this is the **meaning** of the query.) Consequences:

- You cannot use a `SELECT` alias in `WHERE`, because `WHERE` is evaluated before `SELECT`:

```sql
SELECT price * 2 AS double_price
FROM products
WHERE double_price > 5000;
```

Result:

```text
ERROR:  column "double_price" does not exist
```

  Repeat the expression (`WHERE price * 2 > 5000`), or wrap the query in a subquery or CTE. `ORDER BY` runs after `SELECT`, so it **can** use aliases.

- `WHERE` filters **rows**; `HAVING` filters **groups**.
- Window functions are computed at step 5, so they cannot appear in `WHERE` (11.3.10).

## 11.3.2 SELECT and WHERE

`SELECT` chooses columns, `FROM` the table, `WHERE` the rows.

```sql
SELECT * FROM customers;
```

Result:

```text
 id | name        | email             | city      | created_at
----+-------------+-------------------+-----------+------------
  1 | Asha Rao    | asha@example.com  | Bengaluru | 2026-01-10
  2 | Ravi Iyer   | ravi@example.com  | Chennai   | 2026-02-14
  3 | Meera Nair  | meera@example.com | Bengaluru | 2026-03-03
  4 | Kabir Shah  | kabir@example.com | Mumbai    | 2026-03-20
  5 | Divya Menon | divya@example.com | NULL      | 2026-04-01
(5 rows)
```

`SELECT *` returns every column. Avoid it in application code: it transfers unneeded data, defeats covering indexes (doc 12), and breaks when columns are added or reordered. List the columns you need.

```sql
SELECT name, city
FROM customers
WHERE city = 'Bengaluru';
```

Result:

```text
 name       | city
------------+-----------
 Asha Rao   | Bengaluru
 Meera Nair | Bengaluru
(2 rows)
```

**Comparison and pattern operators**

| Operator | Meaning |
| --- | --- |
| `=`, `<>` (or `!=`), `<`, `<=`, `>`, `>=` | Comparison |
| `AND`, `OR`, `NOT` | Logic (`AND` binds tighter than `OR`; use parentheses) |
| `BETWEEN a AND b` | Inclusive range: $a \le x \le b$ |
| `IN (v1, v2, ...)` | Equals any of the values |
| `LIKE 'pattern'` | `%` matches any run of characters, `_` matches exactly one. `ILIKE` is the case-insensitive PostgreSQL version |
| `IS NULL`, `IS NOT NULL` | The only correct way to test for NULL |

```sql
SELECT name, category, price
FROM products
WHERE price BETWEEN 1000 AND 5000
  AND category IN ('accessories', 'audio')
ORDER BY price;
```

Result:

```text
 name                | category    | price
---------------------+-------------+---------
 USB-C Hub           | accessories | 1799.00
 Webcam              | accessories | 2599.00
 Mechanical Keyboard | accessories | 3499.00
 Headphones          | audio       | 4999.00
(4 rows)
```

```sql
SELECT name FROM products WHERE name LIKE 'W%' ORDER BY name;
```

Result:

```text
 name
----------------
 Webcam
 Wireless Mouse
(2 rows)
```

A `LIKE` pattern with a **leading wildcard** (`'%mouse'`) cannot use a normal B-tree index and forces a scan (doc 12). Full-text search has its own tools (doc 50).

### NULL in practice

```sql
SELECT name,
       city,
       city = 'Mumbai' AS is_mumbai,
       city IS NULL    AS has_no_city
FROM customers
ORDER BY id;
```

Result:

```text
 name        | city      | is_mumbai | has_no_city
-------------+-----------+-----------+-------------
 Asha Rao    | Bengaluru | f         | f
 Ravi Iyer   | Chennai   | f         | f
 Meera Nair  | Bengaluru | f         | f
 Kabir Shah  | Mumbai    | t         | f
 Divya Menon | NULL      | NULL      | t
(5 rows)
```

`city = 'Mumbai'` is **UNKNOWN** (shown as NULL) for Divya, whose city is NULL. And since `WHERE` keeps only TRUE rows:

```sql
SELECT name FROM customers WHERE city <> 'Mumbai' ORDER BY id;
```

Result:

```text
 name
------------
 Asha Rao
 Ravi Iyer
 Meera Nair
(3 rows)
```

Divya disappears: the condition `city <> 'Mumbai'` is UNKNOWN for her, not TRUE. This is how NULL silently drops rows. To treat NULL as "a different value", use `IS DISTINCT FROM`, which never yields UNKNOWN:

```sql
SELECT name
FROM customers
WHERE city IS DISTINCT FROM 'Mumbai'
ORDER BY id;
```

Result:

```text
 name
-------------
 Asha Rao
 Ravi Iyer
 Meera Nair
 Divya Menon
(4 rows)
```

Other NULL facts:

- `NULL = NULL` is UNKNOWN. Use `IS NULL`.
- `x + NULL` is NULL; `'abc' || NULL` is NULL.
- Aggregates **ignore** NULLs (except `COUNT(*)`); `AVG`, `SUM`, `MIN`, `MAX` of zero non-NULL values return NULL (shown below).
- `DISTINCT` and `GROUP BY` treat all NULLs as one group.

`DISTINCT` removes duplicate **output rows**. Note where PostgreSQL sorts NULL (last in ascending order; this differs between databases, see 11.3.15):

```sql
SELECT DISTINCT city FROM customers ORDER BY city;
```

Result:

```text
 city
-----------
 Bengaluru
 Chennai
 Mumbai
 NULL
(4 rows)
```

### Computed values: CASE, COALESCE

`CASE` is SQL's if/else expression. `COALESCE(a, b, ...)` returns the first non-NULL argument (`NULLIF(a, b)` returns NULL when `a = b`, useful to avoid division by zero).

```sql
SELECT name,
       price,
       CASE
           WHEN price < 1000 THEN 'budget'
           WHEN price < 5000 THEN 'mid-range'
           ELSE 'premium'
       END AS tier
FROM products
ORDER BY price;
```

Result:

```text
 name                | price    | tier
---------------------+----------+-----------
 Wireless Mouse      |   999.00 | budget
 USB-C Hub           |  1799.00 | mid-range
 Webcam              |  2599.00 | mid-range
 Mechanical Keyboard |  3499.00 | mid-range
 Headphones          |  4999.00 | mid-range
 27-inch Monitor     | 15999.00 | premium
(6 rows)
```

```sql
SELECT name, COALESCE(city, 'unknown') AS city
FROM customers
ORDER BY id;
```

Result:

```text
 name        | city
-------------+-----------
 Asha Rao    | Bengaluru
 Ravi Iyer   | Chennai
 Meera Nair  | Bengaluru
 Kabir Shah  | Mumbai
 Divya Menon | unknown
(5 rows)
```

## 11.3.3 INSERT, UPDATE, DELETE

PostgreSQL's `RETURNING` clause returns the affected rows, so you get generated ids without a second query. The examples run inside `BEGIN ... ROLLBACK` so the sample data stays unchanged.

**INSERT** (several rows at once is much faster than many single inserts: fewer round trips, doc 05):

```sql
BEGIN;
INSERT INTO customers (name, email, city)
VALUES ('Test User', 'test@example.com', 'Pune')
RETURNING id, name, city;
ROLLBACK;
```

Result:

```text
 id | name      | city
----+-----------+------
  6 | Test User | Pune
(1 row)
```

Other insert forms: `INSERT INTO t (cols) SELECT ...` copies query results; `DEFAULT VALUES` inserts a row of defaults.

**UPDATE:**

```sql
BEGIN;
UPDATE products
SET price = price * 1.10
WHERE category = 'audio'
RETURNING id, name, price;
ROLLBACK;
```

Result:

```text
 id | name       | price
----+------------+---------
  6 | Headphones | 5498.90
(1 row)
```

**DELETE:**

```sql
BEGIN;
DELETE FROM orders
WHERE status = 'CANCELLED'
RETURNING id, customer_id, status;
ROLLBACK;
```

Result:

```text
 id | customer_id | status
----+-------------+-----------
  4 |           3 | CANCELLED
(1 row)
```

**Safety rules**

1. `UPDATE` or `DELETE` **without `WHERE` changes every row.**
2. Run the same `WHERE` in a `SELECT` first and check the row count.
3. For manual changes, `BEGIN;` first, inspect the result, then `COMMIT;` or `ROLLBACK;` (doc 13).
4. `TRUNCATE TABLE t` removes all rows much faster than `DELETE` (no per-row work) but cannot be filtered and has different locking/logging behavior.

**Upsert** ("insert, or update if it already exists") in one atomic statement. This avoids the race in "SELECT, then INSERT or UPDATE" where two clients both see "not found" and both insert:

```sql
BEGIN;
INSERT INTO customers (name, email, city)
VALUES ('Asha Rao', 'asha@example.com', 'Hyderabad')
ON CONFLICT (email) DO UPDATE SET city = EXCLUDED.city
RETURNING id, name, city;
ROLLBACK;
```

Result:

```text
 id | name     | city
----+----------+-----------
  1 | Asha Rao | Hyderabad
(1 row)
```

(`ON CONFLICT` is PostgreSQL and SQLite; MySQL uses `ON DUPLICATE KEY UPDATE`; SQL Server and Oracle use `MERGE`.)

Identity values are **not reused** after a failed insert or a rollback, so gaps in ids are normal.

## 11.3.4 ORDER BY, LIMIT, OFFSET and Pagination

Without `ORDER BY` the row order is **unspecified**. With it, you can sort by several keys, ascending (default) or descending, and control NULL placement with `NULLS FIRST` / `NULLS LAST`.

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 3;
```

Result:

```text
 name                | price
---------------------+----------
 27-inch Monitor     | 15999.00
 Headphones          |  4999.00
 Mechanical Keyboard |  3499.00
(3 rows)
```

`LIMIT n` returns at most $n$ rows; `OFFSET m` skips $m$ rows first:

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 2 OFFSET 2;
```

Result:

```text
 name                | price
---------------------+---------
 Mechanical Keyboard | 3499.00
 Webcam              | 2599.00
(2 rows)
```

**Offset pagination does not scale.** To return page $p$ of size $k$ the database must read and discard $(p-1)\cdot k$ rows first, so the cost grows with page depth:

$$\text{cost of page } p \approx O\big((p-1)\cdot k + k\big)$$

Page 10,000 of size 20 means skipping 199,980 rows on every request. Rows inserted or deleted between requests also cause duplicates or gaps across pages.

**Keyset (cursor) pagination** remembers the last key seen and asks for "rows after it". With an index on the key it costs about $O(\log N + k)$ regardless of depth (doc 12):

```sql
SELECT id, name, price
FROM products
WHERE id > 2          -- the last id the client saw
ORDER BY id
LIMIT 2;
```

Result:

```text
 id | name            | price
----+-----------------+----------
  3 | USB-C Hub       |  1799.00
  4 | 27-inch Monitor | 15999.00
(2 rows)
```

For several sort columns use a row comparison such as `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC`. **Always include a unique tie-breaker** (like `id`) in `ORDER BY`, otherwise rows with equal sort values can swap places between pages. This is the cursor pagination used in REST APIs (doc 17).

## 11.3.5 Aggregates and GROUP BY

Aggregate functions collapse many rows into one value: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

$$\text{AVG}(x)=\frac{\sum x}{\text{COUNT}(x)}\quad(\text{over non-NULL values only})$$

```sql
SELECT COUNT(*)             AS all_rows,
       COUNT(city)          AS with_city,
       COUNT(DISTINCT city) AS distinct_cities
FROM customers;
```

Result:

```text
 all_rows | with_city | distinct_cities
----------+-----------+-----------------
        5 |         4 |               3
(1 row)
```

- `COUNT(*)` counts **rows**.
- `COUNT(col)` counts rows where `col` is **not NULL**.
- `COUNT(DISTINCT col)` counts distinct non-NULL values.

```sql
SELECT SUM(price)           AS total,
       ROUND(AVG(price), 2) AS average,
       MIN(price)           AS cheapest,
       MAX(price)           AS dearest
FROM products;
```

Result:

```text
 total    | average | cheapest | dearest
----------+---------+----------+----------
 29894.00 | 4982.33 |   999.00 | 15999.00
(1 row)
```

Aggregates over **no rows**: `COUNT` returns 0, the others return NULL:

```sql
SELECT AVG(price) AS avg_price, COUNT(*) AS n
FROM products
WHERE category = 'toys';
```

Result:

```text
 avg_price | n
-----------+---
      NULL | 0
(1 row)
```

**GROUP BY** splits the rows into groups and computes the aggregates per group. Every selected column must be either in `GROUP BY` or inside an aggregate:

```sql
SELECT category,
       COUNT(*)             AS products,
       ROUND(AVG(price), 2) AS avg_price,
       MAX(price)           AS max_price
FROM products
GROUP BY category
ORDER BY category;
```

Result:

```text
 category    | products | avg_price | max_price
-------------+----------+-----------+-----------
 accessories |        4 |   2224.00 |   3499.00
 audio       |        1 |   4999.00 |   4999.00
 displays    |        1 |  15999.00 |  15999.00
(3 rows)
```

The rule violated:

```sql
SELECT category, name, COUNT(*)
FROM products
GROUP BY category;
```

Result:

```text
ERROR:  column "products.name" must appear in the GROUP BY clause or be used in an aggregate function
```

**WHERE vs HAVING.** `WHERE` removes rows **before** grouping; `HAVING` removes groups **after**, so it can use aggregates:

```sql
SELECT customer_id, COUNT(*) AS orders
FROM orders
WHERE status <> 'CANCELLED'
GROUP BY customer_id
HAVING COUNT(*) >= 2
ORDER BY customer_id;
```

Result:

```text
 customer_id | orders
-------------+--------
           1 |      3
           2 |      2
(2 rows)
```

**Conditional aggregation** computes several counts in one pass with `FILTER` (portable form: `SUM(CASE WHEN status = 'PAID' THEN 1 ELSE 0 END)`):

```sql
SELECT COUNT(*)                                   AS total,
       COUNT(*) FILTER (WHERE status = 'PAID')    AS paid,
       COUNT(*) FILTER (WHERE status = 'SHIPPED') AS shipped
FROM orders;
```

Result:

```text
 total | paid | shipped
-------+------+---------
     8 |    3 |       3
(1 row)
```

## 11.3.6 JOINs

A join combines rows from two tables according to a condition. In algebra: $R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$. For a cross join the result has $|R|\cdot|S|$ rows; a join that matches on a key returns far fewer. (How databases compute joins efficiently, using nested-loop, hash and merge algorithms, is in doc 12.)

```text
 INNER JOIN        LEFT JOIN           RIGHT JOIN          FULL OUTER JOIN
 matches only      all of left, plus   all of right, plus  everything from both,
 ( A ∩ B )         matches from right  matches from left   NULL where no match
```

| Join | Returns |
| --- | --- |
| `INNER JOIN` (or `JOIN`) | Only rows with a match on both sides |
| `LEFT [OUTER] JOIN` | **All** left rows; right columns are NULL when no match |
| `RIGHT [OUTER] JOIN` | All right rows (a left join with the tables swapped) |
| `FULL [OUTER] JOIN` | All rows from both; NULLs where there is no match |
| `CROSS JOIN` | Every left row paired with every right row (no condition) |
| **Self join** | A table joined to itself (use aliases) |

**Inner join:**

```sql
SELECT c.name, o.id AS order_id, o.status
FROM customers AS c
JOIN orders    AS o ON o.customer_id = c.id
ORDER BY o.id;
```

Result:

```text
 name       | order_id | status
------------+----------+-----------
 Asha Rao   |        1 | PAID
 Asha Rao   |        2 | SHIPPED
 Ravi Iyer  |        3 | PAID
 Meera Nair |        4 | CANCELLED
 Meera Nair |        5 | SHIPPED
 Asha Rao   |        6 | PENDING
 Ravi Iyer  |        7 | SHIPPED
 Kabir Shah |        8 | PAID
(8 rows)
```

Divya has no orders, so she is missing from the inner join result.

**Left join** keeps every customer; `COUNT(o.id)` counts only matching rows (NULL ids are not counted), so Divya shows 0. `COUNT(*)` here would wrongly report 1 for her:

```sql
SELECT c.name, COUNT(o.id) AS orders
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

Result:

```text
 name        | orders
-------------+--------
 Asha Rao    |      3
 Ravi Iyer   |      2
 Meera Nair  |      2
 Kabir Shah  |      1
 Divya Menon |      0
(5 rows)
```

**Anti-join** ("rows with no match") via `LEFT JOIN ... WHERE right.key IS NULL`:

```sql
SELECT c.name
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

Result:

```text
 name
-------------
 Divya Menon
(1 row)
```

**Joining several tables** (an order with its customer and its product lines):

```sql
SELECT o.id AS order_id,
       c.name AS customer,
       p.name AS product,
       oi.quantity,
       oi.unit_price * oi.quantity AS line_total
FROM orders      AS o
JOIN customers   AS c  ON c.id = o.customer_id
JOIN order_items AS oi ON oi.order_id = o.id
JOIN products    AS p  ON p.id = oi.product_id
WHERE o.id IN (1, 3)
ORDER BY o.id, p.name;
```

Result:

```text
 order_id | customer  | product             | quantity | line_total
----------+-----------+---------------------+----------+------------
        1 | Asha Rao  | Mechanical Keyboard |        1 |    3499.00
        1 | Asha Rao  | Wireless Mouse      |        2 |    1998.00
        3 | Ravi Iyer | Headphones          |        1 |    4999.00
        3 | Ravi Iyer | Wireless Mouse      |        1 |     999.00
(4 rows)
```

**Self join**: employees and their managers (a left join keeps the top of the hierarchy, who has no manager):

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees AS e
LEFT JOIN employees AS m ON m.id = e.manager_id
ORDER BY e.id;
```

Result:

```text
 employee | manager
----------+---------
 Priya    | NULL
 Arjun    | Priya
 Sneha    | Priya
 Karan    | Arjun
 Leela    | Arjun
 Manoj    | Sneha
(6 rows)
```

**Cross join** and **full outer join** on tiny inline tables:

```sql
SELECT s.size, c.colour
FROM (VALUES ('S'), ('M')) AS s(size)
CROSS JOIN (VALUES ('red'), ('blue')) AS c(colour);
```

Result:

```text
 size | colour
------+--------
 S    | red
 S    | blue
 M    | red
 M    | blue
(4 rows)
```

```sql
SELECT a.n AS a, b.n AS b
FROM (VALUES (1), (2), (3)) AS a(n)
FULL OUTER JOIN (VALUES (2), (3), (4)) AS b(n) ON a.n = b.n
ORDER BY COALESCE(a.n, b.n);
```

Result:

```text
 a    | b
------+------
    1 | NULL
    2 |    2
    3 |    3
 NULL |    4
(4 rows)
```

### ON versus WHERE in outer joins

For an **inner** join, a filter in `ON` or `WHERE` gives the same result. For an **outer** join it does not. A condition in `ON` decides what **matches**; a condition in `WHERE` filters the **final** rows and also removes the NULL-extended ones.

Filter in `ON`: every customer is kept; only SHIPPED orders are matched:

```sql
SELECT c.name, o.id AS order_id
FROM customers AS c
LEFT JOIN orders AS o
       ON o.customer_id = c.id AND o.status = 'SHIPPED'
ORDER BY c.id, o.id;
```

Result:

```text
 name        | order_id
-------------+----------
 Asha Rao    |        2
 Ravi Iyer   |        7
 Meera Nair  |        5
 Kabir Shah  |     NULL
 Divya Menon |     NULL
(5 rows)
```

Filter in `WHERE`: customers without a shipped order vanish, so the outer join silently became an inner join:

```sql
SELECT c.name, o.id AS order_id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE o.status = 'SHIPPED'
ORDER BY c.id, o.id;
```

Result:

```text
 name       | order_id
------------+----------
 Asha Rao   |        2
 Ravi Iyer  |        7
 Meera Nair |        5
(3 rows)
```

### Join fan-out

Joining a parent to its children **repeats the parent row once per child**. Counting or summing parent columns after such a join overcounts:

```sql
SELECT COUNT(*)            AS rows_after_join,
       COUNT(DISTINCT o.id) AS distinct_orders
FROM orders AS o
JOIN order_items AS oi ON oi.order_id = o.id;
```

Result:

```text
 rows_after_join | distinct_orders
-----------------+-----------------
              12 |               8
(1 row)
```

Eight orders produce twelve joined rows (one per order line). Use `COUNT(DISTINCT o.id)`, or aggregate the child table in a subquery **before** joining. Fan-out is the most common cause of inflated totals in reports.

`USING (col)` is shorthand for `ON a.col = b.col` when both tables share the column name. Always put the join condition in `ON`; forgetting it produces an accidental cross join.

## 11.3.7 Subqueries

A **subquery** is a `SELECT` inside another statement.

| Kind | Returns | Used in |
| --- | --- | --- |
| **Scalar** | One value | Anywhere a value is allowed |
| **Row / column list** | Several values | `IN (...)`, `ANY`, `ALL` |
| **Table (derived table)** | A set of rows | `FROM (...) AS alias` |
| **Correlated** | Refers to the outer query's current row; logically re-evaluated per outer row | `EXISTS`, per-row comparisons |

**Scalar subquery** (products above the average price; the average is 4982.33):

```sql
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products)
ORDER BY price DESC;
```

Result:

```text
 name            | price
-----------------+----------
 27-inch Monitor | 15999.00
 Headphones      |  4999.00
(2 rows)
```

**`IN` with a subquery** (customers who bought audio products):

```sql
SELECT name
FROM customers
WHERE id IN (
    SELECT o.customer_id
    FROM orders AS o
    JOIN order_items AS oi ON oi.order_id = o.id
    JOIN products    AS p  ON p.id = oi.product_id
    WHERE p.category = 'audio'
);
```

Result:

```text
 name
-----------
 Ravi Iyer
(1 row)
```

**`EXISTS`** is true if the subquery returns at least one row. It stops at the first match and ignores the selected columns (conventionally `SELECT 1`):

```sql
SELECT c.name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.id
      AND o.status = 'SHIPPED'
)
ORDER BY c.id;
```

Result:

```text
 name
------------
 Asha Rao
 Ravi Iyer
 Meera Nair
(3 rows)
```

**Derived table** (a subquery in `FROM`, which must have an alias):

```sql
SELECT category, products
FROM (
    SELECT category, COUNT(*) AS products
    FROM products
    GROUP BY category
) AS per_category
WHERE products >= 2;
```

Result:

```text
 category    | products
-------------+----------
 accessories |        4
(1 row)
```

**Correlated subquery** (the most expensive product in each category; the inner query uses `p.category` from the outer row):

```sql
SELECT p.name, p.category, p.price
FROM products AS p
WHERE p.price = (
    SELECT MAX(p2.price)
    FROM products AS p2
    WHERE p2.category = p.category
)
ORDER BY p.category;
```

Result:

```text
 name                | category    | price
---------------------+-------------+----------
 Mechanical Keyboard | accessories |  3499.00
 Headphones          | audio       |  4999.00
 27-inch Monitor     | displays    | 15999.00
(3 rows)
```

(A window function, 11.3.10, often does this more simply and efficiently. Modern optimizers also rewrite many correlated subqueries into joins.)

### The `NOT IN` trap

If the subquery can return even one NULL, `x NOT IN (...)` can never be TRUE: `x <> NULL` is UNKNOWN. Here we want employees who manage nobody; `manager_id` contains NULL (for the top manager), so `NOT IN` returns **nothing**:

```sql
-- intended: employees who manage nobody
SELECT id, name
FROM employees
WHERE id NOT IN (SELECT manager_id FROM employees);
```

Result:

```text
 id | name
----+------
(0 rows)
```

`NOT EXISTS` has no such problem and is the safe form:

```sql
SELECT e.id, e.name
FROM employees AS e
WHERE NOT EXISTS (
    SELECT 1 FROM employees AS m WHERE m.manager_id = e.id
)
ORDER BY e.id;
```

Result:

```text
 id | name
----+-------
  4 | Karan
  5 | Leela
  6 | Manoj
(3 rows)
```

## 11.3.8 Set Operations

Combine the results of two queries that have the same number and compatible types of columns.

| Operator | Result |
| --- | --- |
| `UNION` | Rows in either, **duplicates removed** |
| `UNION ALL` | Rows in either, **duplicates kept** (faster: no deduplication) |
| `INTERSECT` | Rows in both |
| `EXCEPT` | Rows in the first but not the second (`MINUS` in Oracle) |

```sql
SELECT x FROM (VALUES ('a'), ('b')) AS t1(x)
UNION ALL
SELECT x FROM (VALUES ('b'), ('c')) AS t2(x);
```

Result:

```text
 x
---
 a
 b
 b
 c
(4 rows)
```

```sql
SELECT x FROM (VALUES ('a'), ('b')) AS t1(x)
UNION
SELECT x FROM (VALUES ('b'), ('c')) AS t2(x)
ORDER BY x;
```

Result:

```text
 x
---
 a
 b
 c
(3 rows)
```

```sql
SELECT x FROM (VALUES ('a'), ('b'), ('c')) AS t1(x)
INTERSECT
SELECT x FROM (VALUES ('b'), ('c'), ('d')) AS t2(x)
ORDER BY x;

SELECT x FROM (VALUES ('a'), ('b'), ('c')) AS t1(x)
EXCEPT
SELECT x FROM (VALUES ('b'), ('c'), ('d')) AS t2(x)
ORDER BY x;
```

Result:

```text
 x
---
 b
 c
(2 rows)

 x
---
 a
(1 row)
```

Prefer `UNION ALL` unless you need deduplication.

## 11.3.9 CTEs (WITH)

A **common table expression** names a subquery so it can be read top-to-bottom and reused within the statement. It does the same job as a derived table but is far more readable when queries have several steps.

```sql
WITH order_totals AS (
    SELECT o.id AS order_id,
           o.customer_id,
           o.status,
           SUM(oi.quantity * oi.unit_price) AS total
    FROM orders AS o
    JOIN order_items AS oi ON oi.order_id = o.id
    GROUP BY o.id, o.customer_id, o.status
)
SELECT c.name, SUM(t.total) AS spent
FROM order_totals AS t
JOIN customers    AS c ON c.id = t.customer_id
WHERE t.status <> 'CANCELLED'
GROUP BY c.name
ORDER BY spent DESC;
```

Result:

```text
 name       | spent
------------+----------
 Ravi Iyer  | 26996.00
 Asha Rao   | 24493.00
 Meera Nair |  7097.00
 Kabir Shah |  2599.00
(4 rows)
```

You can chain several: `WITH a AS (...), b AS (SELECT ... FROM a ...) SELECT ...`.

Performance note: since PostgreSQL 12, a non-recursive CTE that is referenced once is **inlined** into the main query like a subquery; add `MATERIALIZED` or `NOT MATERIALIZED` to force either behavior. In older versions (and some other databases) a CTE could act as an optimization fence.

### Recursive CTEs

`WITH RECURSIVE` lets a query refer to its own result, for hierarchies and graphs. It has an **anchor** (the starting rows) and a **recursive step** joined to what has been produced so far; evaluation repeats until the step returns no new rows.

```sql
WITH RECURSIVE n(i) AS (
    SELECT 1
    UNION ALL
    SELECT i + 1 FROM n WHERE i < 5
)
SELECT i, i * i AS square FROM n;
```

Result:

```text
 i | square
---+--------
 1 |      1
 2 |      4
 3 |      9
 4 |     16
 5 |     25
(5 rows)
```

Walking the employee hierarchy from the top, tracking depth and path:

```sql
WITH RECURSIVE org AS (
    -- anchor: the top of the tree
    SELECT id, name, 0 AS depth, CAST(name AS TEXT) AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- recursive step: employees whose manager is already in the result
    SELECT e.id, e.name, org.depth + 1, org.path || ' > ' || e.name
    FROM employees AS e
    JOIN org ON e.manager_id = org.id
)
SELECT repeat('    ', depth) || name AS employee, depth, path
FROM org
ORDER BY path;
```

Result:

```text
 employee      | depth | path
---------------+-------+-----------------------
 Priya         |     0 | Priya
     Arjun     |     1 | Priya > Arjun
         Karan |     2 | Priya > Arjun > Karan
         Leela |     2 | Priya > Arjun > Leela
     Sneha     |     1 | Priya > Sneha
         Manoj |     2 | Priya > Sneha > Manoj
(6 rows)
```

Rules: the recursion must **terminate** (a `WHERE i < 5` bound, or a tree that ends). On data with **cycles** (A manages B manages A) it never ends unless you track visited nodes, or use `UNION` (not `UNION ALL`) so duplicate rows stop the recursion. Typical uses: org charts, category trees, bill of materials, graph reachability (doc 00, graphs).

(`repeat()` exists in PostgreSQL and MySQL; SQLite has no equivalent function and SQL Server calls it `REPLICATE`. `||` concatenates in PostgreSQL, SQLite and Oracle.)

## 11.3.10 Window Functions

A **window function** computes a value for each row using a set of **related rows (the window)**, **without collapsing them**. Compare with `GROUP BY`, which returns one row per group.

```text
 function(...) OVER (
     PARTITION BY col        -- split rows into independent groups (optional)
     ORDER BY col            -- order inside each partition (needed for ranking, running totals)
     frame                   -- which rows around the current one to include (optional)
 )
```

| Family | Functions | Use |
| --- | --- | --- |
| **Ranking** | `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE(n)` | Top-N per group, percentiles |
| **Value / offset** | `LAG(x)`, `LEAD(x)`, `FIRST_VALUE(x)`, `LAST_VALUE(x)` | Compare with previous or next row |
| **Aggregate as window** | `SUM(x)`, `AVG(x)`, `COUNT(x)`, ... `OVER (...)` | Running totals, moving averages, share of total |

### Ranking and ties

Karan and Leela earn the same. `ROW_NUMBER` gives distinct numbers (arbitrary among ties unless you add a tie-breaker); `RANK` gives ties the same rank and **skips** the next ones; `DENSE_RANK` gives ties the same rank **without gaps**:

```sql
SELECT name, dept, salary,
       ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, name) AS row_num,
       RANK()       OVER (PARTITION BY dept ORDER BY salary DESC)       AS rank,
       DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC)       AS dense_rank
FROM employees
ORDER BY dept, salary DESC, name;
```

Result:

```text
 name  | dept  | salary | row_num | rank | dense_rank
-------+-------+--------+---------+------+------------
 Arjun | Eng   | 200000 |       1 |    1 |          1
 Karan | Eng   | 150000 |       2 |    2 |          2
 Leela | Eng   | 150000 |       3 |    2 |          2
 Priya | Exec  | 300000 |       1 |    1 |          1
 Sneha | Sales | 180000 |       1 |    1 |          1
 Manoj | Sales | 120000 |       2 |    2 |          2
(6 rows)
```

### Window vs GROUP BY

The department average appears next to each employee; no rows are collapsed:

```sql
SELECT name, dept, salary,
       ROUND(AVG(salary) OVER (PARTITION BY dept), 2)          AS dept_avg,
       ROUND(salary - AVG(salary) OVER (PARTITION BY dept), 2) AS diff_from_avg
FROM employees
ORDER BY dept, name;
```

Result:

```text
 name  | dept  | salary | dept_avg  | diff_from_avg
-------+-------+--------+-----------+---------------
 Arjun | Eng   | 200000 | 166666.67 |      33333.33
 Karan | Eng   | 150000 | 166666.67 |     -16666.67
 Leela | Eng   | 150000 | 166666.67 |     -16666.67
 Priya | Exec  | 300000 | 300000.00 |          0.00
 Manoj | Sales | 120000 | 150000.00 |     -30000.00
 Sneha | Sales | 180000 | 150000.00 |      30000.00
(6 rows)
```

### Running totals and frames

With `ORDER BY` and no explicit frame, the aggregate covers **all rows from the start of the partition up to the current row** (more precisely, `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which also includes rows tied with the current one):

```sql
WITH daily AS (
    SELECT o.ordered_at, SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders AS o
    JOIN order_items AS oi ON oi.order_id = o.id
    WHERE o.status <> 'CANCELLED'
    GROUP BY o.ordered_at
)
SELECT ordered_at,
       revenue,
       SUM(revenue) OVER (ORDER BY ordered_at) AS running_total
FROM daily
ORDER BY ordered_at;
```

Result:

```text
 ordered_at | revenue  | running_total
------------+----------+---------------
 2026-04-02 |  5497.00 |       5497.00
 2026-05-11 | 15999.00 |      21496.00
 2026-05-20 |  5998.00 |      27494.00
 2026-06-15 |  7097.00 |      34591.00
 2026-07-04 |  2997.00 |      37588.00
 2026-07-19 | 20998.00 |      58586.00
 2026-08-30 |  2599.00 |      61185.00
(7 rows)
```

An explicit **frame** (`ROWS BETWEEN 1 PRECEDING AND CURRENT ROW`) gives a moving average over the current and previous row:

```sql
WITH daily AS (
    SELECT o.ordered_at, SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders AS o
    JOIN order_items AS oi ON oi.order_id = o.id
    WHERE o.status <> 'CANCELLED'
    GROUP BY o.ordered_at
)
SELECT ordered_at,
       revenue,
       ROUND(AVG(revenue) OVER (
           ORDER BY ordered_at
           ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
       ), 2) AS avg_last_two
FROM daily
ORDER BY ordered_at;
```

Result:

```text
 ordered_at | revenue  | avg_last_two
------------+----------+--------------
 2026-04-02 |  5497.00 |      5497.00
 2026-05-11 | 15999.00 |     10748.00
 2026-05-20 |  5998.00 |     10998.50
 2026-06-15 |  7097.00 |      6547.50
 2026-07-04 |  2997.00 |      5047.00
 2026-07-19 | 20998.00 |     11997.50
 2026-08-30 |  2599.00 |     11798.50
(7 rows)
```

### LAG and LEAD

Look at the previous row of the same customer. The first order of each customer has no previous row, so the result is NULL. Subtracting two dates gives a number of days in PostgreSQL:

```sql
SELECT customer_id,
       id AS order_id,
       ordered_at,
       LAG(ordered_at) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS previous_order,
       ordered_at - LAG(ordered_at) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS days_since
FROM orders
ORDER BY customer_id, ordered_at;
```

Result:

```text
 customer_id | order_id | ordered_at | previous_order | days_since
-------------+----------+------------+----------------+------------
           1 |        1 | 2026-04-02 | NULL           |       NULL
           1 |        2 | 2026-05-11 | 2026-04-02     |         39
           1 |        6 | 2026-07-04 | 2026-05-11     |         54
           2 |        3 | 2026-05-20 | NULL           |       NULL
           2 |        7 | 2026-07-19 | 2026-05-20     |         60
           3 |        4 | 2026-06-01 | NULL           |       NULL
           3 |        5 | 2026-06-15 | 2026-06-01     |         14
           4 |        8 | 2026-08-30 | NULL           |       NULL
(8 rows)
```

### Top-N per group

The classic pattern: rank inside each group in a subquery, then filter on the rank (window functions cannot be used directly in `WHERE`). Here, each customer's most recent order:

```sql
SELECT customer_id, id AS order_id, ordered_at, status
FROM (
    SELECT o.*,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC) AS rn
    FROM orders AS o
) AS ranked
WHERE rn = 1
ORDER BY customer_id;
```

Result:

```text
 customer_id | order_id | ordered_at | status
-------------+----------+------------+---------
           1 |        6 | 2026-07-04 | PENDING
           2 |        7 | 2026-07-19 | SHIPPED
           3 |        5 | 2026-06-15 | SHIPPED
           4 |        8 | 2026-08-30 | PAID
(4 rows)
```

### NTILE

`NTILE(3)` splits the ordered rows into three buckets of (nearly) equal size:

```sql
SELECT name, price,
       NTILE(3) OVER (ORDER BY price) AS bucket
FROM products
ORDER BY price;
```

Result:

```text
 name                | price    | bucket
---------------------+----------+--------
 Wireless Mouse      |   999.00 |      1
 USB-C Hub           |  1799.00 |      1
 Webcam              |  2599.00 |      2
 Mechanical Keyboard |  3499.00 |      2
 Headphones          |  4999.00 |      3
 27-inch Monitor     | 15999.00 |      3
(6 rows)
```

## 11.3.11 Views

A **view** is a named, stored query. It stores **no data** (a *materialized* view does store the result and must be refreshed). Views hide complex joins, give a stable interface, and can restrict which columns a role may see.

```sql
CREATE VIEW customer_spend AS
SELECT c.id, c.name, COALESCE(SUM(oi.quantity * oi.unit_price), 0.00) AS spent
FROM customers AS c
LEFT JOIN orders      AS o  ON o.customer_id = c.id AND o.status <> 'CANCELLED'
LEFT JOIN order_items AS oi ON oi.order_id = o.id
GROUP BY c.id, c.name;

SELECT * FROM customer_spend ORDER BY spent DESC, id;
```

Result:

```text
 id | name        | spent
----+-------------+----------
  2 | Ravi Iyer   | 26996.00
  1 | Asha Rao    | 24493.00
  3 | Meera Nair  |  7097.00
  4 | Kabir Shah  |  2599.00
  5 | Divya Menon |     0.00
(5 rows)
```

## 11.3.12 Integer Division and Other Small Traps

```sql
SELECT 7 / 2 AS int_division, 7 / 2.0 AS decimal_division, 7 % 2 AS remainder;
```

Result:

```text
 int_division | decimal_division   | remainder
--------------+--------------------+-----------
            3 | 3.5000000000000000 |         1
(1 row)
```

`7 / 2` is **integer division** in PostgreSQL (and SQLite, SQL Server): it returns 3. Make one operand a decimal (`7 / 2.0`) to get 3.5. MySQL's `/` returns a decimal and uses `DIV` for integer division.

## 11.3.13 Common Mistakes

| Mistake | Consequence | Fix |
| --- | --- | --- |
| `SELECT *` in application code | Extra data, brittle, no covering index | List needed columns |
| `UPDATE` / `DELETE` without `WHERE` | Every row changed | `SELECT` first; use a transaction |
| `= NULL` | Always UNKNOWN: matches nothing | `IS NULL` |
| `NOT IN (subquery with NULLs)` | Returns no rows | `NOT EXISTS` |
| Filter on the right table in `WHERE` after a `LEFT JOIN` | Outer join becomes inner | Put the condition in `ON` |
| Counting after a one-to-many join | Inflated counts and sums | `COUNT(DISTINCT ...)`, pre-aggregate |
| Missing join condition | Accidental cross join ($\lvert R\rvert\cdot\lvert S\rvert$ rows) | Always write `ON` |
| `ORDER BY` missing or not unique | Unstable page contents | Order by a unique tie-breaker |
| Function on an indexed column in `WHERE` (`WHERE lower(email) = ...`, `WHERE date(ts) = ...`) | Index cannot be used | Compare the raw column, or create an expression index (doc 12) |
| Deep `OFFSET` pagination | Slow, inconsistent | Keyset pagination |
| Building SQL by string concatenation | **SQL injection** | Parameterized queries (11.4) |
| One query per row in a loop ("N+1") | N round trips | One query with a `JOIN` or `IN` |
| Floating-point money | Rounding errors | `NUMERIC` |

## 11.3.14 Reading a Query: A Method

1. Find `FROM` and the joins: which rows are being combined, and is the join one-to-one or one-to-many?
2. Apply `WHERE` mentally: which rows survive?
3. Is there `GROUP BY`? What is one output row now?
4. Apply `HAVING`, then the `SELECT` expressions and windows, then `DISTINCT`, `ORDER BY`, `LIMIT`.

## 11.3.15 SQL Dialect Differences

SQL is standardized, but every database adds its own syntax. The portable core (`SELECT`, `JOIN`, `GROUP BY`, CTEs, window functions) works in all the major ones.

| Feature | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server | Oracle |
| --- | --- | --- | --- | --- | --- |
| Limit rows | `LIMIT n OFFSET m` | `LIMIT n OFFSET m` | `LIMIT n OFFSET m` | `TOP n` or `OFFSET m ROWS FETCH NEXT n ROWS ONLY` | `FETCH FIRST n ROWS ONLY` (12c+) |
| Auto id | `GENERATED ... AS IDENTITY` (or `SERIAL`) | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (rowid alias) | `IDENTITY(1,1)` | `GENERATED ... AS IDENTITY` (12c+) |
| String concat | `\|\|` | `CONCAT()` (`\|\|` is logical OR by default) | `\|\|` | `+` or `CONCAT()` | `\|\|` |
| Upsert | `ON CONFLICT` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT` | `MERGE` | `MERGE` |
| Return changed rows | `RETURNING` | not in MySQL (MariaDB: `INSERT`/`DELETE` only) | `RETURNING` (3.35+) | `OUTPUT` | `RETURNING ... INTO` |
| Boolean type | `BOOLEAN` | `TINYINT(1)` alias | integers 0/1 | `BIT` | none in SQL tables (until 23ai) |
| NULL order in `ORDER BY ... ASC` | **last** | first | first | first | last |
| Identifier quoting | `"name"` | `` `name` `` | `"name"` | `[name]` | `"name"` |
| `7 / 2` | 3 | 3.5000 | 3 | 3 | 3.5 |
| Text `=` comparison | case-sensitive | usually case-insensitive (collation) | case-sensitive | usually case-insensitive (collation) | case-sensitive |
| Parameter placeholder (drivers) | `$1`, `$2` | `?` | `?`, `?1`, `:name` | `@name` | `:name` |

This is why an ORM or query builder (doc 10, Builder) can help portability, and why you should test on the database you deploy.

---

# 11.4 Talking to a Database From Code

(An addition to the roadmap: you will write this code in every backend.)

## 11.4.1 Parameterized Queries and SQL Injection

**SQL injection** happens when user input becomes part of the SQL **text**. The database cannot tell your SQL from the attacker's.

```text
 query = "SELECT id FROM customers WHERE email = '" + input + "'"
 input = x' OR '1'='1        →   SELECT id FROM customers WHERE email = 'x' OR '1'='1'
                                  (matches every row)
 input = x'; DROP TABLE customers; --   (some drivers allow several statements at once)
```

The fix is **parameterized (prepared) queries**: the SQL text with placeholders is sent separately from the values, so values are **never parsed as SQL**. Escaping by hand is error-prone; use parameters everywhere (doc 18).

**Python** (`sqlite3` from the standard library; PostgreSQL drivers such as `psycopg` use the same idea with `%s` placeholders). This runs as shown:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.executescript("""
    CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE);
    INSERT INTO customers (name, email) VALUES ('Asha Rao', 'asha@example.com'), ('Ravi Iyer', 'ravi@example.com');
""")

user_input = "x' OR '1'='1"                                   # a malicious "email"

# WRONG: input becomes part of the SQL text
unsafe_sql = f"SELECT id, name FROM customers WHERE email = '{user_input}'"
print("unsafe :", conn.execute(unsafe_sql).fetchall())        # every customer leaks

# RIGHT: the value is sent separately and is never interpreted as SQL
print("safe   :", conn.execute("SELECT id, name FROM customers WHERE email = ?", (user_input,)).fetchall())   # []
print("normal :", conn.execute("SELECT id, name FROM customers WHERE email = ?", ("asha@example.com",)).fetchall())

# A transaction: `with conn` commits on success and rolls back if an exception escapes
try:
    with conn:
        conn.execute("INSERT INTO customers (name, email) VALUES (?, ?)", ("New One", "new@example.com"))
        conn.execute("INSERT INTO customers (name, email) VALUES (?, ?)", ("Dup", "new@example.com"))   # violates UNIQUE
except sqlite3.IntegrityError as e:
    print("rolled back:", e)
print("rows now:", conn.execute("SELECT COUNT(*) FROM customers").fetchone()[0])    # 2: the first insert was undone
```

Parameters can only stand for **values**. Table names, column names and sort directions cannot be parameters; if they come from users, validate them against a whitelist (doc 10, query builder note).

**Node.js** (`pg` for PostgreSQL; illustrative, needs a running server and `npm install pg`):

```js
const { Pool } = require("pg");
const pool = new Pool({ connectionString: process.env.DATABASE_URL, max: 10 });   // a connection pool

async function findCustomer(email) {
  const { rows } = await pool.query(
    "SELECT id, name FROM customers WHERE email = $1",   // $1 is the placeholder
    [email]                                              // values travel separately
  );
  return rows[0] ?? null;
}
```

**C#** (ADO.NET with Npgsql; illustrative):

```csharp
await using var conn = new NpgsqlConnection(connectionString);
await conn.OpenAsync();

await using var cmd = new NpgsqlCommand("SELECT id, name FROM customers WHERE email = @email", conn);
cmd.Parameters.AddWithValue("email", email);                    // typed parameter, never concatenated

await using var reader = await cmd.ExecuteReaderAsync();
while (await reader.ReadAsync())
    Console.WriteLine($"{reader.GetInt32(0)} {reader.GetString(1)}");

// With Dapper:  var c = await conn.QuerySingleOrDefaultAsync<Customer>(
//                   "SELECT id, name FROM customers WHERE email = @email", new { email });
```

**C** (the SQLite C API; this compiles and runs with `gcc app.c -lsqlite3`). It shows what every driver does underneath: **prepare** once, **bind** values, **step** through rows, **finalize**:

```c
#include <sqlite3.h>
#include <stdio.h>

int main(void) {
    sqlite3 *db = NULL;
    if (sqlite3_open(":memory:", &db) != SQLITE_OK) {
        fprintf(stderr, "open failed: %s\n", sqlite3_errmsg(db));
        return 1;
    }

    char *err = NULL;
    const char *setup =
        "CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE);"
        "INSERT INTO customers (name, email) VALUES ('Asha Rao', 'asha@example.com'), ('Ravi Iyer', 'ravi@example.com');";
    if (sqlite3_exec(db, setup, NULL, NULL, &err) != SQLITE_OK) {
        fprintf(stderr, "setup failed: %s\n", err);
        sqlite3_free(err);
        sqlite3_close(db);
        return 1;
    }

    sqlite3_stmt *stmt = NULL;
    if (sqlite3_prepare_v2(db, "SELECT id, name FROM customers WHERE email = ?1", -1, &stmt, NULL) != SQLITE_OK) {
        fprintf(stderr, "prepare failed: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }
    sqlite3_bind_text(stmt, 1, "ravi@example.com", -1, SQLITE_STATIC);    // value bound separately from the SQL

    while (sqlite3_step(stmt) == SQLITE_ROW) {                            // one call per result row
        printf("%d %s\n", sqlite3_column_int(stmt, 0), (const char *)sqlite3_column_text(stmt, 1));
    }

    sqlite3_finalize(stmt);                                               // release the statement
    sqlite3_close(db);                                                    // release the connection
    return 0;
}
```

**C++**: the same API with RAII so cleanup can never be forgotten (doc 00, doc 08):

```cpp
#include <sqlite3.h>
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>

using Db   = std::unique_ptr<sqlite3, decltype(&sqlite3_close)>;
using Stmt = std::unique_ptr<sqlite3_stmt, decltype(&sqlite3_finalize)>;

Db openDb(const char* path) {
    sqlite3* raw = nullptr;
    if (sqlite3_open(path, &raw) != SQLITE_OK) {
        std::string msg = raw ? sqlite3_errmsg(raw) : "out of memory";
        sqlite3_close(raw);
        throw std::runtime_error("open failed: " + msg);
    }
    return Db(raw, &sqlite3_close);                       // closed automatically
}

Stmt prepare(sqlite3* db, const char* sql) {
    sqlite3_stmt* raw = nullptr;
    if (sqlite3_prepare_v2(db, sql, -1, &raw, nullptr) != SQLITE_OK)
        throw std::runtime_error(std::string("prepare failed: ") + sqlite3_errmsg(db));
    return Stmt(raw, &sqlite3_finalize);                  // finalized automatically
}

int main() {
    Db db = openDb(":memory:");
    char* err = nullptr;
    if (sqlite3_exec(db.get(),
            "CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT, email TEXT UNIQUE);"
            "INSERT INTO customers (name, email) VALUES ('Asha Rao', 'asha@example.com'), ('Ravi Iyer', 'ravi@example.com');",
            nullptr, nullptr, &err) != SQLITE_OK) {
        std::string msg = err; sqlite3_free(err);
        throw std::runtime_error(msg);
    }

    Stmt stmt = prepare(db.get(), "SELECT id, name FROM customers WHERE email = ?1");
    sqlite3_bind_text(stmt.get(), 1, "ravi@example.com", -1, SQLITE_STATIC);
    while (sqlite3_step(stmt.get()) == SQLITE_ROW)
        std::cout << sqlite3_column_int(stmt.get(), 0) << " "
                  << reinterpret_cast<const char*>(sqlite3_column_text(stmt.get(), 1)) << "\n";
}
```

## 11.4.2 Practical Rules

- **Always parameterize.** No exceptions for "trusted" input.
- **Use a connection pool** and size it from concurrency, not from guesswork (Little's Law, doc 07).
- **Select only the columns you need**, and add `LIMIT` to anything user-facing.
- **Avoid N+1 queries:** fetch related rows with one `JOIN` or `WHERE id IN (...)`.
- **Set timeouts** on queries and connections (doc 36).
- **Never log full SQL with values** for sensitive data.
- An **ORM** (Prisma, TypeORM, Sequelize, Entity Framework, SQLAlchemy, Hibernate) maps rows to objects. It saves boilerplate but can hide inefficient queries (N+1, `SELECT *`). Learn the SQL it generates.

---

# Key Takeaways

- A **DBMS** manages data safely (concurrency, atomicity, durability, integrity, indexing). An **RDBMS** stores data in **tables** (rows and columns) linked by **keys** and is queried with **SQL**.
- A **candidate key** is a minimal unique column set; the **primary key** is the chosen one; a **foreign key** points to another table's key and enforces **referential integrity**. Many-to-many relationships need a **junction table**.
- **Constraints** (`NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`) make the database reject invalid data no matter what the application does. PostgreSQL does not index foreign keys for you.
- **NULL means unknown**: comparisons with NULL are UNKNOWN, `WHERE` keeps only TRUE rows, and `NOT IN` with a NULL returns nothing. Use `IS NULL`, `IS DISTINCT FROM` and `NOT EXISTS`.
- Know the **logical order**: `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`.
- **JOIN** types differ in which unmatched rows survive. Filters on the outer-joined table belong in `ON`; one-to-many joins **fan out** and inflate counts.
- **CTEs** structure complex queries; **recursive CTEs** walk hierarchies. **Window functions** add per-row computations (rank, running total, previous row) without collapsing rows.
- Use **keyset pagination** instead of deep `OFFSET`, keep money in `NUMERIC`, and **always use parameterized queries** to prevent SQL injection.
