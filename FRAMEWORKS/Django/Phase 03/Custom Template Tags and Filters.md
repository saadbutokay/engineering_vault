> [!abstract] Goal
> Move reusable logic out of templates into custom filters and tags — so templates stay readable, logic stays in Python, and the same display rule works everywhere.

---

## 1. What Custom Tags and Filters Are

A custom filter transforms a value in a template: `{{ post.body|wordcount }}`. A custom tag performs an action or renders a fragment: `{% post_card post %}`. Both are Python functions registered in a `templatetags` module inside your app. They exist because Django templates deliberately cannot run arbitrary Python — filters and tags are the controlled way to add logic without breaking that rule.

It works like specialised tools in a workshop: the template is the workbench, filters and tags are the tools, and Python is where the tools are made.

| Term | Meaning |
|---|---|
| Filter | A function that transforms a value: `{{ value\|filter }}` or `{{ value\|filter:arg }}` |
| Simple tag | A function called like `{% tag arg %}` that returns a string |
| Inclusion tag | A tag that renders a template fragment with its own context |
| `Library` | The registry object that collects filters and tags in a module |
| `templatetags` | Package inside an app holding tag and filter modules |

```mermaid
flowchart LR
    A["Template needs logic"] --> B["Filter or tag runs Python"]
    B --> C["Result rendered in template"]
```

> [!note] Running example
> This note builds on the `Post` model in the `blog` app from Notes 01–08. No schema change — no `makemigrations` needed. Tags and filters live in `blog/templatetags/blog_tags.py`.

---

## 2. Core Mechanics: The Smallest Working Filter and Tag

Show it before explaining it. Create the package and register a filter.

```python
# blog/templatetags/__init__.py
# (empty file — makes templatetags a package)
```

```python
# blog/templatetags/blog_tags.py
from django import template

register = template.Library()


@register.filter
def wordcount(value):
    return len(value.split())


@register.filter
def excerpt(value, words=30):
    words_list = value.split()
    if len(words_list) <= words:
        return value
    return " ".join(words_list[:words]) + " ..."
```

```html
{# blog/templates/blog/post_list.html #}
{% load blog_tags %}
{% for post in posts %}
    <article>
        <h2>{{ post.title }}</h2>
        <p>{{ post.body|excerpt:20 }}</p>
        <span>{{ post.body|wordcount }} words</span>
    </article>
{% endfor %}
```

What the code above does:

- `register = template.Library()` creates the registry for this module.
- `@register.filter` turns a function into a template filter.
- `{% load blog_tags %}` makes the filters available in the template.
- `excerpt:20` passes `20` as the second argument — filters take at most one argument.

> [!important]
> Every template that uses custom tags or filters must `{% load %}` the module. Forgetting it raises `TemplateSyntaxError: Invalid filter` — the error names the filter, which is your clue.

### 2.1 Simple Tags and Inclusion Tags

```python
# blog/templatetags/blog_tags.py
from django import template

from blog.models import Post

register = template.Library()


@register.simple_tag
def total_posts():
    return Post.objects.filter(status="published").count()


@register.inclusion_tag("blog/post_card.html", takes_context=True)
def post_card(context, post):
    return {"post": post, "request": context["request"]}
```

```html
{# blog/templates/blog/post_card.html #}
<article class="card">
    <h3>{{ post.title }}</h3>
    <p>{{ post.body|truncatewords:20 }}</p>
</article>
```

```html
{# blog/templates/blog/post_list.html #}
{% load blog_tags %}
{% for post in posts %}
    {% post_card post %}
{% endfor %}
<p>Total published posts: {% total_posts %}</p>
```

What the code above does:

- `simple_tag` returns a string rendered inline — good for computed values.
- `inclusion_tag` renders a template fragment with its own context — good for reusable components.
- `takes_context=True` passes the template context (including `request`) into the function.

---

## 3. Reference: Tags vs Filters

| Type | Syntax | Returns | Use when |
|---|---|---|---|
| Filter | `{{ value\|name }}` or `{{ value\|name:arg }}` | Transformed value | Transforming one value in place |
| Simple tag | `{% name arg %}` | String | Computing a value or small action |
| Inclusion tag | `{% name arg %}` | Rendered template fragment | Reusable HTML components |
| `{% load %}` | `{% load blog_tags %}` | — | Required at the top of every template using them |

> [!tip]
> Prefer filters for value transformations (`excerpt`, `wordcount`) and inclusion tags for HTML components (`post_card`). A filter that returns HTML is a sign it should be an inclusion tag.

---

## 4. Flow: How a Custom Filter Runs

```mermaid
sequenceDiagram
    participant T as Template
    participant F as Filter function
    participant DB as Database
    T->>F: post.body piped to excerpt
    F->>F: Split and truncate in Python
    F-->>T: Transformed string
    T-->>T: Rendered HTML
```

Walk through the diagram:

1. The template engine encounters `{{ post.body|excerpt:20 }}`.
2. It calls `excerpt(post.body, 20)` in Python.
3. The returned string is rendered in place of the expression.

> [!important]
> Filters run in Python on every render. Keep them cheap — a filter that queries the database on every call will slow every page that uses it. Query in the view and pass the result in.

---

## 5. Decision: Filter, Tag, View Context, or Built-in

```mermaid
flowchart TD
    A["Template needs logic"] --> B{"Is it transforming one value?"}
    B -->|Yes| C["Use a filter"]
    B -->|No| D{"Is it reusable HTML?"}
    D -->|Yes| E["Use an inclusion tag"]
    D -->|No| F{"Is it data for the whole page?"}
    F -->|Yes| G["Pass it from the view context"]
    F -->|No| H["Use a built-in filter or tag"]
```

| Situation | Best tool | Why |
|---|---|---|
| Truncate a body to N words | Filter | One value in, one value out |
| Post card component on many pages | Inclusion tag | Reusable HTML with its own context |
| Total post count on every page | View context or context processor | Data, not display logic |
| Uppercase a title | Built-in `upper` filter | Never reinvent built-ins |

| Good use | Bad use |
|---|---|
| `excerpt` filter for text truncation | Database query inside a filter |
| `post_card` inclusion tag for the card component | Copy-pasting card HTML into five templates |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: logic crammed into the template — unreadable and untestable
{# blog/post_list.html #}
{% for post in posts %}
    <p>{{ post.body|truncatewords:20 }}</p>
    <span>{{ post.body.split|length }} words</span>
{% endfor %}
```

```python
# RIGHT: logic in Python, template stays declarative
{# blog/post_list.html #}
{% load blog_tags %}
{% for post in posts %}
    <p>{{ post.body|excerpt:20 }}</p>
    <span>{{ post.body|wordcount }} words</span>
{% endfor %}
```

> [!warning]
> Template logic fails silently in the worst way: `post.body.split|length` looks plausible but counts incorrectly, and there is no test that catches it. Python functions can be unit-tested; template expressions cannot.

```python
# WRONG: filter queries the database on every render
@register.filter
def comment_count(post):
    return Comment.objects.filter(post=post).count()
```

```python
# RIGHT: view annotates the count once; template just displays it
# blog/views.py
from django.db.models import Count

class PostListView(ListView):
    def get_queryset(self):
        return Post.objects.filter(status="published").annotate(
            comment_count=Count("comments")
        )
```

```html
{# blog/templates/blog/post_list.html #}
<span>{{ post.comment_count }} comments</span>
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** Truncation logic duplicated across templates with a built-in that cuts mid-word.

```html
{# blog/templates/blog/post_list.html (before) #}
{% for post in posts %}
    <p>{{ post.body|truncatewords:20 }}</p>
{% endfor %}
```

```html
{# blog/templates/blog/post_card.html (before) #}
<p>{{ post.body|truncatewords:20 }}</p>
```

**Step 2: the change.** One `excerpt` filter, loaded wherever needed.

```python
# blog/templatetags/blog_tags.py (after)
from django import template

register = template.Library()


@register.filter
def excerpt(value, words=30):
    words_list = value.split()
    if len(words_list) <= words:
        return value
    return " ".join(words_list[:words]) + " ..."
```

```html
{# blog/templates/blog/post_list.html (after) #}
{% load blog_tags %}
{% for post in posts %}
    <p>{{ post.body|excerpt:20 }}</p>
{% endfor %}
```

**Step 3: result.**

```text
Same output on every page. Truncation rule lives in one Python function.
Change the rule once — every template updates. Unit-testable in isolation.
```

The built-in `truncatewords` was not wrong — but the moment the rule became custom, a filter was the right home for it.

---

## 8. Putting It Together

```python
# blog/templatetags/blog_tags.py
from django import template

from blog.models import Post

register = template.Library()


@register.filter
def wordcount(value):
    return len(value.split())


@register.filter
def excerpt(value, words=30):
    words_list = value.split()
    if len(words_list) <= words:
        return value
    return " ".join(words_list[:words]) + " ..."


@register.simple_tag
def total_posts():
    return Post.objects.filter(status="published").count()


@register.inclusion_tag("blog/post_card.html", takes_context=True)
def post_card(context, post):
    return {"post": post, "request": context["request"]}
```

```html
{# blog/templates/blog/post_card.html #}
<article class="card">
    <h3>{{ post.title }}</h3>
    <p>{{ post.body|excerpt:20 }}</p>
    <span>{{ post.body|wordcount }} words</span>
</article>
```

```html
{# blog/templates/blog/post_list.html #}
{% extends "base.html" %}
{% load blog_tags %}
{% block content %}
    <p>Total published posts: {% total_posts %}</p>
    {% for post in posts %}
        {% post_card post %}
    {% endfor %}
{% endblock %}
```

Design notes:

- `total_posts` queries the database — acceptable for a sidebar count, but for the list page itself, annotate in the view (Section 6).
- `post_card` uses `takes_context=True` because the card needs `request` — most inclusion tags do not.
- The `templatetags` package needs an empty `__init__.py` — without it, Django cannot find the module.

---

## 9. Testing Tags and Filters

```python
from django.test import SimpleTestCase

from blog.templatetags.blog_tags import excerpt, wordcount


class BlogTagsTests(SimpleTestCase):
    def test_wordcount(self):
        self.assertEqual(wordcount("hello world"), 2)
        self.assertEqual(wordcount(""), 0)

    def test_excerpt_short_text_unchanged(self):
        self.assertEqual(excerpt("hello world", words=5), "hello world")

    def test_excerpt_truncates_long_text(self):
        text = " ".join(f"word{i}" for i in range(50))
        result = excerpt(text, words=10)
        self.assertTrue(result.endswith("..."))
        self.assertEqual(len(result.split()), 11)  # 10 words + "..."
```

- Filters are plain Python functions — test them directly with `SimpleTestCase`, no database needed.
- Test edge cases: empty string, exact-length text, one word over the limit.
- A trap: inclusion tags need a template context — test them through a rendered page, not in isolation.

---

## 10. Debugging Checklist

1. `TemplateSyntaxError: Invalid filter 'excerpt'` — `{% load blog_tags %}` missing from the template.
2. `TemplateSyntaxError: Invalid block tag 'post_card'` — same cause; the load must come before first use.
3. `ModuleNotFoundError` for the tags module — `templatetags/__init__.py` missing, or the app missing from `INSTALLED_APPS`.
4. Filter returns empty output — the function returns `None`; filters must return a value.
5. Inclusion tag renders nothing — the template path in `inclusion_tag()` is wrong, or the returned dict lacks a key the template expects.
6. Page slows down after adding a tag — the tag queries the database per call; move the query to the view.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Forgetting `{% load %}` | `TemplateSyntaxError` on first use | Load the module at the top of the template |
| Missing `templatetags/__init__.py` | Module not found | Create the empty `__init__.py` |
| Querying the database in a filter | Slow pages; N+1 queries | Annotate in the view; display in the template |
| Putting complex logic in templates | Untestable, unreadable, error-prone | Move logic to a filter, tag, or view |
| Filter returning HTML | Escaping and reuse problems | Use an inclusion tag for HTML components |
| Reinventing built-in filters | Inconsistent behaviour | Check built-ins (`upper`, `truncatewords`, etc.) first |

---

## 12. Practice Exercises

- Easy: reproduce the `wordcount` filter and use it in the post list.
- Easy: add the `excerpt` filter with a custom word count argument.
- Medium: break it on purpose — remove `{% load %}` and write down the error.
- Medium: write unit tests for both filters.
- Medium: build the `post_card` inclusion tag and use it on two pages.
- Hard: combine this note with Note 08 — annotate `comment_count` in the view and display it in the card.
- Hard: apply custom tags to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [custom template tags and filters](https://docs.djangoproject.com/en/5.2/howto/custom-template-tags/)
- Django docs, [built-in template filters](https://docs.djangoproject.com/en/5.2/ref/templates/builtins/#built-in-filters)
- Django docs, [template Library reference](https://docs.djangoproject.com/en/5.2/ref/templates/api/)

---

## Summary

> [!success] Key takeaways
> - Filters transform values; simple tags compute values; inclusion tags render components.
> - Register them in `app/templatetags/` and `{% load %}` them in every template that uses them.
> - Keep filters cheap and pure — query in views, display in templates.
> - Filters are plain Python: unit-test them directly.
> - Next: Note 12 combines everything in this phase into the Task Manager mini-project.
