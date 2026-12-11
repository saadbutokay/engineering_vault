> [!abstract] Goal of this stage
> Understand how functions are declared and called, how scope and hoisting work, and how closures, callbacks, and `this` behave. Functions are the core of JavaScript: React components are functions, hooks are functions, and event handlers are functions. Estimated time: 1 week.

---

## 1. Three ways to define a function

### Function declaration
```js
function add(a, b) {
  return a + b;
}
```

### Function expression
```js
const add = function (a, b) {
  return a + b;
};
```

### Arrow function
```js
const add = (a, b) => {
  return a + b;
};

// Implicit return: no braces, no return keyword
const add = (a, b) => a + b;

// One parameter: parentheses optional
const double = (n) => n * 2;

// No parameters: parentheses required
const now = () => Date.now();

// Returning an object literal: wrap it in parentheses
const makeUser = (name) => ({ name, active: true });
```

> [!warning] Object literals and arrow functions
> `() => { name: "Ada" }` is parsed as a function body with a label, not an object. Wrap the object in parentheses to return it.

### Comparison

| | Declaration | Expression | Arrow |
|---|---|---|---|
| Hoisted (usable before definition) | Yes | No | No |
| Own `this` | Yes | Yes | No (uses surrounding `this`) |
| Own `arguments` object | Yes | Yes | No |
| Can be used with `new` | Yes | Yes | No |
| Typical use | Top-level named functions | Callbacks, assigned functions | Callbacks, short functions, React code |

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `def add(a, b):` | `function add(a, b) { }` |
> | `lambda a, b: a + b` | `(a, b) => a + b` |
>
> Python lambdas are limited to a single expression. JavaScript arrow functions can have a full body with multiple statements.

### Which one to use

- Arrow functions for callbacks and inline functions.
- Either arrow functions assigned to `const` or function declarations for named, top-level functions. Pick one style and stay consistent. React codebases commonly use both.

---

## 2. Parameters and arguments

### Calling with the wrong number of arguments

JavaScript does not check argument counts.

```js
function greet(name, greeting) {
  return `${greeting}, ${name}`;
}

greet("Ada");                  // "undefined, Ada" (missing argument is undefined)
greet("Ada", "Hi", "extra");   // extra arguments are ignored
```

### Default parameters

```js
function greet(name, greeting = "Hello") {
  return `${greeting}, ${name}`;
}

greet("Ada");          // "Hello, Ada"
greet("Ada", "Hi");    // "Hi, Ada"
```

Defaults apply only when the argument is `undefined` (not `null`, `0`, or `""`).

> [!tip] Python comparison
> Python evaluates default values once at definition time, which causes the mutable default argument bug (`def f(x=[])`). JavaScript evaluates defaults on every call, so `function f(x = [])` is safe.

### Rest parameters

```js
function sum(...numbers) {      // numbers is a real array
  return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3, 4);                // 10
```

The rest parameter must be last.

### Named parameters through destructuring

JavaScript has no keyword arguments. The standard replacement is passing a single object and destructuring it.

```js
function createUser({ name, age = 18, role = "user" } = {}) {
  return { name, age, role };
}

createUser({ name: "Ada", role: "admin" });
createUser();    // the "= {}" default prevents an error when called with no argument
```

This is exactly how React components receive props.

### The `arguments` object

Regular functions have an array-like `arguments` object. Know it exists, but use rest parameters instead. Arrow functions do not have it.

### Spreading an array into arguments

```js
const nums = [3, 9, 4];
Math.max(...nums);    // 9
```

---

## 3. Return values

```js
function noReturn() {
  const x = 1;
}
noReturn();    // undefined (like Python's None)
```

- A function without a `return` statement returns `undefined`.
- A function can return only one value. To return several, return an array or object and destructure it.

```js
function minMax(arr) {
  return { min: Math.min(...arr), max: Math.max(...arr) };
}

const { min, max } = minMax([3, 1, 2]);

// Array return, used by React hooks
const [count, setCount] = useState(0);
```

> [!warning] Do not put a line break after `return`
> ```js
> function bad() {
>   return
>   {
>     name: "Ada"
>   };
> }
> bad();    // undefined (automatic semicolon insertion ends the statement after return)
> ```
> Start the returned value on the same line as `return`, or wrap multi-line values in parentheses.

---

## 4. Scope

Scope determines where a variable can be accessed.

| Scope | Created by | Variables |
|---|---|---|
| Global | Top level of a script | `var`, `let`, `const`, functions |
| Function | Any function body | `var`, `let`, `const` |
| Block | Any `{ }` such as `if`, `for`, or a bare block | `let`, `const` only |
| Module | Each ES module file | Top-level variables are private to the file |

```js
const globalValue = "global";

function outer() {
  const outerValue = "outer";

  if (true) {
    const blockValue = "block";
    var leaky = "var ignores block scope";
  }

  console.log(blockValue);   // ReferenceError
  console.log(leaky);        // works, because var is function scoped
}
```

### Lexical scope and the scope chain

A function can access variables from the place where it was written (its surrounding scopes), not where it is called from. When a variable is not found locally, JavaScript looks in the enclosing scope, then the next one, up to the global scope.

```js
const x = "global";

function outer() {
  const x = "outer";

  function inner() {
    console.log(x);    // "outer", found in the nearest enclosing scope
  }
  inner();
}
```

### Shadowing

An inner variable with the same name hides the outer one inside its scope.

```js
const name = "outer";
function show() {
  const name = "inner";    // shadows the outer variable
  console.log(name);       // "inner"
}
```

### Accidental globals

Assigning to an undeclared variable in non-strict code creates a global.

```js
function bad() {
  total = 5;    // no declaration: becomes a global in sloppy mode
}
```

ES modules and classes run in strict mode, which throws a `ReferenceError` instead. Always declare variables.

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | Function scope only (no block scope) | Block scope for `let` and `const` |
> | LEGB lookup (Local, Enclosing, Global, Built-in) | Scope chain (local, enclosing, global) |
> | `nonlocal` / `global` keywords to reassign outer variables | Inner functions can reassign outer `let` variables directly, no keyword needed |

---

## 5. Hoisting

Declarations are processed before code runs, which affects when names can be used.

```js
// Function declarations are fully hoisted
sayHi();                       // works
function sayHi() { console.log("hi"); }

// var is hoisted, but its value is undefined until assignment
console.log(a);                // undefined
var a = 1;

// let and const are hoisted but cannot be accessed before the declaration
console.log(b);                // ReferenceError (temporal dead zone)
let b = 1;

// Function expressions and arrow functions follow the variable rules
sayBye();                      // ReferenceError (const) or TypeError (var)
const sayBye = () => console.log("bye");
```

- The period between the start of the scope and the `let` or `const` declaration is called the **temporal dead zone (TDZ)**.
- Practical rule: declare variables before you use them, and define function expressions before calling them.
- Function declarations can be called above their definition, which some developers use to put the main logic first and helpers below.

---

## 6. Closures

A **closure** is a function that remembers the variables from the scope where it was created, even after that outer scope has finished running.

```js
function createCounter() {
  let count = 0;                 // private variable

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();
counter();    // 1
counter();    // 2

const another = createCounter();
another();    // 1 (separate closure with its own count)
```

`count` cannot be accessed from outside, only through the returned function. This gives you private state.

### Function factories

```js
function multiplier(factor) {
  return (n) => n * factor;
}

const double = multiplier(2);
const triple = multiplier(3);

double(5);    // 10
triple(5);    // 15
```

### Encapsulation with an object

```js
function createAccount(initial) {
  let balance = initial;

  return {
    deposit(amount) { balance += amount; },
    getBalance() { return balance; },
  };
}

const account = createAccount(100);
account.deposit(50);
account.getBalance();    // 150
account.balance;         // undefined (not accessible)
```

### The classic loop problem

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 3, 3, 3 (var is function scoped, so all callbacks share one i)

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 0, 1, 2 (let creates a new binding for each iteration)
```

> [!tip] Python comparison
> Python has the same closure concept and a similar late-binding issue in loops (`[lambda: i for i in range(3)]` all return 2). In JavaScript, `let` in a `for` loop solves it automatically.

> [!note] React relevance
> Every React component function creates closures over its props and state. A common bug called a "stale closure" happens when a callback captures an old value. You will meet it with `useEffect` and `setInterval`, so make sure closures make sense now.

---

## 7. First-class and higher-order functions

Functions are values. They can be stored in variables, put in arrays and objects, passed as arguments, and returned from other functions.

```js
const operations = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
};

operations.add(2, 3);    // 5
operations["subtract"](5, 2);    // 3
```

A **higher-order function** takes a function as an argument, returns a function, or both.

```js
function applyTwice(fn, value) {
  return fn(fn(value));
}

applyTwice((n) => n + 3, 10);    // 16
```

Built-in examples: `map`, `filter`, `reduce`, `forEach`, `sort`, `setTimeout`, `addEventListener`.

### Callbacks

A callback is a function passed to another function to be called later.

```js
setTimeout(() => console.log("done"), 1000);

button.addEventListener("click", (event) => {
  console.log("clicked");
});

[1, 2, 3].forEach((n) => console.log(n));
```

### Passing a reference vs calling

```js
button.addEventListener("click", handleClick);      // passes the function
button.addEventListener("click", handleClick());    // wrong: calls it immediately and passes the result
```

This mistake is common in React: `onClick={handleClick}` is correct and `onClick={handleClick()}` is a bug.

### Callback argument gotcha

```js
["1", "2", "3"].map(parseInt);    // [1, NaN, NaN]
```

`map` passes `(value, index, array)`, and `parseInt` interprets the second argument as the radix. Use an explicit arrow function instead:

```js
["1", "2", "3"].map((s) => parseInt(s, 10));    // [1, 2, 3]
["1", "2", "3"].map(Number);                    // [1, 2, 3]
```

### Writing your own higher-order function

```js
function myMap(array, callback) {
  const result = [];
  for (let i = 0; i < array.length; i++) {
    result.push(callback(array[i], i, array));
  }
  return result;
}

myMap([1, 2, 3], (n) => n * 2);    // [2, 4, 6]
```

---

## 8. Pure functions and side effects

A **pure function**:

- Always returns the same output for the same input.
- Has no side effects (does not modify anything outside itself).

```js
// Pure
const add = (a, b) => a + b;
const addItem = (list, item) => [...list, item];

// Impure: modifies outside state
let total = 0;
function addToTotal(n) {
  total += n;
}

// Impure: mutates its argument
function addItemBad(list, item) {
  list.push(item);
  return list;
}

// Impure: depends on external or changing state
const getTime = () => Date.now();
const random = () => Math.random();
```

Common side effects: mutating arguments, modifying global variables, writing to the DOM, network requests, logging, reading the clock or random numbers.

> [!note] React relevance
> React components are expected to be pure with respect to their props and state: same inputs produce the same UI. Side effects belong in event handlers and `useEffect`. Pure functions are also easier to test.

---

## 9. The `this` keyword

`this` is determined by **how a function is called**, not where it is defined (except for arrow functions).

### Rules for regular functions

| Call style | Value of `this` |
|---|---|
| Method call: `obj.method()` | `obj` (the object before the dot) |
| Plain call: `fn()` | `undefined` in strict mode and modules, the global object in sloppy scripts |
| Constructor call: `new Fn()` | The newly created object |
| `fn.call(x)`, `fn.apply(x)`, `fn.bind(x)` | `x` (explicitly set) |
| Event handler via `addEventListener` | The element (for regular functions) |

```js
const user = {
  name: "Ada",
  greet() {
    return `Hi, I am ${this.name}`;
  },
};

user.greet();                  // "Hi, I am Ada"

const detached = user.greet;
detached();                    // this is lost: TypeError in strict mode, or "Hi, I am undefined" in sloppy mode
```

### Arrow functions do not have their own `this`

They use the `this` of the surrounding code.

```js
const timer = {
  seconds: 0,

  startBroken() {
    setInterval(function () {
      this.seconds++;          // this is not timer here
    }, 1000);
  },

  start() {
    setInterval(() => {
      this.seconds++;          // arrow function: this is timer
    }, 1000);
  },
};
```

> [!warning] Do not use arrow functions as object methods
> ```js
> const user = {
>   name: "Ada",
>   greet: () => `Hi, ${this.name}`,    // this is NOT user
> };
> ```
> Use the method shorthand (`greet() { }`) for object methods, and arrow functions for callbacks inside them.

### Losing `this` when passing methods as callbacks

```js
class Button {
  constructor(label) {
    this.label = label;
  }
  click() {
    console.log(this.label);
  }
}

const b = new Button("Save");
setTimeout(b.click, 100);                 // this is lost
setTimeout(() => b.click(), 100);         // fix 1: wrap in an arrow function
setTimeout(b.click.bind(b), 100);         // fix 2: bind
```

> [!tip] Python comparison
> In Python, `self` is an explicit parameter and bound methods always remember their instance. In JavaScript, `this` is implicit and a detached method forgets its object.

> [!note] React relevance
> Function components and hooks do not use `this`. It matters mainly for understanding older class components, existing codebases, and general JavaScript interviews.

---

## 10. call, apply, and bind

These methods set `this` explicitly.

```js
function introduce(greeting, punctuation) {
  return `${greeting}, I am ${this.name}${punctuation}`;
}

const ada = { name: "Ada" };

// call: invoke immediately, arguments listed
introduce.call(ada, "Hello", "!");       // "Hello, I am Ada!"

// apply: invoke immediately, arguments as an array
introduce.apply(ada, ["Hello", "!"]);    // "Hello, I am Ada!"

// bind: returns a new function with this fixed, does not invoke
const adaIntro = introduce.bind(ada);
adaIntro("Hi", ".");                     // "Hi, I am Ada."

// bind can also pre-fill arguments (partial application)
const hello = introduce.bind(ada, "Hello");
hello("?");                              // "Hello, I am Ada?"
```

| Method | Invokes immediately | Arguments |
|---|---|---|
| `call` | Yes | Listed individually |
| `apply` | Yes | Single array |
| `bind` | No, returns a new function | Listed individually (optional pre-fill) |

Know that these exist and what they do. Modern code mostly uses arrow functions and spread instead.

---

## 11. IIFE (Immediately Invoked Function Expression)

A function that is defined and called in the same step.

```js
(function () {
  const secret = "private";
  console.log("runs immediately");
})();

(() => {
  console.log("arrow version");
})();

// Async version, used to run await at the top of a non-module script
(async () => {
  const response = await fetch("/api/data");
})();
```

IIFEs were used to create private scope before ES modules existed. Today you mostly need to recognize them in older code.

---

## 12. Recursion

```js
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

factorial(5);    // 120
```

Works as in Python. JavaScript has a call stack limit (typically around 10,000 frames) and a `RangeError: Maximum call stack size exceeded` when exceeded. Prefer loops for very deep iteration.

---

## 13. Putting it together: worked examples

### once: run a function only one time

```js
function once(fn) {
  let called = false;
  let result;

  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}

const init = once(() => console.log("initialized"));
init();    // logs "initialized"
init();    // nothing
```

### memoize: cache results using a closure

```js
function memoize(fn) {
  const cache = new Map();

  return (arg) => {
    if (cache.has(arg)) return cache.get(arg);
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

const slowSquare = (n) => n * n;
const fastSquare = memoize(slowSquare);
```

### debounce: delay execution until activity stops

```js
function debounce(fn, delay) {
  let timeoutId;

  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}

const onSearch = debounce((query) => console.log("searching", query), 300);
```

Debouncing is common for search inputs. It is a practical use of closures, callbacks, and rest/spread together.

---

## 14. Practice

- Write the same function as a declaration, an expression, and an arrow function
- Write a `createCounter` using closures with `increment`, `decrement`, and `reset`
- Write your own versions of `map`, `filter`, and `reduce` using only loops
- Write a function factory `makeGreeter(greeting)` that returns a function taking a name
- Reproduce the `var` in a loop problem with `setTimeout`, then fix it two ways (with `let` and with an IIFE)
- Write `once(fn)` and `memoize(fn)` from scratch
- Write `debounce(fn, delay)` and test it in the browser with an input field
- Write a `compose(f, g)` function that returns `x => f(g(x))`
- Create an object with a method, detach the method into a variable, call it, and explain the result. Then fix it with `bind` and with an arrow function wrapper
- Rewrite a function that mutates its argument into a pure function
- Use destructured parameters with defaults to write `createUser({ name, age, role })`
- Predict the output, then verify in the console:
  - `console.log(typeof hoisted); var hoisted = 1;`
  - `["10", "10", "10"].map(parseInt)`
  - A `for` loop with `var` and `setTimeout` versus the same loop with `let`

---

## 15. Key takeaways

- Functions are values. They can be passed around, stored, and returned.
- Arrow functions are concise and inherit `this` from the surrounding scope, which makes them the default choice for callbacks.
- Functions ignore extra arguments and set missing ones to `undefined`. Use default values, rest parameters, and destructured objects for flexible signatures.
- `let` and `const` are block scoped, `var` is function scoped. Function declarations are hoisted, and `let` and `const` have a temporal dead zone.
- A closure is a function that remembers the variables of the scope where it was created. It enables private state, factories, and many React patterns.
- Pass a function reference (`onClick={handleClick}`), do not call it (`handleClick()`).
- Pure functions are predictable and testable. React expects components to behave like pure functions.
- `this` depends on how a function is called. Arrow functions take `this` from their surroundings. Detached methods lose their `this`, which `bind` or an arrow wrapper fixes.

---

## Resources

- [javascript.info: Functions](https://javascript.info/function-basics)
- [javascript.info: Closure](https://javascript.info/closure)
- [javascript.info: Object methods and `this`](https://javascript.info/object-methods)
- [MDN: Functions guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN: Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
- [Eloquent JavaScript: Functions (Chapter 3) and Higher-order Functions (Chapter 5)](https://eloquentjavascript.net)
