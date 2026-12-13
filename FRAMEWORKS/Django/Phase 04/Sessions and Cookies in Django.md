> [!abstract] Goal
> Understand how Django keeps a user signed in across requests, use session data carefully, and configure cookie flags that reduce theft and cross-site risks.

---

## 1. Session vs Cookie

HTTP requests are independent. Django sessions store server-side state and send the browser a session ID cookie; the cookie usually does not contain the session contents. Authentication uses this mechanism to remember the logged-in user. Cookies are controlled by the browser and must be treated as untrusted input.

| Term | Meaning |
|---|---|
| Cookie | Small browser-stored value sent with matching requests |
| Session | Server-side state associated with a session key |
| Session key | Random identifier typically stored in a cookie |
| `request.session` | Dictionary-like session API |

> [!note] Running example
> Use `request.session` in the `blog` app. No schema changes.

---

## 2. Core Mechanics: Session Values

```python
# blog/views.py
from django.shortcuts import redirect, render


def remember_filter(request):
    if request.method == "POST":
        request.session["post_status_filter"] = request.POST.get("status", "")
        return redirect("post-list")
    return render(request, "blog/filter.html", {
        "status": request.session.get("post_status_filter", ""),
    })
```

Django serializes session values; store simple JSON-compatible data such as strings, numbers, lists, and dictionaries. Authentication login rotates the session key to mitigate session fixation.

> [!important]
> Never store passwords, payment data, or secrets in a session. The default database session backend is server-side, but session contents still deserve sensitive-data handling.

---

## 3. Cookie Security Settings

| Setting | Security effect |
|---|---|
| `SESSION_COOKIE_SECURE=True` | Send session cookie only over HTTPS |
| `SESSION_COOKIE_HTTPONLY=True` | Prevent JavaScript from reading it |
| `SESSION_COOKIE_SAMESITE="Lax"` | Reduce cross-site cookie sending; validate flow needs |
| `CSRF_COOKIE_SECURE=True` | Send CSRF cookie only over HTTPS |
| `CSRF_COOKIE_HTTPONLY` | Controls JS access to CSRF cookie; choose based on frontend design |
| `SESSION_COOKIE_AGE` | Session lifetime in seconds |

---

## 4. Wrong and Right

```python
# WRONG: place sensitive credential data in the session
request.session["password"] = request.POST["password"]
```

```python
# RIGHT: rely on Django authentication and store only non-sensitive preferences
request.session["preferred_page_size"] = 20
```

> [!warning]
> Cookies can be stolen, copied, or replayed. HTTPS and secure flags protect transport and browser access, but cannot make an exposed account safe by themselves.

---

## 5. Testing Sessions

```python
from django.test import TestCase
from django.urls import reverse


class SessionTests(TestCase):
    def test_filter_is_remembered(self):
        session = self.client.session
        session["post_status_filter"] = "draft"
        session.save()
        response = self.client.get(reverse("remember-filter"))
        self.assertEqual(response.context["status"], "draft")
```

Check cookie flags in deployment settings and response cookies; the test client does not simulate a real TLS network.

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Putting secrets in session | Sensitive data exposure | Store only minimal state |
| Disabling session rotation | Session fixation risk | Keep Django auth behaviour intact |
| Secure cookie on HTTP-only local site | Cookie not sent in development | Separate dev/prod settings carefully |
| Assuming SameSite replaces CSRF | Cross-site attacks may remain | Keep CSRF middleware and tokens |

---

## 7. Practice and Resources

- Store a non-sensitive display preference in the session and test it.
- Inspect session and CSRF cookies in browser DevTools.
- Django docs: [Sessions](https://docs.djangoproject.com/en/5.2/topics/http/sessions/)
- Django docs: [Settings: session and CSRF cookies](https://docs.djangoproject.com/en/5.2/ref/settings/)

---

## Summary

> [!success] Key takeaways
> - Django sessions persist state; the browser usually holds only a session identifier.
> - Store minimal non-sensitive values; cookies and sessions are not trust boundaries.
> - Use Secure, HttpOnly, and SameSite cookie attributes appropriately in production.
> - SameSite does not replace CSRF protection.
> - Test application behaviour and inspect production cookie flags.
> - Next: Note 06 introduces social login with django-allauth.
