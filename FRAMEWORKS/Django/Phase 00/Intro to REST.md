> [!abstract] Goal
> Understand what an API is, what "RESTful" actually means, and how to design clean resource-oriented endpoints. In Phase 05 you will build these with Django REST Framework (DRF). This note gives you the vocabulary and design rules first, so DRF feels like a tool for ideas you already understand.

---
## 1. What is an API?
An **API (Application Programming Interface)** is a defined way for one program to talk to another. A **web API** does this over HTTP.

| Concept | Meaning |
|---|---|
| **API provider** | The server that exposes data and operations (your Django app) |
| **API consumer** | Any client that calls it (React app, mobile app, another backend, a script) |
| **Contract** | The agreed URLs, methods, request formats, and response formats |

### Server-rendered vs API-driven

| | Server-rendered (Phases 01 to 04) | API-driven (Phase 05) |
|---|---|---|
| Response | Finished HTML | Data, usually JSON |
| Consumer | A human using a browser | Any program |
| Django builds | Templates | Serializers and views |
| Frontend | Django templates | React, Vue, mobile app, or anything else |

```mermaid
flowchart LR
    A[React app] --> D[Django API]
    B[Mobile app] --> D
    C[Third-party service] --> D
    D --> DB[(Database)]
```

One backend can serve many different clients. That is the main reason APIs exist.

---

## 2. What is REST?

**REST (Representational State Transfer)** is an architectural style described by Roy Fielding in his 2000 doctoral dissertation. It is not a protocol, a library, or a standard. It is a set of design constraints. An API that follows them is called **RESTful**.

The core idea: **everything is a resource**, identified by a URL. Clients interact with resources by exchanging **representations** (such as JSON) using a small, uniform set of operations (the HTTP methods).

| Term | Meaning | Example |
|---|---|---|
| **Resource** | A "thing" the API exposes | A book, a user, an order |
| **URI** | The address that identifies a resource | `/api/books/42/` |
| **Representation** | A snapshot of the resource's state in some format | `{"id": 42, "title": "Dune"}` |
| **Operation** | What to do with the resource, expressed by the HTTP method | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |

> [!note] REST in practice
> Most APIs called "REST APIs" follow the common conventions (resource URLs, HTTP methods, JSON, status codes) but not every constraint strictly. In practice, "REST API" usually means "a JSON API over HTTP organized around resources". That is what you will build.

---

## 3. The Six REST Constraints

| Constraint | Meaning | Practical effect |
|---|---|---|
| **1. Client-server** | Client and server are separate and evolve independently | Frontend and backend teams can work separately |
| **2. Stateless** | Each request carries everything needed to process it. The server stores no client session state between requests. | Easy to scale horizontally. Auth credentials are sent on **every** request. |
| **3. Cacheable** | Responses declare whether they can be cached | Use `Cache-Control` and `ETag` |
| **4. Uniform interface** | Consistent way to interact with all resources | Resource URLs, standard methods, standard status codes |
| **5. Layered system** | The client cannot tell whether it talks to the server directly or through proxies, CDNs, and load balancers | You can add Nginx, a CDN, or a gateway freely |
| **6. Code on demand** (optional) | Server may send executable code to the client | JavaScript in browsers. Rarely relevant to APIs. |

### Statelessness and sessions

Strict REST says the server should not remember the client between requests. This is why APIs typically authenticate with a **token** sent on every request (`Authorization: Bearer ...`) rather than a server-side session. Django's session authentication still works with DRF and is fine for browser-based clients on the same site, but it is not purely stateless.

> [!important] Stateless does not mean no database
> The server still stores resources (books, users) in a database. "Stateless" refers to **conversation state**, meaning the server does not remember what you did in your previous request. Any state needed for a request travels with the request.

### The uniform interface, in four parts

1. **Resource identification**: each resource has its own URI.
2. **Manipulation through representations**: clients change resources by sending representations (JSON).
3. **Self-descriptive messages**: each message says how to process it (`Content-Type`, status codes, methods).
4. **HATEOAS**: responses include links to related actions (covered later, rarely fully implemented).

---

## 4. Resources and URL Design

### Nouns, not verbs

The URL names the **thing**. The HTTP method is the **action**.

| Bad (RPC style) | Good (REST style) |
|---|---|
| `GET /getAllBooks` | `GET /books/` |
| `POST /createBook` | `POST /books/` |
| `GET /getBook?id=5` | `GET /books/5/` |
| `POST /updateBook/5` | `PUT` or `PATCH /books/5/` |
| `POST /deleteBook/5` | `DELETE /books/5/` |

### Collections and items

| URL | Represents |
|---|---|
| `/api/books/` | The **collection** of books |
| `/api/books/42/` | A single book (the **item**) |
| `/api/books/42/reviews/` | The reviews that belong to book 42 |
| `/api/books/42/reviews/7/` | Review 7 of book 42 |

### Naming conventions

- Use **plural nouns** for collections: `/books/`, not `/book/`.
- Use **lowercase**, with hyphens for multi-word names: `/order-items/`, not `/orderItems/` or `/order_items/`.
- Use identifiers in the path (`/books/42/`), and use the **query string** for filtering, sorting, and paging.
- Keep nesting shallow (one or two levels). `/books/42/reviews/` is fine. `/authors/1/books/42/reviews/7/comments/3/` is not.
- Do not put file extensions or verbs in the URL.
- Be consistent about trailing slashes. Django convention is a trailing slash (`APPEND_SLASH` redirects without one), and DRF's routers produce them.

### Choosing flat or nested URLs

If a resource has a globally unique ID, you can expose it directly, and also offer a filtered view:

```
GET /api/reviews/7/                  # direct access
GET /api/reviews/?book=42            # filter the collection
GET /api/books/42/reviews/           # nested convenience route
```

### Actions that do not fit CRUD

Sometimes you need an operation that is not plain create/read/update/delete (publish a post, cancel an order, reset a password). Options:

| Approach | Example | Comment |
|---|---|---|
| Model it as a sub-resource | `POST /orders/42/cancellation/` | Pure REST style |
| Use an action endpoint | `POST /orders/42/cancel/` | Pragmatic and very common. DRF supports this with `@action`. |
| Update a field | `PATCH /posts/5/` with `{"status": "published"}` | Good when the action is just a state change |

Use `POST` for these, since they change state and are not idempotent by default.

---

## 5. HTTP Methods Applied to Resources

| Operation | Method | URL | Success status | Body returned |
|---|---|---|---|---|
| List | `GET` | `/books/` | 200 | Array of books |
| Retrieve | `GET` | `/books/42/` | 200 | One book |
| Create | `POST` | `/books/` | 201 | The new book (plus `Location` header) |
| Replace | `PUT` | `/books/42/` | 200 | The updated book |
| Partial update | `PATCH` | `/books/42/` | 200 | The updated book |
| Delete | `DELETE` | `/books/42/` | 204 | None |

This is the standard CRUD mapping. DRF's `ModelViewSet` and routers generate exactly these routes.

```
GET     /api/books/        list
POST    /api/books/        create
GET     /api/books/42/     retrieve
PUT     /api/books/42/     update (replace)
PATCH   /api/books/42/     partial_update
DELETE  /api/books/42/     destroy
```

Reminders from HTTP:
- `GET` must be **safe**: it never changes data.
- `PUT` and `DELETE` must be **idempotent**: repeating them leaves the same final state.
- `POST` is neither safe nor idempotent. Retrying a failed `POST` might create duplicates (see idempotency keys, section 11).

### Example exchange

Create a book:

```http
POST /api/books/ HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...

{"title": "Dune", "author": 3, "price": "12.99"}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/books/42/

{
  "id": 42,
  "title": "Dune",
  "author": 3,
  "price": "12.99",
  "created_at": "2025-03-01T10:15:00Z"
}
```

---

## 6. Representations and JSON

A **representation** is the format in which a resource is sent. JSON is the standard for modern APIs.

```json
{
  "id": 42,
  "title": "Dune",
  "price": "12.99",
  "published": true,
  "tags": ["sci-fi", "classic"],
  "author": {
    "id": 3,
    "name": "Frank Herbert"
  }
}
```

### JSON data types

| JSON type | Python equivalent |
|---|---|
| object `{}` | `dict` |
| array `[]` | `list` |
| string | `str` |
| number | `int` / `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

JSON has **no date type, no decimal type, and no comments**. Conventions:
- Dates and times as **ISO 8601 strings**: `"2025-03-01T10:15:00Z"`. Prefer UTC.
- Money as a **string** (`"12.99"`) or as integer cents, to avoid floating point errors. DRF serializes `DecimalField` as a string by default.
- Use `snake_case` or `camelCase` for keys, but be **consistent**. DRF defaults to `snake_case`.

### Working with JSON in Python

```python
import json

data = json.loads('{"title": "Dune"}')    # string -> dict
text = json.dumps({"title": "Dune"})      # dict -> string
```

### Serialization

**Serialization** converts a Python object (such as a model instance) into a format that can be sent over the wire. **Deserialization** goes the other way and should also **validate** the incoming data.

```mermaid
flowchart LR
    A[Model instance] -- serialize --> B[Python dict] -- render --> C[JSON text]
    C -- parse --> D[Python dict] -- validate --> E[Model instance]
```

In Phase 05, DRF **serializers** do both jobs, much like Django forms do for HTML.

### Content negotiation

The client says what it wants, and the server says what it sent.

| Header | Direction | Meaning |
|---|---|---|
| `Accept: application/json` | Request | "I want JSON back" |
| `Content-Type: application/json` | Request | "The body I am sending is JSON" |
| `Content-Type: application/json` | Response | "The body I am returning is JSON" |

If the server cannot produce the requested format it can return **406 Not Acceptable**. If it cannot understand the request body's format it returns **415 Unsupported Media Type**.

---

## 7. Status Codes in APIs

A good API uses status codes **correctly**, so clients can react without parsing the body.

| Situation | Status |
|---|---|
| Successful read or update | `200 OK` |
| Resource created | `201 Created` (with `Location`) |
| Accepted for background processing | `202 Accepted` |
| Successful, nothing to return (delete) | `204 No Content` |
| Malformed JSON or invalid data | `400 Bad Request` |
| Missing or invalid credentials | `401 Unauthorized` |
| Authenticated but not allowed | `403 Forbidden` |
| Resource does not exist | `404 Not Found` |
| Method not supported on this URL | `405 Method Not Allowed` |
| Conflict (duplicate, version clash) | `409 Conflict` |
| Wrong `Content-Type` | `415 Unsupported Media Type` |
| Validation failure | `400` (DRF default) or `422` (common alternative) |
| Rate limit exceeded | `429 Too Many Requests` (with `Retry-After`) |
| Unexpected server bug | `500 Internal Server Error` |

> [!warning] Never return 200 for an error
> A response like `200 OK` with `{"success": false, "error": "Not found"}` forces every client to inspect the body to know if the request worked. It also breaks monitoring, caching, and retry logic. Use the real status code.

> [!note] 400 or 422 for validation errors?
> Both are used. DRF returns **400** for validation errors. Pick one convention for your API and keep it.

### Error response format

Return errors in a **consistent, machine-readable shape**.

DRF's default for validation errors maps field names to lists of messages:

```json
{
  "title": ["This field is required."],
  "price": ["A valid number is required."]
}
```

DRF's default for other errors:

```json
{"detail": "Not found."}
```

A richer, standardized shape is **Problem Details** (RFC 9457, `application/problem+json`):

```json
{
  "type": "https://example.com/errors/out-of-stock",
  "title": "Out of stock",
  "status": 409,
  "detail": "Book 42 has no copies available."
}
```

Never leak stack traces, SQL, or internal details in error responses.

---

## 8. Filtering, Sorting, Searching, Pagination

Collections can be huge. Never return everything. Use the **query string** to shape the result.

| Need | Convention | Example |
|---|---|---|
| Filter | Field name as a parameter | `GET /books/?author=3&published=true` |
| Search | A `search` or `q` parameter | `GET /books/?search=dune` |
| Sort | An `ordering` or `sort` parameter, `-` for descending | `GET /books/?ordering=-price` |
| Paginate | `page` and `page_size`, or `limit` and `offset`, or a cursor | `GET /books/?page=2` |
| Choose fields | A `fields` parameter (optional feature) | `GET /books/?fields=id,title` |

### Pagination styles

| Style | Example | Pros | Cons |
|---|---|---|---|
| **Page number** | `?page=3` | Simple, familiar | Slow on huge tables; items can shift between pages |
| **Limit/offset** | `?limit=20&offset=40` | Flexible | Same offset performance issue |
| **Cursor** | `?cursor=cD0yMDI1...` | Fast and stable on large, changing data | Cannot jump to an arbitrary page |

A typical paginated response:

```json
{
  "count": 135,
  "next": "https://example.com/api/books/?page=3",
  "previous": "https://example.com/api/books/?page=1",
  "results": [
    {"id": 21, "title": "..."},
    {"id": 22, "title": "..."}
  ]
}
```

This is DRF's `PageNumberPagination` format. Always paginate list endpoints by default.

---

## 9. Authentication and Authorization

Two different questions:

| | Question | Failure status |
|---|---|---|
| **Authentication** | Who are you? | `401` |
| **Authorization** | Are you allowed to do this? | `403` |

Because REST is stateless, credentials are sent with every request.

| Method | How it works | Typical use |
|---|---|---|
| **Session** | Browser cookie (`sessionid`) plus CSRF token | Browser clients on the same domain as Django |
| **Basic auth** | `Authorization: Basic base64(user:pass)` | Quick scripts, internal tools (HTTPS only) |
| **Token** | Random key stored in the database, sent as `Authorization: Token abc123` | Simple mobile and script clients |
| **JWT** | Signed token that carries claims, sent as `Authorization: Bearer <jwt>` | Mobile apps, SPAs, microservices |
| **API key** | Long-lived key identifying an app, often in a header | Server-to-server access, public developer APIs |
| **OAuth 2.0** | Delegated access via access tokens | "Log in with Google", third-party access |

> [!important] Always use HTTPS
> Tokens and passwords in headers are readable by anyone on the network without TLS. An API without HTTPS is not secure, regardless of the auth method.

> [!note] CSRF and APIs
> CSRF attacks exploit **cookies that the browser attaches automatically**. Session-authenticated APIs need CSRF protection (DRF enforces it for `SessionAuthentication`). APIs that use an `Authorization` header with a token are not vulnerable in the same way, because browsers do not attach that header automatically.

Authorization is expressed with **permissions**: for example "anyone can read, only the owner can edit, only admins can delete". DRF has `permission_classes` for this.

---

## 10. Caching and Conditional Requests

Because REST is cacheable, `GET` responses can carry caching headers.

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=60
ETag: "v7"
```

On the next request:

```http
GET /api/books/42/
If-None-Match: "v7"
```

```http
HTTP/1.1 304 Not Modified
```

Conditional headers also prevent **lost updates**:

```http
PUT /api/books/42/
If-Match: "v7"
```

If someone else changed the book in the meantime, the server returns **412 Precondition Failed** instead of overwriting their work. Django's `condition` and `etag` decorators support this.

> [!warning] Be careful caching authenticated responses
> Use `Cache-Control: private` or `no-store` for user-specific data, and set `Vary: Authorization` (or `Vary: Cookie`) when responses differ by user. Otherwise a shared cache could serve one user's data to another.

---

## 11. Idempotency, Safety, and Retries

Networks fail. Clients retry. Your API should tolerate that.

| Method | Safe to retry automatically? |
|---|---|
| `GET`, `HEAD`, `OPTIONS` | Yes |
| `PUT`, `DELETE` | Yes (idempotent) |
| `POST`, `PATCH` | **No** by default |

The classic problem: a client sends `POST /payments/`, the server charges the card, but the response is lost. The client retries, and the customer is charged twice.

The fix is an **idempotency key**: the client generates a unique value and sends it with the request.

```http
POST /api/payments/
Idempotency-Key: 8f14e45f-ceea-4672-9a62-0d5b7a1c0e11
```

The server stores the result for that key. A repeated request with the same key returns the **stored response** instead of repeating the action. Payment APIs such as Stripe work this way.

---

## 12. Versioning

Once clients depend on your API, you cannot change it freely. Version it so you can introduce breaking changes safely.

| Strategy | Example | Notes |
|---|---|---|
| **URL path** | `/api/v1/books/` | Most common, easiest to see and test |
| **Header** | `Accept: application/vnd.myapp.v2+json` | Cleaner URLs, harder to test in a browser |
| **Query parameter** | `/api/books/?version=2` | Simple but easy to forget |

What counts as a **breaking change**: removing or renaming a field, changing a field's type, changing URL structure, changing status code behavior, making an optional parameter required.

What is generally **safe**: adding a new optional field to a response, adding a new endpoint, adding an optional request parameter. (Clients should be written to ignore unknown fields.)

Recommendation: start with `/api/v1/` from day one. DRF has built-in versioning classes.

---

## 13. Rate Limiting and CORS

### Rate limiting (throttling)

Protects your API from abuse and overload.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Typical rules: 100 requests per hour for anonymous users, 1000 per hour for authenticated users. DRF has built-in throttle classes.

### CORS (Cross-Origin Resource Sharing)

Browsers block JavaScript on one **origin** (scheme + host + port) from reading responses from a different origin, unless the server allows it. If your React app runs at `http://localhost:3000` and your API at `http://localhost:8000`, they are different origins.

```mermaid
sequenceDiagram
    participant B as Browser (app at localhost:3000)
    participant A as Django API (localhost:8000)
    B->>A: OPTIONS /api/books/ (preflight)<br/>Origin: http://localhost:3000
    A-->>B: Access-Control-Allow-Origin: http://localhost:3000<br/>Access-Control-Allow-Methods: GET, POST
    B->>A: GET /api/books/
    A-->>B: 200 OK + JSON
```

Django does not add these headers by default. Use the `django-cors-headers` package and list the allowed origins explicitly. Avoid `CORS_ALLOW_ALL_ORIGINS = True` in production.

> [!note] CORS is a browser rule
> It does not affect `curl`, Postman, or server-to-server calls. It only restricts JavaScript running in browsers.

---

## 14. Richardson Maturity Model and HATEOAS

A common way to describe how "RESTful" an API is:

| Level | Description | Example |
|---|---|---|
| **0** | One endpoint, one method, actions in the body (RPC over HTTP) | `POST /api` with `{"action": "getBook"}` |
| **1** | Separate **resources** (URLs) | `/books/42/` but everything uses `POST` |
| **2** | Resources plus correct **HTTP methods and status codes** | `GET /books/42/`, `DELETE /books/42/`, `404` |
| **3** | **Hypermedia controls** (HATEOAS) | Responses contain links to next actions |

**Level 2 is the practical target** and what DRF gives you out of the box.

### HATEOAS

**Hypermedia As The Engine Of Application State** means responses tell the client what it can do next through links:

```json
{
  "id": 42,
  "title": "Dune",
  "status": "pending",
  "links": {
    "self": "/api/orders/42/",
    "cancel": "/api/orders/42/cancel/",
    "payment": "/api/orders/42/payment/"
  }
}
```

Pure HATEOAS is rare in everyday APIs. The pagination links (`next`, `previous`) shown earlier are the most common form you will see.

---

## 15. REST vs Other API Styles

| Style | Idea | Strengths | Weaknesses |
|---|---|---|---|
| **REST** | Resources and HTTP methods | Simple, cacheable, widely understood, great tooling | Over-fetching and under-fetching; many round trips for complex screens |
| **GraphQL** | One endpoint, the client specifies exactly the fields it wants | Flexible queries, one request for nested data | More complex server, harder caching, easy to write expensive queries |
| **RPC / gRPC** | Call remote functions with typed contracts | Fast, strongly typed, great for internal microservices | Not browser-friendly (gRPC), less discoverable |
| **WebSockets** | Persistent two-way connection | Real-time updates | Stateful, harder to scale |
| **Webhooks** | The server calls **your** URL when something happens | Event notifications without polling | You must expose and secure an endpoint |

Start with REST unless you have a clear reason not to. In Django, DRF is the standard choice, and **Django Ninja** is a modern, type-hint-based alternative.

---

## 16. Documenting an API: OpenAPI

An API is only useful if people know how to call it. The **OpenAPI Specification** (formerly Swagger) is the standard machine-readable description of a REST API: endpoints, parameters, request and response schemas, auth.

```yaml
paths:
  /api/books/{id}/:
    get:
      summary: Retrieve a book
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer }
      responses:
        "200":
          description: The book
        "404":
          description: Not found
```

You rarely write this by hand. With `drf-spectacular` you generate it from your DRF code and get interactive **Swagger UI** or **ReDoc** documentation for free. Tools like Postman, Insomnia, and `curl` let you test the API manually.

---

## 17. REST Design Checklist

When designing an endpoint, ask:

1. What is the **resource** (noun)? Is the URL plural and lowercase?
2. Which **method** matches the operation, and is it used according to its safe/idempotent rules?
3. What **status code** does each outcome return (success, validation error, not found, not allowed)?
4. What does the **request body** look like, and how is it validated?
5. What does the **response body** look like? Is it consistent with other endpoints?
6. Is the collection **paginated**, and can it be **filtered and sorted**?
7. Who can call it (**authentication** and **permissions**)?
8. Is it **versioned**, **documented**, and **rate limited**?
9. Could a retry cause damage? Do you need an idempotency key?
10. Are the error responses consistent and free of internal details?

---

## 18. A Taste of Django: Hand-Written JSON API

Before DRF, build a tiny API with plain Django. It shows exactly how much work DRF removes.

```python
# library/views.py
import json
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_http_methods
from .models import Book


def book_to_dict(book):
    return {"id": book.id, "title": book.title, "price": str(book.price)}


@csrf_exempt            # for this demo only. Real APIs use token auth or enforce CSRF.
@require_http_methods(["GET", "POST"])
def book_list(request):
    if request.method == "GET":
        books = Book.objects.order_by("id")[:50]
        return JsonResponse({"results": [book_to_dict(b) for b in books]})

    # POST: parse and validate manually
    try:
        data = json.loads(request.body)
    except json.JSONDecodeError:
        return JsonResponse({"detail": "Invalid JSON."}, status=400)

    errors = {}
    if not data.get("title"):
        errors["title"] = ["This field is required."]
    if "price" not in data:
        errors["price"] = ["This field is required."]
    if errors:
        return JsonResponse(errors, status=400)

    book = Book.objects.create(title=data["title"], price=data["price"])
    response = JsonResponse(book_to_dict(book), status=201)
    response["Location"] = f"/api/books/{book.id}/"
    return response


@csrf_exempt
@require_http_methods(["GET", "PATCH", "DELETE"])
def book_detail(request, pk):
    try:
        book = Book.objects.get(pk=pk)
    except Book.DoesNotExist:
        return JsonResponse({"detail": "Not found."}, status=404)

    if request.method == "GET":
        return JsonResponse(book_to_dict(book))

    if request.method == "DELETE":
        book.delete()
        return JsonResponse({}, status=204)   # no body expected for 204

    # PATCH
    data = json.loads(request.body)
    for field in ("title", "price"):
        if field in data:
            setattr(book, field, data[field])
    book.save()
    return JsonResponse(book_to_dict(book))
```

```python
# library/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("api/v1/books/", views.book_list, name="book-list"),
    path("api/v1/books/<int:pk>/", views.book_detail, name="book-detail"),
]
```

This works, but you wrote manually:
- JSON parsing and error handling
- Validation (incomplete and inconsistent)
- Serialization
- Pagination, filtering, and ordering (missing)
- Authentication and permissions (missing)
- Content negotiation and documentation (missing)

### The same thing in DRF (preview)

```python
# serializers.py
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ["id", "title", "price"]

# views.py
from rest_framework import viewsets
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all().order_by("id")
    serializer_class = BookSerializer

# urls.py
from rest_framework.routers import DefaultRouter
router = DefaultRouter()
router.register("books", BookViewSet)
urlpatterns = router.urls
```

About fifteen lines give you all six CRUD routes with validation, correct status codes, pagination hooks, permissions, and a browsable API.

---

## 19. Testing APIs Manually

### curl

```bash
# List
curl -i http://localhost:8000/api/v1/books/

# Create
curl -i -X POST http://localhost:8000/api/v1/books/ \
     -H "Content-Type: application/json" \
     -d '{"title": "Dune", "price": "12.99"}'

# Retrieve
curl -i http://localhost:8000/api/v1/books/1/

# Partial update
curl -i -X PATCH http://localhost:8000/api/v1/books/1/ \
     -H "Content-Type: application/json" \
     -d '{"price": "10.50"}'

# Delete
curl -i -X DELETE http://localhost:8000/api/v1/books/1/

# With a token
curl -H "Authorization: Bearer <token>" http://localhost:8000/api/v1/me/
```

### Python

```python
import requests

r = requests.post(
    "http://localhost:8000/api/v1/books/",
    json={"title": "Dune", "price": "12.99"},   # sets Content-Type and serializes
    timeout=10,
)
print(r.status_code, r.headers["Content-Type"])
print(r.json())
r.raise_for_status()        # raises an exception for 4xx and 5xx
```

### GUI tools

Postman, Insomnia, Bruno, and the VS Code extension REST Client let you save and organize requests. HTTPie (`http GET :8000/api/v1/books/`) is a friendlier alternative to curl.

---

## 20. Common Mistakes

- Putting verbs in URLs (`/getBooks`, `/createUser`)
- Using `GET` for actions that change data
- Returning `200 OK` with an error in the body
- Using `POST` for everything
- Inconsistent naming: mixing singular and plural, or `snake_case` and `camelCase`
- Returning huge unpaginated lists
- Inconsistent error formats between endpoints
- Deep nesting of URLs (`/a/1/b/2/c/3/d/4/`)
- Exposing internal details (database IDs that reveal counts, stack traces, SQL errors)
- Confusing `401` (not logged in) with `403` (not allowed)
- Changing the response shape without versioning
- Skipping HTTPS
- Using `PUT` when you mean `PATCH`
- Using floats for money in JSON
- Not validating input on the server
- Enabling `CORS_ALLOW_ALL_ORIGINS` in production
- Treating CORS errors as server bugs (they are browser enforcement)
- Returning a body with a `204` response

---

## 21. Practice Exercises

### A. Explore real APIs

- Call a public API with `curl -i`: `https://api.github.com/users/octocat`, `https://jsonplaceholder.typicode.com/posts`, `https://pokeapi.co/api/v2/pokemon/ditto`. Identify the resource, the status code, the `Content-Type`, and any pagination or caching headers.
- Open the DevTools Network tab on a site with a dynamic frontend and filter by **Fetch/XHR**. Find a JSON API call and note its URL, method, and response.
- Use [JSONPlaceholder](https://jsonplaceholder.typicode.com) to practice `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` with curl or Postman.
- Read the GitHub or Stripe API docs and note how they handle pagination, errors, versioning, and idempotency.
- Use Python's `requests` library to fetch a list from an API, loop through it, and print selected fields.

### B. Design on paper

Design a REST API for a blog or a bookstore without writing code. For each endpoint, write:

| Method | URL | Purpose | Success status | Error statuses |
|---|---|---|---|---|

Cover: posts, comments (nested), tags, user registration, login, and "like a post". Decide how you will handle filtering by tag, searching by title, ordering by date, and pagination.

Review your design against the checklist in section 17.

### C. Build with plain Django

- Implement the hand-written `book_list` and `book_detail` views from section 18 against a simple `Book` model.
- Test every endpoint with curl. Confirm the status codes, the `Location` header on create, and the `404` on a missing book.
- Send invalid JSON and a missing field and confirm you get `400` responses with a useful body.
- Add a `GET /api/v1/books/?search=dune` filter and an `?ordering=-price` option.
- Add simple page-number pagination and return `count`, `next`, `previous`, and `results`.
- Send a `DELETE` request twice and observe the status codes. Explain why the final state is the same.
- Call your API from a small HTML page with `fetch()` served from a different port and observe the CORS error in the console.

### D. Preview DRF

- Install `djangorestframework`, add `rest_framework` to `INSTALLED_APPS`, and recreate the same API with a `ModelSerializer` and `ModelViewSet`.
- Open the endpoint in a browser to see the Browsable API. Compare its responses with your hand-written version.

---

## 22. Resources

- [Roy Fielding's dissertation, Chapter 5: REST](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (the original definition)
- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP) and [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) and [Google API Design Guide](https://cloud.google.com/apis/design)
- [Stripe API reference](https://docs.stripe.com/api): a model of good API design and documentation
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) and [Swagger Editor](https://editor.swagger.io)
- [Richardson Maturity Model (Martin Fowler)](https://martinfowler.com/articles/richardsonMaturityModel.html)
- [Django REST Framework docs](https://www.django-rest-framework.org): read the quickstart and tutorial
- [JSONPlaceholder](https://jsonplaceholder.typicode.com), [httpbin.org](https://httpbin.org), [reqres.in](https://reqres.in): free APIs for practice
- Book: *Web API Design: The Missing Link* (free from Google Cloud)

---

## Summary

> [!success] Key takeaways
> 1. An **API** lets programs talk to your backend. REST is an architectural style built on HTTP, organized around **resources**.
> 2. REST's key constraints are **client-server, stateless, cacheable, uniform interface, and layered**. Stateless means every request carries its own credentials and context.
> 3. URLs are **plural nouns** (`/books/42/`). The **HTTP method** is the verb. Do not put verbs in URLs.
> 4. Map CRUD to methods: `GET` list/retrieve, `POST` create, `PUT` replace, `PATCH` partial update, `DELETE` remove.
> 5. Use **correct status codes**: `201` with `Location` on create, `204` on delete, `400` for bad input, `401` vs `403` correctly, `404`, `429`. Never return `200` for an error.
> 6. **JSON** is the standard representation. Serialize outgoing data, and deserialize and **validate** incoming data on the server.
> 7. Use query parameters for **filtering, sorting, searching, and pagination**. Always paginate lists.
> 8. Authenticate with sessions, tokens, or JWT over **HTTPS**. Handle **CORS** explicitly for browser clients.
> 9. **Version** your API from the start (`/api/v1/`), keep error formats consistent, and document with **OpenAPI**.
> 10. Make `POST` operations safe to retry with **idempotency keys** when mistakes are costly.
> 11. DRF packages all of this into serializers, viewsets, routers, permissions, and throttles. You will use it in Phase 05.

---