> [!abstract] Goal
> Wire Django's built-in authentication views, templates, and URL names for login, logout, and password reset without implementing password handling yourself.

---

## 1. What Auth Views Do

Django's built-in class-based views handle credential checking, session login/logout, and secure password-reset tokens. You provide URLs, templates, email configuration, and redirect settings. Password-reset emails intentionally avoid revealing whether an account exists.

| View | URL name | Template |
|---|---|---|
| `LoginView` | `login` | `registration/login.html` |
| `LogoutView` | `logout` | Usually POST form |
| `PasswordResetView` | `password_reset` | `registration/password_reset_form.html` |
| `PasswordResetDoneView` | `password_reset_done` | `registration/password_reset_done.html` |
| `PasswordResetConfirmView` | `password_reset_confirm` | `registration/password_reset_confirm.html` |
| `PasswordResetCompleteView` | `password_reset_complete` | `registration/password_reset_complete.html` |

> [!note] Running example
> Use `config/urls.py` and templates under the project template directory. No schema changes.

---

## 2. Core Mechanics: URLs and Login

```python
# config/urls.py
from django.contrib.auth import views as auth_views
from django.urls import path

urlpatterns = [
    path("accounts/login/", auth_views.LoginView.as_view(), name="login"),
    path("accounts/logout/", auth_views.LogoutView.as_view(), name="logout"),
    path("accounts/password-reset/", auth_views.PasswordResetView.as_view(), name="password_reset"),
    path("accounts/password-reset/done/", auth_views.PasswordResetDoneView.as_view(), name="password_reset_done"),
    path("accounts/reset/<uidb64>/<token>/", auth_views.PasswordResetConfirmView.as_view(), name="password_reset_confirm"),
    path("accounts/reset/done/", auth_views.PasswordResetCompleteView.as_view(), name="password_reset_complete"),
]
```

```python
# config/settings.py
LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "task-list"
LOGOUT_REDIRECT_URL = "login"
```

```html
{# templates/registration/login.html #}
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <input type="hidden" name="next" value="{{ next }}">
    <button type="submit">Sign in</button>
</form>
```

What the code above does:

- Django validates credentials and rotates the session key at login.
- `next` returns a user to the page they originally requested; Django validates redirects to avoid open redirects.
- The password reset flow emails a one-time token link; configure an email backend for actual delivery.

> [!important]
> Logout changes server-side state. Use a POST form with CSRF protection rather than a GET link.

---

## 3. Password Reset Flow

Create all four reset templates named in Section 1. Configure email for development and production; `console.EmailBackend` prints messages to the terminal only.

```python
# config/settings.py (development only)
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
DEFAULT_FROM_EMAIL = "webmaster@example.com"
```

```mermaid
sequenceDiagram
    participant U as User
    participant D as Django
    participant M as Mail backend
    U->>D: Submit email address
    D->>M: Send token link if account eligible
    M-->>U: Reset link
    U->>D: Open token and set new password
    D-->>U: Password reset complete
```

The response is deliberately similar whether the address exists or not, reducing account enumeration. In production, configure a real mail provider and protect its credentials as secrets.

---

## 4. Comparison: Safe Logout

```html
{# WRONG: GET link changes authentication state and can be triggered cross-site #}
<a href="{% url 'logout' %}">Log out</a>
```

```html
{# RIGHT: POST request protected by CSRF middleware #}
<form method="post" action="{% url 'logout' %}">
    {% csrf_token %}
    <button type="submit">Log out</button>
</form>
```

> [!warning]
> In current Django versions, `LogoutView` logs out on POST. A GET link may return 405 rather than logging out; do not weaken the method restriction to restore the old pattern.

---

## 5. Testing the Flow

```python
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse


class AuthViewTests(TestCase):
    def test_login_page_renders(self):
        response = self.client.get(reverse("login"))
        self.assertEqual(response.status_code, 200)

    def test_login_sets_authenticated_session(self):
        User = get_user_model()
        User.objects.create_user(username="reader", password="safe-test-password")
        response = self.client.post(reverse("login"), {"username": "reader", "password": "safe-test-password"})
        self.assertEqual(response.status_code, 302)
        self.assertTrue("_auth_user_id" in self.client.session)

    def test_logout_is_post(self):
        response = self.client.get(reverse("logout"))
        self.assertEqual(response.status_code, 405)
```

Use Django's test client; do not assert exact reset email wording. Test that the flow sends mail using Django's test email outbox.

---

## 6. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Missing reset templates | `TemplateDoesNotExist` | Create all named templates |
| No email backend | Reset email cannot be delivered | Configure provider; console backend only in development |
| Logout as a GET link | Unsafe state change or 405 | Use POST and CSRF token |
| Exposing whether email exists | Account enumeration | Keep reset responses generic |
| Hard-coded redirect URLs | Broken navigation | Use named URL settings and `{% url %}` |

---

## 7. Practice and Resources

- Add the six auth URL routes and templates; exercise reset using the console email backend.
- Test valid login, invalid login, and POST logout.
- Django docs: [Using authentication views](https://docs.djangoproject.com/en/5.2/topics/auth/default/)
- Django docs: [Password management](https://docs.djangoproject.com/en/5.2/topics/auth/default/#password-management)

---

## Summary

> [!success] Key takeaways
> - Use Django's built-in auth views rather than writing password handling yourself.
> - Login uses sessions; logout should be POST with CSRF protection.
> - Password reset uses time-limited tokens and generic responses.
> - Console email is development-only; production requires a secure provider.
> - Test session state, status codes, and email delivery.
> - Next: Note 03 creates a custom user model before initial migrations.
