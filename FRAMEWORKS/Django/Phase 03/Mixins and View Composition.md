> [!abstract] Goal
> Compose reusable view behaviour — login checks, permission checks, and form handling — from mixins, and order them correctly so access control cannot be bypassed.

---

## 1. What Mixins Are

A mixin is a small class that adds one behaviour to a view — for example, "require login" or "only the author may edit". You list mixins before the view class so the view inherits their behaviour without copying code. Django ships access mixins (`LoginRequiredMixin`, `PermissionRequiredMixin`, `UserPassesTestMixin`) and form mixins (`FormMixin`, `ModelFormMixin`, `ProcessFormView`) that the generic views are already built from.

It works like Lego bricks: each brick does one job, and the order you stack them matters.

| Term | Meaning |
|---|---|
| Mixin | A class providing one reusable behaviour, listed before the view class |
| MRO | Method Resolution Order — the order Python searches classes for a method; leftmost wins |
| Access mixin | A mixin that allows or denies access before the view runs |
| `dispatch` | The method mixins override to check access, then call `super().dispatch()` |

```mermaid
flowchart LR
    A["Request arrives"] --> B["Mixin checks access"]
    B -->|Allowed| C["View handler runs"]
    B -->|Denied| D["Redirect or 403"]
```

> [!note] Running example
> This note builds on the `Post` views from Note 01 in the `blog` app. No schema change — no `makemigrations` needed. It assumes a `User` model exists (Django's built-in auth user is enough for now; the custom user model comes in Phase 04).

---

## 2. Core Mechanics: The Smallest Working Mixin

Show it before explaining it. This view requires login before anything else happens.

```python
# blog/views.py
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from django.views.generic import CreateView

from .models import Post


class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")

    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)
```

What the code above does:

- `LoginRequiredMixin` is listed first, so its `dispatch` runs before `CreateView`'s.
- Anonymous users are redirected to the login page with `?next=/posts/new/`.
- `form_valid()` sets the author from the logged-in user — never trust a hidden form field for this.
- `super().form_valid(form)` saves the object and redirects to `success_url`.

> [!important]
> Mixins go on the left of the view class: `class MyView(LoginRequiredMixin, CreateView)`. The leftmost class wins in the MRO, so access checks run first.

### 2.1 The Access Mixins You Will Use

```python
# blog/views.py
from django.contrib.auth.mixins import (
    LoginRequiredMixin,
    PermissionRequiredMixin,
    UserPassesTestMixin,
)
from django.core.exceptions import PermissionDenied
from django.shortcuts import get_object_or_404
from django.urls import reverse_lazy
from django.views.generic import UpdateView

from .models import Post


class AuthorRequiredMixin(UserPassesTestMixin):
    """Only the author of a post may edit or delete it."""

    def test_func(self):
        post = get_object_or_404(Post, slug=self.kwargs["slug"])
        return post.author == self.request.user

    def handle_no_permission(self):
        raise PermissionDenied("You can only edit your own posts.")


class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, UpdateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")
    slug_field = "slug"
    slug_url_kwarg = "slug"
```

What the code above does:

- `LoginRequiredMixin` — redirects anonymous users to login.
- `PermissionRequiredMixin` — checks a Django permission such as `blog.change_post`.
- `UserPassesTestMixin` — calls your `test_func()`; return `True` to allow, `False` to deny.
- `AuthorRequiredMixin` — a custom mixin you write once and reuse on update and delete views.
- `handle_no_permission()` — customise the denial (here: 403 instead of a login redirect).

### 2.2 Form Mixins: How the Generic Views Are Built

You rarely use these directly, but knowing them explains how `CreateView` works under the hood.

| Mixin | What it provides |
|---|---|
| `ContextMixin` | `get_context_data()` — adds `form`, `object`, and `object_list` to context |
| `FormMixin` | `get_form()`, `form_valid()`, `form_invalid()` — form handling without a model |
| `ModelFormMixin` | Binds a form to a model instance; `get_success_url()` falls back to `get_absolute_url()` |
| `ProcessFormView` | `get()` renders the form; `post()` validates it |
| `BaseCreateView` / `BaseUpdateView` | Combine the above into the classes `CreateView` and `UpdateView` inherit from |

---

## 3. Reference: Access Mixins

| Mixin | Purpose | Default denial | Notes |
|---|---|---|---|
| `LoginRequiredMixin` | Require an authenticated user | Redirect to `settings.LOGIN_URL` | Set `login_url` or `redirect_field_name` to customise |
| `PermissionRequiredMixin` | Require a specific permission | 403 (or login redirect if anonymous) | Set `permission_required = "blog.change_post"`; `raise_exception = True` forces 403 |
| `UserPassesTestMixin` | Require your `test_func()` to pass | 403 (or login redirect if anonymous) | Implement `test_func()`; set `raise_exception = True` to always 403 |
| `AccessMixin` | Base class for all access mixins | — | Do not use directly; inherit from the specific mixins above |

> [!tip]
> Combine `LoginRequiredMixin` with `UserPassesTestMixin` for author-only pages: login first (so `request.user` is real), then the ownership test. Set `raise_exception = True` on the test mixin so logged-in non-owners get a clear 403 instead of a confusing login redirect.

---

## 4. Flow: How MRO Decides What Runs First

```mermaid
sequenceDiagram
    participant C as Client
    participant M as LoginRequiredMixin
    participant A as AuthorRequiredMixin
    participant V as UpdateView
    C->>M: dispatch
    M->>M: Is user logged in?
    M->>A: super dispatch
    A->>A: test_func passes?
    A->>V: super dispatch
    V-->>C: Rendered form or 403
```

Walk through the diagram:

1. Python builds the MRO from left to right: `LoginRequiredMixin`, then `AuthorRequiredMixin`, then `UpdateView`.
2. Each mixin's `dispatch` checks its condition, then calls `super().dispatch()` to pass control to the next class.
3. If any check fails, the chain stops — the view handler never runs.

> [!important]
> Every mixin must call `super().dispatch()` (or `super().get()`/`post()` where relevant). A mixin that forgets `super()` breaks the chain and silently disables every mixin after it.

---

## 5. Decision: Which Mixin for Which Check

```mermaid
flowchart TD
    A["What must be true to see this page?"] --> B{"Must be logged in?"}
    B -->|Yes| C["Add LoginRequiredMixin"]
    B -->|No| D{"Must have a named permission?"}
    D -->|Yes| E["Add PermissionRequiredMixin"]
    D -->|No| F{"Must own the object?"}
    F -->|Yes| G["Add UserPassesTestMixin with test_func"]
    F -->|No| H["No access mixin needed"]
```

| Situation | Best tool | Why |
|---|---|---|
| "New post" page | `LoginRequiredMixin` | Only logged-in users create content |
| "Edit post" page | `LoginRequiredMixin` + `UserPassesTestMixin` | Must be logged in and must own the post |
| Admin-only dashboard | `PermissionRequiredMixin` | Checks `blog.view_post` or a custom permission |
| Public list and detail pages | No mixin | Anyone may read; restrict writes instead |

| Good use | Bad use |
|---|---|
| One `AuthorRequiredMixin` reused on update and delete | Copy-pasting the ownership check into every view |
| `test_func()` using `get_object_or_404` | Checking ownership in the template with `{% if %}` (cosmetic only) |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: mixin listed after the view, so CreateView.dispatch runs first and the check is bypassed
class PostCreateView(CreateView, LoginRequiredMixin):
    model = Post
    fields = ["title", "body"]
```

```python
# RIGHT: mixin listed first, so its dispatch runs before the view handler
class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    fields = ["title", "body"]
```

> [!warning]
> Mixin order is not cosmetic. With the mixin on the right, the view's `dispatch` wins the MRO and the access check never runs — the page is silently public. This fails silently: no error, just missing security.

```python
# WRONG: ownership checked in the template, but the view still saves for anyone who posts directly
# blog/post_form.html
{% if post.author == user %}
    <form method="post">...</form>
{% endif %}
```

```python
# RIGHT: ownership enforced in the view with a mixin; the template only reflects the decision
class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, UpdateView):
    model = Post
    fields = ["title", "body", "status"]
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** The same check copy-pasted into two views.

```python
# blog/views.py (before)
from django.shortcuts import get_object_or_404
from django.views.generic import DeleteView, UpdateView

from .models import Post


class PostUpdateView(UpdateView):
    model = Post
    fields = ["title", "body", "status"]

    def dispatch(self, request, *args, **kwargs):
        post = get_object_or_404(Post, slug=kwargs["slug"])
        if post.author != request.user:
            raise PermissionDenied
        return super().dispatch(request, *args, **kwargs)


class PostDeleteView(DeleteView):
    model = Post

    def dispatch(self, request, *args, **kwargs):
        post = get_object_or_404(Post, slug=kwargs["slug"])
        if post.author != request.user:
            raise PermissionDenied
        return super().dispatch(request, *args, **kwargs)
```

**Step 2: the change.** Extract the check into one mixin and reuse it.

```python
# blog/views.py (after)
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.shortcuts import get_object_or_404
from django.views.generic import DeleteView, UpdateView

from .models import Post


class AuthorRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        post = get_object_or_404(Post, slug=self.kwargs["slug"])
        return post.author == self.request.user


class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, UpdateView):
    model = Post
    fields = ["title", "body", "status"]


class PostDeleteView(LoginRequiredMixin, AuthorRequiredMixin, DeleteView):
    model = Post
```

**Step 3: result.**

```text
Anonymous user -> redirected to login
Logged-in non-author -> 403 Forbidden
Author -> form rendered normally
Ownership logic exists in exactly one place
```

The behaviour is identical, but the rule now lives in one mixin. Change the rule once and both views update.

---

## 8. Putting It Together

```python
# blog/views.py
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.shortcuts import get_object_or_404
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView, UpdateView

from .models import Post


class AuthorRequiredMixin(UserPassesTestMixin):
    """Only the author may edit or delete a post."""

    def test_func(self):
        post = get_object_or_404(Post, slug=self.kwargs["slug"])
        return post.author == self.request.user


class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")

    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)


class PostUpdateView(LoginRequiredMixin, AuthorRequiredMixin, UpdateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")
    slug_field = "slug"
    slug_url_kwarg = "slug"


class PostDeleteView(LoginRequiredMixin, AuthorRequiredMixin, DeleteView):
    model = Post
    success_url = reverse_lazy("post-list")
    slug_field = "slug"
    slug_url_kwarg = "slug"
```

Design notes:

- `LoginRequiredMixin` always comes first so `request.user` is authenticated before `test_func()` compares it.
- `form_valid()` sets `author` server-side; the form never exposes an author field.
- Full permission design (groups, custom permissions, `django-allauth`) is Phase 04 — this note teaches the composition pattern.

---

## 9. Testing Mixins

```python
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse

from blog.models import Post

User = get_user_model()


class PostUpdateViewAccessTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.author = User.objects.create_user(username="author", password="pw")
        cls.other = User.objects.create_user(username="other", password="pw")
        cls.post = Post.objects.create(
            title="Mine", slug="mine", body="...", author=cls.author, status="draft"
        )

    def test_anonymous_user_is_redirected_to_login(self):
        response = self.client.get(reverse("post-update", kwargs={"slug": "mine"}))
        self.assertEqual(response.status_code, 302)
        self.assertIn("/accounts/login/", response.url)

    def test_non_author_gets_403(self):
        self.client.force_login(self.other)
        response = self.client.get(reverse("post-update", kwargs={"slug": "mine"}))
        self.assertEqual(response.status_code, 403)

    def test_author_can_open_form(self):
        self.client.force_login(self.author)
        response = self.client.get(reverse("post-update", kwargs={"slug": "mine"}))
        self.assertEqual(response.status_code, 200)
```

- Test all three cases: anonymous, wrong user, right user. A mixin test with only the happy path proves nothing.
- Use `force_login()` instead of posting credentials — it is faster and isolates the access logic.
- A trap: if `test_func()` raises `Post.DoesNotExist` instead of returning `False`, use `get_object_or_404` so bad slugs return 404, not 500.

---

## 10. Debugging Checklist

1. Page is public when it should not be — check mixin order; the mixin must be left of the view class.
2. Everyone gets redirected to login, even logged-in users — check `LOGIN_URL` and that the user is actually authenticated (`request.user.is_authenticated`).
3. Everyone gets 403, including the author — check `test_func()` logic and that `self.kwargs` contains the expected key (`slug` vs `pk`).
4. `ImproperlyConfigured: Using UserPassesTestMixin without test_func` — you forgot to implement `test_func()`.
5. Mixin behaviour disappears after adding another mixin — a mixin in the chain forgot `super().dispatch()`.
6. `PermissionDenied` raised but no 403 page — normal; Django renders a default 403. Customise with a `403.html` template.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Mixin listed after the view class | Access check never runs; page silently public | List mixins first: `class V(LoginRequiredMixin, CreateView)` |
| Forgetting `super()` in a custom mixin | Chain breaks; later mixins and view never run | Always call `super().dispatch(...)` |
| Setting `author` from a form field | Users can forge authorship by editing HTML | Set `form.instance.author = request.user` in `form_valid()` |
| Checking permissions only in templates | Direct POSTs bypass the check entirely | Enforce in the view with a mixin |
| Using `Post.objects.get()` in `test_func()` | Missing object raises 500 instead of 404 | Use `get_object_or_404()` |
| Putting `UserPassesTestMixin` before `LoginRequiredMixin` | Anonymous users hit the test before login redirect logic | Login mixin first, test mixin second |

---

## 12. Practice Exercises

- Easy: add `LoginRequiredMixin` to `PostCreateView` and confirm anonymous users are redirected.
- Easy: print the MRO of `PostUpdateView` and explain which `dispatch` runs first.
- Medium: break it on purpose — move the mixin after the view class and write down what happens.
- Medium: write the three-case access test from Section 9 for the delete view.
- Medium: add `PermissionRequiredMixin` with `blog.change_post` and test it with a user who lacks the permission.
- Hard: combine this note with Note 04 — set `author` in `form_valid()` using a `ModelForm` instead of `fields`.
- Hard: apply author-only editing to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [access mixins reference](https://docs.djangoproject.com/en/5.2/ref/contrib/auth/mixins/)
- Django docs, [using the Django authentication system](https://docs.djangoproject.com/en/5.2/topics/auth/default/)
- Django docs, [class-based view mixins](https://docs.djangoproject.com/en/5.2/ref/class-based-views/mixins/)
- Django docs, [permission_required decorator](https://docs.djangoproject.com/en/5.2/topics/auth/default/#the-permission-required-decorator)

---

## Summary

> [!success] Key takeaways
> - Mixins add one behaviour each; list them before the view class so their `dispatch` runs first.
> - `LoginRequiredMixin`, `PermissionRequiredMixin`, and `UserPassesTestMixin` cover almost every access check.
> - Write custom rules once as a mixin (for example `AuthorRequiredMixin`) and reuse them.
> - Every mixin must call `super().dispatch()` or the chain breaks silently.
> - Test anonymous, wrong-user, and right-user cases for every protected view.
> - Next: Note 03 decides when a function-based view is clearer than a class-based view.

---