> [!abstract] Goal of this stage
> Learn how JavaScript reads and changes a web page: selecting elements, updating content, handling events, working with forms, storing data in the browser, and using timers. Keep this stage practical. React hides most direct DOM work, but you need to understand what it does underneath, and you will still use events, forms, and storage constantly. Estimated time: 1 week.

---

## 1. What is the DOM?

The **Document Object Model (DOM)** is the browser's in-memory representation of an HTML page. The browser parses HTML into a tree of objects, and JavaScript can read and modify that tree. Changes to the tree are reflected on screen immediately.

```html
<body>
  <h1 id="title">Hello</h1>
  <ul>
    <li>One</li>
    <li>Two</li>
  </ul>
</body>
```

```text
document
└── html
    └── body
        ├── h1#title  ("Hello")
        └── ul
            ├── li  ("One")
            └── li  ("Two")
```

- `document` is the entry point to the whole tree.
- Every tag is an **element node**. Text inside tags is a **text node**.
- The DOM is not part of the JavaScript language. It is a browser API, which is why it does not exist in Node.js.
- The DOM is not the same as the HTML source. If JavaScript changes the page, the DOM changes while the HTML file stays the same. The Elements tab in DevTools shows the live DOM.

> [!tip] Django comparison
> Django templates build the HTML on the server and send finished pages. The DOM API lets JavaScript change the page in the browser after it has loaded, without a full reload. A React app is mostly this idea applied at scale.

---

## 2. Loading JavaScript into a page

```html
<head>
  <script src="app.js" defer></script>
</head>
```

| Approach | Behavior |
|---|---|
| `<script src="app.js">` in `<head>` (no attribute) | Blocks HTML parsing. The DOM is not ready when the script runs |
| `<script src="app.js">` at the end of `<body>` | Works, because the elements above it already exist |
| `<script src="app.js" defer>` | Downloads in parallel, runs after the HTML is parsed, in order. Recommended |
| `<script type="module" src="app.js">` | Enables `import`/`export`. Deferred by default |
| `<script src="app.js" async>` | Runs as soon as downloaded, in any order. For independent scripts such as analytics |

### DOMContentLoaded

If the script might run before the DOM is ready, wait for the event:

```js
document.addEventListener("DOMContentLoaded", () => {
  // the DOM is ready here
});
```

With `defer` or `type="module"`, you do not need it.

---

## 3. Selecting elements

### Modern methods (use these)

```js
document.querySelector("#title");           // first match, or null
document.querySelector(".card");            // by class
document.querySelector("ul > li");          // any CSS selector
document.querySelector("input[name='email']");

document.querySelectorAll(".card");         // all matches (a NodeList)
```

### Older methods (still common)

```js
document.getElementById("title");           // no # needed
document.getElementsByClassName("card");    // live HTMLCollection
document.getElementsByTagName("li");        // live HTMLCollection
```

### Searching within an element

```js
const list = document.querySelector("#todo-list");
const firstItem = list.querySelector("li");
const allItems = list.querySelectorAll("li");
```

### NodeList vs HTMLCollection

| | `querySelectorAll` (NodeList) | `getElementsBy*` (HTMLCollection) |
|---|---|---|
| Updates when the DOM changes | No (static snapshot) | Yes (live) |
| `forEach` | Yes | No |
| `map`, `filter` | No | No |

Neither is a real array. Convert when you need array methods:

```js
const items = [...document.querySelectorAll("li")];
const texts = Array.from(document.querySelectorAll("li"), (li) => li.textContent);
```

> [!warning] `querySelector` returns `null` when nothing matches
> Calling a method on `null` throws a `TypeError`. Check the selector and that the script runs after the element exists, or use optional chaining: `document.querySelector(".x")?.classList.add("y")`.

---

## 4. Reading and changing content

```js
const title = document.querySelector("#title");

title.textContent;                 // read the text
title.textContent = "New title";   // set the text (safe)

title.innerHTML;                   // read the HTML inside
title.innerHTML = "<em>Hi</em>";   // parse and insert HTML (risky with user data)
```

| Property | What it does |
|---|---|
| `textContent` | Gets or sets plain text. Special characters are not interpreted as HTML |
| `innerText` | Similar, but aware of CSS visibility and layout. Slower. Rarely needed |
| `innerHTML` | Gets or sets HTML markup |

> [!warning] Cross-site scripting (XSS)
> Never put untrusted data (user input, API data) into `innerHTML`. An attacker can inject `<img src=x onerror="stealCookies()">`. Use `textContent` for text, or build elements with `createElement`. React escapes values by default for the same reason, and the name `dangerouslySetInnerHTML` is a warning.

---

## 5. Attributes, properties, classes, and styles

### Attributes

```js
const link = document.querySelector("a");

link.getAttribute("href");
link.setAttribute("href", "https://example.com");
link.hasAttribute("target");
link.removeAttribute("target");

// Many attributes are also available as properties
link.href;
link.id = "main-link";
input.value;          // current value typed by the user
checkbox.checked;     // true or false
button.disabled = true;
```

> [!note] Attribute vs property
> The HTML attribute is the initial value in the markup. The property is the current live state. For an `<input>`, `getAttribute("value")` returns the original value, while `input.value` returns what the user has typed. Use properties for live state.

### Classes (preferred way to change appearance)

```js
const box = document.querySelector(".box");

box.classList.add("active");
box.classList.remove("active");
box.classList.toggle("active");          // add if missing, remove if present
box.classList.toggle("active", isOn);    // force on or off with a boolean
box.classList.contains("active");        // true or false
box.classList.replace("old", "new");
```

Avoid `box.className = "..."` for modifying one class, since it overwrites all classes.

### Inline styles

```js
box.style.backgroundColor = "tomato";    // camelCase for CSS properties
box.style.setProperty("--theme", "dark");   // CSS variables
box.style.display = "none";

getComputedStyle(box).width;             // read the final computed value
```

Prefer toggling classes defined in CSS. Use inline styles for dynamic values (such as a calculated width or position).

### Data attributes

```html
<li data-id="42" data-user-role="admin">Ada</li>
```

```js
const li = document.querySelector("li");
li.dataset.id;            // "42" (always a string)
li.dataset.userRole;      // "admin" (data-user-role becomes userRole)
li.dataset.status = "active";   // adds data-status="active"
```

Data attributes are the standard way to attach IDs and metadata to elements, which is especially useful with event delegation.

---

## 6. Creating, inserting, and removing elements

### Creating

```js
const li = document.createElement("li");
li.textContent = "New item";
li.classList.add("item");
li.dataset.id = "5";
```

### Inserting

```js
const list = document.querySelector("ul");

list.append(li);                  // add as last child (accepts several nodes and strings)
list.prepend(li);                 // add as first child
existing.before(li);              // insert before an element
existing.after(li);               // insert after an element
existing.replaceWith(li);         // replace an element

list.insertAdjacentHTML("beforeend", "<li>Static markup</li>");
```

The positions for `insertAdjacentHTML` are `beforebegin`, `afterbegin`, `beforeend`, and `afterend`. The same XSS warning applies to it.

### Removing and clearing

```js
li.remove();                      // remove an element
list.replaceChildren();           // remove all children
list.replaceChildren(a, b, c);    // replace all children with new ones
```

### Cloning

```js
const copy = li.cloneNode(true);  // true = deep copy including children
```

### Inserting many elements efficiently

```js
const fragment = document.createDocumentFragment();
for (const name of ["Ada", "Grace", "Linus"]) {
  const li = document.createElement("li");
  li.textContent = name;
  fragment.append(li);
}
list.append(fragment);            // one DOM update instead of three
```

### Building a component with a function

```js
function createTodoItem(todo) {
  const li = document.createElement("li");
  li.dataset.id = todo.id;

  const span = document.createElement("span");
  span.textContent = todo.text;

  const button = document.createElement("button");
  button.type = "button";
  button.textContent = "Delete";

  li.append(span, button);
  return li;
}
```

> [!note] React relevance
> Writing `createElement` and `append` calls by hand gets tedious quickly. React lets you describe the UI as a function of your data and updates the DOM for you. Doing this manually once makes it clear what React is automating.

---

## 7. Traversing the DOM

```js
const li = document.querySelector("li");

li.parentElement;
li.children;                  // HTMLCollection of child elements
li.firstElementChild;
li.lastElementChild;
li.nextElementSibling;
li.previousElementSibling;

li.closest("ul");             // nearest ancestor (or itself) matching the selector
li.matches(".active");        // does this element match the selector?
list.contains(li);            // is li inside list?
```

Use the `Element` versions (`parentElement`, `nextElementSibling`) rather than `parentNode` and `nextSibling`, which can return whitespace text nodes. `closest()` is especially useful with event delegation.

---

## 8. Events

An **event** is a signal that something happened: a click, a key press, a form submission, a page load. You register a function (a listener or handler) that runs when it occurs.

### addEventListener

```js
const button = document.querySelector("#save");

function handleClick(event) {
  console.log("clicked", event);
}

button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick);   // must pass the same function reference
```

```js
button.addEventListener("click", () => {
  console.log("clicked");
});
```

> [!warning] Pass the function, do not call it
> `addEventListener("click", handleClick())` runs `handleClick` immediately and registers its return value. Pass `handleClick` without parentheses.

You may see `button.onclick = ...` or `onclick="..."` in HTML attributes. Use `addEventListener`: it allows several listeners per event and has more options. React's `onClick` looks similar but works differently.

### The event object

```js
button.addEventListener("click", (event) => {
  event.type;             // "click"
  event.target;           // the element that was actually clicked
  event.currentTarget;    // the element the listener is attached to
  event.preventDefault(); // stop the browser's default action
  event.stopPropagation();   // stop the event from bubbling up
});
```

### Common events

| Category | Events |
|---|---|
| Mouse | `click`, `dblclick`, `mouseenter`, `mouseleave`, `mousemove`, `contextmenu` |
| Keyboard | `keydown`, `keyup` (use `event.key`, for example `"Enter"` or `"Escape"`) |
| Form | `submit`, `input` (every change), `change` (on commit or blur), `focus`, `blur`, `reset` |
| Document and window | `DOMContentLoaded`, `load`, `resize`, `scroll`, `beforeunload` |
| Pointer and touch | `pointerdown`, `pointerup`, `pointermove`, `touchstart` |
| Other | `error`, `online`, `offline`, `visibilitychange` |

```js
input.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    console.log("submit", input.value);
  }
});
```

`keypress` is deprecated. Use `keydown` or `keyup`.

### Listener options

```js
button.addEventListener("click", handler, { once: true });      // runs a single time
window.addEventListener("scroll", handler, { passive: true });  // promises not to call preventDefault (better scroll performance)

// Remove listeners with an AbortController (works with anonymous functions)
const controller = new AbortController();
button.addEventListener("click", () => console.log("hi"), { signal: controller.signal });
controller.abort();      // removes the listener
```

The `AbortController` pattern shows up again with `fetch` and with `useEffect` cleanup in React.

### Default actions

Some elements have built-in behavior: links navigate, forms submit and reload the page, checkboxes toggle. `event.preventDefault()` cancels it.

```js
link.addEventListener("click", (event) => {
  event.preventDefault();      // do not follow the link
});
```

---

## 9. Event propagation and delegation

When an event happens on an element, it travels through the DOM in three phases:

1. **Capturing:** from `window` down to the target.
2. **Target:** the element itself.
3. **Bubbling:** from the target back up through its ancestors to `window`.

Listeners run in the **bubbling** phase by default. Pass `{ capture: true }` to listen during the capturing phase (rarely needed).

```html
<div id="outer">
  <button id="inner">Click</button>
</div>
```

```js
outer.addEventListener("click", () => console.log("outer"));
inner.addEventListener("click", () => console.log("inner"));
// Clicking the button logs: "inner" then "outer"
```

- `event.target` is where the event started (the button).
- `event.currentTarget` is the element whose listener is running.
- `event.stopPropagation()` stops the event from continuing up, but use it sparingly because it breaks other code that listens higher up.
- Some events do not bubble, such as `focus` and `blur`. Use `focusin` and `focusout` if you need bubbling versions.

### Event delegation

Instead of attaching a listener to every child, attach one to a common parent and check `event.target`.

```js
// Without delegation: one listener per item, and new items need their own listener
document.querySelectorAll("li button").forEach((btn) => {
  btn.addEventListener("click", handleDelete);
});

// With delegation: one listener on the parent
list.addEventListener("click", (event) => {
  const button = event.target.closest("button[data-action='delete']");
  if (!button || !list.contains(button)) return;

  const li = button.closest("li");
  li.remove();
});
```

Benefits:

- Fewer listeners and better memory use.
- Works automatically for elements added later.

Use `closest()` instead of checking `event.target` directly, because the click may land on a child element inside the button (such as an icon).

---

## 10. Forms and user input

### Reading input values

```js
const input = document.querySelector("#name");

input.value;                         // always a string, even for type="number"
Number(numberInput.value);           // convert explicitly
checkbox.checked;                    // boolean
select.value;                        // selected option's value
```

### input vs change

| Event | Fires |
|---|---|
| `input` | On every keystroke or change |
| `change` | When the value is committed (on blur for text, immediately for checkboxes and selects) |

```js
input.addEventListener("input", (event) => {
  preview.textContent = event.target.value;
});
```

### Handling form submission

```js
const form = document.querySelector("#signup");

form.addEventListener("submit", (event) => {
  event.preventDefault();          // stop the page reload

  const data = new FormData(form);
  const values = Object.fromEntries(data);   // { email: "...", password: "..." }
  console.log(values);

  form.reset();
});
```

- Listen to `submit` on the **form**, not `click` on the button. This also handles pressing Enter inside a field.
- `FormData` reads every named field (the `name` attribute is required). For repeated names (multiple checkboxes), use `data.getAll("name")`. `Object.fromEntries` keeps only the last value for repeated keys.
- `FormData` can be sent directly in a `fetch` body, which is how file uploads work.

### Built-in validation

```html
<form id="signup" novalidate>
  <input name="email" type="email" required />
  <input name="age" type="number" min="18" max="120" />
  <input name="code" pattern="[A-Z]{3}" />
</form>
```

```js
form.checkValidity();         // true or false
form.reportValidity();        // shows the browser's error messages
input.validity.valueMissing;  // specific validity flags
input.setCustomValidity("Custom message");
```

Without `novalidate`, the browser blocks submission and shows messages for invalid fields automatically. Client-side validation is for user experience only. **Always validate again on the server** (Django forms or DRF serializers), because anyone can bypass browser checks.

### Useful form properties

```js
form.elements.email;          // access fields by name
input.focus();                // programmatically focus
input.select();               // select text
button.disabled = true;       // prevent double submission
```

---

## 11. Web Storage

The browser can store small amounts of data as key-value pairs.

| | `localStorage` | `sessionStorage` |
|---|---|---|
| Lifetime | Persists until cleared | Cleared when the tab closes |
| Scope | Same origin (protocol, domain, port), shared between tabs | Same origin, per tab |
| Capacity | About 5 MB | About 5 MB |

```js
localStorage.setItem("theme", "dark");
localStorage.getItem("theme");        // "dark", or null if missing
localStorage.removeItem("theme");
localStorage.clear();                 // remove everything for this origin
localStorage.length;
```

### Values are always strings

```js
localStorage.setItem("count", 5);
localStorage.getItem("count");        // "5" (a string)

// Store objects and arrays as JSON
const settings = { theme: "dark", fontSize: 16 };
localStorage.setItem("settings", JSON.stringify(settings));

const saved = JSON.parse(localStorage.getItem("settings"));   // object, or null if missing
```

### Safe loading helper

```js
function load(key, fallback) {
  try {
    const raw = localStorage.getItem(key);
    return raw === null ? fallback : JSON.parse(raw);
  } catch {
    return fallback;      // corrupted JSON or storage unavailable
  }
}

function save(key, value) {
  localStorage.setItem(key, JSON.stringify(value));
}
```

### Limits and security

- Storage is synchronous and blocks the main thread, so keep values small.
- Any JavaScript on the page can read it, including injected scripts (XSS). **Do not store sensitive data** such as passwords. Storing JWT access tokens here is a common but debated practice, because an XSS bug exposes them. This tradeoff is covered in the authentication stage.
- Users can edit or clear it, and it can be unavailable in private browsing modes. Treat it as a convenience cache, not a database.

> [!tip] Django comparison
> Server-side sessions and cookies are set and verified by Django. `localStorage` lives only in the browser and is never sent to the server automatically, unlike cookies. Cookies (`document.cookie`) can be marked `HttpOnly` so JavaScript cannot read them, which is why Django's session cookie is safer against XSS.

For larger client-side data, look at IndexedDB later. You do not need it yet.

---

## 12. Timers

```js
// Run once after a delay (milliseconds)
const timeoutId = setTimeout(() => {
  console.log("one second later");
}, 1000);

clearTimeout(timeoutId);       // cancel before it fires

// Run repeatedly
const intervalId = setInterval(() => {
  console.log("tick");
}, 1000);

clearInterval(intervalId);     // stop it
```

- The delay is a **minimum**, not a guarantee. The callback waits until the call stack is empty.
- `setTimeout(fn, 0)` does not run immediately. It runs after the current code finishes. The next stage explains why.
- Always keep the ID and clear intervals you no longer need. A forgotten `setInterval` keeps running and leaks memory. In React, clean up timers inside `useEffect`.
- Pass a function, not a call: `setTimeout(doWork, 1000)` or `setTimeout(() => doWork(x), 1000)`, not `setTimeout(doWork(), 1000)`.

### requestAnimationFrame

For animations, use `requestAnimationFrame`, which runs just before the next screen repaint:

```js
function animate() {
  box.style.left = `${position++}px`;
  if (position < 300) requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

### Debounce and throttle

Timers are the base for two common patterns. **Debounce** waits until activity stops (search inputs). **Throttle** limits calls to once per interval (scroll handlers). You wrote `debounce` in the Functions stage, and it applies directly here.

---

## 13. Other useful browser APIs (awareness)

```js
window.location.href;              // current URL
window.location.search;            // query string, like "?page=2"
new URLSearchParams(location.search).get("page");
history.pushState({}, "", "/new-path");   // change the URL without reloading (used by React Router)

navigator.clipboard.writeText("copied");
navigator.language;

window.matchMedia("(prefers-color-scheme: dark)").matches;

alert("Hi");          // blocking, avoid in real apps
confirm("Sure?");     // returns true or false
prompt("Name?");      // returns a string or null
```

`IntersectionObserver` (lazy loading, infinite scroll), `ResizeObserver`, and `MutationObserver` are covered in the advanced stage.

---

## 14. Debugging the DOM

- **Elements tab:** inspect the live DOM, edit HTML and CSS, and see which styles apply. Select an element, then type `$0` in the Console to reference it.
- **Event Listeners panel** (in the Elements tab): see which listeners are attached to an element.
- **Console:** `console.log(element)` shows the element. `console.dir(element)` shows its properties.
- **Sources tab:** set breakpoints, or click "Break on" > "subtree modifications" on an element to pause when it changes.
- **Common errors:**
  - `Cannot read properties of null` means a selector matched nothing, or the script ran before the element existed.
  - `x is not a function` usually means a typo or the wrong type (for example calling `.map` on a NodeList).
  - A form that reloads the page on submit means `preventDefault()` is missing.

---

## 15. Project: Todo app in vanilla JavaScript

**Features:** add todos, mark them done, delete them, show a remaining count, and persist everything in `localStorage`.

**Concepts practiced:** selecting elements, creating elements, form submit, event delegation, `dataset`, `localStorage` with JSON, and immutable array updates.

### Folder structure

```text
todo-app/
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
    <title>Todo App</title>
    <link rel="stylesheet" href="styles.css" />
    <script src="app.js" defer></script>
  </head>
  <body>
    <main>
      <h1>Todos</h1>

      <form id="todo-form">
        <label for="todo-input">New todo</label>
        <input id="todo-input" name="text" type="text" placeholder="What needs to be done?" required />
        <button type="submit">Add</button>
      </form>

      <ul id="todo-list"></ul>
      <p id="todo-count"></p>
    </main>
  </body>
</html>
```

### styles.css

```css
body { font-family: system-ui, sans-serif; background: #f5f5f5; }
main { max-width: 480px; margin: 2rem auto; padding: 1rem; background: #fff; border-radius: 8px; }
form { display: flex; gap: 0.5rem; flex-wrap: wrap; }
form label { width: 100%; font-size: 0.875rem; }
form input { flex: 1; padding: 0.5rem; }
ul { list-style: none; padding: 0; }
li { display: flex; align-items: center; gap: 0.5rem; padding: 0.5rem 0; border-bottom: 1px solid #eee; }
li span { flex: 1; }
li.done span { text-decoration: line-through; color: #888; }
```

### app.js

```js
const STORAGE_KEY = "todos";

const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list = document.querySelector("#todo-list");
const count = document.querySelector("#todo-count");

// State
let todos = loadTodos();

// Storage
function loadTodos() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY)) ?? [];
  } catch {
    return [];
  }
}

function saveTodos() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
}

// Rendering: build the UI from the current state
function createTodoItem(todo) {
  const li = document.createElement("li");
  li.dataset.id = todo.id;
  li.classList.toggle("done", todo.done);

  const checkbox = document.createElement("input");
  checkbox.type = "checkbox";
  checkbox.checked = todo.done;
  checkbox.dataset.action = "toggle";
  checkbox.setAttribute("aria-label", `Mark "${todo.text}" as done`);

  const text = document.createElement("span");
  text.textContent = todo.text;           // textContent keeps user input safe

  const deleteButton = document.createElement("button");
  deleteButton.type = "button";
  deleteButton.dataset.action = "delete";
  deleteButton.textContent = "Delete";

  li.append(checkbox, text, deleteButton);
  return li;
}

function render() {
  list.replaceChildren(...todos.map(createTodoItem));

  const remaining = todos.filter((todo) => !todo.done).length;
  count.textContent = `${remaining} item${remaining === 1 ? "" : "s"} left`;
}

function update(nextTodos) {
  todos = nextTodos;
  saveTodos();
  render();
}

// Events
form.addEventListener("submit", (event) => {
  event.preventDefault();

  const text = input.value.trim();
  if (!text) return;

  update([...todos, { id: Date.now(), text, done: false }]);

  form.reset();
  input.focus();
});

// One delegated listener for toggle and delete
list.addEventListener("click", (event) => {
  const control = event.target.closest("[data-action]");
  if (!control) return;

  const id = Number(control.closest("li").dataset.id);

  if (control.dataset.action === "delete") {
    update(todos.filter((todo) => todo.id !== id));
  }

  if (control.dataset.action === "toggle") {
    update(todos.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo)));
  }
});

// Initial render
render();
```

### How it works

- **State** (`todos`) is the single source of truth. The DOM is rebuilt from it by `render()`.
- Every change goes through `update()`, which replaces the state with a new array (no mutation), saves it, and re-renders.
- Event delegation means the list needs only one click listener, even though items are created dynamically.
- `data-id` ties each DOM element to a todo, and `data-action` identifies which control was clicked.

> [!note] Why this matters for React
> The pattern here, where state changes and the UI is re-rendered from state, is the central idea of React. React automates the "render from state" step and only updates the parts of the DOM that changed, so you stop writing `createElement`, `append`, and `replaceChildren` yourself.

### Extensions

- Add filter buttons (All, Active, Completed) and store the selected filter.
- Add an edit mode with double click.
- Add a "Clear completed" button.
- Support keyboard use: Enter to add, Escape to cancel editing.
- Replace `Date.now()` IDs with `crypto.randomUUID()` (available in secure contexts, which includes `localhost` and HTTPS).

---

## 16. Practice

- Select elements five different ways (`id`, class, tag, attribute, nested selector) and log them
- Change the text, class, and style of an element from the console
- Build a counter with increment, decrement, and reset buttons
- Build a dark mode toggle that adds a class to `<body>` and remembers the choice in `localStorage`
- Build a character counter that updates on every `input` event
- Create a list from an array of objects using `createElement`, then add delegation so clicking an item toggles a class
- Build an accordion or tabs component using `classList.toggle` and `data-` attributes
- Build a form with validation that shows error messages under the fields, using `FormData`
- Build a digital clock with `setInterval`, then add Start and Stop buttons that clear the interval
- Demonstrate bubbling: nest three elements, attach listeners to each, click the innermost, and observe the order. Then add `stopPropagation()` and observe the difference
- Demonstrate the XSS risk: insert `<img src=x onerror="alert(1)">` using `innerHTML`, then fix it with `textContent`
- Finish the todo app and add at least two extensions from the list above

---

## 17. Key takeaways

- The DOM is a live tree of objects that the browser builds from HTML. JavaScript can read and change it. It is a browser API, not part of the language itself.
- Use `defer` or `type="module"` on scripts so the DOM is ready when your code runs.
- `querySelector` and `querySelectorAll` handle nearly all selection. Check for `null`, and convert NodeLists to arrays when you need `map` or `filter`.
- Use `textContent` for text. Avoid `innerHTML` with untrusted data to prevent XSS.
- Change appearance by toggling classes with `classList`. Use `dataset` for attaching data to elements.
- Use `addEventListener` with function references. Know the event object, `preventDefault`, and the difference between `target` and `currentTarget`.
- Events bubble up the tree. Event delegation (one listener on a parent, with `closest()`) is efficient and works for dynamic content.
- Listen to `submit` on the form, call `preventDefault`, and read values with `FormData`. Form values are strings, and client-side validation never replaces server-side validation.
- `localStorage` stores strings only, so use `JSON.stringify` and `JSON.parse`. Never store sensitive data in it.
- Always clear timers you no longer need. Delays are minimums, not guarantees.
- The "state changes, then re-render the UI" pattern from the todo app is exactly what React formalizes.

---

## Resources

- [javascript.info: Document](https://javascript.info/document)
- [javascript.info: Introduction to Events](https://javascript.info/events)
- [javascript.info: Forms and controls](https://javascript.info/forms-controls)
- [javascript.info: Storing data in the browser](https://javascript.info/data-storage)
- [MDN: Introduction to the DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
- [MDN: Event reference](https://developer.mozilla.org/en-US/docs/Web/Events)
- [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [Eloquent JavaScript: The Document Object Model (Chapter 14), Handling Events (Chapter 15)](https://eloquentjavascript.net)
