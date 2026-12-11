> [!abstract] Goal of this stage
> Understand how JavaScript handles work that takes time (network requests, timers, user events) without freezing the page. Learn the event loop, callbacks, Promises, `async/await`, and the Fetch API, and build an app that talks to a real API with loading and error states. This is the most important stage for connecting React to Django. Estimated time: 1 week.

---

## 1. Synchronous vs asynchronous

**Synchronous** code runs line by line, and each line waits for the previous one to finish. **Asynchronous** code starts a task and continues running while the task completes in the background. The result is handled later.

```js
console.log("start");

setTimeout(() => {
  console.log("timer finished");
}, 1000);

console.log("end");

// Output:
// start
// end
// timer finished
```

Why this matters:

- JavaScript runs your code on a **single thread**. If a function blocks for two seconds, the whole page freezes: no clicks, no scrolling, no rendering.
- Network requests, timers, file access, and user events all take unpredictable amounts of time, so they are handled asynchronously.

```js
// Blocking code: freezes the page for about 3 seconds. Never do this.
const end = Date.now() + 3000;
while (Date.now() < end) {}
```

> [!tip] Python comparison
> In Python, `requests.get(url)` blocks until the response arrives, and you use threads or `asyncio` to avoid that. In the browser, there is no blocking network call. Every I/O operation is asynchronous, and the event loop is always running. You never call `asyncio.run()`, because the runtime does that for you.

---

## 2. The event loop

JavaScript itself only has a call stack and a heap. The surrounding environment (browser or Node.js) provides timers, networking, and the event loop that coordinates everything.

### The pieces

| Part | Role |
|---|---|
| **Call stack** | Where functions execute, one at a time. Last in, first out |
| **Web APIs** (browser) or runtime APIs (Node) | Timers, `fetch`, DOM events. They do their work outside the JavaScript thread |
| **Task queue** (macrotasks) | Callbacks ready to run: timers, DOM events, I/O callbacks |
| **Microtask queue** | Higher priority callbacks: Promise reactions (`.then`, `await` continuations), `queueMicrotask` |
| **Event loop** | Watches the stack. When it is empty, it moves the next queued callback onto it |

### The loop, step by step

1. Run the current script until the call stack is empty.
2. Run **all** microtasks until the microtask queue is empty (including any new ones added along the way).
3. The browser may repaint the screen.
4. Take **one** task from the task queue and run it.
5. Repeat from step 2.

### Predict the output

```js
console.log("1 sync");

setTimeout(() => console.log("2 timeout"), 0);

Promise.resolve().then(() => console.log("3 promise"));

queueMicrotask(() => console.log("4 microtask"));

console.log("5 sync");

// Output:
// 1 sync
// 5 sync
// 3 promise
// 4 microtask
// 2 timeout
```

Order of execution: all synchronous code first, then all microtasks, then the next macrotask. Even with a delay of `0`, the timeout waits for the current code and every microtask to finish.

### Consequences

- `setTimeout(fn, 0)` means "run after the current work is done", not "run now".
- Timer delays are minimums. A busy call stack delays them.
- A long synchronous task blocks rendering and events. Split heavy work into chunks, or move CPU-heavy work to a **Web Worker**.
- Microtasks always run before the next macrotask or repaint. A microtask that keeps adding more microtasks can starve the page.

> [!note] Mental model
> JavaScript is single-threaded, but the environment is not. The browser performs the network request in parallel and puts the callback in a queue when it finishes. Your code is never interrupted in the middle of a function.

---

## 3. Callbacks

A **callback** is a function passed to another function to be called when work finishes. This was the original async pattern.

```js
setTimeout(() => console.log("done"), 1000);

button.addEventListener("click", () => console.log("clicked"));
```

### Error-first callbacks (Node.js convention)

```js
import fs from "node:fs";

fs.readFile("data.txt", "utf8", (error, data) => {
  if (error) {
    console.error("Failed:", error.message);
    return;
  }
  console.log(data);
});
```

### Callback hell

Dependent steps lead to deep nesting:

```js
getUser(1, (error, user) => {
  if (error) return handleError(error);

  getPosts(user.id, (error, posts) => {
    if (error) return handleError(error);

    getComments(posts[0].id, (error, comments) => {
      if (error) return handleError(error);

      console.log(comments);
    });
  });
});
```

Problems:

- Code drifts to the right and is hard to read.
- Error handling is repeated at every level.
- You hand control of your function to someone else's code (inversion of control). It may be called twice, never, or too late.

Promises were introduced to solve these problems. Callbacks are still everywhere (event listeners, `setTimeout`, `map`), but they are no longer the main way to sequence async work.

---

## 4. Promises

A **Promise** is an object that represents a value that will be available later (or an error if it fails).

### States

| State | Meaning |
|---|---|
| `pending` | Work in progress |
| `fulfilled` | Completed successfully, with a value |
| `rejected` | Failed, with a reason (usually an `Error`) |

A promise settles exactly once. After it is fulfilled or rejected, it never changes. Fulfilled and rejected are together called **settled**.

### Creating a promise

```js
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const success = true;
    if (success) {
      resolve("data loaded");
    } else {
      reject(new Error("something went wrong"));
    }
  }, 1000);
});
```

- The function you pass in (the executor) runs **immediately and synchronously**.
- Always reject with an `Error` object, not a string, so you get a stack trace.
- You rarely build promises by hand. Most APIs (`fetch`, for example) already return them. The most common manual use is wrapping callback APIs:

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

await sleep(500);
```

### Consuming a promise

```js
promise
  .then((value) => {
    console.log("success:", value);
  })
  .catch((error) => {
    console.error("failure:", error.message);
  })
  .finally(() => {
    console.log("always runs, success or failure");
  });
```

- `.then(onFulfilled)` runs when the promise fulfills.
- `.catch(onRejected)` runs when it rejects (shorthand for `.then(undefined, onRejected)`).
- `.finally(fn)` runs either way. It receives no arguments, and is used for cleanup such as hiding a spinner.

### Chaining

Every `.then()` returns a **new promise**, which allows flat sequences:

```js
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((response) => {
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();                 // returning a promise: the chain waits for it
  })
  .then((user) => {
    return fetch(`https://jsonplaceholder.typicode.com/posts?userId=${user.id}`);
  })
  .then((response) => response.json())
  .then((posts) => {
    console.log(`${posts.length} posts`);
  })
  .catch((error) => {
    console.error(error);                   // handles an error from any step above
  });
```

Rules of chaining:

- Returning a plain value passes it to the next `.then`.
- Returning a promise makes the chain wait for it.
- Throwing an error skips ahead to the nearest `.catch`.
- A `.catch` that returns normally **recovers** the chain, and later `.then` calls run with its return value.
- Forgetting `return` inside `.then` passes `undefined` to the next step. This is a very common bug.

### Promise.resolve and Promise.reject

```js
Promise.resolve(42);                         // already fulfilled with 42
Promise.reject(new Error("failed"));         // already rejected
```

Useful in tests, and for returning a promise from a function that sometimes has the value immediately.

### Promises are eager

A promise starts running as soon as it is created. Nothing needs to "start" it.

> [!tip] Python comparison
> A Python coroutine (`async def f()`) does nothing until it is awaited or scheduled. A JavaScript async function starts executing immediately when called, and returns a promise. A JS Promise is closer to a Python `asyncio.Task` or `Future` than to a bare coroutine.

---

## 5. Promise combinators

These run several promises together.

```js
const getUser = fetch("/api/user").then((r) => r.json());
const getPosts = fetch("/api/posts").then((r) => r.json());
const getTags = fetch("/api/tags").then((r) => r.json());
```

| Method | Fulfills when | Rejects when | Result |
|---|---|---|---|
| `Promise.all([...])` | All fulfill | **Any** rejects (fail fast) | Array of values, in the original order |
| `Promise.allSettled([...])` | All settle | Never | Array of `{ status, value }` or `{ status, reason }` |
| `Promise.race([...])` | First to settle fulfills | First to settle rejects | Value or error of the first one to finish |
| `Promise.any([...])` | First to **fulfill** | All reject (`AggregateError`) | Value of the first success |

```js
// all: run in parallel, wait for everything
const [user, posts, tags] = await Promise.all([getUser, getPosts, getTags]);

// allSettled: you want every result, even if some fail
const results = await Promise.allSettled([getUser, getPosts, getTags]);
results.forEach((result) => {
  if (result.status === "fulfilled") console.log(result.value);
  else console.error(result.reason);
});

// race: whichever finishes first (for example, a manual timeout)
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject(new Error("Timed out")), 5000)
);
const data = await Promise.race([fetch("/api/slow"), timeout]);

// any: first successful response, for example from several mirrors
const fastest = await Promise.any([fetch(urlA), fetch(urlB)]);
```

> [!note] Important
> `Promise.all` rejecting does not cancel the other promises. They keep running, and their results are ignored. Cancellation requires `AbortController` (section 9).

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `asyncio.gather(a, b)` | `Promise.all([a, b])` |
> | `asyncio.gather(a, b, return_exceptions=True)` | `Promise.allSettled([a, b])` |
> | `asyncio.wait(..., return_when=FIRST_COMPLETED)` | `Promise.race([a, b])` |

---

## 6. async/await

`async/await` is syntax on top of promises that lets asynchronous code read like synchronous code. It is the standard way to write async code today.

```js
async function loadUser(id) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
  const user = await response.json();
  return user;
}

const user = await loadUser(1);       // in a module, or inside another async function
```

### The rules

- `async` before a function makes it **always return a promise**. A returned value is wrapped in a fulfilled promise, and a thrown error becomes a rejected promise.
- `await` can be used **inside async functions** (and at the top level of ES modules). It pauses that function until the promise settles, then gives you the fulfilled value or throws the rejection reason.
- `await` pauses only the async function, **not the whole thread**. Other code keeps running.
- `await` works on any value. A non-promise value is returned after a microtask tick.

```js
async function a() { return 1; }
a().then(console.log);                 // 1, the return value is wrapped in a promise

// Arrow and method forms
const fetchData = async () => { /* ... */ };
const api = { async load() { /* ... */ } };
button.addEventListener("click", async () => {
  const data = await loadData();
});
```

### Execution order puzzle

```js
async function f() {
  console.log("f start");
  await null;
  console.log("f after await");
}

console.log("before");
f();
console.log("after");

// before
// f start
// after
// f after await
```

The code before the first `await` runs synchronously. Everything after it is scheduled as a microtask.

### Error handling with try/catch

```js
async function loadUser(id) {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    console.error("Could not load user:", error.message);
    return null;                       // or rethrow with: throw error
  } finally {
    hideSpinner();
  }
}
```

You can also handle errors at the call site:

```js
const user = await loadUser(1).catch(() => null);
```

> [!warning] `return await` inside try/catch
> `return promise` inside a `try` block exits the function before the rejection occurs, so the local `catch` will not run. Use `return await promise` when you want the `catch` or `finally` block to handle it.

### Sequential vs parallel

```js
// Sequential: about 2 seconds if each call takes 1 second
const user = await getUser();
const posts = await getPosts();

// Parallel: about 1 second, because both requests start together
const [user, posts] = await Promise.all([getUser(), getPosts()]);
```

Use sequential `await` only when one call needs the result of another. Independent requests should run in parallel.

```js
// Equivalent: start both first, then await both
const userPromise = getUser();
const postsPromise = getPosts();
const user = await userPromise;
const posts = await postsPromise;
```

### Loops

```js
const ids = [1, 2, 3];

// Sequential, one after another (for example when order matters or the server is rate limited)
for (const id of ids) {
  const user = await loadUser(id);
  console.log(user.name);
}

// Parallel
const users = await Promise.all(ids.map((id) => loadUser(id)));
```

> [!warning] `forEach` does not wait
> ```js
> ids.forEach(async (id) => {
>   await loadUser(id);       // forEach ignores the returned promises
> });
> console.log("done");        // runs before the loads finish
> ```
> Use `for...of` for sequential work, and `Promise.all(array.map(async ...))` for parallel work. The same applies to `filter` and `reduce` with async callbacks.

### Top-level await

In ES modules (`<script type="module">`, Vite projects, `.mjs` files), you can use `await` outside a function:

```js
const config = await (await fetch("/config.json")).json();
```

In classic scripts, wrap your code in an async function or an async IIFE.

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `async def f():` | `async function f() { }` |
> | `await x` | `await x` |
> | `asyncio.run(main())` | Not needed. The loop is always running |
> | `asyncio.create_task(f())` | `const p = f();` (already started) |
> | `asyncio.sleep(1)` | `await sleep(1000)` (helper from section 4) |
> | `task.cancel()` | `controller.abort()` |
> | `asyncio.wait_for(f(), 5)` | `AbortSignal.timeout(5000)` or `Promise.race` |

---

## 7. HTTP refresher

Every API call you make from React to Django is an HTTP request and response.

### Anatomy of a request and response

```text
POST /api/todos/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Authorization: Bearer <token>

{"title": "Learn fetch", "done": false}
```

```text
HTTP/1.1 201 Created
Content-Type: application/json

{"id": 7, "title": "Learn fetch", "done": false}
```

A request has a method, URL, headers, and an optional body. A response has a status code, headers, and an optional body.

### Methods and REST conventions

| Method | Purpose | Typical Django REST route | Success status |
|---|---|---|---|
| `GET` | Read data (no body, no side effects) | `GET /api/todos/` or `GET /api/todos/7/` | 200 |
| `POST` | Create | `POST /api/todos/` | 201 |
| `PUT` | Replace a resource entirely | `PUT /api/todos/7/` | 200 |
| `PATCH` | Partially update | `PATCH /api/todos/7/` | 200 |
| `DELETE` | Remove | `DELETE /api/todos/7/` | 204 |

### Status codes

| Range | Meaning | Common codes |
|---|---|---|
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request (DRF validation errors), 401 Unauthorized (not logged in), 403 Forbidden (not allowed), 404 Not Found, 405 Method Not Allowed, 409 Conflict, 422 Unprocessable Content, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

### Important headers

| Header | Direction | Purpose |
|---|---|---|
| `Content-Type` | Request and response | Format of the body, such as `application/json` |
| `Accept` | Request | Format the client wants |
| `Authorization` | Request | Credentials, such as `Bearer <token>` |
| `Cookie` / `Set-Cookie` | Both | Session handling |
| `Access-Control-Allow-Origin` | Response | CORS permission (section 8) |
| `Cache-Control` | Response | Caching rules |

### Query strings, path parameters, and body

- **Path parameter:** `/api/users/7/` identifies a specific resource.
- **Query string:** `/api/todos/?done=true&page=2` filters, sorts, or paginates.
- **Body:** data for `POST`, `PUT`, and `PATCH`. Usually JSON.

---

## 8. CORS

**CORS (Cross-Origin Resource Sharing)** is the most common first problem when a React frontend calls a Django backend.

### Same-origin policy

An **origin** is the combination of protocol, domain, and port. By default, JavaScript on one origin cannot read responses from another.

```text
Frontend:  http://localhost:5173   (Vite dev server)
Backend:   http://localhost:8000   (Django)
```

Different ports means different origins, so the browser blocks the response unless the server explicitly allows it.

### How it works

- The server adds a header such as `Access-Control-Allow-Origin: http://localhost:5173` to its response.
- For requests that are not "simple" (JSON bodies, an `Authorization` header, methods like `PUT` and `DELETE`), the browser first sends a **preflight** `OPTIONS` request asking whether the real request is allowed. If the server does not answer correctly, the real request is never sent.
- The error appears in the browser console: `Access to fetch at '...' has been blocked by CORS policy`.

### Key facts

- CORS is enforced **by browsers**. `curl`, Postman, and server-to-server requests are not affected.
- The fix is always on the **server**. You cannot fix CORS from frontend JavaScript. Setting `mode: "no-cors"` does not fix it, because it returns an unreadable response.
- If the request fails with a CORS error, the real cause may still be a server error (for example a 500 with no CORS headers), so check the Network tab and the Django logs.
- For cookies or sessions across origins, the frontend must send `credentials: "include"` and the server must allow credentials with a specific origin (not `*`).

### Django fix (preview)

```python
# pip install django-cors-headers
INSTALLED_APPS = [..., "corsheaders"]
MIDDLEWARE = ["corsheaders.middleware.CorsMiddleware", ...]   # place high, before CommonMiddleware

CORS_ALLOWED_ORIGINS = ["http://localhost:5173"]
```

Another common approach in development is a **dev proxy** (for example in Vite's config), which forwards `/api` requests to Django so that the browser sees a single origin. The full setup is covered in the Django integration stage.

---

## 9. The Fetch API

`fetch` is the built-in way to make HTTP requests. It returns a **promise** that resolves to a `Response` object. It is available in browsers and in Node 18+.

### Basic GET

```js
const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");

if (!response.ok) {
  throw new Error(`HTTP error: ${response.status}`);
}

const post = await response.json();
console.log(post.title);
```

### Two-step process

1. `await fetch(url)` resolves as soon as the **headers** arrive. You get a `Response`.
2. `await response.json()` reads and parses the **body**, which is also asynchronous.

### The most important gotcha

> [!warning] `fetch` does not reject on HTTP errors
> The promise rejects only for network-level failures (no connection, DNS failure, CORS block, aborted request). A `404` or `500` response is a **successful** fetch. Always check `response.ok` (true for status 200 to 299) or `response.status`.
>
> Python's `requests` has `response.raise_for_status()`. In JavaScript, you write the check yourself:
> ```js
> if (!response.ok) throw new Error(`HTTP ${response.status}`);
> ```

### The Response object

```js
response.ok;                          // true for 200-299
response.status;                      // 404
response.statusText;                  // "Not Found"
response.headers.get("content-type");
response.url;

await response.json();                // parse as JSON
await response.text();                // plain text
await response.blob();                // files and images
await response.formData();
```

The body can be read **only once**. Calling `response.json()` twice throws an error. Use `response.clone()` if you need to read it twice.

### POST with JSON

```js
const response = await fetch("http://localhost:8000/api/todos/", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ title: "Learn fetch", done: false }),
});

const created = await response.json();
```

`fetch` does not stringify objects for you. Forgetting `JSON.stringify` or the `Content-Type` header are the usual reasons a server does not understand your request.

### PUT, PATCH, DELETE

```js
await fetch(`${API}/todos/7/`, {
  method: "PATCH",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ done: true }),
});

const res = await fetch(`${API}/todos/7/`, { method: "DELETE" });
// A 204 response has no body. Do not call res.json() on it.
```

### Authorization header

```js
fetch(`${API}/profile/`, {
  headers: { Authorization: `Bearer ${accessToken}` },
});
```

### Sending form data and files

```js
const formData = new FormData(form);          // or new FormData() and .append("file", file)

await fetch("/api/upload/", {
  method: "POST",
  body: formData,
  // Do not set Content-Type here. The browser adds it with the correct multipart boundary.
});
```

### Query parameters

```js
const params = new URLSearchParams({ search: "john doe", page: 2, done: true });
const url = `${API}/todos/?${params}`;
// ".../todos/?search=john+doe&page=2&done=true"
```

`URLSearchParams` handles encoding for you. Avoid building query strings by hand with user input, since special characters (`&`, `#`, spaces) will break the URL. For an existing URL, use `new URL(...)` and `url.searchParams.set("page", 2)`.

### Cookies and credentials

```js
fetch(url, { credentials: "include" });       // send cookies on cross-origin requests
```

By default, cookies are sent for same-origin requests only. Session authentication with Django also requires handling the CSRF token (covered later).

### Error types to distinguish

| Situation | What happens |
|---|---|
| Server unreachable, offline, DNS failure, CORS blocked | `fetch` rejects with a `TypeError` (message such as "Failed to fetch") |
| Server responded with 4xx or 5xx | `fetch` fulfills, and `response.ok` is `false` |
| Response body is not valid JSON | `response.json()` rejects with a `SyntaxError` |
| Request was cancelled | Rejects with an `AbortError` |
| Request timed out via `AbortSignal.timeout` | Rejects with a `TimeoutError` |

### Django REST Framework error shapes

When `response.ok` is false, the body usually contains details worth showing:

```js
// 400 validation error from DRF
{ "title": ["This field is required."], "email": ["Enter a valid email address."] }

// 401, 403, 404
{ "detail": "Authentication credentials were not provided." }
```

### A reusable request helper

Wrap the repeated pieces once:

```js
async function request(url, { method = "GET", body, headers = {}, signal } = {}) {
  const response = await fetch(url, {
    method,
    headers: {
      Accept: "application/json",
      ...(body !== undefined && { "Content-Type": "application/json" }),
      ...headers,
    },
    body: body !== undefined ? JSON.stringify(body) : undefined,
    signal,
  });

  // 204 has no body. Other responses might have an empty or non-JSON body on error.
  const data = response.status === 204 ? null : await response.json().catch(() => null);

  if (!response.ok) {
    const error = new Error(data?.detail ?? `Request failed with status ${response.status}`);
    error.status = response.status;
    error.data = data;               // keep the server's validation errors available
    throw error;
  }

  return data;
}

const api = {
  get: (url, options) => request(url, options),
  post: (url, body, options) => request(url, { ...options, method: "POST", body }),
  patch: (url, body, options) => request(url, { ...options, method: "PATCH", body }),
  delete: (url, options) => request(url, { ...options, method: "DELETE" }),
};

const todos = await api.get("http://localhost:8000/api/todos/");
```

This is the idea behind libraries like Axios and the API clients you will write in React. Later you will extend it with token handling.

> [!tip] Python comparison
> | Python (`requests`) | JavaScript (`fetch`) |
> |---|---|
> | `requests.get(url, params={...})` | `fetch(`${url}?${new URLSearchParams({...})}`)` |
> | `requests.post(url, json=data)` | `fetch(url, { method: "POST", headers: {...}, body: JSON.stringify(data) })` |
> | `response.raise_for_status()` | `if (!response.ok) throw ...` |
> | `response.json()` | `await response.json()` |
> | `requests.get(url, timeout=5)` | `fetch(url, { signal: AbortSignal.timeout(5000) })` |

---

## 10. Cancelling requests: AbortController

Promises cannot be cancelled by themselves. For `fetch`, use an `AbortController`.

```js
const controller = new AbortController();

fetch("/api/slow", { signal: controller.signal })
  .then((response) => response.json())
  .then(console.log)
  .catch((error) => {
    if (error.name === "AbortError") {
      console.log("Request was cancelled");
    } else {
      console.error(error);
    }
  });

controller.abort();       // cancels the request, and the fetch promise rejects with AbortError
```

### Timeouts

`fetch` has no timeout by default and can hang for a long time.

```js
try {
  const response = await fetch(url, { signal: AbortSignal.timeout(5000) });
} catch (error) {
  if (error.name === "TimeoutError") {
    console.error("Request took longer than 5 seconds");
  }
}
```

`AbortSignal.any([signal1, signal2])` combines signals, for example a user cancel plus a timeout. It is supported in current browsers, so check compatibility if you support older ones.

### Why this matters: stale responses

Imagine a search box. The user types "ab", then "abc". Responses can arrive **out of order**, so the results for "ab" might overwrite the newer results for "abc". This is a **race condition**.

```js
let controller = null;

async function search(query) {
  controller?.abort();                       // cancel the previous request
  controller = new AbortController();

  try {
    const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    renderResults(await response.json());
  } catch (error) {
    if (error.name === "AbortError") return;   // not a real error, just superseded
    showError(error.message);
  }
}
```

> [!note] React relevance
> The same pattern is used in `useEffect` cleanup functions: when a component unmounts or its inputs change, abort the in-flight request. TanStack Query does this for you.

### Cancelling event listeners

As seen in the DOM stage, `AbortController` can also remove event listeners with `{ signal }`.

---

## 11. Common patterns

### Loading, error, and success states

Every data fetch has at least three outcomes, and your UI should handle each one.

```js
let state = { status: "idle", data: null, error: null };
// status is one of: "idle", "loading", "success", "error"

async function load() {
  state = { status: "loading", data: null, error: null };
  render();

  try {
    const data = await api.get("/api/todos/");
    state = { status: "success", data, error: null };
  } catch (error) {
    state = { status: "error", data: null, error: error.message };
  }

  render();
}
```

Handle the edge cases too: an empty result list, a network failure, and a slow response. This exact structure appears again in React with `useState`, `useEffect`, and TanStack Query.

### Debounced search

```js
const debouncedSearch = debounce(search, 300);       // debounce from the Functions stage
input.addEventListener("input", (event) => debouncedSearch(event.target.value.trim()));
```

Combine this with the abort logic above to avoid unnecessary requests and stale results.

### Retry with exponential backoff

```js
async function retry(fn, { retries = 3, delay = 500 } = {}) {
  let lastError;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      if (attempt < retries) {
        await sleep(delay * 2 ** attempt);     // 500, 1000, 2000 ms
      }
    }
  }

  throw lastError;
}

const data = await retry(() => api.get("/api/flaky"));
```

Only retry operations that are safe to repeat (such as `GET`) and failures that may be temporary (network errors, 5xx). Do not retry 4xx errors, because the same request will fail again.

### Simple in-memory cache

```js
const cache = new Map();

async function cachedGet(url) {
  if (cache.has(url)) return cache.get(url);
  const data = await api.get(url);
  cache.set(url, data);
  return data;
}
```

TanStack Query handles caching, deduplication, retries, and background refetching properly, so treat this as a learning exercise.

### Polling

```js
async function poll(fn, intervalMs, signal) {
  while (!signal.aborted) {
    await fn();
    await sleep(intervalMs);
  }
}
```

Prefer WebSockets or server-sent events for real-time features. Polling is fine for simple status checks.

---

## 12. Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Forgetting `await` | You get a `Promise` object instead of the value (`[object Promise]`, `undefined` properties) | Add `await`, or use `.then` |
| Not checking `response.ok` | 404 and 500 responses treated as success | Check `ok` and throw |
| `await` inside `forEach` | Loop does not wait | `for...of` or `Promise.all(map(...))` |
| Sequential `await` for independent calls | Unnecessarily slow | `Promise.all` |
| No `try/catch` or `.catch` | Unhandled promise rejection | Handle errors at a sensible level |
| Forgetting `return` in a `.then` | Next step receives `undefined` | Return the value or promise |
| Using `await` in a non-async function | `SyntaxError` | Mark the function `async` |
| Mixing `.then` chains and `await` in the same function | Hard to read | Pick one style, preferably `async/await` |
| Swallowing errors with an empty `catch` | Silent failures | Log, show a message, or rethrow |
| Calling `response.json()` twice | "body stream already read" error | Store the result in a variable |
| Treating `AbortError` as a failure | Error messages after intentional cancellations | Check `error.name` |
| Setting `Content-Type` manually for `FormData` | Broken multipart boundary | Let the browser set it |
| Updating the UI from a stale response | Wrong data displayed | Abort the previous request |

### Unhandled rejections

A rejected promise with no handler produces an `Uncaught (in promise)` error in the browser console. In Node.js, an unhandled rejection terminates the process by default. You can add a global safety net for logging:

```js
window.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled rejection:", event.reason);
});
```

This is for diagnostics and error reporting only. Handle expected errors where they happen.

---

## 13. Project: Weather app

Build a city weather search using the free [Open-Meteo](https://open-meteo.com) APIs. They need no API key and allow cross-origin requests from browsers. Open-Meteo's free tier is meant for non-commercial use.

**What it does:** the user enters a city, the app looks up its coordinates (geocoding API), then fetches the current weather for those coordinates (forecast API).

**Concepts practiced:** `fetch`, `async/await`, sequential dependent requests, `URLSearchParams`, error handling, `AbortController`, loading and error states, DOM updates, and `localStorage`.

### API summary

```text
Geocoding:
GET https://geocoding-api.open-meteo.com/v1/search?name=London&count=1&language=en&format=json
Response: { "results": [ { "name": "London", "latitude": 51.50853, "longitude": -0.12574, "country": "United Kingdom", "admin1": "England" } ] }
If nothing is found, the "results" key is missing entirely.

Forecast:
GET https://api.open-meteo.com/v1/forecast?latitude=51.5&longitude=-0.12&current=temperature_2m,wind_speed_10m,weather_code&timezone=auto
Response: { "current": { "temperature_2m": 14.2, "wind_speed_10m": 11.5, "weather_code": 3 },
            "current_units": { "temperature_2m": "°C", "wind_speed_10m": "km/h" } }
```

Check the Network tab and the [API documentation](https://open-meteo.com/en/docs) to confirm the exact response shape before coding.

### Folder structure

```text
weather-app/
  index.html
  styles.css
  app.js
```

### index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Weather</title>
    <link rel="stylesheet" href="styles.css" />
    <script src="app.js" defer></script>
  </head>
  <body>
    <main>
      <h1>Weather</h1>

      <form id="search-form">
        <label for="city">City</label>
        <input id="city" name="city" type="text" placeholder="e.g. London" required />
        <button type="submit">Search</button>
      </form>

      <p id="status" role="status" aria-live="polite"></p>

      <section id="result" hidden>
        <h2 id="place"></h2>
        <p id="temperature"></p>
        <p id="wind"></p>
        <p id="condition"></p>
      </section>
    </main>
  </body>
</html>
```

### styles.css

```css
body { font-family: system-ui, sans-serif; background: #f0f4f8; }
main { max-width: 420px; margin: 2rem auto; padding: 1.5rem; background: #fff; border-radius: 8px; }
form { display: flex; flex-wrap: wrap; gap: 0.5rem; }
form label { width: 100%; font-size: 0.875rem; }
form input { flex: 1; padding: 0.5rem; }
#status { min-height: 1.5rem; color: #555; }
#status.error { color: #b00020; }
#temperature { font-size: 2rem; margin: 0.25rem 0; }
```

### app.js

```js
const GEOCODING_URL = "https://geocoding-api.open-meteo.com/v1/search";
const FORECAST_URL = "https://api.open-meteo.com/v1/forecast";
const STORAGE_KEY = "lastCity";

const form = document.querySelector("#search-form");
const cityInput = document.querySelector("#city");
const statusEl = document.querySelector("#status");
const resultEl = document.querySelector("#result");
const placeEl = document.querySelector("#place");
const temperatureEl = document.querySelector("#temperature");
const windEl = document.querySelector("#wind");
const conditionEl = document.querySelector("#condition");

let currentController = null;

// API layer
async function fetchJson(url, signal) {
  const response = await fetch(url, { signal });

  if (!response.ok) {
    throw new Error(`The weather service returned an error (status ${response.status}).`);
  }

  return response.json();
}

async function geocode(city, signal) {
  const params = new URLSearchParams({
    name: city,
    count: 1,
    language: "en",
    format: "json",
  });

  const data = await fetchJson(`${GEOCODING_URL}?${params}`, signal);

  if (!data.results?.length) {
    throw new Error(`No city found matching "${city}".`);
  }

  return data.results[0];
}

async function fetchWeather({ latitude, longitude }, signal) {
  const params = new URLSearchParams({
    latitude,
    longitude,
    current: "temperature_2m,wind_speed_10m,weather_code",
    timezone: "auto",
  });

  return fetchJson(`${FORECAST_URL}?${params}`, signal);
}

// Helpers
function describeWeather(code) {
  // Simplified grouping of the WMO weather codes used by Open-Meteo
  if (code === 0) return "Clear sky";
  if (code <= 3) return "Partly cloudy";
  if (code <= 48) return "Fog";
  if (code <= 57) return "Drizzle";
  if (code <= 67) return "Rain";
  if (code <= 77) return "Snow";
  if (code <= 82) return "Rain showers";
  if (code <= 86) return "Snow showers";
  return "Thunderstorm";
}

function formatPlace({ name, admin1, country }) {
  return [name, admin1, country].filter(Boolean).join(", ");
}

// UI layer
function setStatus(message, isError = false) {
  statusEl.textContent = message;
  statusEl.classList.toggle("error", isError);
}

function renderWeather(place, weather) {
  const { current, current_units: units } = weather;

  placeEl.textContent = formatPlace(place);
  temperatureEl.textContent = `${current.temperature_2m}${units.temperature_2m}`;
  windEl.textContent = `Wind: ${current.wind_speed_10m} ${units.wind_speed_10m}`;
  conditionEl.textContent = describeWeather(current.weather_code);

  resultEl.hidden = false;
}

// Main flow
async function search(city) {
  // Cancel any request that is still in flight
  currentController?.abort();
  currentController = new AbortController();
  const { signal } = currentController;

  resultEl.hidden = true;
  setStatus("Loading...");

  try {
    const place = await geocode(city, signal);            // step 1
    const weather = await fetchWeather(place, signal);    // step 2 depends on step 1

    renderWeather(place, weather);
    setStatus("");
    localStorage.setItem(STORAGE_KEY, city);
  } catch (error) {
    if (error.name === "AbortError") return;              // replaced by a newer search

    if (error instanceof TypeError) {
      setStatus("Network error. Check your connection and try again.", true);
    } else {
      setStatus(error.message, true);
    }
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const city = cityInput.value.trim();
  if (city) search(city);
});

// Restore the last search on load
const lastCity = localStorage.getItem(STORAGE_KEY);
if (lastCity) {
  cityInput.value = lastCity;
  form.requestSubmit();
}
```

### How it works

- The code is split into an **API layer** (`fetchJson`, `geocode`, `fetchWeather`), **helpers**, and a **UI layer**, so each part has one job.
- The second request needs the coordinates from the first, so the two `await` calls are intentionally sequential.
- Every call receives the same `signal`. A new search aborts the previous one, and the `AbortError` is ignored because it is expected.
- `response.ok` is checked in one place, and the function throws, so `search` has a single `catch` for every failure type.
- Data is written to the page with `textContent`, so it cannot inject HTML.
- All four states are covered: loading, error, empty result (city not found), and success.

### Extensions

- Add a 7-day forecast using `daily=temperature_2m_max,temperature_2m_min` and render it as a list.
- Add a Celsius and Fahrenheit toggle (the API accepts `temperature_unit=fahrenheit`).
- Add autocomplete suggestions with a debounced geocoding request (`count=5`).
- Cache results in a `Map` for a few minutes so repeated searches are instant.
- Add a "Use my location" button with `navigator.geolocation.getCurrentPosition`, wrapped in a promise.
- Add a timeout with `AbortSignal.timeout` and a "Try again" button for failures.
- Build a movie search app next using TMDB or OMDb. They require a free API key, and any key used in frontend code is visible to users, so only use keys that are safe to expose. Real secrets belong on your backend, which is one reason to put Django between the browser and third-party APIs.

---

## 14. Practice

- Predict the output of the event loop example in section 2, run it, then add more `setTimeout`, `Promise`, and `console.log` calls and predict again
- Write `sleep(ms)` as a promise, then log "1", "2", "3" one second apart using `async/await`
- Convert a nested callback example (three dependent steps) into a promise chain, then into `async/await`
- Write a function that returns a promise that resolves after a random delay and sometimes rejects. Handle both outcomes
- Fetch from `https://jsonplaceholder.typicode.com/users` and display the names in a list
- Fetch a user and then that user's posts (dependent requests), then fetch a user, their posts, and their todos in parallel with `Promise.all`
- Use `Promise.allSettled` with one valid URL and one invalid URL, and print each result
- Use `Promise.race` to implement a timeout, then replace it with `AbortSignal.timeout`
- Send a `POST`, `PATCH`, and `DELETE` request to JSONPlaceholder. Log the status codes and response bodies (it fakes writes, so nothing is actually saved)
- Request `https://jsonplaceholder.typicode.com/posts/99999`. Observe that `fetch` does not reject, and add the `response.ok` check
- Reproduce the `forEach` with `async` problem, then fix it with `for...of` and with `Promise.all`
- Build the `request` helper from section 9 and use it for every call in your project
- Build a search box with a debounced, abortable request, and prove that stale responses are never displayed
- Write a `retry` function with exponential backoff and test it against a function that fails twice and then succeeds
- Finish the weather app and add at least two extensions
- Trigger a CORS error on purpose by fetching a site that does not allow cross-origin requests, and read the console message

---

## 15. Key takeaways

- JavaScript runs on one thread. Slow operations are started asynchronously, and their callbacks are queued by the event loop, so the page stays responsive.
- Event loop order: synchronous code, then all microtasks (Promise reactions), then one macrotask (timers, events), repeat. `setTimeout(fn, 0)` always runs after promises.
- Callbacks led to nested, hard-to-manage code. Promises give you chaining, a single error path, and composition.
- A promise is `pending`, `fulfilled`, or `rejected`, and settles only once. `.then` returns a new promise, `.catch` handles errors from the chain, and `.finally` is for cleanup.
- `Promise.all` runs tasks in parallel and fails fast. `allSettled` gives every outcome, `race` takes the first to settle, and `any` takes the first success.
- `async/await` is the preferred syntax. An `async` function always returns a promise, and `await` pauses only that function. Use `try/catch` for errors.
- Run independent requests in parallel with `Promise.all`. Use sequential `await` only for dependent steps. Never use `async` callbacks with `forEach`.
- `fetch` rejects only on network failures. Always check `response.ok`, and parse the body with `await response.json()` (once).
- For JSON requests, set `Content-Type: application/json` and use `JSON.stringify`. For `FormData`, let the browser set the header.
- CORS is a browser rule enforced by the server's response headers. It is fixed in Django (`django-cors-headers`), not in frontend code.
- Use `AbortController` to cancel requests, prevent stale responses, and clean up on unmount. Use `AbortSignal.timeout` for timeouts.
- Always model loading, error, empty, and success states in the UI.

---

## Resources

- [javascript.info: Promises, async/await](https://javascript.info/async)
- [javascript.info: Fetch](https://javascript.info/network)
- [javascript.info: Event loop: microtasks and macrotasks](https://javascript.info/event-loop)
- [MDN: Using Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
- [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [Jake Archibald: In The Loop (event loop talk)](https://www.youtube.com/watch?v=cCOL7MC4Pl0)
- [Eloquent JavaScript: Asynchronous Programming (Chapter 11)](https://eloquentjavascript.net)
- [Open-Meteo API documentation](https://open-meteo.com/en/docs)
- [JSONPlaceholder (free fake REST API for practice)](https://jsonplaceholder.typicode.com)
