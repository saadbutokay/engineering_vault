> [!abstract] Goal
> Write Django templates confidently: output variables, use filters and tags, loop and branch, reuse layout with `{% extends %}` and `{% include %}`, understand auto-escaping, add data to every page with context processors, and extend the language with your own tags and filters.

Templates are the presentation layer of MVT. The **Django Template Language (DTL)** is deliberately small: it can display data and make simple decisions, but it is not full Python. That limit keeps business logic in views and models, where it can be tested.

---
## 1. What a Template Is

A template is a text file (usually HTML) containing static text plus special syntax that Django replaces with real values. The view supplies a **context** dictionary, and Django renders the template with it.

```mermaid
flowchart LR
    V["View<br/>builds context dict"] --> R["render(request, 'blog/post_list.html', context)"]
    R --> L["Template loader<br/>finds the file"]
    L --> E["Template engine<br/>parses and fills in"]
    E --> H["HTML string"]
    H --> Resp["HttpResponse"]
```

```python
# view
def post_list(request):
    return render(request, "blog/post_list.html", {"posts": POSTS, "title": "Latest"})
```

```html
<!-- template -->
<h1>{{ title }}</h1>
```

### 1.1 The four kinds of syntax

| Syntax | Name | Purpose | Example |
|---|---|---|---|
| `{{ ... }}` | Variable | Output a value | `{{ post.title }}` |
| `{% ... %}` | Tag | Logic, control flow, loading things | `{% if user.is_authenticated %}` |
| `{{ value\|filter }}` | Filter | Transform a value for display | `{{ name\|upper }}` |
| `{# ... #}` | Comment | Ignored, not sent to the browser | `{# TODO #}` |

### 1.2 Where Django looks for templates

Controlled by the `TEMPLATES` setting:

1. Folders in `DIRS` (for example `BASE_DIR / "templates"`), in order.
2. If `APP_DIRS` is `True`, each installed app's `templates/` folder, in `INSTALLED_APPS` order.

Namespace app templates (`blog/templates/blog/post_list.html`) so two apps never shadow each other. Since Django 4.1 the cached template loader is enabled even with `DEBUG = True`, and Django's autoreloader picks up template edits, so you normally do not need to restart the server when editing HTML.

---

## 2. Variables

```html
<p>{{ title }}</p>
<p>{{ post.title }}</p>
<p>{{ post.author.username }}</p>
<p>{{ prices.0 }}</p>
<p>{{ config.site_name }}</p>
```

### 2.1 The dot lookup

For `{{ foo.bar }}`, Django tries, in this order:

1. **Dictionary lookup**: `foo["bar"]`
2. **Attribute lookup**: `foo.bar`
3. **List-index lookup**: `foo[bar]` (so `{{ items.0 }}` is `items[0]`)

If the result is **callable**, Django calls it **with no arguments** and uses the return value.

```python
context = {
    "post": {"title": "Hi", "tags": ["python", "django"]},
    "user": request.user,
}
```

```html
{{ post.title }}          {# dict key #}
{{ post.tags.0 }}         {# python #}
{{ post.tags|length }}    {# 2 #}
{{ user.get_full_name }}  {# method call, no parentheses, no arguments #}
```

> [!important] You cannot pass arguments to a method
> `{{ user.has_perm("blog.add_post") }}` is not valid. Compute the value in the view, expose it through a property, or write a custom filter or tag.

### 2.2 Things the lookup will not do

- Names starting with an underscore (`_private`) are not accessible.
- A method with `alters_data = True` is never called from a template (Django marks `delete()` and `save()` this way for safety).
- A callable with `do_not_call_in_templates = True` is returned as is instead of being called.

### 2.3 Missing variables

If any step of a lookup fails, Django does **not** raise an error. It outputs an empty string (the `string_if_invalid` option, empty by default). Inside `{% if %}` a missing variable is treated as `False`.

```html
<p>Hello {{ nme }}</p>      {# typo: renders "Hello " silently #}
```

> [!warning]
> Silent failure makes typos hard to spot. When a value does not appear, check the context key spelling first, then use the debugging tools from section 14.

### 2.4 Default values

```html
{{ user.nickname|default:"Anonymous" }}
{{ post.subtitle|default_if_none:"" }}
```

`default` replaces any falsy value (`""`, `0`, `None`, empty list). `default_if_none` replaces only `None`.

---

## 3. Auto-Escaping (Security)

Django escapes the characters `< > ' " &` in every `{{ }}` output by default.

```python
context = {"comment": "<script>alert('hacked')</script>"}
```

```html
{{ comment }}
<!-- sent to the browser as: &lt;script&gt;alert(&#x27;hacked&#x27;)&lt;/script&gt; -->
```

The browser shows the text literally, and the script never runs. This is Django's main protection against **XSS** (cross-site scripting).

### 3.1 Turning escaping off (carefully)

```html
{{ value|safe }}                        {# mark this one value as trusted HTML #}

{% autoescape off %}
  {{ value }}                           {# everything in this block is unescaped #}
{% endautoescape %}
```

```python
from django.utils.safestring import mark_safe
from django.utils.html import format_html

mark_safe("<b>trusted</b>")                                   # you vouch for the string
format_html("<a href='{}'>{}</a>", url, text)                  # escapes the arguments, safe result
```

> [!danger]
> Use `|safe` and `mark_safe` **only** on HTML you wrote or sanitized yourself. Applying them to user input (comments, profile bios, titles) lets attackers inject scripts. When you must build HTML in Python, prefer `format_html()`, which escapes the inserted values.

| Situation | Do |
|---|---|
| Showing user text | `{{ text }}` (default escaping) |
| Showing user text with line breaks | `{{ text\|linebreaks }}` (still escaped) |
| Rich text from a trusted editor | Sanitize first (for example with the `nh3` or `bleach` library), then `\|safe` |
| Passing data to JavaScript | `{{ data\|json_script:"my-data" }}` (section 4.3) |

---

## 4. Filters

A filter transforms a value: `{{ value|filter }}` or `{{ value|filter:argument }}`. Filters can be **chained**, left to right.

```html
{{ post.title|lower }}
{{ post.body|truncatewords:30 }}
{{ post.title|lower|capfirst|truncatechars:40 }}
{{ items|join:", " }}
```

Rules:

- No spaces around the `|` or the `:`.
- A filter takes **at most one** argument.
- Text arguments are quoted (`default:"N/A"`), variables are not (`default:fallback`).

### 4.1 Commonly used filters

| Filter | Example | Result |
|---|---|---|
| `lower`, `upper`, `title`, `capfirst` | `{{ "hello world"\|title }}` | `Hello World` |
| `length` | `{{ posts\|length }}` | Number of items or characters |
| `default` | `{{ x\|default:"none" }}` | Fallback for falsy values |
| `default_if_none` | `{{ x\|default_if_none:"-" }}` | Fallback for `None` only |
| `truncatechars` | `{{ text\|truncatechars:50 }}` | Cut at 50 chars, adds an ellipsis |
| `truncatewords` | `{{ text\|truncatewords:20 }}` | Cut after 20 words |
| `wordcount` | `{{ text\|wordcount }}` | Number of words |
| `slugify` | `{{ "Hello World!"\|slugify }}` | `hello-world` |
| `cut` | `{{ "a b c"\|cut:" " }}` | `abc` |
| `add` | `{{ n\|add:5 }}` | `n + 5` (works on numbers; strings and lists concatenate) |
| `floatformat` | `{{ 3.14159\|floatformat:2 }}` | `3.14` |
| `pluralize` | `{{ n }} item{{ n\|pluralize }}` | Adds `s` unless n is 1. Also `pluralize:"y,ies"` |
| `yesno` | `{{ flag\|yesno:"Yes,No,Unknown" }}` | Maps True, False, None |
| `join` | `{{ tags\|join:", " }}` | `python, django` |
| `first`, `last` | `{{ tags\|first }}` | First or last item |
| `slice` | `{{ items\|slice:":3" }}` | First three (Python slice syntax) |
| `dictsort` | `{{ people\|dictsort:"age" }}` | Sort a list of dicts by key |
| `filesizeformat` | `{{ 123456\|filesizeformat }}` | `120.6 KB` |
| `linebreaks` | `{{ text\|linebreaks }}` | Newlines become `<p>` and `<br>` |
| `linebreaksbr` | `{{ text\|linebreaksbr }}` | Newlines become `<br>` |
| `urlize` | `{{ text\|urlize }}` | Turns URLs into clickable links |
| `urlencode` | `{{ q\|urlencode }}` | Safe for a query string |
| `striptags` | `{{ html\|striptags }}` | Removes HTML tags |
| `escape` | `{{ x\|escape }}` | Explicit escaping |
| `safe` | `{{ x\|safe }}` | Skip escaping (dangerous) |
| `pprint` | `{{ obj\|pprint }}` | Debug print of any object |
| `json_script` | `{{ data\|json_script:"id" }}` | Safe JSON inside a script tag |

### 4.2 Dates and times

```html
{{ post.created_at|date:"d M Y" }}          {# 05 Mar 2025 #}
{{ post.created_at|date:"Y-m-d H:i" }}      {# 2025-03-05 14:30 #}
{{ post.created_at|date:"DATE_FORMAT" }}    {# format from your locale settings #}
{{ post.created_at|time:"H:i" }}
{{ post.created_at|timesince }}             {# "3 days, 4 hours" #}
{{ event.starts_at|timeuntil }}
```

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `d` | Day, two digits (`05`) | `H` | Hour, 24h (`14`) |
| `j` | Day, no padding (`5`) | `h` | Hour, 12h (`02`) |
| `D` | Weekday short (`Wed`) | `i` | Minutes (`30`) |
| `l` | Weekday full (`Wednesday`) | `s` | Seconds |
| `m` | Month, two digits (`03`) | `A` | `AM` or `PM` |
| `M` | Month short (`Mar`) | `Y` | Year, four digits |
| `F` | Month full (`March`) | `y` | Year, two digits |

When `USE_TZ = True`, aware datetimes are converted to the current time zone automatically when displayed.

### 4.3 Passing data to JavaScript safely

```python
context = {"chart_data": {"labels": ["Mon", "Tue"], "values": [3, 7]}}
```

```html
{{ chart_data|json_script:"chart-data" }}

<script>
  const chart = JSON.parse(document.getElementById("chart-data").textContent);
  console.log(chart.values);
</script>
```

`json_script` escapes characters that could break out of the script tag, so it is safe for any data. Writing `var x = {{ data }};` directly is fragile and risky.

---

## 5. Tags

### 5.1 `{% if %}`

```html
{% if user.is_authenticated %}
  <p>Hello {{ user.username }}</p>
{% elif user.is_anonymous and show_signup %}
  <a href="{% url 'signup' %}">Sign up</a>
{% else %}
  <a href="{% url 'login' %}">Log in</a>
{% endif %}
```

Supported operators:

| Kind | Operators |
|---|---|
| Boolean | `and`, `or`, `not` |
| Comparison | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| Membership | `in`, `not in` |
| Identity | `is`, `is not` |

```html
{% if posts|length > 5 %}...{% endif %}
{% if "python" in post.tags %}...{% endif %}
{% if post.subtitle is not None %}...{% endif %}
{% if not posts %}No posts{% endif %}
```

> [!warning] Limits of `{% if %}`
> - Parentheses are **not** supported. When `and` and `or` are mixed, `and` binds tighter. If logic gets complicated, compute a boolean in the view.
> - Chained comparisons such as `1 < x < 10` are not supported.
> - Filters are allowed in conditions (`posts|length > 5`), but you cannot call methods with arguments.

### 5.2 `{% for %}`

```html
<ul>
  {% for post in posts %}
    <li>{{ forloop.counter }}. {{ post.title }}</li>
  {% empty %}
    <li>No posts yet.</li>
  {% endfor %}
</ul>
```

`{% empty %}` runs when the list is empty or missing.

| Variable | Meaning |
|---|---|
| `forloop.counter` | Current iteration, starting at 1 |
| `forloop.counter0` | Current iteration, starting at 0 |
| `forloop.revcounter` | Iterations remaining, ending at 1 |
| `forloop.revcounter0` | Iterations remaining, ending at 0 |
| `forloop.first` | `True` on the first iteration |
| `forloop.last` | `True` on the last iteration |
| `forloop.parentloop` | The enclosing loop's `forloop` (nested loops) |

```html
{% for tag in post.tags %}{{ tag }}{% if not forloop.last %}, {% endif %}{% endfor %}

{% for key, value in settings_dict.items %}
  <dt>{{ key }}</dt><dd>{{ value }}</dd>
{% endfor %}

{% for post in posts reversed %}...{% endfor %}
```

There is **no** `break` or `continue` in the template language. Filter the data in the view instead (or use `{% if %}` inside the loop).

Alternate row styles with `cycle`:

```html
{% for post in posts %}
  <tr class="{% cycle 'odd' 'even' %}">...</tr>
{% endfor %}
```

### 5.3 `{% with %}`

Cache a value (especially an expensive lookup) under a short name:

```html
{% with total=posts|length author=post.author.get_full_name %}
  <p>{{ total }} posts by {{ author }}</p>
{% endwith %}
```

The names exist only inside the block.

### 5.4 `{% url %}`

```html
<a href="{% url 'blog:post_detail' pk=post.pk %}">{{ post.title }}</a>
{% url 'blog:post_list' as list_url %}
<a href="{{ list_url }}?page=2">Page 2</a>
```

Never hard-code paths. If the name or arguments are wrong, you get `NoReverseMatch`.

### 5.5 `{% querystring %}` (Django 5.1 and newer)

Builds a link that changes some query parameters and keeps the rest, which replaces a lot of manual `copy()` and `urlencode()` code from views:

```html
<a href="{% querystring page=page_obj.next_page_number %}">Next</a>
<a href="{% querystring tag='python' page=None %}">Only Python posts</a>
```

It starts from `request.GET` (so the `request` context processor must be enabled), sets the given keys, and removes any key set to `None`.

### 5.6 Other useful tags

| Tag | Purpose | Example |
|---|---|---|
| `{% csrf_token %}` | Inserts the hidden CSRF field into POST forms | Inside every `<form method="post">` |
| `{% now "Y" %}` | Current date and time with a format | `&copy; {% now "Y" %}` |
| `{% firstof a b "default" %}` | First value that is not falsy | `{% firstof user.nickname user.username "guest" %}` |
| `{% comment %}...{% endcomment %}` | Multi-line comment | Disable a block |
| `{# ... #}` | Single-line comment | `{# fix later #}` |
| `{% verbatim %}...{% endverbatim %}` | Output template syntax literally | Mixing with Vue or Angular `{{ }}` |
| `{% regroup %}` | Group a list by an attribute | See below |
| `{% lorem 3 p %}` | Placeholder text | Quick prototypes |
| `{% load name %}` | Load a template tag library | `{% load static %}` |
| `{% debug %}` | Dump the context and imports | Debugging only |
| `{% spaceless %}` | Remove whitespace between HTML tags | Rarely needed |
| `{% autoescape %}` | Turn escaping on or off for a block | Section 3.1 |

```html
{% regroup posts by category as category_list %}
{% for group in category_list %}
  <h2>{{ group.grouper }}</h2>
  <ul>
    {% for post in group.list %}<li>{{ post.title }}</li>{% endfor %}
  </ul>
{% endfor %}
```

> [!note]
> `{% regroup %}` expects the list to already be **sorted** by the grouping attribute. Otherwise you get several groups with the same name.

---

## 6. Template Inheritance

Inheritance is the feature that makes Django templates maintainable. You define the page skeleton once in a **base template** with named `{% block %}` holes, and **child templates** fill them in.

```mermaid
graph TD
    Base["base.html<br/>head, nav, footer<br/>block title, block content"]
    Base --> List["blog/post_list.html<br/>fills content"]
    Base --> Detail["blog/post_detail.html<br/>fills title and content"]
    Base --> About["pages/about.html<br/>fills content"]
```

### 6.1 The base template

```html
<!-- templates/base.html -->
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}Bookshelf{% endblock %}</title>
  <link rel="stylesheet" href="{% static 'css/site.css' %}">
  {% block extra_head %}{% endblock %}
</head>
<body>
  <header>
    <nav>
      <a href="{% url 'blog:post_list' %}">Posts</a>
      <a href="{% url 'blog:post_create' %}">New post</a>
    </nav>
  </header>

  {% if messages %}
    <ul class="messages">
      {% for message in messages %}
        <li class="{{ message.tags }}">{{ message }}</li>
      {% endfor %}
    </ul>
  {% endif %}

  <main>
    {% block content %}{% endblock %}
  </main>

  <footer>&copy; {% now "Y" %} Bookshelf</footer>
  {% block extra_js %}{% endblock %}
</body>
</html>
```

### 6.2 A child template

```html
<!-- blog/templates/blog/post_detail.html -->
{% extends "base.html" %}

{% block title %}{{ post.title }} | Bookshelf{% endblock %}

{% block content %}
  <article>
    <h1>{{ post.title }}</h1>
    <p>{{ post.body|linebreaks }}</p>
    <a href="{% url 'blog:post_list' %}">Back to all posts</a>
  </article>
{% endblock %}
```

### 6.3 Rules

- `{% extends %}` must be the **first template tag** in the file.
- A child can only put content inside blocks it overrides. Anything outside blocks in a child template is ignored.
- Blocks not overridden keep the parent's content.
- A block name can appear only **once** per template.
- Use `{{ block.super }}` to **add to** the parent's block instead of replacing it:

```html
{% block extra_head %}
  {{ block.super }}
  <link rel="stylesheet" href="{% static 'css/blog.css' %}">
{% endblock %}
```

- End blocks with a name for readability in long files: `{% endblock content %}`.
- Inheritance can be multi-level: `base.html`, then `blog/base_blog.html` (adds a sidebar), then `blog/post_detail.html`.

> [!tip] Good block names
> Common set: `title`, `extra_head`, `content`, `extra_js`. Add more blocks (`sidebar`, `breadcrumbs`) in the base only when pages really differ there.

---

## 7. Including Partial Templates

`{% include %}` inserts another template at that spot, using the current context.

```html
<!-- blog/templates/blog/_post_card.html -->
<article class="card">
  <h2><a href="{% url 'blog:post_detail' pk=post.pk %}">{{ post.title }}</a></h2>
  <p>{{ post.body|truncatewords:25 }}</p>
</article>
```

```html
{% for post in posts %}
  {% include "blog/_post_card.html" %}
{% endfor %}

{% include "blog/_post_card.html" with post=featured_post %}
{% include "blog/_post_card.html" with post=featured_post only %}
```

| Option | Effect |
|---|---|
| `with a=b c=d` | Adds extra variables for the include |
| `only` | The included template sees **only** the `with` variables (no outer context) |

| | `{% extends %}` | `{% include %}` |
|---|---|---|
| Purpose | Page skeleton with replaceable blocks | Reusable fragment |
| Relationship | Child fills parent's blocks | Fragment is dropped in place |
| Typical use | `base.html` | Cards, navbars, pagination, form fields |

> [!tip]
> A leading underscore (`_post_card.html`) is a popular convention for partials that are never rendered on their own.

---

## 8. Context Processors

A context processor is a function that adds variables to **every** template rendered with a request (through `render()` or `TemplateResponse`). Django's defaults supply `request`, `user`, `perms`, and `messages`.

```python
# core/context_processors.py
from django.conf import settings
from django.utils import timezone


def site_info(request):
    return {
        "SITE_NAME": getattr(settings, "SITE_NAME", "Bookshelf"),
        "CURRENT_YEAR": timezone.now().year,
    }
```

```python
# settings.py
TEMPLATES = [
    {
        # ...
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
                "core.context_processors.site_info",       # added
            ],
        },
    },
]
```

```html
<title>{% block title %}{{ SITE_NAME }}{% endblock %}</title>
```

> [!warning]
> A context processor runs on **every** render. Keep it fast and avoid database queries unless you cache the result. For data needed on only a few pages, pass it from the view or use a template tag.

---

## 9. Custom Template Tags and Filters

When the built-in set is not enough, write your own. They live in a `templatetags` package inside an app.

```text
blog/
├── templatetags/
│   ├── __init__.py          # required (can be empty)
│   └── blog_extras.py
```

```python
# blog/templatetags/blog_extras.py
from django import template

register = template.Library()


@register.filter
def reading_time(text):
    """Estimated minutes to read a text (200 words per minute)."""
    words = len(str(text).split())
    return max(1, round(words / 200))


@register.filter
def get_item(mapping, key):
    """Dictionary lookup with a variable key: {{ data|get_item:key }}"""
    return mapping.get(key)


@register.simple_tag
def site_name():
    return "Bookshelf"


@register.simple_tag(takes_context=True)
def active(context, url_name):
    """Return 'active' if the current URL name matches."""
    request = context["request"]
    match = request.resolver_match
    return "active" if match and match.url_name == url_name else ""


@register.inclusion_tag("blog/_tag_cloud.html")
def tag_cloud(tags):
    return {"tags": tags}
```

```html
{% load blog_extras %}

<p>{{ post.body|reading_time }} min read</p>
<p>{% site_name %}</p>
<a class="{% active 'post_list' %}" href="{% url 'blog:post_list' %}">Posts</a>
{% tag_cloud post.tags %}
```

| Tool | Use when |
|---|---|
| `@register.filter` | Transform one value, chainable with `\|` |
| `@register.simple_tag` | Compute and output a value, can take several arguments |
| `@register.inclusion_tag("tpl.html")` | Render a small template with its own context (for example a widget) |
| `takes_context=True` | The tag needs `request` or other context variables |

> [!important]
> - The module name (`blog_extras`) is what you pass to `{% load %}`.
> - **Restart the development server** after creating a new `templatetags` package. The autoreloader does not notice a brand-new package.
> - Output of `simple_tag` is auto-escaped. Use `format_html()` inside it if you return HTML.
> - Choose distinctive library names, because a clash with a third-party library gives confusing errors.

---

## 10. Static Files in Templates (Preview)

```html
{% load static %}
<link rel="stylesheet" href="{% static 'css/site.css' %}">
<img src="{% static 'img/logo.png' %}" alt="Logo">
```

`{% load static %}` must appear in **every** template that uses `{% static %}`. In a child template, put it **after** `{% extends %}`, because loaded libraries are not inherited from the parent. How static files are found, collected, and served is the next topic.

---

## 11. Whitespace and Output Control

- Template tags leave blank lines in the HTML source. That is harmless for browsers.
- A tag must be on one line: `{% if x %}` cannot span lines.
- Spaces inside the delimiters are required by convention: `{{ x }}`, not `{{x}}` (the latter works but is not idiomatic).
- `{% load %}` libraries are per template, never inherited.

---

## 12. Template Engines Beyond DTL

Django's `TEMPLATES` setting supports other engines. Django ships a backend for **Jinja2**, which allows method calls with arguments and a fuller expression syntax. Most Django projects, and the admin and third-party apps, use DTL, so learn it first and consider alternatives only with a clear reason.

---

## 13. Putting It Together: A Small Site

```text
bookshelf/
├── templates/
│   └── base.html
└── blog/
    ├── templatetags/
    │   ├── __init__.py
    │   └── blog_extras.py
    └── templates/blog/
        ├── _post_card.html
        ├── post_list.html
        └── post_detail.html
```

```html
<!-- blog/templates/blog/post_list.html -->
{% extends "base.html" %}
{% load blog_extras %}

{% block title %}Posts | {{ block.super }}{% endblock %}

{% block content %}
  <h1>Latest posts</h1>
  <p>{{ posts|length }} post{{ posts|length|pluralize }}</p>

  {% for post in posts %}
    {% include "blog/_post_card.html" %}
  {% empty %}
    <p>No posts yet. <a href="{% url 'blog:post_create' %}">Write one</a>.</p>
  {% endfor %}
{% endblock %}
```

```html
<!-- blog/templates/blog/_post_card.html -->
{% load blog_extras %}
<article class="card">
  <h2><a href="{% url 'blog:post_detail' pk=post.id %}">{{ post.title }}</a></h2>
  <p>{{ post.body|truncatewords:25 }}</p>
  <small>{{ post.body|reading_time }} min read</small>
</article>
```

Because the Phase 01 mini project has no database yet, `posts` can be a list of dictionaries in the view. `{{ post.title }}` works identically for a dictionary key or a model attribute, which is a nice consequence of the dot lookup.

---

## 14. Debugging Templates

| Problem | Tool |
|---|---|
| Is a variable in the context? | `{{ variable\|pprint }}` or `{% debug %}` |
| What does the context contain? | Debug toolbar, Templates panel |
| Which template was used? | Debug toolbar, Templates panel (also shows the inheritance chain) |
| Which template file is loaded? | Technical 500 page lists the loader search path on `TemplateDoesNotExist` |
| Silent missing variable | Temporarily set `"string_if_invalid": "MISSING: %s"` in `TEMPLATES["OPTIONS"]` |
| Which queries does a page run? | Debug toolbar, SQL panel |

```python
# settings.py (development only)
TEMPLATES = [
    {
        # ...
        "OPTIONS": {
            "string_if_invalid": "MISSING: %s",
            # ...
        },
    },
]
```

`{% debug %}` dumps everything, so use it only in development.

Common exceptions:

| Error | Usual cause |
|---|---|
| `TemplateDoesNotExist` | Wrong path, missing `blog/` folder level, app not in `INSTALLED_APPS`, or `DIRS` not set |
| `TemplateSyntaxError: Invalid block tag ... expected 'endif'` | Missing `{% endif %}` or `{% endfor %}` |
| `TemplateSyntaxError: Invalid filter` | Filter library not loaded or misspelled |
| `TemplateSyntaxError: 'x' is not a registered tag library` | Wrong name in `{% load %}`, missing `__init__.py`, or server not restarted |
| `NoReverseMatch` | Wrong URL name, missing namespace, or wrong arguments in `{% url %}` |
| `TemplateSyntaxError: extends must be first tag` | Something precedes `{% extends %}` |

---

## 15. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Using Python syntax (`{{ items[0] }}`, `{{ f(x) }}`) | `TemplateSyntaxError` | `{{ items.0 }}`, move the call to the view |
| Calling a method with arguments | Syntax error or nothing shown | Compute in the view or write a filter or tag |
| Typo in a variable name | Empty output, no error | Check keys, use `string_if_invalid` or `pprint` |
| Forgetting `{% endif %}` or `{% endfor %}` | `TemplateSyntaxError` | Close every block tag |
| `{% extends %}` not first | `TemplateSyntaxError` | Put it on the first line |
| Content outside blocks in a child template | Content silently missing | Wrap it in a block |
| `{% load static %}` only in the base template | `Invalid block tag: 'static'` in the child | Load it in each template that uses it |
| `{% load %}` placed before `{% extends %}` | `extends must be first tag` | `extends` first, then `load` |
| `\|safe` on user content | XSS vulnerability | Remove it, or sanitize first |
| Missing `{% csrf_token %}` in a POST form | 403 on submit | Add it inside the form |
| Spaces around filter colon (`default: "x"`) | `TemplateSyntaxError` | `default:"x"` |
| Trying to `break` out of a loop | No such feature | Filter in the view |
| Using `or` with `and` and expecting parentheses | Unexpected logic | Precompute a boolean in the view |
| Business logic in templates | Duplicated, untestable rules | Move to the view or model |
| Queries triggered inside loops (`post.comments.all` per row) | Slow pages (N+1 queries) | Prefetch in the view (Phase 02) |
| Hard-coded URLs | Break when routes change | `{% url %}` |
| Forgetting `request` in `render()` | `user`, `messages`, `request` missing | `render(request, ...)` |
| Same block name twice in one template | `TemplateSyntaxError` | Unique block names |
| New `templatetags` package not recognized | `not a registered tag library` | Add `__init__.py`, restart the server |
| Heavy work in a context processor | Slow on every page | Cache, or pass data from the view |
| Comparing a string to a number (`"1" == 1`) | Always false | Convert in the view |

---

## 16. Practice Exercises

- Render a list of posts (list of dictionaries in the view) with `{% for %}`, `{% empty %}`, and `forloop.counter`. Show the number of posts with `pluralize`.
- Pass `<script>alert(1)</script>` as a context value. See the escaped output, then apply `|safe` to watch it execute. Remove `|safe` again.
- Build `base.html` with blocks `title`, `extra_head`, `content`, and `extra_js`, plus a navbar and a footer using `{% now "Y" %}`. Make three child pages.
- Override `title` in a child using `{{ block.super }}` so that the title becomes "About | Bookshelf".
- Create `_post_card.html` and include it twice: once in a loop and once with `with featured=...` and `only`. Observe which variables are visible.
- Show a post's date in four formats using `|date` and `|timesince`.
- Display tags separated by commas without a trailing comma, first with `forloop.last` and then with `|join`.
- Write a `{% if %}` with `and`, `or`, and `not`, then rewrite it as a single boolean computed in the view. Decide which is clearer.
- Create a `blog_extras.py` with a `reading_time` filter and an `active` simple tag that highlights the current nav link. Restart the server after creating the package.
- Write a context processor that adds `SITE_NAME`, register it, and use it in `base.html`.
- Use `{% regroup %}` to group posts by category (sort them first).
- Pass a dictionary to the template with `json_script` and read it in JavaScript with `JSON.parse`.
- Add a pagination block using `{% querystring %}` (Django 5.1 or newer) so that page links keep the search term.
- Misspell a variable, observe the silent output, then set `string_if_invalid` to reveal it.
- Trigger `TemplateDoesNotExist` on purpose (wrong path) and read which locations Django searched.
- Add `django-debug-toolbar` (if it is not yet installed) and inspect the Templates panel to see the inheritance chain and context for your page.

---

## 17. Resources

- Django docs, The Django template language: https://docs.djangoproject.com/en/5.2/ref/templates/language/
- Django docs, Built-in template tags and filters: https://docs.djangoproject.com/en/5.2/ref/templates/builtins/
- Django docs, Templates topic guide: https://docs.djangoproject.com/en/5.2/topics/templates/
- Django docs, Custom template tags and filters: https://docs.djangoproject.com/en/5.2/howto/custom-template-tags/
- Django docs, The `Context` and context processors (`RequestContext`): https://docs.djangoproject.com/en/5.2/ref/templates/api/
- Django docs, Writing your first app, Part 3 (templates): https://docs.djangoproject.com/en/5.2/intro/tutorial03/
- Django docs, `django.utils.html` (`format_html`, escaping): https://docs.djangoproject.com/en/5.2/ref/utils/#module-django.utils.html
- MDN, HTML basics and semantic elements: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content

---

## Summary

> [!success] Key takeaways
> - Templates receive a **context** from the view. `{{ }}` outputs values, `{% %}` runs tags, `|` applies filters, and `{# #}` is a comment.
> - The dot lookup tries dictionary key, then attribute, then list index, and calls callables without arguments. Missing values render as an empty string, with no error.
> - **Auto-escaping** protects against XSS. Use `|safe` or `mark_safe` only on HTML you trust, and prefer `format_html()` when building HTML in Python.
> - Filters transform values for display and can be chained. They take at most one argument and no spaces around `|` or `:`.
> - `{% if %}` has no parentheses, `{% for %}` has `{% empty %}` and `forloop`, and there is no `break`. Compute complex conditions in the view.
> - **Inheritance** (`{% extends %}` plus `{% block %}`) defines the page skeleton once. `{% extends %}` must be the first tag, and `{{ block.super }}` adds to the parent's block.
> - **Includes** reuse fragments. Use `with` to pass values and `only` to isolate the context.
> - **Context processors** add variables to every template, so keep them cheap.
> - Custom filters, `simple_tag`, and `inclusion_tag` live in an app's `templatetags` package, must be loaded with `{% load %}`, and require a server restart when first created.
> - Keep templates "dumb": display only, with rules and queries in views and models.
> - Debug with `pprint`, `string_if_invalid`, `{% debug %}`, and the debug toolbar's Templates panel.

---