Every serious backend application needs to know **who** is making a request and **what** they are allowed to do.

Before writing code, make sure you never confuse these two terms in an interview or system design discussion:

*   **Authentication (AuthN) — *"Who are you?"***: Verifying identity (e.g., checking a username/email and password, and keeping the user logged in via a session cookie).
*   **Authorization (AuthZ) — *"What are you allowed to do?"***: Verifying permissions (e.g., Alice is logged in, so she can create a post, edit *her own* post, and read Bob's post—but she gets a `403 Forbidden` if she tries to edit or delete Bob's post!).

---
## 1. The Golden Rule of Industrial Django
Custom User Models.

Django comes with a built-in `User` model (`django.contrib.auth.models.User`). However, **Django's official documentation and every industrial engineering team enforce one strict rule:**

**The Golden Rule:** Always create a **Custom User Model** at the very start of every Django project—**before** you run your first `python manage.py migrate`!

### Why?

If you start a project using Django's built-in `auth.User`, every `ForeignKey` (`Post.author`, `Order.customer`) points to the `auth_user` table in your migration history. If six months later your company decides users should log in with their `email` instead of `username`, or needs a `is_verified` column on the user table, migrating away from `auth.User` in production requires painful surgery on your migration graph.

Starting with your own `CustomUser` model takes **2 minutes** on Day 1 and makes future changes effortless!

---

### 1. `AbstractUser` vs. `AbstractBaseUser`

Django gives you two base classes for creating a custom user model:

| Base Class | What It Gives You Out of the Box | When to Use It |
| :--- | :--- | :--- |
| **`AbstractUser`** *(Recommended 95% of the time)* | Gives you the **entire standard Django User** (`username`, `email`, `first_name`, `last_name`, `password`, `is_staff`, `is_active`, `is_superuser`, `date_joined`, `groups`, `user_permissions`) and lets you customize or add fields effortlessly. | Almost every project! You can even configure `AbstractUser` to use `email` as the login identifier if desired. |
| **`AbstractBaseUser` + `PermissionsMixin`** | Gives you **ONLY** `password`, `last_login`, and `is_superuser`. You must write all other fields (`email`, `is_staff`, `is_active`) and a custom `BaseUserManager` from scratch. | Only when your authentication schema is radically different from standard users (e.g., phone-number-only accounts with zero concept of names/usernames). |

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models


class CustomUser(AbstractUser):
    """
    Industrial Custom User Model inheriting from AbstractUser.
    Enforces unique email addresses at the database level.
    """
    email = models.EmailField(unique=True)

    def __str__(self) -> str:
        return self.username
```

And in **`config/settings.py`**, you tell Django to use your model instead of `auth.User`:

```python
# config/settings.py
AUTH_USER_MODEL = "accounts.CustomUser"
```

---

### 2. The 2 Rules for Referencing the User Model in Code

Once you use a Custom User Model, you must **NEVER** write `from django.contrib.auth.models import User`. Instead, use these two official helpers:

| Where You Are Writing Code | What to Use | Code Example |
| :--- | :--- | :--- |
| **1. Inside `models.py`** (`ForeignKey`, `OneToOneField`, `ManyToManyField`) | **`settings.AUTH_USER_MODEL`** *(String reference—prevents circular imports at startup!)* | `author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)` |
| **2. Inside `views.py`, `forms.py`, `admin.py`, `tests.py`** | **`get_user_model()`** *(Returns the actual `CustomUser` class)* | `from django.contrib.auth import get_user_model`<br>`User = get_user_model()` |

---

## 2. Session-Based Authentication
How It Works Under the Hood!

Remember from Phase 1 that HTTP is **stateless**. How does Django keep a user logged in across page loads, and how does it store passwords safely?

### 1. Password Hashing (Never Store Plaintext Passwords!)

If your database is ever leaked, plaintext passwords would compromise every user. Django **never** stores plaintext passwords. By default, Django hashes passwords using **PBKDF2 with a SHA-256 hash and a unique random cryptographic salt**:

```
Plaintext: "correct-horse-battery"
                 │
                 ▼  user.set_password("correct-horse-battery")
Stored in DB: "pbkdf2_sha256$1000000$k8x9P2mQ...$7aF9b2c..."
               └─────┬─────┘ └──┬──┘ └───┬───┘   └───┬────┘
                 Algorithm   Iterations  Salt     Hash Digest
```

**Critical Rule:**

*   **NEVER** write `user.password = "secret123"`! That saves the raw string unhashed, and the user will not be able to log in!
*   Always use **`user.set_password("secret123")`** (or `User.objects.create_user(...)`), and verify passwords using **`user.check_password("secret123")`**.

---

### 2. How Cookies and the `django_session` Table Keep Users Logged In

```
┌────────────────────────────────────────────────────────────────────────────┐
│                   SESSION AUTHENTICATION LIFECYCLE                         │
└────────────────────────────────────────────────────────────────────────────┘

  STEP 1: User Submits Login Form (POST /accounts/login/)
  ┌──────────────┐                                    ┌────────────────────┐
  │              │ ── 1. username="alice", pass="..."►│ Django LoginView   │
  │   Browser    │                                    │ - authenticate()   │
  │              │ ◄─ 2. Set-Cookie: sessionid=9f8a.. │ - login(req, user) │
  └──────────────┘       (HttpOnly, SameSite=Lax)     └─────────┬──────────┘
                                                                │
                                                                ▼
                                                      ┌────────────────────┐
                                                      │ Table:             │
                                                      │ django_session     │
                                                      ├────────────────────┤
                                                      │ key: "9f8a..."     │
                                                      │ data: {user_id: 1} │
                                                      │ expire: 2 weeks    │
                                                      └────────────────────┘

  STEP 2: Subsequent Requests (GET /blog/posts/new/)
  ┌──────────────┐    Cookie: sessionid=9f8a...       ┌────────────────────┐
  │   Browser    │ ─────────────────────────────────► │ 1. SessionMW       │
  └──────────────┘                                    │    Loads session   │
                                                      │ 2. AuthMW          │
                                                      │    Sets:           │
                                                      │    request.user =  │
                                                      │    <User: alice>!  │
                                                      └────────────────────┘
```

*   **If logged in:** `request.user` is an instance of `CustomUser`, and `request.user.is_authenticated` is `True`.
*   **If logged out (guest):** `request.user` is an instance of `AnonymousUser`, and `request.user.is_authenticated` is `False`.

---

## 3. Auth Flows
Registration, Login, Logout & Password Management.

### 1. The Difference Between `authenticate()` and `login()`

When writing custom login or registration flows in Python, you must know the difference between these two functions in `django.contrib.auth`:

1. **`user = authenticate(request, username=u, password=p)`**:
   *   Checks the database and verifies the password hash.
   *   Returns the `User` object if valid, or `None` if invalid. **Does NOT log the user in or create a session!**
2. **`login(request, user)`**:
   *   Takes an authenticated `User` object, creates a new row in `django_session` (rotating the session key to prevent Session Fixation attacks), and attaches the `sessionid` cookie to the response!

---

### 2. Django's Built-In Auth Views (`django.contrib.auth.views`)

Because Login, Logout, Password Change, and Password Reset are identical in 99% of web apps, Django provides battle-tested **Built-In Auth Views** (with rate-limiting hooks, CSRF protection, and cryptographic reset tokens already written for you!).

When you include `path("accounts/", include("django.contrib.auth.urls"))`, Django automatically gives you these 8 named URL routes:

| URL Path | URL Name (`{% url ... %}`) | Built-in View | Default Template Django Looks For |
| :--- | :--- | :--- | :--- |
| `/accounts/login/` | `login` | `LoginView` | `registration/login.html` |
| `/accounts/logout/` | `logout` | `LogoutView` | *(Redirects to `LOGOUT_REDIRECT_URL`)* |
| `/accounts/password_change/` | `password_change` | `PasswordChangeView` | `registration/password_change_form.html` |
| `/accounts/password_change/done/` | `password_change_done` | `PasswordChangeDoneView` | `registration/password_change_done.html` |
| `/accounts/password_reset/` | `password_reset` | `PasswordResetView` | `registration/password_reset_form.html` |
| `/accounts/password_reset/done/` | `password_reset_done` | `PasswordResetDoneView` | `registration/password_reset_done.html` |
| `/accounts/reset/<uidb64>/<token>/` | `password_reset_confirm` | `PasswordResetConfirmView` | `registration/password_reset_confirm.html` |
| `/accounts/reset/done/` | `password_reset_complete` | `PasswordResetCompleteView` | `registration/password_reset_complete.html` |

#### Version Flag: `[Django 5.0+ / 5.2 LTS / 6.0]` `LogoutView` Strictly Requires `POST`

*   **In Django 5.0, 5.1, 5.2 LTS, and 6.0:** `LogoutView` **disallows `GET` requests** (visiting `/accounts/logout/` via a regular `<a href="...">` link returns **`405 Method Not Allowed`**!).
*   **Why?** If logout were a `GET` link, browsers that pre-fetch links in the background—or pranksters embedding `<img src="https://yoursite.com/accounts/logout/">` in a forum—would silently log users out!
*   **How you MUST build Logout in Templates on Django 5.2 LTS+:** Always use a mini `<form method="POST">`:

    ```html
    <form action="{% url 'logout' %}" method="POST" style="display: inline;">
        {% csrf_token %}
        <button type="submit">Log Out</button>
    </form>
    ```

---

### 3. Configuring Redirects & Email Backend in `settings.py`

Add these settings to **`config/settings.py`**:

```python
# config/settings.py

# Where to send unauthenticated users when they hit a protected page:
LOGIN_URL = "login"

# Where to send users after they log in (if no ?next= parameter is present):
LOGIN_REDIRECT_URL = "blog:post-list"

# Where to send users after they log out:
LOGOUT_REDIRECT_URL = "pages:home"

# For local development: print password reset emails directly to the terminal!
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

---

## 4. Access Control
`@login_required` & `LoginRequiredMiddleware`.

How do we stop anonymous guests from visiting `/blog/posts/new/`?

### Approach 1: Opt-In Protection with `@login_required` (Classic Pattern)

You decorate specific Function-Based Views with **`@login_required`**:

```python
from django.contrib.auth.decorators import login_required

@login_required
def post_create(request: HttpRequest) -> HttpResponse:
    # If user is not logged in, Django automatically redirects them to:
    # /accounts/login/?next=/blog/posts/new/
    # And once they log in, LoginView automatically sends them back to /blog/posts/new/!
    ...
```

---

### Approach 2: "Secure by Default" with `LoginRequiredMiddleware`

#### Version Flag: `[Django 5.1+ / 5.2 LTS / 6.0]` `LoginRequiredMiddleware` & `@login_not_required`

In large enterprise SaaS apps, 95% of your views require authentication. Relying on developers to remember `@login_required` on every new view is risky—if a developer forgets the decorator on one sensitive endpoint, data is exposed!

*   **In Django 5.1, 5.2 LTS, and 6.0:** Django introduced **`LoginRequiredMiddleware`** and the **`@login_not_required`** decorator!
    *   When you add `"django.contrib.auth.middleware.LoginRequiredMiddleware"` to `MIDDLEWARE` (right below `AuthenticationMiddleware`), **every single view in your project requires login by default**!
    *   To make specific public views (like the home page, registration, or public blog list) accessible to guests, you explicitly mark them with **`@login_not_required`**:

        ```python
        from django.contrib.auth.decorators import login_not_required

        @login_not_required
        def home_view(request: HttpRequest) -> HttpResponse:
            ...
        ```

*   *Alternative prior to Django 5.1 (or if your site is mostly public):* Leave `LoginRequiredMiddleware` off and decorate private views individually with `@login_required`.

---

### Object-Level Access Control (Preventing User A from Editing User B's Post!)

**Critical Security Lesson:** `@login_required` only checks *that the user is logged in*.
If Alice (`id=1`) creates Post #5, and Bob (`id=2`) logs in and types `/blog/posts/5/edit/` in his browser, `@login_required` will let Bob in because Bob is logged in!

In `post_update`, you **must** verify object ownership and raise **`PermissionDenied`** (`403 Forbidden`) if the logged-in user is not the author:

```python
from django.core.exceptions import PermissionDenied

@login_required
def post_update(request: HttpRequest, post_id: int) -> HttpResponse:
    post = get_object_or_404(Post, id=post_id)

    # OBJECT-LEVEL AUTHORIZATION CHECK:
    if post.author != request.user and not request.user.is_superuser:
        raise PermissionDenied("You do not have permission to edit someone else's article.")
    ...
```

---

## 5. Permissions & Groups
Role-Based Access Control.

What if your application has different staff roles—like **Writers** (can create drafts), **Editors** (can publish any article), and **Moderators** (can delete spam)?

### 1. Built-In Model Permissions

Whenever you run `migrate` for a model (like `Post` in the `blog` app), Django automatically creates **4 permissions** in the `auth_permission` table:

1. `"blog.add_post"` (Can create posts)
2. `"blog.change_post"` (Can edit posts)
3. `"blog.delete_post"` (Can delete posts)
4. `"blog.view_post"` (Can view posts)

### 2. Defining Custom Permissions on a Model

You can also define custom business permissions inside `class Meta` of any model:

```python
class Post(models.Model):
    # ... fields ...
    class Meta:
        permissions = [
            # ("codename", "Human-readable description")
            ("publish_post", "Can publish or feature any blog post"),
        ]
```

### 3. Checking Permissions in Views and Templates

*   **In Python code:**

    ```python
    if request.user.has_perm("blog.publish_post"):
        ...
    ```

*   **Using the `@permission_required` Decorator:**

    ```python
    from django.contrib.auth.decorators import permission_required

    # Always pass raise_exception=True so logged-in users without the permission
    # get a clean 403 Forbidden instead of an endless redirect loop to the login page!
    @permission_required("blog.publish_post", raise_exception=True)
    def approve_post_view(request: HttpRequest, post_id: int) -> HttpResponse:
        ...
    ```

*   **In Django Templates (`{{ perms }}`):**

    ```html
    {% if perms.blog.publish_post %}
        <button class="btn">Approve & Publish</button>
    {% endif %}
    ```

### 4. Role-Based Access Control with `Group`

**Industrial Rule:** Never assign permissions one-by-one to individual users! If you have 50 Editors and need to add a new permission, updating 50 users manually is a nightmare.
Instead:

1. Create a **`Group`** (e.g., `"Content Editors"` in `/admin/` or via code).
2. Assign the permissions (`blog.change_post`, `blog.publish_post`) to the **`Group`**.
3. Add users to the group (`user.groups.add(editors_group)`). Every member of the group automatically inherits all of the group's permissions!

---

## 6. Extending User Data
The `OneToOneField` Profile Pattern.

Why shouldn't you put 25 extra columns (`bio`, `website`, `twitter_handle`, `avatar`, `company`, `shipping_address`) directly onto `CustomUser`?

Because **Django loads `request.user` on every single authenticated HTTP request**! Keeping `CustomUser` lean (only identity/auth fields: `id`, `username`, `email`, `password`, `is_staff`, `is_active`) keeps authentication fast, while storing profile details in a separate **`Profile`** model linked via `OneToOneField`:

```python
# accounts/models.py
from django.conf import settings
from django.db import models

class Profile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="profile",
    )
    bio = models.TextField(max_length=500, blank=True)
    website = models.URLField(blank=True)
    location = models.CharField(max_length=100, blank=True)

    def __str__(self) -> str:
        return f"Profile of {self.user.username}"
```

---

## Hands-On Implementation
Upgrading Our Project with `accounts`, `CustomUser` & Author Permissions!

Let's add a complete **`accounts`** app with **`CustomUser`**, **`Profile`**, **Registration**, **Login/Logout**, and **`Post.author`** ownership to your `~/projects/django_fundamentals` project!

### Step 1: Create the `accounts` App & Models

Run in your terminal:

```bash
python manage.py startapp accounts
```

Open **`accounts/models.py`** and define `CustomUser` and `Profile`:

```python
# accounts/models.py
from django.conf import settings
from django.contrib.auth.models import AbstractUser
from django.db import models


class CustomUser(AbstractUser):
    email = models.EmailField(unique=True)

    def __str__(self) -> str:
        return self.username


class Profile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="profile",
    )
    bio = models.TextField(max_length=500, blank=True)
    website = models.URLField(blank=True)

    def __str__(self) -> str:
        return f"{self.user.username}'s Profile"
```

Register `CustomUser` and `Profile` in **`accounts/admin.py`**:

```python
# accounts/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin
from .models import CustomUser, Profile


class ProfileInline(admin.StackedInline):
    model = Profile
    can_delete = False


@admin.register(CustomUser)
class CustomUserAdmin(UserAdmin):
    list_display = ["username", "email", "is_staff", "is_active", "date_joined"]
    search_fields = ["username", "email"]
    inlines = [ProfileInline]
```

---

### Step 2: Update `config/settings.py` and Add `author` to `blog/models.py`

In **`config/settings.py`**, add `"accounts.apps.AccountsConfig"` to `INSTALLED_APPS` and configure `AUTH_USER_MODEL` and auth redirects:

```python
# config/settings.py

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Local Apps:
    "accounts.apps.AccountsConfig",
    "pages.apps.PagesConfig",
    "blog.apps.BlogConfig",
]

AUTH_USER_MODEL = "accounts.CustomUser"

LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "blog:post-list"
LOGOUT_REDIRECT_URL = "pages:home"
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

Now open **`blog/models.py`** and add the `author` ForeignKey to `Post`:

```python
# blog/models.py (Add import at top and author field inside Post)
from django.conf import settings

class Post(models.Model):
    # ... existing fields ...
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="posts",
    )
    # ... rest of Post ...
```

Also in **`blog/admin.py`**, add `"author"` to `PostAdmin.list_display`, `list_select_related = ["category", "author"]`, and `autocomplete_fields = ["category", "author"]`.

---

### Step 3: Clean Local Dev Reset for `AUTH_USER_MODEL` Migration

Remember: because we ran `migrate` in Phase 2.3 *before* setting `AUTH_USER_MODEL`, `db.sqlite3` already has the old `auth_user` table recorded in `django_migrations`. Since this is our local learning database, we can cleanly reset our local SQLite database and recreate migrations with `CustomUser` from the start:

```bash
# 1. Remove local dev SQLite file and old blog migration
rm -f db.sqlite3 blog/migrations/0001_initial.py

# 2. Generate clean initial migrations for accounts and blog!
python manage.py makemigrations accounts blog

# 3. Apply all migrations
python manage.py migrate

# 4. Create your superuser (now stored in accounts_customuser!)
python manage.py createsuperuser
```

---

### Step 4: Create Registration & Profile Forms (`accounts/forms.py`)

Create **`accounts/forms.py`**:

```python
# accounts/forms.py
from django import forms
from django.contrib.auth import get_user_model
from django.contrib.auth.forms import UserCreationForm
from .models import Profile

User = get_user_model()


class CustomUserCreationForm(UserCreationForm):
    class Meta(UserCreationForm.Meta):
        model = User
        fields = ("username", "email")


class ProfileForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ["bio", "website"]
        widgets = {
            "bio": forms.Textarea(attrs={"rows": 3}),
        }
```

---

### Step 5: Create `accounts/views.py` and `accounts/urls.py`

Open **`accounts/views.py`**:

```python
# accounts/views.py
from django.contrib import messages
from django.contrib.auth import login
from django.contrib.auth.decorators import login_required
from django.http import HttpRequest, HttpResponse
from django.shortcuts import redirect, render
from .forms import CustomUserCreationForm, ProfileForm
from .models import Profile


def register_view(request: HttpRequest) -> HttpResponse:
    if request.user.is_authenticated:
        return redirect("blog:post-list")

    if request.method == "POST":
        form = CustomUserCreationForm(request.POST)
        if form.is_valid():
            user = form.save()
            # Automatically create the linked 1:1 Profile for the new user
            Profile.objects.get_or_create(user=user)
            # Log the user in immediately after registration!
            login(request, user)
            messages.success(request, f"Welcome, {user.username}! Your account is ready.")
            return redirect("blog:post-list")
    else:
        form = CustomUserCreationForm()

    return render(request, "registration/register.html", {"form": form})


@login_required
def profile_edit_view(request: HttpRequest) -> HttpResponse:
    profile, _ = Profile.objects.get_or_create(user=request.user)

    if request.method == "POST":
        form = ProfileForm(request.POST, instance=profile)
        if form.is_valid():
            form.save()
            messages.success(request, "Your profile has been updated!")
            return redirect("accounts:profile-edit")
    else:
        form = ProfileForm(instance=profile)

    return render(request, "accounts/profile_form.html", {"form": form})
```

Create **`accounts/urls.py`**:

```python
# accounts/urls.py
from django.urls import path
from . import views

app_name = "accounts"

urlpatterns = [
    path("register/", views.register_view, name="register"),
    path("profile/", views.profile_edit_view, name="profile-edit"),
]
```

And wire both `accounts.urls` and `django.contrib.auth.urls` inside **`config/urls.py`**:

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("accounts.urls")),
    path("accounts/", include("django.contrib.auth.urls")),  # Provides login, logout, password_reset!
    path("", include("pages.urls")),
    path("blog/", include("blog.urls")),
]
```

---

### Step 6: Create Auth Templates & Update Navbar + `blog/views.py`

Create the `templates/registration/` and `accounts/templates/accounts/` folders:

```bash
mkdir -p templates/registration accounts/templates/accounts
```

Create **`templates/registration/login.html`**:

```html
<!-- templates/registration/login.html -->
{% extends "base.html" %}

{% block title %}Log In | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card" style="max-width: 480px; margin: 0 auto;">
        <h1>Log In</h1>
        <form method="POST" novalidate>
            {% csrf_token %}
            {% if form.non_field_errors %}
                <div class="errorlist">{{ form.non_field_errors }}</div>
            {% endif %}
            {% for field in form %}
                <div class="form-field">{{ field.as_field_group }}</div>
            {% endfor %}
            <button type="submit" class="btn">Log In</button>
        </form>
        <p style="margin-top: 1rem;">
            Don't have an account? <a href="{% url 'accounts:register' %}">Sign up here</a>.
        </p>
    </div>
{% endblock content %}
```

Create **`templates/registration/register.html`**:

```html
<!-- templates/registration/register.html -->
{% extends "base.html" %}

{% block title %}Create Account | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card" style="max-width: 480px; margin: 0 auto;">
        <h1>Create an Account</h1>
        <form method="POST" novalidate>
            {% csrf_token %}
            {% for field in form %}
                <div class="form-field">{{ field.as_field_group }}</div>
            {% endfor %}
            <button type="submit" class="btn">Register</button>
        </form>
    </div>
{% endblock content %}
```

Create **`accounts/templates/accounts/profile_form.html`**:

```html
<!-- accounts/templates/accounts/profile_form.html -->
{% extends "base.html" %}

{% block title %}Edit Profile | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card">
        <h1>Edit Profile ({{ request.user.username }})</h1>
        <form method="POST" novalidate>
            {% csrf_token %}
            {% for field in form %}
                <div class="form-field">{{ field.as_field_group }}</div>
            {% endfor %}
            <button type="submit" class="btn">Save Profile</button>
        </form>
    </div>
{% endblock content %}
```

Update **`templates/includes/_navbar.html`** to show login/register links to guests and a **POST Logout Form** to logged-in users:

```html
<!-- templates/includes/_navbar.html -->
<header>
    <nav class="navbar">
        <a href="{% url 'pages:home' %}">Django 5.2 App</a>
        <a href="{% url 'blog:post-list' %}">Blog</a>

        {% if user.is_authenticated %}
            <a href="{% url 'blog:post-create' %}">+ New Article</a>
            <a href="{% url 'accounts:profile-edit' %}">Profile ({{ user.username }})</a>
            <!-- [Django 5.0+ / 5.2 LTS] LogoutView requires POST with CSRF token! -->
            <form action="{% url 'logout' %}" method="POST" style="display: inline; margin-left: auto;">
                {% csrf_token %}
                <button type="submit" style="background: none; border: 1px solid #fff; color: #fff; padding: 0.3rem 0.7rem; border-radius: 4px; cursor: pointer;">
                    Log Out
                </button>
            </form>
        {% else %}
            <a href="{% url 'login' %}" style="margin-left: auto;">Log In</a>
            <a href="{% url 'accounts:register' %}">Register</a>
        {% endif %}
    </nav>
</header>
```

Finally, update **`blog/views.py`** to require login on create/edit, assign `post.author = request.user`, and enforce author ownership on edits!

```python
# blog/views.py
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from django.core.exceptions import PermissionDenied
from django.db.models import F
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, redirect, render
from .forms import PostForm
from .models import Post


def post_list(request: HttpRequest) -> HttpResponse:
    search_query = request.GET.get("q", "").strip()
    posts = (
        Post.objects.published()
        .search(search_query)
        .select_related("category", "author")
        .prefetch_related("tags")
    )
    return render(
        request,
        "blog/post_list.html",
        {"posts": posts, "search_query": search_query},
    )


def post_detail(request: HttpRequest, post_id: int) -> HttpResponse:
    post = get_object_or_404(
        Post.objects.select_related("category", "author").prefetch_related("tags"),
        id=post_id,
    )
    # Only the author or a superuser can view unpublished Drafts!
    if post.status != Post.Status.PUBLISHED and post.author != request.user and not request.user.is_superuser:
        raise PermissionDenied("This article has not been published yet.")

    Post.objects.filter(id=post.id).update(views_count=F("views_count") + 1)
    post.refresh_from_db(fields=["views_count"])
    return render(request, "blog/post_detail.html", {"post": post})


@login_required
def post_create(request: HttpRequest) -> HttpResponse:
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save(commit=False)
            # Attach the currently logged-in user as the author!
            post.author = request.user
            post.save()
            form.save_m2m()
            messages.success(request, f"Post '{post.title}' was created!")
            return redirect(post.get_absolute_url())
    else:
        form = PostForm()

    return render(
        request,
        "blog/post_form.html",
        {"form": form, "page_title": "Create New Article"},
    )


@login_required
def post_update(request: HttpRequest, post_id: int) -> HttpResponse:
    post = get_object_or_404(Post, id=post_id)

    # Object-Level Authorization: Only the author (or superuser) can edit!
    if post.author != request.user and not request.user.is_superuser:
        raise PermissionDenied("You are not allowed to edit another author's article.")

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

*(Bonus: In `blog/templates/blog/post_detail.html`, wrap your Edit link in `{% if user == post.author or user.is_superuser %}` so other users don't even see the Edit button!)*

---

## Knowledge Check

Test your mastery of Authentication, Authorization & Custom User Models:

1. **Custom User Models:**
   * Why must you configure `AUTH_USER_MODEL = "accounts.CustomUser"` **before** running your first `python manage.py migrate`?
   * What is the difference between `AbstractUser` and `AbstractBaseUser`?
   * How should you reference the User model inside `models.py` (`ForeignKey`), versus inside `views.py` or `forms.py`?
2. **Passwords & Sessions:**
   * Why does `user.password = "my_secret"` break login, and what method must you call instead?
   * What is the difference between `authenticate(request, ...)` and `login(request, user)`?
3. **`LogoutView` in Django 5.0+ / 5.2 LTS:**
   * Why does clicking `<a href="{% url 'logout' %}">Log Out</a>` fail with `405 Method Not Allowed` in Django 5.2 LTS? How must you implement the Logout button instead?
4. **Access Control (`@login_required` vs `LoginRequiredMiddleware` vs Object Ownership):**
   * How does `[Django 5.1+ / 5.2 LTS]` `LoginRequiredMiddleware` + `@login_not_required` differ from `@login_required`?
   * Why isn't `@login_required` enough to protect an endpoint like `/blog/posts/<int:post_id>/edit/`?
5. **Permissions & Groups:** Why should you assign permissions to a `Group` (and add users to that `Group`) rather than assigning permissions directly to individual `User` records?

---

## Hands-On Practice Exercise

Test your full authentication and authorization pipeline:

1. Start your server (`python manage.py runserver`) and create a `Category` in `/admin/`.
2. Log out using your navbar's **Log Out** button, then visit `/accounts/register/` to register a new regular user named **`alice`**.
3. As **`alice`**, create a new blog post (`/blog/posts/new/`). Verify that `post.author` is automatically set to `alice`.
4. Log out of `alice`, register a second user named **`bob`**, and try visiting `/blog/posts/1/edit/` in your browser—verify that Django blocks Bob with a **`403 Forbidden`** response!
5. Add a custom permission `("feature_product", "Can mark a product as featured")` inside `Product.Meta.permissions` in `catalog/models.py`, run `makemigrations` and `migrate`, and check for `{% if perms.catalog.feature_product %}` in your template!
