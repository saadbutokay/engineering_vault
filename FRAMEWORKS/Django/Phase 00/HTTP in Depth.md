> [!abstract] Goal
> Understand exactly what travels between browser and server, so that Django's `HttpRequest`, `HttpResponse`, middleware, sessions, and auth stop feeling like magic.

---
## 1. What is HTTP?
**HTTP (HyperText Transfer Protocol)** is the application-layer protocol that browsers, mobile apps, and API clients use to talk to web servers.

**Key properties:**

| Property                  | Meaning                                                                                                                     |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Client-server**         | Client sends a *request*, server returns a *response*. The server never starts the conversation.                            |
| **Stateless**             | Each request is independent. The server remembers nothing between requests unless you add something (cookies and sessions). |
| **Text-based (HTTP/1.x)** | Requests and responses are readable text. HTTP/2 and 3 use binary framing, but the concepts are identical.                  |
| **Runs on TCP/TLS**       | HTTP/3 runs on QUIC (UDP). HTTPS = HTTP over TLS (encrypted).                                                               |
| **Extensible**            | Behavior is controlled by *headers*.                                                                                        |

> [!important] The core idea
> **Statelessness** is why cookies and sessions exist. Remember this and the rest of the note makes sense.

### Version cheat sheet

| Version | Year | Notable |
|---|---|---|
| HTTP/1.0 | 1996 | One request per connection |
| HTTP/1.1 | 1997 | Persistent connections, `Host` header, chunked transfer. Still very common. |
| HTTP/2 | 2015 | Binary, multiplexing, header compression |
| HTTP/3 | 2022 | Over QUIC, faster connection setup, better on bad networks |

> [!note]
> As a Django dev you rarely care about the version. Nginx or your load balancer handles it. Django sees the same request either way.

### Anatomy of a URL
```
https://user@example.com:8000/blog/posts/?page=2&sort=new#comments
└─┬─┘   └──────┬───────┘└─┬─┘└────┬─────┘└──────┬───────┘└───┬───┘
scheme      host        port    path        query string   fragment
```

- **Scheme**: protocol (`http`, `https`)
- **Host**: domain or IP
- **Port**: defaults are 80 (http) and 443 (https). Django dev server uses **8000**.
- **Path**: which resource (Django's URL router matches this)
- **Query string**: `key=value` pairs, available in Django as `request.GET`
- **Fragment**: `#comments` is **never sent to the server**. It's browser-only.

---
## 2. Anatomy of a Request and Response

### Raw request
```http
POST /api/posts/ HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Content-Type: application/json
Content-Length: 27
Cookie: sessionid=abc123

{"title": "Hello, world"}
```

Structure:
1. **Request line**: `METHOD PATH VERSION`
2. **Headers**: `Name: value`, one per line
3. **Blank line** (separates headers from body)
4. **Body** (optional)

### Raw response

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/posts/42/
Set-Cookie: csrftoken=xyz; Path=/; SameSite=Lax
Content-Length: 41

{"id": 42, "title": "Hello, world"}
```

Structure:
1. **Status line**: `VERSION STATUS-CODE REASON`
2. **Headers**
3. **Blank line**
4. **Body** (HTML, JSON, image bytes, etc.)

### Django mapping

| HTTP piece | Django |
|---|---|
| Method | `request.method` |
| Path | `request.path` |
| Query string | `request.GET` (a `QueryDict`) |
| Form body | `request.POST` |
| Raw body | `request.body` (bytes) |
| Headers | `request.headers` / `request.META` |
| Cookies | `request.COOKIES` |
| Uploaded files | `request.FILES` |
| Status code | `HttpResponse(status=...)` |
| Response headers | `response["Header-Name"] = "value"` |

---

## 3. HTTP Methods

Methods (verbs) say what the client wants to do with a resource.

### Main methods

| Method | Purpose | Has request body? | Safe | Idempotent |
|---|---|---|---|---|
| **GET** | Retrieve a resource | No | Yes | Yes |
| **HEAD** | Like GET but headers only, no body | No | Yes | Yes |
| **OPTIONS** | Ask what's allowed (used in CORS preflight) | Optional | Yes | Yes |
| **POST** | Create a resource / trigger an action | Yes | No | No |
| **PUT** | **Replace** a resource entirely | Yes | No | Yes |
| **PATCH** | **Partially** update a resource | Yes | No | No (usually) |
| **DELETE** | Remove a resource | Usually no | No | Yes |

Rarely used: `CONNECT` (proxy tunneling) and `TRACE` (debugging, usually disabled).

### Safe vs Idempotent

> [!tip] Definitions
> - **Safe**: does not change server state (read-only). Crawlers and prefetchers may call safe methods freely.
> - **Idempotent**: calling it *N* times has the same effect as calling it once.

Examples:
- `DELETE /posts/5/` twice → the post is gone either way (idempotent). The second call may return 404, but the *state* is the same.
- `POST /orders/` twice → **two orders** (not idempotent). This is why double-clicking "Pay" is dangerous.
- `PUT /posts/5/` with the same body twice → same final state.

> [!warning] Never change data on GET
> A `GET /delete-post/5/` link can be triggered by crawlers, browser prefetch, or a malicious `<img src="...">` tag. Use POST/DELETE plus CSRF protection for any state change.

### PUT vs PATCH

```http
# Existing: {"title": "Old", "body": "Text", "published": false}

PUT /posts/5/    {"title": "New"}
# → Replaces everything. body and published may be wiped or rejected.

PATCH /posts/5/  {"title": "New"}
# → Only title changes. body and published are untouched.
```

### POST vs GET for forms

| | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Bookmarkable | Yes | No |
| Cached | Can be | Generally not |
| Use for | Search, filters, pagination | Creating or changing data, login, anything sensitive |
| Length limit | Practical URL limits (~2k–8k chars) | Much larger |

> [!note] HTML forms only support GET and POST
> Browsers can't submit `PUT`, `PATCH`, or `DELETE` from a plain `<form>`. Those come from `fetch`/AJAX, API clients, or DRF. This is why classic Django templates use POST for delete confirmation.

### In Django

**Function-based view:**

```python
from django.http import HttpResponse, HttpResponseNotAllowed

def post_view(request):
    if request.method == "GET":
        return HttpResponse("Show form")
    elif request.method == "POST":
        return HttpResponse("Process form")
    return HttpResponseNotAllowed(["GET", "POST"])  # 405
```

**Decorators:**

```python
from django.views.decorators.http import require_http_methods, require_POST, require_GET, require_safe

@require_POST
def delete_post(request, pk):
    ...

@require_http_methods(["GET", "POST"])
def edit_post(request, pk):
    ...
```

**Class-based view:** method names map to HTTP methods.

```python
from django.views import View

class PostView(View):
    def get(self, request): ...
    def post(self, request): ...
    def delete(self, request): ...
    # Anything undefined automatically returns 405
```

---

## 4. Status Codes

The 3-digit number in the response that tells the client what happened.

| Range | Class | Meaning |
|---|---|---|
| **1xx** | Informational | Request received, continuing |
| **2xx** | Success | It worked |
| **3xx** | Redirection | Go somewhere else |
| **4xx** | Client error | *You* made a mistake |
| **5xx** | Server error | *We* made a mistake |

### 2xx: Success

| Code | Name | When to use |
|---|---|---|
| **200** | OK | Standard success |
| **201** | Created | Resource created (POST). Include a `Location` header. |
| **202** | Accepted | Request accepted, processed later (e.g., Celery task) |
| **204** | No Content | Success with no body (typical for DELETE) |

### 3xx: Redirection

| Code | Name | Notes |
|---|---|---|
| **301** | Moved Permanently | Cached by browsers and SEO-relevant. May change POST → GET. |
| **302** | Found | Temporary redirect. Django's default `redirect()`. |
| **303** | See Other | "Now GET this other URL." Ideal after a POST. |
| **304** | Not Modified | Use your cached copy (conditional requests with `ETag`) |
| **307** | Temporary Redirect | Like 302 but **method is preserved** |
| **308** | Permanent Redirect | Like 301 but **method is preserved** |

> [!tip] Post/Redirect/Get (PRG) pattern
> After a successful POST (form submit), **redirect** to a GET page instead of rendering directly. This prevents "Resubmit form?" on refresh and double-submissions. Django's `CreateView` does this by default.

### 4xx: Client errors

| Code | Name | When |
|---|---|---|
| **400** | Bad Request | Malformed request or invalid data |
| **401** | Unauthorized | **Not authenticated** (really means "unauthenticated") |
| **403** | Forbidden | Authenticated but **not allowed** |
| **404** | Not Found | Resource doesn't exist |
| **405** | Method Not Allowed | Wrong method for this URL |
| **409** | Conflict | State conflict (e.g., duplicate unique value) |
| **410** | Gone | Permanently removed |
| **415** | Unsupported Media Type | Bad `Content-Type` |
| **422** | Unprocessable Content | Well-formed but fails validation (common in APIs) |
| **429** | Too Many Requests | Rate limited |

> [!question] 401 vs 403?
> - **401**: "I don't know who you are." Log in.
> - **403**: "I know who you are, and you can't do this."
>
> Note that DRF returns 403 for unauthenticated requests when the authentication class doesn't provide a `WWW-Authenticate` header (e.g., `SessionAuthentication`).

### 5xx: Server errors

| Code | Name | When |
|---|---|---|
| **500** | Internal Server Error | Unhandled exception (a bug in your code) |
| **502** | Bad Gateway | Proxy got an invalid response from upstream (Nginx → Gunicorn down) |
| **503** | Service Unavailable | Overloaded or in maintenance |
| **504** | Gateway Timeout | Upstream took too long |

### In Django

```python
from django.http import (
    HttpResponse, JsonResponse, Http404,
    HttpResponseRedirect, HttpResponseBadRequest,
)
from django.shortcuts import redirect, get_object_or_404
from django.core.exceptions import PermissionDenied

def examples(request):
    return HttpResponse("ok")                              # 200
    return HttpResponse("created", status=201)             # custom status
    return JsonResponse({"id": 1}, status=201)
    return redirect("post-list")                           # 302 by default
    return redirect("post-list", permanent=True)           # 301
    return HttpResponseBadRequest("bad input")             # 400
    raise Http404("Post not found")                        # 404
    raise PermissionDenied                                 # 403
    post = get_object_or_404(Post, pk=1)                   # 404 if missing
```

- Uncaught exception → **500** (with `DEBUG=False`).
- Custom error pages: create `404.html`, `500.html`, `403.html`, `400.html` templates.
- `@login_required` → **302** redirect to `LOGIN_URL`.
- CSRF failure → **403**.

---

## 5. Headers

Key-value metadata attached to requests and responses. Names are **case-insensitive**.

### Common request headers

| Header | Purpose | Example |
|---|---|---|
| `Host` | Which domain (required in HTTP/1.1) | `example.com` |
| `User-Agent` | Client software | `Mozilla/5.0 ...` |
| `Accept` | Content types the client can handle | `application/json` |
| `Accept-Language` | Preferred languages | `en-US,en;q=0.9` |
| `Accept-Encoding` | Compression supported | `gzip, br` |
| `Content-Type` | Format of the request body | `application/json` |
| `Content-Length` | Body size in bytes | `27` |
| `Authorization` | Credentials | `Bearer eyJhbGci...` |
| `Cookie` | Cookies sent back to the server | `sessionid=abc123` |
| `Referer` | Previous page URL (yes, misspelled in the spec) | `https://google.com` |
| `Origin` | Where a cross-origin request came from | `https://myapp.com` |
| `X-Forwarded-For` | Original client IP behind a proxy | `203.0.113.5` |
| `X-CSRFToken` | Django CSRF token sent from JS | `abc...` |
| `If-None-Match` | Conditional request using an ETag | `"v1"` |

### Common response headers

| Header | Purpose | Example |
|---|---|---|
| `Content-Type` | Format of the body | `text/html; charset=utf-8` |
| `Content-Length` | Body size | `1234` |
| `Content-Encoding` | Compression used | `gzip` |
| `Location` | Redirect target / new resource URL | `/posts/42/` |
| `Set-Cookie` | Tell the browser to store a cookie | `sessionid=abc; HttpOnly` |
| `Cache-Control` | Caching rules | `max-age=3600, public` |
| `ETag` | Version fingerprint of the resource | `"33a64df5"` |
| `WWW-Authenticate` | How to authenticate (with 401) | `Bearer` |
| `Allow` | Allowed methods (with 405) | `GET, POST` |
| `Retry-After` | When to retry (with 429/503) | `120` |

### Security headers (see Phase 04)

| Header | Protects against |
|---|---|
| `Strict-Transport-Security` (HSTS) | Forces HTTPS |
| `Content-Security-Policy` (CSP) | XSS, injection |
| `X-Content-Type-Options: nosniff` | MIME sniffing |
| `X-Frame-Options` / `frame-ancestors` | Clickjacking |
| `Referrer-Policy` | Referrer leakage |
| `Access-Control-Allow-Origin` | CORS (controls cross-origin access) |

### Content-Type: the one you'll see most

| Content-Type | Used for |
|---|---|
| `text/html` | Web pages |
| `application/json` | APIs |
| `application/x-www-form-urlencoded` | Default HTML form POST (`a=1&b=2`) |
| `multipart/form-data` | Forms with **file uploads** |
| `text/css`, `application/javascript` | Static assets |
| `image/png`, `image/jpeg` | Images |

> [!warning] Common gotcha
> If a client sends JSON, `request.POST` in Django will be **empty**. `request.POST` only parses form-encoded and multipart data. For JSON, use `json.loads(request.body)` (or DRF's `request.data`).

### Caching headers (quick intro)

```http
Cache-Control: no-store               # never cache (sensitive data)
Cache-Control: no-cache               # cache, but revalidate every time
Cache-Control: public, max-age=86400  # anyone may cache for 1 day
Cache-Control: private, max-age=600   # only the user's browser may cache
```

**Conditional request flow:**
1. Server sends `ETag: "abc"`
2. Next time the client sends `If-None-Match: "abc"`
3. If unchanged → server replies **304 Not Modified** (no body, saves bandwidth)

### In Django

**Reading request headers:**

```python
def my_view(request):
    ua = request.headers.get("User-Agent")          # case-insensitive, preferred
    token = request.headers["Authorization"]
    ua2 = request.META.get("HTTP_USER_AGENT")       # old style: HTTP_ prefix, uppercase, - → _
    ctype = request.content_type                    # Content-Type
    ip = request.META.get("REMOTE_ADDR")
    is_secure = request.is_secure()
```

**Setting response headers:**

```python
response = HttpResponse("hi")
response["X-Custom-Header"] = "value"
response["Cache-Control"] = "max-age=3600"
del response["X-Custom-Header"]
```

**Cache decorators:**

```python
from django.views.decorators.cache import cache_control, never_cache

@cache_control(max_age=3600, public=True)
def public_page(request): ...

@never_cache
def dashboard(request): ...
```

> [!note] Behind a proxy
> `REMOTE_ADDR` will be Nginx's IP, not the user's. Read `X-Forwarded-For` carefully, and only trust it from your own proxy. Also set `SECURE_PROXY_SSL_HEADER` if TLS terminates at the proxy.

---

## 6. Cookies

A **cookie** is a small piece of data (max ~4 KB) that the server asks the browser to store and send back on later requests to the same site. Cookies are the main way to add "memory" to stateless HTTP.

### How it works
```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /
    S-->>B: 200 OK + Set-Cookie: theme=dark
    Note over B: Browser stores cookie
    B->>S: GET /profile (Cookie: theme=dark)
    S-->>B: 200 OK (page rendered in dark mode)
```

- Server → browser: `Set-Cookie: name=value; attributes`
- Browser → server (automatically, every matching request): `Cookie: name=value; name2=value2`

### Cookie attributes

| Attribute | What it does |
|---|---|
| `Expires=<date>` | Absolute expiry date |
| `Max-Age=<seconds>` | Seconds until expiry (takes precedence over `Expires`) |
| `Domain=` | Which domains receive the cookie (default: only the exact host) |
| `Path=` | Which URL paths receive it (default: current path; `/` = whole site) |
| `Secure` | Only sent over **HTTPS** |
| `HttpOnly` | **JavaScript cannot read it** (`document.cookie`). Mitigates XSS theft. |
| `SameSite=Strict/Lax/None` | Controls cross-site sending (CSRF defense) |

No `Expires`/`Max-Age` → **session cookie** (deleted when the browser closes).  
With `Expires`/`Max-Age` → **persistent cookie**.

### SameSite explained

| Value | Behavior |
|---|---|
| `Strict` | Never sent on cross-site requests. Most secure, but clicking a link from another site arrives logged out. |
| `Lax` | Sent on cross-site **top-level GET navigations** only. Modern browser default. Django default. |
| `None` | Always sent (requires `Secure`). Needed for third-party embeds. |

### Types of cookies

- **Session cookie**: temporary, deleted when the browser closes
- **Persistent cookie**: survives restarts (e.g., "remember me")
- **First-party**: set by the site you're visiting
- **Third-party**: set by another domain (ads and trackers; being phased out or blocked)

### Cookie security rules

> [!danger] Never store these in a cookie
> Passwords, credit card numbers, or any unsigned data you trust (like `is_admin=true`). **Users can edit cookies.**

- Auth-related cookies: always `HttpOnly` + `Secure` + `SameSite`
- Store an **opaque ID** in the cookie and keep the real data on the server
- Or **sign** the data so tampering is detected (Django offers this)

### In Django

```python
from django.http import HttpResponse

def set_theme(request):
    response = HttpResponse("Theme saved")
    response.set_cookie(
        "theme", "dark",
        max_age=60 * 60 * 24 * 30,   # 30 days
        httponly=True,
        secure=True,                 # HTTPS only
        samesite="Lax",
    )
    return response

def read_theme(request):
    theme = request.COOKIES.get("theme", "light")
    return HttpResponse(f"Theme: {theme}")

def clear_theme(request):
    response = HttpResponse("Cleared")
    response.delete_cookie("theme")
    return response

# Tamper-proof (signed) cookies
def signed_example(request):
    response = HttpResponse("ok")
    response.set_signed_cookie("user_pref", "value", salt="prefs")
    return response

def read_signed(request):
    value = request.get_signed_cookie("user_pref", default=None, salt="prefs")
```

**Relevant settings:**

```python
SESSION_COOKIE_SECURE = True      # HTTPS only
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True    # default True
SESSION_COOKIE_SAMESITE = "Lax"   # default "Lax"
CSRF_COOKIE_SAMESITE = "Lax"
```

---

## 7. Sessions

Because HTTP is stateless, the server needs a way to recognize that request #2 is from the same user as request #1. **A session** is server-side data about a user, linked to the browser by a **session ID stored in a cookie**.

### The flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as Django
    participant DB as Session Store (DB/Redis)
    B->>D: POST /login (username + password)
    D->>D: Verify credentials
    D->>DB: Create session {user_id: 7}, key = "a1b2c3"
    D-->>B: 302 + Set-Cookie: sessionid=a1b2c3; HttpOnly
    B->>D: GET /dashboard (Cookie: sessionid=a1b2c3)
    D->>DB: Look up "a1b2c3"
    DB-->>D: {user_id: 7}
    D-->>B: 200 OK (Hello, user 7)
```

The cookie holds **only the ID**. The data stays on the server, so the user can't read or edit it.

### Cookies vs Sessions

| | Cookie | Session |
|---|---|---|
| Stored where | Browser | Server (the ID is in a browser cookie) |
| Size | ~4 KB | Practically unlimited |
| Security | User can read and edit | User only sees the random ID |
| Good for | Preferences, tracking IDs | Login state, carts, flash data |

### Session vs Token (JWT): preview for Phase 05

| | Session | JWT / Token |
|---|---|---|
| State | Server-side (stateful) | Client-side (stateless) |
| Revocation | Easy (delete the session) | Hard until expiry |
| Best for | Traditional server-rendered sites | APIs, mobile apps, microservices |
| Scaling | Needs shared store (Redis/DB) | No lookup needed |

### Django sessions

Enabled by default via:
- `'django.contrib.sessions'` in `INSTALLED_APPS`
- `'django.contrib.sessions.middleware.SessionMiddleware'` in `MIDDLEWARE`

**Usage: `request.session` works like a dict:**

```python
def add_to_cart(request, product_id):
    cart = request.session.get("cart", [])
    cart.append(product_id)
    request.session["cart"] = cart      # reassign so Django detects the change
    return redirect("cart")

def view_cart(request):
    cart = request.session.get("cart", [])
    ...

def clear_cart(request):
    request.session.pop("cart", None)
    # or del request.session["cart"]
```

> [!warning] Mutation gotcha
> Django only saves the session when it detects modification. Changing a *nested* mutable object does **not** trigger a save:
> ```python
> request.session["cart"].append(5)        # WRONG: change not detected
> request.session.modified = True          # RIGHT: force save
> # or reassign:  request.session["cart"] = cart
> ```

**Useful methods:**

```python
request.session.get("key", default)
request.session.set_expiry(300)       # seconds; 0 = until browser closes
request.session.flush()               # delete session data and cookie (used by logout)
request.session.cycle_key()           # new key, keep data (prevents session fixation)
request.session.session_key           # the ID
```

### Session backends (`SESSION_ENGINE`)

| Backend | Where data lives | Notes |
|---|---|---|
| `db` (**default**) | `django_session` table | Simple and reliable |
| `cache` | Cache (Redis/Memcached) | Fast, but data lost if the cache is cleared |
| `cached_db` | Cache + DB write-through | Good compromise |
| `file` | Filesystem | Rarely used |
| `signed_cookies` | In the cookie itself, **signed** | No server storage, but the user *can read* it, and size is limited |

```python
SESSION_ENGINE = "django.contrib.sessions.backends.cached_db"
```

### Important settings

```python
SESSION_COOKIE_NAME = "sessionid"          # default
SESSION_COOKIE_AGE = 1209600               # 2 weeks (seconds), default
SESSION_EXPIRE_AT_BROWSER_CLOSE = False    # default
SESSION_SAVE_EVERY_REQUEST = False         # refresh expiry on every request if True
SESSION_COOKIE_SECURE = True               # production
SESSION_COOKIE_HTTPONLY = True             # default
```

### Sessions and authentication

`django.contrib.auth` **builds on sessions**:
- `login(request, user)` stores the user's ID in the session (and rotates the session key)
- `AuthenticationMiddleware` reads the session on each request and sets `request.user`
- `logout(request)` flushes the session

```python
from django.contrib.auth import authenticate, login, logout

def login_view(request):
    user = authenticate(request, username="ali", password="secret")
    if user is not None:
        login(request, user)        # session created, cookie set
        return redirect("dashboard")
```

### Maintenance

Expired sessions are **not auto-deleted** from the DB. Run periodically (cron/Celery Beat):

```bash
python manage.py clearsessions
```

### Security: session attacks

| Attack | Description | Defense |
|---|---|---|
| **Session hijacking** | Stealing the session ID (XSS, network sniffing) | `HttpOnly`, `Secure`/HTTPS, HSTS |
| **Session fixation** | Attacker forces a known session ID on the victim | Rotate key on login (`cycle_key`, which Django does automatically) |
| **CSRF** | Another site makes the browser send your cookies | CSRF tokens + `SameSite` |

---

## 8. Putting It All Together: A Login Walk-Through

1. **GET `/login/`** → server returns `200` HTML with the form + `Set-Cookie: csrftoken=...`
2. **POST `/login/`** (`Content-Type: application/x-www-form-urlencoded`, includes CSRF token + credentials)
3. Django verifies, creates a session, and responds **`302 Found`**, `Location: /dashboard/`, `Set-Cookie: sessionid=...; HttpOnly; SameSite=Lax`
4. Browser follows the redirect: **GET `/dashboard/`** with `Cookie: sessionid=...`
5. `SessionMiddleware` loads the session → `AuthenticationMiddleware` sets `request.user` → view renders → `200 OK`
6. Wrong password? → `200` re-rendered form with errors (or `401`/`400` for APIs)
7. Visiting `/dashboard/` without a session? → `302` redirect to `/login/?next=/dashboard/`

---

## 9. Quick Reference: Django and HTTP

| I want to... | Django code |
|---|---|
| Check the method | `request.method == "POST"` |
| Restrict methods | `@require_http_methods([...])`, `@require_POST` |
| Read query params | `request.GET.get("page")` |
| Read form data | `request.POST.get("name")` |
| Read JSON body | `json.loads(request.body)` |
| Read a header | `request.headers.get("X-Foo")` |
| Set a header | `response["X-Foo"] = "bar"` |
| Return JSON | `JsonResponse({...}, status=201)` |
| Redirect | `redirect("url-name")` |
| Return 404 | `raise Http404` / `get_object_or_404` |
| Return 403 | `raise PermissionDenied` |
| Read a cookie | `request.COOKIES.get("x")` |
| Set a cookie | `response.set_cookie("x", "y", httponly=True)` |
| Store session data | `request.session["k"] = v` |
| Log out | `logout(request)` |

---

## 10. Common Mistakes

- Using GET for actions that modify data
- Returning `200` with an error message in the body (use proper status codes)
- Confusing 401 and 403
- Expecting `request.POST` to contain JSON
- Storing sensitive or trusted data in plain cookies
- Forgetting `Secure`/`HttpOnly` on production cookies
- Mutating nested session data without `session.modified = True`
- Rendering a page directly after POST instead of redirecting (PRG)
- Trusting `X-Forwarded-For` from arbitrary clients

---

## 11. Practice Exercises

### A. Explore with DevTools

- Open any site, go to DevTools → **Network** tab, and click a request. Identify the method, status, request headers, and response headers.
- Open **Application → Cookies**. Find a cookie and note its `HttpOnly`, `Secure`, `SameSite`, and expiry.
- Log into a site, delete only the session cookie, refresh, and observe what happens.

### B. Use `curl`

```bash
curl -i https://httpbin.org/get                         # show response headers
curl -I https://example.com                             # HEAD request
curl -X POST https://httpbin.org/post -d "a=1&b=2"      # form POST
curl -X POST https://httpbin.org/post \
     -H "Content-Type: application/json" \
     -d '{"name": "Ali"}'                               # JSON POST
curl -i https://httpbin.org/status/404                  # see a 404
curl -c cookies.txt https://httpbin.org/cookies/set?x=1 # save cookies
curl -b cookies.txt https://httpbin.org/cookies         # send cookies
curl -v https://example.com                             # full verbose request/response
```

### C. Build in Django (small views)

- A view that returns different responses for GET and POST, and `405` otherwise
- A view that returns `JsonResponse` with `status=201`
- A view that sets a `theme` cookie and another that reads it
- A visit counter using `request.session`
- A view that prints all request headers as a table
- Custom `404.html` and `500.html` pages
- Inspect the `django_session` table via `manage.py shell` or the admin

```python
# Shell experiment
from django.contrib.sessions.models import Session
for s in Session.objects.all():
    print(s.session_key, s.expire_date, s.get_decoded())
```

---

## 12. Resources

- [MDN: HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN: HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) · [Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) · [Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) · [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
- Django docs: *Request and response objects*, *How to use sessions*, *Cookie-related settings*
- [httpbin.org](https://httpbin.org): free HTTP testing service
- [httpstatuses.io](https://httpstatuses.io) / [http.cat](https://http.cat): status code references

---

## Summary

> [!success] Key takeaways
> 1. HTTP is **stateless request/response**. Every request stands alone.
> 2. **Methods** express intent. Respect safe and idempotent semantics.
> 3. **Status codes** communicate outcome. Use the right one.
> 4. **Headers** carry metadata that controls content, caching, auth, and security.
> 5. **Cookies** let the server store small bits of data in the browser.
> 6. **Sessions** keep the real data on the server and use a cookie only as the key. Django's auth is built on this.
