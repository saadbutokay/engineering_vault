Until now, the only way we could create or edit database records was through the `manage.py shell` or the back-office Django Admin (`/admin/`).

Now we need to let regular users on our public website create posts, submit contact inquiries, and update their data.

### Why You Should Never Trust Raw `request.POST` Directly
A beginner might be tempted to write a view like this:
```python
# DANGEROUS ANTI-PATTERN — NEVER DO THIS IN PRODUCTION!
def bad_create_post(request):
    Post.objects.create(
        title=request.POST["title"],
        views_count=request.POST["views_count"],  # What if user sends "abc" or "-9999"?
    )
```

Why is this dangerous?
1. **Everything in `request.POST` is a raw string.** If a field expects an integer, a `Decimal`, or a `datetime`, raw strings can crash your code or corrupt data.
2. **Client-side HTML validation (`required`, `maxlength`, `type="email"`) can be bypassed in 2 seconds.** Anyone can open browser DevTools or use `curl` / Postman to send malicious payloads straight to your URL.
3. **Missing keys raise `KeyError` (`500 Internal Server Error`).**


Django's **Forms Framework (`django.forms`)** solves all of this by doing **four jobs** automatically:
1. **Renders HTML `<input>` tags** (with labels, help text, and accessibility attributes).
2. **Sanitizes & Normalizes types** (converts `"2025-05-10"` → `datetime.date(2025, 5, 10)`, `"19.99"` → `Decimal("19.99")`, strips whitespace).
3. **Validates business rules** and collects structured error messages per field.
4. **Maps validated data directly into Database Models** (`ModelForm`).

---
## 1. Handling HTML Forms
`GET` vs. `POST` & The PRG Pattern.

### 1. When to Use `GET` vs. `POST` in Forms

| Form Method | Where Data Travels | Use Case in Django |
| :--- | :--- | :--- |
| **`method="GET"`** | URL Query String (`?q=django&sort=new`) | **Read-only actions:** Search bars, category filters, pagination. Bookmarkable and shareable! |
| **`method="POST"`** | HTTP Request Body | **Write/State-changing actions:** Creating, updating, or deleting database records, logging in, sending emails. |

---
### 2. The Industrial "PRG" Pattern (Post / Redirect / Get)
In Django, a single Function-Based View typically handles **both** displaying the blank form (`GET`) and processing the submitted form (`POST`).

What happens if a user submits a `POST` form to create a blog post, and your view simply returns `render(request, "success.html")` (`200 OK`) instead of redirecting?

*   If the user presses **Refresh (`F5`)** in their browser, the browser pops up *"Confirm Form Resubmission"* and **sends the exact same `POST` request a second time—creating a duplicate row in your database!**

To prevent duplicate submissions, industrial web applications **always** follow the **Post / Redirect / Get (PRG)** pattern:
```
┌───────────────────────────────────────────────────────────────────────────┐│                   THE POST / REDIRECT / GET (PRG) LIFECYCLE               │
└───────────────────────────────────────────────────────────────────────────┘

  1. User clicks "New Post" link:
     Browser ──(GET /blog/new/)──────────────► Django View (post_create)
     Browser ◄─(200 OK + Empty Form HTML)───── Django View

  2. User fills form & clicks "Submit" (WITH INVALID DATA):
     Browser ──(POST /blog/new/ + bad data)──► Django View (form.is_valid() == False)
     Browser ◄─(200 OK + Form w/ Errors)────── Django View (Re-renders same template
                                               with user's typed values + red errors!)

  3. User fixes errors & clicks "Submit" (WITH VALID DATA):
     Browser ──(POST /blog/new/ + good data)─► Django View (form.is_valid() == True)
                                               ├── Saves new Post #42 to Database!
     Browser ◄─(302 Redirect: /blog/posts/42/)─┘

  4. Browser automatically follows the 302 Redirect:
     Browser ──(GET /blog/posts/42/)─────────► Django View (post_detail)
     Browser ◄─(200 OK + Post #42 HTML)─────── Django View
     (Now if the user refreshes the page, it only refreshes GET /blog/posts/42/!)
```

---
## 2. CSRF Protection
How It Works & Why `{% csrf_token %}` is Required?

Browsers automatically attach cookies (like your login `sessionid`) to every request sent to your domain.

### 1. How a Cross-Site Request Forgery (CSRF) Attack Works
Imagine you are logged into `mybank.com` (so your browser holds a valid `sessionid` cookie for `mybank.com`). Without logging out, you open a new tab and visit `evil-memes.com`.

Hidden inside `evil-memes.com` is an invisible HTML form that automatically submits itself via JavaScript:

```html
<!-- Hidden on evil-memes.com -->
<form action="https://mybank.com/transfer/" method="POST">
    <input type="hidden" name="to_account" value="HACKER_999">
    <input type="hidden" name="amount" value="5000">
</form>
<script>document.forms[0].submit();</script>
```

If `mybank.com` only checks your `sessionid` cookie, it thinks **you** intentionally submitted that transfer form!

---

### 2. How Django's `CsrfViewMiddleware` Stops CSRF Dead in Its Tracks
Django has `"django.middleware.csrf.CsrfViewMiddleware"` enabled by default in `settings.py`. Whenever you put **`{% csrf_token %}`** inside a `<form method="POST">`:

```
┌───────────────────────────────────────────────────────────────────────────┐
│ 1. On GET /transfer/:                                                     │
│    - Django sets a cookie in your browser: csrftoken = <Secret_A>         │
│    - {% csrf_token %} renders a hidden input inside your HTML form:       │
│      <input type="hidden" name="csrfmiddlewaretoken" value="<Secret_B>">  │
├───────────────────────────────────────────────────────────────────────────┤
│ 2. Why evil-memes.com CANNOT fake this:                                   │
│    - Browser security (Same-Origin Policy) prevents evil-memes.com from   │
│      reading your mybank.com cookies or reading mybank.com's HTML!        │
│    - So evil-memes.com cannot know the secret value inside the hidden     │
│      input field!                                                         │
├───────────────────────────────────────────────────────────────────────────┤
│ 3. On POST /transfer/:                                                    │
│    - Django's CsrfViewMiddleware checks that the hidden input token       │
│      cryptographically matches the csrftoken cookie.                      │
│    - If missing or mismatched -> Immediately rejects with 403 Forbidden!  │
└───────────────────────────────────────────────────────────────────────────┘
```

**Rule:** Every `<form method="POST">` in your Django templates **must** include `{% csrf_token %}` right inside the opening `<form>` tag:

```html
<form action="" method="POST">
    {% csrf_token %}
    <!-- form inputs here -->
    <button type="submit">Submit</button>
</form>
```

---

## 3. Django Forms
You use **`forms.Form`** when the form does **not** directly map to a single database model—for example: a **Contact Us form** (which sends an email), a **Login form**, or an **Advanced Search filter form**.

### 1. Defining a `forms.Form` Class (`Fields` vs. `Widgets`)

In `django.forms`, remember the distinction between a **Field** and a **Widget**:

*   **Form Field (`forms.CharField`, `forms.EmailField`)**: Controls **Backend Validation Logic** (e.g., is this required? Is it a valid email address? Is it <= 100 chars?).
*   **Widget (`forms.Textarea`, `forms.PasswordInput`)**: Controls **HTML Rendering** (what `<input>` or `<textarea>` tag and CSS classes are output in the browser).

```python
# Example inside blog/forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(
        max_length=100,
        label="Your Full Name",
        widget=forms.TextInput(attrs={"placeholder": "Alice Smith", "class": "form-input"}),
    )
    email = forms.EmailField(
        label="Your Email Address",
        help_text="We will never share your email with anyone.",
        widget=forms.EmailInput(attrs={"placeholder": "alice@example.com", "class": "form-input"}),
    )
    subject = forms.ChoiceField(
        choices=[
            ("general", "General Inquiry"),
            ("bug", "Report a Bug"),
            ("feedback", "Article Feedback"),
        ],
    )
    message = forms.CharField(
        min_length=10,
        widget=forms.Textarea(attrs={"rows": 4, "placeholder": "Write your message..."}),
    )
```

---

### 2. Unbound vs. Bound Forms & The Validation Flow

A Django form instance exists in one of two states:

1. **Unbound Form (`form = ContactForm()`)**: Instantiated with no data. Used on `GET` requests to render an empty form (or pre-filled with `initial={"subject": "feedback"}`). Cannot be validated (`form.is_bound` is `False`).
2. **Bound Form (`form = ContactForm(request.POST)`)**: Instantiated with user-submitted data (`request.POST` and optionally `request.FILES`). Now `form.is_bound` is `True`.

When you call **`form.is_valid()`** on a bound form:

*   **If valid (`True`):** Django places the sanitized, type-converted Python values into the **`form.cleaned_data`** dictionary!
*   **If invalid (`False`):** Django populates **`form.errors`** (a dictionary mapping each invalid field name to a list of human-readable error strings).

```python
# Inside a view:
def contact_view(request: HttpRequest) -> HttpResponse:
    if request.method == "POST":
        # 1. Bind the form to submitted POST data
        form = ContactForm(request.POST)
        # 2. Run validation pipeline
        if form.is_valid():
            # 3. Access sanitized Python types ONLY from form.cleaned_data!
            sender_name = form.cleaned_data["name"]
            sender_email = form.cleaned_data["email"]
            message_body = form.cleaned_data["message"]
            # (e.g., send email here...)
            return redirect("pages:home")
    else:
        # GET request -> Create an empty Unbound form
        form = ContactForm()

    # If GET, or if POST was invalid, render the template with 'form'!
    return render(request, "pages/contact.html", {"form": form})
```

---

### 3. Rendering Forms in Templates

#### Version Flag: `[Django 5.0+ / 5.2 LTS / 6.0]` Modern Form Rendering (`as_div` & `as_field_group`)

*   **In Django 5.0+, 5.2 LTS, and 6.0:**
    1. Writing `{{ form }}` in a template now defaults to **`{{ form.as_div }}`** (wrapping each field in a clean `<div>` with automatic `aria-describedby` and `aria-invalid="true"` accessibility attributes for screen readers!). *(In Django 4.x and earlier, `{{ form }}` rendered legacy `<tr><td>` table rows).*
    2. You can render individual fields with their label, input, help text, and errors bundled together using **`{{ form.email.as_field_group }}`**!
*   *Alternative in Django 4.2 and earlier:* You had to loop `{% for field in form %}` and manually render `{{ field.label_tag }}`, `{{ field }}`, `{{ field.help_text }}`, and `{{ field.errors }}`.

Look at the three ways to render a form in a template (from fastest to most customizable):

```html
<!-- Way 1: Automatic full form rendering (uses <div> wrappers in Django 5.2 LTS+) -->
<form method="POST" novalidate>
    {% csrf_token %}
    {{ form }}
    <button type="submit">Send</button>
</form>

<!-- Way 2: [Django 5.0+ / 5.2 LTS] Field-by-field using .as_field_group -->
<form method="POST" novalidate>
    {% csrf_token %}
    {{ form.non_field_errors }}
    <div class="row">
        {{ form.name.as_field_group }}
        {{ form.email.as_field_group }}
    </div>
    {{ form.message.as_field_group }}
    <button type="submit">Send</button>
</form>

<!-- Way 3: Full manual control over every HTML tag -->
<form method="POST" novalidate>
    {% csrf_token %}
    {{ form.non_field_errors }}
    {% for field in form %}
        <div class="form-group">
            {{ field.label_tag }}
            {{ field }}
            {% if field.help_text %}
                <small class="help">{{ field.help_text }}</small>
            {% endif %}
            {% if field.errors %}
                <div class="error-text">{{ field.errors }}</div>
            {% endif %}
        </div>
    {% endfor %}
    <button type="submit">Send</button>
</form>
```

*(Pro Tip: Adding `novalidate` to `<form method="POST" novalidate>` during development disables the browser's built-in HTML5 popups so you can test and see your server-side Django validation errors directly!)*

---

## 4. ModelForms
(`forms.ModelForm`) & `commit=False`. In 80% of your backend work, your form *is* creating or updating a Database Model (like creating or editing a `Post` or `Product`).

If you used a regular `forms.Form`, you would have to re-type all the fields from `models.py` (`title`, `summary`, `body`, `category`, `tags`) and manually call `Post.objects.create(...)`. That violates **DRY (Don't Repeat Yourself)**!

**`forms.ModelForm`** inspects your Django Model and **automatically generates all form fields, validators, max lengths, and a `.save()` method for you!**

### 1. Defining a `ModelForm` (And the Mass Assignment Security Rule!)

```python
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        # SECURITY RULE: Explicitly list the exact fields the user is allowed to edit!
        fields = ["title", "slug", "summary", "body", "category", "tags", "status"]
        widgets = {
            "summary": forms.Textarea(attrs={"rows": 2}),
            "body": forms.Textarea(attrs={"rows": 8}),
        }
        help_texts = {
            "slug": "Leave blank to auto-generate from the title.",
        }
```

#### Critical Security Rule: Never Use `fields = "__all__"` on Public User Forms

Suppose your `Post` model has `views_count` or `is_featured_on_homepage`, or your `User` model has `is_superuser`.

If you write `fields = "__all__"` on a public `ModelForm`, a malicious user can inject `views_count=9999999` or `is_superuser=True` into their HTTP `POST` payload, and `form.save()` will overwrite those sensitive columns in the database! This is called a **Mass Assignment Vulnerability**.

**Always explicitly whitelist editable fields in `fields = [...]`.**

---

### 2. Using a `ModelForm` for Both CREATE and UPDATE (`instance=post`)

The exact same `PostForm` class handles both **creating a new row** (`INSERT`) and **editing an existing row** (`UPDATE`) simply by passing **`instance=existing_obj`**!

| Operation | On `GET` (Display Form) | On `POST` (Process Submission) | What `form.save()` Executes |
| :--- | :--- | :--- | :--- |
| **CREATE** | `form = PostForm()` | `form = PostForm(request.POST, request.FILES)` | SQL `INSERT INTO ...` |
| **UPDATE** | `form = PostForm(instance=post)` | `form = PostForm(request.POST, request.FILES, instance=post)` | SQL `UPDATE ... WHERE id=...` |

---

### 3. Mastering `form.save(commit=False)` (CRITICAL PATTERN)

In real applications, your `Post` model will soon have an `author = models.ForeignKey(User, ...)` field.
Obviously, you don't put an "Author" dropdown on the public form (otherwise Alice could publish a post pretending to be Bob!). Instead, the backend sets `post.author = request.user` automatically.

But if `author` is a required (`NOT NULL`) column in the database, calling `form.save()` immediately will crash with an `IntegrityError: NOT NULL constraint failed: blog_post.author_id`!

**The Solution — `form.save(commit=False)`:**

1. Calling `post = form.save(commit=False)` creates the `Post` instance **in Python memory** with all the form's cleaned data, **without hitting the database yet**.
2. You attach any server-side fields (`post.author = request.user`).
3. You call `post.save()` to write the row to the database.
4. **Critical:** If your form includes any **`ManyToManyField`** (like `tags`), you **MUST** call **`form.save_m2m()`** right after `post.save()`! (Because Many-to-Many relations require `post.id` to exist in the database before rows can be inserted into the `blog_post_tags` junction table!).

```python
if form.is_valid():
    # 1. Create the Post object in Python memory (don't save to DB yet)
    post = form.save(commit=False)

    # 2. Set server-controlled fields (e.g., logged-in author, IP address, etc.)
    # post.author = request.user

    # 3. Save the Post row to the database (generates post.id)
    post.save()

    # 4. Save ManyToMany relationships (tags) to the junction table!
    form.save_m2m()

    return redirect(post.get_absolute_url())
```

---

## 5. Custom Validation
`clean_<fieldname>()`, `clean()` & `ValidationError`. Built-in validators check types and lengths, but what about your application's custom business rules?

*   *Rule 1 (Single Field):* A post title cannot contain spam words like `"clickbait"` or `"crypto giveaway"`.
*   *Rule 2 (Cross-Field / Multiple Fields):* If a user sets `status = Published`, then the `body` must be at least 50 characters long (whereas a `Draft` can have a shorter body).

### The Exact Order of Django's Validation Pipeline

When you call `form.is_valid()`, Django runs validation in this exact order:

```
  form.is_valid()
        │
        ▼
  1. Field.to_python() & Field.validate()
     (Built-in type conversion, required check, max_length, EmailValidator, etc.)
        │
        ▼
  2. Form.clean_<fieldname>(self)     <-- SINGLE-FIELD CUSTOM VALIDATION
     (Runs for each field, e.g., clean_title(). Must return the cleaned value!)
        │
        ▼
  3. Form.clean(self)                 <-- CROSS-FIELD CUSTOM VALIDATION
     (Has access to all valid fields in self.cleaned_data to compare them!)
        │
        ▼
  4. (On ModelForm only) Model.full_clean() & Model.validate_constraints()
     (Checks unique=True, UniqueConstraint, and CheckConstraint against the DB!)
```

### How to Write `clean_<fieldname>()` and `clean()`

```python
from django import forms
from django.core.exceptions import ValidationError
from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "slug", "summary", "body", "category", "tags", "status"]

    # =====================================================================
    # 1. Single-Field Validation: clean_<fieldname>()
    # =====================================================================
    def clean_title(self) -> str:
        # Read the already type-converted value from self.cleaned_data
        title: str = self.cleaned_data["title"].strip()

        forbidden_words = ["clickbait", "casino", "free money"]
        for word in forbidden_words:
            if word in title.lower():
                # Industrial Best Practice: Always pass a descriptive 'code' string!
                raise ValidationError(
                    f"The title cannot contain the prohibited phrase '{word}'.",
                    code="prohibited_word",
                )

        # MUST return the cleaned value (otherwise self.cleaned_data["title"] becomes None!)
        return title

    # =====================================================================
    # 2. Cross-Field Validation: clean() (Comparing Multiple Fields)
    # =====================================================================
    def clean(self) -> dict:
        cleaned_data = super().clean()

        # Use .get() because if clean_title() or body failed earlier,
        # those keys might not be present in cleaned_data!
        status = cleaned_data.get("status")
        body = cleaned_data.get("body", "")
        title = cleaned_data.get("title", "")

        # Rule A: Published posts must have a substantial body (>= 30 chars)
        if status == Post.Status.PUBLISHED and len(body.strip()) < 30:
            # Attach error directly to the 'body' field using self.add_error()!
            self.add_error(
                "body",
                ValidationError(
                    "Published articles must have a body of at least 30 characters. "
                    "Save as a Draft if you are still writing.",
                    code="published_body_too_short",
                ),
            )

        # Rule B: Summary shouldn't just be an exact copy-paste of the title
        summary = cleaned_data.get("summary", "")
        if title and summary and title.lower() == summary.lower():
            # Raising ValidationError directly inside clean() creates a "non_field_error"
            # displayed at the top of the form!
            raise ValidationError(
                "The summary cannot be identical to the title. Please provide a distinct summary.",
                code="duplicate_title_summary",
            )

        return cleaned_data
```

---

## Hands-On Implementation
Adding Full CRUD Forms to `blog`!

Let's add **Create Post** and **Edit Post** forms to your `~/projects/django_fundamentals` project, complete with **CSRF protection**, **PRG redirects**, **custom validation**, and **Django Flash Messages** (`django.contrib.messages`)!

### Step 1: Display Flash Messages in `templates/base.html`

Django's built-in `messages` framework lets you attach a one-time notification (like *"Post created successfully!"*) before redirecting, which automatically displays on the next page load and then clears itself!

Open **`templates/base.html`** and add the `{% if messages %}` block right inside `<main class="container">`:

```html
<!-- templates/base.html (inside <main class="container">) -->
    <main class="container">
        {% if messages %}
            {% for message in messages %}
                <div class="card" style="border-left: 5px solid #166534; background-color: #f0fdf4;">
                    <strong>{{ message }}</strong>
                </div>
            {% endfor %}
        {% endif %}

        {% block content %}
        {% endblock content %}
    </main>
```

Also add some clean form styles to the bottom of **`static/css/main.css`**:

```css
/* Append to static/css/main.css */
.form-field { margin-bottom: 1.25rem; }
.form-field label { display: block; font-weight: 600; margin-bottom: 0.35rem; }
.form-field input, .form-field textarea, .form-field select {
    width: 100%; padding: 0.5rem; border: 1px solid #cbd5e1; border-radius: 4px; box-sizing: border-box;
}
.errorlist { color: #dc2626; font-size: 0.9rem; margin: 0.25rem 0 0 0; padding-left: 1.2rem; }
.btn {
    background: #092e20; color: white; padding: 0.6rem 1.2rem;
    border: none; border-radius: 4px; cursor: pointer; font-weight: 600; text-decoration: none;
}
```

---

### Step 2: Create `blog/forms.py`

Create a new file **`blog/forms.py`**:

```python
# blog/forms.py
from django import forms
from django.core.exceptions import ValidationError
from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = [
            "title",
            "slug",
            "summary",
            "body",
            "category",
            "tags",
            "status",
        ]
        widgets = {
            "summary": forms.Textarea(attrs={"rows": 2}),
            "body": forms.Textarea(attrs={"rows": 8}),
        }
        help_texts = {
            "slug": "Optional. Leave blank to auto-generate from the title.",
        }

    def clean_title(self) -> str:
        title: str = self.cleaned_data["title"].strip()
        for word in ["clickbait", "spam", "scam"]:
            if word in title.lower():
                raise ValidationError(
                    f"Title cannot contain prohibited word: '{word}'.",
                    code="prohibited_word",
                )
        return title

    def clean(self) -> dict:
        cleaned_data = super().clean()
        status = cleaned_data.get("status")
        body = cleaned_data.get("body", "")

        if status == Post.Status.PUBLISHED and len(body.strip()) < 30:
            self.add_error(
                "body",
                ValidationError(
                    "Published posts must have a body of at least 30 characters.",
                    code="body_too_short_for_publish",
                ),
            )
        return cleaned_data
```

---

### Step 3: Add `post_create` and `post_update` Views in `blog/views.py`

Open **`blog/views.py`** and add the two form-handling views:

```python
# blog/views.py (Add imports and views)
from django.contrib import messages
from django.db.models import F
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, redirect, render
from .forms import PostForm
from .models import Post


# ... keep post_list and post_detail ...


def post_create(request: HttpRequest) -> HttpResponse:
    """
    Handles GET (display blank form) and POST (validate & save new Post).
    Follows the industrial Post/Redirect/Get (PRG) pattern.
    """
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save(commit=False)
            # (In Phase 2.6, we will also set post.author = request.user here!)
            post.save()
            form.save_m2m()  # Save ManyToMany tags!

            messages.success(request, f"Post '{post.title}' was created successfully!")
            return redirect(post.get_absolute_url())
    else:
        form = PostForm()

    return render(
        request,
        "blog/post_form.html",
        {"form": form, "page_title": "Create New Article"},
    )


def post_update(request: HttpRequest, post_id: int) -> HttpResponse:
    """
    Handles editing an existing Post using PostForm(..., instance=post).
    """
    post = get_object_or_404(Post, id=post_id)

    if request.method == "POST":
        form = PostForm(request.POST, instance=post)
        if form.is_valid():
            updated_post = form.save()
            messages.success(request, f"Changes to '{updated_post.title}' were saved!")
            return redirect(updated_post.get_absolute_url())
    else:
        form = PostForm(instance=post)

    return render(
        request,
        "blog/post_form.html",
        {"form": form, "post": post, "page_title": f"Edit: {post.title}"},
    )
```

*(Quick Note: Notice that if a user creates a post with `status = Draft`, `post_detail` currently filters by `Post.objects.published()`. If you want authors to view draft posts too, or test drafts, you can change `Post.objects.published()` in `post_detail` to `Post.objects.all()` until we add author permissions in Phase 2.6!)*

---

### Step 4: Create `blog/templates/blog/post_form.html` & Wire URLs

Create **`blog/templates/blog/post_form.html`**:

```html
<!-- blog/templates/blog/post_form.html -->
{% extends "base.html" %}

{% block title %}{{ page_title }} | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card">
        <h1>{{ page_title }}</h1>

        <form method="POST" novalidate>
            {% csrf_token %}

            {% if form.non_field_errors %}
                <div class="errorlist">
                    {{ form.non_field_errors }}
                </div>
            {% endif %}

            {% for field in form %}
                <div class="form-field">
                    {# [Django 5.0+ / 5.2 LTS] Render each field group cleanly #}
                    {{ field.as_field_group }}
                </div>
            {% endfor %}

            <button type="submit" class="btn">Save Article</button>
            <a href="{% url 'blog:post-list' %}" style="margin-left: 1rem;">Cancel</a>
        </form>
    </div>
{% endblock content %}
```

Update **`blog/urls.py`** to add the create and update routes:

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="post-list"),
    path("posts/new/", views.post_create, name="post-create"),
    path("posts/<int:post_id>/", views.post_detail, name="post-detail"),
    path("posts/<int:post_id>/edit/", views.post_update, name="post-update"),
]
```

And add a **"+ New Article"** link in `templates/includes/_navbar.html` (`<a href="{% url 'blog:post-create' %}">+ New Article</a>`) and an **"Edit Article"** link inside `blog/templates/blog/post_detail.html` (`<a href="{% url 'blog:post-update' post_id=post.id %}">Edit Article</a>`)!

### Test It Live!

Run `python manage.py runserver` and visit **`http://127.0.0.1:8000/blog/posts/new/`**:

1. Try submitting a post with `"Clickbait title"` and a 5-character body with Status set to **Published**—watch both of your custom validation rules (`clean_title` and `clean`) catch the errors and display them in red right under the fields while preserving your typed input!
2. Fix the errors, leave `slug` blank, select tags, and click **Save Article**—watch it auto-generate the slug, save the `Post` and its `ManyToMany` tags, redirect (`302`) to the new post detail page, and display your green flash message!

---

## Knowledge Check

Verify your understanding of Forms, Validation & Security:

1. **The PRG Pattern:** Why should a view that processes a successful `POST` form return `redirect(...)` (`302`) instead of `render(...)` (`200 OK`)?
2. **CSRF Protection:** How does an attacker perform a Cross-Site Request Forgery attack, and why can't a malicious website forge the hidden `<input name="csrfmiddlewaretoken">` generated by `{% csrf_token %}`?
3. **Security (Mass Assignment):** Why is writing `fields = "__all__"` in a `ModelForm` a major security vulnerability?
4. **`form.save(commit=False)` & ManyToMany:**
   * When do you need `post = form.save(commit=False)`?
   * After calling `post.save()`, what extra method on `form` **must** you call if the `ModelForm` includes a `ManyToManyField` (like `tags`)?
5. **Custom Validation (`clean_<field>` vs `clean`):**
   * What happens if you write `def clean_title(self):` and forget to `return title` at the end of the method?
   * When should you put validation logic inside `clean(self)` instead of `clean_<fieldname>(self)`?

---

## Practice Exercise and Milestone Project 1

### Part A: Quick Exercise (Add `ProductForm` to `catalog`)

1. Create `catalog/forms.py` with a `ProductForm(forms.ModelForm)` for `Product` (`fields = ["name", "slug", "brand", "description", "price", "stock", "is_available"]`).
2. Write a `clean_price(self)` method that raises a `ValidationError` if `price <= 0`.
3. Write a `clean(self)` method that checks: if `is_available` is `True` and `stock == 0`, call `self.add_error("stock", "An available product must have at least 1 item in stock.")`.
4. Create a `product_create` view and template at `/catalog/products/new/`.

---

### Milestone Project 1: Task & Issue Tracker (Server-Side Rendered)

Notice in your roadmap: **Project 1 comes right after Phase 2.5!**
You now have every skill needed to build a complete, database-backed, server-side rendered Django application from scratch:

*   **Models & Relationships (2.3):** `Project` (`1:N`) → `Issue` (with `Status` choices: `Open`, `In Progress`, `Closed`, and `Priority` choices: `Low`, `Medium`, `High`, `Critical`) and `Label` (`M:N`).
*   **Django Admin (2.4):** Manage projects, labels, and issues with `TabularInline`, `list_filter`, `show_facets`, and custom bulk actions ("Close selected issues").
*   **Forms & CRUD (2.5):** Create and edit issues via `IssueForm(forms.ModelForm)` with custom validation (e.g., `Critical` issues must have a description of at least 20 characters) and filter issues via a `GET` search/filter bar using `{% querystring %}`!
