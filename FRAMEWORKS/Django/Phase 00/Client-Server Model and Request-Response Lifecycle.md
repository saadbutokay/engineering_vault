> [!abstract] Goal
> Understand who talks to whom on the web, and trace everything that happens between typing a URL and seeing a page. Then zoom in on the part you will be writing: what Django does with a request from the moment it arrives until the response leaves.
---

## 1. The Client-Server Model

The web is built on one simple split of responsibilities:

- **Client**: the program that *asks* for something (browser, mobile app, `curl`, another server).
- **Server**: the program that *listens* and *answers* (your Django app, Nginx, a database).

| | Client | Server |
|---|---|---|
| Role | Initiates requests | Waits for and answers requests |
| Lifetime | Starts and stops as the user wishes | Runs continuously |
| Count | One user, one client | One server handles many clients at once |
| Examples | Chrome, Postman, a React app, a mobile app | Nginx, Gunicorn, PostgreSQL, Redis |

> [!important] "Server" is a role, not a machine
> A "server" can mean a physical computer, a virtual machine, or just a **program** listening on a port. One laptop can run a Django server, a PostgreSQL server, and a Redis server at the same time. Your Django app is a *server* to the browser and a *client* to PostgreSQL.

### Who can be a client?

- Web browsers
- Mobile apps
- Command-line tools (`curl`, `httpie`)
- Other backend services (microservices, webhooks)
- Scripts and bots (including search engine crawlers)

Django does not care which one it is. It sees an HTTP request either way. This is why one Django backend can serve a website and a mobile app at the same time.

### Key properties of the model

- **Server never starts the conversation.** Servers cannot push data to a browser on their own over plain HTTP. Technologies like WebSockets and Server-Sent Events exist to work around this (Phase 06).
- **Many clients, one server.** The server must handle concurrency.
- **Separation of concerns.** The client handles presentation, the server handles data and business rules.
- **Independent evolution.** You can rewrite the frontend without touching the backend, as long as the HTTP contract stays the same.

### Compared to peer-to-peer

In **peer-to-peer (P2P)** systems (BitTorrent, some video calls), every node is both client and server. The web as you will build it is client-server.

---

## 2. Tiers: How Applications Are Layered

| Architecture | Description | Example |
|---|---|---|
| **1-tier** | Everything on one machine, no network | A desktop calculator |
| **2-tier** | Client talks directly to a database | Old desktop apps with a DB connection |
| **3-tier** | Client, application server, database | **A typical Django app** |
| **N-tier** | Adds caches, queues, workers, proxies, search | Production Django systems |

```mermaid
flowchart LR
    A[Browser / Mobile App<br/>Presentation tier] --> B[Django App<br/>Logic tier]
    B --> C[(PostgreSQL<br/>Data tier)]
    B --> D[(Redis<br/>Cache / Queue)]
```

> [!note] Why the browser never talks to the database
> The browser is untrusted. If it could reach the database directly, anyone could read or change anything. The application tier is the gatekeeper that enforces authentication, validation, and permissions.

### Server-rendered vs client-rendered

| | Server-side rendering (SSR) | Client-side rendering (CSR) |
|---|---|---|
| Server returns | Finished HTML | JSON (or an empty HTML shell + JS) |
| Who builds the page | Django templates | JavaScript (React, Vue) in the browser |
| Django's role | Full-stack framework | API backend (with DRF) |
| Covered in | Phases 01 to 03 | Phase 05 |

Both follow the same client-server model. Only the *content* of the response differs.

---

## 3. Addresses, Ports, and Sockets

For a client to reach a server it needs to know **where** (address) and **which program** (port).

| Concept | What it is | Example |
|---|---|---|
| **IP address** | Identifies a machine on a network | `203.0.113.10` (IPv4), `2001:db8::1` (IPv6) |
| **Domain name** | Human-friendly name that maps to an IP | `example.com` |
| **Port** | Identifies a program on that machine (0 to 65535) | `443` |
| **Socket** | IP + port + protocol, the actual connection endpoint | `203.0.113.10:443` over TCP |

### Well-known ports

| Port | Service |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 5432 | PostgreSQL |
| 3306 | MySQL |
| 6379 | Redis |
| 8000 | Django dev server (convention) |

### Special addresses

| Address | Meaning |
|---|---|
| `127.0.0.1` / `localhost` | "This machine." Traffic never leaves your computer. |
| `0.0.0.0` | "All network interfaces." Used when *listening*, not a destination. |
| `192.168.x.x`, `10.x.x.x` | Private network addresses (home or office LAN) |

```bash
python manage.py runserver                # listens on 127.0.0.1:8000 (only you can connect)
python manage.py runserver 0.0.0.0:8000   # reachable from other devices on your network
```

> [!warning] ALLOWED_HOSTS
> Django checks the `Host` header of each request against `ALLOWED_HOSTS`. With `DEBUG=False`, a request for a host not in the list gets a **400 Bad Request**. This protects against HTTP Host header attacks. When you serve from `0.0.0.0` or a real domain, add that host to the list.

---

## 4. What Happens When You Type a URL

You type `https://example.com/blog/` and press Enter. Here is the full journey.

```mermaid
sequenceDiagram
    participant U as User / Browser
    participant DNS as DNS Resolver
    participant S as Web Server
    participant A as Django App
    participant DB as Database
    U->>U: 1. Parse URL, check caches
    U->>DNS: 2. Where is example.com?
    DNS-->>U: 203.0.113.10
    U->>S: 3. TCP handshake (SYN, SYN-ACK, ACK)
    U->>S: 4. TLS handshake (encryption set up)
    U->>S: 5. GET /blog/ (HTTP request)
    S->>A: 6. Forward request
    A->>DB: 7. Query data
    DB-->>A: Rows
    A-->>S: 8. HTML response
    S-->>U: 200 OK + HTML
    U->>U: 9. Parse HTML, fetch CSS/JS/images, render
```

### Step 1: Parse the URL and check local caches

The browser splits the URL into scheme, host, port, path, and query. Then it checks:
- Is the response already in the **browser cache** (and still fresh)?
- Is the site on the **HSTS list**? If so, `http://` is upgraded to `https://` automatically.

### Step 2: DNS resolution

Computers route by IP, not by name. **DNS (Domain Name System)** is the internet's phone book.

Lookup order (stops at the first hit):
1. Browser DNS cache
2. Operating system cache and the `hosts` file (`/etc/hosts` on Linux/macOS)
3. **Recursive resolver** (your ISP, or `8.8.8.8`, `1.1.1.1`)
4. If the resolver does not know, it walks the hierarchy: **root server** → **TLD server** (`.com`) → **authoritative server** for `example.com`

Results are cached according to the record's **TTL** (time to live).

| Record | Purpose | Example |
|---|---|---|
| **A** | Domain → IPv4 address | `example.com → 203.0.113.10` |
| **AAAA** | Domain → IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Alias to another domain | `www.example.com → example.com` |
| **MX** | Mail servers for the domain | `mail.example.com` |
| **TXT** | Arbitrary text (domain verification, SPF) | `"v=spf1 ..."` |
| **NS** | Which servers are authoritative | `ns1.provider.com` |

> [!tip] Why this matters for deployment
> When you deploy a Django app, you buy a domain and create an **A record** pointing to your server's IP. DNS changes can take minutes to hours to propagate because of caching and TTLs.

### Step 3: TCP connection (three-way handshake)

HTTP/1.1 and HTTP/2 run on **TCP**, which provides a reliable, ordered connection. Before any data flows:

1. Client → **SYN** ("I want to connect")
2. Server → **SYN-ACK** ("OK, I'm ready")
3. Client → **ACK** ("Great, let's go")

This costs one **round trip** (RTT). HTTP/3 uses QUIC (over UDP) to merge these setup steps and be faster.

### Step 4: TLS handshake (HTTPS only)

The client and server agree on encryption:
- The server presents its **certificate**, and the browser verifies it is valid, unexpired, matches the domain, and was issued by a trusted Certificate Authority.
- They agree on encryption keys.
- From then on everything is encrypted, so nobody on the network can read or alter it.

TLS 1.3 needs one additional round trip. Tools like Let's Encrypt provide free certificates.

### Step 5: HTTP request sent

Now the browser finally sends the actual request:
```http
GET /blog/ HTTP/1.1
Host: example.com
Accept: text/html
Cookie: sessionid=abc123
```

### Step 6 to 8: Server-side processing

The request passes through the server stack (next section), Django generates a response, and it travels back.

### Step 9: Browser renders the page

1. Parse the HTML into the **DOM**.
2. Discover extra resources (`<link>` CSS, `<script>`, `<img>`) and send **more requests** for each one (these go through steps 5 to 8 again, usually reusing the same connection).
3. Parse CSS into the **CSSOM**, combine with the DOM, then layout and paint.
4. Run JavaScript, which may make further requests (`fetch`/AJAX).

> [!note] One page is many requests
> A single "page load" is often dozens of HTTP requests: one for the HTML, then CSS, JS, fonts, images, and API calls. Django handles each as a separate, independent request. Open the DevTools Network tab to see them.

### Connection reuse

Opening connections is expensive, so browsers use **keep-alive** (persistent connections) to send multiple requests over one TCP/TLS connection. HTTP/2 goes further with **multiplexing**, sending many requests in parallel over a single connection.

---

## 5. The Server-Side Stack

In development, `runserver` is one program doing everything. In production, a request passes through several layers.

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer / CDN]
    LB --> N[Nginx<br/>Reverse Proxy]
    N --> G[Gunicorn / Uvicorn<br/>App Server]
    G --> D[Django<br/>Your Code]
    D --> DB[(PostgreSQL)]
    D --> R[(Redis)]
    N --> ST[Static / Media Files]
```

| Layer | Job |
|---|---|
| **CDN / Load balancer** | Serves cached content from nearby locations. Distributes traffic across multiple servers. |
| **Reverse proxy (Nginx)** | Terminates TLS, serves static files fast, buffers slow clients, forwards dynamic requests to the app server. |
| **Application server (Gunicorn, Uvicorn)** | Runs your Python code. Manages worker processes. Speaks WSGI or ASGI to Django. |
| **Django** | Routing, views, ORM, templates, auth. This is the part you write. |
| **Database** | Persistent storage. |
| **Cache / broker (Redis)** | Fast temporary storage, session store, task queue. |

### Forward proxy vs reverse proxy

- **Forward proxy**: sits in front of *clients* (a VPN or corporate proxy). The server does not know the real client.
- **Reverse proxy**: sits in front of *servers*. The client does not know which backend handled the request. Nginx is a reverse proxy.

### Why not expose Django directly?

- Django's `runserver` is **for development only**. It is not hardened or efficient.
- Nginx serves static files far faster than Python can.
- Nginx handles thousands of slow connections cheaply.
- A proxy gives you TLS, compression, rate limiting, and zero-downtime restarts.

### WSGI and ASGI

Web servers and Python frameworks need a common language. These are the standards:

| | WSGI | ASGI |
|---|---|---|
| Stands for | Web Server Gateway Interface | Asynchronous Server Gateway Interface |
| Model | Synchronous, one request per worker at a time | Async-capable, supports WebSockets and long-lived connections |
| Servers | Gunicorn, uWSGI | Uvicorn, Daphne, Hypercorn |
| Django entry point | `myproject/wsgi.py` | `myproject/asgi.py` |

`startproject` creates both files for you. Under the hood, the server calls your `application` object with the request data, and Django returns the response. You will revisit this in Phase 06.

---

## 6. The Django Request Lifecycle

This is the most important section for your daily work. Once the app server hands a request to Django:

```mermaid
flowchart TD
    A[App server: Gunicorn / Uvicorn] --> B[WSGIHandler / ASGIHandler]
    B --> C[Build HttpRequest object]
    C --> D[Middleware: request phase, top to bottom]
    D --> E[URL resolver: match path to a view]
    E --> F[Middleware: process_view]
    F --> G[View runs]
    G --> H[Models / ORM / Database]
    G --> I[Template rendering]
    G --> J[HttpResponse created]
    J --> K[Middleware: response phase, bottom to top]
    K --> L[Response sent back to app server]
```

### Step by step

1. **Handler creates an `HttpRequest`.** The app server passes raw request data (method, path, headers, body stream). Django wraps it in an `HttpRequest` object, giving you `request.method`, `request.GET`, `request.POST`, `request.COOKIES`, and so on.

2. **Middleware (request phase).** The request travels *down* through every entry in `settings.MIDDLEWARE`, in order. Each can inspect or modify the request, or **short-circuit** by returning a response immediately (for example, rejecting a request without a CSRF token).

3. **URL resolution.** Django reads `ROOT_URLCONF` (default: `myproject/urls.py`) and matches `request.path` against the `urlpatterns`, following any `include()` calls. It finds the matching view plus captured arguments (such as `pk=5`). No match → **404**.

4. **`process_view` hooks.** Middleware gets a last chance to act before the view runs.

5. **The view runs.** Your code. It typically reads input, uses the ORM to talk to the database, and builds a response (render a template, return JSON, or redirect).

6. **Response created.** The view returns an `HttpResponse` (or subclass: `JsonResponse`, `HttpResponseRedirect`). If it returns a `TemplateResponse`, rendering happens now.

7. **Middleware (response phase).** The response travels back *up* through the middleware in **reverse order**. Middleware can add headers, set cookies, compress, or log.

8. **Response returned** to the app server, then to Nginx, then to the browser.

### The middleware onion

Middleware wraps the view like layers of an onion. The request goes in through each layer, and the response comes out through the same layers in reverse.

```
Request  →  Security → Session → Common → CSRF → Auth → Messages → [ VIEW ]
Response ←  Security ← Session ← Common ← CSRF ← Auth ← Messages ← [ VIEW ]
```

Default stack from `startproject`:

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

> [!important] Order matters
> `AuthenticationMiddleware` relies on the session, so `SessionMiddleware` must come **before** it. This is why `request.user` is available in your views: middleware attached it before the view ran.

### What each default middleware does

| Middleware | Request phase | Response phase |
|---|---|---|
| `SecurityMiddleware` | HTTPS redirect (if configured) | Adds HSTS and other security headers |
| `SessionMiddleware` | Loads the session using the `sessionid` cookie | Saves the session, sets the cookie |
| `CommonMiddleware` | URL normalization (trailing slash redirects) | Misc. |
| `CsrfViewMiddleware` | Validates the CSRF token on unsafe methods | Sets the CSRF cookie |
| `AuthenticationMiddleware` | Sets `request.user` | None |
| `MessageMiddleware` | Enables `messages` framework | Stores pending messages |
| `XFrameOptionsMiddleware` | None | Adds `X-Frame-Options` |

### Writing a simple middleware

```python
import time

class TimingMiddleware:
    def __init__(self, get_response):
        # Runs once, when the server starts
        self.get_response = get_response

    def __call__(self, request):
        # Runs for every request, BEFORE the view
        start = time.perf_counter()

        response = self.get_response(request)   # next middleware, or the view

        # Runs for every request, AFTER the view
        duration = time.perf_counter() - start
        response["X-Response-Time"] = f"{duration:.4f}s"
        return response
```

Register it in `settings.py`:

```python
MIDDLEWARE = [
    "myapp.middleware.TimingMiddleware",   # outermost = measures everything below it
    # ... the rest
]
```

Optional hooks (in addition to `__call__`):

| Hook | When it runs |
|---|---|
| `process_view(request, view_func, view_args, view_kwargs)` | After URL resolution, just before the view |
| `process_exception(request, exception)` | If the view raises an exception |
| `process_template_response(request, response)` | If the response has a `.render()` method |

### Where errors go

- Exceptions raised in a view are caught by Django and converted to a response.
- `Http404` → the 404 handler (renders `404.html`)
- `PermissionDenied` → 403 handler
- Any other exception → 500 handler (`500.html`), and with `DEBUG=True` the yellow debug page is shown instead.
- Django wraps each middleware so exceptions become proper responses rather than crashing the server.

### Signals during the lifecycle

Django emits signals you can hook into: `request_started`, `request_finished`, and `got_request_exception`. They are rarely needed directly, but tools like database connection cleanup and Sentry use them.

---

## 7. Mapping Lifecycle Stages to Django Components

| Stage | What happens | Django piece |
|---|---|---|
| Request arrives | Raw data from app server | `WSGIHandler` / `ASGIHandler`, `HttpRequest` |
| Pre-processing | Sessions, CSRF, auth, security | Middleware |
| Routing | Path → view | `ROOT_URLCONF`, `urlpatterns`, `path()`, `include()` |
| Business logic | Decide what to do | Views (FBV / CBV) |
| Data access | Read and write DB | Models, ORM |
| Input validation | Check user data | Forms, serializers |
| Presentation | Build HTML | Templates |
| Response | Status, headers, body | `HttpResponse` and subclasses |
| Post-processing | Add headers, save session | Middleware (response phase) |

---

## 8. Static and Media Files in the Lifecycle

Not every request needs Python.

- **Dynamic request**: `/blog/` goes through the whole Django lifecycle.
- **Static request**: `/static/css/site.css` is just a file on disk.

| Environment | Who serves static files |
|---|---|
| Development (`DEBUG=True`) | `runserver` serves them automatically via `django.contrib.staticfiles` |
| Production | Nginx, WhiteNoise, or a CDN or S3. **Not Django views.** |

Serving files through Python wastes workers that should be handling real requests. You will configure this properly in Phase 01 and Phase 09.

---

## 9. Where Time Goes (Latency)

Page speed is the sum of many steps. Knowing them tells you where to optimize.

| Stage | Typical cost | How to improve |
|---|---|---|
| DNS lookup | 10 to 100 ms (first visit) | DNS caching, good DNS provider |
| TCP + TLS handshake | 1 to 3 round trips | Keep-alive, HTTP/2 or 3, CDN close to users |
| **Server processing (TTFB)** | Varies, **your code** | Query optimization, caching (Phase 07) |
| Data transfer | Depends on size | Compression, smaller images, CDN |
| Browser rendering | Depends on page | Less JS, optimized CSS |

> [!tip] TTFB
> **Time To First Byte** is the time from sending the request to receiving the first byte of the response. It includes network time plus how long Django took to produce the response. Slow TTFB usually means slow queries or heavy computation in your view.

Typical culprits inside Django:
- N+1 database queries (Phase 02)
- Missing database indexes
- Calling slow external APIs inside a view (move to a background task, Phase 06)
- Rendering huge templates or unpaginated lists

---

## 10. Development vs Production

| | Development | Production |
|---|---|---|
| Server | `manage.py runserver` | Nginx + Gunicorn/Uvicorn |
| `DEBUG` | `True` | **`False`** |
| Static files | Auto-served | Nginx / WhiteNoise / CDN |
| Database | SQLite is fine | PostgreSQL |
| HTTPS | Usually no | Required |
| Workers | One process, auto-reload | Multiple worker processes |
| Errors | Detailed debug page | Generic 500 page + logging (Sentry) |

> [!warning] Never run with DEBUG=True in production
> The debug page exposes settings, source code, and environment details to anyone who triggers an error.

---

## 11. Common Mistakes

- Thinking the browser talks directly to the database
- Using `runserver` in production
- Forgetting `ALLOWED_HOSTS` when deploying, then getting 400 errors
- Putting middleware in the wrong order (for example, auth before sessions)
- Doing slow work (sending email, calling external APIs, generating reports) inside the request cycle
- Serving static files through Django in production
- Assuming one page load equals one request
- Not realizing `localhost` only works on your own machine
- Forgetting that DNS changes take time to propagate

---

## 12. Practice Exercises

### A. Trace the journey with command-line tools

```bash
# DNS lookup
nslookup example.com
dig example.com            # shows A records, TTL
dig example.com MX         # mail records
dig +trace example.com     # walks root → TLD → authoritative

# Route packets take (use 'tracert' on Windows)
traceroute example.com

# Break down where the time goes for one request
curl -o /dev/null -s -w "dns:     %{time_namelookup}s\nconnect: %{time_connect}s\ntls:     %{time_appconnect}s\nttfb:    %{time_starttransfer}s\ntotal:   %{time_total}s\n" https://example.com

# See the TCP/TLS/HTTP details
curl -v https://example.com
```

### B. DevTools

- Load a site with the Network tab open. Count how many requests one page load makes.
- Click a request and open the **Timing** tab. Identify DNS lookup, initial connection, SSL, waiting (TTFB), and content download.
- Filter by `Doc`, `CSS`, `JS`, `Img`, and `Fetch/XHR` to see the different kinds of requests.
- Right-click a request and choose **Copy as cURL**, then run it in your terminal.

### C. Build and observe in Django

- Create a fresh project and run `runserver`. Watch the terminal log each request (method, path, status).
- Write the `TimingMiddleware` above, add it, and confirm `X-Response-Time` appears in the response headers.
- Write a middleware that prints `"before view"` and `"after view"`. Add two of them with different labels and observe the order in the console.
- Add a middleware that short-circuits and returns `HttpResponse("Blocked", status=403)` when a request has a certain header or query parameter.
- Set `DEBUG=False` with an empty `ALLOWED_HOSTS` and see what happens. Then fix it.
- Visit a URL that does not exist and see the 404. Then create a custom `404.html`.
- Run `runserver 0.0.0.0:8000` and open your site from your phone on the same Wi-Fi (add your LAN IP to `ALLOWED_HOSTS`).
- Open `wsgi.py` and `asgi.py` and read them. Notice how short they are.

---

## 13. Resources

- [MDN: Client-Server Overview](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview)
- [MDN: How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_Web_works)
- [How DNS Works (comic explainer)](https://howdns.works)
- Django docs: *Middleware*, *How Django processes a request*, *Deploying with WSGI/ASGI*
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/): DNS, TLS, CDN explained
- `man dig`, `man curl`

---

## Summary

> [!success] Key takeaways
> 1. The web is **client-server**: clients ask, servers answer, and "server" is a role, not necessarily a machine.
> 2. Typical apps are **3-tier**: browser, application (Django), database. The browser never touches the database.
> 3. A page load involves **DNS, TCP, TLS, HTTP**, then browser rendering, and one page means many requests.
> 4. In production, requests pass through **Nginx, Gunicorn/Uvicorn, then Django**, connected by WSGI or ASGI.
> 5. Django's lifecycle: **request object → middleware (in) → URL resolver → view → middleware (out) → response**.
> 6. Middleware order matters. Request goes top to bottom, response goes bottom to top.
> 7. Slow responses (high TTFB) are usually caused by your code: queries, external calls, and heavy work inside the request.
