> [!abstract] Goal
> Combine linting, formatting, and static typing in a Django project, configuring tools incrementally so CI catches errors without overwhelming the team.

---

## 1. Different Tools, Different Jobs

Ruff finds lint issues and can format Python; Black formats code; mypy checks static types; django-stubs teaches mypy Django-specific patterns. Avoid configuring overlapping formatters to fight over the same files. Pin versions and agree on one authoritative formatter.

| Tool | Job |
|---|---|
| Ruff | Fast linting and optional formatting |
| Black | Opinionated code formatting |
| mypy | Static type checking |
| django-stubs | Django typing support and plugin |

> [!note] Running example
> Configure tools in the `bookshelf` project's `pyproject.toml`. No schema changes.

---

## 2. Core Mechanics: Ruff and mypy

```toml
# pyproject.toml
[tool.ruff]
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I"]

[tool.mypy]
python_version = "3.12"
plugins = ["mypy_django_plugin.main"]
strict = true

[tool.django-stubs]
django_settings_module = "config.settings"
```

Install compatible `mypy`, `django-stubs`, and `django-stubs-ext` if required by the current setup. A project may choose Black instead of Ruff's formatter:

```bash
ruff check .
ruff format --check .
mypy blog
```

> [!important]
> Tool configuration must match the project's supported Python and Django versions. Do not blindly enable strict typing across a mature codebase in one change.

---

## 3. Incremental Typing

Start by checking a small package or new code, add type hints to service boundaries, and handle Django's dynamic APIs with accurate types or narrow suppressions. Avoid blanket `ignore_errors` or `Any` that disables the value of checking.

---

## 4. Wrong and Right

```python
# WRONG: silence every typing problem in a module
# mypy: ignore-errors
```

```python
# RIGHT: annotate a specific boundary and resolve errors deliberately
def published_posts() -> QuerySet[Post]:
    return Post.objects.filter(status="published")
```

> [!warning]
> Static typing complements tests; it does not prove runtime behaviour or authorization correctness.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Ruff and Black disagree | Choose one formatter and pin versions |
| `Any` everywhere | Type critical interfaces incrementally |
| Blanket mypy ignores | Use narrow, justified suppressions |
| Format/lint run only locally | Add exact commands to CI |
| Type checking treated as tests | Retain runtime tests and integration checks |

---

## 6. Practice and Resources

- Add Ruff check and format to a small Django app.
- Enable mypy for one module with django-stubs and fix discovered issues.
- Ruff: [Documentation](https://docs.astral.sh/ruff/)
- Black: [Documentation](https://black.readthedocs.io/en/stable/)
- mypy: [Documentation](https://mypy.readthedocs.io/en/stable/)
- django-stubs: [Documentation](https://github.com/typeddjango/django-stubs)

---

## Summary

> [!success] Key takeaways
> - Linting, formatting, and static typing solve different problems.
> - Choose one formatter and pin compatible tool versions.
> - Adopt typing incrementally with Django-aware stubs/plugin.
> - Prefer narrow suppressions over global ignores.
> - Keep tests because type checks do not prove runtime security or behaviour.
> - Next: Note 10 automates checks with pre-commit hooks.
