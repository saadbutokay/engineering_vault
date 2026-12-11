> [!abstract] Goal of this stage
> Learn the parts of TypeScript that cover about 80 percent of real-world work: basic types, interfaces and type aliases, unions and narrowing, generics, typing API responses, and configuring `tsconfig.json`. By the end you will convert the Stage 6 GitHub Explorer to TypeScript and be ready to use TypeScript from the first line of React code.
> Estimated time: about 1 week (8 to 12 hours). This stage can overlap with the start of React.

---
## 1. What TypeScript is (and is not)

TypeScript is JavaScript plus a static type system. You write `.ts` files, a tool checks the types, and the types are erased before the code runs. The browser and Node only ever see plain JavaScript.

Key facts:

- Types exist only at compile time. At runtime there is no trace of them.
- TypeScript does not change how JavaScript behaves. It only reports mistakes earlier, in your editor.
- Any valid JavaScript is valid TypeScript (with varying amounts of type complaints).
- TypeScript uses structural typing: a value fits a type if it has the right shape, regardless of its name or class.
- Vite strips types using a fast transpiler and does not check them. Type checking is a separate step: `npx tsc --noEmit`. Your editor and CI do the checking.

> [!tip] Python comparison
> JavaScript is like Python without type hints. TypeScript is like Python with type hints plus a mypy or pyright that you cannot ignore. The big difference is that Python hints are optional metadata, while a TypeScript project is usually configured to fail the build on type errors.
>
> | Python | TypeScript |
> |---|---|
> | `x: int = 5` | `let x: number = 5` |
> | `list[str]` | `string[]` or `Array<string>` |
> | `dict[str, int]` | `Record<string, number>` |
> | `tuple[int, str]` | `[number, string]` |
> | `Optional[str]` | `string \| null` or `string \| undefined` |
> | `Union[int, str]` / `int \| str` | `number \| string` |
> | `Literal["a", "b"]` | `"a" \| "b"` |
> | `Any` | `any` (avoid) or `unknown` (preferred) |
> | `TypeVar` / `Generic[T]` | `<T>` |
> | `Callable[[int], str]` | `(n: number) => string` |
> | `Protocol` | `interface` (structural by default) |
> | `NoReturn` | `never` |
> | `TypedDict` / dataclass | `interface` / `type` |
> | Pydantic (runtime validation) | Zod |
> | `mypy --strict` | `"strict": true` in `tsconfig.json` |

> [!note] React relevance
> Almost every React job posting expects TypeScript. Props, state, event handlers, context, and API responses are all typed. The better you know these basics, the less friction you have in React.

---
## 2. Setup and workflow
Ways to practice:

- The online playground at typescriptlang.org/play. No setup, shows the compiled JavaScript and errors.
- A Vite project with the vanilla TypeScript template:

```bash
npm create vite@latest ts-practice -- --template vanilla-ts
cd ts-practice
npm install
npm run dev
```

- A standalone script runner:
```bash
npm install -D typescript tsx
npx tsx scratch.ts        # run a .ts file directly
npx tsc --noEmit          # type check the whole project
npx tsc --noEmit --watch  # keep checking as you edit
```

Recent Node versions can also run `.ts` files directly by stripping types, but `tsx` works everywhere and supports more syntax.

Daily workflow:

1. Write code. The editor (VS Code) shows errors as red underlines.
2. Hover over any variable to see its inferred type. This is the most useful learning tool you have.
3. Run `npx tsc --noEmit` before committing. Add it as an npm script (`"typecheck"`).

---
## 3. Basic types and inference

### Primitives
```ts
let name: string = "Ada";
let age: number = 36;          // one number type: integers and floats
let active: boolean = true;
let nothing: null = null;
let missing: undefined = undefined;
let big: bigint = 9007199254740993n;
```

### Inference: do not annotate everything
TypeScript infers types from values. Annotate only when it cannot infer or when you want to document a boundary (function parameters, exported return types).

```ts
const city = "Paris";        // type is the literal "Paris" (const)
let count = 0;               // type is number
const items = [1, 2, 3];     // number[]

count = "five";              // Error: Type 'string' is not assignable to type 'number'
```

### Arrays, tuples, objects
```ts
const names: string[] = ["a", "b"];
const matrix: number[][] = [[1, 2], [3, 4]];

const pair: [string, number] = ["age", 30];     // tuple: fixed length and positions
const [key, value] = pair;                       // destructuring keeps the types

const user: { name: string; age?: number } = { name: "Ada" };  // age is optional
```

### Special types

| Type | Meaning | When to use |
|---|---|---|
| `any` | Turns off type checking for this value | Almost never. It spreads silently. |
| `unknown` | "Could be anything; check before use" | Parsed JSON, caught errors, external input |
| `void` | Function returns nothing useful | Callbacks and functions with no return |
| `never` | Value that cannot exist | Functions that always throw, exhaustive checks |

```ts
function parse(input: unknown): number {
  if (typeof input === "string") return Number(input);   // narrowed to string here
  if (typeof input === "number") return input;
  throw new Error("Cannot parse");
}
```

> [!warning] Avoid `any`
> `any` is contagious: anything derived from an `any` value is also `any`, so errors vanish downstream. When you genuinely do not know a type, use `unknown`, which forces you to check before using the value.

---

## 4. Typing functions

```ts
function add(a: number, b: number): number {
  return a + b;
}

const multiply = (a: number, b: number): number => a * b;

// Optional and default parameters
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Hello"}, ${name}`;
}
function paginate(page = 1, size = 20) { /* page and size inferred as number */ }

// Rest parameters
function sum(...nums: number[]): number {
  return nums.reduce((total, n) => total + n, 0);
}

// Function types (callbacks)
type Predicate<T> = (item: T) => boolean;

function count<T>(items: T[], test: Predicate<T>): number {
  return items.filter(test).length;
}

// void: return value is ignored
function log(message: string): void {
  console.log(message);
}

// Promise return types
async function fetchCount(): Promise<number> {
  return 42;
}
```

Guidelines:

- Always annotate parameter types. They cannot be inferred.
- Return types can usually be inferred. Annotate them on exported functions and when you want the compiler to catch accidental changes.
- A function that takes an options object should have a named type for it.

```ts
interface SearchOptions {
  query: string;
  page?: number;
  signal?: AbortSignal;
}

function search({ query, page = 1, signal }: SearchOptions) { /* ... */ }
```

---

## 5. Objects: interfaces and type aliases

### Interfaces and type aliases

```ts
interface User {
  id: number;
  name: string;
  email: string | null;
  readonly createdAt: string;   // cannot be reassigned
  nickname?: string;            // optional
}

type Point = { x: number; y: number };
type ID = number | string;      // aliases can name any type, not only objects
```

Extending:

```ts
interface Admin extends User {
  permissions: string[];
}

type AdminUser = User & { permissions: string[] };   // intersection
```

### Interface vs type alias

| | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Unions, primitives, tuples, function types | No | Yes |
| Extend | `extends` | `&` |
| Declaration merging (reopen and add fields) | Yes | No |

Practical rule: pick one convention per project and stay consistent. A common one is `interface` for object shapes (props, API models) and `type` for unions, utility combinations, and everything else. Both work for React props.

### Structural typing

```ts
interface HasName { name: string }

function hello(x: HasName) { return `Hi ${x.name}`; }

const dog = { name: "Rex", breed: "Lab" };
hello(dog);                          // OK: dog has a name

hello({ name: "Rex", breed: "Lab" }); // Error: object literal may only specify known properties
```

Passing a variable is fine (extra properties allowed). Passing a fresh object literal triggers "excess property checking", which catches typos.

### Index signatures and Record

```ts
interface Dictionary {
  [key: string]: number;
}
const scores: Record<string, number> = { ada: 10, linus: 8 };
```

---

## 6. Unions, literals, and narrowing

This is the most important section for everyday TypeScript.

### Union and literal types

```ts
type Status = "idle" | "loading" | "success" | "error";
type Size = "sm" | "md" | "lg";
type StringOrNumber = string | number;

function setSize(size: Size) { /* ... */ }
setSize("md");   // OK
setSize("xl");   // Error
```

Literal unions replace most uses of enums and map directly to Django `choices`.

### Narrowing

When you check a value, TypeScript narrows its type inside that branch.

```ts
function format(value: string | number | null): string {
  if (value === null) return "n/a";               // equality narrowing
  if (typeof value === "number") return value.toFixed(2);  // typeof narrowing
  return value.toUpperCase();                      // here it must be string
}
```

Other narrowing tools:

```ts
// truthiness
if (user) { user.name }

// "in" operator
if ("permissions" in account) { account.permissions }

// instanceof
if (error instanceof ApiError) { error.status }

// custom type guard
function isString(x: unknown): x is string {
  return typeof x === "string";
}
```

### Discriminated unions

A union where each member has a shared literal field (the discriminant). This is the standard way to model state.

```ts
type LoadState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function describe(state: LoadState<string[]>): string {
  switch (state.status) {
    case "idle":    return "Nothing yet";
    case "loading": return "Loading...";
    case "success": return `Got ${state.data.length} items`;   // data exists only here
    case "error":   return state.message;                      // message exists only here
  }
}
```

### Exhaustive checking with never

Make the compiler tell you when you forget a case:

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${String(value)}`);
}

switch (state.status) {
  case "idle": /* ... */ break;
  case "loading": /* ... */ break;
  case "success": /* ... */ break;
  case "error": /* ... */ break;
  default: assertNever(state);   // compile error if a new status is added and not handled
}
```

### as const and enums

```ts
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number];    // "admin" | "editor" | "viewer"

const STATUS = { Draft: "draft", Published: "published" } as const;
type PostStatus = (typeof STATUS)[keyof typeof STATUS];   // "draft" | "published"
```

TypeScript has an `enum` keyword, but it generates runtime code and has odd behaviors. Prefer literal unions or `as const` objects.

> [!note] React relevance
> Discriminated unions are how you type reducers (`useReducer` actions), component variants, and async UI state. You will use them constantly.

---

## 7. Generics

Generics are type parameters: a way to write code that works with many types while keeping type information.

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const n = first([1, 2, 3]);        // number | undefined
const s = first(["a", "b"]);       // string | undefined
```

### Generic interfaces and aliases

```ts
interface ApiResult<T> {
  data: T;
  fetchedAt: string;
}

// Matches Django REST Framework's default page-number pagination
interface Paginated<T> {
  count: number;
  next: string | null;
  previous: string | null;
  results: T[];
}

type PostPage = Paginated<Post>;
```

### Constraints

```ts
function getId<T extends { id: number }>(item: T): number {
  return item.id;
}

function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}
```

### Defaults

```ts
interface Response<T = unknown> { data: T }
```

### Generics you already use

| Type | Meaning |
|---|---|
| `Array<T>` / `T[]` | Array of T |
| `Promise<T>` | Promise resolving to T |
| `Map<K, V>`, `Set<T>` | Collections |
| `Record<K, V>` | Object with keys K and values V |
| `useState<T>` (React) | State holding T |

> [!warning] Generic arrow functions in .tsx files
> In a `.tsx` file, `<T>(x: T) => x` is parsed as a JSX tag. Write `<T,>(x: T) => x` or use a regular `function`. This only matters in React files.

---

## 8. Utility types and type operators

Built-in helpers that transform types. Learn these seven; look up the rest when needed.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  isStaff: boolean;
}

type UserPreview = Pick<User, "id" | "name">;                 // keep only these
type UserWithoutId = Omit<User, "id">;                         // remove these
type UserPatch = Partial<User>;                                // all fields optional (PATCH body)
type UserCreate = Omit<User, "id" | "isStaff">;                // POST body
type ReadonlyUser = Readonly<User>;
type UsersById = Record<number, User>;
type Fetched = Awaited<ReturnType<typeof fetchUser>>;          // unwrap a Promise return type
```

Type operators:

```ts
type UserKeys = keyof User;              // "id" | "name" | "email" | "isStaff"
type NameType = User["name"];            // string  (indexed access)

const config = { retries: 3, url: "/api" };
type Config = typeof config;             // { retries: number; url: string }
```

> [!tip] Django comparison
> `Omit<User, "id">` for create bodies and `Partial<User>` for PATCH bodies mirror how DRF serializers treat read-only fields and `partial=True`. Define one canonical model type and derive the rest instead of writing several near-identical interfaces.

---

## 9. Assertions, unknown, and escape hatches

### Type assertions

```ts
const input = document.querySelector("#name") as HTMLInputElement;
const data = JSON.parse(text) as User;
```

`as` tells the compiler "trust me". It does not check anything at runtime. If you are wrong, you get a runtime error far from the cause. Use it sparingly, and never to silence an error you do not understand.

### Non-null assertion

```ts
const el = document.getElementById("app")!;   // "I promise it is not null"
```

Same warning. Prefer an explicit check:

```ts
const el = document.getElementById("app");
if (!el) throw new Error("#app not found");
```

### satisfies

Checks a value against a type without widening it:

```ts
const routes = {
  home: "/",
  profile: "/profile",
} satisfies Record<string, string>;

routes.home;   // type is still the literal "/", not just string
```

### unknown for untrusted data

```ts
try {
  riskyCall();
} catch (error) {            // error is unknown under strict mode
  if (error instanceof Error) console.error(error.message);
}
```

---

## 10. Typing async code and API responses

```ts
async function getTodos(): Promise<Todo[]> {
  const response = await fetch("/api/todos/");
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();         // json() returns Promise<any>, so this compiles
}
```

> [!warning] Types are not validation
> `response.json()` returns `any`. Annotating the result as `Todo[]` tells the compiler to believe you; it does not verify the server really sent that shape. If the backend changes, you will not get a type error, you will get a runtime bug. Section 11 shows how to validate at the boundary.

### Mapping Django and DRF fields to TypeScript

| Django / DRF | JSON value | TypeScript |
|---|---|---|
| `CharField`, `TextField`, `SlugField`, `EmailField` | string | `string` |
| `IntegerField`, `FloatField` | number | `number` |
| `DecimalField` | string by default (`COERCE_DECIMAL_TO_STRING`) | `string` |
| `BooleanField` | boolean | `boolean` |
| `DateTimeField`, `DateField` | ISO 8601 string | `string` |
| `UUIDField` | string | `string` |
| `ForeignKey` (default serializer) | primary key | `number` |
| Nested serializer | object | `RelatedType` |
| `ManyToManyField` (default) | list of keys | `number[]` |
| `null=True` | value or `null` | `T \| null` |
| `choices` | one of the values | literal union |
| `FileField`, `ImageField` | URL string or `null` | `string \| null` |
| `JSONField` | any JSON | `unknown` |

Example:

```ts
interface Product {
  id: number;
  name: string;
  price: string;                       // DecimalField comes through as a string
  category: number;                    // foreign key id
  status: "draft" | "published";       // Django choices
  image: string | null;
  created_at: string;                  // ISO string, convert with new Date() when needed
}
```

Notes:

- DRF returns `snake_case` field names. Either keep them in your types, or convert at the API boundary. Do not mix styles silently.
- Later (Django integration stage) you can generate types from your backend schema with `drf-spectacular` plus `openapi-typescript`, so the types never drift.

### Typing the error shape

DRF returns `{ "field": ["message"] }` for 400 validation errors and `{ "detail": "..." }` for 401, 403, and 404.

```ts
type FieldErrors = Record<string, string[]>;
interface DetailError { detail: string }
```

---

## 11. Runtime validation with Zod

Zod lets you define a schema once and get both runtime validation and a TypeScript type from it. It plays the role Pydantic plays in Python.

```bash
npm install zod
```

```ts
import { z } from "zod";

const productSchema = z.object({
  id: z.number(),
  name: z.string(),
  price: z.string(),
  status: z.enum(["draft", "published"]),
  image: z.string().nullable(),
  created_at: z.string(),
});

type Product = z.infer<typeof productSchema>;   // type derived from the schema

const product = productSchema.parse(json);      // throws ZodError if the shape is wrong
const result = productSchema.safeParse(json);   // returns { success, data | error }
if (result.success) result.data;                // typed as Product
```

Lists and optional fields:

```ts
const productsSchema = z.array(productSchema);
const patchSchema = productSchema.partial();    // like Partial<T>
```

When to validate:

- Always validate data you do not control (third-party APIs).
- For your own Django API, validate in development or on critical paths, or rely on generated types. Zod is mandatory for forms (React Hook Form stage), where the same schema validates user input.

---

## 12. Typing the DOM, modules, and environment variables

### DOM

```ts
const input = document.querySelector<HTMLInputElement>("#username");
if (!input) throw new Error("Missing #username");
input.value;                       // typed as string

const form = document.querySelector<HTMLFormElement>("#form");
form?.addEventListener("submit", (event) => {
  event.preventDefault();          // event is inferred as SubmitEvent
  const data = new FormData(form);
});

const buttons = document.querySelectorAll<HTMLButtonElement>("button");
```

`querySelector` returns `Element | null`, so you must handle `null`. A small helper keeps this tidy (used in the project below).

### Importing types

```ts
import type { User } from "./types";          // erased entirely at build time
import { getUser, type GitHubRepo } from "./github";
```

With `verbatimModuleSyntax` enabled (the Vite default), you must use `import type` for type-only imports.

### Type packages

Libraries written in JavaScript need type definitions:

```bash
npm install -D @types/node
```

Most modern libraries (Zod, Axios, React Router, TanStack Query) ship their own types. React needs `@types/react` and `@types/react-dom`, which the Vite template installs.

### Environment variables

With `"types": ["vite/client"]` in `tsconfig.json`, `import.meta.env` is typed. To type your own variables, add `src/vite-env.d.ts`:

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Remember: all `VITE_` variables are public. Never store secrets in them.

---

## 13. tsconfig.json

`tsconfig.json` tells the compiler which files to check and how strictly. A good baseline for a Vite project:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "types": ["vite/client"],

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

Options worth understanding:

| Option | Why it matters |
|---|---|
| `strict` | Enables the strict family (`strictNullChecks`, `noImplicitAny`, and more). Always on. Without it TypeScript is much less useful. |
| `noUncheckedIndexedAccess` | `array[0]` becomes `T \| undefined`, forcing you to handle empty arrays. Slightly annoying, catches real bugs. |
| `target` / `lib` | Which JavaScript features and built-in types exist. `lib` must include `DOM` for browser code. |
| `module` / `moduleResolution: "bundler"` | Matches how Vite resolves imports. |
| `jsx: "react-jsx"` | Needed for React (`.tsx`) projects. |
| `noEmit` | Vite builds the code; `tsc` only checks. |
| `skipLibCheck` | Skips type checking inside `node_modules` declaration files. Faster and avoids unrelated errors. |
| `isolatedModules`, `verbatimModuleSyntax` | Keep files compatible with fast single-file transpilers such as Vite's. |
| `paths` + `baseUrl` | Import aliases such as `@/components/Button`. Must be mirrored in `vite.config.ts` as `resolve.alias`. |

The Vite React template splits configuration into `tsconfig.json` (references), `tsconfig.app.json` (browser code), and `tsconfig.node.json` (`vite.config.ts`). The options are the same as above; the split only separates browser and Node environments. Do not worry about it until you see it in React Stage 1.

Adding to `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "test": "vitest"
  }
}
```

---

## 14. Classes and enums (brief)

Classes work as in Stage 6, with optional access modifiers:

```ts
class ApiError extends Error {
  constructor(
    message: string,
    public readonly status: number,     // parameter property: declares and assigns the field
    public readonly data: unknown = null,
  ) {
    super(message);
    this.name = "ApiError";
  }
}
```

`private` and `protected` are compile-time only. For truly private fields, use `#field`. In React you will rarely write classes, so do not invest heavily here.

For `enum`, prefer literal unions or `as const` objects (Section 6).

---

## 15. TypeScript in React (preview)

You will go deeper in React Stages 1 to 3. This is only to show how the pieces connect.

```tsx
import { useState, type ReactNode } from "react";

interface ButtonProps {
  label: string;
  variant?: "primary" | "secondary";
  onClick: () => void;
  children?: ReactNode;
}

function Button({ label, variant = "primary", onClick }: ButtonProps) {
  return <button className={variant} onClick={onClick}>{label}</button>;
}

function Counter() {
  const [count, setCount] = useState(0);                       // inferred as number
  const [user, setUser] = useState<User | null>(null);         // explicit generic needed
  const [todos, setTodos] = useState<Todo[]>([]);              // empty array needs help

  function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    console.log(event.target.value);
  }

  return <Button label={`Clicked ${count}`} onClick={() => setCount(count + 1)} />;
}
```

Patterns to remember:

- Props are an interface or type. Destructure in the parameter list.
- `useState<T | null>(null)` when the initial value does not show the full type.
- Event types: `React.ChangeEvent<HTMLInputElement>`, `React.FormEvent<HTMLFormElement>`, `React.MouseEvent<HTMLButtonElement>`. Often you can write the handler inline and let inference do the work.
- `ReactNode` is the type for anything renderable (`children`).

---

## 16. Reading errors and common pitfalls

TypeScript error messages are long. Read the last line first; it usually states the actual mismatch.

| Message | Usual cause and fix |
|---|---|
| `Type 'X' is not assignable to type 'Y'` | Shape or literal mismatch. Hover both types and compare. |
| `'x' is possibly 'undefined'` / `'null'` | Add a check (`if (!x) return`) or use `?.` and `??`. |
| `Property 'p' does not exist on type 'T'` | Wrong type, missing narrowing, or a typo. |
| `Argument of type 'string' is not assignable to parameter of type '"a" \| "b"'` | A variable was widened to `string`. Use `as const` or annotate it as the union. |
| `Parameter 'x' implicitly has an 'any' type` | Add a parameter annotation. |
| `Object literal may only specify known properties` | Typo in a property name, or the type is missing a field. |

Pitfalls:

- `Object.keys(obj)` returns `string[]`, not `(keyof T)[]`. This is deliberate: objects may have extra keys at runtime.
- Types do not exist at runtime. You cannot write `if (x instanceof User)` for an interface, or loop over a type. Use a type guard or a schema.
- `JSON.parse` and `response.json()` return `any`. Treat them as `unknown`.
- Do not fight the compiler with `as any`. If something seems impossible to type, simplify the design or ask what the type should really express.
- An empty array literal in strict mode is `never[]` in some contexts. Annotate: `const items: Item[] = []`.

---

## 17. What to skip for now

These are real features but not needed to be productive. Learn them when a concrete problem demands it:

- Conditional types (`T extends U ? X : Y`) and `infer`
- Advanced mapped types and template literal types
- Function overloads
- Declaration merging, namespaces, and decorators
- Writing your own `.d.ts` files (beyond the env file)
- Variance, branded types, and type-level programming

---

## 18. Project: convert GitHub Explorer to TypeScript

Convert your Stage 6 GitHub Explorer into a strictly typed project. You will practice interfaces, generics, discriminated unions, Zod validation, typed DOM access, and `tsc` in the build.

### Steps

1. Create a branch: `git switch -c typescript-migration`.
2. Install dependencies:

```bash
npm install zod
npm install -D typescript typescript-eslint
```

3. Add the `tsconfig.json` from Section 13 and the `typecheck` script.
4. Rename files from `.js` to `.ts` one at a time (`git mv src/api.js src/api.ts`). Update the `<script>` tag in `index.html` to `/src/main.ts`.
5. Fix errors module by module, starting with the ones that have no dependencies (`utils`, `api`), and finishing with `main`.
6. Update the ESLint config (below) and run `npm run lint`, `npm run typecheck`, `npm test`.

### ESLint flat config with typescript-eslint

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";
import tseslint from "typescript-eslint";

export default tseslint.config(
  { ignores: ["dist"] },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  { languageOptions: { globals: globals.browser } },
);
```

If your installed version of typescript-eslint documents a newer helper for flat config, follow its docs; the idea is the same.

### src/utils.ts

```ts
export function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${String(value)}`);
}
```

### src/api.ts

A generic, typed version of the `request()` helper from Stage 6.

```ts
export type FieldErrors = Record<string, string[]>;

export class ApiError extends Error {
  readonly status: number;
  readonly data: unknown;

  constructor(message: string, status: number, data: unknown = null) {
    super(message);
    this.name = "ApiError";
    this.status = status;
    this.data = data;
  }

  /** DRF-style validation errors: { field: ["message", ...] } */
  get fieldErrors(): FieldErrors | null {
    if (this.status !== 400 || typeof this.data !== "object" || this.data === null) {
      return null;
    }
    return this.data as FieldErrors;
  }
}

type HttpMethod = "GET" | "POST" | "PUT" | "PATCH" | "DELETE";

interface RequestOptions {
  method?: HttpMethod;
  body?: unknown;
  signal?: AbortSignal;
  headers?: Record<string, string>;
}

function extractMessage(data: unknown, fallback: string): string {
  if (typeof data === "object" && data !== null && "detail" in data) {
    const { detail } = data as { detail: unknown };
    if (typeof detail === "string") return detail;
  }
  if (typeof data === "object" && data !== null && "message" in data) {
    const { message } = data as { message: unknown };
    if (typeof message === "string") return message;
  }
  return fallback;
}

export function createClient(baseUrl: string) {
  async function request<T>(path: string, options: RequestOptions = {}): Promise<T> {
    const { method = "GET", body, signal, headers } = options;
    const hasBody = body !== undefined;

    const response = await fetch(`${baseUrl}${path}`, {
      method,
      headers: {
        Accept: "application/json",
        ...(hasBody ? { "Content-Type": "application/json" } : {}),
        ...headers,
      },
      body: hasBody ? JSON.stringify(body) : undefined,
      signal,
    });

    if (response.status === 204) return undefined as T;

    const data: unknown = await response.json().catch(() => null);

    if (!response.ok) {
      throw new ApiError(extractMessage(data, response.statusText), response.status, data);
    }
    return data as T;   // trust boundary: validate with a schema where it matters
  }

  return {
    get: <T>(path: string, signal?: AbortSignal) => request<T>(path, { signal }),
    post: <T>(path: string, body: unknown, signal?: AbortSignal) =>
      request<T>(path, { method: "POST", body, signal }),
    patch: <T>(path: string, body: unknown, signal?: AbortSignal) =>
      request<T>(path, { method: "PATCH", body, signal }),
    delete: <T = void>(path: string, signal?: AbortSignal) =>
      request<T>(path, { method: "DELETE", signal }),
  };
}

export const api = createClient("https://api.github.com");
```

When you build the Django integration later, you will create a second client with `createClient(import.meta.env.VITE_API_URL)` and reuse everything else.

### src/github.ts

Schemas define the data once; types are derived from them.

```ts
import { z } from "zod";
import { api } from "./api";
import { assertNever } from "./utils";

const userSchema = z.object({
  login: z.string(),
  id: z.number(),
  avatar_url: z.string(),
  html_url: z.string(),
  name: z.string().nullable(),
  bio: z.string().nullable(),
  public_repos: z.number(),
  followers: z.number(),
  following: z.number(),
  created_at: z.string(),
});

const repoSchema = z.object({
  id: z.number(),
  name: z.string(),
  description: z.string().nullable(),
  html_url: z.string(),
  stargazers_count: z.number(),
  language: z.string().nullable(),
  fork: z.boolean(),
  updated_at: z.string(),
});

export type GitHubUser = z.infer<typeof userSchema>;
export type GitHubRepo = z.infer<typeof repoSchema>;
export type RepoSort = "updated" | "stars" | "name";

export async function getUser(username: string, signal?: AbortSignal): Promise<GitHubUser> {
  const data = await api.get<unknown>(`/users/${encodeURIComponent(username)}`, signal);
  return userSchema.parse(data);
}

export async function getRepos(username: string, signal?: AbortSignal): Promise<GitHubRepo[]> {
  const data = await api.get<unknown>(
    `/users/${encodeURIComponent(username)}/repos?per_page=100&sort=updated`,
    signal,
  );
  return z.array(repoSchema).parse(data);
}

export function sortRepos(repos: readonly GitHubRepo[], by: RepoSort): GitHubRepo[] {
  switch (by) {
    case "stars":
      return repos.toSorted((a, b) => b.stargazers_count - a.stargazers_count);
    case "name":
      return repos.toSorted((a, b) => a.name.localeCompare(b.name));
    case "updated":
      return repos.toSorted((a, b) => b.updated_at.localeCompare(a.updated_at));
    default:
      return assertNever(by);
  }
}
```

### src/state.ts

```ts
export type LoadState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };
```

### src/main.ts

Adapt the markup and rendering to your existing Stage 6 UI; the important parts are the typing patterns.

```ts
import { z } from "zod";
import { ApiError } from "./api";
import { getRepos, getUser, sortRepos, type GitHubRepo, type GitHubUser, type RepoSort } from "./github";
import type { LoadState } from "./state";
import { assertNever } from "./utils";

interface Profile {
  user: GitHubUser;
  repos: GitHubRepo[];
}

function must<T extends Element>(selector: string): T {
  const element = document.querySelector<T>(selector);
  if (!element) throw new Error(`Missing element: ${selector}`);
  return element;
}

const form = must<HTMLFormElement>("#search-form");
const input = must<HTMLInputElement>("#username");
const sortSelect = must<HTMLSelectElement>("#sort");
const output = must<HTMLElement>("#output");

let state: LoadState<Profile> = { status: "idle" };
let controller: AbortController | null = null;

function describeError(error: unknown): string {
  if (error instanceof ApiError) {
    if (error.status === 404) return "User not found.";
    if (error.status === 403) return "Rate limit reached. Try again later.";
    return `Request failed (${error.status}).`;
  }
  if (error instanceof z.ZodError) return "The API returned an unexpected response.";
  return "Network error. Check your connection.";
}

function renderProfile({ user, repos }: Profile): void {
  const sort = sortSelect.value as RepoSort;   // validated by the <option> values in HTML

  const heading = document.createElement("h2");
  heading.textContent = user.name ?? user.login;

  const bio = document.createElement("p");
  bio.textContent = user.bio ?? "No bio.";

  const list = document.createElement("ul");
  for (const repo of sortRepos(repos, sort)) {
    const item = document.createElement("li");
    item.textContent = `${repo.name} (${repo.stargazers_count} stars)`;
    list.append(item);
  }

  output.replaceChildren(heading, bio, list);
}

function render(current: LoadState<Profile>): void {
  switch (current.status) {
    case "idle":
      output.textContent = "Search for a GitHub user.";
      break;
    case "loading":
      output.textContent = "Loading...";
      break;
    case "error":
      output.textContent = current.message;
      break;
    case "success":
      renderProfile(current.data);
      break;
    default:
      assertNever(current);
  }
}

function setState(next: LoadState<Profile>): void {
  state = next;
  render(state);
}

form.addEventListener("submit", async (event) => {
  event.preventDefault();
  const username = input.value.trim();
  if (!username) return;

  controller?.abort();
  controller = new AbortController();
  const { signal } = controller;

  setState({ status: "loading" });
  try {
    const [user, repos] = await Promise.all([
      getUser(username, signal),
      getRepos(username, signal),
    ]);
    setState({ status: "success", data: { user, repos } });
  } catch (error) {
    if (signal.aborted) return;   // a newer search replaced this one
    setState({ status: "error", message: describeError(error) });
  }
});

sortSelect.addEventListener("change", () => {
  if (state.status === "success") render(state);
});

render(state);
```

### src/api.test.ts

```ts
import { afterEach, describe, expect, it, vi } from "vitest";
import { ApiError, createClient } from "./api";

afterEach(() => {
  vi.unstubAllGlobals();
});

describe("createClient", () => {
  it("returns parsed JSON", async () => {
    vi.stubGlobal(
      "fetch",
      vi.fn().mockResolvedValue(new Response(JSON.stringify({ id: 1 }), { status: 200 })),
    );
    const client = createClient("https://example.test");

    await expect(client.get<{ id: number }>("/items/1")).resolves.toEqual({ id: 1 });
  });

  it("throws ApiError with DRF field errors on 400", async () => {
    vi.stubGlobal(
      "fetch",
      vi.fn().mockResolvedValue(
        new Response(JSON.stringify({ email: ["Enter a valid email address."] }), { status: 400 }),
      ),
    );
    const client = createClient("https://example.test");

    const error = await client.post("/users/", { email: "x" }).catch((e: unknown) => e);

    expect(error).toBeInstanceOf(ApiError);
    expect((error as ApiError).fieldErrors).toEqual({ email: ["Enter a valid email address."] });
  });
});
```

### Stretch goals

- Add a `sortRepos` test for each sort option.
- Add a new sort option (for example `"forks"`) to the `RepoSort` union and watch the compiler point to every place that must change. Then fix them.
- Make `getUser` and `getRepos` share a generic `fetchValidated<S extends z.ZodType>(path: string, schema: S): Promise<z.infer<S>>` helper.
- Add a typed `localStorage` wrapper `loadJSON<T>(key: string, schema: z.ZodType<T>): T | null` for recent searches.
- Try changing `strict` to `false`, observe what stops being reported, then turn it back on.

---

## Practice

- Rewrite five of your earlier JavaScript exercises (from Functions or Data Structures) in TypeScript with `strict` on.
- Model a Django blog in types: `Post`, `Author`, `Comment`, `Paginated<Post>`, a `PostCreate` (using `Omit`), and a `PostPatch` (using `Partial`).
- Write a discriminated union `Action` for a todo reducer (`add`, `toggle`, `remove`, `clear`) and a `reduce(state, action)` function with an exhaustive `switch`.
- Write a generic `groupBy<T, K extends string | number>(items: T[], key: (item: T) => K): Record<K, T[]>`.
- Write a type guard `isApiError(value: unknown): value is { detail: string }` and use it in a `catch` block.
- Create a Zod schema for the JSONPlaceholder `/todos` endpoint, derive the type, and fetch and parse the data.
- Solve ten "easy" and "warm-up" challenges at github.com/type-challenges/type-challenges (optional, good for intuition).

## Key takeaways

- TypeScript is JavaScript plus compile-time types. Types are erased; they never exist at runtime.
- Turn on `"strict": true` and keep it on.
- Let inference work. Annotate function parameters, exported return types, and empty initial values.
- Prefer `unknown` over `any`, and narrow with `typeof`, `in`, `instanceof`, equality checks, and type guards.
- Use discriminated unions for state and actions, and `assertNever` to make the compiler enforce exhaustive handling.
- Use literal unions instead of enums; they map naturally to Django `choices`.
- Generics keep type information through reusable code: `Promise<T>`, `Paginated<T>`, `request<T>()`.
- Utility types (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Awaited`) let you derive types instead of duplicating them.
- `as` and `!` are promises to the compiler, not checks. Use them rarely.
- `response.json()` is `any`. Validate external data with Zod, or generate types from your backend schema.
- Run `tsc --noEmit` in your scripts and CI; Vite alone does not type check.

## Resources

- TypeScript Handbook: typescriptlang.org/docs/handbook/intro.html
- TypeScript for JavaScript Programmers: typescriptlang.org/docs/handbook/typescript-in-5-minutes.html
- TypeScript Playground: typescriptlang.org/play
- React and TypeScript guide: react.dev/learn/typescript
- Total TypeScript, free tutorials and tips by Matt Pocock: totaltypescript.com
- Effective TypeScript by Dan Vanderkam (book)
- Type Challenges: github.com/type-challenges/type-challenges
- Zod documentation: zod.dev
- typescript-eslint: typescript-eslint.io
- openapi-typescript (for generating types from a Django schema later): openapi-ts.dev
