> [!abstract] Goal of this stage
> Learn how to work with arrays, objects, Maps, and Sets, and how to transform data with array methods, destructuring, and spread. This stage is the foundation for React, where nearly all UI logic is data transformation. Estimated time: 1 week.

---

## 1. Python to JavaScript mapping

| Python | JavaScript | Notes |
|---|---|---|
| `list` | `Array` | Ordered, mixed types allowed |
| `dict` | `Object` or `Map` | Objects for structured records, Map for dynamic key-value stores |
| `set` | `Set` | Unique values |
| `tuple` | Array (by convention) | No true tuple type. `Object.freeze` or TypeScript tuples are the closest options |
| List comprehension | `map` / `filter` | Method chaining instead of comprehension syntax |

---

## 2. Arrays

### Creating and accessing

```js
const fruits = ["apple", "banana", "cherry"];

fruits[0];             // "apple"
fruits[fruits.length - 1];   // "cherry"
fruits.at(-1);         // "cherry" (negative index, like Python)
fruits.length;         // 3

fruits[10];            // undefined (no IndexError)

Array.from({ length: 5 }, (_, i) => i);   // [0, 1, 2, 3, 4], similar to range(5)
```

> [!warning] Out-of-range access does not throw
> Reading an index that does not exist returns `undefined` instead of raising an error.

### Adding and removing (these mutate the array)

```js
const arr = [1, 2, 3];

arr.push(4);        // add to end, returns new length   -> [1, 2, 3, 4]
arr.pop();          // remove from end, returns removed -> [1, 2, 3]
arr.unshift(0);     // add to start                     -> [0, 1, 2, 3]
arr.shift();        // remove from start                -> [1, 2, 3]
```

### slice vs splice

```js
const nums = [10, 20, 30, 40, 50];

// slice: returns a copy of a portion, does NOT mutate (end index excluded)
nums.slice(1, 3);     // [20, 30]
nums.slice(-2);       // [40, 50]
nums.slice();         // shallow copy of the whole array

// splice: removes and/or inserts in place, DOES mutate
nums.splice(1, 2);            // removes 2 items starting at index 1, returns [20, 30]
nums.splice(1, 0, "a", "b");  // inserts at index 1, removes nothing
```

> [!tip] Memory aid
> `slice` is safe (no mutation). `splice` changes the original array. In React code, prefer `slice`, `filter`, and spread over `splice`.

### Searching

```js
const items = ["a", "b", "c", "b"];

items.includes("b");       // true
items.indexOf("b");        // 1
items.lastIndexOf("b");    // 3
items.indexOf("z");        // -1 (not found)
```

### Other useful methods

```js
[1, 2, 3].join("-");         // "1-2-3"
[1, 2, 3].reverse();         // mutates: [3, 2, 1]
[1, 2].concat([3, 4]);       // [1, 2, 3, 4]
Array.isArray([]);           // true
[1, 2, 3].fill(0);           // mutates: [0, 0, 0]
```

### Non-mutating alternatives (ES2023)

Available in current browsers and Node 20+.

```js
const a = [3, 1, 2];

a.toSorted();            // [1, 2, 3], a is unchanged
a.toReversed();          // [2, 1, 3], a is unchanged
a.with(0, 99);           // [99, 1, 2], a is unchanged
a.toSpliced(1, 1);       // [3, 2], a is unchanged
```

---

## 3. Array methods for transformation

These are used constantly in React. None of `map`, `filter`, `find`, `some`, `every`, or `reduce` mutate the original array.

```js
const numbers = [1, 2, 3, 4, 5];
```

### forEach

Runs a function for each item. Returns nothing. Cannot be stopped with `break`.

```js
numbers.forEach((n, index) => {
  console.log(index, n);
});
```

### map: transform every item

Returns a new array of the same length.

```js
numbers.map((n) => n * 2);          // [2, 4, 6, 8, 10]

const users = [{ name: "Ada" }, { name: "Grace" }];
users.map((u) => u.name);           // ["Ada", "Grace"]
```

Python equivalent: `[n * 2 for n in numbers]`

### filter: keep items that pass a test

Returns a new array, possibly shorter.

```js
numbers.filter((n) => n % 2 === 0);   // [2, 4]
```

Python equivalent: `[n for n in numbers if n % 2 == 0]`

### find and findIndex

```js
const people = [
  { id: 1, name: "Ada" },
  { id: 2, name: "Grace" },
];

people.find((p) => p.id === 2);        // { id: 2, name: "Grace" } or undefined
people.findIndex((p) => p.id === 2);   // 1 or -1
people.findLast((p) => p.id < 5);      // searches from the end
```

### some and every

```js
numbers.some((n) => n > 4);      // true  (at least one matches)
numbers.every((n) => n > 0);     // true  (all match)
```

Python equivalents: `any(...)` and `all(...)`.

### reduce: combine all items into one value

```js
// reduce((accumulator, current) => newAccumulator, initialValue)
numbers.reduce((sum, n) => sum + n, 0);    // 15

// Build an object (group by)
const words = ["apple", "avocado", "banana", "blueberry", "cherry"];

const grouped = words.reduce((acc, word) => {
  const letter = word[0];
  acc[letter] = acc[letter] || [];
  acc[letter].push(word);
  return acc;
}, {});
// { a: ["apple", "avocado"], b: ["banana", "blueberry"], c: ["cherry"] }
```

> [!warning] Always provide an initial value
> Calling `reduce` without one uses the first element as the starting value and throws on an empty array.

### sort

```js
[10, 2, 1].sort();                 // [1, 10, 2]  (default sort compares as strings)
[10, 2, 1].sort((a, b) => a - b);  // [1, 2, 10]  (ascending)
[10, 2, 1].sort((a, b) => b - a);  // [10, 2, 1]  (descending)

// Sort objects
people.sort((a, b) => a.name.localeCompare(b.name));
```

> [!warning] `sort` mutates and sorts as strings by default
> Always pass a comparator for numbers. To avoid mutation, use `toSorted()` or `[...arr].sort(...)`.

### flat and flatMap

```js
[1, [2, 3], [4, [5]]].flat();           // [1, 2, 3, 4, [5]]
[1, [2, 3], [4, [5]]].flat(Infinity);   // [1, 2, 3, 4, 5]

["a b", "c d"].flatMap((s) => s.split(" "));   // ["a", "b", "c", "d"]
```

### Method chaining

```js
const total = orders
  .filter((o) => o.status === "paid")
  .map((o) => o.amount)
  .reduce((sum, amount) => sum + amount, 0);
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `[f(x) for x in xs]` | `xs.map(f)` |
> | `[x for x in xs if cond(x)]` | `xs.filter(cond)` |
> | `next((x for x in xs if cond(x)), None)` | `xs.find(cond)` |
> | `any(cond(x) for x in xs)` | `xs.some(cond)` |
> | `all(cond(x) for x in xs)` | `xs.every(cond)` |
> | `sum(xs)` | `xs.reduce((a, b) => a + b, 0)` |
> | `sorted(xs, key=...)` | `xs.toSorted(comparator)` |

---

## 4. Objects

### Creating and accessing

```js
const user = {
  name: "Ada",
  age: 30,
  "favorite-color": "blue",     // quotes needed for unusual keys
  address: {
    city: "London",
    zip: "N1",
  },
  greet() {                     // method shorthand
    return `Hi, I am ${this.name}`;
  },
};

user.name;                      // dot notation
user["age"];                    // bracket notation
user["favorite-color"];         // bracket required here

const key = "name";
user[key];                      // bracket with a variable

user.address.city;              // nested access
user.phone;                     // undefined (no KeyError)
user.phone?.number;             // undefined (safe nested access)
```

### Adding, updating, deleting

```js
user.email = "ada@example.com";   // add
user.age = 31;                    // update
delete user.email;                // remove
```

### Checking for keys

```js
"name" in user;                   // true (also checks inherited properties)
Object.hasOwn(user, "name");      // true (own properties only, preferred)
user.phone === undefined;         // works, but cannot distinguish a missing key from an undefined value
```

### Shorthand and computed properties

```js
const name = "Ada";
const age = 30;

const person = { name, age };          // same as { name: name, age: age }

const field = "email";
const dynamic = { [field]: "a@b.com" };   // { email: "a@b.com" }
```

### Object helper methods

```js
const scores = { math: 90, art: 75 };

Object.keys(scores);      // ["math", "art"]
Object.values(scores);    // [90, 75]
Object.entries(scores);   // [["math", 90], ["art", 75]]

// Iterate like Python's dict.items()
for (const [subject, score] of Object.entries(scores)) {
  console.log(subject, score);
}

// Build an object from entries
Object.fromEntries([["a", 1], ["b", 2]]);   // { a: 1, b: 2 }

// Transform values
Object.fromEntries(
  Object.entries(scores).map(([k, v]) => [k, v + 5])
);   // { math: 95, art: 80 }

Object.assign({}, scores, { science: 88 });   // merge (spread is more common now)
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `d.keys()` | `Object.keys(obj)` |
> | `d.values()` | `Object.values(obj)` |
> | `d.items()` | `Object.entries(obj)` |
> | `key in d` | `key in obj` or `Object.hasOwn(obj, key)` |
> | `d.get("x", default)` | `obj.x ?? default` |
> | `del d["x"]` | `delete obj.x` |
> | `{**a, **b}` | `{ ...a, ...b }` |

> [!note] Object key rules
> Keys are always strings (or symbols). `obj[1]` and `obj["1"]` refer to the same property. Use a `Map` if you need non-string keys.

### Object.freeze

```js
const config = Object.freeze({ debug: true });
config.debug = false;    // silently ignored (throws in strict mode)
```

`freeze` is shallow. Nested objects can still be changed.

---

## 5. Destructuring

Unpack values from arrays or objects into variables.

### Array destructuring (by position)

```js
const [first, second] = ["a", "b", "c"];    // first = "a", second = "b"
const [, , third] = ["a", "b", "c"];        // skip items
const [x, y = 10] = [1];                    // default value: y = 10

// Swap variables
let a = 1, b = 2;
[a, b] = [b, a];
```

### Object destructuring (by name)

```js
const user = { name: "Ada", age: 30, address: { city: "London" } };

const { name, age } = user;
const { name: userName } = user;              // rename: userName = "Ada"
const { role = "guest" } = user;              // default value
const { address: { city } } = user;           // nested: city = "London"
const { name: n, ...others } = user;          // rest: others = { age: 30, address: {...} }
```

### In function parameters

```js
function greet({ name, age = 18 }) {
  return `${name} (${age})`;
}

greet({ name: "Ada" });    // "Ada (18)"

const pairs = [["a", 1], ["b", 2]];
pairs.map(([letter, num]) => `${letter}${num}`);   // ["a1", "b2"]
```

> [!note] React relevance
> Component props and hook return values are destructured everywhere:
> `const { title, onClick } = props;` and `const [count, setCount] = useState(0);`

---

## 6. Spread and rest (`...`)

The same syntax does two opposite jobs depending on where it appears.

### Spread: expand a collection into individual items

```js
const a = [1, 2];
const b = [3, 4];

[...a, ...b];            // [1, 2, 3, 4]
[0, ...a, 99];           // [0, 1, 2, 99]
const copy = [...a];     // shallow copy

Math.max(...[3, 9, 4]);  // 9

const base = { x: 1, y: 2 };
const extended = { ...base, y: 20, z: 3 };   // { x: 1, y: 20, z: 3 }
```

Later properties override earlier ones, which makes spread the standard way to "update" an object without mutating it.

### Rest: collect remaining items

```js
function sum(...nums) {          // nums is an array
  return nums.reduce((t, n) => t + n, 0);
}
sum(1, 2, 3);                    // 6

const [head, ...tail] = [1, 2, 3, 4];   // head = 1, tail = [2, 3, 4]
const { id, ...rest } = { id: 1, a: 2, b: 3 };   // rest = { a: 2, b: 3 }
```

> [!tip] Python comparison
> | Python | JavaScript |
> |---|---|
> | `[*a, *b]` | `[...a, ...b]` |
> | `{**a, **b}` | `{ ...a, ...b }` |
> | `def f(*args)` | `function f(...args)` |
> | `first, *rest = items` | `const [first, ...rest] = items` |

---

## 7. JSON

JSON is a text format for data. It is how your React app will exchange data with Django.

```js
const user = { name: "Ada", skills: ["js", "python"] };

const text = JSON.stringify(user);              // '{"name":"Ada","skills":["js","python"]}'
const pretty = JSON.stringify(user, null, 2);   // indented, human-readable

const obj = JSON.parse(text);                   // back to an object
```

### Rules and gotchas

- Keys and strings must use double quotes.
- `JSON.parse` throws a `SyntaxError` on invalid input, so wrap untrusted input in `try/catch`.
- `JSON.stringify` drops `undefined`, functions, and symbols, converts `Date` objects to strings, and turns `Map` and `Set` into `{}` and `{}`.

```js
JSON.stringify({ a: undefined, b: () => {}, c: new Date(0) });
// '{"c":"1970-01-01T00:00:00.000Z"}'
```

> [!tip] Python comparison
> `json.dumps(obj)` is `JSON.stringify(obj)`, and `json.loads(text)` is `JSON.parse(text)`.

---

## 8. Map and Set

### Map

A key-value collection where keys can be any type and insertion order is preserved.

```js
const map = new Map();
map.set("a", 1);
map.set(42, "number key");
map.set({ id: 1 }, "object key");

map.get("a");        // 1
map.has("a");        // true
map.delete("a");
map.size;            // property, not a method

for (const [key, value] of map) {
  console.log(key, value);
}

const fromPairs = new Map([["x", 1], ["y", 2]]);
[...fromPairs.keys()];
[...fromPairs.values()];
Object.fromEntries(fromPairs);    // convert to a plain object
```

### Object vs Map

| | Object | Map |
|---|---|---|
| Key types | Strings and symbols | Any type |
| Size | `Object.keys(obj).length` | `map.size` |
| Iteration | Via `Object.entries` | Directly iterable |
| JSON support | Native | Needs conversion |
| Best for | Structured records (a user, a config) | Dynamic lookups, frequent additions and removals, counters |

### Set

A collection of unique values.

```js
const set = new Set([1, 2, 2, 3]);   // Set {1, 2, 3}

set.add(4);
set.has(2);       // true
set.delete(1);
set.size;         // 3

// Remove duplicates from an array
const unique = [...new Set([1, 1, 2, 3, 3])];   // [1, 2, 3]
```

> [!note] Equality in Sets and Maps
> Objects are compared by reference, so two separate `{ id: 1 }` objects are treated as different keys or values.

---

## 9. Reference vs value

### Primitives are copied by value

```js
let a = 5;
let b = a;
b = 10;
console.log(a);    // 5
```

### Objects and arrays are copied by reference

```js
const original = { name: "Ada" };
const alias = original;       // same object, not a copy
alias.name = "Grace";
console.log(original.name);   // "Grace"
```

The same applies when passing arrays or objects into functions: the function receives a reference, so mutating it changes the caller's data.

### Shallow copy

Copies the top level only. Nested objects are still shared.

```js
const user = { name: "Ada", address: { city: "London" } };

const copy1 = { ...user };
const copy2 = Object.assign({}, user);
const arrCopy = [...items];

copy1.name = "Grace";            // does not affect user
copy1.address.city = "Paris";    // DOES affect user.address.city (shared reference)
```

### Deep copy

```js
const deep = structuredClone(user);      // built in, recommended
deep.address.city = "Paris";             // user is unaffected
```

- `structuredClone` handles nested objects, arrays, `Date`, `Map`, and `Set`. It throws on functions.
- The older trick `JSON.parse(JSON.stringify(obj))` loses `undefined`, functions, and `Date` types. Avoid it.

> [!tip] Python comparison
> Same concept as `copy.copy()` (shallow) and `copy.deepcopy()` (deep). Spread and `slice()` are shallow copies. `structuredClone` is the equivalent of `deepcopy`.

---

## 10. Immutable update patterns (preview for React)

React state must never be mutated directly. Instead, create a new array or object. These patterns appear in nearly every React app.

```js
const todos = [
  { id: 1, text: "Learn JS", done: false },
  { id: 2, text: "Learn React", done: false },
];

// Add
const added = [...todos, { id: 3, text: "Build app", done: false }];

// Remove
const removed = todos.filter((t) => t.id !== 2);

// Update one item
const updated = todos.map((t) =>
  t.id === 1 ? { ...t, done: true } : t
);

// Update a nested property in an object
const state = { user: { name: "Ada", settings: { theme: "light" } } };
const next = {
  ...state,
  user: {
    ...state.user,
    settings: { ...state.user.settings, theme: "dark" },
  },
};
```

---

## 11. Worked example: transforming user data

```js
const users = [
  { id: 1, name: "Ada",    role: "admin", age: 36, spent: 120 },
  { id: 2, name: "Grace",  role: "user",  age: 29, spent: 80 },
  { id: 3, name: "Linus",  role: "user",  age: 41, spent: 200 },
  { id: 4, name: "Margaret", role: "admin", age: 33, spent: 50 },
];

// Names of users older than 30, sorted alphabetically
users
  .filter((u) => u.age > 30)
  .map((u) => u.name)
  .toSorted();
// ["Ada", "Linus", "Margaret"]

// Total spent
const totalSpent = users.reduce((sum, u) => sum + u.spent, 0);   // 450

// Group by role
const byRole = users.reduce((acc, u) => {
  (acc[u.role] ??= []).push(u);
  return acc;
}, {});

// Count by role
const countByRole = users.reduce((acc, u) => {
  acc[u.role] = (acc[u.role] ?? 0) + 1;
  return acc;
}, {});
// { admin: 2, user: 2 }

// Lookup table by id
const byId = Object.fromEntries(users.map((u) => [u.id, u]));

// Average age
const avgAge = users.reduce((s, u) => s + u.age, 0) / users.length;
```

---

## 12. Practice

- Given an array of numbers, return the squares of all even numbers
- Remove duplicates from an array in two ways (`Set` and `filter` with `indexOf`)
- Given an array of user objects, write functions to filter by role, sort by age, and compute total spent
- Group an array of words by their length using `reduce`
- Count how many times each word appears in a sentence
- Flatten a nested array without using `flat`, then verify with `flat(Infinity)`
- Write a function that merges two objects and a function that deep-clones one
- Demonstrate the shallow copy problem: copy an object with spread, change a nested value, and observe the original
- Implement add, remove, and toggle operations for a todo list without mutating the original array
- Convert an object to a `Map` and back, then convert a `Map` to JSON
- Use destructuring to swap two variables and to extract nested values from an API-style response object

---

## 13. Key takeaways

- Arrays are the main collection type. Master `map`, `filter`, `find`, `some`, `every`, and `reduce`, because React depends on them.
- `slice` does not mutate, `splice` does. `sort` mutates and sorts as strings by default, so always pass a comparator.
- Objects serve as Python dicts for structured data. Use `Object.entries`, `Object.keys`, and `Object.values` to iterate.
- Missing properties and out-of-range indexes return `undefined` instead of throwing.
- Destructuring and spread/rest make data handling concise, and you will use them in every React component.
- Objects and arrays are copied by reference. Spread makes a shallow copy and `structuredClone` makes a deep copy.
- Never mutate state directly in React. Use `map`, `filter`, and spread to build new values.
- Use `Map` for dynamic key-value data with non-string keys, and `Set` for uniqueness.

---

## Resources

- [javascript.info: Data types](https://javascript.info/data-types)
- [MDN: Array reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN: Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [Eloquent JavaScript: Data Structures (Chapter 4) and Higher-order Functions (Chapter 5)](https://eloquentjavascript.net)
