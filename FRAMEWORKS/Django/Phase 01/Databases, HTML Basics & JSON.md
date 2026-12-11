Many beginners treat Django like a "magic black box." Industrial backend engineers know *exactly* what SQL queries Django generates, *exactly* how browsers encode form bytes over HTTP, and *exactly* how Python objects serialize into JSON.

---
## 1. Relational Database Essentials
From Raw SQL to Django ORM.

### 1.1. How Relational Databases Store Data: Schema, Types & Constraints
Unlike a Python list that lives in volatile RAM (and vanishes when your program stops), a **Relational Database** (PostgreSQL, MySQL, SQLite) stores data persistently on disk inside strictly structured **Tables**.

Before you can insert a single row into a relational database, you must define a **Schema**—a strict contract that tells the database:

1. What the **Table** is named.
2. What each **Column (Field)** is named.
3. The **Data Type** of each column.
4. The **Constraints** (rules) the database must enforce on every insert or update.

#### Core SQL Data Types vs Python Types vs Django Fields

| SQL Data Type | Python 3.12 Type | Django Model Field | Purpose & Example |
| :--- | :--- | :--- | :--- |
| `BIGINT` / `INTEGER` | `int` | `BigAutoField` / `IntegerField` | Whole numbers (`42`, `-10`, `9000000`) |
| `VARCHAR(n)` | `str` | `CharField(max_length=n)` | Short text with a strict length limit (usernames, titles, emails) |
| `TEXT` | `str` | `TextField()` | Long text of unlimited length (blog post body, product review) |
| `NUMERIC(p, s)` / `DECIMAL` | `decimal.Decimal` | `DecimalField(max_digits=p, decimal_places=s)` | Exact money/currency (`19.99`). **Never use floats for money!** |
| `BOOLEAN` | `bool` | `BooleanField()` | `TRUE` (`True`) or `FALSE` (`False`) |
| `DATE` | `datetime.date` | `DateField()` | Calendar date (`2025-05-10`) |
| `TIMESTAMPTZ` | `datetime.datetime` | `DateTimeField()` | Exact date + time + timezone (`2025-05-10 14:30:00+00:00`) |

#### The 5 Database Constraints (Data Integrity Guards)
A database will **reject** any data that violates these column constraints:

1. **`PRIMARY KEY`**: Uniquely identifies the row. Implicitly enforces `NOT NULL` and `UNIQUE`, and automatically creates a fast lookup **Index**.
2. **`NOT NULL`**: This column can never be empty (`NULL`). (In Django, all fields are `NOT NULL` by default unless you set `null=True`).
3. **`UNIQUE`**: No two rows in this table can have the same value in this column (e.g., `email` or `username`).
4. **`DEFAULT <value>`**: If no value is provided during insertion, the database fills in a default.
5. **`CHECK (<condition>)`**: Enforces a rule on the value (e.g., `CHECK (price >= 0)`).

#### Version Flag: `[Django 5.0+ / 5.2 LTS]` Database-Level Defaults (`db_default`)
Traditionally in Django, setting `default=0` on a field only calculated the default inside Python memory before sending the `INSERT` statement. In **Django 5.2 LTS**, you can also use `db_default=0` (or `db_default=Now()`), which writes a true SQL `DEFAULT` constraint directly into the database table schema!

---
### 1.2. PK, FK & Referential Integrity
What happens when two tables are linked by a **Foreign Key (FK)** and someone tries to **delete** the parent row?

Suppose **Author #1 ("Guido")** has written **Book #101** and **Book #102** in the `books` table (`author_id = 1`). If you try to delete Author #1 from the `authors` table, what should happen to Book #101 and #102? A relational database refuses to leave "orphan" rows pointing to a non-existent author. This rule is called **Referential Integrity**.

When you define a Foreign Key in Django (`models.ForeignKey(..., on_delete=...)`), you **must** choose one of these behaviors:
```
┌───────────────────────────────────────────────────────────────────────────┐
│               WHAT HAPPENS WHEN PARENT ROW (Author #1) IS DELETED?        │
├──────────────────────┬────────────────────────────────────────────────────┤
│ 1. CASCADE           │ Deletes Author #1 AND automatically deletes all    │
│    (models.CASCADE)  │ of Author #1's books! (Use for User -> Profile,    │
│                      │ Post -> Comments).                                 │
├──────────────────────┼────────────────────────────────────────────────────┤
│ 2. PROTECT           │ BLOCKS the deletion! Raises ProtectedError in      │
│    (models.PROTECT)  │ Python if Author #1 still has books. (Use for      │
│                      │ Customer -> Invoices/Orders so financial records   │
│                      │ are never accidentally wiped!).                    │
├──────────────────────┼────────────────────────────────────────────────────┤
│ 3. SET_NULL          │ Deletes Author #1 and sets author_id = NULL on     │
│    (models.SET_NULL) │ their books. (Requires null=True on the FK field). │
└──────────────────────┴────────────────────────────────────────────────────┘
```

#### Version Flag: `[Django 5.2 LTS+]` Composite Primary Keys (`CompositePrimaryKey`)

*   **Standard Pattern (All Django versions):** Every table gets a single auto-incrementing integer Primary Key column named `id` (`BigAutoField`).
*   **New in Django 5.2 LTS:** You can define a table whose Primary Key is a combination of two or more columns (e.g., `order_id` + `product_id` in an order line-item table) using `pk = models.CompositePrimaryKey("order_id", "product_id")`.
*   *Alternative prior to 5.2:* Use the standard `id` Primary Key alongside `models.UniqueConstraint(fields=["order", "product"], name="unique_order_product")`.

---
### 1.3. The 3 Core Relationships: Raw SQL vs Django ORM Side-by-Side
Let's look at how a database actually creates **1:1**, **1:N**, and **M:N** relationships in SQL, and how Django's ORM expresses the exact same schema in Python.

#### A. One-to-One (`1:1`) — `User` and `Profile`
Notice how a `1:1` relationship in SQL is simply a **Foreign Key with a `UNIQUE` constraint**!

```sql
-- RAW SQL:
CREATE TABLE users (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    username VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE profiles (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    bio TEXT NOT NULL,
    -- UNIQUE + REFERENCES makes this strictly 1-to-1!
    user_id BIGINT NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE
);
```

```python
# DJANGO ORM EQUIVALENT (models.py):
from django.db import models

class User(models.Model):
    # Django automatically creates 'id = models.BigAutoField(primary_key=True)'
    username = models.CharField(max_length=150, unique=True)

class Profile(models.Model):
    bio = models.TextField()
    user = models.OneToOneField(User, on_delete=models.CASCADE)
```

#### B. One-to-Many (`1:N`) — `Category` and `Product`
Remember the Golden Rule: **The Foreign Key always goes on the "Many" table (`Product`)**, without a `UNIQUE` constraint so many products can point to the same category.

```sql
-- RAW SQL:
CREATE TABLE categories (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    -- Many products can point to the same category_id!
    category_id BIGINT NOT NULL REFERENCES categories(id) ON DELETE PROTECT
);
```

```python
# DJANGO ORM EQUIVALENT (models.py):
class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)

class Product(models.Model):
    title = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.PROTECT)
```

#### C. Many-to-Many (`M:N`) — `Article` and `Tag`
In SQL, you **must** create a 3rd junction table (`article_tags`). In Django, writing `models.ManyToManyField` tells Django to **automatically create and manage that 3rd junction table for you behind the scenes**!

```sql
-- RAW SQL (Requires 3 tables!):
CREATE TABLE articles (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    title VARCHAR(200) NOT NULL
);

CREATE TABLE tags (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(50) NOT NULL UNIQUE
);

-- The Junction / Join Table
CREATE TABLE articles_tags (
    id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    article_id BIGINT NOT NULL REFERENCES articles(id) ON DELETE CASCADE,
    tag_id BIGINT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    UNIQUE (article_id, tag_id) -- Prevent tagging the same article twice with the same tag
);
```

```python
# DJANGO ORM EQUIVALENT (models.py):
class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)

class Article(models.Model):
    title = models.CharField(max_length=200)
    # Django automatically builds the 'articles_tags' junction table in SQL!
    tags = models.ManyToManyField(Tag)
```

---
### 1.4. Hands-On: How an ORM Works Under the Hood (and SQL Injection)
To truly appreciate what Django's ORM does for you, run this pure Python 3.12 script using Python's built-in `sqlite3` library. It creates an in-memory database, creates tables, inserts rows, and queries them using raw SQL:
```python
# save as: db_bridge_demo.py
import sqlite3

# 1. Connect to an in-memory SQLite database
conn = sqlite3.connect(":memory:")
# Allow accessing columns by name like a dict: row["title"]
conn.row_factory = sqlite3.Row
cursor = conn.cursor()

# 2. Create Tables (DDL - Data Definition Language)
cursor.execute("""
CREATE TABLE authors (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);
""")

cursor.execute("""
CREATE TABLE books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    price REAL NOT NULL,
    author_id INTEGER NOT NULL,
    FOREIGN KEY (author_id) REFERENCES authors (id) ON DELETE CASCADE
);
""")

# 3. Insert Data safely using Parameterized Queries (?)
cursor.execute("INSERT INTO authors (name) VALUES (?)", ("Guido van Rossum",))
guido_id = cursor.lastrowid  # Primary Key = 1

cursor.execute(
    "INSERT INTO books (title, price, author_id) VALUES (?, ?, ?)",
    ("Python 3.12 Deep Dive", 39.99, guido_id),
)
cursor.execute(
    "INSERT INTO books (title, price, author_id) VALUES (?, ?, ?)",
    ("Django 5.2 LTS Mastery", 49.99, guido_id),
)
conn.commit()

# 4. Query Data with a SQL JOIN
cursor.execute("""
SELECT books.id, books.title, books.price, authors.name AS author_name
FROM books
INNER JOIN authors ON books.author_id = authors.id
WHERE books.price > ?
""", (40.00,))

for row in cursor.fetchall():
    print(dict(row))
    # {'id': 2, 'title': 'Django 5.2 LTS Mastery', 'price': 49.99, 'author_name': 'Guido van Rossum'}

conn.close()
```

#### Why the Django ORM Exists (and How It Protects You)
Look at step 3 & 4 above:

1. **Boilerplate:** Writing `CREATE TABLE`, `INSERT INTO`, and `INNER JOIN` strings manually for 50 models in an industrial app becomes unmaintainable.
2. **Database Portability:** Notice `AUTOINCREMENT` in SQLite vs `GENERATED ALWAYS AS IDENTITY` in PostgreSQL. Raw SQL dialects differ between databases. Django's ORM writes the exact dialect for whichever database you configure!
3. **SQL Injection Protection:**
   * If a developer foolishly uses an f-string in SQL:
     `f"SELECT * FROM users WHERE username = '{user_input}'"`
   * And a hacker types `' OR '1'='1` as their username, the SQL becomes:
     `SELECT * FROM users WHERE username = '' OR '1'='1'` — **returning every user in the database!**
   * **Django's ORM NEVER uses string concatenation for values.** When you write `User.objects.filter(username=user_input)`, Django always sends the SQL structure and the data parameters separately (parameterized queries), making SQL Injection impossible in standard ORM queries.

---
## 2. HTML Basics for Backend Engineers (Deep Dive)
When a user interacts with a classic web page, your Django server and the browser play a game of ping-pong using HTML and HTTP Forms.

### 2.1. Semantic HTML5 Structure & Attributes
Modern HTML5 uses **semantic tags** (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) alongside generic containers (`<div>` for block-level boxes, `<span>` for inline text) so the document is clean and structured:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Issue Tracker | Django 5.2</title>
</head>
<body>
    <!-- Top Navigation Bar -->
    <header>
        <nav>
            <a href="/">Home</a>
            <a href="/issues/">All Issues</a>
            <a href="/issues/new/" class="btn-primary">New Issue</a>
        </nav>
    </header>

    <!-- Main Page Content -->
    <main id="content">
        <h1>Open Issues</h1>

        <!-- HTML Table (Very common in backend admin & dashboards) -->
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Title</th>
                    <th>Status</th>
                </tr>
            </thead>
            <tbody>
                <tr data-issue-id="101">
                    <td>#101</td>
                    <td><a href="/issues/101/">Login button broken on mobile</a></td>
                    <td><span class="badge-urgent">High</span></td>
                </tr>
            </tbody>
        </table>
    </main>

    <footer>
        <p>&copy; 2025 Acme Backend Systems</p>
    </footer>
</body>
</html>
```

#### Key HTML Attributes Every Backend Dev Should Know

*   **`href="/issues/101/"`**: Used on `<a>` tags. Tells the browser where to send a **`GET`** request when clicked.
*   **`src="/static/img/logo.png"`**: Used on `<img>` and `<script>` tags. Tells the browser to immediately fire a secondary **`GET`** request to download that image or script.
*   **Boolean Attributes (`required`, `disabled`, `readonly`, `checked`, `selected`, `multiple`)**:
    *   Notice these do not need `="true"`. Their mere presence activates them!
    *   *Important Backend Trap:* If an `<input name="username" value="alice" disabled>` has the **`disabled`** attribute, the browser **will NOT send it** in the `POST` request! If you want the user to see a field without editing it *and* still send its value in `POST`, use **`readonly`**, not `disabled`.

---
### 2.2. Deep Dive: HTML Forms & How Browsers Encode HTTP Payloads
Let's look at every `<input>` type, including **radio buttons**, **checkboxes**, and **multi-selects**, and see what the browser actually sends over the network to Django.

```html
<form action="/profile/update/" method="POST" enctype="multipart/form-data">

    <!-- 1. Standard Text / Email / Password / Number / Date -->
    <label for="full-name">Full Name:</label>
    <input type="text" id="full-name" name="full_name" value="Alice Smith" required>

    <label for="birth-date">Birth Date:</label>
    <input type="date" id="birth-date" name="birth_date" value="1998-04-15">
    <!-- Sends string in ISO format: birth_date="1998-04-15" -->

    <!-- 2. Radio Buttons (User can pick ONLY ONE option in the same 'name' group) -->
    <p>Subscription Tier:</p>
    <label>
        <input type="radio" name="plan" value="free"> Free
    </label>
    <label>
        <input type="radio" name="plan" value="pro" checked> Pro ($10/mo)
    </label>
    <!-- Because both share name="plan", only the checked one is sent: plan="pro" -->

    <!-- 3. Single Boolean Checkbox -->
    <label>
        <input type="checkbox" name="newsletter" value="yes" checked>
        Subscribe to weekly newsletter
    </label>
    <!-- BACKEND TRAP:
         If checked -> browser sends newsletter="yes"
         If UNCHECKED -> browser sends NOTHING AT ALL (key "newsletter" is completely absent from request.POST!)
    -->

    <!-- 4. Multiple Checkboxes sharing the same 'name' -->
    <p>Select Your Skills:</p>
    <label><input type="checkbox" name="skills" value="python" checked> Python</label>
    <label><input type="checkbox" name="skills" value="django" checked> Django</label>
    <label><input type="checkbox" name="skills" value="rust"> Rust</label>
    <!-- If both Python and Django are checked, the browser sends the key TWICE:
         skills=python&skills=django
    -->

    <!-- 5. Dropdown Select & Multi-Select -->
    <label for="role-select">Primary Role:</label>
    <select id="role-select" name="role">
        <option value="backend" selected>Backend Engineer</option>
        <option value="devops">DevOps Engineer</option>
    </select>

    <!-- 6. File Upload -->
    <label for="avatar-file">Profile Picture:</label>
    <input type="file" id="avatar-file" name="avatar" accept="image/png, image/jpeg">

    <!-- 7. Buttons inside a <form> -->
    <!-- Default type inside a <form> is "submit"! -->
    <button type="submit">Save Profile</button>
    <!-- Use type="button" if you DON'T want clicking it to submit the form -->
    <button type="button">Cancel</button>
</form>
```

---
### 3.3. The 3 Ways a Browser Packages Form Data into an HTTP Request
When the user clicks `<button type="submit">`, the browser looks at the `<form>` attributes (`method` and `enctype`) and builds the HTTP request in one of three ways:

#### Case A: `method="GET"` (Search & Filter Forms)
Suppose you have a product filter form:

```html
<form action="/products/" method="GET">
    <input type="text" name="q" value="mechanical keyboard">
    <select name="sort">
        <option value="price_asc" selected>Lowest Price</option>
    </select>
    <button type="submit">Search</button>
</form>
```

*   **What the browser sends:** No request body! It URL-encodes the inputs (`?key=value&key2=value2`) and appends them to the URL path:

    ```http
    GET /products/?q=mechanical+keyboard&sort=price_asc HTTP/1.1
    Host: localhost:8000
    ```

*   **Why use `GET` for search/filtering?** Because the search parameters live right in the URL (`?q=mechanical+keyboard&sort=price_asc`), the user can **bookmark** the search results page or **copy-paste the link** to a friend!
*   **How Django reads it:** `request.GET["q"]` → `"mechanical keyboard"`.

---
#### Case B: `method="POST"` with Default Encoding (`application/x-www-form-urlencoded`)
If a `<form method="POST">` does **not** upload files, the browser uses `application/x-www-form-urlencoded` by default:

```http
POST /profile/update/ HTTP/1.1
Host: localhost:8000
Content-Type: application/x-www-form-urlencoded
Content-Length: 76

full_name=Alice+Smith&birth_date=1998-04-15&plan=pro&skills=python&skills=django
```

**Crucial Django Insight — Why `request.POST` is a `QueryDict` (Not a normal `dict`):**

Look at the end of that payload: `skills=python&skills=django`.
In a standard Python `dict`, keys must be unique—you cannot have `"skills"` twice.
Because HTML forms can send multiple values for the same `name` (checkboxes or `<select multiple>`), Django stores `request.GET` and `request.POST` in a special data structure called a **`QueryDict`**:

*   `request.POST.get("skills")` → returns only the *last* value (`"django"`).
*   `request.POST.getlist("skills")` → returns the full list `["python", "django"]`!
*   **Note also:** Everything in `request.GET` and `request.POST` arrives as a **string** (`"42"`, not `42`). Django Forms (Phase 2.5) automatically validate and convert these strings into proper Python `int`, `bool`, and `date` objects for you.

---
#### Case C: `method="POST"` with `enctype="multipart/form-data"` (File Uploads)
You cannot easily URL-encode a 5 MB JPEG image into `key=value` text. When you add `enctype="multipart/form-data"`, the browser splits the HTTP body into separate "parts" separated by a boundary string:

```http
POST /profile/update/ HTTP/1.1
Host: localhost:8000
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="full_name"

Alice Smith
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="avatar"; filename="photo.png"
Content-Type: image/png

<raw binary bytes of photo.png...>
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

*   **How Django reads it:** Text fields still appear in `request.POST["full_name"]`, while uploaded files appear in **`request.FILES["avatar"]`**!
*   **Classic Bug:** If your HTML `<form>` has `<input type="file" name="avatar">`, **and you forget `enctype="multipart/form-data"`** on the `<form>` tag, `request.FILES` will always be empty (`{}`)!

---
## 3. JSON (JavaScript Object Notation) Basics (Deep Dive)

In modern backend engineering, you will spend just as much time (if not more) dealing with **JSON payloads** as you do with HTML forms.

### 3.1. Why JSON Won the Web

When a user opens the **Spotify iOS App**, a **React Single-Page Application**, or when **Stripe's server** sends a webhook to your **Django server**, sending a full `<html><body>...</body></html>` visual page makes no sense. The mobile app already has its own UI—it only wants the **raw structured data**.

JSON is the universal data contract between systems:

*   **Request Header:** `Content-Type: application/json` (Client telling Django: *"My request body is JSON"*).
*   **Accept Header:** `Accept: application/json` (Client telling Django: *"Please send me back JSON"*).
*   **Response Header:** `Content-Type: application/json` (Django telling Client: *"Here is your JSON response"*).

---

### 3.2. Deep Dive: JSON Data Types, Nesting & Edge Cases

Let's look at a realistic, industrial e-commerce order payload in JSON:

```json
{
  "order_id": "ord_987654321",
  "customer": {
    "id": 42,
    "email": "alice@example.com",
    "is_vip": true
  },
  "line_items": [
    {
      "product_id": 101,
      "title": "Python 3.12 Deep Dive",
      "quantity": 2,
      "unit_price": "39.99"
    },
    {
      "product_id": 102,
      "title": "Django 5.2 LTS Mastery",
      "quantity": 1,
      "unit_price": "49.99"
    }
  ],
  "discount_code": null,
  "total_cents": 12997
}
```

#### Industrial Backend Insight: Why is `"unit_price"` a String `"39.99"` or Integer Cents `12997`?

In Python (and JavaScript), standard floating-point numbers (`float`) have binary precision errors:

```python
>>> 0.1 + 0.2
0.30000000000000004
```

Because JSON's `number` type is parsed as a binary float by JavaScript browsers, industrial APIs (like Stripe, PayPal, and Django REST Framework) **never send money as a JSON float**. Instead, they either:

1. Send money as an **exact string** (`"39.99"`), which Django converts into a `decimal.Decimal("39.99")` object.
2. Or send money in **integer cents** (`12997` cents = `$129.97`).

---

### 3.3. Production JSON Handling in Python 3.12+

When your Django server receives a raw JSON string from an external client, you cannot trust that the client sent valid JSON. What if their network cut out mid-transmission and sent `{"username": "ali`?

If you call `json.loads('{"username": "ali')` without error handling, Python raises **`json.JSONDecodeError`**, which will crash your view with a `500 Internal Server Error` unless you catch it and return a `400 Bad Request`!

Run this script (`json_bridge_demo.py`) to master industrial JSON parsing, validation, and custom serialization:

```python
# save as: json_bridge_demo.py
import json
from datetime import datetime, timezone
from decimal import Decimal
from uuid import UUID, uuid4


# =====================================================================
# 1. Defensive Deserialization (Catching Malformed JSON from Clients)
# =====================================================================
def parse_api_payload(raw_body: str) -> tuple[dict | None, str | None]:
    """
    Safely parses a raw JSON request body.
    Returns (data_dict, error_message).
    """
    try:
        data = json.loads(raw_body)
        # Ensure the top-level JSON is an Object {...}, not a raw list or number!
        if not isinstance(data, dict):
            return None, "Expected a JSON object at the top level."
        return data, None
    except json.JSONDecodeError as exc:
        return None, f"Invalid JSON syntax at line {exc.lineno}, col {exc.colno}: {exc.msg}"


# Test with valid JSON
valid_payload = '{"username": "alice", "age": 28, "is_active": true}'
data, err = parse_api_payload(valid_payload)
print("Valid test:", data, "| Error:", err)

# Test with broken JSON (trailing comma + single quotes)
broken_payload = "{'username': 'alice',}"
data, err = parse_api_payload(broken_payload)
print("Broken test:", data, "| Error:", err)


# =====================================================================
# 2. Custom JSON Encoder for Backend Types (Decimal, datetime, UUID)
# =====================================================================
# In a real backend, your database rows contain Decimal, datetime, and UUID objects.
# Standard json.dumps() fails on all three of these!
class BackendJSONEncoder(json.JSONEncoder):
    """
    Custom encoder that teaches Python's json module how to serialize
    Decimal, datetime, and UUID objects—just like Django's DjangoJSONEncoder!
    """
    def default(self, obj):
        if isinstance(obj, Decimal):
            return str(obj)  # Preserve exact decimal precision as string
        if isinstance(obj, datetime):
            return obj.isoformat()  # Standard ISO-8601 format: "2025-05-10T14:30:00+00:00"
        if isinstance(obj, UUID):
            return str(obj)
        return super().default(obj)


order_record = {
    "id": uuid4(),
    "total": Decimal("129.97"),
    "created_at": datetime.now(timezone.utc),
    "items": ["Python Book", "Django Book"],
}

# Serialize using cls=BackendJSONEncoder
serialized_order = json.dumps(order_record, cls=BackendJSONEncoder, indent=2)
print("\nSerialized Backend Order:")
print(serialized_order)
```

**How Django Uses This:**

In Phase 2.1, when you return a `JsonResponse(order_record)` in Django, Django automatically uses its built-in `DjangoJSONEncoder` (which works just like `BackendJSONEncoder` above) to seamlessly convert `datetime`, `date`, `UUID`, and `Decimal` objects into valid JSON!

---

## Summary: HTML Forms vs JSON APIs in Django

Before we enter **Phase 2.1**, keep this comparison chart in mind—it explains the two major ways clients send data to Django:

| Feature | Traditional HTML Form (`Phase 2`) | Modern JSON API (`Phase 3 - DRF`) |
| :--- | :--- | :--- |
| **Client** | Standard Web Browser (`<form>`) | React/Vue, iOS/Android App, or another server |
| **Request `Content-Type`** | `application/x-www-form-urlencoded` or `multipart/form-data` | `application/json` |
| **Where Django reads data** | `request.POST` & `request.FILES` | `json.loads(request.body)` (or `request.data` in DRF) |
| **Incoming Data Types** | Everything arrives as `str` (or list of `str`) | Native `str`, `int`, `float`, `bool`, `None`, `list`, `dict` |
| **What Django validates with** | `forms.Form` / `forms.ModelForm` | `serializers.Serializer` / `ModelSerializer` |
| **Response `Content-Type`** | `text/html` (or `302 Redirect`) | `application/json` (`200 OK`, `201 Created`, etc.) |

---

## Knowledge Check

Let's verify your mastery of the Bridge concepts:

1. **Database Constraints & `on_delete`:** In an e-commerce database, a `Customer` has many `Orders`. When configuring the `ForeignKey` on the `Order` model pointing to `Customer`, why would choosing `on_delete=models.CASCADE` be dangerous for the company's accounting records? Which `on_delete` option should you choose instead?
2. **Many-to-Many Under the Hood:** Why can't a relational database connect `Students` and `Courses` (an `M:N` relationship) using just two tables? What is the third table called, and what two Foreign Keys does it hold?
3. **HTML Form Checkboxes & `QueryDict`:**
   * If an HTML form has `<input type="checkbox" name="skills" value="python" checked>` and `<input type="checkbox" name="skills" value="sql" checked>`, why will `request.POST.get("skills")` only give you `"sql"`? What method on `request.POST` must you call to get `["python", "sql"]`?
   * What happens in `request.POST` if a user leaves a checkbox completely **unchecked**?
4. **HTML File Uploads:** A developer writes `<form action="/upload/" method="POST">` with `<input type="file" name="resume">`. When submitted, `request.FILES` in Django is completely empty. What attribute is missing from the `<form>` tag?
5. **JSON & Backend Types:** Why do industrial backends serialize money (`Decimal("19.99")`) as `"19.99"` (string) or `1999` (integer cents) in JSON instead of a float `19.99`? And what Python exception is raised if `json.loads()` receives corrupted JSON?

---

## Hands-On Practice Exercise

Create a small Python file (`bridge_exercise.py`) and complete these two tasks:

1. **Task 1 (SQLite M:N Relationship):**
   * Using Python's built-in `sqlite3` module (with `":memory:"`), create three tables:
     * `students` (`id`, `name`)
     * `courses` (`id`, `title`)
     * `enrollments` (`id`, `student_id`, `course_id`)
   * Insert 1 student (`"Alice"`) and 2 courses (`"Python 3.12"` and `"Django 5.2 LTS"`).
   * Insert 2 rows into `enrollments` linking Alice to both courses.
   * Run a `SELECT` query joining all three tables to print every course Alice is enrolled in.
2. **Task 2 (JSON Payload Validator):**
   * Write a function `validate_product_json(raw_json: str) -> dict` that:
     * Uses `json.loads()` inside a `try/except json.JSONDecodeError` block.
     * Checks that `"title"` (a `str`) and `"price"` (a `str` that can be converted to `Decimal`) exist in the parsed dictionary.
     * Converts `"price"` into a `decimal.Decimal` object and returns the cleaned dictionary.
