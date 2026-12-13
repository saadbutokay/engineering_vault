> [!abstract] Goal
> Create a custom Django user model at project start, choose between extending `AbstractUser` and `AbstractBaseUser`, and configure it before the first migration.

---

## 1. Why Customize the User

A custom user model lets a project add identity fields or change authentication behaviour without replacing the user table later. Most projects should subclass `AbstractUser`, preserving Django's standard username, password, groups, and permissions while adding fields. Use `AbstractBaseUser` only when you need a substantially different identity model and are prepared to implement its manager and admin integration.

| Choice | Use when |
|---|---|
| Default `User` | Truly no changes needed, or existing project already migrated |
| `AbstractUser` | Almost every new project that may need user fields later |
| `AbstractBaseUser` | Custom authentication identifier and fully custom account design |

> [!note] Running example
> Create `accounts` in the `bookshelf` project. This is an initial-project decision; do not apply it casually to the already-migrated Phase 03 project.

---

## 2. Core Mechanics: AbstractUser

```bash
python manage.py startapp accounts
```

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    display_name = models.CharField(max_length=80, blank=True)
```

```python
# config/settings.py
INSTALLED_APPS = [
    # ...
    "accounts",
]
AUTH_USER_MODEL = "accounts.User"
```

Then create the first migrations and migrate:

```bash
python manage.py makemigrations accounts
python manage.py migrate
```

What the code above does:

- `AbstractUser` retains Django's standard auth fields and behaviours.
- `AUTH_USER_MODEL` uses `app_label.ModelName` and must be configured before initial migrations.
- Every relation to a user elsewhere uses `settings.AUTH_USER_MODEL`.

> [!important]
> Set this before the first `migrate`, and ensure the user model is created in the app's first migration. Changing it later requires careful data and foreign-key migrations.

---

## 3. Reference: Correct User References

| Situation | Correct approach |
|---|---|
| Model foreign key | `settings.AUTH_USER_MODEL` |
| Runtime lookup in view or service | `get_user_model()` |
| Reusable app migration dependency | `migrations.swappable_dependency(settings.AUTH_USER_MODEL)` |
| Tests | `get_user_model()` or `@override_settings(AUTH_USER_MODEL=...)` where appropriate |
| New user creation | `User.objects.create_user(...)` |
| Admin registration | Custom `UserAdmin` subclass based on Django's `UserAdmin` |

---

## 4. Comparison: Wrong and Right

```python
# WRONG: hard-coded built-in user makes project customisation fail
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
```

```python
# RIGHT: relation follows the configured user model
from django.conf import settings
from django.db import models

class Profile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
```

> [!warning]
> A project that migrated with the default user cannot simply set `AUTH_USER_MODEL` later. For learning, start a clean project; for a real production system, plan a staged migration and backups.

---

## 5. Admin Registration

```python
# accounts/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin

from .models import User


@admin.register(User)
class CustomUserAdmin(UserAdmin):
    fieldsets = UserAdmin.fieldsets + (("Profile", {"fields": ("display_name",)}),)
    add_fieldsets = UserAdmin.add_fieldsets + (("Profile", {"fields": ("display_name",)}),)
```

---

## 6. Testing and Checklist

```python
from django.contrib.auth import get_user_model
from django.test import TestCase


class CustomUserTests(TestCase):
    def test_user_can_store_display_name(self):
        User = get_user_model()
        user = User.objects.create_user(username="sam", password="safe-test-password", display_name="Sam")
        self.assertEqual(user.display_name, "Sam")
```

Before the first migration: app installed, `AUTH_USER_MODEL` set, model in initial migration, all user relations use swappable references. Check admin create/edit pages and `createsuperuser` too.

---

## 7. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Setting `AUTH_USER_MODEL` after migrations | Broken dependencies and user data migration | Decide at project start |
| Using `AbstractBaseUser` without required manager/admin | Missing user creation and admin behaviour | Prefer `AbstractUser` unless requirements demand otherwise |
| Importing default `User` in app code | Custom user incompatibility | `get_user_model()` / `AUTH_USER_MODEL` |
| Forgetting custom fields in `UserAdmin` | Fields absent in admin | Extend `fieldsets` and `add_fieldsets` |

---

## 8. Practice and Resources

- On a fresh project, add `display_name`, configure the custom model, migrate, create a superuser, and sign in to admin.
- Add an app model with a `settings.AUTH_USER_MODEL` foreign key.
- Django docs: [Customizing authentication](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/)
- Django docs: [Substituting a custom user model](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#substituting-a-custom-user-model)

---

## Summary

> [!success] Key takeaways
> - Choose a custom user model before the first migration; `AbstractUser` is the usual choice.
> - Set `AUTH_USER_MODEL = "accounts.User"` once and early.
> - Use `settings.AUTH_USER_MODEL` in relations and `get_user_model()` at runtime.
> - Extend Django's `UserAdmin` to expose custom fields.
> - Test user creation, admin, and relations on a fresh database.
> - Next: Note 04 protects views and objects with permission checks.
