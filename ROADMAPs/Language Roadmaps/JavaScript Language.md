[JavaScript](https://en.wikipedia.org/wiki/JavaScript) **(JS) is a high-level, dynamic programming language** and one of the three core technologies of the World Wide Web, alongside HTML and CSS. Originally created by Brendan Eich in 1995 to make static web pages interactive, it has evolved into a full-fledged, general-purpose language that runs in web browsers, on servers, and across mobile and desktop platforms.

---
## Stage 0: Foundations

1. [[JavaScript Foundations]]

---
## Stage 1: Language Basics

- Variables: `const`, `let` (and why to avoid `var`)
- Data types: string, number, boolean, `null`, `undefined`, symbol, bigint
- Type coercion and `typeof`
- Operators: `===` vs `==`, `&&`, `||`, `??`, `?.` (optional chaining)
- Truthy/falsy values (`[]` and `{}` are truthy, unlike in Python)
- Template literals (like f-strings)
- Conditionals: `if/else`, ternary, `switch`
- Loops: `for`, `while`, `for...of`, `for...in`
- Basic error handling: `try/catch/finally`, `throw`

**Practice:** FizzBuzz, a temperature converter, string manipulation exercises

---
## Stage 2: Data Structures

- **Arrays:** `push`, `pop`, `slice`, `splice`, `includes`, `indexOf`, and spreading
- **Array methods (critical for React):** `map`, `filter`, `reduce`, `find`, `some`, `every`, `sort`, `flat`
- **Objects:** creation, access, adding and deleting properties, nested objects
- `Object.keys/values/entries`
- **Destructuring** (arrays and objects)
- **Spread and rest** (`...`)
- **JSON:** `JSON.parse`, `JSON.stringify`
- **Map and Set** (closer to Python dicts and sets)
- Shallow vs deep copy, and reference vs value (a big source of bugs)

**Practice:** transform an array of user objects (filter, group, sort, total)

---
## Stage 3: Functions

- Function declarations vs expressions vs **arrow functions**
- Parameters: default, rest
- Return values
- **Scope:** global, function, block
- **Hoisting**
- **Closures** (very important)
- **Higher-order functions** and callbacks
- **First-class functions**: passing functions around, like Python
- Pure functions and side effects
- **`this` keyword:** how it behaves in regular vs arrow functions
- `call`, `apply`, `bind` (know they exist)
- IIFE (just recognize it)

**Practice:** build a counter with closures, write your own `map` and `filter`

---
## Stage 4: The DOM and Browser (1 week)
Keep this practical, since React abstracts most of it.

- What the DOM is (a tree of nodes)
- Selecting: `querySelector`, `querySelectorAll`, `getElementById`
- Modifying: `textContent`, `classList`, `style`, `setAttribute`
- Creating and removing elements
- **Events:** `addEventListener`, event object, bubbling and capturing, **event delegation**
- Forms and input handling, `preventDefault`
- `localStorage` and `sessionStorage`
- Timers: `setTimeout`, `setInterval`

**Project:** todo app in vanilla JS with localStorage persistence

---
## Stage 5: Asynchronous JavaScript

This is the most important stage.

- Synchronous vs asynchronous code
- The **event loop**, call stack, task queue, and microtask queue
- **Callbacks** and callback hell
- **Promises:** `.then`, `.catch`, `.finally`, `Promise.all`, `Promise.allSettled`, `Promise.race`
- **`async/await`** and error handling with `try/catch`
- **Fetch API:** GET and POST requests, headers, JSON bodies, handling response status
- HTTP refresher: methods, status codes, headers, CORS
- `AbortController` (cancelling requests)

**Project:** a weather or movie search app using a public API, with loading and error states

---
## Stage 6: Modern and Advanced JS (1-2 weeks)

- **ES Modules:** `import`/`export`, default vs named exports
- **Classes:** constructors, methods, `extends`, `super`, getters/setters, private fields (`#`)
- **Prototypes** and prototypal inheritance (understand how it works under the hood)
- **Iterators and generators** (conceptual awareness)
- **Immutability patterns** (crucial for React state)
- **Optional chaining, nullish coalescing, logical assignment**
- **Regular expressions** (basics)
- **Date handling** (`Date`, and libraries like `date-fns`)
- **Error handling patterns** in async code
- **Functional programming concepts:** composition, currying
- Web APIs: `URL`, `FormData`, `IntersectionObserver`, `History API`
- **Tooling:** npm scripts, **Vite**, ESLint, Prettier
- **Testing basics:** Vitest or Jest

**Project:** a multi-file modular app bundled with Vite that fetches from an API

---
## Stage 7: TypeScript Essentials

- Basic types, type inference, interfaces vs type aliases
- Union and literal types, optional properties
- Typing functions, arrays, and objects
- Generics (basic)
- Typing API responses
- `tsconfig.json` basics

---