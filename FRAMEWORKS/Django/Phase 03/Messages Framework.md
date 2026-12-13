> [!abstract] Goal
> Show users what happened after an action — success, error, and info feedback — with Django's messages framework, rendered once in the base template.

---

## 1. What the Messages Framework Is

The messages framework lets a view leave a short note for the user — "Post created", "Something went wrong" — that survives the redirect and appears on the next page. Messages are stored in the session (or cookies), rendered by a template loop, and then discarded. They are the standard way to confirm actions that end in a redirect, where there is no response body to carry the feedback.

It works like a sticky note left on the next page: written in one place, read in another, then thrown away.

| Term | Meaning |
|---|---|
| Message | A short note with a level (success, error, info, etc.) and text |
| Level | Severity of the message: `DEBUG`, `INFO`, `SUCCESS`, `WARNING`, `ERROR` |
| Storage | Where messages wait between requests — session or cookie |
| `messages.success()` etc. | Helper functions that queue a message at a given level |
| `{% for message in messages %}` | Template loop that renders and consumes queued messages |

```mermaid
flowchart LR
    A["View queues a message"] --> B["Redirect to next page"]
    B --> C["Base template renders messages"]
    C --> D["Messages discarded"]
```

> [!note] Running example
> This note builds on the `Post` create/update/delete views from Note 01 in the `blog` app. No schema change — no `makemigrations` needed. It requires `MessageMiddleware` and the messages context processor in `config/settings.py` (both enabled by default in a fresh project).

---

## 2. Core Mechanics: The Smallest Working Message

Show it before explaining it. First, the view queues a message.

```python
# blog/views.py
from django.contrib import messages
from django.shortcuts import redirect, render

from .forms import PostForm


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            messages.success(request, "Post created successfully.")
            return redirect("post-list")
        messages.error(request, "Please fix the errors below.")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```html
{# templates/base.html #}
{% if messages %}
    <ul class="messages">
        {% for message in messages %}
            <li class="{{ message.tags }}">{{ message }}</li>
        {% endfor %}
    </ul>
{% endif %}
```

What the code above does:

- `messages.success(request, ...)` queues a message in the session storage.
- The redirect carries the message to the next request — the user sees it on the list page.
- The base template loop renders every queued message and consumes it (each message shows exactly once).
- `message.tags` gives the level as a CSS class (`success`, `error`, ...) for styling.

> [!important]
> Messages must be rendered in a template that every page extends — usually `base.html`. A message queued in a view whose template never loops over `messages` is silently discarded.

### 2.1 The Five Levels

```python
# blog/views.py
from django.contrib import messages


def example(request):
    messages.debug(request, "Debug information.")
    messages.info(request, "Post saved as a draft.")
    messages.success(request, "Post published.")
    messages.warning(request, "Post has no cover image.")
    messages.error(request, "Could not publish this post.")
```

What each level does:

- `debug` — developer-only detail; hidden by default (see `MESSAGE_LEVEL` in Section 3).
- `info` — neutral information.
- `success` — the action worked.
- `warning` — the action worked, but something is off.
- `error` — the action failed.

### 2.2 Messages in Class-Based Views

```python
# blog/views.py
from django.contrib import messages
from django.contrib.messages.views import SuccessMessageMixin
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView

from .models import Post


class PostCreateView(SuccessMessageMixin, CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")
    success_message = "Post created successfully."


class PostDeleteView(SuccessMessageMixin, DeleteView):
    model = Post
    success_url = reverse_lazy("post-list")
    success_message = "Post deleted."
```

What the code above does:

- `SuccessMessageMixin` queues `success_message` after a successful POST — no `form_valid()` override needed.
- It works with `CreateView`, `UpdateView`, and `DeleteView`.
- For custom messages (for example, including the post title), override `form_valid()` and call `messages.success()` directly.

---

## 3. Reference: Settings and Helpers

| Option | Purpose | Default | Notes |
|---|---|---|---|
| `MessageMiddleware` | Moves messages between requests | Enabled by default | Must be in `MIDDLEWARE` |
| `messages` context processor | Exposes `messages` to templates | Enabled by default | Must be in `TEMPLATES` `context_processors` |
| `MESSAGE_STORAGE` | Storage backend | Session storage | Use cookie storage for stateless setups |
| `MESSAGE_LEVEL` | Minimum level shown | `INFO` | Set to `DEBUG` to see debug messages |
| `MESSAGE_TAGS` | Custom CSS tags per level | Built-in tags | Map levels to your CSS framework's classes |
| `messages.add_message(request, level, text)` | Queue a message at any level | — | The generic form behind the helpers |
| `messages.get_messages(request)` | Retrieve and consume messages | — | Rarely needed in views; templates do this |
| `SuccessMessageMixin` | Auto-queue a success message in CBVs | — | Set `success_message` on the view |

> [!tip]
> Map message tags to your CSS framework in `settings.py` so templates stay clean:
>
> ```python
> from django.contrib.messages import constants as message_constants
>
> MESSAGE_TAGS = {
>     message_constants.DEBUG: "debug",
>     message_constants.INFO: "info",
>     message_constants.SUCCESS: "success",
>     message_constants.WARNING: "warning",
>     message_constants.ERROR: "danger",  # Bootstrap uses "danger", not "error"
> }
> ```

---

## 4. Flow: How a Message Survives a Redirect

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant S as Session storage
    participant T as Base template
    C->>V: POST /posts/new/
    V->>S: Queue success message
    V-->>C: 302 redirect to /posts/
    C->>V: GET /posts/
    V->>T: Render with messages in context
    T-->>C: Page with message displayed
    T->>S: Messages consumed and discarded
```

Walk through the diagram:

1. The view queues the message, then redirects — the message waits in the session.
2. The next request renders the base template, which loops over `messages`.
3. Rendering consumes the messages, so they never appear twice.

> [!important]
> A message is consumed the first time it is rendered. If two templates loop over `messages` on the same page, only the first loop sees them.

---

## 5. Decision: Messages, Form Errors, or Context Variables

```mermaid
flowchart TD
    A["How does the user learn the result?"] --> B{"Did a form fail validation?"}
    B -->|Yes| C["Use form errors, not messages"]
    B -->|No| D{"Does the view redirect?"}
    D -->|Yes| E["Use messages framework"]
    D -->|No| F["Pass it in context"]
```

| Situation | Best tool | Why |
|---|---|---|
| Post created, then redirect to list | `messages.success()` | Feedback must survive the redirect |
| Form submitted with invalid fields | Form errors | Errors belong next to their fields |
| Delete confirmed, then redirect | `messages.success()` | Same redirect problem |
| Data needed by the current template only | Context variable | No redirect involved |
| API response | JSON response body | Messages are for HTML pages (Phase 05 covers APIs) |

| Good use | Bad use |
|---|---|
| One loop in `base.html` for all pages | Copy-pasting the loop into every template |
| `SuccessMessageMixin` on CRUD views | Manually passing `{"message": "..."}` through a redirect (impossible) |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: tries to pass feedback through the redirect — redirects carry no context
def post_create(request):
    form = PostForm(request.POST)
    if form.is_valid():
        form.save()
        return redirect("post-list", {"message": "Post created."})  # Silently ignored
    return render(request, "blog/post_form.html", {"form": form})
```

```python
# RIGHT: queues the message in storage, so it survives the redirect
def post_create(request):
    form = PostForm(request.POST)
    if form.is_valid():
        form.save()
        messages.success(request, "Post created successfully.")
        return redirect("post-list")
    return render(request, "blog/post_form.html", {"form": form})
```

> [!warning]
> The WRONG version fails silently: `redirect()` ignores the extra argument, no message appears, and nothing raises an error. The user lands on the list page with no confirmation — and assumes the save may have failed.

```python
# WRONG: message loop missing from the base template — messages queued but never shown
# templates/base.html (no messages loop)
{% block content %}{% endblock %}
```

```python
# RIGHT: single loop in base.html, inherited by every page
{% if messages %}
    <ul class="messages">
        {% for message in messages %}
            <li class="{{ message.tags }}">{{ message }}</li>
        {% endfor %}
    </ul>
{% endif %}
{% block content %}{% endblock %}
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** A create view with no feedback — the user lands on the list and guesses.

```python
# blog/views.py (before)
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

**Step 2: the change.** Queue a message before the redirect.

```python
# blog/views.py (after)
from django.contrib import messages


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            messages.success(request, "Post created successfully.")
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

**Step 3: result.**

```text
POST /posts/new/ -> 302 redirect to /posts/
GET /posts/      -> list page with a green "Post created successfully." banner
Refresh          -> banner gone (message consumed after first render)
```

The user now knows the action worked, and the feedback appears exactly once.

---

## 8. Putting It Together

```python
# blog/views.py
from django.contrib import messages
from django.contrib.messages.views import SuccessMessageMixin
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView

from .models import Post


class PostCreateView(SuccessMessageMixin, CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")
    success_message = "Post created successfully."


class PostDeleteView(SuccessMessageMixin, DeleteView):
    model = Post
    success_url = reverse_lazy("post-list")
    success_message = "Post deleted."
```

```html
{# templates/base.html #}
<!DOCTYPE html>
<html>
<body>
    {% if messages %}
        <ul class="messages">
            {% for message in messages %}
                <li class="{{ message.tags }}">{{ message }}</li>
            {% endfor %}
        </ul>
    {% endif %}
    {% block content %}{% endblock %}
</body>
</html>
```

Design notes:

- `SuccessMessageMixin` covers the happy path; error feedback for invalid forms comes from form errors (Note 04), not messages.
- The loop lives in `base.html` so every page inherits it — including the admin, which has its own messages display.
- Custom message text per object (for example, the post title) needs a `form_valid()` override instead of the mixin.

---

## 9. Testing Messages

```python
from django.test import TestCase
from django.urls import reverse

from blog.models import Post


class PostMessageTests(TestCase):
    def test_create_shows_success_message(self):
        response = self.client.post(
            reverse("post-create"),
            {"title": "Hello", "body": "Hello world post", "status": "draft"},
            follow=True,
        )
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Post created successfully.")
        messages = list(response.context["messages"])
        self.assertEqual(len(messages), 1)
        self.assertEqual(str(messages[0]), "Post created successfully.")

    def test_message_appears_only_once(self):
        self.client.post(
            reverse("post-create"),
            {"title": "Hello", "body": "Hello world post", "status": "draft"},
        )
        first = self.client.get(reverse("post-list"))
        self.assertContains(first, "Post created successfully.")
        second = self.client.get(reverse("post-list"))
        self.assertNotContains(second, "Post created successfully.")
```

- Use `follow=True` to follow the redirect and assert on the final page.
- Assert on `response.context["messages"]` for precision, and on rendered text for integration.
- A trap: messages are consumed on render, so asserting twice on the same response can fail — fetch the context once.

---

## 10. Debugging Checklist

1. Message queued but never shown — the template does not loop over `messages`, or the page does not extend `base.html`.
2. `messages` is empty in the template — `MessageMiddleware` or the context processor missing from `settings.py`.
3. Message shows twice — two templates loop over `messages` on the same page; keep the loop in `base.html` only.
4. Debug messages never appear — `MESSAGE_LEVEL` defaults to `INFO`; set it to `DEBUG` in development.
5. Message disappears before the user sees it — an intermediate page rendered the loop and consumed it; remove loops from intermediate templates.
6. `message.tags` gives the wrong CSS class — customise with `MESSAGE_TAGS` in `settings.py`.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Passing feedback through `redirect()` | Silently ignored; no message shown | Use `messages.success()` before redirecting |
| No messages loop in templates | Messages queued but discarded unseen | Add the loop to `base.html` |
| Looping over `messages` in two templates | Second loop sees nothing; confusing behaviour | Loop only in `base.html` |
| Using messages for form errors | Errors detached from their fields | Use form errors for validation failures |
| Forgetting `follow=True` in tests | Assertions run on the 302, not the page | Follow redirects when testing messages |
| Expecting messages in API responses | Messages are HTML-only | Return feedback in the JSON body (Phase 05) |

---

## 12. Practice Exercises

- Easy: add a success message to post creation and confirm it appears once.
- Easy: add an error message for invalid form submissions.
- Medium: break it on purpose — remove the loop from `base.html` and write down what happens.
- Medium: write a test asserting the message appears exactly once.
- Medium: convert a view to `SuccessMessageMixin` and compare the code.
- Hard: combine this note with Note 10 — confirm admin actions show messages too.
- Hard: apply messages to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [messages framework guide](https://docs.djangoproject.com/en/5.2/ref/contrib/messages/)
- Django docs, [SuccessMessageMixin reference](https://docs.djangoproject.com/en/5.2/ref/contrib/messages/#django.contrib.messages.views.SuccessMessageMixin)
- Django docs, [message levels and tags](https://docs.djangoproject.com/en/5.2/ref/contrib/messages/#message-levels)

---

## Summary

> [!success] Key takeaways
> - Messages queue feedback in storage so it survives a redirect and renders on the next page.
> - Render them once in `base.html` with `{% for message in messages %}` — each shows exactly once.
> - Use `messages.success()` in FBVs and `SuccessMessageMixin` in CBVs.
> - Form errors handle validation failures; messages handle action outcomes.
> - Test with `follow=True` and assert on `response.context["messages"]`.
> - Next: Note 10 turns the built-in admin into a customised dashboard.
