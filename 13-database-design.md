# 13 - Database Design

A database that answers queries quickly but stores contradictory data is worse than useless. This document covers the two things that keep stored data **correct**:

1. **Schema design**: how to split data into tables so that every fact is stored once (**normalization**), when to break that rule on purpose (**denormalization**), and how to model one-to-one, one-to-many and many-to-many relationships.
2. **Transactions**: how groups of statements are executed as one unit that either fully happens or does not happen at all, and the four guarantees that make this reliable (**ACID**).

Depends on: doc 11 (keys, constraints, SQL, junction tables) and doc 12 (pages, indexes, buffer pool, why writes cost more with more indexes).

> **How the examples were checked.** Every SQL statement and result in this document ran on **PostgreSQL 18**, shown as a real `psql`-style session where a transcript is needed. The normalization analysis tool is a Python program whose output is shown unchanged. The transaction code for Python, JavaScript (Node's built-in SQLite), C++ and C was compiled/run against SQLite, including two-connection isolation tests and a process-crash durability test; PostgreSQL-specific features (deferred constraints, transactional DDL, materialized views, `FOR UPDATE`) are demonstrated on PostgreSQL. The C# and Node `pg` snippets are illustrative (they need a running server).

---

# 13.1 Normalization

## 13.1.1 The Problem: Redundancy Causes Anomalies

Suppose we store orders in one wide table, because that is how the data looks on an invoice:

```sql
CREATE TABLE orders_flat (
    order_id      INTEGER,
    customer_id   INTEGER,
    customer_name TEXT,
    customer_city TEXT,
    product_id    INTEGER,
    product_name  TEXT,
    unit_price    NUMERIC(10,2),
    quantity      INTEGER,
    PRIMARY KEY (order_id, product_id)
);
INSERT INTO orders_flat VALUES
    (1, 1, 'Asha Rao',   'Bengaluru', 10, 'Mechanical Keyboard',  3499.00, 1),
    (1, 1, 'Asha Rao',   'Bengaluru', 11, 'Wireless Mouse',        999.00, 2),
    (2, 1, 'Asha Rao',   'Bengaluru', 11, 'Wireless Mouse',        999.00, 1),
    (3, 2, 'Ravi Iyer',  'Chennai',   12, '27-inch Monitor',     15999.00, 1),
    (3, 2, 'Ravi Iyer',  'Chennai',   11, 'Wireless Mouse',        999.00, 3);
```

```sql
SELECT * FROM orders_flat ORDER BY order_id, product_id;
```

Result:

```text
 order_id | customer_id | customer_name | customer_city | product_id | product_name        | unit_price | quantity
----------+-------------+---------------+---------------+------------+---------------------+------------+----------
        1 |           1 | Asha Rao      | Bengaluru     |         10 | Mechanical Keyboard |    3499.00 |        1
        1 |           1 | Asha Rao      | Bengaluru     |         11 | Wireless Mouse      |     999.00 |        2
        2 |           1 | Asha Rao      | Bengaluru     |         11 | Wireless Mouse      |     999.00 |        1
        3 |           2 | Ravi Iyer     | Chennai       |         11 | Wireless Mouse      |     999.00 |        3
        3 |           2 | Ravi Iyer     | Chennai       |         12 | 27-inch Monitor     |   15999.00 |        1
(5 rows)
```

Customer and product details are **repeated** in every row that mentions them. Repetition (redundancy) is not just wasted space: it creates three kinds of **anomalies**, each demonstrated below (every demo runs inside a transaction that is rolled back, so the data above stays as it is).

**Update anomaly.** One fact is stored in several places; updating only some of them leaves the database contradicting itself. Asha moves to Hyderabad, but the statement only touches one of her rows:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE orders_flat SET customer_city = 'Hyderabad' WHERE order_id = 1 AND product_id = 10;
UPDATE 1
demo=# SELECT DISTINCT customer_name, customer_city FROM orders_flat WHERE customer_id = 1 ORDER BY customer_city;
 customer_name | customer_city
---------------+---------------
 Asha Rao      | Bengaluru
 Asha Rao      | Hyderabad
(2 rows)
demo=# ROLLBACK;
ROLLBACK
```

Now the database says Asha lives in two cities. Nothing in the schema can say which is right.

**Delete anomaly.** Deleting one fact destroys another. Deleting order 3 (to remove Ravi's order) also deletes the **only** record of the 27-inch Monitor and its price:

```text
demo=# BEGIN;
BEGIN
demo=# DELETE FROM orders_flat WHERE order_id = 3;
DELETE 2
demo=# SELECT COUNT(*) AS rows_about_monitor FROM orders_flat WHERE product_id = 12;
 rows_about_monitor
--------------------
                  0
(1 row)
demo=# ROLLBACK;
ROLLBACK
```

**Insert anomaly.** A fact cannot be recorded without an unrelated one. A new product (Webcam) cannot be added until someone orders it, because the primary key requires an `order_id`:

```text
demo=# INSERT INTO orders_flat (product_id, product_name, unit_price) VALUES (13, 'Webcam', 2599.00);
ERROR:  null value in column "order_id" of relation "orders_flat" violates not-null constraint
DETAIL:  Failing row contains (null, null, null, null, 13, Webcam, 2599.00, null).
```

All three have the same root cause: **one table stores facts about several different things** (customers, products, orders, order lines). Normalization is the systematic way to separate them.

## 13.1.2 Functional Dependencies

The mathematical tool behind normalization is the **functional dependency (FD)**. For attribute sets $X$ and $Y$ of a relation $R$:

$$X \rightarrow Y \quad\Longleftrightarrow\quad \forall\, t_1, t_2 \in R:\ \ t_1[X] = t_2[X] \ \Rightarrow\ t_1[Y] = t_2[Y]$$

Read it as "$X$ determines $Y$": any two rows that agree on $X$ must agree on $Y$. Examples in `orders_flat`:

- $\text{customer\_id} \rightarrow \text{customer\_name},\ \text{customer\_city}$ (a customer id identifies exactly one name and city)
- $\text{product\_id} \rightarrow \text{product\_name},\ \text{unit\_price}$
- $\{\text{order\_id},\ \text{product\_id}\} \rightarrow \text{quantity}$

FDs are facts about the **meaning** of the data (business rules), not about the rows currently stored. You must decide them from the real world: "can two customers share a `customer_id`? no".

A **key** is exactly an FD to everything. $K$ is a **superkey** of $R(A_1,\dots,A_n)$ when $K \rightarrow A_1 \dots A_n$, and a **candidate key** when no proper subset of $K$ is also a superkey. An attribute that belongs to some candidate key is called **prime**; the others are **non-prime**.

**Inference rules** (Armstrong's axioms) let you derive new FDs from known ones:

| Rule | Statement |
| --- | --- |
| Reflexivity | If $Y \subseteq X$ then $X \rightarrow Y$ |
| Augmentation | If $X \rightarrow Y$ then $XZ \rightarrow YZ$ |
| Transitivity | If $X \rightarrow Y$ and $Y \rightarrow Z$ then $X \rightarrow Z$ |

The **closure** $X^{+}$ is the set of all attributes determined by $X$. It is computed by starting with $X$ and repeatedly adding the right-hand side of any FD whose left-hand side is already contained. $K$ is a superkey exactly when $K^{+}$ is all attributes. This program implements closure, finds candidate keys, determines the highest normal form, and performs a decomposition; it is used with the examples throughout this section:

```python
from itertools import combinations

def closure(attrs, fds):
    """X+ : every attribute functionally determined by X, using Armstrong's rules repeatedly."""
    result = set(attrs)
    changed = True
    while changed:
        changed = False
        for lhs, rhs in fds:
            if set(lhs) <= result and not set(rhs) <= result:
                result |= set(rhs)
                changed = True
    return result

def candidate_keys(attributes, fds):
    """Minimal attribute sets whose closure is every attribute."""
    attributes, keys = set(attributes), []
    for size in range(1, len(attributes) + 1):
        for combo in combinations(sorted(attributes), size):
            if any(set(k) <= set(combo) for k in keys):
                continue                                   # contains a smaller key: not minimal
            if closure(combo, fds) == attributes:
                keys.append(combo)
    return keys

def highest_normal_form(attributes, fds):
    attributes = set(attributes)
    keys = candidate_keys(attributes, fds)
    prime = set().union(*map(set, keys))                   # attributes that belong to some candidate key
    # 2NF violation: a NON-prime attribute depends on a proper subset of a candidate key
    second = any(
        (closure(sub, fds) - set(sub)) - prime
        for k in keys for n in range(1, len(k)) for sub in combinations(k, n)
    )
    third = bcnf = False
    for lhs, rhs in fds:
        for a in set(rhs) - set(lhs):                      # nontrivial part of X -> Y
            if closure(lhs, fds) == attributes:
                continue                                   # X is a superkey: always allowed
            bcnf = True                                    # X is not a superkey: BCNF violated
            if a not in prime:
                third = True                               # ...and A is non-prime: 3NF violated too
    if second:
        level = "1NF"
    elif third:
        level = "2NF"
    elif bcnf:
        level = "3NF"
    else:
        level = "BCNF"
    return keys, level

def lossless(r1, r2, fds):
    """Binary decomposition is lossless iff (R1 ∩ R2) -> R1 or (R1 ∩ R2) -> R2."""
    common = set(r1) & set(r2)
    c = closure(common, fds)
    return set(r1) <= c or set(r2) <= c

def bcnf_decompose(attributes, fds):
    """Repeatedly split any relation that has a violating dependency X -> (more attributes), X not a key."""
    todo, done = [set(attributes)], []
    while todo:
        r = todo.pop()
        split = None
        for n in range(1, len(r)):
            for x in combinations(sorted(r), n):
                cx = closure(x, fds) & r
                if cx != set(x) and cx != r:               # X determines something extra but is not a key of r
                    split = (set(x), cx)
                    break
            if split:
                break
        if not split:
            done.append(sorted(r))
            continue
        x, cx = split
        todo += [cx, (r - cx) | x]
    return sorted(done)

examples = {
    "orders_flat": (
        ["order_id", "customer_id", "customer_name", "customer_city", "product_id", "product_name", "unit_price", "quantity"],
        [(["order_id"], ["customer_id"]),
         (["customer_id"], ["customer_name", "customer_city"]),
         (["product_id"], ["product_name", "unit_price"]),
         (["order_id", "product_id"], ["quantity"])],
    ),
    "employees_t": (
        ["emp_id", "emp_name", "dept_id", "dept_name", "dept_location"],
        [(["emp_id"], ["emp_name", "dept_id"]), (["dept_id"], ["dept_name", "dept_location"])],
    ),
    "enrollment": (
        ["student", "course", "instructor"],
        [(["student", "course"], ["instructor"]), (["instructor"], ["course"])],
    ),
    "departments": (["dept_id", "dept_name", "dept_location"], [(["dept_id"], ["dept_name", "dept_location"])]),
}

for name, (attrs, fds) in examples.items():
    keys, level = highest_normal_form(attrs, fds)
    print(f"{name:12} candidate keys {keys}  ->  highest normal form: {level}")

print()
print("closure of {order_id} in orders_flat:", sorted(closure(["order_id"], examples["orders_flat"][1])))

print("\nBCNF decomposition of enrollment:", bcnf_decompose(*examples["enrollment"]))
print("BCNF decomposition of orders_flat:")
for part in bcnf_decompose(*examples["orders_flat"]):
    print("   ", part)

print("\nIs (parcel,carrier) + (carrier,hub) lossless given parcel -> carrier?",
      lossless(["parcel", "carrier"], ["carrier", "hub"], [(["parcel"], ["carrier"])]))
print("Is (parcel,carrier) + (parcel,hub)   lossless given parcel -> carrier?",
      lossless(["parcel", "carrier"], ["parcel", "hub"], [(["parcel"], ["carrier"])]))
```

Output:

```text
orders_flat  candidate keys [('order_id', 'product_id')]  ->  highest normal form: 1NF
employees_t  candidate keys [('emp_id',)]  ->  highest normal form: 2NF
enrollment   candidate keys [('course', 'student'), ('instructor', 'student')]  ->  highest normal form: 3NF
departments  candidate keys [('dept_id',)]  ->  highest normal form: BCNF

closure of {order_id} in orders_flat: ['customer_city', 'customer_id', 'customer_name', 'order_id']

BCNF decomposition of enrollment: [['course', 'instructor'], ['instructor', 'student']]
BCNF decomposition of orders_flat:
    ['customer_city', 'customer_id', 'customer_name']
    ['customer_id', 'order_id']
    ['order_id', 'product_id', 'quantity']
    ['product_id', 'product_name', 'unit_price']

Is (parcel,carrier) + (carrier,hub) lossless given parcel -> carrier? False
Is (parcel,carrier) + (parcel,hub)   lossless given parcel -> carrier? True
```

## 13.1.3 First Normal Form (1NF)

A table is in **1NF** when:

- every column holds a single **atomic** value (no lists, no repeating groups, no nested rows),
- there is no meaningful ordering of rows or columns,
- every row is uniquely identifiable (there is a key).

**Violation:** several phone numbers packed into one text cell.

```sql
CREATE TABLE contacts_bad (id INTEGER PRIMARY KEY, name TEXT NOT NULL, phones TEXT);
INSERT INTO contacts_bad VALUES (1, 'Asha', '9820011111,9820022222'), (2, 'Ravi', '7820011111');
```

Looking for who owns the number `820011111`:

```sql
SELECT name FROM contacts_bad WHERE phones LIKE '%820011111%';
```

Result:

```text
 name
------
 Asha
 Ravi
(2 rows)
```

Both match, because `LIKE` finds the digits *inside* `9820011111` and `7820011111`: nobody actually has that number. A packed list also cannot be constrained (no uniqueness, no foreign key), cannot be indexed usefully and cannot be updated without rewriting the whole string.

The same mistake in column form is a **repeating group**: `phone1`, `phone2`, `phone3`. It caps the count, wastes space, and forces you to search three columns.

**Fix:** one row per value, in a child table.

```sql
CREATE TABLE contacts (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE contact_phones (
    contact_id INTEGER NOT NULL REFERENCES contacts (id),
    phone      TEXT    NOT NULL,
    PRIMARY KEY (contact_id, phone)
);
INSERT INTO contacts VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO contact_phones VALUES (1, '9820011111'), (1, '9820022222'), (2, '7820011111');
```

```sql
SELECT c.name FROM contacts AS c JOIN contact_phones AS p ON p.contact_id = c.id WHERE p.phone = '820011111';
```

Result:

```text
 name
------
(0 rows)
```

```sql
SELECT c.name FROM contacts AS c JOIN contact_phones AS p ON p.contact_id = c.id WHERE p.phone = '9820011111';
```

Result:

```text
 name
------
 Asha
(1 row)
```

An exact match now finds exactly the right people, a composite primary key prevents duplicate numbers per contact, and any number of phones is allowed.

(PostgreSQL arrays and `JSONB` columns store several values in one column on purpose. That is a deliberate design choice for data you will never query or constrain by individual element; it is not normalized.)

## 13.1.4 Second Normal Form (2NF)

A table is in **2NF** when it is in 1NF and **no non-prime attribute depends on only part of a candidate key** (no *partial dependency*). This only matters for **composite** keys.

In `orders_flat` the key is $\{\text{order\_id},\ \text{product\_id}\}$ but:

- $\text{product\_id} \rightarrow \text{product\_name},\ \text{unit\_price}$ depends on **half** the key,
- $\text{order\_id} \rightarrow \text{customer\_id},\ \dots$ depends on the **other half**.

Only `quantity` depends on the whole key. The partial dependencies are why product data repeats for every order of that product.

**Fix:** move each partially-dependent group into a table keyed by the part it depends on.

```sql
CREATE TABLE customers_n (
    customer_id   INTEGER PRIMARY KEY,
    customer_name TEXT NOT NULL,
    customer_city TEXT
);
CREATE TABLE products_n (
    product_id   INTEGER PRIMARY KEY,
    product_name TEXT NOT NULL,
    unit_price   NUMERIC(10,2) NOT NULL
);
CREATE TABLE orders_n (
    order_id    INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers_n (customer_id)
);
CREATE TABLE order_items_n (
    order_id   INTEGER NOT NULL REFERENCES orders_n (order_id),
    product_id INTEGER NOT NULL REFERENCES products_n (product_id),
    quantity   INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, product_id)
);
INSERT INTO customers_n  SELECT DISTINCT customer_id, customer_name, customer_city FROM orders_flat;
INSERT INTO products_n   SELECT DISTINCT product_id, product_name, unit_price FROM orders_flat;
INSERT INTO orders_n     SELECT DISTINCT order_id, customer_id FROM orders_flat;
INSERT INTO order_items_n SELECT order_id, product_id, quantity FROM orders_flat;
```

Each product now appears once:

```sql
SELECT * FROM products_n ORDER BY product_id;
```

Result:

```text
 product_id | product_name        | unit_price
------------+---------------------+------------
         10 | Mechanical Keyboard |    3499.00
         11 | Wireless Mouse      |     999.00
         12 | 27-inch Monitor     |   15999.00
(3 rows)
```

**Check the decomposition lost nothing.** Joining the four tables back together must give exactly the original rows (no row missing, none invented):

```sql
WITH rebuilt AS (
    SELECT o.order_id, o.customer_id, c.customer_name, c.customer_city,
           p.product_id, p.product_name, p.unit_price, oi.quantity
    FROM order_items_n AS oi
    JOIN orders_n      AS o ON o.order_id    = oi.order_id
    JOIN customers_n   AS c ON c.customer_id = o.customer_id
    JOIN products_n    AS p ON p.product_id  = oi.product_id
)
SELECT (SELECT COUNT(*) FROM (SELECT * FROM orders_flat EXCEPT SELECT * FROM rebuilt) AS x) AS lost_rows,
       (SELECT COUNT(*) FROM (SELECT * FROM rebuilt EXCEPT SELECT * FROM orders_flat) AS y) AS invented_rows;
```

Result:

```text
 lost_rows | invented_rows
-----------+---------------
         0 |             0
(1 row)
```

The anomalies are gone. A change of city is a single-row update, and a product can exist without orders:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE customers_n SET customer_city = 'Hyderabad' WHERE customer_id = 1;
UPDATE 1
demo=# SELECT DISTINCT c.customer_name, c.customer_city FROM orders_n AS o JOIN customers_n AS c USING (customer_id) WHERE c.customer_id = 1;
 customer_name | customer_city
---------------+---------------
 Asha Rao      | Hyderabad
(1 row)
demo=# ROLLBACK;
ROLLBACK
```

```text
demo=# INSERT INTO products_n VALUES (13, 'Webcam', 2599.00);
INSERT 0 1
demo=# SELECT product_id, product_name FROM products_n ORDER BY product_id;
 product_id | product_name
------------+---------------------
         10 | Mechanical Keyboard
         11 | Wireless Mouse
         12 | 27-inch Monitor
         13 | Webcam
(4 rows)
```

(Here each product has one current price. Real shops also keep the price **actually charged** on each order line, because prices change over time: that is a different fact, "price at the time of sale", and storing it in `order_items` is correct, not redundancy. That is why the doc 11 schema has `unit_price` in `order_items`.)

## 13.1.5 Third Normal Form (3NF)

A table is in **3NF** when it is in 2NF and **no non-prime attribute depends on another non-prime attribute** (no *transitive dependency*). Equivalently, for every nontrivial FD $X \rightarrow A$, either $X$ is a superkey **or** $A$ is prime.

`employees_t` has key `emp_id` and a chain $\text{emp\_id} \rightarrow \text{dept\_id} \rightarrow \text{dept\_name},\ \text{dept\_location}$:

```sql
SELECT * FROM employees_t ORDER BY emp_id;
```

Result:

```text
 emp_id | emp_name | dept_id | dept_name   | dept_location
--------+----------+---------+-------------+---------------
      1 | Priya    |      10 | Engineering | Bengaluru
      2 | Arjun    |      10 | Engineering | Bengaluru
      3 | Sneha    |      20 | Sales       | Mumbai
      4 | Karan    |      10 | Engineering | Bengaluru
(4 rows)
```

The department's name and location repeat for every employee. Renaming a department means updating many rows (update anomaly), and a department with no employees cannot be stored (insert anomaly).

**Fix:** separate the entity that the non-key attribute describes.

```sql
CREATE TABLE departments (
    dept_id       INTEGER PRIMARY KEY,
    dept_name     TEXT NOT NULL,
    dept_location TEXT NOT NULL
);
CREATE TABLE employees_3nf (
    emp_id   INTEGER PRIMARY KEY,
    emp_name TEXT NOT NULL,
    dept_id  INTEGER NOT NULL REFERENCES departments (dept_id)
);
INSERT INTO departments SELECT DISTINCT dept_id, dept_name, dept_location FROM employees_t;
INSERT INTO employees_3nf SELECT emp_id, emp_name, dept_id FROM employees_t;
```

```sql
SELECT * FROM departments ORDER BY dept_id;
```

Result:

```text
 dept_id | dept_name   | dept_location
---------+-------------+---------------
      10 | Engineering | Bengaluru
      20 | Sales       | Mumbai
(2 rows)
```

A compact way to remember 1NF–3NF (a classic mnemonic):

> Every non-key attribute must depend on **the key** (1NF), **the whole key** (2NF), and **nothing but the key** (3NF), so help me Codd.

## 13.1.6 Boyce–Codd Normal Form (BCNF)

**BCNF** is a slightly stricter 3NF: for **every** nontrivial FD $X \rightarrow Y$, $X$ must be a **superkey**. (3NF additionally lets $Y$ be a prime attribute; BCNF does not.) The difference only appears when a table has overlapping candidate keys.

Example: a student takes courses; each course may be taught by several instructors, but **each instructor teaches only one course**.

- $\{\text{student},\ \text{course}\} \rightarrow \text{instructor}$ (a student has one instructor per course)
- $\text{instructor} \rightarrow \text{course}$ (an instructor teaches one course)

Candidate keys: $\{\text{student},\ \text{course}\}$ and $\{\text{student},\ \text{instructor}\}$. Since `course` is prime, the FD $\text{instructor}\rightarrow\text{course}$ is allowed in 3NF, but its left side `instructor` is not a superkey, so it violates BCNF (the program in 13.1.2 confirms: highest normal form 3NF).

The primary key cannot stop contradictory data:

```sql
CREATE TABLE enrollment (
    student    TEXT NOT NULL,
    course     TEXT NOT NULL,
    instructor TEXT NOT NULL,
    PRIMARY KEY (student, course)
);
INSERT INTO enrollment VALUES
    ('Asha',  'Databases', 'Dr. Rao'),
    ('Ravi',  'Databases', 'Dr. Rao'),
    ('Asha',  'Networks',  'Dr. Iyer'),
    ('Meera', 'Networks',  'Dr. Iyer');
```

```text
demo=# BEGIN;
BEGIN
demo=# INSERT INTO enrollment VALUES ('Kabir', 'Networks', 'Dr. Rao');
INSERT 0 1
demo=# SELECT instructor, COUNT(DISTINCT course) AS courses_taught FROM enrollment GROUP BY instructor ORDER BY instructor;
 instructor | courses_taught
------------+----------------
 Dr. Iyer   |              1
 Dr. Rao    |              2
(2 rows)
demo=# ROLLBACK;
ROLLBACK
```

`Dr. Rao` now teaches two courses, which the business rule forbids, yet every constraint was satisfied.

**BCNF decomposition:** split on the violating dependency. The relation `instructors` states each instructor's course exactly once, and the key now enforces the rule:

```sql
CREATE TABLE instructors (
    instructor TEXT PRIMARY KEY,
    course     TEXT NOT NULL
);
CREATE TABLE student_instructor (
    student    TEXT NOT NULL,
    instructor TEXT NOT NULL REFERENCES instructors (instructor),
    PRIMARY KEY (student, instructor)
);
INSERT INTO instructors SELECT DISTINCT instructor, course FROM enrollment;
INSERT INTO student_instructor SELECT student, instructor FROM enrollment;
```

```text
demo=# INSERT INTO instructors VALUES ('Dr. Rao', 'Networks');
ERROR:  duplicate key value violates unique constraint "instructors_pkey"
DETAIL:  Key (instructor)=(Dr. Rao) already exists.
```

**The catch.** The original rule $\{\text{student},\ \text{course}\} \rightarrow \text{instructor}$ ("a student has only one instructor per course") can no longer be checked by a key or by a simple constraint, because those columns are now in different tables. BCNF decomposition may be unable to preserve every dependency; 3NF decomposition can always preserve them. In practice **3NF is the design target**, and you go to BCNF when the extra anomalies matter more than the lost constraint.

## 13.1.7 Normal Forms at a Glance

| Form | Requirement | Removes | Fix |
| --- | --- | --- | --- |
| **1NF** | Atomic values, a key, no repeating groups | Lists in cells, `phone1/phone2` columns | Child table, one row per value |
| **2NF** | 1NF + no partial dependency on a composite key | Data about "half the key" repeated | Separate table per partially dependent group |
| **3NF** | 2NF + no transitive dependency | Non-key attributes determining other non-key attributes | Separate table for the determining attribute |
| **BCNF** | Every determinant is a superkey | Remaining anomalies with overlapping candidate keys | Decompose on the violating FD |

## 13.1.8 Decomposition Must Be Safe

Splitting a table is only correct if it is **lossless** (joining the parts reproduces exactly the original) and, ideally, **dependency-preserving** (every FD can still be enforced within one table).

**Lossless-join test** for splitting $R$ into $R_1$ and $R_2$:

$$R_1 \cap R_2 \rightarrow R_1 \quad\text{or}\quad R_1 \cap R_2 \rightarrow R_2$$

In words: the columns the two parts share must be a **key of at least one part**. Here is a decomposition that violates it. A `shipments` table records the parcels, carrier and hub:

```sql
CREATE TABLE shipments (parcel TEXT, carrier TEXT, hub TEXT);
INSERT INTO shipments VALUES ('P1', 'FastEx', 'Pune'), ('P2', 'FastEx', 'Delhi');
```

A carrier can use several hubs, so `carrier` is not a key of anything. Splitting into `(parcel, carrier)` and `(carrier, hub)` and joining back **invents rows**:

```sql
WITH a AS (SELECT DISTINCT parcel, carrier FROM shipments),
     b AS (SELECT DISTINCT carrier, hub    FROM shipments)
SELECT a.parcel, a.carrier, b.hub
FROM a JOIN b USING (carrier)
ORDER BY a.parcel, b.hub;
```

Result:

```text
 parcel | carrier | hub
--------+---------+-------
 P1     | FastEx  | Delhi
 P1     | FastEx  | Pune
 P2     | FastEx  | Delhi
 P2     | FastEx  | Pune
(4 rows)
```

`P1` appears to pass through `Delhi` and `P2` through `Pune`: **false facts** created by a bad split. The last two lines of the program output in 13.1.2 show the same result from the rule: splitting on `carrier` is lossy, while splitting on the key `parcel` is lossless.

Always split on a **key relationship**: the shared columns must become the primary key of one of the new tables, and the other table references it with a foreign key.

## 13.1.9 Higher Normal Forms (brief)

- **4NF** removes *multi-valued dependencies*: a table that independently records a person's skills and a person's languages as `(person, skill, language)` forces every skill × language combination. Split into `(person, skill)` and `(person, language)`.
- **5NF** removes *join dependencies* that are not implied by keys.

Both are rare in practice. Designing to **3NF/BCNF** removes essentially all anomalies seen in real systems.

## 13.1.10 A Normalization Procedure

1. List the **entities** (nouns: customer, product, order) and their attributes.
2. Write the **functional dependencies** from the business rules. This is the part that needs thought.
3. Choose a **primary key** for each entity (doc 11: prefer a surrogate key and keep natural identifiers `UNIQUE`).
4. Check each table against 1NF → 2NF → 3NF/BCNF and decompose violations, using foreign keys to connect the parts.
5. Verify the decomposition is lossless.
6. Add constraints (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys with deliberate `ON DELETE` actions) so the database itself enforces the design.
7. Add indexes for the queries you actually run (doc 12), including on foreign keys.

## 13.1.11 Denormalization

**Denormalization** means deliberately storing some data redundantly to make reads faster or simpler, **after** normalizing. It trades **write complexity and the risk of inconsistency** for **read speed**.

Why normalized designs can be slow to read: every question that spans entities needs **joins**, and joins cost CPU, memory and page reads (doc 12). At large scale, or in distributed systems where the data lives on different servers (doc 15), a join may be very expensive or impossible.

| Technique | Example | Cost |
| --- | --- | --- |
| **Duplicate a column** | Store `customer_name` on `orders` to avoid a join when listing orders | Must update every copy when the source changes |
| **Derived / aggregate column** | `orders.total`, `posts.like_count`, `customers.order_count` | Must be kept in sync on every change (triggers, application code, or a job) |
| **Summary table / materialized view** | Pre-computed daily revenue per product | Stale until refreshed |
| **Pre-joined table** | A flattened "order report" table for analytics | Large, redundant, rebuilt periodically |
| **Embed related data** | A JSON column or document holding order lines inside the order | Hard to query or constrain individual parts |

A **materialized view** stores the result of a query and is refreshed on demand. It is stale between refreshes, which this session shows. (`customer_totals` is built over the decomposed tables from 13.1.4.)

```text
demo=# CREATE MATERIALIZED VIEW customer_totals AS
demo-# SELECT c.customer_id, c.customer_name, SUM(oi.quantity * p.unit_price) AS total
demo-# FROM customers_n AS c
demo-# JOIN orders_n      AS o  ON o.customer_id = c.customer_id
demo-# JOIN order_items_n AS oi ON oi.order_id   = o.order_id
demo-# JOIN products_n    AS p  ON p.product_id  = oi.product_id
demo-# GROUP BY c.customer_id, c.customer_name;
CREATE MATERIALIZED VIEW
demo=# SELECT * FROM customer_totals ORDER BY customer_id;
 customer_id | customer_name | total
-------------+---------------+----------
           1 | Asha Rao      |  6496.00
           2 | Ravi Iyer     | 18996.00
(2 rows)
demo=# BEGIN;
BEGIN
demo=# INSERT INTO order_items_n VALUES (2, 12, 1);
INSERT 0 1
demo=# SELECT * FROM customer_totals ORDER BY customer_id;
 customer_id | customer_name | total
-------------+---------------+----------
           1 | Asha Rao      |  6496.00
           2 | Ravi Iyer     | 18996.00
(2 rows)
demo=# REFRESH MATERIALIZED VIEW customer_totals;
REFRESH MATERIALIZED VIEW
demo=# SELECT * FROM customer_totals ORDER BY customer_id;
 customer_id | customer_name | total
-------------+---------------+----------
           1 | Asha Rao      | 22495.00
           2 | Ravi Iyer     | 18996.00
(2 rows)
demo=# ROLLBACK;
ROLLBACK
```

After inserting a new order line, the view still showed Asha's old total (6496.00) until `REFRESH MATERIALIZED VIEW` re-ran the query (22495.00). The read of the view itself is a trivial table scan; the cost of the join and aggregation was paid once, at refresh time.

**Rules of thumb**

- **Normalize first, denormalize with evidence** (a measured slow query that an index or a better query cannot fix).
- Choose **one source of truth** and treat every copy as a cache that must be updated, with a clear mechanism: a database trigger, a transaction that updates both places, or a background job. (Updating two places in **one transaction** is exactly what 13.3 enables.)
- Denormalize **read-heavy, rarely-changing** data (names, categories, counters). Avoid duplicating data that changes often.
- Keep history correct: a snapshot taken on purpose ("price at the time of the order") is not a denormalization problem; it is a different fact.
- Analytical systems (data warehouses) denormalize heavily by design (star schemas); transactional systems stay mostly normalized.

---

# 13.2 Designing Relationships

A relationship's **cardinality** tells you where the foreign key goes and what constraints you need. (Foreign key mechanics and `ON DELETE` actions are in doc 11.2.)

## 13.2.1 One-to-One (1:1)

One row in A relates to **at most one** row in B, and vice versa. Implement with a foreign key that is also **unique**. The cleanest way is to make the child's **primary key** the foreign key: the child's row *is* the parent's extension.

```sql
CREATE TABLE app_users (
    id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);
CREATE TABLE user_profiles (
    user_id    INTEGER PRIMARY KEY REFERENCES app_users (id) ON DELETE CASCADE,
    bio        TEXT,
    avatar_url TEXT
);
INSERT INTO app_users (email) VALUES ('asha@example.com'), ('ravi@example.com');
INSERT INTO user_profiles (user_id, bio) VALUES (1, 'Backend developer');
```

The database now refuses a second profile for the same user and a profile for a non-existent user:

```text
demo=# INSERT INTO user_profiles (user_id, bio) VALUES (1, 'A second profile for user 1');
ERROR:  duplicate key value violates unique constraint "user_profiles_pkey"
DETAIL:  Key (user_id)=(1) already exists.
demo=# INSERT INTO user_profiles (user_id, bio) VALUES (99, 'Profile of a user that does not exist');
ERROR:  insert or update on table "user_profiles" violates foreign key constraint "user_profiles_user_id_fkey"
DETAIL:  Key (user_id)=(99) is not present in table "app_users".
demo=# SELECT u.email, p.bio FROM app_users AS u LEFT JOIN user_profiles AS p ON p.user_id = u.id ORDER BY u.id;
 email            | bio
------------------+-------------------
 asha@example.com | Backend developer
 ravi@example.com | NULL
(2 rows)
```

When to use 1:1 (otherwise just put the columns in one table):

- **Rarely used, large columns** (a biography, a settings blob) kept apart so ordinary queries read narrower rows and more rows fit per page (doc 12).
- **Optional data** that exists only for some rows, avoiding many NULLs.
- **Different access rules or lifecycles** (sensitive details with stricter permissions).
- A **supertype/subtype** structure: `employees` plus `managers` sharing the same id.

## 13.2.2 One-to-Many (1:N)

The most common relationship: one customer, many orders. Put the foreign key on the **"many"** side (`orders.customer_id`). Decide two things:

| Question | Choice | How |
| --- | --- | --- |
| Must every child have a parent? | **Mandatory** | `customer_id ... NOT NULL` |
| | **Optional** | Nullable foreign key (`employees.manager_id`: the top manager has none) |
| What happens to children when the parent is deleted? | Block / delete them / detach them | `RESTRICT` / `CASCADE` / `SET NULL` (doc 11.2.4) |

Also **index the foreign key column** (doc 12.2.10): joins from parent to children and deletes of a parent depend on it.

## 13.2.3 Many-to-Many (M:N)

A student can take many courses and a course has many students. A relational table cannot hold a list of foreign keys in one column (that would break 1NF, 13.1.3), so the relationship becomes its own table with **two foreign keys**, called a **junction** (associative, bridge or link) table.

```sql
CREATE TABLE students (
    id   INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);
CREATE TABLE courses (
    id    INTEGER PRIMARY KEY,
    title TEXT NOT NULL
);
CREATE TABLE enrollments (
    student_id  INTEGER NOT NULL REFERENCES students (id) ON DELETE CASCADE,
    course_id   INTEGER NOT NULL REFERENCES courses  (id) ON DELETE CASCADE,
    enrolled_on DATE    NOT NULL DEFAULT CURRENT_DATE,
    grade       TEXT,
    PRIMARY KEY (student_id, course_id)
);
INSERT INTO students VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Meera');
INSERT INTO courses  VALUES (101, 'Databases'), (102, 'Networks'), (103, 'Compilers');
INSERT INTO enrollments (student_id, course_id, enrolled_on, grade) VALUES
    (1, 101, '2026-01-10', 'A'), (1, 102, '2026-01-10', 'B'),
    (2, 101, '2026-01-12', 'B'), (3, 102, '2026-01-15', NULL);
```

Design points:

- The **composite primary key** `(student_id, course_id)` prevents enrolling the same student twice, and its index serves lookups by student. Add an index on `(course_id, student_id)` for lookups the other way round.
- The junction table is where **attributes of the relationship** live: `enrolled_on` and `grade` belong to neither student nor course, but to the *pair*. (In doc 11, `order_items` carries `quantity` and `unit_price` for the same reason.)
- Both foreign keys usually use `ON DELETE CASCADE`: an enrollment is meaningless without its student or course.
- If other tables must reference a specific enrollment, give it its own surrogate `id` and keep `UNIQUE (student_id, course_id)`.

```sql
SELECT s.name AS student, c.title AS course, e.grade
FROM enrollments AS e
JOIN students AS s ON s.id = e.student_id
JOIN courses  AS c ON c.id = e.course_id
ORDER BY s.name, c.title;
```

Result:

```text
 student | course    | grade
---------+-----------+-------
 Asha    | Databases | A
 Asha    | Networks  | B
 Meera   | Networks  | NULL
 Ravi    | Databases | B
(4 rows)
```

```sql
SELECT c.title, COUNT(e.student_id) AS students
FROM courses AS c
LEFT JOIN enrollments AS e ON e.course_id = c.id
GROUP BY c.id, c.title
ORDER BY c.id;
```

Result:

```text
 title     | students
-----------+----------
 Databases |        2
 Networks  |        2
 Compilers |        0
(3 rows)
```

`Compilers` has no students: a `LEFT JOIN` keeps it with a count of 0 (using `COUNT(e.student_id)`, not `COUNT(*)`, as in doc 11.3.6). The primary key rejects duplicates:

```text
demo=# INSERT INTO enrollments (student_id, course_id) VALUES (1, 101);
ERROR:  duplicate key value violates unique constraint "enrollments_pkey"
DETAIL:  Key (student_id, course_id)=(1, 101) already exists.
```

## 13.2.4 Self-Referencing Relationships

A table can reference itself for hierarchies: `employees.manager_id → employees.id`, or `categories.parent_id → categories.id` (an *adjacency list*). It is simple to write and to update, and `WITH RECURSIVE` (doc 11.3.9) can walk it. For read-heavy trees with deep, frequent subtree queries, alternatives store a path (`'/1/4/9/'`) or every ancestor–descendant pair (a *closure table*).

## 13.2.5 Anti-patterns to Avoid

| Anti-pattern | What it looks like | Why it hurts | Instead |
| --- | --- | --- | --- |
| **Comma-separated list** | `tags = 'a,b,c'` | Breaks 1NF: no joins, constraints or indexes on elements | Child or junction table |
| **Repeating columns** | `phone1, phone2, phone3` | Fixed limit, awkward queries | Child table |
| **Polymorphic foreign key** | `comments(target_type, target_id)` pointing at any table | The database cannot enforce the reference | One FK column per target (exactly one non-NULL, with a `CHECK`), or one comments table per target |
| **Entity–attribute–value** | `(entity, attribute, value)` rows for every property | No types or constraints, slow, hard to query | Real columns, or `JSONB` for truly variable data |
| **Missing foreign keys** | "The application will keep it consistent" | Orphan rows appear (bugs, manual edits, concurrent deletes) | Declare the foreign key |
| **Storing derived data without a plan** | `order.total` that nothing keeps up to date | Silent drift | Compute it, or maintain it transactionally (13.1.11) |
| **Floating-point money** | `price REAL` | Rounding errors | `NUMERIC` or integer minor units |

---

# 13.3 Transactions

## 13.3.1 What a Transaction Is

A **transaction** is a sequence of statements treated as **one indivisible unit of work**: either **all** of its changes take effect, or **none** do. The standard example is a money transfer: subtract from one account, add to another. If the system fails between the two statements, money must not vanish.

Without a transaction, a crash after the first `UPDATE` would lose 300. With one, the database guarantees that either both updates are visible, or neither is.

A transaction is also the unit the **concurrency** and **recovery** machinery work with (docs 14 and 49).

## 13.3.2 Transaction Control Statements

| Statement | Meaning |
| --- | --- |
| `BEGIN` (also `START TRANSACTION`) | Start a transaction |
| `COMMIT` | Make all changes permanent and visible to others |
| `ROLLBACK` | Discard all changes made since `BEGIN` |
| `SAVEPOINT name` | Mark a point inside the transaction |
| `ROLLBACK TO SAVEPOINT name` | Undo only the work done after the savepoint; the transaction continues |
| `RELEASE SAVEPOINT name` | Forget the savepoint |

**Autocommit.** Outside an explicit `BEGIN`, every single statement is its own transaction, committed immediately. Inside `BEGIN ... COMMIT`, nothing is permanent until `COMMIT`. (Some drivers and MySQL clients have an `autocommit` setting that turns the first statement into an implicit `BEGIN`; always check what your driver does.)

All sessions below use this table:

```sql
CREATE TABLE accounts (
    id      INTEGER PRIMARY KEY,
    owner   TEXT    NOT NULL,
    balance NUMERIC(12,2) NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1, 'Asha', 1000.00), (2, 'Ravi', 500.00);
```

### Commit

Both updates succeed, so both become permanent together:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE accounts SET balance = balance - 300 WHERE id = 1;
UPDATE 1
demo=# UPDATE accounts SET balance = balance + 300 WHERE id = 2;
UPDATE 1
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |  700.00
  2 | Ravi  |  800.00
(2 rows)
demo=# COMMIT;
COMMIT
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |  700.00
  2 | Ravi  |  800.00
(2 rows)
```

### Rollback

Changes are visible **inside** the transaction that made them, and disappear on rollback:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE accounts SET balance = 0;
UPDATE 2
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |    0.00
  2 | Ravi  |    0.00
(2 rows)
demo=# ROLLBACK;
ROLLBACK
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |  700.00
  2 | Ravi  |  800.00
(2 rows)
```

### A failure in the middle

The first update succeeds, the second violates the `CHECK (balance >= 0)` constraint. Nothing persists, even the update that had already succeeded:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE accounts SET balance = balance + 5000 WHERE id = 2;
UPDATE 1
demo=# UPDATE accounts SET balance = balance - 5000 WHERE id = 1;
ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
DETAIL:  Failing row contains (1, Asha, -4300.00).
demo=# UPDATE accounts SET balance = balance + 1 WHERE id = 2;
ERROR:  current transaction is aborted, commands ignored until end of transaction block
demo=# COMMIT;
ROLLBACK
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |  700.00
  2 | Ravi  |  800.00
(2 rows)
```

Two PostgreSQL details visible here:

- After an error, the transaction is **aborted**: every later statement is refused with "current transaction is aborted" until the transaction ends. Even a `COMMIT` is turned into a `ROLLBACK`. (MySQL, by contrast, lets the transaction continue after a failed statement; code that relies on either behavior is not portable.)
- The money on both accounts is exactly as before: the **+5000** to Ravi, which succeeded, was undone.

### Savepoints

A savepoint lets you undo part of a transaction without abandoning the rest:

```text
demo=# BEGIN;
BEGIN
demo=# UPDATE accounts SET balance = balance + 10 WHERE id = 1;
UPDATE 1
demo=# SAVEPOINT before_risky;
SAVEPOINT
demo=# UPDATE accounts SET balance = balance - 99999 WHERE id = 2;
ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
DETAIL:  Failing row contains (2, Ravi, -99199.00).
demo=# ROLLBACK TO SAVEPOINT before_risky;
ROLLBACK
demo=# UPDATE accounts SET balance = balance + 20 WHERE id = 2;
UPDATE 1
demo=# COMMIT;
COMMIT
demo=# SELECT * FROM accounts ORDER BY id;
 id | owner | balance
----+-------+---------
  1 | Asha  |  710.00
  2 | Ravi  |  820.00
(2 rows)
```

The `+10` before the savepoint and the `+20` after it were kept; the failed step in between was undone. ORMs use savepoints to implement "nested transactions".

### DDL in transactions

In PostgreSQL even **schema changes are transactional**, so a migration can be all-or-nothing:

```text
demo=# BEGIN;
BEGIN
demo=# CREATE TABLE scratch (x INTEGER);
CREATE TABLE
demo=# SELECT to_regclass('scratch') AS exists_inside_tx;
 exists_inside_tx
------------------
 scratch
(1 row)
demo=# ROLLBACK;
ROLLBACK
demo=# SELECT to_regclass('scratch') AS exists_after_rollback;
 exists_after_rollback
-----------------------
 NULL
(1 row)
```

MySQL and Oracle commit implicitly when they execute DDL (`CREATE`, `ALTER`, `DROP`), so a failed migration there can leave the schema half-changed.

## 13.3.3 The Lifecycle of a Transaction

```text
                        ┌──────────────────────────────────────────────┐
                        │                                              ▼
 BEGIN ──► ACTIVE ──► PARTIALLY COMMITTED ──► COMMITTED ─────────► (terminated)
              │           (last statement done;                         ▲
              │            log being flushed)                           │
              │                    │                                    │
              └──► FAILED ◄────────┘                                    │
                   (error, constraint violation, deadlock, crash)       │
                      │                                                 │
                      └──► ABORTED  (all changes undone) ───────────────┘
```

| State | Meaning |
| --- | --- |
| **Active** | Executing statements. Changes exist only in this transaction's view |
| **Partially committed** | The final statement has run; the system is making the commit durable (flushing the log) |
| **Committed** | Durable and visible to others. It can no longer be undone by the database |
| **Failed** | An error occurred (constraint, deadlock, killed connection, crash) so normal execution cannot continue |
| **Aborted** | All changes have been **rolled back**; the database is as it was before `BEGIN`. The application may retry |

Rollback needs the old values: databases keep them in an **undo log** (InnoDB, Oracle) or as the **previous row versions** that MVCC retains (PostgreSQL, doc 12.1.4 and 14). After a crash, the **write-ahead log** tells recovery which transactions had committed (replay them) and which had not (undo them), covered in ACID durability (13.4.4).

## 13.3.4 Transactions in Application Code

The rule is the same in every language: **begin, do the work, commit; on any error, roll back and rethrow.** Never leave a transaction open when an exception escapes.

**Python** (`sqlite3`; this runs). `transfer` shows the shape; the output is from the full demo program, which also tests isolation and durability in 13.4:

```python
import os
import sqlite3
import subprocess
import sys
import tempfile

path = os.path.join(tempfile.mkdtemp(), "bank.db")

def connect(**kw):
    # isolation_level=None: Python does not open transactions behind our back; we send BEGIN/COMMIT ourselves
    return sqlite3.connect(path, isolation_level=None, **kw)

setup = connect()
setup.execute("PRAGMA journal_mode=WAL")                 # readers and the writer do not block each other
setup.executescript("""
    CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance INTEGER NOT NULL CHECK (balance >= 0));
    INSERT INTO accounts VALUES (1, 'Asha', 1000), (2, 'Ravi', 500);
""")

def balances(conn):
    return dict(conn.execute("SELECT owner, balance FROM accounts ORDER BY id"))

# ---------------------------------------------------------------- ATOMICITY
def transfer(conn, src, dst, amount):
    conn.execute("BEGIN")
    try:
        conn.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", (amount, src))
        conn.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", (amount, dst))
        conn.execute("COMMIT")
    except Exception:
        conn.execute("ROLLBACK")                         # undo EVERYTHING done since BEGIN
        raise

print("== Atomicity ==")
transfer(setup, 1, 2, 300)
print("after a good transfer :", balances(setup))
try:
    transfer(setup, 1, 2, 5000)                          # the debit violates CHECK (balance >= 0)
except sqlite3.IntegrityError as e:
    print("failed transfer       :", e)
print("after the failed one  :", balances(setup), "(unchanged)")

# ---------------------------------------------------------------- ISOLATION
print("\n== Isolation ==")
a, b = connect(timeout=0.1), connect(timeout=0.1)
a.execute("BEGIN")
a.execute("UPDATE accounts SET balance = 0 WHERE id = 1")
print("A sees its own change :", balances(a)["Asha"])
print("B sees (no dirty read):", balances(b)["Asha"])
try:
    b.execute("UPDATE accounts SET balance = 1 WHERE id = 1")
except sqlite3.OperationalError as e:
    print("B tries to write      :", e, "(A holds the write lock)")
a.execute("ROLLBACK")

b.execute("BEGIN")
print("B starts a transaction and reads:", balances(b)["Ravi"])
a.execute("UPDATE accounts SET balance = balance + 1 WHERE id = 2")    # A commits a change in autocommit mode
print("A committed a change; B still sees:", balances(b)["Ravi"], "(its snapshot)")
b.execute("COMMIT")
print("B after its transaction ends sees :", balances(b)["Ravi"])

# ---------------------------------------------------------------- LOST UPDATE
print("\n== Lost update ==")
setup.execute("UPDATE accounts SET balance = 1000 WHERE id = 1")

# Read-modify-write in application memory, two clients interleaved:
bal_a = a.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()[0]    # A reads 1000
bal_b = b.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()[0]    # B reads 1000
a.execute("UPDATE accounts SET balance = ? WHERE id = 1", (bal_a - 100,))       # A writes 900
b.execute("UPDATE accounts SET balance = ? WHERE id = 1", (bal_b - 200,))       # B writes 800 (A's change is lost)
print("withdraw 100 and 200 from 1000 using read-then-write ->", balances(setup)["Asha"], "(should be 700)")

setup.execute("UPDATE accounts SET balance = 1000 WHERE id = 1")
a.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")           # the database does the arithmetic
b.execute("UPDATE accounts SET balance = balance - 200 WHERE id = 1")
print("same withdrawals as single atomic UPDATEs               ->", balances(setup)["Asha"])

# ---------------------------------------------------------------- DURABILITY
print("\n== Durability ==")
child = """
import os, sqlite3, sys
conn = sqlite3.connect({path!r}, isolation_level=None)
conn.execute("BEGIN")
conn.execute("INSERT INTO accounts VALUES ({id}, '{owner}', 1)")
{commit}
os._exit(0)          # the process dies abruptly: no cleanup, no close()
"""
subprocess.run([sys.executable, "-c", child.format(path=path, id=10, owner="uncommitted", commit="")])
subprocess.run([sys.executable, "-c", child.format(path=path, id=11, owner="committed", commit='conn.execute("COMMIT")')])
fresh = connect()
print("rows after both processes crashed:", sorted(r[0] for r in fresh.execute("SELECT owner FROM accounts WHERE id >= 10")))
```

Output:

```text
== Atomicity ==
after a good transfer : {'Asha': 700, 'Ravi': 800}
failed transfer       : CHECK constraint failed: balance >= 0
after the failed one  : {'Asha': 700, 'Ravi': 800} (unchanged)

== Isolation ==
A sees its own change : 0
B sees (no dirty read): 700
B tries to write      : database is locked (A holds the write lock)
B starts a transaction and reads: 800
A committed a change; B still sees: 800 (its snapshot)
B after its transaction ends sees : 801

== Lost update ==
withdraw 100 and 200 from 1000 using read-then-write -> 800 (should be 700)
same withdrawals as single atomic UPDATEs               -> 700

== Durability ==
rows after both processes crashed: ['committed']
```

**JavaScript**: a helper that wraps any function in a transaction (Node's built-in SQLite, experimental, so it runs without installing anything):

```js
// Node 22+: built-in SQLite (experimental). Production services use a driver such as `pg` (shown in the document).
const { DatabaseSync } = require("node:sqlite");

const db = new DatabaseSync(":memory:");
db.exec(`
  CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance INTEGER NOT NULL CHECK (balance >= 0));
  INSERT INTO accounts VALUES (1, 'Asha', 1000), (2, 'Ravi', 500);
`);

const balances = () => Object.fromEntries(db.prepare("SELECT owner, balance FROM accounts ORDER BY id").all().map((r) => [r.owner, r.balance]));

// A reusable "run this function inside a transaction" helper: commit on success, roll back on ANY error.
function inTransaction(fn) {
  db.exec("BEGIN");
  try {
    const result = fn();
    db.exec("COMMIT");
    return result;
  } catch (err) {
    db.exec("ROLLBACK");
    throw err;
  }
}

function transfer(from, to, amount) {
  inTransaction(() => {
    const debit  = db.prepare("UPDATE accounts SET balance = balance - ? WHERE id = ?");
    const credit = db.prepare("UPDATE accounts SET balance = balance + ? WHERE id = ?");
    debit.run(amount, from);
    credit.run(amount, to);
  });
}

transfer(1, 2, 300);
console.log("after good transfer :", balances());

try {
  transfer(1, 2, 5000);
} catch (e) {
  console.log("failed transfer     :", e.message);
}
console.log("after failed one    :", balances());
```

Output:

```text
after good transfer : { Asha: 700, Ravi: 800 }
failed transfer     : CHECK constraint failed: balance >= 0
after failed one    : { Asha: 700, Ravi: 800 }
```

With a real PostgreSQL server in Node.js using the `pg` package, a transaction must run on **one checked-out connection**, not on the pool (each `pool.query` call may use a different connection). Illustrative:

```js
const { Pool } = require("pg");
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function transfer(from, to, amount) {
  const client = await pool.connect();                  // one connection for the whole transaction
  try {
    await client.query("BEGIN");
    await client.query("UPDATE accounts SET balance = balance - $1 WHERE id = $2", [amount, from]);
    await client.query("UPDATE accounts SET balance = balance + $1 WHERE id = $2", [amount, to]);
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();                                   // always give the connection back
  }
}
```

**C++** (RAII, doc 08): the destructor rolls back unless `commit()` was reached, so an exception cannot leave a transaction open:

```cpp
#include <sqlite3.h>
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>

using Db = std::unique_ptr<sqlite3, decltype(&sqlite3_close)>;

void exec(sqlite3* db, const std::string& sql) {
    char* err = nullptr;
    if (sqlite3_exec(db, sql.c_str(), nullptr, nullptr, &err) != SQLITE_OK) {
        std::string msg = err ? err : "unknown error";
        sqlite3_free(err);
        throw std::runtime_error(msg);
    }
}

// RAII transaction: unless commit() is called, the destructor rolls back.
// That makes "an exception leaves the scope" automatically mean "undo everything".
class Transaction {
    sqlite3* db_;
    bool done_ = false;
public:
    explicit Transaction(sqlite3* db) : db_(db) { exec(db_, "BEGIN"); }
    Transaction(const Transaction&) = delete;
    Transaction& operator=(const Transaction&) = delete;
    void commit()   { exec(db_, "COMMIT"); done_ = true; }
    ~Transaction() { if (!done_) sqlite3_exec(db_, "ROLLBACK", nullptr, nullptr, nullptr); }   // destructors must not throw
};

void printBalances(sqlite3* db) {
    sqlite3_stmt* stmt = nullptr;
    sqlite3_prepare_v2(db, "SELECT owner, balance FROM accounts ORDER BY id", -1, &stmt, nullptr);
    while (sqlite3_step(stmt) == SQLITE_ROW)
        std::cout << "  " << reinterpret_cast<const char*>(sqlite3_column_text(stmt, 0)) << " = " << sqlite3_column_int(stmt, 1) << "\n";
    sqlite3_finalize(stmt);
}

void transfer(sqlite3* db, int from, int to, int amount) {
    Transaction tx(db);                                                    // BEGIN
    exec(db, "UPDATE accounts SET balance = balance - " + std::to_string(amount) + " WHERE id = " + std::to_string(from));
    exec(db, "UPDATE accounts SET balance = balance + " + std::to_string(amount) + " WHERE id = " + std::to_string(to));
    tx.commit();                                                           // reached only if both statements succeeded
}                                                                          // an exception above => ~Transaction => ROLLBACK

int main() {
    sqlite3* raw = nullptr;
    sqlite3_open(":memory:", &raw);
    Db db(raw, &sqlite3_close);
    exec(db.get(), "CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance INTEGER NOT NULL CHECK (balance >= 0));"
                   "INSERT INTO accounts VALUES (1, 'Asha', 1000), (2, 'Ravi', 500);");

    transfer(db.get(), 1, 2, 300);
    std::cout << "after good transfer:\n";
    printBalances(db.get());

    try {
        transfer(db.get(), 1, 2, 5000);
    } catch (const std::exception& e) {
        std::cout << "failed transfer: " << e.what() << "\n";
    }
    std::cout << "after failed one:\n";
    printBalances(db.get());
}
```

Output:

```text
after good transfer:
  Asha = 700
  Ravi = 800
failed transfer: CHECK constraint failed: balance >= 0
after failed one:
  Asha = 700
  Ravi = 800
```

**C**: no exceptions or destructors, so every call is checked and the rollback path is written by hand (`goto fail` is the conventional C cleanup idiom):

```c
#include <sqlite3.h>
#include <stdio.h>

/* C has no exceptions or destructors: every call's result must be checked, and the ROLLBACK path written by hand. */
static int run(sqlite3 *db, const char *sql) {
    char *err = NULL;
    if (sqlite3_exec(db, sql, NULL, NULL, &err) != SQLITE_OK) {
        printf("  error: %s\n", err);
        sqlite3_free(err);
        return -1;
    }
    return 0;
}

static int transfer(sqlite3 *db, int from, int to, int amount) {
    char sql[160];
    if (run(db, "BEGIN") != 0) return -1;

    snprintf(sql, sizeof sql, "UPDATE accounts SET balance = balance - %d WHERE id = %d", amount, from);
    if (run(db, sql) != 0) goto fail;
    snprintf(sql, sizeof sql, "UPDATE accounts SET balance = balance + %d WHERE id = %d", amount, to);
    if (run(db, sql) != 0) goto fail;

    return run(db, "COMMIT");

fail:
    run(db, "ROLLBACK");           /* undo the first UPDATE if the second one failed */
    return -1;
}

static void show(sqlite3 *db) {
    sqlite3_stmt *st = NULL;
    sqlite3_prepare_v2(db, "SELECT owner, balance FROM accounts ORDER BY id", -1, &st, NULL);
    while (sqlite3_step(st) == SQLITE_ROW)
        printf("  %s = %d\n", (const char *)sqlite3_column_text(st, 0), sqlite3_column_int(st, 1));
    sqlite3_finalize(st);
}

int main(void) {
    sqlite3 *db = NULL;
    sqlite3_open(":memory:", &db);
    run(db, "CREATE TABLE accounts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL, balance INTEGER NOT NULL CHECK (balance >= 0));"
            "INSERT INTO accounts VALUES (1, 'Asha', 1000), (2, 'Ravi', 500);");

    printf("transfer 300: %s\n", transfer(db, 1, 2, 300) == 0 ? "committed" : "rolled back");
    show(db);
    printf("transfer 5000: %s\n", transfer(db, 1, 2, 5000) == 0 ? "committed" : "rolled back");
    show(db);

    sqlite3_close(db);
    return 0;
}
```

Output:

```text
transfer 300: committed
  Asha = 700
  Ravi = 800
  error: CHECK constraint failed: balance >= 0
transfer 5000: rolled back
  Asha = 700
  Ravi = 800
```

**C#** (ADO.NET with Npgsql; illustrative). Disposing a transaction that was not committed rolls it back:

```csharp
await using var conn = new NpgsqlConnection(connectionString);
await conn.OpenAsync();
await using var tx = await conn.BeginTransactionAsync();
try
{
    await using (var debit = new NpgsqlCommand(
        "UPDATE accounts SET balance = balance - @amt WHERE id = @id", conn, tx))
    {
        debit.Parameters.AddWithValue("amt", 300m);
        debit.Parameters.AddWithValue("id", 1);
        await debit.ExecuteNonQueryAsync();
    }
    await using (var credit = new NpgsqlCommand(
        "UPDATE accounts SET balance = balance + @amt WHERE id = @id", conn, tx))
    {
        credit.Parameters.AddWithValue("amt", 300m);
        credit.Parameters.AddWithValue("id", 2);
        await credit.ExecuteNonQueryAsync();
    }
    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

This "do all the changes, then commit or undo everything" is the **Unit of Work** pattern (doc 10), and repositories in a service layer usually share one transaction owned by the service method (doc 17).

## 13.3.5 Rules for Good Transactions

- **Keep them short.** An open transaction can hold locks and prevent old row versions from being cleaned up. Never keep one open while waiting for a user, an HTTP call to another service or a slow computation.
- **Group exactly what must succeed or fail together**, and nothing else.
- **Always handle errors** with a rollback path; **always release** the connection.
- **Be ready to retry.** The database may abort a transaction because of a deadlock or a serialization conflict; the application should retry the **whole** transaction (with a limit and backoff). Retries are safe only if the transaction has no side effects outside the database (doc 17, idempotency).
- **Do not mix side effects with the transaction.** Sending an email before `COMMIT` can send it for a transaction that then rolls back. Records of "things to do after commit" are better stored in the same transaction (the **outbox** pattern, covered in later documents).
- **Multi-database or multi-service work is not covered by a local transaction.** That needs distributed techniques (later documents).

---

# 13.4 ACID

**ACID** is the set of four guarantees that a transactional database makes about transactions: **A**tomicity, **C**onsistency, **I**solation, **D**urability.

## 13.4.1 Atomicity: All or Nothing

A transaction's changes are applied **entirely or not at all**. If any statement fails, or the system crashes mid-way, the partial work is undone. Sections 13.3.2 and 13.3.4 demonstrated this on PostgreSQL and (with real constraint failures) in Python, JavaScript, C++ and C: after the failed transfer, both balances were exactly as before.

**How it is implemented.** The database records enough information to undo uncommitted changes (an undo log, or old row versions kept by MVCC), and on recovery after a crash it rolls back every transaction that had not committed.

## 13.4.2 Consistency: Valid State to Valid State

A transaction takes the database from one **consistent** state to another: all rules hold before it starts and after it commits. The rules are the schema's constraints (types, `NOT NULL`, `UNIQUE`, `CHECK`, foreign keys) plus any invariants the application defines (such as "total money across accounts is unchanged by a transfer").

Be precise about who provides it:

- The database **enforces the declared constraints** and aborts a transaction that would violate them (shown with the `CHECK` constraint above).
- **Invariants that are not declared are the application's responsibility**: the "C" in ACID is only as strong as the rules you define. That is another reason to put rules in constraints rather than only in application code (doc 11.2.3).

Constraints are normally checked at the end of **each statement**. Some can be **deferred** to `COMMIT`, which allows temporary inconsistency inside the transaction as long as the final state is valid, as in inserting a child before its parent:

```sql
CREATE TABLE dparent (id INTEGER PRIMARY KEY);
CREATE TABLE dchild (
    id        INTEGER PRIMARY KEY,
    parent_id INTEGER NOT NULL REFERENCES dparent (id) DEFERRABLE INITIALLY DEFERRED
);
```

```text
demo=# BEGIN;
BEGIN
demo=# INSERT INTO dchild VALUES (1, 10);
INSERT 0 1
demo=# INSERT INTO dparent VALUES (10);
INSERT 0 1
demo=# COMMIT;
COMMIT
demo=# SELECT * FROM dchild;
 id | parent_id
----+-----------
  1 |        10
(1 row)
```

If the rule is still broken at `COMMIT`, the whole transaction fails and is rolled back:

```text
demo=# BEGIN;
BEGIN
demo=# INSERT INTO dchild VALUES (2, 20);
INSERT 0 1
demo=# COMMIT;
ERROR:  insert or update on table "dchild" violates foreign key constraint "dchild_parent_id_fkey"
DETAIL:  Key (parent_id)=(20) is not present in table "dparent".
demo=# SELECT * FROM dchild ORDER BY id;
 id | parent_id
----+-----------
  1 |        10
(1 row)
```

## 13.4.3 Isolation: Concurrent Transactions Do Not Interfere

When many transactions run at the same time, each should behave **as if it ran alone**. The strictest form is **serializability**: the result of running transactions concurrently equals the result of running them one after another in *some* order.

Full isolation is expensive, so databases offer **levels**, each allowing fewer anomalies at a higher cost. First the anomalies:

| Anomaly | What happens | Example |
| --- | --- | --- |
| **Dirty read** | You read another transaction's **uncommitted** change, which may later be rolled back | A sees balance 0 written by B, B rolls back |
| **Non-repeatable read** | You read the same row twice in one transaction and get **different values** because someone committed in between | Balance is 700, then 800 |
| **Phantom read** | You run the same query twice and the **set of rows** changes (rows inserted or deleted by others) | `COUNT(*)` goes from 5 to 6 |
| **Lost update** | Two transactions read the same value, compute from it and both write, so one overwrites the other | Both read 1000; withdraw 100 and 200; final value 800 instead of 700 |
| **Write skew** | Two transactions read overlapping data, make decisions from it and write **different** rows, jointly breaking a rule | Two doctors each go off-call because the other is still on call |

The standard isolation levels and what each allows:

| Level | Dirty read | Non-repeatable read | Phantom |
| --- | --- | --- | --- |
| **Read Uncommitted** | possible | possible | possible |
| **Read Committed** | no | possible | possible |
| **Repeatable Read** | no | no | possible (by the standard) |
| **Serializable** | no | no | no |

Defaults and notes: PostgreSQL, SQL Server and Oracle default to **Read Committed**; MySQL InnoDB defaults to **Repeatable Read**; SQLite is effectively serializable. PostgreSQL treats Read Uncommitted as Read Committed (dirty reads never happen), and its Repeatable Read is snapshot isolation, which also prevents phantoms but still allows write skew. The level is chosen per transaction:

```text
demo=# BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
demo=# SHOW transaction_isolation;
 transaction_isolation
-----------------------
 serializable
(1 row)
demo=# ROLLBACK;
ROLLBACK
```

The default in the PostgreSQL session used here:

```sql
SHOW transaction_isolation;
```

Result:

```text
 transaction_isolation
-----------------------
 read committed
(1 row)
```

Locking, MVCC, deadlocks and how each level is implemented are covered in doc 14. The Python program in 13.3.4 also demonstrates isolation concretely, using two real connections (SQLite in WAL mode); see the "Isolation" section of its output:

- Connection A changes a balance inside a transaction; connection **B still sees the old value** (no dirty read).
- B cannot write the same row while A holds the write lock ("database is locked"). The second connection waits or fails; it does not corrupt anything.
- B starts a transaction and reads 800; A commits a change; **B keeps seeing 800** until its own transaction ends (a stable snapshot, no non-repeatable read).

### Lost update, and how to prevent it

The program's "Lost update" section interleaves two clients that **read the balance into application memory, subtract, and write back**: the result is 800 instead of 700 because the second write overwrites the first. Fixes, from best to most general:

1. **Let the database do the arithmetic atomically:** `UPDATE accounts SET balance = balance - 100 WHERE id = 1` (the program shows the correct 700).
2. **Lock the row you read** so that others wait: `SELECT ... FOR UPDATE` inside the transaction.
3. **Use a higher isolation level** (Repeatable Read / Serializable) and **retry** on serialization failure.
4. **Optimistic concurrency:** keep a `version` column; `UPDATE ... WHERE id = ? AND version = ?` and treat "0 rows updated" as a conflict.

The syntax of option 2, as a PostgreSQL session (it shows the statements; the lock only matters when a second session tries the same row, which waits until this transaction ends):

```text
demo=# BEGIN;
BEGIN
demo=# SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
 balance
---------
  710.00
(1 row)
demo=# UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE 1
demo=# ROLLBACK;
ROLLBACK
```

## 13.4.4 Durability: Committed Means Permanent

Once `COMMIT` returns, the changes survive **any later failure**: process crash, power loss, kernel panic. (A disk that is destroyed needs replication or backups, covered in later documents.)

**How it is implemented: the write-ahead log (WAL).** Updating several data pages in place would be slow (many random writes) and not crash-safe. Instead:

```text
 1. The change is applied to the page in the buffer pool (memory)         ← fast, page is now "dirty"
 2. A compact description of the change is appended to the WAL file       ← sequential write
 3. At COMMIT: the WAL is flushed to disk (fsync)                        ← this is what makes it durable
    ──► only now is "COMMIT" reported to the client
 4. Dirty data pages are written to the data files later, in the background
 crash?  → on restart, replay the WAL: committed changes are redone, uncommitted ones undone
```

**The rule: the log record reaches stable storage before the commit is acknowledged.** Sequential appends to a log are much cheaper than scattered page writes, which is why this design is used by essentially every serious database (PostgreSQL's WAL, InnoDB's redo log, SQL Server's transaction log, SQLite's WAL mode), and it ties into the buffer pool described in 12.1.7: dirty pages can safely stay in memory because the log can rebuild them.

The program in 13.3.4 tests this for real in its "Durability" section: two child processes each insert a row then **die abruptly** (`os._exit`, no cleanup). The process that had committed left its row on disk; the one that never committed left nothing:

```text
rows after both processes crashed: ['committed']
```

Trade-offs and warnings:

- `fsync` is the expensive part of a commit (hundreds of microseconds on an SSD). Databases **group commit**: several transactions' log records are flushed with one `fsync`.
- Settings such as PostgreSQL's `synchronous_commit = off` or `fsync = off` return before the flush: faster, but **recent commits can be lost in a crash** (and `fsync = off` can corrupt the database). They are for data you can afford to lose.
- Durability on one machine says nothing about the machine being lost: replication and backups cover that (docs 15 and later).

## 13.4.5 ACID Summary and Cost

| Property | Guarantee | Main mechanism | Violated by |
| --- | --- | --- | --- |
| **Atomicity** | All or nothing | Undo log / MVCC row versions, rollback on failure and recovery | Auto-committing each step; non-transactional storage engines |
| **Consistency** | Constraints always hold after commit | Constraints, triggers, application invariants | Missing constraints; invariants only in app code |
| **Isolation** | Concurrent transactions do not see each other's partial work | Locks, MVCC, isolation levels | Read-modify-write in the application; low isolation level |
| **Durability** | Committed data survives crashes | Write-ahead log flushed at commit | `fsync` disabled; relaxed commit settings |

ACID is why relational databases are the default for money, orders and inventory. Its costs (coordination, flushing, locking) are why some systems at very large scale relax it (eventual consistency, covered with NoSQL and distributed systems in later documents), and why **keeping transactions short and narrow** matters.

---

# Key Takeaways

- **Redundancy causes anomalies**: update (contradictory copies), delete (losing unrelated facts) and insert (cannot record a fact alone). Normalization removes them by storing each fact **once**.
- A **functional dependency** $X \rightarrow Y$ says $X$ determines $Y$. A candidate key is a minimal set whose closure is every attribute.
- **1NF**: atomic values and a key. **2NF**: no attribute depends on part of a composite key. **3NF**: no attribute depends on a non-key attribute. **BCNF**: every determinant is a key. Remember: *the key, the whole key, nothing but the key.* Aim for **3NF**.
- A decomposition must be **lossless** (shared columns form a key of one part) or joins invent false rows.
- **Denormalize only with evidence**, for reads, with a clear mechanism that keeps the copies in sync; a materialized view is stale until refreshed.
- **1:1** = unique (or shared-primary-key) foreign key; **1:N** = foreign key on the "many" side (decide mandatory vs optional and the `ON DELETE` action; index it); **M:N** = a **junction table** with two foreign keys and a composite primary key, carrying the relationship's own attributes.
- Avoid comma-separated lists, repeating columns, polymorphic foreign keys, EAV and missing foreign keys.
- A **transaction** (`BEGIN` … `COMMIT`/`ROLLBACK`, `SAVEPOINT` for partial rollback) is an indivisible unit of work. Always roll back on error, keep transactions short, and retry whole transactions after deadlocks or serialization failures.
- **ACID**: **Atomicity** (all or nothing, via undo/MVCC), **Consistency** (constraints hold: declare them), **Isolation** (levels: Read Committed < Repeatable Read < Serializable; lost updates are prevented by atomic `UPDATE`s, `FOR UPDATE`, higher isolation or versioning), **Durability** (the write-ahead log is flushed at commit).
