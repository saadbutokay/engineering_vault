> [!abstract] Goal
> Understand what Django signals are, how to write and register receivers correctly, which situations they do and do not fire in, and, most importantly, how to decide when a signal is the right tool and when an explicit function call is better.

---
## 1. What a Signal Is
A signal lets one part of the code announce "something happened" so that other parts can react, without the announcer knowing who is listening. This is the observer pattern.

| Term | Meaning |
|---|---|
| Signal | The announcement channel, such as `post_save` |
| Sender | The thing that sends it, usually a model class |
| Receiver | A function that runs when the signal is sent |
| `connect()` | Registers a receiver for a signal |

```mermaid
sequenceDiagram
    participant V as View
    participant M as Post.save()
    participant S as post_save signal
    participant R1 as Receiver A
    participant R2 as Receiver B
    V->>M: post.save()
    M->>M: INSERT or UPDATE
    M->>S: send(sender=Post, instance=post, created=True)
    S->>R1: call
    R1-->>S: returns
    S->>R2: call
    R2-->>S: returns
    S-->>M: done
    M-->>V: save() returns
```

> [!important] Signals are synchronous
> Receivers run in the same thread, one after another, before `save()` returns. They run inside the caller's database transaction. A slow receiver slows the request. A receiver that raises an exception breaks the `save()` call (with `send()`, which is what built-in signals use).

---

## 2. Built-in Signals

### 2.1 Model signals (`django.db.models.signals`)

| Signal | Sent | Common use |
|---|---|---|
| `pre_init`, `post_init` | Around model `__init__` | Rare, avoid (runs on every instance load) |
| `pre_save` | Before `save()` writes | Normalizing data (usually better in `save()`) |
| `post_save` | After `save()` writes | Reacting to create or update |
| `pre_delete` | Before a row is deleted | Collect info before it is gone |
| `post_delete` | After a row is deleted | Clean up files, caches |
| `m2m_changed` | When a many-to-many relation changes | Reacting to tags or members changing |
| `class_prepared` | When a model class is ready | Framework-level code only |

### 2.2 Other built-in signals

| Signal | Module | Sent |
|---|---|---|
| `pre_migrate`, `post_migrate` | `django.db.models.signals` | Around `migrate` |
| `request_started`, `request_finished` | `django.core.signals` | Start and end of each request |
| `got_request_exception` | `django.core.signals` | When a view raises an exception |
| `user_logged_in`, `user_logged_out`, `user_login_failed` | `django.contrib.auth.signals` | Authentication events |
| `setting_changed` | `django.test.signals` | When a setting is overridden in tests |
| `connection_created` | `django.db.backends.signals` | When a new database connection opens |

---

## 3. Writing a Receiver

A receiver is a normal function. Use the `@receiver` decorator to connect it.

```python
from django.db.models.signals import post_save
from django.dispatch import receiver

from .models import Post


@receiver(post_save, sender=Post, dispatch_uid="blog_post_saved")
def post_saved(sender, instance, created, **kwargs):
    if created:
        print(f"New post: {instance.title}")
```

Rules every receiver must follow:

- The first parameter is `sender`.
- The function must accept `**kwargs`. Django may add keyword arguments in the future, and signals always pass some you do not use.
- Always pass `sender=` so the receiver runs only for the model you care about. Without it, the function runs for every model in the project.
- Use `dispatch_uid` (any unique string) so the receiver cannot be registered twice if its module is imported twice.
- Define receivers at module level. Signals keep only a weak reference to the receiver, so a lambda or a function defined inside another function can be garbage collected and silently stop working.

### 3.1 The `post_save` arguments

| Argument | Meaning |
|---|---|
| `sender` | The model class |
| `instance` | The object that was saved |
| `created` | `True` if a new row was inserted, `False` for an update |
| `raw` | `True` when loaded from a fixture (`loaddata`) |
| `using` | The database alias |
| `update_fields` | A frozenset of field names passed to `save(update_fields=...)`, or `None` |

When `raw` is `True`, the database may be in a half-loaded state, so a receiver should usually do nothing:

```python
@receiver(post_save, sender=Post, dispatch_uid="blog_post_saved")
def post_saved(sender, instance, created, raw, **kwargs):
    if raw:
        return
    ...
```

### 3.2 Connecting without the decorator

```python
post_save.connect(post_saved, sender=Post, dispatch_uid="blog_post_saved")
post_save.disconnect(post_saved, sender=Post, dispatch_uid="blog_post_saved")
```

`disconnect()` is mostly useful in tests.

### 3.3 Referring to the sender by string

For a swappable user model, do not import it directly. Model signals accept a string `"app_label.ModelName"`:

```python
from django.conf import settings

@receiver(post_save, sender=settings.AUTH_USER_MODEL, dispatch_uid="create_profile")
def create_profile(sender, instance, created, raw=False, **kwargs):
    ...
```

---

## 4. Registering Signals Correctly

A receiver only works if the module that defines it has been imported. The standard place is `AppConfig.ready()`.

```python
# blog/signals.py  (receivers live here)
# blog/apps.py
from django.apps import AppConfig


class BlogConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "blog"

    def ready(self):
        from . import signals  # noqa: F401
```

- Django finds the single `AppConfig` in `blog/apps.py` automatically when `"blog"` is in `INSTALLED_APPS`.
- The import inside `ready()` is what registers the receivers. Without it, `signals.py` is never loaded and nothing happens, with no error.
- Import inside `ready()`, not at the top of `apps.py`, because models are not loaded yet when `apps.py` is first imported.

To run code only after migrations, connect with the app config as the sender:

```python
from django.db.models.signals import post_migrate

def ready(self):
    from . import signals
    post_migrate.connect(signals.create_default_groups, sender=self)
```

---

## 5. Common Receiver Examples

### 5.1 Create a profile for every new user

```python
from django.contrib.auth import get_user_model
from django.conf import settings
from django.db.models.signals import post_save
from django.dispatch import receiver

from .models import Profile


@receiver(post_save, sender=settings.AUTH_USER_MODEL, dispatch_uid="blog_create_profile")
def create_profile(sender, instance, created, raw=False, **kwargs):
    if created and not raw:
        Profile.objects.create(user=instance)
```

This is a legitimate use: the user model belongs to another app (or to Django), so you cannot edit its `save()`, and users are created from many places (registration, admin, `createsuperuser`).

### 5.2 Delete files when a row is deleted

```python
from django.db import transaction
from django.db.models.signals import post_delete


@receiver(post_delete, sender=Profile, dispatch_uid="blog_delete_avatar")
def delete_avatar(sender, instance, **kwargs):
    if instance.avatar:
        storage, name = instance.avatar.storage, instance.avatar.name
        transaction.on_commit(lambda: storage.delete(name))
```

- Django never deletes uploaded files automatically.
- The file is deleted in `on_commit` because a file deletion cannot be rolled back. If the transaction fails after the file is gone, you would have a row pointing to a missing file.
- Replacing a file on update needs a `pre_save` comparison with the old value. It is easy to get wrong, so many projects use a package such as `django-cleanup` instead.

### 5.3 `m2m_changed`

The sender is the automatic through table: `Post.tags.through`.

```python
from django.db.models.signals import m2m_changed


@receiver(m2m_changed, sender=Post.tags.through, dispatch_uid="blog_post_tags_changed")
def post_tags_changed(sender, instance, action, reverse, pk_set, **kwargs):
    if action not in {"post_add", "post_remove", "post_clear"}:
        return
    # reverse=False: instance is a Post, pk_set holds Tag ids
    # reverse=True:  instance is a Tag,  pk_set holds Post ids
    ...
```

| `action` value | When |
|---|---|
| `pre_add`, `post_add` | Around `add()` and `set()` additions |
| `pre_remove`, `post_remove` | Around `remove()` and `set()` removals |
| `pre_clear`, `post_clear` | Around `clear()` (`pk_set` is `None`) |

`m2m_changed` fires for `add()`, `remove()`, `clear()` and `set()`. It does not fire `post_save`, because the through row is not a `Post` save.

### 5.4 Authentication signals

```python
import logging

from django.contrib.auth.signals import user_logged_in, user_login_failed
from django.dispatch import receiver

logger = logging.getLogger(__name__)


@receiver(user_logged_in, dispatch_uid="log_user_login")
def log_login(sender, request, user, **kwargs):
    logger.info("Login: user=%s ip=%s", user.pk, request.META.get("REMOTE_ADDR"))


@receiver(user_login_failed, dispatch_uid="log_login_failed")
def log_failed_login(sender, credentials, request=None, **kwargs):
    logger.warning("Failed login for %s", credentials.get("username"))
```

Cross-cutting concerns like audit logging are a good fit: the login code should not know about your logging.

### 5.5 Cache invalidation

```python
from django.core.cache import cache
from django.db import transaction
from django.db.models.signals import post_delete, post_save


def _clear_post_cache(sender, **kwargs):
    transaction.on_commit(lambda: cache.delete("post_list"))

post_save.connect(_clear_post_cache, sender=Post, dispatch_uid="blog_clear_cache_save")
post_delete.connect(_clear_post_cache, sender=Post, dispatch_uid="blog_clear_cache_delete")
```

Caching itself is covered in a later phase. The point here is that invalidation must happen after commit, otherwise another request can re-fill the cache with the old data before your transaction is visible.

---

## 6. Custom Signals

You can define your own signals to announce domain events, such as "a post was published".

```python
# blog/events.py
from django.dispatch import Signal

post_published = Signal()
```

Keep custom signal definitions in a module that does not import your models. Then `models.py` can import it without creating a circular import.

Send it from the place where the event happens:

```python
# blog/models.py
from django.db import transaction
from .events import post_published


class Post(models.Model):
    ...

    def publish(self):
        self.status = self.Status.PUBLISHED
        self.published_at = timezone.now()
        self.save(update_fields=["status", "published_at", "updated_at"])
        transaction.on_commit(
            lambda: post_published.send(sender=type(self), post=self)
        )
```

Receive it like any other signal:

```python
# blog/signals.py
from django.dispatch import receiver

from .events import post_published


@receiver(post_published, dispatch_uid="blog_notify_on_publish")
def notify_on_publish(sender, post, **kwargs):
    ...
```

Notes:

- In current Django, `Signal()` takes no arguments. The old `providing_args` argument was removed.
- `send()` calls receivers in order and lets exceptions propagate. `send_robust()` catches exceptions from each receiver, returns them, and continues with the rest.
- Both return a list of `(receiver, response)` pairs.
- Since Django 5.0, signals also support async receivers and `asend()` and `asend_robust()`. With plain `send()`, async receivers are run for you synchronously.

---

## 7. When Signals Do and Do Not Fire

| Operation | Signals sent |
|---|---|
| `save()`, `create()`, `get_or_create()` (when it creates), `update_or_create()` | `pre_save`, `post_save` |
| `QuerySet.update()` | None |
| `bulk_create()`, `bulk_update()` | None |
| `obj.delete()` | `pre_delete`, `post_delete` |
| `QuerySet.delete()` | `pre_delete`, `post_delete` for each object |
| Cascaded deletes | `pre_delete`, `post_delete` for each related object |
| `post.tags.add()`, `remove()`, `clear()`, `set()` | `m2m_changed` only |
| `loaddata` fixtures | `post_save` with `raw=True` |
| Raw SQL (`cursor.execute()`, `raw()`) | None |
| `migrate` | `pre_migrate`, `post_migrate` |

> [!warning] Silent gaps
> A receiver that "keeps data consistent" is only as reliable as the code paths that trigger it. One `update()` or `bulk_create()` call anywhere in the project bypasses it, and nothing tells you. Anything that must always hold belongs in a database constraint, not a signal.

Also note that having a `delete` signal receiver forces Django to load each object before deleting, instead of using a single fast `DELETE` statement. That can make large deletes much slower.

---

## 8. Pitfalls Inside Receivers

### 8.1 Infinite recursion

Saving the same model inside its own `post_save` triggers `post_save` again:

```python
# WRONG: save() inside post_save of the same model
@receiver(post_save, sender=Post, dispatch_uid="bad_recursion")
def bad(sender, instance, **kwargs):
    instance.slug = slugify(instance.title)
    instance.save()          # sends post_save again, forever
```

Fixes:

- Compute the value in `save()` instead (this example never needed a signal).
- Use `Post.objects.filter(pk=instance.pk).update(...)`, which sends no signals.
- Guard with a condition so the second call does nothing.

### 8.2 Side effects before commit

`post_save` runs inside the transaction. If you send an email or enqueue a job there and the transaction rolls back afterwards, the email was still sent. Wrap side effects in `transaction.on_commit()`:

```python
@receiver(post_save, sender=Post, dispatch_uid="blog_post_created_email")
def post_created(sender, instance, created, raw=False, **kwargs):
    if created and not raw:
        transaction.on_commit(lambda: send_new_post_email(instance.pk))
```

Pass the primary key, not the whole object, to anything that runs later or in another process. Background jobs are covered in a later phase.

### 8.3 Per-object queries in bulk operations

A receiver that does a query for each saved object turns a loop of 1,000 saves into 1,000 extra queries. Check receivers whenever a process saves many rows.

### 8.4 Hidden ordering

Receivers run in the order they were connected. Do not write code that depends on that order. If step B must follow step A, call them explicitly in order.

### 8.5 Exceptions

An exception in a receiver breaks the original `save()`. Either handle errors inside the receiver, or accept that the receiver is part of the save and should be fast and reliable.

---

## 9. When NOT to Use Signals

Signals are a tool for decoupling. Using them inside one app, for logic that app already owns, adds indirection without any decoupling.

```mermaid
flowchart TD
    A["Something must happen after an event"] --> B{"Is the sender code yours to edit?"}
    B -->|No: third-party or Django model| S["Signal is a good fit"]
    B -->|Yes| C{"Must the sender not know about the listener, such as a reusable app?"}
    C -->|Yes| S
    C -->|No| D{"Is it core business logic of this app?"}
    D -->|Yes| E["Explicit function call: model method or service function"]
    D -->|No| F{"Is it a side effect like email or API call?"}
    F -->|Yes| G["on_commit plus a function or background task"]
    F -->|No| H["Compute in save() or a model method"]
```

### 9.1 Signal versus explicit call

The signal version:

```python
# blog/signals.py
@receiver(post_save, sender=Comment, dispatch_uid="blog_comment_notify")
def notify_author(sender, instance, created, **kwargs):
    if created:
        send_comment_email(instance)
```

Reading `Comment.objects.create(...)` in a view gives no hint that an email will be sent. To find out, you must search the whole project for receivers.

The explicit version:

```python
# blog/services.py
from django.db import transaction


@transaction.atomic
def add_comment(*, post, author, body):
    comment = Comment.objects.create(post=post, author=author, body=body)
    transaction.on_commit(lambda: send_comment_email(comment.pk))
    return comment
```

```python
# blog/views.py
comment = add_comment(post=post, author=request.user, body=form.cleaned_data["body"])
```

Advantages of the explicit version:

- The flow is visible by reading one function.
- It is easy to test, with no need to register or disconnect receivers.
- It runs only where you call it. Data fixes, imports and shell sessions can create comments without sending email.
- Order and error handling are under your control.

### 9.2 Summary of good and bad uses

| Good use | Why |
|---|---|
| React to a model you do not own (User, third-party apps) | You cannot edit its code |
| Reusable app that must not depend on the project | Decoupling is the whole point |
| Audit logging, metrics, login tracking | Cross-cutting, not core logic |
| Cache invalidation and file cleanup | Must happen on every delete or save path |
| `post_migrate` setup such as default groups | Runs at the right moment |

| Bad use | Better tool |
|---|---|
| Core business rule of your own app | Service function or model method |
| Computing a field from other fields | `save()` override or a property |
| A rule that must always hold | Database constraint |
| Sending email or calling an API inline | `on_commit` plus a function or background task |
| Chaining many models together through signals | One explicit service function |
| Anything that must work with `update()` and `bulk_create()` | Explicit code, constraint, or database trigger |

A practical rule: if you own both the sender and the receiver, and they live in the same app, prefer a direct function call.

---

## 10. Testing Signals

Test the effect, not the wiring:

```python
from django.contrib.auth import get_user_model
from django.core import mail
from django.test import TestCase

from .models import Profile


class ProfileSignalTests(TestCase):
    def test_profile_created_with_user(self):
        user = get_user_model().objects.create_user("ana", password="pass12345")
        self.assertTrue(Profile.objects.filter(user=user).exists())

    def test_no_duplicate_profile_on_update(self):
        user = get_user_model().objects.create_user("ben", password="pass12345")
        user.first_name = "Ben"
        user.save()
        self.assertEqual(Profile.objects.filter(user=user).count(), 1)
```

For receivers that use `on_commit`, a `TestCase` wraps each test in a transaction that is never committed, so the callbacks never run. Capture and run them:

```python
def test_email_sent_after_commit(self):
    with self.captureOnCommitCallbacks(execute=True) as callbacks:
        Post.objects.create(title="Hi", body="x", author=self.user)
    self.assertEqual(len(callbacks), 1)
    self.assertEqual(len(mail.outbox), 1)
```

To test code without a receiver running, disconnect it temporarily:

```python
post_save.disconnect(post_created, sender=Post, dispatch_uid="blog_post_created_email")
self.addCleanup(
    post_save.connect, post_created, sender=Post, dispatch_uid="blog_post_created_email"
)
```

Needing to do this often is a sign the logic would be easier to test as a plain function.

---

## 11. Debugging Signals That Do Not Fire

Check these in order:

1. Is the app in `INSTALLED_APPS`?
2. Does `AppConfig.ready()` import the signals module?
3. Is the `AppConfig` actually used (not an old `default_app_config` style, and not a mismatched `name`)?
4. Is the `sender` correct? A receiver for `Post` does not run for a subclass of a different model.
5. Was the row written by `update()`, `bulk_create()`, `bulk_update()` or raw SQL?
6. Is the receiver defined inside a function or as a lambda (weak reference collected)?
7. Is the receiver returning early because `created` or `raw` is not what you assumed?

To inspect what is connected, check `post_save.receivers` in the shell.

---

## 12. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Not importing `signals.py` in `ready()` | Receivers never registered, no error | Import in `AppConfig.ready()` |
| Missing `**kwargs` in the receiver | `TypeError` when Django passes extra arguments | Always accept `**kwargs` |
| Omitting `sender=` | Receiver runs for every model | Always pass `sender` |
| No `dispatch_uid` | Receiver can run twice if imported twice | Add a unique `dispatch_uid` |
| Lambda or nested function as receiver | Garbage collected, stops firing | Module-level function |
| Not checking `created` | Runs on every update | Check `created` |
| Not checking `raw` | Breaks `loaddata` | Return early if `raw` |
| `instance.save()` inside `post_save` | Infinite recursion | Use `update()`, `save()` override, or a guard |
| Email or API call directly in the receiver | Side effect happens even on rollback, slows the request | `transaction.on_commit()` |
| Expecting signals from `update()` or `bulk_create()` | Receiver silently skipped | Explicit code or a constraint |
| Using signals for core logic in one app | Hidden control flow, hard to debug | Service function or model method |
| Relying on receiver order | Fragile behavior | Call steps explicitly |
| Importing the user model directly as sender | Breaks with a custom user model | Use `settings.AUTH_USER_MODEL` |
| Passing `providing_args` to `Signal()` | `TypeError` in current Django | Use `Signal()` |

---

## 13. Practice Exercises

- Write a `post_save` receiver that creates a `Profile` for each new user. Verify with `createsuperuser` and the admin.
- Add a `print` to a `post_save` receiver for `Post`, then trigger it with `save()`, `create()`, `update()` and `bulk_create()`. Record which ones fire.
- Create a receiver that calls `instance.save()` on the same model and observe the recursion. Fix it with `update()`.
- Write a `post_delete` receiver that removes a `Profile` avatar file after commit.
- Write an `m2m_changed` receiver for `Post.tags.through` and print `action`, `reverse` and `pk_set` for `add`, `remove`, `set` and `clear`, from both the post side and the tag side.
- Define a custom `post_published` signal in `events.py`, send it from `Post.publish()` using `on_commit`, and write a receiver for it.
- Rewrite the comment notification once as a signal and once as a service function. Compare how you would test each.
- Write a test using `captureOnCommitCallbacks(execute=True)` for a receiver that uses `on_commit`.
- Review your project and list every receiver. For each one, decide whether it should stay a signal or become an explicit call.

---

## 14. Resources

- Django docs, signals topic guide: https://docs.djangoproject.com/en/5.2/topics/signals/
- Django docs, signals reference (built-in signals): https://docs.djangoproject.com/en/5.2/ref/signals/
- Django docs, `transaction.on_commit()`: https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit
- Django docs, applications and `AppConfig.ready()`: https://docs.djangoproject.com/en/5.2/ref/applications/
- Django docs, testing tools (`captureOnCommitCallbacks`): https://docs.djangoproject.com/en/5.2/topics/testing/tools/
- Django docs, authentication signals: https://docs.djangoproject.com/en/5.2/ref/contrib/auth/#module-django.contrib.auth.signals

---

## Summary

> [!success] Key takeaways
> - A signal announces an event. Receivers react. Django signals are synchronous and run in the caller's transaction.
> - A receiver takes `sender` first and `**kwargs` last. Always pass `sender=` and a `dispatch_uid`, and define receivers at module level.
> - Register receivers by importing the signals module inside `AppConfig.ready()`. A forgotten import fails silently.
> - In `post_save`, check `created` and `raw`.
> - `update()`, `bulk_create()`, `bulk_update()` and raw SQL send no model signals. `QuerySet.delete()` and cascades do send delete signals per object.
> - Never call `save()` on the same model inside its own `post_save`. Use `update()` or a `save()` override.
> - Put side effects (email, API calls, cache clearing, file deletion) in `transaction.on_commit()`.
> - Use `m2m_changed` with `Model.field.through` as the sender, and check `action` and `reverse`.
> - Define custom signals with `Signal()`, keep them in a module that does not import models, and use `send_robust()` when one failing receiver must not stop the others.
> - Signals fit models you do not own, reusable apps, and cross-cutting concerns such as audit logging and cache invalidation.
> - For the core business flow of your own app, prefer explicit service functions or model methods. They are visible, testable, and run only when called.
> - Rules that must always hold belong in database constraints, not in signals.

---