> [!abstract] Goal
> Install pytest-django, configure Django settings and test discovery, and run tests with pytest while keeping test settings safe and repeatable.

---

## 1. What pytest-django Adds

pytest-django integrates Django's setup, test database, client, fixtures, and settings into pytest. It lets tests use pytest's concise assertions and fixture ecosystem while retaining Django database isolation. It does not make every test automatically use the database: mark database access explicitly.

| Tool | Purpose |
|---|---|
| `pytest-django` | Django integration for pytest |
| `DJANGO_SETTINGS_MODULE` | Settings module used during tests |
| `@pytest.mark.django_db` | Enable database access for a test |
| `client` fixture | Django test client |
| `settings` fixture | Temporarily override settings |

> [!note] Running example
> Configure tests for `bookshelf` / `config`. No schema changes.

---

## 2. Core Setup

```bash
pip install pytest pytest-django
```

```toml
# pyproject.toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings"
python_files = ["tests.py", "test_*.py", "*_tests.py"]
addopts = "-ra"
```

```python
# blog/tests/test_models.py
import pytest
from blog.models import Post


@pytest.mark.django_db
def test_post_can_be_created(user):
    post = Post.objects.create(title="Hello", slug="hello", author=user)
    assert post.title == "Hello"
```

Run `pytest` from the project root. If using a separate test settings module, point pytest at it explicitly and ensure it includes the app configuration.

> [!important]
> Database tests need `@pytest.mark.django_db` or a fixture that enables database access; otherwise pytest-django blocks accidental queries.

---

## 3. Fixtures and Django Test Semantics

Pytest function-scoped fixtures make setup explicit and isolated. `django_db` uses transactional database behaviour designed for test isolation; use `transactional_db` only when testing real transaction/commit behaviour. For tests requiring Django's `TestCase` semantics, pytest-django also supports Django test classes.

---

## 4. Wrong and Right

```python
# WRONG: test imports the model and queries database without enabling Django database access
def test_post_count():
    assert Post.objects.count() == 0
```

```python
# RIGHT: mark the test as database-using
def test_post_count(db):
    assert Post.objects.count() == 0
```

> [!warning]
> Running the full test suite against a real development or production database is dangerous. Let pytest-django create and manage its test database.

---

## 5. Running and Common Mistakes

```bash
pytest                         # all tests
pytest blog/tests/             # one folder
pytest -k "post and not slow"  # name expression
pytest --create-db             # recreate persistent test DB when needed
```

| Mistake | Fix |
|---|---|
| Wrong settings module | Set `DJANGO_SETTINGS_MODULE` in pyproject or environment |
| Missing database marker | Add `db` fixture or `django_db` mark |
| Test database contains stale schema | Recreate test DB after migration changes |
| Secrets required for tests | Use test settings and dummy credentials |
| Tests share mutable global data | Keep fixtures isolated and reset state |

---

## 6. Practice and Resources

- Configure pytest-django and run one model test.
- Add a fixture for a user and reuse it in two tests.
- pytest-django: [Configuration](https://pytest-django.readthedocs.io/en/latest/configuring_django.html)
- pytest-django: [Database access](https://pytest-django.readthedocs.io/en/latest/database.html)
- pytest: [Getting started](https://docs.pytest.org/en/stable/getting-started.html)

---

## Summary

> [!success] Key takeaways
> - Configure the Django settings module explicitly.
> - Enable database access only in tests that need it.
> - Use the managed test database, never a real app database.
> - Use transactional tests only where transaction behaviour is under test.
> - Run targeted tests during development and the full suite in CI.
> - Next: Note 02 tests models, views, and forms.
