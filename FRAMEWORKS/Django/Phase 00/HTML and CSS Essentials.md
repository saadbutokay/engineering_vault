> [!abstract] Goal
> Learn enough HTML and CSS to read, write, and debug Django templates with confidence. You do not need to become a frontend designer. You need to understand the document Django produces, build forms that submit correctly, and style pages well enough to ship a clean project.

---
## 1. The Big Picture: Three Languages of the Browser

| Language | Role | Analogy |
|---|---|---|
| **HTML** | Structure and meaning of content | The skeleton |
| **CSS** | Presentation and layout | The skin and clothes |
| **JavaScript** | Behavior and interactivity | The muscles |

Django templates generate **HTML**. CSS and JS are usually served as **static files** that the HTML links to.

```mermaid
flowchart LR
    A[Django view] --> B[Template + context]
    B --> C[HTML response]
    C --> D[Browser parses HTML]
    D --> E[Requests CSS, JS, images]
    E --> F[Rendered page]
```

> [!important] Django does not write HTML for you
> The Django Template Language (Phase 01) only inserts data into HTML you wrote. If you do not understand the HTML, you cannot debug the template.

---

## 2. HTML Fundamentals

**HTML (HyperText Markup Language)** describes a document as a tree of **elements**.

### Anatomy of an element

```html
<a href="/blog/" class="nav-link">Blog</a>
```

| Part | Example | Meaning |
|---|---|---|
| Opening tag | `<a ...>` | Starts the element |
| Attributes | `href="/blog/"`, `class="nav-link"` | Extra information, as `name="value"` |
| Content | `Blog` | What is inside |
| Closing tag | `</a>` | Ends the element |

**Void elements** have no content or closing tag: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`.

### Minimal HTML5 document

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My Blog</title>
    <link rel="stylesheet" href="/static/css/site.css">
</head>
<body>
    <h1>Hello, world</h1>
    <script src="/static/js/site.js" defer></script>
</body>
</html>
```

| Piece | Purpose |
|---|---|
| `<!DOCTYPE html>` | Tells the browser to use modern standards mode |
| `<html lang="en">` | Root element. `lang` helps accessibility and translation. |
| `<head>` | Metadata, not shown on the page |
| `<meta charset="utf-8">` | Character encoding (needed for non-ASCII text) |
| `<meta name="viewport" ...>` | Makes the page behave properly on mobile |
| `<title>` | Text in the browser tab and search results |
| `<link rel="stylesheet">` | Loads a CSS file |
| `<body>` | Everything visible |
| `<script defer>` | Loads JS without blocking the page |

### The DOM

The browser turns HTML into a tree called the **DOM (Document Object Model)**.

```mermaid
flowchart TD
    H[html] --> HD[head]
    H --> B[body]
    HD --> T[title]
    B --> H1[h1]
    B --> P[p]
    P --> A[a]
```

CSS selects nodes in this tree to style them. JavaScript reads and changes this tree.

### Block vs inline elements

| Type | Behavior | Examples |
|---|---|---|
| **Block** | Starts on a new line, takes full available width | `div`, `p`, `h1`-`h6`, `ul`, `section`, `form` |
| **Inline** | Flows within text, only as wide as its content | `span`, `a`, `strong`, `em`, `img`, `code` |

Block elements can contain inline elements. Do not put a block element inside an inline one (such as a `<div>` inside a `<span>`).

---

## 3. Core HTML Elements

### Text

```html
<h1>Main title (one per page)</h1>
<h2>Section heading</h2>
<h3>Subsection heading</h3>

<p>A paragraph with <strong>important</strong> and <em>emphasized</em> text.</p>
<p>Inline code looks like <code>print("hi")</code>.</p>

<blockquote>A quoted passage.</blockquote>
<pre><code>Preformatted
    code block</code></pre>

<hr>
<br>
```

- Use headings in order (`h1` → `h2` → `h3`), never skipping levels for styling reasons. Search engines and screen readers rely on the outline.
- `<strong>` and `<em>` carry meaning. Use CSS for purely visual bold or italic.

### Links

```html
<a href="/about/">Relative link (same site)</a>
<a href="https://example.com">Absolute link</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">New tab</a>
<a href="#comments">Jump to element with id="comments"</a>
<a href="mailto:me@example.com">Email me</a>
```

> [!tip] In Django, never hardcode URLs
> Use `{% url 'post-detail' post.pk %}` so links update automatically when you change a route.

### Lists

```html
<ul>                      <!-- unordered (bullets) -->
    <li>Apples</li>
    <li>Oranges</li>
</ul>

<ol>                      <!-- ordered (numbers) -->
    <li>First</li>
    <li>Second</li>
</ol>

<dl>                      <!-- description list -->
    <dt>HTTP</dt>
    <dd>A protocol for the web.</dd>
</dl>
```

Navigation menus are conventionally built as a `<ul>` of links inside a `<nav>`.

### Images

```html
<img src="/static/img/logo.png" alt="Company logo" width="200" height="80">
```

- `alt` is required. It describes the image for screen readers and is shown if the image fails to load.
- Set `width` and `height` to prevent the page from jumping as images load.
- For user-uploaded images, `src` will come from `{{ post.image.url }}`.

### Tables

Use tables for tabular data only, not for page layout.

```html
<table>
    <thead>
        <tr><th>Title</th><th>Author</th></tr>
    </thead>
    <tbody>
        <tr><td>Intro to Django</td><td>Ali</td></tr>
        <tr><td>HTTP in Depth</td><td>Sara</td></tr>
    </tbody>
</table>
```

### Generic containers

| Element | Type | Use |
|---|---|---|
| `<div>` | Block | Generic grouping when no semantic element fits |
| `<span>` | Inline | Generic wrapper for part of some text |

### Comments

```html
<!-- This is visible in "View Source". Do not put secrets here. -->
```

Django template comments are different and never reach the browser: `{# comment #}`.

### Entities (special characters)

| Write | Shows |
|---|---|
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&nbsp;` | non-breaking space |

> [!note] Django auto-escapes for you
> `{{ user_input }}` converts `<script>` into `&lt;script&gt;` automatically. This protects you from XSS. Only use `|safe` on content you fully trust.

---

## 4. Semantic HTML

Semantic elements describe what content **is**, not just how it looks. They help accessibility, SEO, and readability.

```html
<body>
    <header>
        <nav>
            <ul>
                <li><a href="/">Home</a></li>
                <li><a href="/blog/">Blog</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h1>Post title</h1>
            <p>Post content...</p>
            <section>
                <h2>Comments</h2>
            </section>
        </article>

        <aside>
            <h2>Related posts</h2>
        </aside>
    </main>

    <footer>
        <p>&copy; 2025 My Blog</p>
    </footer>
</body>
```

| Element | Meaning |
|---|---|
| `<header>` | Introductory content (site header, or an article's header) |
| `<nav>` | Major navigation links |
| `<main>` | The unique main content (one per page) |
| `<article>` | Self-contained piece (blog post, comment, product card) |
| `<section>` | A thematic group, usually with a heading |
| `<aside>` | Side content (sidebars, related links) |
| `<footer>` | Footer content |
| `<figure>` / `<figcaption>` | An image or diagram with a caption |
| `<time datetime="2025-01-15">` | A date or time in machine-readable form |

Prefer these over a pile of `<div>` elements. This is often called avoiding "div soup".

---

## 5. Attributes You Will Use Constantly

| Attribute | Purpose | Example |
|---|---|---|
| `id` | Unique identifier on the page | `<div id="sidebar">` |
| `class` | One or more reusable labels, used by CSS and JS | `<p class="note highlight">` |
| `href` | Link destination | `<a href="/">` |
| `src` | Resource source | `<img src="...">` |
| `alt` | Alternative text for images | `alt="Profile photo"` |
| `style` | Inline CSS (avoid in real projects) | `style="color: red"` |
| `title` | Tooltip text | `title="More info"` |
| `data-*` | Custom data for JS | `data-post-id="42"` |
| `hidden` | Hides the element | `<div hidden>` |
| `lang` | Language of the content | `lang="en"` |

Rules of thumb:
- `id` must be **unique** per page. `class` can repeat.
- Use `class` for styling. Reserve `id` for anchors, form labels, and JS hooks.

---

## 6. Forms: The Most Important Part for Django

Forms are how users send data to your server. Django's `forms` module generates and validates them, but you must understand the raw HTML underneath.

### A complete form

```html
<form action="/contact/" method="post">
    <input type="hidden" name="csrfmiddlewaretoken" value="abc123...">

    <label for="id_name">Name</label>
    <input type="text" id="id_name" name="name" required>

    <label for="id_email">Email</label>
    <input type="email" id="id_email" name="email" required>

    <label for="id_topic">Topic</label>
    <select id="id_topic" name="topic">
        <option value="support">Support</option>
        <option value="sales">Sales</option>
    </select>

    <label for="id_message">Message</label>
    <textarea id="id_message" name="message" rows="5"></textarea>

    <label>
        <input type="checkbox" name="subscribe" value="yes"> Subscribe to newsletter
    </label>

    <button type="submit">Send</button>
</form>
```

### The `<form>` element

| Attribute | Meaning |
|---|---|
| `action` | URL to send data to. Omit it to submit to the current URL. |
| `method` | `get` or `post` (the **only** two options in HTML forms) |
| `enctype` | How the body is encoded (see below) |

### Form `enctype` and what Django receives

| `enctype` | Content-Type sent | Use | Django reads from |
|---|---|---|---|
| (default) `application/x-www-form-urlencoded` | `a=1&b=2` | Normal forms | `request.POST` |
| `multipart/form-data` | Multipart body | **Forms with file uploads** | `request.POST` + `request.FILES` |

> [!warning] File uploads need two things
> The form must use `method="post"` **and** `enctype="multipart/form-data"`. If you forget the enctype, `request.FILES` will be empty and the upload will silently fail.

### The `name` attribute is what the server sees

The browser sends each field as `name=value`. The `name` is the key in `request.POST`.

```html
<input type="text" name="username">
```

```python
request.POST["username"]
```

An input with **no `name`** is not submitted at all. This is a very common bug.

### Input types

| Type | Purpose |
|---|---|
| `text` | Single line text |
| `email` | Email, with browser validation |
| `password` | Masked text |
| `number` | Numeric, supports `min`, `max`, `step` |
| `date`, `time`, `datetime-local` | Pickers |
| `checkbox` | On/off. Only sent if checked. |
| `radio` | One choice from a group (same `name`) |
| `file` | File upload |
| `hidden` | Not shown, but submitted (CSRF token, IDs) |
| `url`, `tel`, `search`, `color`, `range` | Specialized inputs |
| `submit` / `<button type="submit">` | Submit button |

Other form elements: `<textarea>`, `<select>` with `<option>`, `<fieldset>` with `<legend>`, and `<button>`.

### Labels and accessibility

Always connect a label to its input. Clicking the label focuses the input, and screen readers announce it.

```html
<!-- Option 1: for/id -->
<label for="id_email">Email</label>
<input id="id_email" name="email" type="email">

<!-- Option 2: wrapping -->
<label>Email <input name="email" type="email"></label>
```

Django's form fields generate IDs like `id_email` automatically, so `{{ form.email.id_for_label }}` works.

### Useful input attributes

| Attribute | Purpose |
|---|---|
| `required` | Browser blocks submission if empty |
| `placeholder` | Hint text (not a replacement for a label) |
| `value` | Initial value |
| `disabled` | Not editable and **not submitted** |
| `readonly` | Not editable but **is submitted** |
| `min`, `max`, `minlength`, `maxlength`, `pattern` | Constraints |
| `autocomplete` | Helps browsers and password managers |
| `autofocus` | Focus on page load |

> [!danger] Browser validation is not security
> `required`, `maxlength`, and `type="email"` are conveniences for honest users. Anyone can bypass them with DevTools or `curl`. **Always validate on the server** (Django forms do this).

### GET forms vs POST forms

```html
<!-- Search: GET, bookmarkable, shows in URL: /search/?q=django -->
<form action="/search/" method="get">
    <input type="search" name="q">
    <button>Search</button>
</form>

<!-- Create/modify data: POST, with CSRF token -->
<form method="post">
    {% csrf_token %}
    ...
</form>
```

### Django template version

```html
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

`{% csrf_token %}` renders the hidden `csrfmiddlewaretoken` input. Without it, every POST is rejected with **403**.

### Deleting and updating with HTML only

Browsers cannot send `PUT`, `PATCH`, or `DELETE` from a form. In classic Django, a delete button is a small POST form:

```html
<form action="{% url 'post-delete' post.pk %}" method="post">
    {% csrf_token %}
    <button type="submit">Delete</button>
</form>
```

---

## 7. CSS Fundamentals

**CSS (Cascading Style Sheets)** describes how HTML elements look and are laid out.

### Syntax

```css
selector {
    property: value;
    another-property: value;
}

p {
    color: #333;
    font-size: 1rem;
}
```

### Three ways to add CSS

| Method | Example | When to use |
|---|---|---|
| **External file** | `<link rel="stylesheet" href="site.css">` | **Almost always** |
| Internal | `<style> p { color: red; } </style>` in `<head>` | Quick experiments |
| Inline | `<p style="color: red">` | Avoid (hard to maintain, hard to override) |

---

## 8. Selectors

Selectors choose which elements a rule applies to.

| Selector | Example | Matches |
|---|---|---|
| Type | `p` | All `<p>` elements |
| Class | `.card` | Elements with `class="card"` |
| ID | `#sidebar` | The element with `id="sidebar"` |
| Universal | `*` | Everything |
| Group | `h1, h2, h3` | Any of these |
| Descendant | `nav a` | Any `<a>` anywhere inside `<nav>` |
| Child | `ul > li` | `<li>` that is a direct child of `<ul>` |
| Adjacent sibling | `h2 + p` | The `<p>` immediately after an `<h2>` |
| Attribute | `input[type="email"]` | Inputs with that attribute |
| Compound | `p.note` | `<p>` that also has class `note` |

### Pseudo-classes and pseudo-elements

```css
a:hover { color: red; }              /* mouse over */
a:focus { outline: 2px solid blue; } /* keyboard focus */
button:disabled { opacity: .5; }
li:first-child { font-weight: bold; }
li:nth-child(even) { background: #f5f5f5; }
input:invalid { border-color: red; }

p::first-line { font-weight: bold; }
.quote::before { content: "\201C"; } /* adds content before the element */
```

Single colon (`:`) is a **state** of an element. Double colon (`::`) is a **part** of an element.

### Specificity and the cascade

When multiple rules target the same element, the browser decides the winner by:

1. **Importance**: `!important` wins (avoid using it)
2. **Specificity**: more specific selectors win
3. **Source order**: if tied, the **last** rule wins

Specificity roughly, from weakest to strongest:

| Selector kind | Weight |
|---|---|
| Type (`p`) | Lowest |
| Class, attribute, pseudo-class (`.card`, `[type=text]`, `:hover`) | Medium |
| ID (`#sidebar`) | High |
| Inline `style=""` | Higher still |

```css
p { color: black; }          /* weakest */
.note { color: blue; }       /* beats p */
p.note { color: green; }     /* beats .note (class + type) */
#intro { color: red; }       /* beats all of the above */
```

> [!tip] Keep specificity low
> Style with **classes**, not IDs, and avoid `!important`. This keeps CSS predictable and easy to override.

### Inheritance

Some properties (such as `color`, `font-family`, `line-height`) are **inherited** by child elements. Others (such as `border`, `margin`, `padding`, `background`) are not.

```css
body { font-family: system-ui, sans-serif; color: #222; }
/* every element inside body now uses these, unless overridden */
```

---

## 9. The Box Model

Every element is a rectangular box made of four layers.

```
+---------------------------------------+
|               margin                  |
|   +-------------------------------+   |
|   |            border             |   |
|   |   +-----------------------+   |   |
|   |   |        padding        |   |   |
|   |   |   +---------------+   |   |
|   |   |   |    content    |   |   |
|   |   |   +---------------+   |   |
|   |   +-----------------------+   |   |
|   +-------------------------------+   |
+---------------------------------------+
```

| Layer | Purpose |
|---|---|
| **Content** | The text or image itself |
| **Padding** | Space **inside** the border, around the content |
| **Border** | The line around the padding |
| **Margin** | Space **outside** the border, between elements |

```css
.card {
    width: 300px;
    padding: 16px;                 /* all sides */
    border: 1px solid #ddd;
    margin: 0 auto 24px;           /* top 0, left/right auto (centers), bottom 24px */
}
```

Shorthand order for `margin` and `padding`:
- 1 value: all sides
- 2 values: `vertical horizontal`
- 3 values: `top horizontal bottom`
- 4 values: `top right bottom left` (clockwise)

### `box-sizing`

By default, `width` applies to the **content only**, so padding and border are added on top, which is confusing. Fix it globally:

```css
*, *::before, *::after {
    box-sizing: border-box;   /* width now includes padding and border */
}
```

Almost every modern project starts with this rule.

> [!note] Margin collapsing
> Vertical margins between adjacent block elements **collapse** into the larger one rather than adding up. Horizontal margins do not collapse.

---

## 10. Units, Colors, and Typography

### Units

| Unit | Relative to | Use |
|---|---|---|
| `px` | Fixed pixel | Borders, small details |
| `rem` | Root font size (usually 16px) | **Font sizes, spacing** (respects user settings) |
| `em` | Parent's font size | Component-relative spacing |
| `%` | Parent's size | Fluid widths |
| `vw`, `vh` | 1% of viewport width/height | Full-screen sections |
| `fr` | Fraction of free space | CSS Grid |
| `ch` | Width of the "0" character | `max-width: 65ch` for readable text |

### Colors

```css
color: red;                      /* named */
color: #1a73e8;                  /* hex */
color: rgb(26 115 232);          /* RGB */
color: rgb(26 115 232 / 0.5);    /* with transparency */
color: hsl(217 80% 51%);         /* hue, saturation, lightness */
```

### Typography

```css
body {
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    font-size: 1rem;
    line-height: 1.6;          /* unitless, relative to font size */
}

h1 {
    font-size: 2rem;
    font-weight: 700;
    text-align: center;
}

a { text-decoration: none; }
p { max-width: 65ch; }          /* readable line length */
```

`font-family` is a fallback list. The browser uses the first font available.

### Backgrounds and borders

```css
.hero {
    background-color: #f0f4ff;
    background-image: url("/static/img/hero.jpg");
    background-size: cover;
    background-position: center;
}

.button {
    border: 1px solid #1a73e8;
    border-radius: 6px;          /* rounded corners; 50% makes a circle */
    box-shadow: 0 2px 6px rgb(0 0 0 / 0.15);
}
```

---

## 11. Layout

### `display`

| Value | Behavior |
|---|---|
| `block` | Full width, new line |
| `inline` | Flows in text; width/height/vertical margin ignored |
| `inline-block` | Flows in text but accepts width/height |
| `none` | Removed from layout entirely |
| `flex` | Flexbox container |
| `grid` | Grid container |

### Positioning

| `position` | Behavior |
|---|---|
| `static` | Default, normal flow |
| `relative` | Normal flow, but can be nudged; becomes the anchor for absolute children |
| `absolute` | Removed from flow, positioned relative to the nearest positioned ancestor |
| `fixed` | Positioned relative to the viewport (stays when scrolling) |
| `sticky` | Normal flow until a scroll threshold, then sticks |

```css
.navbar { position: sticky; top: 0; z-index: 100; }
.badge  { position: absolute; top: 4px; right: 4px; }
```

### Flexbox: one-dimensional layout (row or column)

Use flexbox for navbars, button groups, centering, and card rows.

```css
.navbar {
    display: flex;
    justify-content: space-between;   /* main axis (horizontal by default) */
    align-items: center;              /* cross axis (vertical by default) */
    gap: 1rem;
}
```

| Property (on container) | Purpose |
|---|---|
| `flex-direction` | `row` (default) or `column` |
| `justify-content` | Align along the main axis: `flex-start`, `center`, `space-between`, `space-around` |
| `align-items` | Align along the cross axis: `stretch`, `center`, `flex-start` |
| `flex-wrap` | `nowrap` (default) or `wrap` |
| `gap` | Space between items |

| Property (on item) | Purpose |
|---|---|
| `flex: 1` | Grow to fill available space |
| `align-self` | Override alignment for one item |
| `order` | Change visual order |

The classic "center anything" recipe:

```css
.center {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

### Grid: two-dimensional layout (rows and columns)

Use grid for page layouts and card galleries.

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);   /* three equal columns */
    gap: 1rem;
}

/* Responsive without media queries: as many 250px+ columns as fit */
.gallery-auto {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}
```

Page layout example:

```css
.layout {
    display: grid;
    grid-template-columns: 250px 1fr;     /* sidebar + content */
    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}
```

> [!tip] Flexbox or grid?
> - **Flexbox**: content-driven, one direction (a row of items, a navbar).
> - **Grid**: layout-driven, two directions (page structure, card grids).
> They combine well. Use grid for the page and flexbox inside the components.

### Overflow

```css
.box { overflow: auto; }     /* scrollbars when content is too big */
.box { overflow: hidden; }   /* clip the excess */
```

---

## 12. Responsive Design

Your site must work on phones, tablets, and desktops.

### Requirements

1. The viewport meta tag in `<head>`:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1">
   ```
2. Flexible widths (`%`, `fr`, `max-width`) instead of fixed pixel layouts.
3. **Media queries** to adapt at breakpoints.

```css
/* Mobile-first: base styles are for small screens */
.container { padding: 1rem; }
.cards { display: grid; gap: 1rem; grid-template-columns: 1fr; }

/* Tablet and up */
@media (min-width: 768px) {
    .cards { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .container { max-width: 1100px; margin: 0 auto; }
    .cards { grid-template-columns: repeat(3, 1fr); }
}
```

**Mobile-first** (start small, add `min-width` queries) is the recommended approach.

### Responsive images

```css
img { max-width: 100%; height: auto; }
```

---

## 13. CSS Variables and Organization

### Custom properties

```css
:root {
    --color-primary: #1a73e8;
    --color-text: #222;
    --radius: 6px;
    --space: 1rem;
}

.button {
    background: var(--color-primary);
    border-radius: var(--radius);
    padding: calc(var(--space) / 2) var(--space);
}
```

Change a variable in one place and the whole site updates. This also makes dark mode easy.

### Transitions

```css
.button { transition: background-color 0.2s ease; }
.button:hover { background-color: #1557b0; }
```

### Typical stylesheet structure

```css
/* 1. Reset / base */
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; line-height: 1.6; }
img { max-width: 100%; height: auto; }

/* 2. Variables */
:root { --color-primary: #1a73e8; }

/* 3. Layout */
.container { max-width: 1100px; margin: 0 auto; padding: 0 1rem; }

/* 4. Components */
.card { ... }
.button { ... }

/* 5. Utilities */
.text-center { text-align: center; }
```

### Naming conventions

Pick one and stay consistent. A popular one is **BEM** (Block, Element, Modifier):

```css
.card { }
.card__title { }          /* element inside the card */
.card--featured { }       /* variation of the card */
```

---

## 14. CSS Frameworks

You do not have to write all CSS from scratch.

| Framework | Style | Notes |
|---|---|---|
| **Bootstrap** | Ready-made components (navbar, cards, modals, grid) | Fastest way to get a decent-looking Django app. Works with a CDN link. |
| **Tailwind CSS** | Utility classes (`flex p-4 text-lg`) written in the HTML | Very popular, needs a build step or the standalone CLI. Works well with `django-tailwind`. |
| **Pico.css, Bulma, Simple.css** | Lightweight alternatives | Great for small projects |

Recommendation for learning: write plain CSS for your first mini project so you understand what frameworks do. Then use Bootstrap or Tailwind for later projects.

Using Bootstrap via CDN in a template:

```html
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
```

---

## 15. HTML and CSS in Django Templates

### Loading static files

Put files in `static/` and reference them with the `static` tag. Never hardcode `/static/...`.

```
myproject/
├── static/
│   ├── css/site.css
│   ├── js/site.js
│   └── img/logo.png
└── templates/
    └── base.html
```

```html
{% load static %}
<link rel="stylesheet" href="{% static 'css/site.css' %}">
<img src="{% static 'img/logo.png' %}" alt="Logo">
```

The `static` tag produces the right URL for dev, production, and CDN setups.

### Template inheritance: a base layout

`templates/base.html`:

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}My Site{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/site.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        <nav>
            <a href="{% url 'home' %}">Home</a>
            <a href="{% url 'post-list' %}">Blog</a>
        </nav>
    </header>

    <main class="container">
        {% block content %}{% endblock %}
    </main>

    <footer>
        <p>&copy; 2025 My Site</p>
    </footer>

    <script src="{% static 'js/site.js' %}" defer></script>
</body>
</html>
```

`templates/blog/post_list.html`:

```html
{% extends "base.html" %}

{% block title %}Blog{% endblock %}

{% block content %}
    <h1>Latest posts</h1>
    <div class="cards">
        {% for post in posts %}
            <article class="card">
                <h2><a href="{% url 'post-detail' post.pk %}">{{ post.title }}</a></h2>
                <p>{{ post.summary }}</p>
                <time datetime="{{ post.created|date:'Y-m-d' }}">
                    {{ post.created|date:"M d, Y" }}
                </time>
            </article>
        {% empty %}
            <p>No posts yet.</p>
        {% endfor %}
    </div>
{% endblock %}
```

This is where HTML, CSS, and Django meet: you write the structure once in `base.html`, and each page fills in the blocks.

---

## 16. Accessibility Basics

Accessible sites work for people using screen readers, keyboards, or zoom, and are generally better for everyone.

- Use semantic elements (`nav`, `main`, `button`) instead of styled `div` elements.
- Always provide `alt` text for meaningful images (use `alt=""` for purely decorative ones).
- Connect every input to a `<label>`.
- Keep enough **color contrast** between text and background.
- Make everything usable with a keyboard (Tab, Enter). Never remove focus outlines without a replacement.
- Use a `<button>` for actions and an `<a>` for navigation. Do not make a `<div>` clickable.
- Set the `lang` attribute on `<html>`.

---

## 17. Debugging with Browser DevTools

| Tool | What it does |
|---|---|
| **Elements / Inspector** | Shows the live DOM and the CSS applied to each element. You can edit both live. |
| **Computed** tab | Shows final values after the cascade, plus a box model diagram |
| **Styles** pane | Shows which rules apply, in priority order, with overridden rules crossed out |
| **Device toolbar** (Ctrl/Cmd + Shift + M) | Simulates phone and tablet screens |
| **Console** | JavaScript errors and logs |
| **Network** | Did the CSS file load, or did it return a 404? |

When styles are not applying, check in this order:
1. Network tab: did the CSS file load (status 200)?
2. Elements tab: is the class actually on the element?
3. Styles pane: is your rule crossed out by a more specific one?
4. Did you hard-refresh (Ctrl/Cmd + Shift + R) to bypass the cache?

---

## 18. Common Mistakes

- Forgetting `name` on form inputs, so the data never reaches Django
- Forgetting `{% csrf_token %}` in a POST form (causes 403)
- Forgetting `enctype="multipart/form-data"` on file upload forms
- Using GET forms for actions that change data
- Relying on browser validation instead of server validation
- Hardcoding `/static/...` or URLs instead of `{% static %}` and `{% url %}`
- Using `<div>` and `<span>` for everything instead of semantic elements
- Skipping the viewport meta tag, so the site looks tiny on phones
- Using duplicate `id` values on the same page
- Using IDs and `!important` to fight specificity
- Not setting `box-sizing: border-box`
- Using HTML tables for page layout
- Missing `alt` text on images
- Changing static files and not seeing updates because of browser caching
- Mixing up `{# Django comment #}` with `<!-- HTML comment -->` (the latter is visible in the page source)

---

## 19. Practice Exercises

### A. HTML

- Hand-write a complete HTML page for a personal profile using `header`, `nav`, `main`, `article`, `aside`, and `footer`. Do not use CSS yet.
- Build a table of your favorite books (title, author, year) with `thead` and `tbody`.
- Build a registration form with text, email, password, a select, radio buttons, a checkbox, a textarea, and a submit button. Give every input a label and a `name`.
- Submit that form with `method="get"` to `https://httpbin.org/get` and look at the URL. Then change it to `post` and `https://httpbin.org/post` and compare how the data is sent.
- Remove a `name` attribute from one input and observe that its value disappears from the submission.

### B. CSS

- Style your profile page with an external stylesheet. Use a font stack, colors from CSS variables, and a readable line length.
- Use the DevTools to inspect the box model of a card. Change margin, padding, and border live.
- Build a navbar with flexbox: logo on the left, links on the right, vertically centered.
- Build a card gallery with grid using `repeat(auto-fit, minmax(250px, 1fr))`.
- Make your page responsive: single column on mobile, two columns at 768px, three at 1024px.
- Intentionally write conflicting rules (type, class, ID) and predict which wins before checking.
- Add a hover and focus state to buttons and links.

### C. Combine with Django

- Create `static/css/site.css` and a `templates/base.html` with `{% block content %}`. Create two pages that extend it.
- Link the stylesheet using `{% load static %}` and `{% static %}`. Confirm it loads in the Network tab.
- Build a contact form template with `{% csrf_token %}`. In the view, print `request.POST` to see exactly what the browser sent.
- Remove `{% csrf_token %}` and confirm you get a 403.
- Add a file input, first without `enctype`, and print `request.FILES`. Then fix it.
- Try Bootstrap via CDN on one of your pages and compare with your hand-written CSS.

---

## 20. Resources

- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) (HTML, CSS, and accessibility modules)
- [MDN: HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [MDN: CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [CSS Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [CSS Tricks: A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Froggy](https://flexboxfroggy.com) and [Grid Garden](https://cssgridgarden.com): games to practice layout
- [web.dev Learn HTML / Learn CSS](https://web.dev/learn)
- Django docs: *Templates*, *Managing static files*, *Working with forms*
- [Bootstrap docs](https://getbootstrap.com/docs/5.3/) and [Tailwind docs](https://tailwindcss.com/docs)

---

## Summary

> [!success] Key takeaways
> 1. **HTML** gives structure, **CSS** gives presentation, **JS** gives behavior. Django templates output HTML.
> 2. Use **semantic elements** (`header`, `nav`, `main`, `article`, `footer`) and always include the viewport meta tag.
> 3. **Forms** are how data reaches Django. Inputs need a `name`, POST forms need `{% csrf_token %}`, and file uploads need `enctype="multipart/form-data"`.
> 4. Browser validation is a convenience only. **Validate on the server.**
> 5. CSS selectors target elements. The **cascade** resolves conflicts by importance, specificity, then order. Prefer classes and keep specificity low.
> 6. Everything is a **box**: content, padding, border, margin. Set `box-sizing: border-box` globally.
> 7. Use **flexbox** for one-dimensional layouts and **grid** for two-dimensional layouts. Design **mobile-first** with media queries.
> 8. In Django, use `{% static %}` and `{% url %}`, never hardcoded paths, and build pages from a `base.html` with blocks.
