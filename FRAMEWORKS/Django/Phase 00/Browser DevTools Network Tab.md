> [!abstract] Goal
> Learn to use the Network tab as your main tool for seeing exactly what travels between the browser and your Django app. Every concept from the earlier notes (methods, status codes, headers, cookies, sessions, redirects, forms, JSON APIs) becomes visible here. When something breaks, the Network tab usually shows you why in under a minute.

---
## 1. Why the Network Tab Matters
The browser hides HTTP from the user. The Network tab removes the curtain.

| Question                                     | Where you find the answer                               |
| -------------------------------------------- | ------------------------------------------------------- |
| Did my form submit as POST or GET?           | Method column                                           |
| Why did I get a 403 after submitting a form? | Status column, then the Response and Payload tabs       |
| Was my CSS file even loaded?                 | Filter by CSS, check status                             |
| Did Django set the session cookie?           | Headers tab, `Set-Cookie`                               |
| What JSON did the API actually return?       | Preview and Response tabs                               |
| Why is the page slow?                        | Timing tab and waterfall                                |
| Where did this redirect go?                  | Preserve log, then Location header                      |
| Why is the browser blocking my API call?     | Console CORS error plus the preflight `OPTIONS` request |

> [!important] Learn this tool early
> A large share of beginner Django bugs (missing CSRF token, wrong content type, 404 on static files, wrong redirect, missing cookie) are diagnosed fastest by opening this tab and reading the real request and response.

---

## 2. Opening DevTools

| Action | Windows / Linux | macOS |
|---|---|---|
| Open DevTools | `F12` or `Ctrl + Shift + I` | `Cmd + Option + I` |
| Open the Network tab directly | `Ctrl + Shift + E` (Firefox) | `Cmd + Option + E` (Firefox) |
| Inspect element under cursor | Right-click, then **Inspect** | Same |
| Command menu (search any tool) | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Hard reload (bypass cache) | `Ctrl + Shift + R` | `Cmd + Shift + R` |

Other tabs you will use alongside Network:

| Panel                        | Use                                                      |
| ---------------------------- | -------------------------------------------------------- |
| **Elements**                 | Live DOM and CSS                                         |
| **Console**                  | JavaScript errors, logs, and running `fetch()` by hand   |
| **Network**                  | HTTP traffic (this note)                                 |
| **Application**              | Cookies, local storage, session storage, service workers |
| **Sources**                  | JavaScript debugger                                      |
| **Performance / Lighthouse** | Deeper speed and quality audits                          |

> [!warning] The Network tab only records while it is open
> It does not show requests that happened before you opened DevTools. Open it first, then reload the page.

---

## 3. Anatomy of the Network Panel

```
+-----------------------------------------------------------------------+
| Toolbar:  Record | Clear | Filter box | Preserve log | Disable cache   |
|           | Throttling dropdown | Import / Export HAR                 |
+-----------------------------------------------------------------------+
| Type filters:  All | Fetch/XHR | JS | CSS | Img | Media | Font | Doc  |
|                | WS | Wasm | Manifest | Other                         |
+-----------------------------------------------------------------------+
| Overview timeline (optional)                                          |
+-----------------------------------------------------------------------+
| Request list (table)                      |  Details pane (on click)  |
|  Name | Status | Type | Initiator | Size   |  Headers | Payload |     |
|  | Time | Waterfall                       |  Preview | Response |     |
|                                           |  Initiator | Timing |     |
|                                           |  Cookies                  |
+-----------------------------------------------------------------------+
| Summary bar: 24 requests | 1.2 MB transferred | Finish: 1.4 s         |
|              DOMContentLoaded: 350 ms | Load: 980 ms                  |
+-----------------------------------------------------------------------+
```

### Toolbar controls

| Control | What it does | When to use it |
|---|---|---|
| **Record** (red circle) | Starts or stops logging | Stop it to freeze the list while you inspect |
| **Clear** (circle with slash) | Empties the list | Before reproducing a bug, so only relevant requests appear |
| **Filter box** | Text and property filters | Find a specific URL or status |
| **Preserve log** | Keeps entries across page navigations | **Essential** for redirects and form submits |
| **Disable cache** | Ignores the browser cache while DevTools is open | When CSS or JS changes do not show up |
| **Throttling** | Simulates slow networks or offline | Test slow connections and loading states |
| **Import / Export HAR** | Save or load a recording | Share a bug report or compare sessions |

> [!tip] The first two habits
> Turn on **Preserve log** and **Disable cache** whenever you are debugging. Preserve log stops the list from clearing on every redirect, and Disable cache makes sure you are not looking at an old copy of a file.

---

## 4. The Request List Columns

| Column | Meaning |
|---|---|
| **Name** | The last part of the URL. Hover to see the full URL. |
| **Status** | HTTP status code, or `(failed)`, `(canceled)`, `(blocked)` |
| **Type** | `document`, `stylesheet`, `script`, `fetch`, `xhr`, `png`, `font`, and so on |
| **Initiator** | What triggered the request (HTML parser, a script file and line, a redirect) |
| **Size** | Two numbers: transferred over the network, and the actual resource size after decompression |
| **Time** | Total time for that request |
| **Waterfall** | A bar showing when the request started and how long each phase took |

You can add more columns: right-click the header row and enable **Method**, **Domain**, **Protocol** (`h2`, `h3`, `http/1.1`), **Remote Address**, **Set-Cookie**, **Cookies**, **Content-Type**, and **Cache-Control**. **Method** is the most useful one to add first.

### Reading the Size column

| Display | Meaning |
|---|---|
| `1.2 kB` over `3.4 kB` | 1.2 kB sent over the wire (compressed), 3.4 kB after decompression |
| `(memory cache)` | Served from the browser's memory, no network request made |
| `(disk cache)` | Served from the browser's disk cache, no network request made |
| `(ServiceWorker)` | Served by a service worker |
| Small size with status `304` | Revalidated. Server said "not modified", no body sent. |

### Reading the Status column

| Display | What it means | Common Django cause |
|---|---|---|
| `200` | OK | Normal |
| `201` / `204` | Created / No content | API create / delete |
| `301` / `302` | Redirect | `redirect()`, `@login_required`, `APPEND_SLASH` |
| `304` | Not modified | Conditional caching working |
| `400` | Bad request | Invalid data, bad `Host` (not in `ALLOWED_HOSTS`) |
| `403` | Forbidden | Missing CSRF token, permission denied |
| `404` | Not found | Wrong URL, missing static file |
| `405` | Method not allowed | POST to a view that only accepts GET |
| `500` | Server error | Exception in your view (check the terminal) |
| `(failed)` | The request never completed | Server not running, DNS failure, CORS block, network error |
| `(canceled)` | Browser aborted it | Page navigated away, or a script cancelled it |
| `(blocked:...)` | Blocked before sending | Mixed content, an extension, CSP, request blocking |
| `(pending)` | Still waiting | Slow or stuck view |

Failed and error rows are shown in **red**.

---

## 5. Filtering and Searching

### Type buttons

| Button | Shows |
|---|---|
| **All** | Everything |
| **Fetch/XHR** | JavaScript API calls (`fetch`, `XMLHttpRequest`). The most useful one for APIs. |
| **JS / CSS / Img / Font / Media** | Static assets |
| **Doc** | HTML documents (your Django page responses, and iframes) |
| **WS** | WebSocket connections (Phase 06) |
| **Other** | Anything not listed, including SSE streams |

Hold `Ctrl` / `Cmd` and click to select several types at once.

### The filter box

Plain text matches part of the URL. You can also use properties:

| Filter | Example | Meaning |
|---|---|---|
| plain text | `api/books` | URL contains this |
| `-text` | `-analytics` | Hide URLs containing this |
| `method:` | `method:POST` | Only POST requests |
| `status-code:` | `status-code:404` | Only 404s |
| `domain:` | `domain:localhost` | Only this host |
| `mime-type:` | `mime-type:application/json` | Only JSON responses |
| `larger-than:` | `larger-than:100k` | Bigger than 100 kB |
| `has-response-header:` | `has-response-header:Set-Cookie` | Responses that set cookies |
| `cookie-name:` | `cookie-name:sessionid` | Requests involving this cookie |
| `resource-type:` | `resource-type:fetch` | By resource type |
| `is:running` | `is:running` | Requests still in progress |
| `scheme:` | `scheme:https` | By scheme |
| Regex | `/\.(css\|js)$/` | Regular expression between slashes |

Combine them with spaces: `method:POST status-code:403`.

### Search across all content

`Ctrl + F` (or `Cmd + F`) inside the Network panel opens a **search drawer** that searches **headers and bodies of every request**. Use it to find which request returned a certain string, token, or error message.

---

## 6. The Request Details Pane

Click any row to open its details. This is where most of your debugging happens.

### 6.1 Headers tab

Three sections:

**General**

```
Request URL:      http://localhost:8000/login/
Request Method:   POST
Status Code:      302 Found
Remote Address:   127.0.0.1:8000
Referrer Policy:  same-origin
```

**Response Headers** (what Django sent)

```
HTTP/1.1 302 Found
Content-Type: text/html; charset=utf-8
Location: /dashboard/
Set-Cookie: sessionid=abc123; HttpOnly; Path=/; SameSite=Lax
Vary: Cookie
```

**Request Headers** (what the browser sent)

```
POST /login/ HTTP/1.1
Host: localhost:8000
Content-Type: application/x-www-form-urlencoded
Cookie: csrftoken=xyz; sessionid=abc123
Origin: http://localhost:8000
Referer: http://localhost:8000/login/
User-Agent: Mozilla/5.0 ...
```

Things to check:

| Look at | To answer |
|---|---|
| `Request Method` | Is this the method I expected? |
| `Content-Type` (request) | Is the browser sending form data, multipart, or JSON? |
| `Cookie` (request) | Is the session or CSRF cookie actually being sent? |
| `Set-Cookie` (response) | Did Django set the cookie, and with which flags? |
| `Location` (response) | Where is the redirect going? |
| `Content-Type` (response) | HTML, JSON, or something unexpected? |
| `Cache-Control`, `ETag` | Why was this cached, or not? |
| `Access-Control-Allow-Origin` | Is CORS configured? |
| `Authorization` | Is the token being sent? |

> [!note] "Provisional headers are shown"
> This warning means the request never completed normally (blocked by an extension, cached, CORS failure, or cancelled), so the headers displayed are what the browser *intended* to send, not what actually went out.

Use the **Raw** or **view source** toggle to see headers exactly as sent, in their original order and casing.

### 6.2 Payload tab (called Request or Form Data in older versions)

Shows what the browser **sent**.

| Section | Appears when | Django reads it from |
|---|---|---|
| **Query String Parameters** | The URL has `?a=1&b=2` | `request.GET` |
| **Form Data** | `application/x-www-form-urlencoded` or `multipart/form-data` | `request.POST` and `request.FILES` |
| **Request Payload** | JSON or raw body | `request.body` (DRF: `request.data`) |

Use **view source** versus **view parsed** to toggle between the raw string (`title=Dune&price=12.99`) and the neat key-value table.

What to verify:
- Is `csrfmiddlewaretoken` in the Form Data of a POST form?
- Does every field you expect appear? (An input with no `name` attribute is missing from here.)
- For file uploads, is the content type `multipart/form-data; boundary=...`?
- For JSON APIs, is the body valid JSON and is `Content-Type: application/json` set?

### 6.3 Preview tab

A **rendered or formatted** view of the response:

- JSON: collapsible tree
- HTML: a rendered page
- Images: the picture

The best way to scan a JSON API response quickly.

### 6.4 Response tab

The **raw** response body, exactly as received. Use it to:

- Read the HTML Django produced (compare to your template)
- See Django's yellow debug page for a 500 error (`DEBUG=True`) and read the traceback
- Read the exact error message from an API
- Confirm there is no extra whitespace or stray output

> [!tip] Debug page inside the Preview tab
> When a view crashes with `DEBUG=True`, the Preview tab renders Django's full traceback page, including local variables, so you do not need to switch to the terminal.

### 6.5 Initiator tab

Shows **what caused** the request: a call stack for JavaScript-initiated requests, or "Parser" for resources discovered in HTML. Also lists requests that this request triggered. Useful for finding which script fires an unexpected API call.

### 6.6 Timing tab

Breaks one request into phases (details in section 9).

### 6.7 Cookies tab

Shows cookies **sent with the request** and cookies **set by the response**, with each attribute (`HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, `Expires`). Rejected cookies appear with a warning icon and a reason (for example, `Secure` cookie over plain HTTP, or `SameSite` rule).

### 6.8 Other tabs you may see

| Tab | Shown for |
|---|---|
| **Messages** | WebSocket frames (sent and received), Phase 06 |
| **EventStream** | Server-Sent Events, Phase 06 |
| **Response (hex)** | Binary content |

---

## 7. Right-Click Actions on a Request

Right-click any request for a powerful menu.

| Action | Use |
|---|---|
| **Copy as cURL** | Reproduce the exact request in a terminal, including cookies and headers |
| **Copy as fetch** | Get a JavaScript snippet to replay in the Console |
| **Copy URL / response / stack trace** | Quick copying |
| **Copy all as HAR** | Export for sharing |
| **Replay XHR** | Resend a Fetch/XHR request without reloading the page |
| **Block request URL / domain** | Simulate a failing resource or CDN |
| **Open in new tab** | View the response directly |
| **Save as...** | Save the response body |
| **Override content** | Replace the response locally to test a fix |

### Copy as cURL: the key debugging trick

```bash
curl 'http://localhost:8000/api/v1/books/' \
  -H 'Accept: application/json' \
  -H 'Cookie: sessionid=abc123; csrftoken=xyz' \
  -H 'X-CSRFToken: xyz' \
  --compressed
```

Run it in your terminal. If it works there but fails in the browser, the problem is browser-specific (CORS, cookies, caching). If it fails in both, the problem is in your server. You can also edit the command (change a header, remove the cookie) to experiment.

> [!danger] Copied requests contain secrets
> A copied cURL command includes your session cookie and tokens. Do not paste it into public chats, issues, or screenshots without removing them.

---

## 8. The Waterfall

The Waterfall column is a timeline: each request is a horizontal bar, positioned by when it started.

```
index.html     |==========|
site.css                  |=====|
app.js                    |========|
logo.png                           |===|
/api/books/                              |=========|
```

What it tells you:

| Pattern | Meaning |
|---|---|
| Long **left gap** before a bar | Request waited (queued behind others, or blocked by a script) |
| Long **green** section | Waiting for the server (high TTFB), usually your Django code |
| Long **blue** section | Downloading a big response |
| **Staircase** pattern | Requests depend on each other (one must finish before the next starts) |
| Very many short bars | Too many small requests |
| One extremely long bar | Slow endpoint or large file |

Vertical lines in the timeline:

- **Blue line**: `DOMContentLoaded` (HTML parsed)
- **Red line**: `load` event (all resources loaded)

Hold `Shift` while hovering over a request to highlight which requests it depended on (green) and which depended on it (red).

---

## 9. The Timing Tab in Detail

Open a request and choose **Timing**:

| Phase | Meaning | High value suggests |
|---|---|---|
| **Queueing** | Browser waited before sending | Too many parallel requests, or lower priority |
| **Stalled** | Waiting for a connection or proxy | Connection limits |
| **DNS Lookup** | Resolving the domain | Slow DNS (first visit only) |
| **Initial connection** | TCP handshake | Network distance |
| **SSL** | TLS handshake | Network distance, certificate setup |
| **Request sent** | Uploading the request | Large upload |
| **Waiting for server response (TTFB)** | **Server thinking time** | **Slow view, slow queries, slow external calls** |
| **Content Download** | Receiving the body | Large response, slow network |

Rule of thumb for Django development on `localhost`:

- DNS, connection, and SSL are about zero.
- **Waiting (TTFB) is your Django view time.** If it is 800 ms, look at your queries and logic (Phase 02 and Phase 07).
- Large **Content Download** means the response is too big. Paginate, compress, or trim fields.

> [!tip] Server-Timing header
> Django can send `Server-Timing: db;dur=53, template;dur=12` in a response, and DevTools displays those values in the Timing tab. Tools like `django-debug-toolbar` and some middleware can add it.

---

## 10. Throttling and Cache Controls

### Network throttling

The dropdown (default **No throttling**) simulates slow connections.

| Preset | Use |
|---|---|
| **Fast 4G / Slow 4G** | Typical mobile conditions |
| **3G** | Poor connection |
| **Offline** | Test error handling when the network is gone |
| **Custom** | Define your own speeds and latency |

Your `localhost` server is instant, so every page looks fast. Throttling shows what real users experience: loading spinners, missing error handling, oversized images.

### Cache behavior

| Setting | Effect |
|---|---|
| **Disable cache** (checkbox) | Bypasses the cache **only while DevTools is open** |
| Normal reload (`F5`) | Revalidates, may use cache |
| Hard reload (`Ctrl/Cmd + Shift + R`) | Skips the cache for this load |
| **Empty cache and hard reload** | Right-click the reload button with DevTools open |

When you edit CSS or JS and "nothing changes", the cause is almost always the cache. In production, Django's `ManifestStaticFilesStorage` and WhiteNoise add content hashes to filenames so browsers always get the latest version.

---

## 11. Debugging Recipes for Django

These are the situations you will meet most often. Each shows what to look for.

### Recipe 1: Form POST returns 403

1. Reproduce with **Preserve log** on.
2. Click the POST request. Status is `403`.
3. Open **Payload**: is `csrfmiddlewaretoken` present in Form Data?
4. Open **Headers**: is the `Cookie` request header carrying `csrftoken`?
5. Open **Response**: Django's CSRF failure page states the reason.

| Finding | Fix |
|---|---|
| No `csrfmiddlewaretoken` in the payload | Add `{% csrf_token %}` inside the `<form>` |
| No `csrftoken` cookie sent | Cookie blocked or domain mismatch. Check `CSRF_COOKIE_*` settings and the Cookies tab. |
| Token present but still 403 | HTTPS behind a proxy: set `CSRF_TRUSTED_ORIGINS` |
| JS `fetch` POST | Send the token in the `X-CSRFToken` header |

### Recipe 2: Static file returns 404

1. Reload with **Disable cache** on, filter **CSS** or **JS**.
2. Find the red row. Hover to see the full URL.
3. Compare the URL to where the file actually is.

| Finding | Fix |
|---|---|
| URL is `/css/site.css` | You hardcoded the path. Use `{% static 'css/site.css' %}`. |
| URL is `/static/css/site.css`, 404 | File is in the wrong folder, or `STATICFILES_DIRS` is not set |
| Works in dev, 404 in production | Run `collectstatic` and configure WhiteNoise or Nginx |

### Recipe 3: Following a redirect chain

1. Turn on **Preserve log**.
2. Submit the login form.
3. You will see two rows: `POST /login/` with `302` (and a `Location` header and a `Set-Cookie`), then `GET /dashboard/` with `200`.

| Surprise | Meaning |
|---|---|
| Redirect to `/login/?next=/dashboard/` | `@login_required` kicked in. You are not logged in. |
| Redirect to `/some/path/` from `/some/path` | `APPEND_SLASH` added the trailing slash |
| Redirect loop (`ERR_TOO_MANY_REDIRECTS`) | `SECURE_SSL_REDIRECT` behind a proxy without `SECURE_PROXY_SSL_HEADER`, or conflicting redirects |
| `POST` turned into `GET` after redirect | Normal for `301/302/303`. `307/308` preserve the method. |

### Recipe 4: Is the session cookie working?

1. Log in. Click the login POST request and open **Cookies** (or **Headers**).
2. Confirm `Set-Cookie: sessionid=...; HttpOnly; SameSite=Lax`.
3. Click the next request (`GET /dashboard/`) and confirm `Cookie: sessionid=...` is sent.
4. Open **Application, then Cookies** to see all stored cookies. Delete `sessionid` and reload to confirm you are logged out.

If the cookie is set but not stored, check the Cookies tab for a warning. Common causes: `SESSION_COOKIE_SECURE = True` while testing over plain `http://`, or a domain mismatch between `localhost` and `127.0.0.1` (these are different hosts for cookies).

### Recipe 5: Inspecting a JSON API call

1. Filter **Fetch/XHR**.
2. Click the call. Check method, status, `Content-Type`.
3. **Payload**: is the JSON body what you intended?
4. **Preview**: explore the returned structure.
5. **Copy as cURL** to reproduce and share.

| Finding | Meaning |
|---|---|
| `415 Unsupported Media Type` | Client did not send `Content-Type: application/json` |
| `400` with field errors in the response | Validation failed. Read the JSON error body. |
| `401` vs `403` | Not authenticated vs not allowed |
| `request.POST` empty in the view | Client sent JSON, but you read `request.POST`. Use `request.body` or DRF's `request.data`. |
| HTML (a login page) returned instead of JSON | A redirect to login happened. APIs should return 401, not redirect. |

### Recipe 6: CORS errors

Symptom in the Console:

```
Access to fetch at 'http://localhost:8000/api/books/' from origin
'http://localhost:3000' has been blocked by CORS policy: No
'Access-Control-Allow-Origin' header is present on the requested resource.
```

1. In the Network tab you will see an `OPTIONS` request (the **preflight**) before the real one.
2. Click it and check the response headers for `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, and `Access-Control-Allow-Headers`.
3. If the headers are missing, configure `django-cors-headers` and list the origin in `CORS_ALLOWED_ORIGINS`.

> [!note] The server did respond
> A CORS failure often shows the status as `(failed)` or `CORS error`, but your Django view may have run fine. The **browser** discarded the response. Check the terminal log to confirm Django received the request.

### Recipe 7: Page is slow

1. Reload with throttling off and **Disable cache** on.
2. Sort by **Time** (click the column header), or look at the longest waterfall bars.
3. For the slowest `document` or `fetch` request, open **Timing** and look at **Waiting for server response**.
4. If TTFB is high, switch to `django-debug-toolbar` to see queries and duplicates (N+1).
5. If **Content Download** is high or the Size is large, paginate, compress, or resize images.
6. Count requests in the summary bar. Dozens of small requests may call for bundling or HTTP/2.

### Recipe 8: Wrong HTTP method

If a button or link sends `GET` when you expected `POST` (or vice versa), the Method column shows it instantly. A `405` on a POST often means the view or URL does not allow that method. A delete link that uses `GET` is a design bug.

### Recipe 9: File upload does nothing

1. Click the POST request. In **Headers**, check request `Content-Type`.
2. If it is `application/x-www-form-urlencoded` instead of `multipart/form-data; boundary=...`, you forgot `enctype="multipart/form-data"` on the `<form>`.
3. In **Payload**, a correct upload shows the file name and content type.

### Recipe 10: 500 Internal Server Error

1. Click the failing request, open **Preview** to see the traceback (with `DEBUG=True`).
2. Also read the terminal running `runserver`. The full traceback is printed there.
3. With `DEBUG=False`, you only see a generic page. The details are in your server logs (or Sentry).

---

## 12. Troubleshooting Flow

```mermaid
flowchart TD
    A[Something is wrong on the page] --> B[Open Network tab, enable Preserve log and Disable cache]
    B --> C[Reproduce the problem]
    C --> D{Is there a red request?}
    D -- Yes --> E{Which status?}
    D -- No --> F[Check Response body and Preview for wrong content]
    E -- 4xx --> G[Read Payload, request Headers, and Response body]
    E -- 5xx --> H[Read the traceback in Preview and in the terminal]
    E -- failed --> I[Server down, wrong URL or port, or CORS block. Check Console.]
    G --> J[Copy as cURL and retest in terminal]
    H --> J
    F --> J
```

A good routine: **Clear, reproduce, find the request, read Headers, Payload, Response, in that order.**

---

## 13. The Application Tab (Cookies and Storage)

The Network tab shows cookies **in transit**. The **Application** tab shows what the browser has **stored**.

| Section | Contents | Use |
|---|---|---|
| **Cookies** | All cookies per site, with every attribute | Inspect, edit, or delete `sessionid`, `csrftoken` |
| **Local storage** | Persistent key-value data used by JavaScript | Where SPAs often keep JWT tokens (a security trade-off) |
| **Session storage** | Per-tab key-value data | Temporary UI state |
| **Cache storage / Service workers** | Offline and PWA data | Debug stale content |

Cookie table columns: `Name`, `Value`, `Domain`, `Path`, `Expires / Max-Age`, `Size`, `HttpOnly`, `Secure`, `SameSite`.

Useful experiments:
- Delete `sessionid` and refresh: you should be logged out.
- Edit the `csrftoken` value and submit a form: you should get a 403.
- Check that your `sessionid` has `HttpOnly` ticked. If it is not, JavaScript can read it.
- Compare cookies on `localhost:8000` and `127.0.0.1:8000`. They are separate.

---

## 14. Exporting and Sharing: HAR Files

A **HAR (HTTP Archive)** file is a JSON recording of every request in the Network tab, including headers, bodies, and timings.

| Action | How |
|---|---|
| Export | Click the download arrow in the toolbar, or right-click, then **Save all as HAR with content** |
| Import | Click the upload arrow, or drag a `.har` file into the panel |

Use cases: attach a recording to a bug report, compare performance before and after a change, or analyze it with other tools (WebPageTest, har-analyzer).

> [!danger] HAR files contain credentials
> A HAR includes cookies, tokens, passwords in form bodies, and personal data. **Sanitize it** (Chrome offers "Save with sensitive data" as an explicit option) before sharing, and never post one publicly.

---

## 15. Advanced Features

| Feature | How to use it | Why |
|---|---|---|
| **Request blocking** | Command menu, "Show Network request blocking", add a URL pattern | Test what happens when a CDN, font, or API fails |
| **Local overrides** | Sources, Overrides, pick a folder, then edit a response | Test a fix to a JS, CSS, or header without redeploying |
| **Replay XHR** | Right-click a Fetch/XHR request | Re-send an API call quickly while you tweak the server |
| **Console `fetch`** | Run `fetch('/api/v1/books/').then(r => r.json()).then(console.log)` in the Console | Manual API testing with your logged-in session cookies |
| **Preserve log across navigation** | Toolbar checkbox | Watch redirects |
| **Large request rows** | Settings gear, "Use large request rows" | Show more detail per row |
| **Show overview** | Settings gear | A timeline strip at the top |
| **Screenshots** | Settings gear, "Capture screenshots" | See the page as it loaded, frame by frame |
| **Group by frame** | Settings gear | Separate requests by iframe |

Example: calling a Django API from the Console using your session

```javascript
// Run in the Console while logged in to your Django site
fetch("/api/v1/books/", { headers: { Accept: "application/json" } })
  .then(r => { console.log(r.status); return r.json(); })
  .then(console.log);

// POST with CSRF
const csrf = document.cookie.split("; ").find(c => c.startsWith("csrftoken=")).split("=")[1];
fetch("/api/v1/books/", {
  method: "POST",
  headers: { "Content-Type": "application/json", "X-CSRFToken": csrf },
  body: JSON.stringify({ title: "Dune", price: "12.99" }),
}).then(r => r.json()).then(console.log);
```

Then watch both requests appear in the Network tab.

---

## 16. Differences in Other Browsers

| Browser | Notes |
|---|---|
| **Chrome / Edge** | Same engine and nearly identical DevTools. Edge adds a few extras. |
| **Firefox** | Network panel opened with `Ctrl/Cmd + Shift + E`. Has a **Cookies** tab, **Timings** tab, and "Edit and Resend" (edit a request before replaying it). Right-click menu has **Copy as cURL** and **Copy as Fetch**. |
| **Safari** | Enable via Settings, Advanced, "Show features for web developers". Network is under the **Develop** menu and Web Inspector. |

All of them show the same HTTP facts, since HTTP does not change between browsers. If you learn one, you can use any.

---

## 17. Complementary Django Tools

The Network tab shows what happens **between** browser and server. For what happens **inside** Django, pair it with:

| Tool | Shows |
|---|---|
| **`runserver` terminal log** | Method, path, and status of every request, plus tracebacks |
| **`django-debug-toolbar`** | SQL queries per page, templates used, settings, request and response data, timing |
| **Django shell** | Reproduce ORM calls: `python manage.py shell` |
| **`curl -v`, `httpie`, Postman** | Make requests without a browser, with full control |
| **Logging** | Your own `logger.info(...)` calls in views |
| **Sentry** | Production error tracking |

Terminal output for a typical request:

```
[01/Mar/2025 10:15:00] "POST /login/ HTTP/1.1" 302 0
[01/Mar/2025 10:15:00] "GET /dashboard/ HTTP/1.1" 200 4521
[01/Mar/2025 10:15:00] "GET /static/css/site.css HTTP/1.1" 200 1840
[01/Mar/2025 10:15:01] "GET /favicon.ico HTTP/1.1" 404 2187
```

Compare these lines to the Network tab rows. They should match one for one. A request in the browser with no matching terminal line never reached Django (CORS block, wrong port, cached response, or blocked by an extension).

> [!tip] The favicon 404
> Browsers automatically request `/favicon.ico`. Seeing a 404 for it in your logs is harmless, but you can add a favicon to silence it.

---

## 18. Common Mistakes

- Opening DevTools after the problem already happened, then wondering why the list is empty
- Forgetting **Preserve log** and losing the redirect that explains everything
- Forgetting **Disable cache** and debugging an old copy of a file
- Looking only at the status code and not reading the **Response** body
- Reading the Console but not the Network tab for a failed API call, or the reverse
- Assuming a `200` means the right thing happened (a login page can return `200`)
- Confusing `localhost` and `127.0.0.1` when debugging cookies
- Not checking the **Payload** tab to see what the form really sent
- Ignoring the red `(failed)` requests mixed among many successes
- Trusting the first request row instead of the one actually failing
- Sharing HAR files, screenshots, or cURL commands with live cookies and tokens
- Testing only with no throttling, so loading states and slow-network bugs are never seen
- Blaming the server for a CORS error without checking the preflight `OPTIONS` request
- Optimizing the wrong thing without looking at the Timing tab first

---

## 19. Practice Exercises

### A. Learn the interface

- Open DevTools on a news site and reload. Add the **Method**, **Domain**, **Protocol**, and **Cache-Control** columns.
- Count total requests and total transferred size from the summary bar. Then filter by `Img`, `JS`, and `CSS` and note how each contributes.
- Sort by **Size** and by **Time**. Identify the biggest and slowest requests.
- Click the main `document` request. Write down the method, status, `Content-Type`, and `Content-Encoding`. Is it compressed?
- Use filters: `method:POST`, `status-code:200`, `larger-than:100k`, and `-domain:google.com`.
- Use the search drawer (`Ctrl/Cmd + F`) to find which request contains a specific word from the page.

### B. Observe HTTP concepts from earlier notes

- Visit `https://httpbin.org/redirect/3` with **Preserve log** on and follow the chain of 302 responses.
- Visit `https://httpbin.org/cookies/set?theme=dark` and find the `Set-Cookie` header, then see the cookie in the Application tab.
- Visit `https://httpbin.org/status/404`, `/status/500`, and `/status/418` and read each status line.
- Reload a page and spot a `304 Not Modified`, a `(disk cache)`, and a `(memory cache)` row. Explain each.
- Use the Console to run `fetch("https://httpbin.org/post", {method: "POST", body: "a=1"})` and see how it appears.
- Throttle to **Slow 4G**, reload a heavy page, and watch the waterfall change.

### C. Debug your own Django project

- Create a view and template with a POST form. Submit it and examine the Payload tab. Verify `csrfmiddlewaretoken` is there.
- Remove `{% csrf_token %}`, submit, and read the 403 response. Put it back.
- Remove the `name` attribute from one input and watch the field disappear from the payload.
- Break a static file path on purpose, find the 404 in the Network tab, and fix it with `{% static %}`.
- Build a login flow and use **Preserve log** to see the `POST 302`, then the `GET 200`. Find `Set-Cookie: sessionid` and the following `Cookie` request header.
- Visit a `@login_required` page while logged out and observe the redirect to `/login/?next=...`.
- Create a view that deliberately raises an exception. Read the traceback in the **Preview** tab, then set `DEBUG=False` and see the difference.
- Add `JsonResponse` endpoints. Call them with `fetch` from the Console and inspect the JSON in Preview.
- Add a `time.sleep(2)` to a view and see the long **Waiting (TTFB)** in the Timing tab. Remove it.
- Right-click a request, choose **Copy as cURL**, run it in the terminal, then modify one header and re-run.
- Export a HAR file of one page load, open it in a text editor, and find the cookies it contains. Delete it afterward.

### D. Compare layers

- Open the `runserver` terminal and the Network tab side by side. Match each browser request with a log line, and find at least one request that never hit Django (cache hit).
- Install `django-debug-toolbar` and compare its SQL time with the TTFB shown in the Timing tab.

---

## 20. Resources

- [Chrome DevTools: Network features reference](https://developer.chrome.com/docs/devtools/network/reference)
- [Chrome DevTools: Inspect network activity](https://developer.chrome.com/docs/devtools/network)
- [Firefox Network Monitor docs](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/)
- [MDN: Debugging HTTP and CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors)
- [web.dev: Learn performance](https://web.dev/learn/performance)
- [httpbin.org](https://httpbin.org): a safe target for experiments (redirects, cookies, status codes, delays at `/delay/3`)
- [django-debug-toolbar docs](https://django-debug-toolbar.readthedocs.io)
- Django docs: *Request and response objects*, *CSRF protection*, *Cross Site Request Forgery and AJAX*
- [HAR 1.2 specification](http://www.softwareishard.com/blog/har-12-spec/)

---

## Summary

> [!success] Key takeaways
> 1. The Network tab records every HTTP request your page makes. Open it **before** reproducing a problem, and turn on **Preserve log** and **Disable cache**.
> 2. For any request, read the details in this order: **Headers** (method, status, cookies, content type), **Payload** (what you sent), **Preview / Response** (what came back).
> 3. Add the **Method** column. Use the **Fetch/XHR**, **Doc**, **CSS**, and **JS** filters, plus property filters like `method:POST status-code:403`.
> 4. Most Django bugs have a visible signature: missing `csrfmiddlewaretoken` (403), wrong static path (404), missing `enctype` on uploads, JSON sent but `request.POST` empty, `Set-Cookie` rejected, or a login redirect where JSON was expected.
> 5. The **Timing** tab shows where time goes. On localhost, **Waiting (TTFB)** is mostly your Django code.
> 6. **Copy as cURL** reproduces a browser request in the terminal and separates browser problems (CORS, cookies, cache) from server problems.
> 7. CORS failures show up as a failed request plus a Console error, and the **preflight `OPTIONS`** request tells you what the server is missing.
> 8. The **Application** tab shows stored cookies and storage. Network shows them in transit.
> 9. HAR files and copied requests contain **secrets**. Sanitize before sharing.
> 10. Pair the browser's view with the server's view: the `runserver` log and `django-debug-toolbar`. Every request should appear on both sides.

---