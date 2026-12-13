> [!abstract] Goal
> Know exactly what Django puts into the `HttpRequest` object before your view runs, and how to build the `HttpResponse` objects (and subclasses) that your view returns. This includes query strings, form data, JSON bodies, headers, cookies, uploaded files, status codes, redirects, streaming, and downloads.

Every view is a function from a request object to a response object. Once you know every useful attribute and method of those two objects, the rest of Django (forms, authentication, DRF) will feel like a convenient layer on top.

---
## 1. Where These Objects Come From

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as WSGI/ASGI server
    participant D as Django handler
    participant MW as Middleware
    participant V as View

    B->>S: Raw HTTP request (text over TCP)
    S->>D: Parsed environ / scope
    D->>D: Build HttpRequest
    D->>MW: request
    MW->>V: request (now has .user, .session)
    V-->>MW: HttpResponse
    MW-->>D: response (headers added)
    D-->>S: Serialize response
    S-->>B: Raw HTTP response
```

- Django creates **one `HttpRequest` per request**. You never construct it yourself (except in tests).
- Middleware adds attributes to it. For example `request.session` comes from `SessionMiddleware`, and `request.user` comes from `AuthenticationMiddleware`.
- The view returns an `HttpResponse` (or subclass). Middleware can still modify it before it goes out.

> [!note]
> Under ASGI the class is still `HttpRequest` (Django's `ASGIRequest` subclass). The API you use in views is the same.

---

## 2. The `HttpRequest` Object

### 2.1 Attribute overview

| Attribute | Type | Meaning |
|---|---|---|
| `request.method` | `str` | `"GET"`, `"POST"`, ... (uppercase) |
| `request.path` | `str` | Path only: `/blog/3/` |
| `request.path_info` | `str` | Path relative to the script prefix (same as `path` in most setups) |
| `request.scheme` | `str` | `"http"` or `"https"` |
| `request.GET` | `QueryDict` | Query string parameters |
| `request.POST` | `QueryDict` | Parsed form fields from the body |
| `request.FILES` | `MultiValueDict` | Uploaded files |
| `request.COOKIES` | `dict` | Cookies the browser sent |
| `request.headers` | case-insensitive dict | HTTP request headers |
| `request.META` | `dict` | Raw server and header variables (WSGI environ style) |
| `request.body` | `bytes` | The raw body |
| `request.content_type` | `str` | Parsed `Content-Type` (without parameters) |
| `request.encoding` | `str` or `None` | Encoding used to decode form data |
| `request.resolver_match` | `ResolverMatch` | Which URL pattern matched (set after URL resolution) |
| `request.user` | `User` or `AnonymousUser` | Added by `AuthenticationMiddleware` |
| `request.session` | dict-like | Added by `SessionMiddleware` |

### 2.2 Methods

| Method | Returns |
|---|---|
| `request.get_full_path()` | Path plus query string: `/blog/?page=2` |
| `request.build_absolute_uri()` | Full URL: `https://example.com/blog/?page=2` |
| `request.build_absolute_uri("/about/")` | Absolute URL for another path |
| `request.get_host()` | Host (validated against `ALLOWED_HOSTS`) |
| `request.get_port()` | Port as string |
| `request.is_secure()` | `True` if the request came over HTTPS |
| `request.accepts("application/json")` | `True` if the client's `Accept` header allows it |
| `request.get_signed_cookie(key, ...)` | Cookie value verified against tampering |

```python
def whoami(request):
    info = {
        "method": request.method,
        "path": request.path,
        "full_path": request.get_full_path(),
        "absolute": request.build_absolute_uri(),
        "secure": request.is_secure(),
        "host": request.get_host(),
    }
    return JsonResponse(info)
```

> [!warning] `is_ajax()` no longer exists
> `request.is_ajax()` was removed in Django 4.0. Check for what you really need instead, such as `request.headers.get("X-Requested-With") == "XMLHttpRequest"` or `request.accepts("application/json")`.

---

## 3. `QueryDict`: `request.GET` and `request.POST`

Both are instances of `QueryDict`, a dictionary subclass in which **one key can hold several values**. This matches how HTML forms and query strings work (`?tag=python&tag=django`).

```python
# URL: /search/?q=django&tag=python&tag=web
request.GET.get("q")              # "django"
request.GET.get("missing")        # None
request.GET.get("missing", "x")   # "x"
request.GET.get("tag")            # "web"   (the LAST value)
request.GET.getlist("tag")        # ["python", "web"]
request.GET["q"]                  # "django"  (KeyError-like if missing)
"q" in request.GET                # True
request.GET.dict()                # {"q": "django", "tag": "web"}  (last value wins)
list(request.GET.lists())         # [("q", ["django"]), ("tag", ["python", "web"])]
```

| Method | Use |
|---|---|
| `.get(key, default=None)` | One value (the last) or a default |
| `.getlist(key)` | All values as a list (empty list if missing) |
| `.dict()` | Plain dict with only the last value per key |
| `.lists()` | Iterate over `(key, [values])` |
| `.urlencode()` | Back to `a=1&b=2` string |
| `.copy()` | A **mutable** copy |

> [!important]
> `request.GET` and `request.POST` are **immutable**. Assigning to them raises `AttributeError`. Call `.copy()` if you need a modified version.

### 3.1 Everything arrives as a string

```python
page = request.GET.get("page", "1")          # "1", a str
page = int(page)                              # may raise ValueError for "abc"
```

Convert and validate yourself, or let a form do it (Phase 03):

```python
def parse_page(value, default=1):
    try:
        number = int(value)
    except (TypeError, ValueError):
        return default
    return number if number > 0 else default
```

### 3.2 Keeping existing filters when building links

```python
def post_list(request):
    params = request.GET.copy()          # mutable copy
    params.pop("page", None)             # remove the page, keep other filters
    return render(request, "blog/post_list.html", {
        "base_query": params.urlencode(),    # e.g. "q=django&tag=python"
    })
```

```html
<a href="?{{ base_query }}&page={{ page_obj.next_page_number }}">Next</a>
```

---

## 4. Reading the Body

### 4.1 `request.POST`: only for form data

`request.POST` is filled only when the body is `application/x-www-form-urlencoded` or `multipart/form-data` **and** the method is POST. For a PUT, PATCH, DELETE, or a JSON body, `request.POST` is **empty**.

| Body type | Where to read it |
|---|---|
| HTML form (`urlencoded`) | `request.POST` |
| HTML form with file input (`multipart/form-data`) | `request.POST` and `request.FILES` |
| JSON (`application/json`) | `json.loads(request.body)` |
| Anything else (XML, binary) | `request.body` (bytes) |

### 4.2 Reading JSON

```python
import json

from django.http import JsonResponse
from django.views.decorators.http import require_POST


@require_POST
def api_create(request):
    if request.content_type != "application/json":
        return JsonResponse({"error": "Send JSON"}, status=415)

    try:
        data = json.loads(request.body)
    except json.JSONDecodeError:
        return JsonResponse({"error": "Invalid JSON"}, status=400)

    title = data.get("title", "").strip() if isinstance(data, dict) else ""
    if not title:
        return JsonResponse({"error": "title is required"}, status=400)

    return JsonResponse({"created": title}, status=201)
```

Testing from the terminal:

```bash
curl -X POST http://127.0.0.1:8000/api/create/ \
     -H "Content-Type: application/json" \
     -d '{"title": "Hello"}'
```

> [!note]
> A JSON POST from JavaScript still needs a CSRF token (header `X-CSRFToken`) if it relies on session authentication. This is covered in the security phase. For quick `curl` experiments in this note you can use `@csrf_exempt` temporarily, but never leave it on views that change data for logged-in users.

### 4.3 Body limits

| Setting | Default | Meaning |
|---|---|---|
| `DATA_UPLOAD_MAX_MEMORY_SIZE` | 2.5 MB | Maximum size of the request body (excluding file uploads) before `RequestDataTooBig` |
| `DATA_UPLOAD_MAX_NUMBER_FIELDS` | 1000 | Maximum number of form fields |
| `FILE_UPLOAD_MAX_MEMORY_SIZE` | 2.5 MB | Uploads larger than this are streamed to a temp file on disk |

### 4.4 Reading `request.body` after the form data has been read

Accessing `request.POST` (or `request.FILES`) first consumes the stream, and then `request.body` can raise `RawPostDataException`. Pick one way to read each request body.

---

## 5. File Uploads: `request.FILES`

Two conditions must be true for `request.FILES` to contain anything:

1. The request method is **POST** (or another method with a body that Django parses, in practice POST).
2. The form has `enctype="multipart/form-data"`.

```html
<form method="post" enctype="multipart/form-data">
  {% csrf_token %}
  <input type="file" name="avatar">
  <button type="submit">Upload</button>
</form>
```

```python
def upload(request):
    if request.method == "POST":
        uploaded = request.FILES.get("avatar")
        if uploaded is None:
            return HttpResponseBadRequest("No file")

        info = {
            "name": uploaded.name,
            "size": uploaded.size,
            "content_type": uploaded.content_type,
        }

        with open(f"/tmp/{uploaded.name}", "wb") as dest:      # DEMO ONLY
            for chunk in uploaded.chunks():
                dest.write(chunk)

        return JsonResponse(info)
    return render(request, "blog/upload.html")
```

> [!danger]
> The code above writes a user-supplied filename to disk and is only to show the API. **Never trust `uploaded.name` or `uploaded.content_type`.** In real code use model `FileField` / `ImageField` or Django's storage API, which sanitize names, and validate type and size. This is covered in the static and media topic and later in the security phase.

`uploaded.chunks()` reads in pieces, so large files do not have to be held in memory at once.

---

## 6. Headers and `request.META`

### 6.1 `request.headers` (preferred)

```python
request.headers["User-Agent"]
request.headers.get("Accept-Language", "en")
request.headers.get("X-Requested-With")
request.headers.get("Authorization")
```

Lookups are **case-insensitive** and use the normal header spelling (hyphens, not underscores).

### 6.2 `request.META` (lower level)

`META` is a plain dictionary of server and header values. HTTP headers appear with the prefix `HTTP_`, uppercased, with hyphens replaced by underscores.

| Header or fact | `request.META` key |
|---|---|
| `User-Agent` | `HTTP_USER_AGENT` |
| `Referer` | `HTTP_REFERER` |
| `Accept-Language` | `HTTP_ACCEPT_LANGUAGE` |
| `X-Forwarded-For` | `HTTP_X_FORWARDED_FOR` |
| Client IP (as seen by the server) | `REMOTE_ADDR` |
| Raw query string | `QUERY_STRING` |
| Request method | `REQUEST_METHOD` |
| `Content-Type` | `CONTENT_TYPE` (no `HTTP_` prefix) |
| `Content-Length` | `CONTENT_LENGTH` (no `HTTP_` prefix) |
| Server name and port | `SERVER_NAME`, `SERVER_PORT` |

> [!warning] Client IP addresses
> `REMOTE_ADDR` is the address of whoever connected to Django directly. Behind a reverse proxy or load balancer it is the **proxy's** address. `X-Forwarded-For` holds the real client address but is **set by the client unless your proxy overwrites it**, so it can be spoofed. Only trust it if your infrastructure guarantees it. Never use a spoofable IP for security decisions.

### 6.3 Content negotiation

```python
def post_detail(request, pk):
    post = find_post(pk)
    if request.accepts("application/json") and not request.accepts("text/html"):
        return JsonResponse(post)
    return render(request, "blog/post_detail.html", {"post": post})
```

`request.accepts()` understands quality values and wildcards in the `Accept` header.

---

## 7. Cookies and Sessions on the Request

```python
def greet(request):
    name = request.COOKIES.get("visitor_name", "stranger")
    return HttpResponse(f"Hello, {name}")
```

- `request.COOKIES` is a plain dict of `str` to `str`.
- Cookies are controlled by the client: anything in them can be edited. Do not store trusted data there.
- For per-user server-side state use `request.session` (a dict-like object, stored on the server, with only a session ID in the cookie):

```python
def counter(request):
    count = request.session.get("count", 0) + 1
    request.session["count"] = count
    return HttpResponse(f"You have visited {count} times")
```

Session values must be JSON-serializable by default. Sessions are covered in more depth in the authentication phase.

---

## 8. `request.user` and `request.resolver_match`

```python
def profile(request):
    if request.user.is_authenticated:
        return HttpResponse(f"Hello {request.user.username}")
    return HttpResponse("Hello, guest")
```

`request.user` is always set when `AuthenticationMiddleware` is active. For logged-out visitors it is an `AnonymousUser`, which has `is_authenticated = False`. It is never `None`.

```python
def debug_route(request):
    m = request.resolver_match
    return JsonResponse({
        "view_name": m.view_name,      # "blog:post_detail"
        "url_name": m.url_name,        # "post_detail"
        "kwargs": m.kwargs,            # {"pk": 3}
        "app_names": m.app_names,
    })
```

---

## 9. The `HttpResponse` Object

### 9.1 Constructing

```python
HttpResponse(content=b"", content_type=None, status=200, reason=None, charset=None, headers=None)
```

```python
from django.http import HttpResponse

HttpResponse("Hello")                                    # text/html; charset=utf-8
HttpResponse("Hello", content_type="text/plain")         # plain text
HttpResponse("Created", status=201)
HttpResponse(status=204)                                 # no body
HttpResponse("hi", headers={"X-Custom": "demo", "Cache-Control": "max-age=60"})
```

### 9.2 Attributes and methods

| Member | Meaning |
|---|---|
| `response.content` | Body as `bytes` |
| `response.status_code` | Integer code |
| `response.reason_phrase` | Text such as `"Not Found"` |
| `response.charset` | Character set (default from `DEFAULT_CHARSET`, `utf-8`) |
| `response.headers` | Case-insensitive mapping of headers |
| `response["Name"] = "value"` | Set a header |
| `del response["Name"]` | Remove a header |
| `response.has_header("Name")` | Check for a header |
| `response.write("more")` | Append to the body (response behaves like a file) |
| `response.set_cookie(...)` | Add a cookie |
| `response.delete_cookie(...)` | Tell the browser to delete a cookie |

```python
def custom(request):
    response = HttpResponse("<h1>Hi</h1>")
    response.status_code = 202
    response["X-Powered-By"] = "my-django-site"
    response.headers["Cache-Control"] = "no-store"
    response.write("<p>Appended text</p>")
    return response
```

### 9.3 Subclasses for common statuses

| Class | Status | Notes |
|---|---|---|
| `HttpResponseRedirect` | 302 | Takes the URL as the first argument |
| `HttpResponsePermanentRedirect` | 301 | Browsers and search engines cache it |
| `HttpResponseNotModified` | 304 | No body, used with conditional GET |
| `HttpResponseBadRequest` | 400 | |
| `HttpResponseForbidden` | 403 | |
| `HttpResponseNotFound` | 404 | |
| `HttpResponseNotAllowed` | 405 | First argument is the list of permitted methods |
| `HttpResponseGone` | 410 | Resource was removed on purpose |
| `HttpResponseServerError` | 500 | |

For any other status, use `HttpResponse(status=...)`, for example `status=201`, `204`, `409`, `422`, `429`.

### 9.4 Status codes worth knowing

| Code | Name | Typical use |
|---|---|---|
| 200 | OK | Normal page or JSON |
| 201 | Created | A resource was created by a POST (APIs) |
| 204 | No Content | Success with nothing to return (e.g. a DELETE) |
| 301 | Moved Permanently | URL changed forever |
| 302 | Found | Temporary redirect, e.g. after form POST |
| 304 | Not Modified | Cached copy is still valid |
| 400 | Bad Request | Malformed or invalid input |
| 401 | Unauthorized | Authentication needed or failed |
| 403 | Forbidden | Authenticated but not allowed, or CSRF failure |
| 404 | Not Found | Nothing at this URL |
| 405 | Method Not Allowed | Wrong HTTP method |
| 409 | Conflict | Clashes with current state (duplicate) |
| 415 | Unsupported Media Type | Wrong `Content-Type` sent |
| 429 | Too Many Requests | Rate limited |
| 500 | Internal Server Error | Unhandled bug |

---

## 10. Cookies on the Response

```python
def set_theme(request, theme):
    response = redirect("blog:post_list")
    response.set_cookie(
        "theme",
        theme,
        max_age=60 * 60 * 24 * 30,    # 30 days, in seconds
        secure=True,                   # HTTPS only
        httponly=True,                 # not readable by JavaScript
        samesite="Lax",                # limits cross-site sending
    )
    return response


def clear_theme(request):
    response = redirect("blog:post_list")
    response.delete_cookie("theme")
    return response
```

| `set_cookie` argument | Meaning |
|---|---|
| `max_age` | Lifetime in seconds (omit for a session cookie that dies with the browser) |
| `expires` | Absolute expiry (datetime). `max_age` is usually simpler |
| `path` | URL prefix the cookie applies to (default `/`) |
| `domain` | Domain (omit to restrict to the exact host) |
| `secure` | Send only over HTTPS |
| `httponly` | Hide from `document.cookie`, which protects against theft through XSS |
| `samesite` | `"Lax"`, `"Strict"`, or `"None"` |

> [!tip]
> Default to `httponly=True`, `secure=True` in production, and `samesite="Lax"` for anything that is not meant to be read by JavaScript. For tamper-proof values use `response.set_signed_cookie()` and `request.get_signed_cookie()`.

---

## 11. Redirects in Detail

```python
from django.http import HttpResponseRedirect
from django.shortcuts import redirect
from django.urls import reverse

HttpResponseRedirect("/blog/")                          # literal path
HttpResponseRedirect(reverse("blog:post_list"))         # reversed name
redirect("blog:post_detail", pk=3)                      # shortcut, accepts name, URL, or model
```

### 11.1 Safe handling of a `next` parameter

A common feature is "after login, go back to where the user was" via `?next=/blog/3/`. If you redirect to whatever is in `next` blindly, an attacker can craft a link that bounces users to a malicious site (**open redirect**).

```python
from django.utils.http import url_has_allowed_host_and_scheme


def after_action(request):
    next_url = request.POST.get("next") or request.GET.get("next", "")
    if url_has_allowed_host_and_scheme(
        next_url,
        allowed_hosts={request.get_host()},
        require_https=request.is_secure(),
    ):
        return redirect(next_url)
    return redirect("blog:post_list")          # safe fallback
```

---

## 12. `JsonResponse`

```python
JsonResponse(data, encoder=DjangoJSONEncoder, safe=True, json_dumps_params=None, **kwargs)
```

```python
JsonResponse({"id": 1, "title": "Hello"})                    # dict
JsonResponse([1, 2, 3], safe=False)                          # a list needs safe=False
JsonResponse({"error": "not found"}, status=404)
JsonResponse(data, json_dumps_params={"indent": 2, "ensure_ascii": False})
```

- The default encoder, `DjangoJSONEncoder`, handles `datetime`, `date`, `Decimal`, and `UUID` as strings, which the plain `json` module cannot.
- It sets `Content-Type: application/json`.
- Passing a model instance or `QuerySet` directly fails. Convert with `list(qs.values("id", "title"))` or use DRF serializers later.

```python
data = {"created": timezone.now(), "price": Decimal("9.99")}
JsonResponse(data)           # works: datetime and Decimal are encoded
```

---

## 13. Files, Downloads, and Streaming

### 13.1 `FileResponse`

```python
from django.http import FileResponse


def download(request):
    return FileResponse(
        open("reports/summary.pdf", "rb"),     # open in BINARY mode
        as_attachment=True,                      # "Save as..." instead of displaying
        filename="summary.pdf",
    )
```

Django guesses `Content-Type` from the filename and streams the file in chunks. Omit `as_attachment=True` to let the browser display a PDF or image inline.

### 13.2 Generating a CSV on the fly

`HttpResponse` is file-like, so many libraries can write to it directly.

```python
import csv

from django.http import HttpResponse


def export_posts_csv(request):
    response = HttpResponse(
        content_type="text/csv",
        headers={"Content-Disposition": 'attachment; filename="posts.csv"'},
    )
    writer = csv.writer(response)
    writer.writerow(["id", "title"])
    for post in POSTS:
        writer.writerow([post["id"], post["title"]])
    return response
```

### 13.3 `StreamingHttpResponse` for big outputs

```python
from django.http import StreamingHttpResponse


def big_report(request):
    def lines():
        for i in range(1, 100_001):
            yield f"row {i}\n"

    return StreamingHttpResponse(lines(), content_type="text/plain")
```

The body is produced piece by piece from an iterator, so memory stays low. Limitations: it has no `.content` attribute, middleware that needs the whole body (such as `GZipMiddleware`) cannot work with it as well, and the connection stays open for the duration. Use it only when the response really is large.

---

## 14. `TemplateResponse` (Lazy Rendering)

`render()` renders immediately. `TemplateResponse` stores the template and context and renders **later**, so decorators and middleware can still change them.

```python
from django.template.response import TemplateResponse


def post_list(request):
    return TemplateResponse(request, "blog/post_list.html", {"posts": POSTS})


# a decorator or middleware could now do:
#   response.context_data["extra"] = "value"
```

Most views just use `render()`. You will meet `TemplateResponse` mainly inside class-based views and third-party packages.

---

## 15. Caching and Conditional Headers (Quick Look)

```python
from django.views.decorators.cache import cache_control, never_cache


@cache_control(max_age=300, public=True)       # browsers/CDNs may cache for 5 minutes
def about(request):
    ...

@never_cache                                    # adds headers so nothing is cached
def account_page(request):
    ...
```

Setting headers by hand works the same way:

```python
response["Cache-Control"] = "private, max-age=0, no-store"
```

Caching in depth is a topic of the performance phase. The point here is that **headers on the response object are how you talk to browsers and proxies**.

---

## 16. A Debug View: Seeing Everything

This temporary view prints most of what Django knows about a request. Use it only in development.

```python
# blog/views.py
from django.http import JsonResponse


def debug_request(request):
    return JsonResponse({
        "method": request.method,
        "scheme": request.scheme,
        "host": request.get_host(),
        "path": request.path,
        "full_path": request.get_full_path(),
        "query": request.GET.lists().__class__.__name__ and {k: v for k, v in request.GET.lists()},
        "post": {k: v for k, v in request.POST.lists()},
        "cookies": request.COOKIES,
        "content_type": request.content_type,
        "headers": dict(request.headers),
        "client_ip": request.META.get("REMOTE_ADDR"),
        "user": str(request.user),
        "resolver": request.resolver_match.view_name if request.resolver_match else None,
    }, json_dumps_params={"indent": 2})
```

> [!danger]
> Never ship a view like this. It exposes cookies (including the session ID) and headers. It is only a learning aid.

Visit `/blog/debug/?a=1&a=2&b=3` and compare the output with the DevTools Network tab: request headers, cookies, and query string should match what Django reports.

---

## 17. Request and Response Side by Side

```mermaid
graph LR
    subgraph Request
        R1["method, path, scheme"]
        R2["GET, POST, FILES"]
        R3["headers, META, COOKIES"]
        R4["body (bytes)"]
        R5["user, session (middleware)"]
    end
    subgraph Response
        S1["status_code"]
        S2["headers"]
        S3["content (bytes)"]
        S4["cookies"]
    end
    Request --> View["Your view"] --> Response
```

| Idea | Request side | Response side |
|---|---|---|
| Method or status | `request.method` | `response.status_code` |
| Headers | `request.headers[...]` | `response["Header"] = ...` |
| Cookies | `request.COOKIES` | `response.set_cookie()` |
| Body | `request.body`, `request.POST` | `response.content`, `response.write()` |
| Type of body | `request.content_type` | `Content-Type` header, `content_type=` argument |
| Files | `request.FILES` | `FileResponse` |

---

## 18. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Reading JSON from `request.POST` | Empty dict | Use `json.loads(request.body)` |
| `request.GET["q"]` when `q` may be missing | `MultiValueDictKeyError` (crash) | `request.GET.get("q", "")` |
| Forgetting values are strings | `TypeError` or wrong comparison (`"5" > 3`) | Convert with `int()` and handle errors |
| Using `.get("tag")` on a multi-valued key | Only the last value | `.getlist("tag")` |
| Modifying `request.GET` or `request.POST` | `AttributeError: This QueryDict instance is immutable` | `request.GET.copy()` |
| File input without `enctype="multipart/form-data"` | `request.FILES` is empty | Add the `enctype` |
| `request.FILES` read from a GET form | Empty | Use `method="post"` |
| Trusting `uploaded.name` and `content_type` | Path tricks, malicious uploads | Use storage APIs, validate and rename |
| Reading `request.body` after `request.POST` | `RawPostDataException` | Read the body one way only |
| Trusting `X-Forwarded-For` or `REMOTE_ADDR` blindly | Spoofed or proxy IPs | Configure the proxy and trust only what it sets |
| Using `request.is_ajax()` | `AttributeError` (removed in 4.0) | Check headers or `accepts()` |
| Looking for `request.user` before authentication middleware runs | `AttributeError` | Correct `MIDDLEWARE` order |
| Comparing `request.user` to `None` | Always false | `request.user.is_authenticated` |
| `JsonResponse` with a list and no `safe=False` | `TypeError` | `safe=False` or wrap in a dict |
| `JsonResponse` with a model instance or `QuerySet` | `TypeError: not JSON serializable` | Convert to dicts or use serializers |
| `FileResponse(open(path))` in text mode | Corrupted download | Open with `"rb"` |
| Building redirects from raw `next` parameter | Open redirect vulnerability | `url_has_allowed_host_and_scheme` |
| Setting cookies without `httponly` or `secure` | Easier theft | Set flags appropriately |
| Storing sensitive data in a cookie | The user can read and edit it | Keep it in the session on the server |
| Building a response string by hand with user input | XSS | Use templates (auto-escaping) |
| Mutating `response.content` of a streaming response | `AttributeError` | Streaming responses have no `.content` |
| Using headers with newlines from user input | `BadHeaderError` | Never put raw user input into headers |

---

## 19. Practice Exercises

- Write `debug_request` from section 16. Visit it with `?a=1&a=2&b=3` and compare every field with the DevTools Network tab (Headers, Cookies, Payload).
- Print `request.GET.get("a")`, `request.GET.getlist("a")`, and `request.GET.dict()` for `?a=1&a=2`. Explain the difference.
- Try to assign `request.GET["x"] = 1`. Read the error, then do it on `request.GET.copy()`.
- Write a view that accepts a JSON POST with `title` and `body`, validates both, and returns 201 with the data or 400 with an error. Test it with `curl` and with a browser form (which sends the wrong content type) and handle both properly.
- Build an upload form with a file input. First submit without `enctype="multipart/form-data"` and inspect `request.FILES`. Then fix it and display the file's name, size, and content type.
- Write a view that reads `request.headers["User-Agent"]` and `Accept-Language` and shows them on a page. Change them with `curl -H` and see the page change.
- Create a view that sets a `theme` cookie (with `httponly` and `samesite`) and another that reads it. Inspect the cookie in DevTools, Application tab, and delete it with `delete_cookie`.
- Use `request.session` to count visits per browser. Open a private window and confirm that it has a separate count.
- Make one URL return HTML or JSON depending on the `Accept` header using `request.accepts()`. Test with `curl -H "Accept: application/json"`.
- Write `export_posts_csv` from section 13.2 and open the downloaded file in a spreadsheet.
- Return a `StreamingHttpResponse` that yields 10,000 lines and watch it in the browser. Compare the code with a version that builds one huge string.
- Create a login-like view that redirects to a `next` parameter. First do it unsafely and visit it with `?next=https://example.com`. Then secure it with `url_has_allowed_host_and_scheme`.
- Return the same data with status codes 200, 201, 204, 400, 404, and 405 using `HttpResponse(status=...)`. See how the browser shows each.
- Add a custom header `X-Request-Path` to every response using a small middleware, and confirm it in the Network tab.

---

## 20. Resources

- Django docs, Request and response objects (full reference): https://docs.djangoproject.com/en/5.2/ref/request-response/
- Django docs, `QueryDict`: https://docs.djangoproject.com/en/5.2/ref/request-response/#querydict-objects
- Django docs, File uploads: https://docs.djangoproject.com/en/5.2/topics/http/file-uploads/
- Django docs, `TemplateResponse`: https://docs.djangoproject.com/en/5.2/ref/template-response/
- Django docs, Cookies and sessions: https://docs.djangoproject.com/en/5.2/topics/http/sessions/
- Django docs, `url_has_allowed_host_and_scheme`: https://docs.djangoproject.com/en/5.2/ref/utils/#django.utils.http.url_has_allowed_host_and_scheme
- Django docs, Settings: `DATA_UPLOAD_MAX_MEMORY_SIZE`, `FILE_UPLOAD_MAX_MEMORY_SIZE`: https://docs.djangoproject.com/en/5.2/ref/settings/
- MDN, HTTP headers: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
- MDN, HTTP response status codes: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- MDN, Using HTTP cookies: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies

---

## Summary

> [!success] Key takeaways
> - Django builds one `HttpRequest` per request. Middleware adds `request.user` and `request.session`. Your view must return an `HttpResponse` (or subclass) or raise.
> - `request.GET` and `request.POST` are **immutable `QueryDict`s** whose values are **strings**. Use `.get()` with defaults, `.getlist()` for multiple values, and `.copy()` to modify.
> - `request.POST` holds only form-encoded data. For JSON, parse `request.body` yourself. Uploaded files appear in `request.FILES` only with POST and `multipart/form-data`.
> - Use `request.headers` for headers, and `request.META` for server-level information. Do not trust client-controlled values such as `X-Forwarded-For`, filenames, or content types for security.
> - `HttpResponse` has a body, a status code, headers, and cookies. Use the status subclasses or `status=` to be precise about what happened.
> - `JsonResponse` needs `safe=False` for top-level lists and cannot serialize model instances directly.
> - Set cookies with `httponly`, `secure`, and `samesite`, and keep trusted state in the session rather than in cookies.
> - Validate any redirect target taken from user input with `url_has_allowed_host_and_scheme`.
> - Use `FileResponse` for downloads, a writable `HttpResponse` for generated files like CSV, and `StreamingHttpResponse` for very large output.
> - `TemplateResponse` delays rendering so that later layers can modify the context. `render()` is the everyday shortcut.

---