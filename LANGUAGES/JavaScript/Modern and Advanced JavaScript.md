> [!abstract] Goal of this stage
> Learn the language features and tooling used in professional codebases: ES modules, classes, prototypes, iterators and generators, immutability patterns, regular expressions, dates, error-handling patterns, and browser APIs. Then set up a real project with Vite, ESLint, Prettier, and Vitest. Estimated time: 1 to 2 weeks.

> [!note] What to prioritize
> | Priority | Topics |
> |---|---|
> | Learn thoroughly | Modules, immutability patterns, error handling, tooling (npm, Vite, ESLint, Prettier), basic testing |
> | Learn to a working level | Classes, regular expressions, dates and `Intl`, URL and History APIs |
> | Awareness only for now | Prototype internals, generators, currying and composition, `IntersectionObserver` |

---

## 1. ES modules

A **module** is a file that has its own scope and explicitly shares code with other files through `export` and `import`. Modules are how every modern JavaScript and React project is organized.

### Named exports

```js
// utils/math.js
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export const multiply = (a, b) => a * b;

// Or export everything at the bottom
function subtract(a, b) {
  return a - b;
}
export { subtract };
```

```js
// main.js
import { add, multiply } from "./utils/math.js";
import { add as sum } from "./utils/math.js";    // rename on import
import * as math from "./utils/math.js";         // namespace object

math.add(1, 2);
```

### Default export

A module can have **one** default export.

```js
// components/Button.js
export default function Button() { /* ... */ }
```

```js
import Button from "./components/Button.js";       // any name works
import MyButton from "./components/Button.js";     // also valid
```

You can combine both kinds:

```js
import React, { useState } from "react";
```

### Named vs default

| | Named | Default |
|---|---|---|
| Count per file | Many | One |
| Import name | Must match (or be renamed with `as`) | Chosen freely by the importer |
| Editor support (auto-import, rename) | Better | Weaker, names drift between files |
| Common use | Utilities, hooks, constants | One main thing per file (often a React component) |

Pick one convention per project and stay consistent. Named exports are generally safer for refactoring.

### Re-exports and barrel files

```js
// utils/index.js (a "barrel")
export { add, multiply } from "./math.js";
export { formatDate } from "./dates.js";
export * from "./strings.js";
```

```js
import { add, formatDate } from "./utils/index.js";
```

Barrels shorten imports, but in large projects they can slow dev tooling and hurt tree-shaking. Use them sparingly.

### How modules behave

- **Own scope:** top-level variables are private to the file unless exported. Nothing leaks to `window`.
- **Strict mode** is always on.
- **Evaluated once:** the first import runs the file, and every later import gets the same cached instance. A module can therefore hold shared state (a singleton).
- **Imports are hoisted** and are **live, read-only bindings.** You cannot reassign an imported name, but you can mutate an imported object.
- **Static structure:** `import` and `export` must be at the top level. This lets bundlers remove unused exports (**tree shaking**).
- **Circular imports** (A imports B, B imports A) can produce `undefined` values at load time. Restructure by moving shared code into a third file.

### Paths

```js
import { add } from "./math.js";          // relative, starts with ./ or ../
import { add } from "../utils/math.js";
import dayjs from "dayjs";                // bare specifier, resolved from node_modules
```

- In browsers and in Node ESM, **include the file extension** (`.js`) for relative imports.
- Bundlers like Vite let you omit it, which is common in React and TypeScript projects.

### Using modules in the browser

```html
<script type="module" src="/src/main.js"></script>
```

Module scripts are deferred automatically, and top-level `await` works in them. In Vite projects this is all configured for you.

### Dynamic import

`import()` loads a module on demand and returns a promise. Bundlers split it into a separate file (**code splitting**).

```js
button.addEventListener("click", async () => {
  const { renderChart } = await import("./chart.js");
  renderChart();
});
```

`React.lazy` is built on this.

### CommonJS vs ES modules

| | CommonJS (older Node style) | ES modules |
|---|---|---|
| Import | `const fs = require("fs")` | `import fs from "node:fs"` |
| Export | `module.exports = { add }` | `export { add }` |
| Loading | Synchronous | Static analysis, async-capable |
| Where | Older Node code, many config files | Browsers, modern Node, all frontend code |

In Node, ES modules are enabled with `"type": "module"` in `package.json` or the `.mjs` extension. `__dirname` does not exist in ES modules, so use `import.meta.dirname` (Node 20.11+) or `import.meta.url`. In Vite, environment variables are read through `import.meta.env`.

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `from math_utils import add` | `import { add } from "./math_utils.js"` |
> | `import math_utils` | `import * as mathUtils from "./math_utils.js"` |
> | `from x import y as z` | `import { y as z } from "./x.js"` |
> | `__init__.py` re-exporting names | `index.js` barrel file |
> | Everything public by default (`_private` convention) | Only `export`ed names are visible |
> | `if __name__ == "__main__":` | No equivalent. Entry points are configured in tooling |

---

## 2. Classes

Classes are a cleaner syntax for creating objects with shared behavior.

```js
class User {
  // Public field
  role = "user";

  // Private field (truly private, enforced by the language)
  #password;

  // Static field
  static count = 0;

  constructor(name, password) {
    this.name = name;
    this.#password = password;
    User.count++;
  }

  // Method (lives on User.prototype, shared by all instances)
  greet() {
    return `Hi, I am ${this.name}`;
  }

  // Getter and setter
  get displayName() {
    return this.name.toUpperCase();
  }

  set displayName(value) {
    this.name = value.trim();
  }

  // Private method
  #hash(value) {
    return `hashed:${value}`;
  }

  checkPassword(attempt) {
    return this.#hash(attempt) === `hashed:${this.#password}`;
  }

  // Static method (called on the class, not on instances)
  static create(name) {
    return new User(name, "temp");
  }
}

const ada = new User("Ada", "secret");
ada.greet();                  // "Hi, I am Ada"
ada.displayName;              // "ADA" (accessed like a property)
ada.#password;                // SyntaxError: private field
User.count;                   // 1
User.create("Grace");
```

### Inheritance

```js
class Admin extends User {
  constructor(name, password, permissions) {
    super(name, password);          // must run before using "this"
    this.permissions = permissions;
  }

  greet() {                         // override
    return `${super.greet()} (admin)`;
  }
}

const admin = new Admin("Ada", "secret", ["delete"]);
admin.greet();                       // "Hi, I am Ada (admin)"
admin instanceof Admin;              // true
admin instanceof User;               // true
```

### Things to know

- Classes are **not hoisted** like function declarations. Define a class before using it.
- Calling a class without `new` throws a `TypeError`.
- Class bodies run in strict mode.
- `typeof User` is `"function"`. Classes are syntax over the prototype system (section 3).
- JavaScript has **single inheritance** only. Reuse behavior through composition or functions instead of deep hierarchies. "Prefer composition over inheritance" applies strongly here.
- `JSON.stringify` ignores private fields and prototype getters. Add a `toJSON()` method if you need custom output.

### Methods and `this`

Methods lose their `this` when passed around as callbacks (see the Functions stage). A common fix is a class field holding an arrow function:

```js
class Counter {
  count = 0;

  increment = () => {        // arrow function field: always bound to the instance
    this.count++;
  };
}

const counter = new Counter();
button.addEventListener("click", counter.increment);   // works
```

The tradeoff is that each instance gets its own copy of the function.

### Extending built-ins: custom errors

```js
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

try {
  throw new ValidationError("Email is required", "email");
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.field);
  }
}
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `def __init__(self, name):` | `constructor(name) { }` |
> | `self.name` | `this.name` |
> | `class Admin(User):` | `class Admin extends User` |
> | `super().__init__(name)` | `super(name)` |
> | `@property` | `get name() { }` |
> | `@staticmethod` / `@classmethod` | `static method() { }` |
> | `_private` (convention only) | `#private` (enforced) |
> | `__str__` | `toString()` |
> | Multiple inheritance | Not supported (use composition or mixins) |
> | `isinstance(x, User)` | `x instanceof User` |

> [!note] React relevance
> Modern React uses function components and hooks, not classes. You still need classes for custom `Error` types, and React **error boundaries** must be class components. You will also meet class components in older codebases.

---

## 3. Prototypes

Every JavaScript object has a hidden link to another object called its **prototype**. When you read a property that the object does not have, JavaScript looks it up through this chain.

```js
const animal = {
  eats: true,
  speak() {
    return "...";
  },
};

const dog = Object.create(animal);   // dog's prototype is animal
dog.barks = true;

dog.barks;                           // true (own property)
dog.eats;                            // true (found on the prototype)
dog.speak();                         // "..."

Object.getPrototypeOf(dog) === animal;   // true
Object.hasOwn(dog, "eats");              // false (inherited, not own)
```

### The prototype chain

```text
dog  ->  animal  ->  Object.prototype  ->  null
[]   ->  Array.prototype  ->  Object.prototype  ->  null
```

This is why every array has `map` and every object has `toString`: those methods live on `Array.prototype` and `Object.prototype`.

### Constructor functions (what classes replaced)

```js
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function () {
  return `Hi, I am ${this.name}`;
};

const p = new Person("Ada");
p.greet();                                         // "Hi, I am Ada"
Object.getPrototypeOf(p) === Person.prototype;     // true
```

`new Person("Ada")` does four things: creates an empty object, links its prototype to `Person.prototype`, runs the function with `this` set to the new object, and returns the object. A `class` does the same thing with nicer syntax, and class methods are stored on `ClassName.prototype`.

### Practical rules

- Methods on the prototype are shared across instances, which saves memory.
- Use `Object.getPrototypeOf` and `Object.create`. The `__proto__` property is legacy.
- Never modify built-in prototypes (`Array.prototype.myMethod = ...`). It breaks other code.
- `for...in` includes inherited enumerable properties, which is another reason to prefer `Object.entries`.
- `Object.create(null)` makes an object with no prototype, useful as a pure dictionary with no inherited keys such as `toString`.

> [!tip] Python comparison
> Python looks up attributes through the class and its MRO. JavaScript objects inherit directly from other objects, with no separate class concept underneath. Even `class` is a layer over this delegation chain.

---

## 4. Iterators and generators

### The iterable protocol

An object is **iterable** if it has a `[Symbol.iterator]()` method that returns an **iterator**: an object with a `next()` method returning `{ value, done }`. `for...of`, spread, destructuring, `Array.from`, `Map`, and `Set` all use this protocol.

```js
const iterator = [10, 20][Symbol.iterator]();

iterator.next();    // { value: 10, done: false }
iterator.next();    // { value: 20, done: false }
iterator.next();    // { value: undefined, done: true }
```

### Generators

A **generator function** (`function*`) produces values lazily with `yield`. It pauses at each `yield` and resumes when the next value is requested.

```js
function* countTo(limit) {
  for (let i = 1; i <= limit; i++) {
    yield i;
  }
}

for (const n of countTo(3)) console.log(n);    // 1, 2, 3
[...countTo(3)];                                // [1, 2, 3]

const gen = countTo(2);
gen.next();   // { value: 1, done: false }
```

Because values are produced on demand, generators can represent **infinite sequences**:

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

function* take(iterable, count) {
  if (count <= 0) return;
  let taken = 0;
  for (const item of iterable) {
    yield item;
    if (++taken >= count) return;
  }
}

[...take(naturals(), 5)];    // [1, 2, 3, 4, 5]
```

- `yield*` delegates to another iterable.
- A generator can only be consumed once.

### Making your own class iterable

```js
class Range {
  constructor(start, end) {
    this.start = start;
    this.end = end;
  }

  *[Symbol.iterator]() {
    for (let i = this.start; i < this.end; i++) yield i;
  }
}

[...new Range(1, 4)];    // [1, 2, 3]
```

### Async generators and `for await`

Useful for paginated APIs. Django REST Framework pagination returns `{ count, next, previous, results }`, where `next` is a full URL or `null`.

```js
async function* fetchAllPages(url) {
  let next = url;

  while (next) {
    const response = await fetch(next);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const data = await response.json();
    yield data.results;
    next = data.next;
  }
}

for await (const page of fetchAllPages("http://localhost:8000/api/todos/")) {
  console.log(page.length);
}
```

> [!tip] Python comparison
> Generators work almost exactly like Python's. `yield from x` is `yield* x`, `__iter__` is `[Symbol.iterator]`, and `async for` is `for await`.

> [!note] React relevance
> You will rarely write generators in React code. Understanding iterables explains why `for...of`, spread, `Array.from(map)`, and `[...set]` work. Newer engines also provide iterator helpers (such as `.map()` and `.take()` directly on iterators), so check compatibility before relying on them.

---

## 5. Immutability patterns

**Immutable** data is never changed after creation. To "change" it, you create a new copy with the change applied. React depends on this: it detects changes by comparing references (`Object.is(oldState, newState)`). If you mutate an object and set it back as state, the reference is the same, React sees no change, and the UI does not update.

### Mutating vs non-mutating operations

| Task | Mutating (avoid for state) | Immutable alternative |
|---|---|---|
| Add to array | `arr.push(x)` | `[...arr, x]` |
| Remove from array | `arr.splice(i, 1)` | `arr.filter((_, index) => index !== i)` or `arr.toSpliced(i, 1)` |
| Replace an item | `arr[i] = x` | `arr.map((item, index) => (index === i ? x : item))` or `arr.with(i, x)` |
| Sort | `arr.sort(fn)` | `arr.toSorted(fn)` |
| Reverse | `arr.reverse()` | `arr.toReversed()` |
| Set a property | `obj.key = value` | `{ ...obj, key: value }` |
| Delete a property | `delete obj.key` | `const { key, ...rest } = obj;` |
| Merge | `Object.assign(obj, other)` | `{ ...obj, ...other }` |

### Updating nested data

Copy every level on the path to the changed value. Untouched branches keep their original references.

```js
const state = {
  user: { name: "Ada", address: { city: "London", zip: "N1" } },
  todos: [{ id: 1, done: false }],
};

const next = {
  ...state,
  user: {
    ...state.user,
    address: { ...state.user.address, city: "Paris" },
  },
};

next.user.address.city;                   // "Paris"
state.user.address.city;                  // "London" (unchanged)
next.todos === state.todos;               // true (same reference, so nothing needed re-creating)
```

### Reference equality

```js
const a = { x: 1 };
const b = a;
const c = { ...a };

a === b;                // true  (same reference)
a === c;                // false (new object, same content)
Object.is(a, b);        // true  (what React uses internally)
```

### Tools and caveats

- `Object.freeze(obj)` prevents changes but is **shallow**. Nested objects can still be mutated. It silently fails outside strict mode (modules are strict, so it throws there).
- `structuredClone` makes a deep copy, but copying everything is expensive for large data. Prefer targeted updates.
- Deeply nested updates become verbose. The **Immer** library lets you write "mutating" code that produces immutable results, and it is built into Redux Toolkit and available for Zustand.

```js
import { produce } from "immer";

const next = produce(state, (draft) => {
  draft.user.address.city = "Paris";    // looks like mutation, produces a new object
});
```

- Keep state **flat** and normalized where possible. Deeply nested state is harder to update.

> [!warning] Common bug
> ```js
> const [todos, setTodos] = useState([]);
> todos.push(newTodo);       // mutates the existing array
> setTodos(todos);           // same reference: React will not re-render
> ```
> Correct version: `setTodos([...todos, newTodo]);`

---

## 6. Modern syntax recap and newer built-ins

Covered earlier and used constantly: optional chaining (`?.`), nullish coalescing (`??`), logical assignment (`??=`, `||=`, `&&=`), spread and rest, destructuring, template literals.

Other additions worth knowing:

```js
1_000_000;                                  // numeric separators
[1, 2, 3].at(-1);                           // 3
Object.hasOwn(obj, "key");                  // replaces obj.hasOwnProperty("key")
"a-b-c".replaceAll("-", "+");
[1, 2, 3, 4].findLast((n) => n % 2 === 1);  // 3
structuredClone(value);                     // deep copy
crypto.randomUUID();                        // unique id (secure contexts only)

// Grouping (ES2024, supported in current browsers and Node 21+)
Object.groupBy(users, (user) => user.role);
// { admin: [...], user: [...] }
```

Before using a very new feature, check support on [MDN](https://developer.mozilla.org) or [caniuse.com](https://caniuse.com), and check the Node version you deploy with.

---

## 7. Regular expressions

A **regular expression** (regex) describes a text pattern. Use it for searching, validating loosely, and transforming strings.

### Creating

```js
const literal = /hello/i;                  // literal syntax (preferred)
const dynamic = new RegExp("hello", "i");  // when the pattern is built from a string
```

### Flags

| Flag | Meaning |
|---|---|
| `g` | Global: find all matches, not just the first |
| `i` | Case-insensitive |
| `m` | Multiline: `^` and `$` match at line boundaries |
| `s` | Dot also matches newline |
| `u` | Full Unicode support |
| `y` | Sticky: match only at `lastIndex` |

### Syntax cheat sheet

| Pattern | Matches |
|---|---|
| `.` | Any character except newline |
| `\d` `\w` `\s` | Digit, word character (letters, digits, `_`), whitespace |
| `\D` `\W` `\S` | The opposites |
| `\b` | Word boundary |
| `^` `$` | Start and end of string (or line with `m`) |
| `[abc]` `[^abc]` `[a-z]` | Character set, negated set, range |
| `*` `+` `?` | 0 or more, 1 or more, 0 or 1 |
| `{3}` `{2,5}` `{2,}` | Exact count, range, minimum |
| `*?` `+?` | Lazy (shortest) versions |
| `(abc)` | Capturing group |
| `(?:abc)` | Non-capturing group |
| `(?<name>abc)` | Named group |
| `a\|b` | Alternation (a or b) |
| `(?=x)` `(?!x)` | Lookahead: followed by x, not followed by x |
| `(?<=x)` `(?<!x)` | Lookbehind: preceded by x, not preceded by x |
| `\1` | Backreference to group 1 |

### Methods

```js
const date = "Released on 2024-01-15.";

// test: does it match? (returns boolean)
/\d{4}-\d{2}-\d{2}/.test(date);              // true

// match without g: first match with groups
const m = date.match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);
m[0];                  // "2024-01-15"
m[1];                  // "2024"
m.groups.year;         // "2024"
m.index;               // position of the match, or null if there was no match overall

// match with g: array of all matches (no groups)
"a1 b22 c333".match(/\d+/g);                 // ["1", "22", "333"]

// matchAll: iterator of full match objects (requires g)
for (const match of "#js #react".matchAll(/#(\w+)/g)) {
  console.log(match[1]);                      // "js", then "react"
}

// replace and replaceAll
"2024-01-15".replace(/(\d+)-(\d+)-(\d+)/, "$3/$2/$1");     // "15/01/2024"
"a-b-c".replace(/-/g, "+");                                // "a+b+c"
"john smith".replace(/\b\w/g, (char) => char.toUpperCase());   // "John Smith"

// split
"a, b;  c".split(/[,;]\s*/);                 // ["a", "b", "c"]
```

### Gotchas

```js
// 1. A regex with the g flag remembers its position (lastIndex)
const re = /a/g;
re.test("a");     // true
re.test("a");     // false (continues from lastIndex, then resets)
// Avoid g with test(), or create the regex inline each time.

// 2. match() returns null when there is no match
const result = "abc".match(/\d/);
result?.[0];      // safe access

// 3. Escape special characters when building patterns from user input
const escapeRegex = (text) => text.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
new RegExp(escapeRegex(userInput), "i");
```

### Good practice

- Keep patterns simple. Add comments or name groups for anything complicated.
- Do not parse HTML with regex. Use the DOM.
- Do not try to fully validate email addresses with a regex. Use `type="email"` in the browser and verify by sending a confirmation email on the server.
- Beware **catastrophic backtracking** (ReDoS): nested quantifiers like `(a+)+$` on user input can freeze a program.
- Test patterns interactively at [regex101.com](https://regex101.com) (choose the JavaScript flavor).

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `re.search(p, s)` | `s.match(re)` or `re.exec(s)` |
> | `re.match(p, s)` (anchored at start) | JS has no equivalent. Add `^` yourself |
> | `re.findall(p, s)` | `s.match(/p/g)` or `s.matchAll(/p/g)` |
> | `re.sub(p, repl, s)` | `s.replace(/p/g, repl)` |
> | `(?P<name>...)` | `(?<name>...)` |
> | Raw strings `r"\d+"` | Not needed in `/\d+/` literals. In `new RegExp("\\d+")` backslashes must be doubled |

---

## 8. Dates and `Intl`

### The `Date` object and its quirks

```js
const now = new Date();
Date.now();                           // milliseconds since 1970-01-01 UTC (a number)

new Date("2024-01-15T10:30:00Z");     // from an ISO string (best practice)
new Date(2024, 0, 15);                // year, MONTH (0-based!), day, in local time
new Date(1705314600000);              // from a timestamp

date.getFullYear();
date.getMonth();                      // 0 to 11 (January is 0)
date.getDate();                       // day of month, 1 to 31
date.getDay();                        // day of week, 0 is Sunday
date.getTime();                       // timestamp
date.toISOString();                   // "2024-01-15T10:30:00.000Z" (always UTC)
```

Known pitfalls:

- **Months are zero-based**, but days of the month are not.
- **Date-only strings are parsed as UTC, date-time strings without a zone as local time:**
  ```js
  new Date("2024-01-15");            // midnight UTC
  new Date("2024-01-15T00:00:00");   // midnight local time
  ```
  In a timezone behind UTC (for example New York), the first one displays as January 14 in local time. This is one of the most common date bugs.
- `Date` objects are **mutable**: `setDate`, `setMonth`, and others change the object in place. Copy with `new Date(date)` before modifying.
- An invalid date does not throw. It produces `Invalid Date`, and `Number.isNaN(date.getTime())` is `true`.
- Date arithmetic across daylight saving changes is error-prone. Use a library for anything beyond simple differences.

```js
const addDays = (date, days) => {
  const copy = new Date(date);
  copy.setDate(copy.getDate() + days);
  return copy;
};

const diffInDays = (a, b) => Math.round((b - a) / 86_400_000);
```

### Formatting with `Intl` (built in)

```js
const date = new Date("2024-01-15T10:30:00Z");

date.toLocaleDateString("en-US", { year: "numeric", month: "short", day: "numeric" });
// "Jan 15, 2024"

new Intl.DateTimeFormat("en-GB", { dateStyle: "full", timeStyle: "short", timeZone: "UTC" }).format(date);

new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(1234.5);
// "$1,234.50"

new Intl.NumberFormat("en-US", { notation: "compact" }).format(1200);
// "1.2K"

new Intl.RelativeTimeFormat("en", { numeric: "auto" }).format(-1, "day");
// "yesterday"
```

Create formatter objects once and reuse them when formatting many values, since construction is relatively expensive.

### Libraries

| Library | Notes |
|---|---|
| **date-fns** | Collection of pure functions, tree-shakeable, immutable. A good default |
| **Day.js** | Tiny, Moment-like chaining API |
| **Luxon** | Strong timezone support |
| Moment.js | Legacy. Do not start new projects with it |
| `Temporal` | The modern replacement for `Date`. Check support before using it |

```js
import { format, parseISO, addDays, formatDistanceToNow, isBefore } from "date-fns";

format(parseISO("2024-01-15T10:30:00Z"), "MMM d, yyyy");
addDays(new Date(), 7);
formatDistanceToNow(parseISO("2024-01-15T10:30:00Z"), { addSuffix: true });
```

### Working with Django

- Store and transmit timestamps as **ISO 8601 strings in UTC**, and convert to local time only for display. Django with `USE_TZ = True` stores aware datetimes, and DRF serializes them as ISO 8601 strings.
- `new Date(isoString)` parses them directly.
- For **date-only** fields (birthdays, due dates), treat the value as a plain `"YYYY-MM-DD"` string, or format it with `timeZone: "UTC"`, so timezone conversion does not shift the day.

---

## 9. Functional programming concepts

Functional style builds programs from small, pure functions that are combined. You already use it with `map`, `filter`, and `reduce`.

### Function composition

```js
const pipe = (...fns) => (input) => fns.reduce((value, fn) => fn(value), input);
const compose = (...fns) => (input) => fns.reduceRight((value, fn) => fn(value), input);

const trim = (s) => s.trim();
const lower = (s) => s.toLowerCase();
const slugify = (s) => s.replace(/\s+/g, "-");

const toSlug = pipe(trim, lower, slugify);
toSlug("  Hello World  ");     // "hello-world"
```

`pipe` runs left to right, `compose` runs right to left.

### Partial application and currying

**Partial application** fixes some arguments of a function in advance. **Currying** turns a function of several arguments into a chain of single-argument functions.

```js
const add = (a) => (b) => a + b;
const add5 = add(5);
add5(3);                         // 8

const hasRole = (role) => (user) => user.role === role;
users.filter(hasRole("admin"));

// A generic curry helper
const curry = (fn) =>
  function curried(...args) {
    return args.length >= fn.length
      ? fn(...args)
      : (...more) => curried(...args, ...more);
  };

const volume = curry((w, h, d) => w * h * d);
volume(2)(3)(4);                 // 24
volume(2, 3)(4);                 // 24
```

`fn.length` counts only parameters before the first default or rest parameter, so `curry` has limits.

### Practical guidance

- Prefer pure functions and immutable updates. They are easy to test and reason about.
- Prefer declarative array pipelines (`filter`, `map`, `reduce`) over manual loops with mutation, but write a plain loop when it is clearer.
- Do not over-engineer. Readable code beats clever code.

> [!note] React relevance
> Components are functions of props and state, hooks are composable functions, and handlers like `onClick={() => remove(id)}` are closures and partial application in practice. The mindset matters more than the vocabulary.

---

## 10. Error handling patterns

### Custom error classes

```js
export class ApiError extends Error {
  constructor(message, { status, data, cause } = {}) {
    super(message, { cause });
    this.name = "ApiError";
    this.status = status;
    this.data = data;
  }
}

try {
  await api.get("/todos/");
} catch (error) {
  if (error instanceof ApiError && error.status === 401) {
    redirectToLogin();
  } else {
    throw error;                        // not ours to handle, pass it up
  }
}
```

### Preserve the original error with `cause`

```js
try {
  await fetch(url);
} catch (error) {
  throw new Error("Could not load the dashboard", { cause: error });
}
```

### Principles

- **Throw errors in low-level code, handle them at boundaries** (for example the UI layer that can show a message). Do not catch an error unless you can do something useful with it.
- **Rethrow what you cannot handle.** An empty `catch {}` hides bugs.
- Separate **expected failures** (validation errors, 404, no network) from **bugs** (a `TypeError` from your own code). Show friendly messages for the first kind, and log the second kind.
- Always throw `Error` objects (or subclasses), never strings, so you keep stack traces.
- `catch (error)` can receive anything, so check with `instanceof` before reading properties.
- Use `finally` for cleanup such as hiding spinners and re-enabling buttons.

### Async specifics

```js
// Await inside try so rejections are caught
try {
  return await riskyCall();             // "return await" makes the local catch work
} catch (error) {
  // ...
}

// Handle each result separately when failures are independent
const results = await Promise.allSettled([loadUser(), loadPosts()]);

// A small helper that returns [data, error] instead of throwing
async function attempt(promise) {
  try {
    return [await promise, null];
  } catch (error) {
    return [null, error];
  }
}

const [user, error] = await attempt(api.get("/user/"));
if (error) showMessage(error.message);
```

### Mapping Django REST Framework validation errors to form fields

DRF returns `400` with a body like `{ "email": ["Enter a valid email address."], "non_field_errors": ["..."] }`.

```js
function getFieldErrors(error) {
  if (!(error instanceof ApiError) || error.status !== 400) return {};
  if (typeof error.data !== "object" || error.data === null) return {};

  return Object.fromEntries(
    Object.entries(error.data).map(([field, messages]) => [field, [messages].flat().join(" ")])
  );
}

// { email: "Enter a valid email address.", non_field_errors: "..." }
```

### Global safety nets (for logging, not control flow)

```js
window.addEventListener("error", (event) => report(event.error));
window.addEventListener("unhandledrejection", (event) => report(event.reason));
```

Production apps send these to a monitoring service such as Sentry. In React, **error boundaries** catch errors thrown while rendering, but not errors in event handlers or async code, so you still need `try/catch` there.

---

## 11. Browser APIs worth knowing

### URL and URLSearchParams

```js
const url = new URL("/api/todos/", "http://localhost:8000");
url.searchParams.set("page", 2);
url.searchParams.append("tag", "work");
url.toString();         // "http://localhost:8000/api/todos/?page=2&tag=work"

const current = new URL(window.location.href);
current.pathname;
current.searchParams.get("page");
```

### IntersectionObserver

Runs a callback when elements enter or leave the viewport. It is used for lazy loading, infinite scroll, and "scroll into view" animations, and it is much cheaper than listening to `scroll` events.

```js
const sentinel = document.querySelector("#load-more-sentinel");

const observer = new IntersectionObserver(
  (entries) => {
    if (entries[0].isIntersecting) loadNextPage();
  },
  { rootMargin: "200px" }               // trigger 200px before it becomes visible
);

observer.observe(sentinel);
// observer.disconnect();               // clean up when done
```

For simple image lazy loading, the native `<img loading="lazy">` attribute is enough.

### History API (how single-page app routing works)

```js
history.pushState({}, "", "/todos/7");      // change the URL without reloading
history.replaceState({}, "", "/todos");     // replace the current entry
window.addEventListener("popstate", renderRoute);   // back and forward buttons
```

A tiny client-side router:

```js
function navigate(path) {
  history.pushState({}, "", path);
  renderRoute();
}

document.addEventListener("click", (event) => {
  const link = event.target.closest("a[data-link]");
  if (!link) return;
  event.preventDefault();
  navigate(link.getAttribute("href"));
});

window.addEventListener("popstate", renderRoute);
```

React Router does this for you. Because the browser only ever loads `index.html`, a production server must return `index.html` for unknown paths (a "SPA fallback"), or refreshing `/todos/7` will return 404. Vite's dev server does this already.

### Others (awareness)

| API | Use |
|---|---|
| `ResizeObserver` | React to element size changes |
| `MutationObserver` | React to DOM changes |
| Web Workers | Run heavy computation off the main thread |
| `WebSocket` | Real-time two-way communication (Django Channels) |
| `BroadcastChannel` and the `storage` event | Communicate between tabs |
| Clipboard, Geolocation, Notifications | Device and browser features, behind permissions |
| `matchMedia` | Detect dark mode or screen size in JavaScript |

---

## 12. Tooling

### npm in depth

```bash
npm install                 # install all dependencies from package.json
npm install axios           # add a dependency
npm install -D vitest       # add a development-only dependency
npm uninstall axios
npm ci                      # clean install exactly from the lockfile (use in CI)
npm outdated                # list outdated packages
npm audit                   # check for known vulnerabilities
npx vite --version          # run a package binary without a global install
```

`package.json` essentials:

```json
{
  "name": "my-app",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write .",
    "test": "vitest",
    "test:run": "vitest run"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

- **Scripts** run with `npm run <name>`. `npm test` and `npm start` do not need `run`.
- **`dependencies`** are needed at runtime (in the bundle). **`devDependencies`** are build and test tools.
- **Version ranges:** `^1.2.3` allows 1.x.x updates, `~1.2.3` allows 1.2.x updates, and `1.2.3` is exact.
- Commit `package-lock.json`. It pins exact versions, like a Python lockfile.
- Alternatives to npm: **pnpm** (fast, disk efficient), **yarn**, and **bun**. They all read `package.json`.

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `pip install -r requirements.txt` | `npm install` |
> | `pip install --dev` / dev groups in Poetry | `npm install -D` |
> | `poetry.lock` / `pip freeze` | `package-lock.json` |
> | `Makefile` / `tox` commands | `scripts` in `package.json` |
> | Ruff, flake8 | ESLint |
> | Black | Prettier |
> | pytest | Vitest |

### Vite

**Vite** is the standard build tool for modern frontend projects. It provides a fast dev server with hot module replacement (changes appear instantly without a full reload) and a production bundler that outputs optimized static files.

```bash
npm create vite@latest my-app -- --template vanilla     # or react, react-ts
cd my-app
npm install
npm run dev          # dev server, usually http://localhost:5173
npm run build        # outputs optimized files to dist/
npm run preview      # serve the production build locally
```

Typical layout:

```text
my-app/
  index.html          # the entry point, at the project root
  package.json
  vite.config.js
  public/             # static files copied as-is (favicon, robots.txt)
  src/
    main.js           # loaded from index.html with <script type="module">
    ...
  dist/               # build output, never commit
```

**Environment variables:** put them in `.env` files. Only names starting with `VITE_` are exposed to your code.

```text
# .env
VITE_API_URL=http://localhost:8000/api
```

```js
const API_URL = import.meta.env.VITE_API_URL ?? "/api";
import.meta.env.DEV;     // true in dev
import.meta.env.PROD;    // true in a production build
```

> [!warning] Frontend environment variables are public
> Everything with a `VITE_` prefix is embedded in the JavaScript bundle and visible to anyone. Never put secrets (private API keys, passwords) in them. Keep secrets on your Django backend. Add `.env.local` to `.gitignore`.

**Dev proxy to Django:** forward `/api` requests to the backend so the browser sees one origin during development (no CORS configuration needed in dev).

```js
// vite.config.js
import { defineConfig } from "vite";

export default defineConfig({
  server: {
    proxy: {
      "/api": "http://localhost:8000",
    },
  },
});
```

Then call `fetch("/api/todos/")` from your code. You still need proper CORS settings or a reverse proxy in production if the frontend and API are on different origins.

### ESLint

ESLint analyzes your code for bugs and bad patterns (unused variables, undefined names, `==` instead of `===`). It does not mainly deal with formatting.

```bash
npm install -D eslint @eslint/js globals eslint-config-prettier
```

```js
// eslint.config.js (the current "flat config" format)
import js from "@eslint/js";
import globals from "globals";
import prettier from "eslint-config-prettier";

export default [
  { ignores: ["dist"] },
  js.configs.recommended,
  {
    languageOptions: {
      globals: globals.browser,
    },
    rules: {
      eqeqeq: "error",
      "no-var": "error",
      "prefer-const": "error",
      "no-unused-vars": "warn",
    },
  },
  prettier,          // keep last: turns off rules that conflict with Prettier
];
```

Older tutorials use `.eslintrc` files, which is the legacy format. React and TypeScript projects add their own plugins and presets, which the Vite templates configure for you.

### Prettier

Prettier is an opinionated code formatter. It ends style debates by formatting everything the same way.

```bash
npm install -D prettier
```

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100
}
```

```bash
npx prettier --write .       # format everything
npx prettier --check .       # check only (for CI)
```

Format on save in VS Code (`settings.json`):

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

Division of labor: **Prettier formats, ESLint finds problems.** Later you can add Husky and lint-staged to run both before every commit.

---

## 13. Testing with Vitest

Vitest is a fast test runner that works with Vite and shares its configuration. Jest is similar, and the APIs are nearly identical.

```bash
npm install -D vitest
```

Add `"test": "vitest"` to `scripts`. Vitest finds files named `*.test.js` or `*.spec.js`. `npm test` runs in watch mode locally, and `npx vitest run` runs once (use it in CI).

### Writing tests

```js
// src/utils/format.js
export function formatPrice(cents) {
  return `$${(cents / 100).toFixed(2)}`;
}
```

```js
// src/utils/format.test.js
import { describe, it, expect } from "vitest";
import { formatPrice } from "./format.js";

describe("formatPrice", () => {
  it("formats cents as dollars", () => {
    expect(formatPrice(1999)).toBe("$19.99");
  });

  it("handles zero", () => {
    expect(formatPrice(0)).toBe("$0.00");
  });
});
```

### Common matchers

| Matcher | Use |
|---|---|
| `toBe(x)` | Strict equality for primitives and same reference |
| `toEqual(x)` | Deep equality for objects and arrays |
| `toStrictEqual(x)` | Deep equality that also checks `undefined` properties and types |
| `toBeTruthy()` `toBeFalsy()` `toBeNull()` `toBeUndefined()` | Truthiness checks |
| `toContain(x)` `toHaveLength(n)` | Arrays and strings |
| `toBeCloseTo(x)` | Floating-point numbers |
| `toThrow(msg)` | Function throws (wrap the call in a function) |
| `resolves` / `rejects` | Promise outcomes |
| `toHaveBeenCalledWith(...)` `toHaveBeenCalledTimes(n)` | Mock calls |

```js
expect(() => divide(1, 0)).toThrow("Cannot divide by zero");
await expect(loadUser(1)).resolves.toEqual({ id: 1 });
await expect(loadUser(-1)).rejects.toThrow();
expect(0.1 + 0.2).toBeCloseTo(0.3);
```

### Setup and teardown

```js
import { beforeEach, afterEach } from "vitest";

beforeEach(() => { /* runs before every test, like a pytest fixture */ });
afterEach(() => { /* cleanup */ });
```

### Mocking

```js
import { vi } from "vitest";

const handler = vi.fn();                     // mock function
handler("a");
expect(handler).toHaveBeenCalledWith("a");

vi.fn().mockReturnValue(42);
vi.fn().mockResolvedValue({ id: 1 });        // returns a resolved promise
vi.fn().mockRejectedValue(new Error("x"));

vi.stubGlobal("fetch", vi.fn());             // replace a global
vi.unstubAllGlobals();                       // restore afterwards
```

### Testing async code with a mocked `fetch`

```js
import { describe, it, expect, vi, afterEach } from "vitest";
import { request } from "./http.js";

afterEach(() => vi.unstubAllGlobals());

it("returns parsed JSON on success", async () => {
  const response = new Response(JSON.stringify({ id: 1 }), {
    status: 200,
    headers: { "Content-Type": "application/json" },
  });
  vi.stubGlobal("fetch", vi.fn().mockResolvedValue(response));

  await expect(request("/api/items/1")).resolves.toEqual({ id: 1 });
});
```

### Testing timers

```js
import { it, expect, vi } from "vitest";
import { debounce } from "./debounce.js";

it("calls the function once after the delay", () => {
  vi.useFakeTimers();
  const fn = vi.fn();
  const debounced = debounce(fn, 300);

  debounced();
  debounced();
  vi.advanceTimersByTime(300);

  expect(fn).toHaveBeenCalledTimes(1);
  vi.useRealTimers();
});
```

### What to test

- Start with **pure functions** (formatting, filtering, calculations). They are the easiest and most valuable to test.
- Test **behavior**, not implementation details. Tests should survive refactoring.
- Cover edge cases: empty input, `null`, boundaries, error paths.
- Keep tests independent. One test should not rely on another.
- For DOM code, set the environment to `jsdom` (`npm install -D jsdom`, then `test: { environment: "jsdom" }` in `vite.config.js`). React component tests use React Testing Library, covered in the React roadmap.
- Coverage reports need an extra package (`@vitest/coverage-v8`), and then `vitest run --coverage`.

> [!tip] Python comparison
> | pytest | Vitest |
> |---|---|
> | `assert a == b` | `expect(a).toEqual(b)` |
> | `with pytest.raises(ValueError):` | `expect(() => fn()).toThrow()` |
> | `@pytest.fixture` | `beforeEach` |
> | `unittest.mock.Mock` / `monkeypatch` | `vi.fn()` / `vi.stubGlobal` |
> | `pytest.mark.parametrize` | `it.each([...])` |
> | `freezegun` | `vi.useFakeTimers()` |

---

## 14. Project: GitHub Explorer (modular, Vite, tested)

Build a multi-file app that searches a GitHub username, shows the profile, and lists repositories with filtering and sorting.

**What it covers:** ES modules, a custom error class, an API layer, a small state store with immutable updates, pure helper functions with unit tests, `Intl` formatting, `AbortController`, regex, Vite, ESLint, Prettier, and Vitest.

> [!note] API limits
> The GitHub REST API works from the browser without authentication, but is limited to 60 requests per hour per IP, and each search here uses 2 requests. The app handles the rate-limit error. Never put a personal access token in frontend code, since anyone can read it. Real secrets belong on a backend.

### Setup

```bash
npm create vite@latest github-explorer -- --template vanilla
cd github-explorer
npm install
npm install -D eslint @eslint/js globals eslint-config-prettier prettier vitest
```

Delete the sample content the template generates (the counter file, sample images, and the sample CSS), then create this structure. Use a current Node LTS version (`toSorted` requires Node 20 or later).

```text
github-explorer/
  index.html
  package.json
  eslint.config.js
  .prettierrc
  src/
    main.js
    styles.css
    api/
      http.js
      http.test.js
      github.js
    state/
      store.js
    ui/
      dom.js
      render.js
    utils/
      format.js
      format.test.js
      repos.js
      repos.test.js
```

Add these scripts to `package.json` (keep the rest of the generated file, including `"type": "module"`):

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "lint": "eslint .",
  "format": "prettier --write .",
  "test": "vitest",
  "test:run": "vitest run"
}
```

Use the `eslint.config.js` and `.prettierrc` from section 12.

### index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GitHub Explorer</title>
  </head>
  <body>
    <main>
      <h1>GitHub Explorer</h1>

      <form id="search-form">
        <label for="username">GitHub username</label>
        <input id="username" name="username" type="text" placeholder="e.g. octocat" required />
        <button type="submit">Search</button>
      </form>

      <p id="status" role="status" aria-live="polite"></p>

      <section id="profile" hidden></section>

      <section id="repos" hidden>
        <div class="controls">
          <label>Filter <input id="query" type="search" placeholder="Name or description" /></label>
          <label>Language <select id="language"></select></label>
          <label>
            Sort
            <select id="sort">
              <option value="updated">Recently updated</option>
              <option value="stars">Most stars</option>
              <option value="name">Name</option>
            </select>
          </label>
        </div>
        <ul id="repo-list"></ul>
      </section>
    </main>

    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

### src/styles.css

```css
body { font-family: system-ui, sans-serif; background: #f5f6f8; color: #222; }
main { max-width: 720px; margin: 2rem auto; padding: 1.5rem; background: #fff; border-radius: 8px; }
form, .controls { display: flex; flex-wrap: wrap; gap: 0.75rem; align-items: end; }
form label { width: 100%; font-size: 0.875rem; }
form input { flex: 1; padding: 0.5rem; }
.controls { margin: 1rem 0; }
.controls label { display: flex; flex-direction: column; font-size: 0.875rem; gap: 0.25rem; }
#status { min-height: 1.5rem; color: #555; }
#status.error { color: #b00020; }
#profile { display: flex; gap: 1rem; align-items: center; margin: 1rem 0; }
.avatar { border-radius: 50%; }
#repo-list { list-style: none; padding: 0; }
.repo { padding: 0.75rem 0; border-bottom: 1px solid #eee; }
.repo p { margin: 0.25rem 0; }
.meta { color: #666; font-size: 0.875rem; }
.empty { color: #666; padding: 1rem 0; }
```

### src/api/http.js

```js
export class ApiError extends Error {
  constructor(message, { status, data, cause } = {}) {
    super(message, { cause });
    this.name = "ApiError";
    this.status = status;
    this.data = data;
  }
}

export async function request(url, { method = "GET", body, headers = {}, signal } = {}) {
  let response;

  try {
    response = await fetch(url, {
      method,
      headers: {
        Accept: "application/json",
        ...(body !== undefined && { "Content-Type": "application/json" }),
        ...headers,
      },
      body: body !== undefined ? JSON.stringify(body) : undefined,
      signal,
    });
  } catch (error) {
    if (error.name === "AbortError") throw error;
    throw new ApiError("Network error. Check your connection and try again.", { cause: error });
  }

  const data = response.status === 204 ? null : await response.json().catch(() => null);

  if (!response.ok) {
    throw new ApiError(data?.message ?? data?.detail ?? `Request failed (${response.status})`, {
      status: response.status,
      data,
    });
  }

  return data;
}
```

### src/api/github.js

```js
import { request, ApiError } from "./http.js";

const BASE_URL = "https://api.github.com";
const HEADERS = { Accept: "application/vnd.github+json" };

async function githubRequest(path, signal) {
  try {
    return await request(`${BASE_URL}${path}`, { headers: HEADERS, signal });
  } catch (error) {
    if (error instanceof ApiError) {
      if (error.status === 404) {
        throw new ApiError("User not found.", { status: 404, cause: error });
      }

      const isRateLimit =
        [403, 429].includes(error.status) && /rate limit/i.test(error.data?.message ?? "");

      if (isRateLimit) {
        throw new ApiError("GitHub rate limit reached. Try again later.", {
          status: error.status,
          cause: error,
        });
      }
    }
    throw error;
  }
}

export function getUser(username, signal) {
  return githubRequest(`/users/${encodeURIComponent(username)}`, signal);
}

export function getRepos(username, signal) {
  const params = new URLSearchParams({ per_page: 100, sort: "updated" });
  return githubRequest(`/users/${encodeURIComponent(username)}/repos?${params}`, signal);
}

// The two requests are independent, so run them in parallel
export async function getProfile(username, signal) {
  const [user, repos] = await Promise.all([getUser(username, signal), getRepos(username, signal)]);
  return { user, repos };
}
```

### src/state/store.js

```js
export function createStore(initialState) {
  let state = initialState;
  const listeners = new Set();

  return {
    getState: () => state,

    setState(update) {
      const previous = state;
      const changes = typeof update === "function" ? update(previous) : update;
      state = { ...previous, ...changes };      // always a new object, never mutated
      listeners.forEach((listener) => listener(state, previous));
    },

    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);    // call to unsubscribe
    },
  };
}
```

This is the core idea behind `useState`, Redux, and Zustand: state lives in one place, updates create new objects, and subscribers re-render when the reference changes.

### src/utils/format.js

```js
const numberFormat = new Intl.NumberFormat("en-US", { notation: "compact" });
const relativeFormat = new Intl.RelativeTimeFormat("en", { numeric: "auto" });

export const formatNumber = (value) => numberFormat.format(value);

const UNITS = [
  ["year", 31_536_000],
  ["month", 2_592_000],
  ["day", 86_400],
  ["hour", 3_600],
  ["minute", 60],
];

// "now" is a parameter so the function stays pure and testable
export function timeAgo(isoString, now = Date.now()) {
  const seconds = Math.round((Date.parse(isoString) - now) / 1000);

  for (const [unit, size] of UNITS) {
    if (Math.abs(seconds) >= size) {
      return relativeFormat.format(Math.round(seconds / size), unit);
    }
  }

  return relativeFormat.format(seconds, "second");
}
```

### src/utils/repos.js

```js
const timestamp = (repo) => Date.parse(repo.pushed_at) || 0;     // empty repos have pushed_at: null

const sorters = {
  updated: (a, b) => timestamp(b) - timestamp(a),
  stars: (a, b) => b.stargazers_count - a.stargazers_count,
  name: (a, b) => a.name.localeCompare(b.name),
};

export function getLanguages(repos) {
  return [...new Set(repos.map((repo) => repo.language).filter(Boolean))].toSorted();
}

export function filterRepos(repos, { query = "", language = "all" } = {}) {
  const text = query.trim().toLowerCase();

  return repos.filter((repo) => {
    const matchesText =
      !text ||
      repo.name.toLowerCase().includes(text) ||
      (repo.description ?? "").toLowerCase().includes(text);

    const matchesLanguage = language === "all" || repo.language === language;

    return matchesText && matchesLanguage;
  });
}

export function sortRepos(repos, sortBy = "updated") {
  return repos.toSorted(sorters[sortBy] ?? sorters.updated);
}
```

### src/ui/dom.js

```js
// A tiny element builder: el("a", { href: "/x", class: "link" }, "Text", otherNode)
export function el(tag, props = {}, ...children) {
  const { class: className, dataset, ...rest } = props;
  const node = document.createElement(tag);

  if (className) node.className = className;
  if (dataset) Object.assign(node.dataset, dataset);
  Object.assign(node, rest);                  // sets properties such as href, src, value

  // Strings become text nodes (safe, never parsed as HTML). Skip null and false.
  node.append(...children.filter((child) => child != null && child !== false));
  return node;
}
```

This is hand-rolled JSX. React's JSX compiles to nearly the same kind of function call.

### src/ui/render.js

```js
import { el } from "./dom.js";
import { formatNumber, timeAgo } from "../utils/format.js";

export function renderStatus(state, statusEl) {
  statusEl.classList.toggle("error", state.status === "error");

  if (state.status === "loading") statusEl.textContent = "Loading...";
  else if (state.status === "error") statusEl.textContent = state.error;
  else statusEl.textContent = "";
}

export function renderProfile(user, container) {
  container.hidden = !user;

  if (!user) {
    container.replaceChildren();
    return;
  }

  container.replaceChildren(
    el("img", {
      class: "avatar",
      src: user.avatar_url,
      alt: `${user.login} avatar`,
      width: 96,
      height: 96,
    }),
    el(
      "div",
      {},
      el("h2", {}, user.name ?? user.login),
      el("p", {}, `@${user.login}`),
      user.bio && el("p", {}, user.bio),
      el(
        "p",
        {},
        `${formatNumber(user.followers)} followers, ${formatNumber(user.public_repos)} public repositories`,
      ),
      el("a", { href: user.html_url, target: "_blank", rel: "noopener noreferrer" }, "View on GitHub"),
    ),
  );
}

export function renderLanguageOptions(languages, select) {
  select.replaceChildren(
    el("option", { value: "all" }, "All languages"),
    ...languages.map((language) => el("option", { value: language }, language)),
  );
}

function createRepoItem(repo) {
  const meta = [
    repo.language,
    `${formatNumber(repo.stargazers_count)} stars`,
    repo.pushed_at && `Updated ${timeAgo(repo.pushed_at)}`,
  ]
    .filter(Boolean)
    .join(" | ");

  return el(
    "li",
    { class: "repo" },
    el("a", { href: repo.html_url, target: "_blank", rel: "noopener noreferrer" }, repo.name),
    repo.description && el("p", {}, repo.description),
    el("p", { class: "meta" }, meta),
  );
}

export function renderRepoList(repos, list) {
  if (repos.length === 0) {
    list.replaceChildren(el("li", { class: "empty" }, "No repositories match your filters."));
    return;
  }

  list.replaceChildren(...repos.map(createRepoItem));
}
```

### src/main.js

```js
import "./styles.css";
import { getProfile } from "./api/github.js";
import { createStore } from "./state/store.js";
import { filterRepos, sortRepos, getLanguages } from "./utils/repos.js";
import {
  renderStatus,
  renderProfile,
  renderLanguageOptions,
  renderRepoList,
} from "./ui/render.js";

const elements = {
  form: document.querySelector("#search-form"),
  username: document.querySelector("#username"),
  status: document.querySelector("#status"),
  profile: document.querySelector("#profile"),
  reposSection: document.querySelector("#repos"),
  query: document.querySelector("#query"),
  language: document.querySelector("#language"),
  sort: document.querySelector("#sort"),
  repoList: document.querySelector("#repo-list"),
};

const store = createStore({
  status: "idle",          // "idle" | "loading" | "success" | "error"
  error: null,
  user: null,
  repos: [],
  query: "",
  language: "all",
  sortBy: "updated",
});

// Derived data: computed from state, never stored
function selectVisibleRepos(state) {
  const filtered = filterRepos(state.repos, { query: state.query, language: state.language });
  return sortRepos(filtered, state.sortBy);
}

function render(state, previous) {
  renderStatus(state, elements.status);

  // Reference comparison tells us whether this part of the state changed
  if (state.user !== previous.user) {
    renderProfile(state.user, elements.profile);
  }

  elements.reposSection.hidden = state.status !== "success";

  if (state.repos !== previous.repos) {
    renderLanguageOptions(getLanguages(state.repos), elements.language);
  }

  // Keep the controls in sync with state
  if (elements.query.value !== state.query) elements.query.value = state.query;
  elements.language.value = state.language;
  elements.sort.value = state.sortBy;

  renderRepoList(selectVisibleRepos(state), elements.repoList);
}

store.subscribe(render);
render(store.getState(), {});

// Data loading
let controller = null;

async function search(username) {
  controller?.abort();                                  // cancel the previous request
  controller = new AbortController();

  store.setState({
    status: "loading",
    error: null,
    user: null,
    repos: [],
    query: "",
    language: "all",
  });

  try {
    const { user, repos } = await getProfile(username, controller.signal);
    store.setState({ status: "success", user, repos });
  } catch (error) {
    if (error.name === "AbortError") return;            // replaced by a newer search
    store.setState({ status: "error", error: error.message });
  }
}

// Events
elements.form.addEventListener("submit", (event) => {
  event.preventDefault();
  const username = elements.username.value.trim();
  if (username) search(username);
});

elements.query.addEventListener("input", (event) => store.setState({ query: event.target.value }));
elements.language.addEventListener("change", (event) => store.setState({ language: event.target.value }));
elements.sort.addEventListener("change", (event) => store.setState({ sortBy: event.target.value }));
```

### Tests

```js
// src/utils/format.test.js
import { describe, it, expect } from "vitest";
import { formatNumber, timeAgo } from "./format.js";

describe("formatNumber", () => {
  it("leaves small numbers unchanged", () => {
    expect(formatNumber(999)).toBe("999");
  });

  it("abbreviates thousands", () => {
    expect(formatNumber(1200)).toBe("1.2K");
  });
});

describe("timeAgo", () => {
  const now = Date.parse("2024-01-03T00:00:00Z");

  it("describes days in the past", () => {
    expect(timeAgo("2024-01-01T00:00:00Z", now)).toBe("2 days ago");
  });

  it("uses natural wording for yesterday", () => {
    expect(timeAgo("2024-01-02T00:00:00Z", now)).toBe("yesterday");
  });
});
```

```js
// src/utils/repos.test.js
import { describe, it, expect } from "vitest";
import { getLanguages, filterRepos, sortRepos } from "./repos.js";

const repos = [
  { id: 1, name: "alpha", description: "A web app", language: "JavaScript", stargazers_count: 5, pushed_at: "2024-03-01T00:00:00Z" },
  { id: 2, name: "beta", description: null, language: "Python", stargazers_count: 50, pushed_at: "2024-01-01T00:00:00Z" },
  { id: 3, name: "gamma", description: "Python tools", language: "Python", stargazers_count: 10, pushed_at: "2024-02-01T00:00:00Z" },
];

describe("getLanguages", () => {
  it("returns unique, sorted languages", () => {
    expect(getLanguages(repos)).toEqual(["JavaScript", "Python"]);
  });
});

describe("filterRepos", () => {
  it("filters by language", () => {
    const result = filterRepos(repos, { language: "Python" });
    expect(result.map((r) => r.id)).toEqual([2, 3]);
  });

  it("searches name and description, ignoring case", () => {
    const result = filterRepos(repos, { query: "PYTHON" });
    expect(result.map((r) => r.id)).toEqual([3]);
  });

  it("handles repositories without a description", () => {
    expect(() => filterRepos(repos, { query: "zzz" })).not.toThrow();
  });
});

describe("sortRepos", () => {
  it("sorts by stars descending", () => {
    expect(sortRepos(repos, "stars").map((r) => r.id)).toEqual([2, 3, 1]);
  });

  it("does not mutate the original array", () => {
    sortRepos(repos, "name");
    expect(repos.map((r) => r.id)).toEqual([1, 2, 3]);
  });
});
```

```js
// src/api/http.test.js
import { describe, it, expect, vi, afterEach } from "vitest";
import { request, ApiError } from "./http.js";

function jsonResponse(body, status = 200) {
  return new Response(JSON.stringify(body), {
    status,
    headers: { "Content-Type": "application/json" },
  });
}

afterEach(() => vi.unstubAllGlobals());

describe("request", () => {
  it("returns parsed JSON on success", async () => {
    vi.stubGlobal("fetch", vi.fn().mockResolvedValue(jsonResponse({ id: 1 })));
    await expect(request("/api/items/1")).resolves.toEqual({ id: 1 });
  });

  it("throws an ApiError with status and data on HTTP errors", async () => {
    vi.stubGlobal("fetch", vi.fn().mockResolvedValue(jsonResponse({ message: "Not Found" }, 404)));

    const error = await request("/api/missing").catch((e) => e);

    expect(error).toBeInstanceOf(ApiError);
    expect(error.status).toBe(404);
    expect(error.message).toBe("Not Found");
  });

  it("wraps network failures in a friendly error", async () => {
    vi.stubGlobal("fetch", vi.fn().mockRejectedValue(new TypeError("Failed to fetch")));
    await expect(request("/api/items")).rejects.toThrow(/network error/i);
  });
});
```

### Run it

```bash
npm run dev          # develop at http://localhost:5173
npm run test:run     # run tests once
npm run lint         # find problems
npm run format       # format all files
npm run build        # production build into dist/
npm run preview      # test the production build
```

### How it works

- **Layers:** `api/` talks to the network, `state/` holds data, `utils/` contains pure logic (the easy-to-test part), and `ui/` draws the page. Each file has one job and a clear import graph.
- **State flows one way:** events call `store.setState`, the store builds a new state object, and `render` redraws from it. This is the same loop as the Stage 4 todo app, now packaged as a reusable store.
- **Reference comparison** (`state.user !== previous.user`) skips unnecessary redraws. React uses the same technique, which is why immutable updates matter.
- **Derived data** (`selectVisibleRepos`) is calculated from state each time instead of being stored, which prevents state from getting out of sync.
- **Errors:** `ApiError` carries the status and server data. `github.js` translates technical errors into user-facing messages, and `main.js` shows `error.message`.
- **Regex** appears once, in rate-limit detection, as a realistic use: matching part of a message.

### Extensions

- Add favorites stored in `localStorage` with toggling through event delegation.
- Load more than 100 repositories by following GitHub's `Link` header or the `page` parameter, using an async generator.
- Add debounced search-as-you-type and an autocomplete using the search API.
- Save the last searched username and restore it on load, and reflect the username in the URL with the History API.
- Add a mini router with `pushState` for `/user/octocat`.
- Add tests for `createStore` (subscribers called, previous state passed, unsubscribe works).
- Replace the hand-written store with Zustand and compare.
- Deploy the `dist/` folder to Netlify, Vercel, or GitHub Pages.

---

## 15. Practice

- Split a single-file script into three modules with named exports, and import them from an `index.js` barrel
- Create a module with a mutable counter and import it from two files to confirm modules are singletons
- Use a dynamic `import()` to load a module only when a button is clicked, and watch the Network tab
- Write a `User` class with a private field, a getter, a setter, and a static factory method, then extend it with `Admin`
- Write a custom `ValidationError` class and handle it with `instanceof`
- Build an object chain with `Object.create`, then log `Object.getPrototypeOf` at each step until `null`
- Write a generator that yields Fibonacci numbers, and a `take(iterable, n)` helper
- Make a class iterable with `[Symbol.iterator]`
- Write an async generator that walks every page of a paginated API (use `https://pokeapi.co/api/v2/pokemon` which returns `next`)
- Rewrite five mutating array and object operations as immutable versions, then update a deeply nested object without mutation
- Demonstrate the React-style bug: mutate an object, keep the same reference, and show that a reference-equality check misses the change
- Write regexes to extract hashtags from text, validate a simple date format with named groups, and convert `snake_case` to `camelCase`
- Demonstrate the `g` flag and `lastIndex` bug with `test()`
- Reproduce the `new Date("2024-01-15")` timezone surprise by changing your system timezone or using `toLocaleDateString` with different `timeZone` options
- Format a price, a compact number, and a relative time with `Intl`
- Build `pipe`, `compose`, and `curry` helpers and use them in a small data-cleaning pipeline
- Write an `ApiError` class and a function that converts DRF-style validation errors into per-field messages
- Use `IntersectionObserver` to implement infinite scrolling over a fake list
- Create a Vite project, add ESLint and Prettier, introduce a deliberate bug (an unused variable, `==`) and see the linter catch it
- Write Vitest tests for five of your earlier utility functions, including one error path and one test with fake timers
- Complete the GitHub Explorer project and at least two extensions

---

## 16. Key takeaways

- ES modules give each file its own scope. Use named exports by default, keep import paths explicit, and use dynamic `import()` for code splitting.
- Classes are syntax over prototypes. Use them for custom errors and where they genuinely fit, and prefer composition to inheritance. React components are functions, with class components limited to error boundaries and legacy code.
- Property lookups walk the prototype chain. Never modify built-in prototypes.
- Iterables power `for...of`, spread, and destructuring. Generators produce values lazily, and async generators suit paginated APIs.
- Treat state as immutable: use spread, `map`, `filter`, `toSorted`, and `with`. React detects changes by reference, so mutation causes missed updates.
- Regular expressions are useful but easy to overuse. Keep them simple, mind the `g` flag state, and escape user input.
- `Date` has traps: zero-based months, mutability, and inconsistent parsing. Exchange ISO 8601 UTC strings with Django, format with `Intl`, and use date-fns for arithmetic.
- Handle errors at boundaries with custom error classes, `cause`, and `instanceof`. Never swallow errors silently.
- `URL`, `IntersectionObserver`, and the History API are the browser features behind routers and infinite scrolling.
- Vite runs and builds the project, ESLint finds problems, Prettier formats, and Vitest tests. `VITE_` environment variables are public.
- Start testing with pure functions, and mock `fetch` and timers for the rest.

---

## Resources

- [javascript.info: Modules](https://javascript.info/modules)
- [javascript.info: Classes](https://javascript.info/classes)
- [javascript.info: Prototypes, inheritance](https://javascript.info/prototypes)
- [javascript.info: Iterables and Generators](https://javascript.info/iterable)
- [javascript.info: Regular expressions](https://javascript.info/regular-expressions)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [MDN: Regular expressions guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
- [MDN: Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
- [Vite documentation](https://vite.dev)
- [Vitest documentation](https://vitest.dev)
- [ESLint documentation](https://eslint.org)
- [Prettier documentation](https://prettier.io)
- [date-fns](https://date-fns.org)
- [regex101](https://regex101.com)
- [Eloquent JavaScript: The Secret Life of Objects (Chapter 6), Bugs and Errors (Chapter 8), Regular Expressions (Chapter 9), Modules (Chapter 10)](https://eloquentjavascript.net)
