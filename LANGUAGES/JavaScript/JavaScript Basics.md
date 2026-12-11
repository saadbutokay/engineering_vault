> [!abstract] Goal of this stage
> Learn the core syntax and building blocks of JavaScript: variables, data types, operators, control flow, and basic error handling. Pay special attention to the places where JavaScript behaves differently from Python. Estimated time: 1 week.

---

## 1. Syntax essentials

```js
// Single-line comment

/*
  Multi-line
  comment
*/

console.log("Hello");   // semicolons end statements
```

- JavaScript is case-sensitive: `name` and `Name` are different identifiers.
- Blocks use curly braces `{}`. Indentation is a style choice, not syntax.
- Semicolons are technically optional because of automatic semicolon insertion, but most codebases use them. Let Prettier enforce one style.
- Naming convention: `camelCase` for variables and functions, `PascalCase` for classes and React components, `UPPER_SNAKE_CASE` for true constants.

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `# comment` | `// comment` |
> | `print()` | `console.log()` |
> | `snake_case` | `camelCase` |
> | Indentation defines blocks | `{}` defines blocks |

---

## 2. Variables

```js
const name = "Ada";     // cannot be reassigned
let age = 30;           // can be reassigned
age = 31;

var old = "avoid";      // legacy, do not use
```

| Keyword | Scope | Reassignable | Use |
|---|---|---|---|
| `const` | Block | No | Default choice |
| `let` | Block | Yes | When the value must change |
| `var` | Function | Yes | Avoid. Legacy behavior (hoisting, no block scope) |

> [!warning] `const` does not mean immutable
> `const` prevents reassigning the variable. It does not freeze the value. Objects and arrays declared with `const` can still be modified.
> ```js
> const user = { name: "Ada" };
> user.name = "Grace";   // allowed
> user = {};             // TypeError
> ```

**Rule of thumb:** use `const` by default, switch to `let` only when you need to reassign.

---

## 3. Data types

### Primitive types

| Type | Example | Notes |
|---|---|---|
| `string` | `"hello"`, `'hi'`, `` `hey` `` | Immutable |
| `number` | `42`, `3.14`, `NaN`, `Infinity` | One type for both integers and floats |
| `boolean` | `true`, `false` | Lowercase, unlike Python |
| `null` | `null` | Intentional absence of a value |
| `undefined` | `undefined` | Variable declared but not assigned |
| `symbol` | `Symbol("id")` | Unique identifiers (rarely used day to day) |
| `bigint` | `123n` | Integers beyond the safe number range |

### Non-primitive types

- Objects, including arrays, functions, dates, maps, and sets.
- Covered in the next stages.

### Things to know

```js
typeof "hi";          // "string"
typeof 42;            // "number"
typeof true;          // "boolean"
typeof undefined;     // "undefined"
typeof null;          // "object"  (a long-standing bug in the language)
typeof [];            // "object"
typeof function(){};  // "function"

Array.isArray([]);    // true (use this to detect arrays)
```

```js
0.1 + 0.2;                    // 0.30000000000000004 (floating-point behavior)
Number.MAX_SAFE_INTEGER;      // 9007199254740991
1 / 0;                        // Infinity (no ZeroDivisionError)
Number("abc");                // NaN
NaN === NaN;                  // false
Number.isNaN(NaN);            // true (correct way to check for NaN)
```

### null vs undefined

- `undefined`: the language's default "no value yet" (uninitialized variables, missing properties, functions with no return).
- `null`: a value you assign deliberately to mean "nothing".
- Python only has `None`. JavaScript has both.

---

## 4. Type coercion

JavaScript automatically converts types in some operations. This is a major source of bugs.

```js
"5" + 3;       // "53"   (number converted to string)
"5" - 3;       // 2      (string converted to number)
"5" * "2";     // 10
true + 1;      // 2
[] + {};       // "[object Object]"
```

### Explicit conversion (preferred)

```js
Number("42");        // 42
Number("");          // 0
Number("abc");       // NaN
parseInt("42px");    // 42
parseFloat("3.14");  // 3.14

String(123);         // "123"
(123).toString();    // "123"

Boolean(0);          // false
Boolean("hello");    // true
```

> [!tip] Python comparison
> Python raises a `TypeError` for `"5" + 3`. JavaScript silently returns `"53"`. Always convert types explicitly and use `===`.

---

## 5. Operators

### Arithmetic

```js
10 + 3;     // 13
10 - 3;     // 7
10 * 3;     // 30
10 / 3;     // 3.3333333333333335 (always float division)
10 % 3;     // 1
2 ** 3;     // 8  (exponent)

Math.floor(10 / 3);   // 3  (no // operator in JS)

let n = 5;
n++;        // increment
n--;        // decrement
n += 2;     // compound assignment
```

### Comparison

```js
5 === 5;        // true   (strict equality, use this)
5 === "5";      // false
5 == "5";       // true   (loose equality with coercion, avoid)
5 !== "5";      // true
5 > 3;          // true
```

> [!warning] Always use `===` and `!==`
> Loose equality (`==`) applies coercion rules that produce surprising results such as `0 == ""` and `null == undefined` both being `true`.

Objects and arrays are compared by reference, not by content:

```js
[1, 2] === [1, 2];     // false
const a = [1, 2];
const b = a;
a === b;               // true (same reference)
```

### Logical

| Python | JavaScript |
|---|---|
| `and` | `&&` |
| `or` | `\|\|` |
| `not` | `!` |

```js
true && false;       // false
true || false;       // true
!true;               // false
```

Like Python, `&&` and `||` return one of the operands, not necessarily a boolean:

```js
"hello" && 42;       // 42
"" || "default";     // "default"
```

### Nullish coalescing (`??`)

Returns the right side only if the left side is `null` or `undefined`.

```js
const count = 0;
count || 10;     // 10  (0 is falsy, so the fallback is used)
count ?? 10;     // 0   (0 is not null or undefined)
```

Use `??` when `0`, `""`, or `false` are valid values.

### Optional chaining (`?.`)

Safely access nested properties without throwing an error.

```js
const user = { profile: null };

user.profile.email;       // TypeError
user.profile?.email;      // undefined
user.getName?.();         // undefined if the method does not exist
```

### Logical assignment

```js
let a = null;
a ??= "default";    // assign only if a is null or undefined
a ||= "fallback";   // assign only if a is falsy
a &&= "updated";    // assign only if a is truthy
```

### Ternary operator

```js
const status = age >= 18 ? "adult" : "minor";
```

Python equivalent: `"adult" if age >= 18 else "minor"`.

---

## 6. Truthy and falsy values

**Falsy values (there are exactly eight):**

```js
false
0
-0
0n
""
null
undefined
NaN
```

**Everything else is truthy**, including:

```js
[]         // empty array is truthy
{}         // empty object is truthy
"0"        // non-empty string
"false"    // non-empty string
```

> [!warning] Difference from Python
> In Python, empty lists, dicts, and sets are falsy. In JavaScript, `[]` and `{}` are truthy. To check for an empty array, use `arr.length === 0`.

```js
const items = [];

if (items) { }               // runs (always true for arrays)
if (items.length) { }        // does not run
if (items.length === 0) { }  // runs, explicit and clear
```

---

## 7. Strings and template literals

### Template literals

Use backticks for interpolation and multi-line strings (similar to Python f-strings).

```js
const name = "Ada";
const age = 30;

`Hello, ${name}. Next year you will be ${age + 1}.`;

const message = `Line one
Line two`;
```

### Common string methods

```js
const s = "  Hello, World  ";

s.length;                   // 16  (property, not a function)
s.trim();                   // "Hello, World"
s.toUpperCase();            // "  HELLO, WORLD  "
s.toLowerCase();
s.includes("World");        // true
s.startsWith("  He");       // true
s.endsWith("  ");           // true
s.indexOf("o");             // 5
s.slice(2, 7);              // "Hello"
s.split(", ");              // ["  Hello", "World  "]
s.replace("World", "JS");   // replaces first match
s.replaceAll("l", "L");     // replaces all matches
s.padStart(20, "*");
s.at(-1);                   // last character
"ha".repeat(3);             // "hahaha"
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `len(s)` | `s.length` |
> | `s.upper()` | `s.toUpperCase()` |
> | `s.strip()` | `s.trim()` |
> | `"x" in s` | `s.includes("x")` |
> | `s.split(",")` | `s.split(",")` |
> | `",".join(list)` | `list.join(",")` |
> | `s[::-1]` | `s.split("").reverse().join("")` |

---

## 8. Conditionals

```js
if (score >= 90) {
  console.log("A");
} else if (score >= 80) {
  console.log("B");
} else {
  console.log("C or below");
}
```

- Parentheses around the condition are required.
- Python's `elif` is `else if` in JavaScript.

### switch

```js
switch (day) {
  case "sat":
  case "sun":
    console.log("Weekend");
    break;
  case "mon":
    console.log("Start of week");
    break;
  default:
    console.log("Weekday");
}
```

> [!warning] Do not forget `break`
> Without `break`, execution falls through into the next case.

`switch` uses strict equality (`===`) for comparison.

---

## 9. Loops

### for

```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

### while and do...while

```js
let n = 0;
while (n < 3) {
  n++;
}

do {
  n--;
} while (n > 0);   // runs at least once
```

### for...of (iterates over values)

Closest to Python's `for x in list`.

```js
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
  console.log(fruit);
}

// With index (like enumerate)
for (const [index, fruit] of fruits.entries()) {
  console.log(index, fruit);
}

// Works on strings, Maps, Sets
for (const char of "hello") { }
```

### for...in (iterates over keys of an object)

```js
const user = { name: "Ada", age: 30 };

for (const key in user) {
  console.log(key, user[key]);
}
```

> [!warning] Do not use `for...in` on arrays
> It iterates over keys (indexes as strings) and can include inherited properties. Use `for...of` for arrays. For objects, prefer `Object.entries()` (covered in the Data Structures stage).

### break and continue

```js
for (const n of [1, 2, 3, 4, 5]) {
  if (n === 2) continue;   // skip this iteration
  if (n === 4) break;      // exit the loop
  console.log(n);          // 1, 3
}
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `for i in range(5):` | `for (let i = 0; i < 5; i++)` |
> | `for x in items:` | `for (const x of items)` |
> | `for i, x in enumerate(items):` | `for (const [i, x] of items.entries())` |
> | `for k in dict:` | `for (const k in obj)` |

---

## 10. Basic error handling

```js
try {
  const data = JSON.parse("not valid json");
} catch (error) {
  console.error("Parsing failed:", error.message);
} finally {
  console.log("Always runs");
}
```

### Throwing errors

```js
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

try {
  divide(1, 0);
} catch (error) {
  console.log(error.name);      // "Error"
  console.log(error.message);   // "Cannot divide by zero"
}
```

### Common built-in error types

| Error | Typical cause |
|---|---|
| `TypeError` | Using a value as the wrong type, such as calling `undefined` as a function |
| `ReferenceError` | Using a variable that does not exist |
| `SyntaxError` | Invalid code or invalid JSON passed to `JSON.parse` |
| `RangeError` | A value outside its allowed range |

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `try / except / finally` | `try / catch / finally` |
> | `raise ValueError("msg")` | `throw new Error("msg")` |
> | `except Exception as e:` | `catch (e)` |
>
> JavaScript is more permissive than Python. Accessing a missing property returns `undefined`, and dividing by zero returns `Infinity`, neither of which throws. Many bugs show up as `undefined` or `NaN` values rather than exceptions.

---

## 11. Debugging with the console

```js
console.log("value:", x);
console.error("Something failed");
console.warn("Be careful");
console.table([{ a: 1 }, { a: 2 }]);   // formatted table
console.dir(obj);                      // inspect an object
```

Use the browser DevTools debugger (`debugger;` statement or breakpoints in the Sources tab) instead of relying only on `console.log`.

---

## 12. Practice

- FizzBuzz (print 1 to 100, replacing multiples of 3 and 5)
- Temperature converter (Celsius to Fahrenheit and back)
- Check whether a string is a palindrome
- Count vowels in a string
- Reverse a string and capitalize each word
- Find the largest number among three values
- Build a simple grade calculator using `if/else` and `switch`
- Write a loop that prints a multiplication table
- Predict the output of these, then verify in the console:
  - `"5" + 3`, `"5" - 3`, `[] == false`, `null ?? "x"`, `0 || "x"`, `typeof NaN`

---

## 13. Key takeaways

- Use `const` by default, `let` when reassignment is needed, and avoid `var`.
- JavaScript has seven primitive types. `null` and `undefined` are distinct.
- Always use `===` and `!==`. Convert types explicitly instead of relying on coercion.
- `[]` and `{}` are truthy. Check array emptiness with `.length`.
- Use `??` for default values when `0` or `""` are valid, and `?.` for safe property access.
- Use `for...of` for arrays and strings, and avoid `for...in` on arrays.
- Many JavaScript mistakes fail silently (`NaN`, `undefined`) rather than throwing errors, so test and inspect values often.

---

## Resources

- [javascript.info: Fundamentals](https://javascript.info/first-steps)
- [MDN: JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [Eloquent JavaScript: Chapters 1 to 2](https://eloquentjavascript.net)
- [freeCodeCamp JavaScript course](https://www.freecodecamp.org)

---