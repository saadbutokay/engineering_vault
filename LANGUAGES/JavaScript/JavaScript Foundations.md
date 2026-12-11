> [!abstract] Goal of this stage
> Understand what JavaScript is, where it runs, what it can be used for, and set up a working development environment. By the end, you should be able to run `console.log("hello")` in both the browser and Node.js.

---
## 1. What is JavaScript?

- The language of the browser. It is the only language browsers run natively.
- Also runs on servers and local machines via Node.js.
- Dynamically typed and multi-paradigm (procedural, object-oriented, functional).
- Unrelated to Java. The name was a marketing decision in the 1990s.

> [!tip] Python comparison
> Like Python, JS is dynamic, interpreted, and has first-class functions. Unlike Python, it uses curly braces for blocks, commonly uses semicolons, and has several quirks around type coercion and `this`.

### Brief history

| Year  | Event                                                                      |
|-------|----------------------------------------------------------------------------|
| 1995  | Created by Brendan Eich at Netscape in about 10 days                       |
| 1997  | ECMAScript standard established (ECMA-262)                                 |
| 2009  | Node.js released, bringing JavaScript to the server                        |
| 2015  | ES6 / ES2015: `let`/`const`, arrow functions, classes, modules, promises   |
| 2016+ | Yearly ECMAScript releases (ES2016, ES2017, and so on)                     |

- **ECMAScript** is the specification. **JavaScript** is the language that implements it.
- **ES6 (2015)** is the modern baseline. Tutorials written before it are largely outdated.

---
## 2. How JavaScript runs

- **JS engine:** the program that executes JavaScript code.
  - V8: Chrome, Edge, Node.js
  - SpiderMonkey: Firefox
  - JavaScriptCore: Safari
- **Single-threaded:** one call stack, executing one task at a time.
- **Event-driven and non-blocking:** asynchronous work (timers, network requests) is handled through the event loop, so the main thread is not blocked.

> [!note] Covered in detail later
> The event loop, call stack, and microtask queue are covered in the Asynchronous JavaScript stage. For now, remember: JavaScript is single-threaded but handles async tasks through the event loop.

---

## 3. Browser vs Node.js

| Feature                           | Browser              | Node.js                                |
|-----------------------------------|----------------------|----------------------------------------|
| Global object                     | `window`             | `globalThis` / `global`                |
| DOM access (`document`)           | Available            | Not available                          |
| File system (`fs`)                | Not available        | Available                              |
| `process`, `require`, `__dirname` | Not available        | Available                              |
| `fetch`                           | Available            | Available (Node 18+)                   |
| Typical use                       | UI and interactivity | Servers, tooling, scripts, build tools |
| Security model                    | Sandboxed            | Full system access                     |

```js
// Browser only
document.querySelector("h1");
window.alert("Hi");

// Node only
const fs = require("fs");
console.log(process.version);
```

---
## 4. What can you do with JavaScript?

| Area                  | Tools                                          |
|-----------------------|------------------------------------------------|
| Frontend web          | React, Vue, Svelte, Angular                    |
| Backend               | Node.js, Express, NestJS                       |
| Fullstack             | Next.js, Remix, Nuxt                           |
| Mobile                | React Native, Expo                             |
| Desktop               | Electron, Tauri                                |
| Tooling and scripting | Build tools, CLIs, automation                  |
| Other                 | Games (Phaser, Three.js), serverless functions |

> [!success] Chosen path
> Django (backend) + React (frontend) + TypeScript, leading to fullstack engineering.

---

## 5. Development environment setup

### Setup overview

- Install VS Code
- Install VS Code extensions: ESLint, Prettier, and optionally ES7+ React/Redux Snippets
- Install Node.js (LTS)
- Optionally install a version manager (`nvm`, `fnm`, or `Volta`)
- Verify the installation with `node -v` and `npm -v`
- Learn npm basics
- Learn browser DevTools
- Run JavaScript in all three ways (see below)
- Set up Git and GitHub

### Node.js

- Install the LTS (Long Term Support) version.
- Version managers work like `pyenv`:
  - macOS/Linux: `nvm` or `fnm`
  - Windows: `nvm-windows`, `fnm`, or `Volta`

```bash
node -v
npm -v
```

### npm (Node Package Manager)

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `pip` | `npm` |
> | `requirements.txt` / `pyproject.toml` | `package.json` |
> | `venv` (per-project packages) | `node_modules/` (per-project by default) |
> | `pip freeze` / `poetry.lock` | `package-lock.json` |
> | `pipx run` | `npx` |

```bash
npm init -y                 # create package.json
npm install lodash          # add a dependency
npm install -D prettier     # add a dev dependency
npm install                 # install everything listed in package.json
npm run dev                 # run a script defined in package.json
npx some-tool               # run a package without installing it globally
```

> [!warning] Do not commit `node_modules/`
> Add it to `.gitignore`, as you would with `venv/`.

### Browser DevTools

Open with `F12` or `Ctrl/Cmd + Shift + I`.

| Tab      | Purpose                                                |
|----------|--------------------------------------------------------|
| Console  | Run JavaScript, view logs and errors                   |
| Elements | Inspect and edit HTML and CSS live                     |
| Network  | View API requests, responses, status codes, and timing |
| Sources  | Set breakpoints and step through code (debugger)       |

### Three ways to run JavaScript

**1. Browser console**
```js
console.log("Hello from the browser");
```

**2. Script tag**
```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Hello</h1>
    <script src="app.js"></script>
  </body>
</html>
```

**3. Node.js**
```bash
node app.js
```

Running `node` with no arguments opens a REPL, similar to running `python`.

### Git and GitHub

- Core commands: `git init`, `add`, `commit`, `push`
- Branching and merging
- Creating a GitHub repository and pushing to it
- Writing a `.gitignore` (include `node_modules/` and `.env`)

---

## 6. Practice

- Run `console.log("hello")` in the browser console
- Create `hello.js` and run it with `node hello.js`
- Create an `index.html` that links to `app.js` and open it in the browser
- Run `npm init -y` and inspect the generated `package.json`
- Install a package (for example `npm i dayjs`) and use it in Node
- Open DevTools, go to the Network tab, and observe requests on any website
- Push the practice folder to GitHub

---

## 7. Key takeaways

- JavaScript is the language, ECMAScript is the specification, V8 is an engine, and Node.js is a runtime.
- JavaScript runs in browsers (with the DOM) and in Node.js (with file system access). The environments differ.
- Single-threaded execution plus the event loop enables non-blocking async behavior.
- `npm` is comparable to `pip`, and `package.json` to `requirements.txt` plus `pyproject.toml`.
- DevTools is the primary debugging tool, so become comfortable with it early.

---
## Resources

- [javascript.info](https://javascript.info)
- [MDN Web Docs](https://developer.mozilla.org)
- [Eloquent JavaScript](https://eloquentjavascript.net)
- [Node.js Documentation](https://nodejs.org/docs)

---