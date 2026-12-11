Welcome to the start of your **Django (5.2 LTS / 6.0)** journey!

Before we write our first line of Django code, we need to lock in the **four foundational pillars** of backend web development. Django is a framework that sits at the intersection of **HTTP** (network requests), **Relational Databases** (SQL storage), **HTML** (browser interfaces), and **JSON** (API data exchange).

```
                     ┌──────────────────────────┐
                     │    1. HTTP Protocol      │
                     │ (Requests, Status, Auth) │
                     └────────────┬─────────────┘
                                  │
┌─────────────────────────┐       ▼        ┌─────────────────────────┐
│    3. HTML & Forms      │ ◄───────────►  │     DJANGO BACKEND      │
│ (Server-Side Rendering) │                │   (Python 3.12+ / 5.2)  │
└─────────────────────────┘       ▲        └────────────┬────────────┘
                                  │                     │
                     ┌────────────┴─────────────┐       ▼
                     │     4. JSON Payloads     │  ┌─────────────────────────┐
                     │   (REST APIs & Mobile)   │  │ 2. Relational Database  │
                     └──────────────────────────┘  │  (Tables, PK, FK, ORM)  │
                                                   └─────────────────────────┘
```
Let’s master each of these four pillars from a backend engineer's perspective.

---
## 1. HTTP Fundamentals
**HTTP (HyperText Transfer Protocol)** is the language browsers (clients) and Django (the server) use to talk to each other.

### 1. The Request / Response Cycle
Every interaction in Django follows one strict rule: **The client always speaks first.**

1. **Client sends an HTTP Request** to a specific URL (e.g., `https://example.com/products/42/`).
2. **Django receives the request**, parses it into an `HttpRequest` object, queries the database if needed, and builds an `HttpResponse`.
3. **Django sends the HTTP Response** back to the client, and the connection closes.

> **Key Concept — HTTP is Stateless:** By default, the server completely forgets who the client is the millisecond the response is sent. If the same user clicks another link 1 second later, Django treats it as a brand-new stranger—unless we use **Cookies** or **Tokens** (covered below).

---
### 2. Anatomy of an HTTP Request & Response
What does an HTTP message actually look like on the wire? It is just plain text divided into three parts:
```http
POST /accounts/login/ HTTP/1.1              <-- 1. START LINE (Method + Path + Protocol)
Host: example.com                           <-- 2. HEADERS (Metadata key-value pairs)
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 35
                                            <-- (Blank line separating headers from body)
username=alice&password=secret123           <-- 3. BODY (Optional payload data)
```

And here is what Django sends back as an **HTTP Response**:
```http
HTTP/1.1 200 OK                             <-- 1. STATUS LINE (Protocol + Code + Text)
Content-Type: text/html; charset=utf-8      <-- 2. HEADERS
Set-Cookie: sessionid=xyz987; HttpOnly
                                            <-- (Blank line)
<!DOCTYPE html>                             <-- 3. BODY (The HTML or JSON content)
<html><body><h1>Welcome, Alice!</h1></body></html>
```

---
### 3. HTTP Methods (Verbs)
When a client sends a request, the **HTTP Method** tells Django _what action_ the client wants to perform.

|Method|Purpose|Has Request Body?|Safe? (No data changed)|Idempotent? (Repeating gives same result)|Django Usage|
|---|---|---|---|---|---|
|**`GET`**|Retrieve data (read-only)|No|Yes|Yes|Loading a web page, searching, fetching API data|
|**`POST`**|Create a new resource or submit data|Yes|No|No (Submitting twice creates 2 records!)|Submitting a registration form, creating an order|
|**`PUT`**|Replace an _entire_ existing resource|Yes|No|Yes|Replacing all fields of a user profile via API|
|**`PATCH`**|Partially update an existing resource|Yes|No|Yes|Updating _only_ a user's email address via API|
|**`DELETE`**|Delete a resource|Usually No|No|Yes|Deleting a blog post or comment|

> **Backend Golden Rule:** Never use a `GET` request to change or delete data in your database! Search engines and browser pre-fetchers automatically click `GET` links—if `/post/5/delete/` is a `GET` request, a web crawler could accidentally wipe out your database. State-changing actions must always use `POST`, `PUT`, `PATCH`, or `DELETE`.

---
### 4. Essential HTTP Status Codes
Every response from Django includes a 3-digit **Status Code** so the client knows immediately if the request succeeded or failed.

|Category|Code|Name|Meaning & When You Use It in Django|
|---|---|---|---|
|**2xx (Success)**|**`200`**|**OK**|Standard success for `GET`, `PUT`, or `PATCH`.|
||**`201`**|**Created**|A new database record was successfully created (after a `POST` in DRF).|
||**`204`**|**No Content**|Request succeeded, nothing to return in body (used after `DELETE`).|
|**3xx (Redirection)**|**`301`**|**Moved Permanently**|URL changed forever. Browsers cache this redirect.|
||**`302`**|**Found (Temporary Redirect)**|Standard Django redirect after submitting a form (`redirect('/dashboard/')`).|
|**4xx (Client Error)**|**`400`**|**Bad Request**|Client sent invalid data (e.g., missing required field, invalid email).|
||**`401`**|**Unauthorized**|_"Who are you?"_ — Client is not logged in / invalid JWT token.|
||**`403`**|**Forbidden**|_"I know who you are, but you aren't allowed here."_ (e.g., standard user trying to delete an admin's post, or missing CSRF token).|
||**`404`**|**Not Found**|URL doesn't exist, or database record ID wasn't found (`get_object_or_404`).|
|**5xx (Server Error)**|**`500`**|**Internal Server Error**|**Your Python code crashed** (unhandled exception, bug in your view, or DB is down).|

---
### 5. HTTP Headers & Cookies

#### Headers
Headers are key-value metadata sent alongside requests and responses. In Django, you inspect request headers via `request.headers`.

- **`Content-Type`**: Tells the receiver what format the body is in:
    - `text/html` →→ HTML webpage
    - `application/json` →→ JSON API payload
    - `application/x-www-form-urlencoded` →→ Standard HTML form submission
    - `multipart/form-data` →→ HTML form with file/image uploads
- **`Authorization`**: Carries API credentials (e.g., `Authorization: Bearer <jwt_token>`).
- **`User-Agent`**: Identifies the client's browser/device.

#### Cookies (How Stateful Sessions Work Over Stateless HTTP)
How does Django remember you are logged in as you click from page to page?
```text
1. User logs in:       Browser ──(POST /login/ user+pass)──────────► Django
2. Django creates a    Browser ◄─(Set-Cookie: sessionid=abc123xyz)── Django (Saves abc123xyz in DB)
   Session in DB:
3. Next page click:    Browser ──(GET /profile/ Cookie: sessionid)─► Django (Looks up abc123xyz -> It's Alice!)
```

When Django sets a cookie, it uses three critical security flags that you will configure in `settings.py`:
1. **`HttpOnly`**: Prevents client-side JavaScript (`document.cookie`) from reading the cookie (protects against XSS attacks).
2. **`Secure`**: Ensures the cookie is only transmitted over encrypted `HTTPS` connections.
3. **`SameSite`**: Controls whether cookies are sent with cross-site requests (`Lax` or `Strict`), helping prevent CSRF attacks.

---
## 2. Relational Database Fundamentals
A web application is useless if data disappears when the server restarts. Backend engineers store structured data in **Relational Database Management Systems (RDBMS)** like **PostgreSQL** (industrial standard) or **SQLite** (Django's built-in development database).

### 1. Tables, Rows, and Columns
A relational database organizes data into **Tables** (also called _Relations_). Think of a table as a strict spreadsheet where every column has a specific data type.

**Table: `users`**
```
           Column (Field)    Column (Field)          Column (Field)
                 │                 │                       │
                 ▼                 ▼                       ▼
        ┌────────────────┬──────────────────┬─────────────────────────────┐
        │ id (PK, INT)   │ username (TEXT)  │ email (TEXT, UNIQUE)        │
        ├────────────────┼──────────────────┼─────────────────────────────┤
Row 1 ─►│ 1              │ alice_dev        │ alice@example.com           │
Row 2 ─►│ 2              │ bob_builder      │ bob@example.com             │
Row 3 ─►│ 3              │ charlie_py       │ charlie@example.com         │
        └────────────────┴──────────────────┴─────────────────────────────┘
```

- **Table**: Represents a single entity type (e.g., `users`, `products`, `orders`).
- **Column (Field / Attribute)**: Defines a single property and its strict data type (e.g., `INT`, `VARCHAR(150)`, `BOOLEAN`, `TIMESTAMP`).
- **Row (Record / Tuple)**: A single instance of that entity (e.g., User #1, Alice).

---
### 2. Primary Keys (PK) and Foreign Keys (FK)

#### Primary Key (PK)
A **Primary Key** is a column (or set of columns) that **uniquely identifies every single row** in a table.

- **Rules of a PK:** It must be **UNIQUE** and **NOT NULL** (never empty). Two rows can never share the same Primary Key.
- In Django, if you don't specify a Primary Key, Django automatically adds an `id` column (`BigAutoField`—a 64-bit auto-incrementing integer: `1, 2, 3, ...`) to every table.

> **Version Flag — `[Django 5.2 LTS+]` Composite Primary Keys:**  
> Historically (Django 1.0 through 5.1), every Django model was forced to have a **single-column** Primary Key. Starting in **Django 5.2 LTS**, Django introduced `models.CompositePrimaryKey("col1", "col2")`, allowing a combination of two or more columns to act together as the table's Primary Key! (We will see this in action in Phase 2.3).

#### Foreign Key (FK)
A **Foreign Key** is a column in one table that **points to the Primary Key of another table**. This is what makes a database _relational_.

- The database enforces **Referential Integrity**: you cannot insert an order with `user_id = 999` if user `999` does not exist in the `users` table!

---
### 3. The 3 Core Database Relationships
Every complex system on Earth—whether Amazon, Netflix, or Instagram—is built by combining just three types of table relationships:

#### Relationship 1: One-to-One (1:1)
One row in Table A is linked to **at most one** row in Table B, and vice versa.

- _Real-world example:_ A `User` has one `Passport` (or one `UserProfile`).
- _How it works in the DB:_ Table B has a `user_id` Foreign Key column with a **`UNIQUE` constraint** on it (so no two profiles can point to the same user).

```
┌─────────────────┐          1 : 1          ┌──────────────────────────────┐
│ users           │                         │ profiles                     │
├─────────────────┤                         ├──────────────────────────────┤
│ id (PK) = 1     │◄────────────────────────│ id (PK) = 10                 │
│ username: alice │                         │ bio: "Backend Engineer"      │
└─────────────────┘                         │ user_id (FK, UNIQUE) = 1     │
                                            └──────────────────────────────┘
```

#### Relationship 2: One-to-Many (1:N)
The Most Common Relationship!

One row in Table A can be linked to **many** rows in Table B, but each row in Table B belongs to **only one** row in Table A.

- _Real-world example:_ One `Author` writes many `Books`, but each `Book` here has one primary `Author`. One `Customer` places many `Orders`.
- _Golden Rule of 1:N:_ **The Foreign Key ALWAYS goes on the "Many" side!**

```
┌─────────────────┐          1 : N          ┌──────────────────────────────┐
│ authors (ONE)   │                         │ books (MANY)                 │
├─────────────────┤                         ├──────────────────────────────┤
│ id (PK) = 1     │◄───┐                    │ id (PK) = 101                │
│ name: "Guido"   │    │                    │ title: "Python 3.12 Guide"   │
└─────────────────┘    │                    │ author_id (FK) = 1           │
                       │                    ├──────────────────────────────┤
                       │                    │ id (PK) = 102                │
                       └────────────────────│ title: "Mastering Django"    │
                                            │ author_id (FK) = 1           │
                                            └──────────────────────────────┘
```

#### Relationship 3: Many-to-Many (M:N)
One row in Table A can link to **many** rows in Table B, AND one row in Table B can link to **many** rows in Table A.

- _Real-world example:_ A `Student` enrolls in many `Courses`, and a `Course` has many `Students`. A `BlogPost` has many `Tags`, and a `Tag` belongs to many `BlogPosts`.
- _How it works in the DB:_ Relational databases cannot store lists inside a single column. Instead, M:N requires a third table in the middle called a **Junction Table** (or **Join / Through Table**) that holds two Foreign Keys!

---
### 4. What is an ORM (Object-Relational Mapper)?
Normally, to talk to a relational database, you have to write **SQL (Structured Query Language)** strings:
```SQL
SELECT id, username, email FROM users WHERE is_active = TRUE ORDER BY id DESC;
```

Writing raw SQL strings everywhere in a large application is tedious, error-prone, and ties you to one specific database vendor.
Django includes a world-class **ORM (Object-Relational Mapper)**. An ORM is a translator between **Python OOP** and **Relational SQL Tables**:

|Relational Database Concept|Django ORM (Python OOP) Concept|
|---|---|
|**Database Table** (`books`)|**Python Class** (`class Book(models.Model):`)|
|**Table Column** (`title VARCHAR(200)`)|**Class Attribute** (`title = models.CharField(max_length=200)`)|
|**Table Row** (Record `#101`)|**Python Object Instance** (`book = Book.objects.get(id=101)`)|
|**SQL Query** (`SELECT * FROM books...`)|**Python Method Call** (`Book.objects.filter(author_id=1)`)|

With the Django ORM, you write pure, clean Python:
```python
# You write this in Python:
active_users = User.objects.filter(is_active=True).order_by("-id")

# Django's ORM automatically translates it into SQL, sends it to PostgreSQL,
# and turns the resulting rows back into Python User objects!
```

---
## 3. HTML Basics for Backend Engineers
You do **not** need to be a CSS artist or frontend designer to be an industrial backend engineer. However, you **must** understand HTML structure and **HTML Forms** because:

1. Django's Server-Side Rendering (Templates) injects database data directly into HTML.
2. HTML `<form>` elements are the primary way browsers package user input into HTTP `POST` and `GET` requests.

### 1. The HTML5 Document Skeleton
Every valid webpage starts with this exact skeleton:

```HTML
<!DOCTYPE html> <!-- Tells the browser this is modern HTML5 -->
<html lang="en">
<head>
    <!-- Metadata for the browser & search engines (NOT visible on the page itself) -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Django App</title> <!-- Text shown in the browser tab -->
    <link rel="stylesheet" href="/static/css/style.css">
</head>
<body>
    <!-- Everything visible to the user goes inside the <body> -->
    <h1>Welcome to Backend Engineering</h1>
    <p>This paragraph is rendered by the server.</p>
</body>
</html>
```

---
### 2. Essential Structural & Text Tags + Attributes
HTML is made of **elements** wrapped in opening `<tag>` and closing `</tag>` brackets. Tags can have **attributes** (`key="value"`) inside the opening tag.
```HTML
<!-- 1. Layout & Grouping -->
<div id="main-container" class="card">
    <!-- <div> is a generic box used to group elements together -->
    <!-- id="main-container" must be UNIQUE on the page -->
    <!-- class="card" can be reused on many elements for styling -->

    <!-- 2. Headings (h1 is largest/most important, down to h6) -->
    <h1>Product Catalog</h1>
    <h2>Featured Items</h2>

    <!-- 3. Paragraphs & Inline Text -->
    <p>Learn <strong>Python 3.12</strong> and <em>Django 5.2 LTS</em>.</p>

    <!-- 4. Unordered Lists (<ul>) & Ordered Lists (<ol>) -->
    <ul>
        <li>First item</li>
        <li>Second item</li>
    </ul>

    <!-- 5. Links (Anchor tags: <a>) -->
    <!-- Clicking a link ALWAYS triggers an HTTP GET request to the href URL! -->
    <a href="/products/42/">View Product #42</a>

    <!-- 6. Images (<img> is self-closing—no </img> tag) -->
    <img src="/media/products/laptop.jpg" alt="Silver Laptop">
</div>
```

---
### 3. HTML Forms (CRITICAL for Backend Engineers)
If clicking an `<a href="...">` link always sends a `GET` request, how does a user send a `POST` request to log in, register, or create a blog post? **With an HTML `<form>`!**

Study this form carefully—every attribute here directly affects what Django receives on the backend:
```HTML
<!-- 
  action="/tasks/create/" -> The URL where the browser will send the HTTP request.
  method="POST"           -> The HTTP method to use (only "GET" or "POST" are supported by HTML forms).
  enctype="multipart/form-data" -> REQUIRED only when the form includes <input type="file">!
-->
<form action="/tasks/create/" method="POST" enctype="multipart/form-data">

    <!-- 1. Text Input -->
    <!-- 'for' on <label> matches 'id' on <input> (clicking label focuses the input) -->
    <!-- 'name="title"' is THE MOST IMPORTANT ATTRIBUTE FOR BACKEND! -->
    <!-- It becomes the dictionary key in Django: request.POST["title"] -->
    <label for="task-title">Task Title:</label>
    <input type="text" id="task-title" name="title" placeholder="Buy groceries" required>

    <!-- 2. Email & Password Inputs -->
    <label for="user-email">Notify Email:</label>
    <input type="email" id="user-email" name="notify_email">

    <label for="secret-pin">Access PIN:</label>
    <input type="password" id="secret-pin" name="pin">

    <!-- 3. Number Input -->
    <label for="task-priority">Priority (1-5):</label>
    <input type="number" id="task-priority" name="priority" min="1" max="5" value="3">

    <!-- 4. Multi-line Textarea (Note: has closing </textarea> tag) -->
    <label for="task-desc">Description:</label>
    <textarea id="task-desc" name="description" rows="4">Initial text</textarea>

    <!-- 5. Dropdown Select Menu -->
    <!-- If the user picks "In Progress", the browser sends status="in_progress" -->
    <label for="task-status">Status:</label>
    <select id="task-status" name="status">
        <option value="todo">To Do</option>
        <option value="in_progress">In Progress</option>
        <option value="done">Done</option>
    </select>

    <!-- 6. Hidden Input (Invisible to user, used for CSRF tokens or hidden IDs) -->
    <input type="hidden" name="project_id" value="99">

    <!-- 7. File Upload Input -->
    <label for="task-attachment">Attachment:</label>
    <input type="file" id="task-attachment" name="attachment">

    <!-- 8. Submit Button (Triggers the HTTP Request!) -->
    <button type="submit">Create Task</button>
</form>
```

#### The #1 Beginner Bug with HTML Forms: `id` vs `name`
- **`id="task-title"`** is only for the **browser** (CSS styling, JavaScript, and connecting `<label for="task-title">`). It is **never** sent to the server.
- **`name="title"`** is for the **backend server**. If you forget the `name` attribute on an `<input>`, the browser will completely ignore that field when building the HTTP request, and Django will never see the user's input!

#### How the Browser Packages Form Data into an HTTP Request
1. **If `<form method="GET" action="/search/">`** and `<input name="q" value="django">`:
    - The browser puts the form data into the **URL Query String**:
    - `GET /search/?q=django HTTP/1.1`
    - In Django, you read this from **`request.GET['q']`**.
2. **If `<form method="POST" action="/tasks/create/">`**:
    - The browser puts the form data into the **HTTP Request Body**:
    - `title=Buy+groceries&priority=3&status=in_progress&project_id=99`
    - In Django, you read this from **`request.POST['title']`** (and uploaded files from **`request.FILES['attachment']`**).

---
## 4. JSON (JavaScript Object Notation) Basics
When you build a modern API (in Phase 3 with Django REST Framework) that talks to a mobile app, a React/Vue frontend, or another backend service, you don't send HTML—you send **JSON**.

**JSON** is a lightweight, language-independent text format for storing and transporting data. Every programming language on Earth (Python, JavaScript, Go, Rust, Java, Swift) can read and write JSON natively.

### 1. JSON Syntax Rules vs Python Dictionary Syntax
JSON looks very similar to a Python `dict`, which makes it intuitive for Python developers—but **JSON is much stricter**.

Here is a valid JSON payload:
```JSON
{
  "user_id": 42,
  "username": "alice_dev",
  "price": 19.99,
  "is_active": true,
  "is_admin": false,
  "deleted_at": null,
  "roles": ["editor", "reviewer"],
  "profile": {
    "city": "New York",
    "github": "https://github.com/alice"
  }
}
```

Compare **Python `dict`** vs **JSON** side-by-side:

|Feature|Python `dict`|JSON|
|---|---|---|
|**Quotes for Strings/Keys**|Single `'key'` or Double `"key"` allowed|**MUST be double quotes `"key"`** (Single quotes are a syntax error!)|
|**Dictionary Keys**|Can be strings, ints, or tuples (`{1: "a"}`)|**Keys MUST be strings** (`{"1": "a"}`)|
|**Booleans**|Capitalized: `True`, `False`|**Lowercase: `true`, `false`**|
|**Empty / Null Value**|`None`|**`null`**|
|**Trailing Commas**|Allowed: `["a", "b",]`|**FORBIDDEN!** `["a", "b"]` (A trailing comma breaks JSON!)|
|**Comments**|`# Comment allowed`|**No comments allowed** in standard JSON|
|**Supported Data Types**|Everything (`set`, `tuple`, `datetime`, `Decimal`, custom objects)|**Only 6 types:** `string`, `number`, `boolean`, `null`, `array` (`[...]`), `object` (`{...}`)|

---
### 2. Working with JSON in Python 3.12+ (`json` Module)
Python comes with the built-in `json` standard library module. There are four core functions you need to know.

> **Memory Trick:** The **`s`** at the end of `dumps` and `loads` stands for **String**!
> 
> - **Serialization (Encoding):** Python Object →→ JSON String (`json.dumps`)
> - **Deserialization (Decoding):** JSON String →→ Python Object (`json.loads`)

```python
import json
from datetime import datetime, timezone

# ==========================================================
# 1. json.dumps() -> Python Dict to JSON String (Serialize)
# ==========================================================
python_user = {
    "user_id": 42,
    "username": "alice_dev",
    "is_active": True,          # Python True
    "deleted_at": None,         # Python None
    "skills": ("Python", "SQL") # Python tuple
}

# Convert Python dict into a JSON-formatted string (indent=2 makes it pretty)
json_string: str = json.dumps(python_user, indent=2)
print(type(json_string))  # <class 'str'>
print(json_string)
# Output notice:
# - True became true
# - None became null
# - Tuple ("Python", "SQL") became JSON Array ["Python", "SQL"]


# ==========================================================
# 2. json.loads() -> JSON String to Python Dict (Deserialize)
# ==========================================================
incoming_api_payload = '{"order_id": 505, "paid": true, "coupon": null, "items": ["book", "pen"]}'

parsed_data: dict = json.loads(incoming_api_payload)
print(type(parsed_data))          # <class 'dict'>
print(parsed_data["order_id"])    # 505
print(parsed_data["paid"])        # True (converted back to Python bool!)
print(parsed_data["coupon"])      # None (converted back to Python None!)


# ==========================================================
# 3. Handling Non-JSON Types (like datetime or UUID)
# ==========================================================
# JSON only knows 6 types. If you try to json.dumps() a Python datetime object
# directly, Python raises: TypeError: Object of type datetime is not JSON serializable.
event = {
    "event_name": "user_signup",
    "timestamp": datetime.now(timezone.utc)
}

# Solution in raw Python: pass default=str (converts unknown objects via str())
# (Note: In Django, JsonResponse and DRF Serializers handle datetime automatically!)
safe_json = json.dumps(event, default=str)
print(safe_json)
# {"event_name": "user_signup", "timestamp": "2025-05-10 14:30:00+00:00"}


# ==========================================================
# 4. json.dump() and json.load() -> Working with Files
# ==========================================================
# Write JSON directly to a file (no 's' in dump)
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(python_user, f, indent=2)

# Read JSON directly from a file (no 's' in load)
with open("config.json", "r", encoding="utf-8") as f:
    loaded_from_file = json.load(f)
```

---
## Knowledge Check
Test your understanding of these four prerequisites before we move on:

1. **HTTP:** Why is it dangerous to create a URL `/account/delete/` that deletes a user's account when accessed via an HTTP `GET` request? Which HTTP method(s) should be used instead?
2. **HTTP Status Codes:** What is the exact difference between **`401 Unauthorized`** and **`403 Forbidden`**? And what does **`500 Internal Server Error`** tell you about where the bug is?
3. **Databases:** You are designing a database for an e-commerce store. A `Category` (e.g., "Electronics") contains many `Products` (e.g., "Laptop", "Headphones"), and each `Product` belongs to one `Category`.
    - What kind of relationship is this (`1:1`, `1:N`, or `M:N`)?
    - Which table gets the Foreign Key column (`categories` or `products`)?
4. **HTML Forms:** A junior developer writes `<input type="text" id="username_input" required>` inside a `<form method="POST">`. When the form is submitted to Django, `request.POST` does not contain the username. Why?
5. **JSON:** Spot the **three syntax errors** in this JSON string:
```json
    {
      'product_name': "Mechanical Keyboard",
      "in_stock": True,
      "tags": ["wireless", "rgb",],
    }
```

---
## Practice Exercise
Try this quick exercise in your Python 3.12+ terminal or a scratch file (`phase1_practice.py`):

1. Create a Python dictionary representing a **Blog Post** with:
    - `id`: `101`
    - `title`: `"Getting Started with Django 5.2 LTS"`
    - `is_published`: `True`
    - `published_at`: `None`
    - `author`: a nested dictionary with `id` (`1`) and `username` (`"guido"`)
    - `tags`: a list of strings `["python", "django", "backend"]`
2. Use `json.dumps()` with `indent=2` to serialize it into a JSON string and print it.
3. Use `json.loads()` to parse that JSON string back into a new variable `parsed_post`, and print the author's username (`"guido"`) and the second tag (`"django"`).

---