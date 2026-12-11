> [!abstract] Goal
> Learn enough SQL to understand what Django's ORM does for you. You will write `Book.objects.filter(...)` in Phase 02, but every ORM call becomes a SQL statement. If you can read the SQL, you can debug slow queries, design better models, and understand errors like "column does not exist" or "violates foreign key constraint".

---

## 1. Databases and Relational Concepts

A **database** stores data persistently and lets many users read and write it safely. A **relational database (RDBMS)** organizes data into **tables** that are connected by **relationships**. **SQL (Structured Query Language)** is the language used to talk to them.

| Term | Meaning | Spreadsheet analogy |
|---|---|---|
| **Table** (relation) | A collection of one kind of thing (`books`) | A sheet |
| **Column** (field) | One attribute with a fixed type (`title`) | A column header |
| **Row** (record) | One item in the table | A row |
| **Primary key (PK)** | Column(s) that uniquely identify a row | A unique row ID |
| **Foreign key (FK)** | A column that points to another table's primary key | A reference to a row on another sheet |
| **Schema** | The structure: tables, columns, types, constraints | The layout of all sheets |

### Common relational databases

| Database | Notes |
|---|---|
| **SQLite** | A single file, no server, built into Python. Django's default in development. |
| **PostgreSQL** | Powerful, standards-compliant, the recommended choice for Django production. |
| **MySQL / MariaDB** | Very common, supported by Django. |
| **Oracle, SQL Server** | Enterprise databases, supported by Django. |

> [!note] One SQL, many dialects
> The core of SQL (`SELECT`, `JOIN`, `GROUP BY`) is the same everywhere. Differences appear in auto-increment syntax, date functions, string functions, and advanced features. This note uses a syntax that works in SQLite and PostgreSQL, and points out differences.

### Why a database and not files?

- **Concurrency**: many users at once without corrupting data
- **Integrity**: constraints stop invalid data from being saved
- **Speed**: indexes find rows without reading everything
- **Transactions**: groups of changes succeed or fail together
- **Querying**: ask complex questions without writing loops

### Relationships

```mermaid
erDiagram
    AUTHORS |o--o{ BOOKS : writes
    BOOKS ||--o{ REVIEWS : has
    BOOKS }o--o{ TAGS : "tagged with"
```

| Relationship | Meaning | How it is stored | Django field |
|---|---|---|---|
| **One-to-many** | One author has many books | FK column on the "many" side (`books.author_id`) | `ForeignKey` |
| **Many-to-many** | A book has many tags, a tag has many books | A **junction table** with two FKs (`book_tags`) | `ManyToManyField` |
| **One-to-one** | One user has one profile | FK column with a `UNIQUE` constraint | `OneToOneField` |

---

## 2. The Practice Dataset

All examples in this note use this small bookstore. Save it as `setup.sql` and load it so you can run every query yourself.

```sql
PRAGMA foreign_keys = ON;   -- SQLite only: foreign keys are off by default

CREATE TABLE authors (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    name    TEXT NOT NULL,
    country TEXT
);

CREATE TABLE books (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    title          TEXT NOT NULL,
    author_id      INTEGER REFERENCES authors(id) ON DELETE SET NULL,
    price          NUMERIC NOT NULL CHECK (price >= 0),
    published_year INTEGER
);

CREATE TABLE reviews (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    book_id INTEGER NOT NULL REFERENCES books(id) ON DELETE CASCADE,
    rating  INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment TEXT
);

CREATE TABLE tags (
    id   INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE book_tags (
    book_id INTEGER NOT NULL REFERENCES books(id) ON DELETE CASCADE,
    tag_id  INTEGER NOT NULL REFERENCES tags(id)  ON DELETE CASCADE,
    PRIMARY KEY (book_id, tag_id)
);

INSERT INTO authors (name, country) VALUES
    ('George Orwell',  'UK'),
    ('Jane Austen',    'UK'),
    ('Frank Herbert',  'USA'),
    ('New Author',     'Canada');

INSERT INTO books (title, author_id, price, published_year) VALUES
    ('1984',                1,    9.99, 1949),
    ('Animal Farm',         1,    7.50, 1945),
    ('Pride and Prejudice', 2,    8.25, 1813),
    ('Emma',                2,    8.00, 1815),
    ('Dune',                3,   12.99, 1965),
    ('Anonymous Tales',     NULL, 5.00, 1900);

INSERT INTO reviews (book_id, rating, comment) VALUES
    (1, 5, 'Chilling and brilliant'),
    (1, 4, NULL),
    (3, 3, 'Slow start'),
    (3, 4, 'Witty'),
    (5, 5, 'A masterpiece');

INSERT INTO tags (name) VALUES ('dystopia'), ('classic'), ('sci-fi');

INSERT INTO book_tags (book_id, tag_id) VALUES
    (1, 1), (1, 2), (2, 1), (2, 2), (3, 2), (4, 2), (5, 3);
```

Load it:

```bash
sqlite3 bookstore.db < setup.sql     # create and fill the database
sqlite3 bookstore.db                 # open an interactive shell
```

Useful shell commands (SQLite): `.tables`, `.schema books`, `.headers on`, `.mode column`, `.quit`.

> [!note] Dialect differences in the schema
> | | SQLite | PostgreSQL |
> |---|---|---|
> | Auto ID | `INTEGER PRIMARY KEY AUTOINCREMENT` | `BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` (or `SERIAL`) |
> | Boolean | `0` / `1` | `BOOLEAN` (`TRUE` / `FALSE`) |
> | Dates | Stored as text or numbers | Real `DATE`, `TIMESTAMPTZ` types |
> | Foreign keys | Enforced only after `PRAGMA foreign_keys = ON` | Always enforced |
> | Type strictness | Flexible ("type affinity") | Strict |
>
> Django hides these differences. It creates the correct syntax for whichever database you configure.

---

## 3. Data Types and Constraints

### Common types (PostgreSQL names)

| Category | Types | Django field |
|---|---|---|
| Integers | `SMALLINT`, `INTEGER`, `BIGINT` | `IntegerField`, `BigIntegerField` |
| Exact decimals | `NUMERIC(10, 2)` / `DECIMAL` | `DecimalField` (use for money) |
| Floating point | `REAL`, `DOUBLE PRECISION` | `FloatField` |
| Text | `VARCHAR(n)`, `TEXT` | `CharField`, `TextField` |
| Boolean | `BOOLEAN` | `BooleanField` |
| Date and time | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ` | `DateField`, `TimeField`, `DateTimeField` |
| UUID | `UUID` | `UUIDField` |
| JSON | `JSON`, `JSONB` | `JSONField` |
| Binary | `BYTEA` / `BLOB` | `BinaryField` |

> [!warning] Never use floats for money
> `0.1 + 0.2` is not exactly `0.3` in floating point. Use `NUMERIC` / `DecimalField` for prices and currency.

### Constraints

Constraints are rules the database enforces no matter which application writes the data.

| Constraint | Purpose | Example |
|---|---|---|
| `PRIMARY KEY` | Unique and not null, identifies the row | `id INTEGER PRIMARY KEY` |
| `FOREIGN KEY` / `REFERENCES` | Value must exist in the other table | `author_id REFERENCES authors(id)` |
| `NOT NULL` | Value is required | `title TEXT NOT NULL` |
| `UNIQUE` | No duplicates allowed | `name TEXT UNIQUE` |
| `CHECK` | Custom condition | `CHECK (price >= 0)` |
| `DEFAULT` | Value used if none is given | `status TEXT DEFAULT 'draft'` |

### Foreign key delete behavior

What should happen to books when their author is deleted?

| `ON DELETE` | Behavior | Django `on_delete` |
|---|---|---|
| `CASCADE` | Delete the child rows too | `models.CASCADE` |
| `SET NULL` | Set the FK column to NULL | `models.SET_NULL` (needs `null=True`) |
| `RESTRICT` / `NO ACTION` | Refuse to delete the parent | `models.PROTECT` / `models.RESTRICT` |
| `SET DEFAULT` | Set the FK to its default | `models.SET_DEFAULT` |

> [!note] Django handles this itself
> Django implements `on_delete` in Python, not as a database-level rule. The effect is similar, but a raw SQL `DELETE` outside Django will not follow Django's `on_delete` setting.

---

## 4. Defining Tables (DDL)

**DDL (Data Definition Language)** changes structure. **DML (Data Manipulation Language)** changes and reads data.

| Group | Statements | Purpose |
|---|---|---|
| **DDL** | `CREATE`, `ALTER`, `DROP` | Define structure |
| **DML** | `INSERT`, `UPDATE`, `DELETE` | Change data |
| **DQL** | `SELECT` | Read data |
| **TCL** | `BEGIN`, `COMMIT`, `ROLLBACK` | Transactions |
| **DCL** | `GRANT`, `REVOKE` | Permissions |

```sql
CREATE TABLE publishers (
    id   INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
);

ALTER TABLE books ADD COLUMN pages INTEGER;         -- add a column
ALTER TABLE books RENAME COLUMN pages TO page_count;
DROP TABLE publishers;                              -- delete the table and its data
```

> [!tip] In Django you rarely write DDL
> You change your `models.py`, run `makemigrations` and `migrate`, and Django generates and runs the DDL. To see the SQL a migration will run: `python manage.py sqlmigrate appname 0001`.

---

## 5. CRUD: Insert, Select, Update, Delete

### INSERT

```sql
INSERT INTO authors (name, country) VALUES ('Isaac Asimov', 'USA');

-- Multiple rows at once
INSERT INTO tags (name) VALUES ('fantasy'), ('mystery');
```

Always list the column names. It keeps the statement correct if the table changes later.

### SELECT

```sql
SELECT * FROM authors;                       -- all columns, all rows
SELECT title, price FROM books;              -- chosen columns
SELECT title AS book_title FROM books;       -- alias (rename in the output)
```

> [!tip] Avoid `SELECT *` in real code
> It fetches columns you do not need and breaks when the schema changes. Django does this under the hood, which is why `.only()` and `.values()` exist.

### UPDATE

```sql
UPDATE books SET price = 10.99 WHERE id = 1;
UPDATE books SET price = price * 1.10 WHERE published_year < 1900;
```

### DELETE

```sql
DELETE FROM reviews WHERE id = 2;
```

> [!danger] Always use WHERE with UPDATE and DELETE
> `UPDATE books SET price = 0;` changes **every row**. `DELETE FROM books;` deletes **every row**. Write the `WHERE` first, and run it as a `SELECT` before turning it into an `UPDATE` or `DELETE`.

### Django equivalents

| SQL | Django ORM |
|---|---|
| `INSERT INTO books ...` | `Book.objects.create(...)` or `book.save()` |
| `SELECT * FROM books` | `Book.objects.all()` |
| `UPDATE books SET ... WHERE ...` | `book.save()` or `Book.objects.filter(...).update(...)` |
| `DELETE FROM books WHERE ...` | `book.delete()` or `Book.objects.filter(...).delete()` |

---

## 6. Filtering with WHERE

```sql
SELECT title, price FROM books WHERE price > 8 ORDER BY price DESC;
```

```
title                | price
---------------------+------
Dune                 | 12.99
1984                 | 9.99
Pride and Prejudice  | 8.25
```

### Operators

| Operator | Meaning | Example |
|---|---|---|
| `=`, `<>` (or `!=`) | Equal, not equal | `country = 'UK'` |
| `<`, `<=`, `>`, `>=` | Comparison | `price >= 10` |
| `AND`, `OR`, `NOT` | Logic | `price > 5 AND published_year < 1950` |
| `BETWEEN a AND b` | Inclusive range | `price BETWEEN 8 AND 10` |
| `IN (...)` | Matches any in a list | `country IN ('UK', 'USA')` |
| `LIKE` | Pattern match (`%` any text, `_` one character) | `title LIKE 'A%'` |
| `ILIKE` | Case-insensitive `LIKE` (PostgreSQL only) | `title ILIKE '%dune%'` |
| `IS NULL`, `IS NOT NULL` | Test for missing values | `author_id IS NULL` |

```sql
SELECT * FROM books WHERE title LIKE '%an%';           -- contains "an"
SELECT * FROM books WHERE published_year BETWEEN 1800 AND 1900;
SELECT * FROM authors WHERE country IN ('UK', 'Canada');
SELECT * FROM books WHERE (price < 8 OR price > 12) AND author_id IS NOT NULL;
```

Use parentheses when mixing `AND` and `OR`. `AND` binds tighter than `OR`.

### Django equivalents (Phase 02)

| SQL | Django lookup |
|---|---|
| `price > 8` | `filter(price__gt=8)` |
| `price >= 8` | `filter(price__gte=8)` |
| `title LIKE '%an%'` | `filter(title__contains="an")` |
| `title ILIKE '%an%'` | `filter(title__icontains="an")` |
| `country IN (...)` | `filter(country__in=[...])` |
| `BETWEEN 1 AND 5` | `filter(x__range=(1, 5))` |
| `IS NULL` | `filter(author__isnull=True)` |
| `A AND B` | `filter(a, b)` |
| `A OR B` | `filter(Q(a) \| Q(b))` |

---

## 7. NULL: The Missing Value

`NULL` means "unknown or missing". It is **not** zero and **not** an empty string.

```sql
SELECT * FROM books WHERE author_id = NULL;     -- WRONG: returns nothing, ever
SELECT * FROM books WHERE author_id IS NULL;    -- RIGHT: returns "Anonymous Tales"
```

Any comparison with `NULL` (`= NULL`, `> NULL`, `<> NULL`) yields **unknown**, which `WHERE` treats as false.

| Task | Syntax |
|---|---|
| Test for null | `IS NULL`, `IS NOT NULL` |
| Provide a fallback | `COALESCE(comment, 'No comment')` |
| Count non-null values | `COUNT(column)` ignores NULLs, `COUNT(*)` does not |

> [!warning] NOT IN and NULL
> `WHERE id NOT IN (SELECT author_id FROM books)` returns **no rows at all** if any `author_id` in the subquery is `NULL`. Use `NOT EXISTS` or add `WHERE author_id IS NOT NULL` inside the subquery.

In Django, `null=True` allows `NULL` in the database. Avoid it on text fields (use an empty string instead) to prevent having two "empty" values.

---

## 8. Sorting, Limiting, and Distinct

```sql
SELECT title, price FROM books ORDER BY price DESC;             -- highest first
SELECT title FROM books ORDER BY published_year, title;         -- by year, then title
SELECT title FROM books ORDER BY price DESC LIMIT 3;            -- top 3
SELECT title FROM books ORDER BY id LIMIT 2 OFFSET 2;           -- page 2 with 2 per page
SELECT DISTINCT country FROM authors;                           -- unique values only
```

| Clause | Purpose |
|---|---|
| `ORDER BY col [ASC \| DESC]` | Sort. Ascending is the default. |
| `LIMIT n` | Return at most `n` rows |
| `OFFSET n` | Skip the first `n` rows |
| `DISTINCT` | Remove duplicate rows from the result |

> [!important] Without ORDER BY, row order is not guaranteed
> A database may return rows in any order. Always sort when order matters, especially with `LIMIT` and `OFFSET`. Django's pagination warns about unordered querysets for this reason.

> [!note] Large offsets are slow
> `OFFSET 100000` makes the database walk past 100,000 rows before returning anything. For large datasets, use cursor-based (keyset) pagination, covered in Phase 07.

Django: `order_by("-price")`, `[:3]` (slicing becomes `LIMIT`), `[2:4]` (becomes `LIMIT 2 OFFSET 2`), `.distinct()`.

---

## 9. Functions and Expressions

```sql
SELECT UPPER(title), LENGTH(title) FROM books;
SELECT title, price * 1.2 AS price_with_tax FROM books;
SELECT title, COALESCE(published_year, 0) FROM books;
SELECT title || ' by ' || name FROM books JOIN authors ON authors.id = books.author_id;  -- || joins strings
SELECT ROUND(price, 1) FROM books;
```

| Type | Common functions |
|---|---|
| String | `UPPER`, `LOWER`, `LENGTH`, `TRIM`, `SUBSTR`, `REPLACE`, `\|\|` (concatenate) |
| Numeric | `ROUND`, `ABS`, `CEIL`, `FLOOR` |
| Date | `CURRENT_DATE`, `CURRENT_TIMESTAMP`, `EXTRACT(YEAR FROM col)` (PostgreSQL) |
| Conditional | `COALESCE`, `NULLIF`, `CASE WHEN` |

```sql
SELECT title,
       CASE
           WHEN price < 8  THEN 'cheap'
           WHEN price < 11 THEN 'mid'
           ELSE 'premium'
       END AS price_band
FROM books;
```

`CASE` is SQL's if/else. Django exposes it as `Case(When(...))`.

---

## 10. Aggregate Functions

An **aggregate** collapses many rows into one value.

| Function | Returns |
|---|---|
| `COUNT(*)` | Number of rows |
| `COUNT(col)` | Number of non-NULL values |
| `COUNT(DISTINCT col)` | Number of unique non-NULL values |
| `SUM(col)` | Total |
| `AVG(col)` | Average (ignores NULLs) |
| `MIN(col)`, `MAX(col)` | Smallest, largest |

```sql
SELECT COUNT(*) FROM books;                              -- 6
SELECT COUNT(author_id) FROM books;                      -- 5 (NULL not counted)
SELECT MIN(price), MAX(price), AVG(price) FROM books;
SELECT SUM(price) FROM books WHERE published_year < 1900;
```

Django: `Book.objects.aggregate(Avg("price"), Max("price"))` and `Book.objects.count()`.

---

## 11. GROUP BY and HAVING

`GROUP BY` splits rows into groups and applies aggregates to each group.

```sql
-- How many books per author?
SELECT author_id, COUNT(*) AS book_count
FROM books
GROUP BY author_id;
```

```
author_id | book_count
----------+-----------
NULL      | 1
1         | 2
2         | 2
3         | 1
```

> [!important] The GROUP BY rule
> Every column in `SELECT` must either be in `GROUP BY` or be inside an aggregate function. PostgreSQL enforces this strictly. If you see "column must appear in the GROUP BY clause", this is why.

### WHERE vs HAVING

| | `WHERE` | `HAVING` |
|---|---|---|
| Filters | Individual **rows**, before grouping | **Groups**, after aggregation |
| Can use aggregates | No | Yes |

```sql
-- Authors with more than one book
SELECT author_id, COUNT(*) AS book_count
FROM books
GROUP BY author_id
HAVING COUNT(*) > 1;
```

```
author_id | book_count
----------+-----------
1         | 2
2         | 2
```

Combining both: filter rows first, then groups.

```sql
-- Among books cheaper than 10, which authors have more than one?
SELECT author_id, COUNT(*) AS n
FROM books
WHERE price < 10
GROUP BY author_id
HAVING COUNT(*) > 1;
```

Django mapping:

```python
from django.db.models import Count

Book.objects.values("author_id").annotate(book_count=Count("id")).filter(book_count__gt=1)
#   values()   -> GROUP BY author_id
#   annotate() -> COUNT(*) in SELECT
#   filter()   -> HAVING (because it filters on an aggregate, after annotate)
```

---

## 12. Joins

Data is split across tables to avoid repetition. A **join** combines rows from two tables using a condition, usually `foreign_key = primary_key`.

```sql
SELECT books.title, authors.name
FROM books
INNER JOIN authors ON books.author_id = authors.id;
```

```
title                | name
---------------------+--------------
1984                 | George Orwell
Animal Farm          | George Orwell
Pride and Prejudice  | Jane Austen
Emma                 | Jane Austen
Dune                 | Frank Herbert
```

"Anonymous Tales" is missing (no author), and "New Author" is missing (no books). An inner join keeps only rows that match on both sides.

### Join types

| Join | Returns |
|---|---|
| `INNER JOIN` (or just `JOIN`) | Only rows with a match in **both** tables |
| `LEFT JOIN` | **All** rows from the left table, plus matches from the right (`NULL` where none) |
| `RIGHT JOIN` | All rows from the right table, plus matches from the left |
| `FULL OUTER JOIN` | All rows from both tables (not in SQLite before 3.39) |
| `CROSS JOIN` | Every combination of rows (a Cartesian product). Rarely wanted. |
| Self join | A table joined to itself (employees and managers) |

### LEFT JOIN

```sql
SELECT b.title, a.name
FROM books AS b
LEFT JOIN authors AS a ON b.author_id = a.id;
```

```
title                | name
---------------------+--------------
1984                 | George Orwell
Animal Farm          | George Orwell
Pride and Prejudice  | Jane Austen
Emma                 | Jane Austen
Dune                 | Frank Herbert
Anonymous Tales      | NULL
```

Every book appears. The one without an author gets `NULL`.

### Finding rows with no match (anti-join)

```sql
-- Authors who have no books
SELECT a.name
FROM authors AS a
LEFT JOIN books AS b ON b.author_id = a.id
WHERE b.id IS NULL;
```

```
name
----------
New Author
```

### Table aliases

`FROM books AS b` lets you write `b.title` instead of `books.title`. Aliases are required in self joins and make long queries readable.

### Join plus group by

```sql
-- Number of books per author, including authors with zero books
SELECT a.name, COUNT(b.id) AS book_count, MAX(b.price) AS priciest
FROM authors AS a
LEFT JOIN books AS b ON b.author_id = a.id
GROUP BY a.id, a.name
ORDER BY book_count DESC;
```

```
name           | book_count | priciest
---------------+------------+---------
George Orwell  | 2          | 9.99
Jane Austen    | 2          | 8.25
Frank Herbert  | 1          | 12.99
New Author     | 0          | NULL
```

> [!tip] COUNT(b.id), not COUNT(*)
> With a `LEFT JOIN`, `COUNT(*)` would count the unmatched author as 1 row. `COUNT(b.id)` ignores the `NULL` and correctly gives 0.

### Joining three or more tables

```sql
-- Average rating and review count per book
SELECT b.title, COUNT(r.id) AS reviews, AVG(r.rating) AS avg_rating
FROM books AS b
JOIN reviews AS r ON r.book_id = b.id
GROUP BY b.id, b.title
ORDER BY avg_rating DESC;
```

```
title                | reviews | avg_rating
---------------------+---------+-----------
Dune                 | 1       | 5.0
1984                 | 2       | 4.5
Pride and Prejudice  | 2       | 3.5
```

### Many-to-many through a junction table

```sql
-- All books tagged "classic"
SELECT b.title
FROM books AS b
JOIN book_tags AS bt ON bt.book_id = b.id
JOIN tags      AS t  ON t.id = bt.tag_id
WHERE t.name = 'classic';
```

```
title
-------------------
1984
Animal Farm
Pride and Prejudice
Emma
```

This is exactly what `Book.objects.filter(tags__name="classic")` generates.

### Django mapping

| SQL idea | Django |
|---|---|
| `JOIN` across a relationship in `WHERE` | `filter(author__name="Orwell")` (Django adds the JOIN) |
| Fetch related row in the same query | `select_related("author")` (a SQL `JOIN`) |
| Fetch many related rows | `prefetch_related("reviews")` (a second query with `WHERE book_id IN (...)`) |
| Junction table | Created automatically by `ManyToManyField` (named like `app_book_tags`) |
| `LEFT JOIN` | Used automatically for nullable FKs and reverse relations |

---

## 13. Subqueries and CTEs

A **subquery** is a query inside another query.

```sql
-- Books priced above the average price
SELECT title, price
FROM books
WHERE price > (SELECT AVG(price) FROM books);
```

```
title | price
------+------
1984  | 9.99
Dune  | 12.99
```

```sql
-- Authors who have at least one review on any of their books
SELECT name FROM authors
WHERE id IN (
    SELECT b.author_id
    FROM books b JOIN reviews r ON r.book_id = b.id
);

-- EXISTS: stops at the first match, handles NULLs safely
SELECT a.name FROM authors a
WHERE EXISTS (SELECT 1 FROM books b WHERE b.author_id = a.id);
```

A **CTE (Common Table Expression)** names a subquery with `WITH`, making complex queries readable.

```sql
WITH book_stats AS (
    SELECT book_id, COUNT(*) AS n, AVG(rating) AS avg_rating
    FROM reviews
    GROUP BY book_id
)
SELECT b.title, s.n, s.avg_rating
FROM books b
JOIN book_stats s ON s.book_id = b.id
WHERE s.avg_rating >= 4;
```

Django: `Subquery`, `OuterRef`, and `Exists` expressions cover these. Newer Django versions have limited CTE support, and the `django-cte` package fills the gap.

---

## 14. Indexes

Without an index, finding rows means reading the **whole table** (a **sequential scan**). An **index** is a separate sorted structure that lets the database jump straight to matching rows, like the index at the back of a book.

```sql
CREATE INDEX idx_books_author ON books (author_id);
CREATE UNIQUE INDEX idx_tags_name ON tags (name);
CREATE INDEX idx_books_year_price ON books (published_year, price);   -- composite
DROP INDEX idx_books_author;
```

### How much difference does it make?

| Rows | Without index | With index (B-tree) |
|---|---|---|
| 1,000 | Scans 1,000 rows | A few steps |
| 1,000,000 | Scans 1,000,000 rows | About 20 steps |

The default index type is a **B-tree**, which supports `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, and `LIKE 'abc%'` (prefix matching).

### Checking whether a query uses an index

```sql
-- SQLite
EXPLAIN QUERY PLAN SELECT * FROM books WHERE author_id = 1;
--   before index: SCAN books
--   after index:  SEARCH books USING INDEX idx_books_author (author_id=?)

-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM books WHERE author_id = 1;
--   Seq Scan on books ...        (no index used)
--   Index Scan using idx_books_author on books ...
```

`EXPLAIN` shows the plan. `EXPLAIN ANALYZE` (PostgreSQL) also **runs** the query and shows real timings. In Django, use `queryset.explain()`.

### What to index

Index columns that are used often in:
- `WHERE` filters (`status`, `email`, `slug`)
- `JOIN` conditions (foreign keys)
- `ORDER BY` on large tables

Django already creates indexes for you on:
- Primary keys
- `ForeignKey` and `OneToOneField` columns
- `unique=True` fields

You add others with `db_index=True` or `Meta.indexes`.

### Composite index column order

An index on `(published_year, price)` helps queries that filter on `published_year`, or on both. It does **not** help a query filtering only on `price`. The index is sorted by the first column, then the second within it ("leftmost prefix" rule).

### Trade-offs

> [!warning] Indexes are not free
> - Every index **slows down** `INSERT`, `UPDATE`, and `DELETE`, since the index must be updated too.
> - Indexes use disk space.
> - Indexing low-variety columns (such as a boolean) rarely helps.
> - Functions on the column can stop the index from being used: `WHERE LOWER(email) = 'x'` will not use a plain index on `email`.
> - A leading wildcard stops index use: `LIKE '%abc'`.
>
> Add indexes based on real query patterns, not guesses. Measure with `EXPLAIN`.

```python
# Django
class Book(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    ...
    class Meta:
        indexes = [
            models.Index(fields=["published_year", "price"], name="book_year_price_idx"),
        ]
```

---

## 15. Transactions

A **transaction** groups several statements so they **all succeed or all fail**.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;      -- make both changes permanent
-- or ROLLBACK;  -- undo both
```

Without a transaction, a crash between the two updates would remove money from one account and never add it to the other.

### ACID

| Property | Meaning |
|---|---|
| **Atomicity** | All steps happen, or none do |
| **Consistency** | The database moves from one valid state to another (constraints hold) |
| **Isolation** | Concurrent transactions do not see each other's half-finished work |
| **Durability** | Once committed, data survives a crash |

Django:

```python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(...)
    OrderItem.objects.create(order=order, ...)
    # if an exception occurs here, both inserts are rolled back
```

By default Django runs in **autocommit** mode: each query is committed immediately, unless you wrap it in `atomic()` (or set `ATOMIC_REQUESTS = True` to wrap every request). Transactions are covered fully in Phase 02.

---

## 16. Normalization: Designing Tables Well

**Normalization** means organizing data so each fact is stored in exactly one place.

Bad design (everything in one table):

| book_title | author_name | author_country |
|---|---|---|
| 1984 | George Orwell | UK |
| Animal Farm | George Orwell | UK |

Problems:
- The author's name and country are repeated. If Orwell's country changes, you must update many rows (**update anomaly**).
- You cannot store an author who has no books yet (**insert anomaly**).
- Deleting the last book deletes all knowledge of the author (**delete anomaly**).

Fix: split into `authors` and `books` linked by a foreign key.

| Normal form | Rule of thumb |
|---|---|
| **1NF** | Each cell holds a single value. No lists or repeating columns (`tag1`, `tag2`, `tag3`). |
| **2NF** | Every non-key column depends on the **whole** primary key (matters for composite keys). |
| **3NF** | Non-key columns depend **only** on the key, not on other non-key columns. |

Practical advice: aim for **3NF** by default. **Denormalize** (duplicate data on purpose) only when you have measured a performance need. Django's model relationships naturally push you toward a normalized design.

---

## 17. SQL Injection and Parameterized Queries

SQL injection happens when user input is glued into a SQL string.

```python
# DANGEROUS: never do this
name = request.GET["name"]
cursor.execute(f"SELECT * FROM authors WHERE name = '{name}'")
# Input:  ' OR '1'='1   ->   returns every author
# Input:  '; DROP TABLE authors; --   ->   destroys data
```

```python
# SAFE: let the database driver pass values separately from the SQL
cursor.execute("SELECT * FROM authors WHERE name = %s", [name])   # Django / psycopg uses %s
cursor.execute("SELECT * FROM authors WHERE name = ?", (name,))   # Python's sqlite3 uses ?
```

Rules:
- **Never** build SQL with f-strings, `%` formatting, or `+` using user data.
- The ORM is safe by default because it always parameterizes values.
- Be careful with `.raw()`, `.extra()`, `RawSQL`, and `cursor.execute()`. Always pass parameters separately.
- Table and column names cannot be parameterized, so never take them from user input directly.

---

## 18. Logical Order of Execution

SQL is written in one order but evaluated in another. This explains many "why can't I do that" errors.

| Order | Clause | Notes |
|---|---|---|
| 1 | `FROM` / `JOIN` | Choose and combine tables |
| 2 | `WHERE` | Filter rows |
| 3 | `GROUP BY` | Form groups |
| 4 | `HAVING` | Filter groups |
| 5 | `SELECT` | Compute columns and aliases |
| 6 | `DISTINCT` | Remove duplicates |
| 7 | `ORDER BY` | Sort |
| 8 | `LIMIT` / `OFFSET` | Trim the result |

Consequences:
- You **cannot** use a `SELECT` alias in `WHERE` (it has not been computed yet). You **can** use it in `ORDER BY`.
- You cannot use aggregates in `WHERE`. Use `HAVING`.

Written order for reference:

```sql
SELECT   columns
FROM     table
JOIN     other ON ...
WHERE    row_condition
GROUP BY columns
HAVING   group_condition
ORDER BY columns
LIMIT    n OFFSET m;
```

---

## 19. Seeing the SQL Behind Django

You will use these constantly in Phase 02.

```bash
python manage.py dbshell                    # open your database's SQL shell
python manage.py sqlmigrate library 0001    # show the SQL a migration runs
python manage.py inspectdb                  # generate models from an existing database
```

```python
# python manage.py shell
qs = Book.objects.filter(price__gt=8).order_by("-price")[:3]
print(qs.query)
# SELECT "library_book"."id", "library_book"."title", ... FROM "library_book"
# WHERE "library_book"."price" > 8 ORDER BY "library_book"."price" DESC LIMIT 3

print(qs.explain())                          # query plan

from django.db import connection, reset_queries
from django.conf import settings
# With DEBUG=True:
list(qs)
print(len(connection.queries))               # how many queries ran
print(connection.queries[-1]["sql"])
```

Naming conventions Django uses:

| Concept | Name in the database |
|---|---|
| Table | `<app_label>_<modelname>`, for example `library_book` |
| Foreign key column | `<fieldname>_id`, for example `author_id` |
| Many-to-many table | `<app>_<model>_<field>`, for example `library_book_tags` |
| Primary key | `id` (auto-created `BigAutoField` unless you define your own) |

> [!tip] `django-debug-toolbar`
> Install it early in your first real project. It shows every SQL query per page, how long each took, and highlights duplicate queries, which is how you spot the N+1 problem.

---

## 20. Quick Reference

| I want to... | SQL |
|---|---|
| Get all rows | `SELECT * FROM t;` |
| Filter | `WHERE col = value` |
| Sort | `ORDER BY col DESC` |
| Page | `LIMIT 10 OFFSET 20` |
| Count rows | `SELECT COUNT(*) FROM t;` |
| Count per group | `SELECT col, COUNT(*) FROM t GROUP BY col;` |
| Filter groups | `HAVING COUNT(*) > 1` |
| Join related data | `JOIN other ON t.other_id = other.id` |
| Keep unmatched rows | `LEFT JOIN` |
| Find rows with no match | `LEFT JOIN ... WHERE other.id IS NULL` |
| Test for missing values | `IS NULL` |
| Make a column fast to search | `CREATE INDEX ... ON t (col);` |
| See how a query runs | `EXPLAIN ANALYZE SELECT ...` |
| Make changes atomic | `BEGIN; ... COMMIT;` |

---

## 21. Common Mistakes

- Using `= NULL` instead of `IS NULL`
- Running `UPDATE` or `DELETE` without a `WHERE` clause
- Building SQL strings from user input (SQL injection)
- Using `float` for money instead of `NUMERIC`
- Using `COUNT(*)` after a `LEFT JOIN` and getting 1 instead of 0
- Putting an aggregate in `WHERE` instead of `HAVING`
- Selecting columns that are neither grouped nor aggregated
- Forgetting `ORDER BY` with `LIMIT` and getting inconsistent results
- Forgetting the join condition and creating an accidental cross join (huge, wrong results)
- Using `NOT IN` with a subquery that can return `NULL`
- Adding an index on every column "just in case"
- Assuming an index is used without checking `EXPLAIN`
- Applying a function to an indexed column in `WHERE` and defeating the index
- Storing comma-separated lists in a column instead of using a junction table
- Forgetting `PRAGMA foreign_keys = ON` when testing in raw SQLite

---

## 22. Practice Exercises

### A. Setup

- Create `bookstore.db` from `setup.sql` and open it with `sqlite3`. Run `.tables` and `.schema books`.
- Optionally install PostgreSQL (or run it in Docker) and load the same data, adjusting the auto-increment syntax.
- Install a GUI such as DB Browser for SQLite, DBeaver, or TablePlus, and browse the tables.

### B. Queries to write

1. List all books published before 1950, newest first.
2. List the titles and prices of the three cheapest books.
3. Find all books whose title contains the letter "e" (case-insensitive).
4. Find all books that have no author.
5. List authors from the UK or Canada.
6. Show each book title with its author's name, including books without an author.
7. Count how many books each author has, including authors with zero books.
8. Find authors who have written more than one book.
9. Show each book's average rating and review count, only for books with at least two reviews.
10. List all books that have no reviews.
11. List the titles of all books tagged `dystopia`.
12. Show each tag with the number of books that use it.
13. Find the most expensive book per author.
14. Find books priced above the overall average price using a subquery.
15. Label each book as `old` (before 1900), `modern` (1900 to 1999), or `new` using `CASE`.
16. Using a CTE, compute the average rating per book and then list the books with an average of 4 or higher.

### C. Experiments

- Insert a book with a negative price and observe the `CHECK` error.
- Insert a review for a `book_id` that does not exist and observe the foreign key error (with `PRAGMA foreign_keys = ON`).
- Delete an author and see what happens to that author's books (`SET NULL`). Delete a book and see what happens to its reviews (`CASCADE`).
- Run `SELECT * FROM books WHERE author_id = NULL;` and then with `IS NULL`. Explain the difference.
- Generate 100,000 rows with a Python script and run `EXPLAIN QUERY PLAN` on a filter before and after creating an index. Time both with `.timer on`.
- Use Python's `sqlite3` module to run a parameterized query, then try breaking an f-string version with `' OR '1'='1`.

### D. Connect it to Django

- In a throwaway project, define `Author`, `Book`, `Review`, and `Tag` models matching this schema. Run `makemigrations` and `sqlmigrate` and compare the generated `CREATE TABLE` to the one above.
- In `manage.py shell`, run the ORM equivalents of exercises 1, 6, 7, and 8, and print `qs.query` for each. Compare with your hand-written SQL.
- Run `python manage.py dbshell` and run your SQL directly against Django's tables (`library_book`, and so on).

---

## 23. Resources

- [SQLBolt](https://sqlbolt.com): short interactive SQL lessons in the browser
- [SQLite Tutorial](https://www.sqlitetutorial.net)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com) and the official PostgreSQL docs
- [Mode SQL Tutorial](https://mode.com/sql-tutorial)
- [SQL Murder Mystery](https://mystery.knightlab.com): a puzzle game for practicing queries
- [Use The Index, Luke](https://use-the-index-luke.com): the best free guide to indexes
- [DB Fiddle](https://www.db-fiddle.com) and [SQLiteOnline](https://sqliteonline.com): run SQL without installing anything
- Django docs: *Models*, *Making queries*, *Database instrumentation*, *Performing raw SQL queries*
- Book: *SQL Antipatterns* by Bill Karwin

---

## Summary

> [!success] Key takeaways
> 1. A relational database stores data in **tables** linked by **primary and foreign keys**. Relationships are one-to-many (FK), many-to-many (junction table), and one-to-one (unique FK).
> 2. The core statements are `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. Always use `WHERE` on updates and deletes.
> 3. **NULL** is "unknown". Test it with `IS NULL`, never `= NULL`.
> 4. **Aggregates** (`COUNT`, `SUM`, `AVG`) with **GROUP BY** summarize data. `WHERE` filters rows, `HAVING` filters groups.
> 5. **Joins** combine tables. `INNER JOIN` keeps matches only, `LEFT JOIN` keeps every row from the left table. Many-to-many relationships need two joins through a junction table.
> 6. **Indexes** speed up reads and slow down writes. Add them for frequent filters, joins, and sorts, and verify with `EXPLAIN`.
> 7. **Transactions** make groups of changes atomic. Django uses `transaction.atomic()`.
> 8. **Never** build SQL from user input. Use parameterized queries. The ORM does this for you.
> 9. Every ORM call becomes SQL. Use `print(qs.query)`, `qs.explain()`, `dbshell`, and `django-debug-toolbar` to see it.

---