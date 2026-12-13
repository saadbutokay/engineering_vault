> [!abstract] Goal
> Understand Django's core protections against CSRF, XSS, SQL injection, and clickjacking, and preserve them when writing views, templates, and queries.

---

## 1. Security Built-ins

Django includes defenses, but application code can bypass them. CSRF protection checks unsafe requests; template autoescaping reduces XSS; parameterized ORM queries prevent SQL injection; clickjacking middleware sets frame protections. Keep middleware enabled and do not mark unsafe content trusted without a clear sanitization strategy.

| Threat | Django protection |
|---|---|
| CSRF | `CsrfViewMiddleware` and `{% csrf_token %}` |
| XSS | Template autoescaping |
| SQL injection | ORM parameterization; safe `RawSQL` parameters |
| Clickjacking | `XFrameOptionsMiddleware` and `X_FRAME_OPTIONS` |

> [!note] Running example
> Use the `Post` model and templates in `blog`. No schema changes.

---

## 2. Core Mechanics: Safe Defaults

```html
{# Safe template output: escaped by default #}
<h1>{{ post.title }}</h1>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

```python
# Safe query: values are parameters, not SQL source code
posts = Post.objects.filter(title__icontains=request.GET.get("q", ""))
```

```python
# config/settings.py: retain security middleware
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    # ...
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

> [!important]
> Never interpolate user input into raw SQL. If raw SQL is truly needed, use placeholders and pass parameters separately.

---

## 3. Wrong and Right

```python
# WRONG: user input becomes part of the SQL syntax
Post.objects.raw(f"SELECT * FROM blog_post WHERE title = '{query}'")
```

```python
# RIGHT: ORM parameters stay data, not executable SQL
Post.objects.filter(title=query)
```

```html
{# WRONG: bypasses autoescaping for untrusted content #}
{{ post.body|safe }}
```

```html
{# RIGHT: ordinary output remains escaped #}
{{ post.body }}
```

> [!warning]
> `safe` can turn stored user content into executable HTML/JavaScript. Only use trusted, properly sanitized HTML and understand the sanitizer's limits.

---

## 4. Threat-Specific Notes

- **CSRF:** include `{% csrf_token %}` in internal POST forms; do not exempt views casually. For external webhooks, use a separate signature-verification design.
- **XSS:** leave autoescape on; escape values in JavaScript and HTML contexts appropriately; sanitize rich text before marking safe.
- **SQL injection:** ORM filters are safe when used normally. Raw SQL must parameterize. Dynamic identifiers need a strict allowlist because identifiers generally cannot be bound as values.
- **Clickjacking:** keep `XFrameOptionsMiddleware`; use CSP `frame-ancestors` for more flexible policies. Only relax framing for explicitly trusted embedding use cases.

---

## 5. Testing and Checklist

Test that POST without a CSRF token is rejected when CSRF checks are enabled in the test client (`Client(enforce_csrf_checks=True)`). Test stored markup renders escaped. Review raw SQL, `mark_safe`, `safe`, `csrf_exempt`, and iframe-related settings during code review.

| Mistake | Fix |
|---|---|
| Missing CSRF token | Add token to internal POST forms |
| `csrf_exempt` added to silence 403 | Diagnose origin/token setup; exempt only deliberate endpoints |
| `|safe` on user text | Preserve escaping or sanitize with a vetted library |
| SQL string interpolation | Use ORM or parameter placeholders |
| Disabling clickjacking middleware globally | Keep protections; configure explicit exceptions |

---

## 6. Practice and Resources

- Break a form by removing its CSRF token; restore it and verify the test.
- Store `<script>` as a post title and confirm it renders as text.
- Django docs: [Security in Django](https://docs.djangoproject.com/en/5.2/topics/security/)
- Django docs: [CSRF protection](https://docs.djangoproject.com/en/5.2/ref/csrf/)
- Django docs: [Raw SQL](https://docs.djangoproject.com/en/5.2/topics/db/sql/)

---

## Summary

> [!success] Key takeaways
> - Preserve Django's CSRF and clickjacking middleware.
> - Keep template autoescaping enabled; distrust `safe` and `mark_safe`.
> - ORM filters parameterize values; never concatenate user input into SQL.
> - Security exemptions require a specific threat model and compensating controls.
> - Test defenses with explicit CSRF checks and hostile input.
> - Next: Note 08 maps broader OWASP risks to Django practices.
