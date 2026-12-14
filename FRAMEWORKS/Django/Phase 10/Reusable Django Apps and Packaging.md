> [!abstract] Goal
> Structure a reusable Django app with explicit configuration, migrations, templates, static files, dependencies, and package metadata so another project can install and test it.

---

## 1. What Makes an App Reusable

A reusable app has a clear purpose, stable public APIs, minimal assumptions about the host project, and documented settings and installation steps. It should not assume a particular project package, custom user model, database backend, or secret. Packaging distributes the app as a Python package, often through a private or public package index.

| Concern | Reusable practice |
|---|---|
| App config | Unique `AppConfig` name/label |
| User model | Use `settings.AUTH_USER_MODEL` |
| URLs/templates | Namespaced and app-scoped |
| Dependencies | Declare supported version ranges |
| Migrations | Include and test migrations |
| Settings | Document optional host configuration |

> [!note] Running example
> Extract a small `reading_lists` app from `bookshelf`. No schema changes in this packaging concept.

---

## 2. Core Mechanics: Package Metadata

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "django-reading-lists"
version = "0.1.0"
description = "Reusable reading-list features for Django projects"
requires-python = ">=3.12"
dependencies = ["Django>=5.2,<6.0"]
```

A real project should verify supported Django/Python matrix, package discovery, license, README, classifiers, and build configuration. Build and inspect artifacts before publishing.

> [!important]
> A reusable app must not hard-code the host project's settings module or import its app models.

---

## 3. Stable Public API

Expose only documented entry points such as model APIs, URL includes, template tags, and settings. Namespace URL names and use app labels safely. Include migrations, templates, static assets, and test package in distributions. Test installation into a clean sample Django project.

---

## 4. Wrong and Right

```python
# WRONG: reusable app imports a host project's config and custom User directly
from config.settings import INSTALLED_APPS
from django.contrib.auth.models import User
```

```python
# RIGHT: rely on Django's public settings/user model contract
from django.conf import settings
user_model = settings.AUTH_USER_MODEL
```

> [!warning]
> A package that works only from the repository root may fail after installation if package data or migrations are omitted from the built wheel.

---

## 5. Testing and Common Mistakes

Build sdist/wheel, install into a clean environment, run migrations and tests in a sample project, and verify templates/static files are packaged. Test supported Django versions in CI.

| Mistake | Fix |
|---|---|
| Host-project imports | Depend on documented settings and model contracts |
| Missing app namespace | Use stable app config label and URL namespace |
| Missing package data | Configure package discovery/data and inspect wheel |
| No version support policy | Test and document Django/Python matrix |
| Publish without migration test | Install clean package and migrate test project |

---

## 6. Practice and Resources

- Build a wheel and inspect its contents.
- Install the package into a minimal project and run checks/migrations/tests.
- Python Packaging: [Packaging Python Projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
- Django docs: [Reusable apps tutorial](https://docs.djangoproject.com/en/5.2/intro/reusable-apps/)
- Django docs: [AppConfig](https://docs.djangoproject.com/en/5.2/ref/applications/)

---

## Summary

> [!success] Key takeaways
> - Reusable apps have clear purpose, public contracts, and minimal host assumptions.
> - Package metadata, migrations, templates, and static files must ship correctly.
> - Use Django's swappable user reference and namespaced URLs.
> - Test the built artifact in a clean project, not only the source tree.
> - Document supported versions and configuration.
> - Next: Note 11 chooses server-driven HTMX or a frontend consuming the API.
