> [!abstract] Goal
> Explain Django's built-in user, group, permission, and authentication concepts, then use the correct user-model references in application code.

---

## 1. Identity, Authentication, Authorization

Django's auth system provides a user model and tools to authenticate users and authorize actions. A user is an identity record; authentication verifies credentials; authorization checks permissions. Groups collect users and can receive permissions as a unit.

| Concept | Meaning |
|---|---|
| User | Account identity and authentication state |
| Group | Named collection of users, often a role |
| Permission | Capability such as `change_post` on a model |
| Authentication backend | Strategy used to verify credentials |
| `is_authenticated` | Boolean indicating an authenticated request user |

```mermaid
flowchart LR
    A["Credentials"] --> B["Authentication backend"]
    B --> C["User identity"]
    C --> D["Permission check"]
    D --> E["Allow or deny action"]
```

> [!note] Running example
> Use the project's configured user model and the `Post` model in `blog`. This note adds no schema changes.

---

## 2. Core Mechanics: Referencing the User

```python
# blog/models.py
from django.conf import settings
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
```

```python
# blog/views.py
from django.contrib.auth import get_user_model

User = get_user_model()


def profile_summary(request):
    if request.user.is_authenticated:
        return f"Signed in as {request.user.get_username()}"
    return "Anonymous visitor"
```

What the code above does:

- `settings.AUTH_USER_MODEL` is the correct string reference in model relations and swappable dependencies.
- `get_user_model()` returns the active model at runtime.
- `request.user` is the authenticated user or an `AnonymousUser` object.

> [!important]
> Do not import `django.contrib.auth.models.User` directly in reusable application code. The project may use a custom user model.

---

## 3. Permissions and Groups

Django creates default `add`, `change`, `delete`, and `view` permissions for each model. You can grant them to users or groups through the admin or code. A user can check `user.has_perm("blog.change_post")`; superusers pass permission checks by default.

| API | Purpose |
|---|---|
| `user.has_perm("app.codename")` | Check one permission |
| `user.has_perms([...])` | Check several permissions |
| `user.groups.add(group)` | Assign a group |
| `group.permissions.add(permission)` | Grant a permission to a group |
| `Permission.objects.get(...)` | Find a permission record |

---

## 4. Comparison: Wrong Way and Right Way

```python
# WRONG: hard-coded default model breaks when AUTH_USER_MODEL is swapped
from django.contrib.auth.models import User
```

```python
# RIGHT: use the configured model
from django.contrib.auth import get_user_model

User = get_user_model()
```

> [!warning]
> A direct import may work in a default project and fail only after customisation or in a reusable app. Use the swappable reference consistently.

---

## 5. Worked Example: Grant a Group Permission

```python
# WRONG: treat a group name as proof that a user may edit
if request.user.groups.filter(name="Editors").exists():
    publish_post(post)
```

```python
# RIGHT: check the capability being exercised
if request.user.has_perm("blog.change_post"):
    publish_post(post)
```

Groups should be a convenient way to assign permissions, not a substitute for defining the required capability. Object-level permissions are not included in Django's core model-permission system; scope objects separately or use an appropriate extension.

---

## 6. Testing Auth Concepts

```python
from django.contrib.auth import get_user_model
from django.test import TestCase


class AuthSystemTests(TestCase):
    def test_user_is_anonymous_before_login(self):
        response = self.client.get("/")
        self.assertFalse(response.wsgi_request.user.is_authenticated)

    def test_user_model_is_configured(self):
        User = get_user_model()
        self.assertTrue(User._meta.label)
```

Test permission outcomes through protected views too; checking the model's permission table alone does not prove the view enforces access.

---

## 7. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Importing default `User` directly | Custom user compatibility breaks | Use `get_user_model()` / `AUTH_USER_MODEL` |
| Treating authentication as authorization | Logged-in users can perform unintended actions | Check required permissions and ownership |
| Assuming groups provide object-level permissions | User may edit another user's object | Filter by owner or use object-permission tooling |
| Checking permissions only in templates | Direct requests bypass hidden controls | Enforce in view and queryset |

---

## 8. Practice and Resources

- Create a group named `Editors`, grant `change_post`, and assign a test user.
- Check `has_perm()` in a Django shell and through a protected view.
- Django docs: [Using the Django authentication system](https://docs.djangoproject.com/en/5.2/topics/auth/)
- Django docs: [User model reference](https://docs.djangoproject.com/en/5.2/ref/contrib/auth/)
- Django docs: [Permissions and authorization](https://docs.djangoproject.com/en/5.2/topics/auth/default/#permissions-and-authorization)

---

## Summary

> [!success] Key takeaways
> - Users identify accounts; authentication verifies them; authorization checks capabilities.
> - Reference users through `settings.AUTH_USER_MODEL` in models and `get_user_model()` at runtime.
> - Groups simplify permission assignment; permissions should represent capabilities.
> - Core Django permissions are model-level, not per-object.
> - Test access through the actual view, not only by inspecting permission records.
> - Next: Note 02 wires login, logout, and password reset flows.
