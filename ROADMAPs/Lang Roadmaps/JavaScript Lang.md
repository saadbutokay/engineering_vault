**JavaScript** is a high-level programming language and a core technology of the web, working alongside HTML and CSS to make websites dynamic and interactive. Created by Brendan Eich in 1995, it conforms to the ECMAScript standard.

---
## Stage overview

| Stage | Focus                              | Rough time   |
| ----- | ---------------------------------- | ------------ |
| 1     | Introduction to JavaScript         | 1 week       |
| 2     | How JavaScript runs                | 1 week       |
| 3     | Browser basics                     | 2 weeks      |
| 4     | Fundamental and core JavaScript    | 3 to 4 weeks |
| 5     | Functions                          | 2 to 3 weeks |
| 6     | Modern JavaScript                  | 3 weeks      |
| 7     | Error handling, debugging, logging | 1 to 2 weeks |
| 8     | Next steps and projects            | ongoing      |

---
## 1. Introduction to JavaScript

- What JavaScript is, and how it relates to ECMAScript
- A short history: browser scripting, then Node.js, then the modern ecosystem
- Where it runs: browsers, servers, mobile, desktop, embedded
- How it differs from Java, and why the name is misleading
- Setup: a code editor (VS Code), Node.js, and the browser DevTools console
- Running code three ways: the DevTools console, a script tag, and `node file.js`

> [!tip]  
> Keep the DevTools console open while you study. Trying small experiments there builds intuition quickly.

---
## 2. How JavaScript runs

- Engines: V8, SpiderMonkey, JavaScriptCore
- Parsing, bytecode, and just-in-time compilation at a conceptual level
- Single-threaded execution and the call stack
- The heap and memory management, including garbage collection
- Execution context, the scope chain, and hoisting
- The event loop, the task queue (macrotasks), and the microtask queue
- Web APIs and Node APIs as the source of asynchronous behavior

> [!note]  
> Microtasks, such as promise callbacks, always run before the next macrotask, such as a timer, even when the timer delay is 0.

---
## 3. Browser basics

- How HTML, CSS, and JavaScript fit together
- Loading scripts: `defer`, `async`, and `type="module"`
- The DOM: selecting, creating, modifying, and removing elements
- Events: listeners, bubbling, capturing, and event delegation
- The BOM: `window`, `location`, `history`, `navigator`
- Storage: `localStorage`, `sessionStorage`, cookies, and a first look at IndexedDB
- DevTools: Elements, Console, Network, Sources, and Performance panels
- Security basics: same-origin policy, CORS, and XSS

---
## 4. Fundamental and core JavaScript

- Variables: `let`, `const`, and why to avoid `var`
- Primitive types and objects
- Operators, strict equality (`===`), and type coercion
- Truthy and falsy values
- Conditionals: `if`, `switch`, and the ternary operator
- Loops: `for`, `while`, `for...of`, `for...in`
- Strings, numbers, and the `Math` and `Date` objects
- Arrays and their methods: `map`, `filter`, `reduce`, `find`, `some`, `every`
- Objects: properties, methods, `Object.keys`, `Object.entries`
- JSON: `JSON.parse` and `JSON.stringify`
- Prototypes and the prototype chain

> [!warning]  
> `typeof null` returns `"object"`. This is a long-standing quirk of the language. Check for null explicitly.

---
## 5. Functions

- Declarations, expressions, and arrow functions
- Parameters, default values, and rest parameters
- Return values and implicit `undefined`
- Scope: global, function, and block
- Closures
- How `this` is determined, and `call`, `apply`, `bind`
- Higher-order functions and callbacks
- Pure functions and avoiding side effects
- Recursion
- Currying, composition, and memoization

---
## 6. Modern JavaScript

- `let` and `const`, template literals
- Destructuring for arrays and objects
- Spread and rest syntax
- Optional chaining (`?.`) and nullish coalescing (`??`)
- ES modules: `import` and `export`, dynamic `import()`
- Classes, getters, setters, static members, private fields
- `Map`, `Set`, `WeakMap`, `WeakSet`
- Iterators, generators, and `for...of` protocols
- Newer array and object helpers: `flatMap`, `Object.fromEntries`, `structuredClone`, `at`

> [!note]  
> Use ES modules by default. In Node.js, set `"type": "module"` in `package.json` or use the `.mjs` extension.

---
## 7. Error handling, debugging, and logging

- `try`, `catch`, `finally`, and `throw`
- The `Error` object, custom error classes, and the `cause` option
- Handling rejected promises, and the `unhandledrejection` event
- Debugging with breakpoints, the `debugger` statement, and the Network panel
- Log levels, structured logging, and avoiding sensitive data in logs
- Input validation at system boundaries

> [!tip]  
> Never trust data that crosses a boundary, such as network responses, user input, or file contents. Validate it before using it. Libraries like Zod or Valibot can replace the hand-written type guard.

---
## 8. Next steps and projects
Pick a direction after the core stages. You can combine several.

|Path|Learn|Example project|
|---|---|---|
|Frontend|TypeScript, React or Vue or Svelte, accessibility, state management|Task manager with filters and persistence|
|Backend|Node.js, Express or Fastify, databases, authentication|REST API with user accounts|
|Full stack|Next.js or Nuxt, APIs, deployment|Blog with admin dashboard|
|Tooling|CLI development, file system, streams|Markdown to HTML converter|

Suggested projects, ordered by difficulty:
- Number guessing game with the DOM
- To-do list that saves to `localStorage`
- Weather app using a public API with loading and error states
- Debounced search box with cancellable requests
- Small REST API in Node.js with tests and structured logging
- Full application deployed publicly, with CI running lint and tests

> [!note]  
> Learn TypeScript once you are comfortable with core JavaScript. It formalizes the JSDoc type hints used above and is standard in most professional codebases.

---