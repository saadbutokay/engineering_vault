> [!abstract] Goal
> Require login and permissions in function- and class-based views, and scope object access so users cannot access records they do not own.

---

## 1. Authentication Is Not Authorization

`login_required` confirms a user has signed in; it does not decide which records they may see. Django's `permission_required` checks model permissions. For per-object ownership, filter the queryset or implement an object-level check. Always enforce access on the server; hiding a button is not security.

| Tool | Purpose |
|---|---|
| `login_required` | Require authentication for an FBV |
| `LoginRequiredMixin` | Require authentication for a CBV |
| `permission_required` | Require a named permission in an FBV |
| `PermissionRequiredMixin` | Require permission(s) in a CBV |
| `UserPassesTestMixin` | Custom condition, including ownership |

> [!note] Running example
> Protect the `Post` model in `blog`; no schema changes.

---

## 2. Core Mechanics: Function-Based Views

```python
# blog/views.py
from django.contrib.auth.decorators import login_required, permission_required
from django.shortcuts import get_object_or_404

from .models import Post


@login_required
def my_posts(request):
    return Post.objects.filter(author=request.user)


@permission_required("blog.change_post", raise_exception=True)
def edit_post(request, pk):
    post = get_object_or_404(Post, pk=pk, author=request.user)
    # process the form
```

The permission answers whether the user may change posts generally; the owner filter restricts this particular post. `raise_exception=True` returns 403 instead of redirecting to login for an authenticated but unauthorized user.

> [!important]
> Apply authentication, permission, and object ownership checks independently when each is relevant.

---

## 3. Class-Based Views and Mixins

```python
# blog/views.py
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin
from django.views.generic import UpdateView

from .models import Post


class PostUpdateView(LoginRequiredMixin, PermissionRequiredMixin, UpdateView):
    model = Post
    fields = ["title", "body", "status"]
    permission_required = "blog.change_post"

    def get_queryset(self):
        return Post.objects.filter(author=self.request.user)
```

Mixins go before the view class so their dispatch checks run. `get_queryset()` limits both object lookup and access; an outsider receives 404 rather than learning the object's existence.

---

## 4. Wrong and Right

```python
# WRONG: template hides edit link, but endpoint still accepts direct requests
if request.user.is_authenticated:
    post.save()
```

```python
# RIGHT: enforce permission and ownership in the view
if not request.user.has_perm("blog.change_post"):
    raise PermissionDenied
post = get_object_or_404(Post, pk=pk, author=request.user)
```

> [!warning]
> Direct HTTP requests bypass templates and JavaScript. Only server-side authorization protects an action.

---

## 5. Decision and Testing

Use model permissions for capabilities shared across objects; use ownership filtering for per-user records; use groups to assign permissions to roles. Test anonymous redirect, authenticated denial, authorized access, and cross-owner denial.

```python
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse


class PostAccessTests(TestCase):
    def test_other_author_cannot_edit_post(self):
        User = get_user_model()
        owner = User.objects.create_user(username="owner", password="pw")
        stranger = User.objects.create_user(username="stranger", password="pw")
        post = Post.objects.create(title="Secret", slug="secret", author=owner)
        self.client.force_login(stranger)
        response = self.client.get(reverse("post-update", kwargs={"slug": post.slug}))
        self.assertIn(response.status_code, (403, 404))
```

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| `login_required` only | Any logged-in user can access any object | Scope object querysets |
| Hiding controls in templates only | Direct request bypasses UI | Check permissions in the view |
| Wrong CBV mixin order | Access check may not run | Put access mixins left of view class |
| Forgetting `super().dispatch()` in custom mixin | Later checks bypassed | Delegate through MRO |
| Assuming core permissions are object-level | Users can modify others' records | Owner filter or object-permission library |

---

## 7. Practice and Resources

- Protect create, update, and delete routes; test anonymous, unauthorized, and owner paths.
- Add an `Editors` group and grant `change_post` via admin.
- Django docs: [Using the authentication system](https://docs.djangoproject.com/en/5.2/topics/auth/default/)
- Django docs: [Authentication mixins](https://docs.djangoproject.com/en/5.2/topics/auth/default/#the-loginrequired-mixin)

---

## Summary

> [!success] Key takeaways
> - Login proves identity; permissions authorize capabilities; querysets restrict specific objects.
> - Use decorators for FBVs and mixins for CBVs.
> - Enforce every check on the server, never only in templates.
> - Test cross-user access explicitly.
> - Next: Note 05 explains session and cookie state.
