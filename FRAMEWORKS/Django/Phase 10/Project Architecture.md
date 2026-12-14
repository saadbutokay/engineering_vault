> [!abstract] Goal
> Place domain behaviour, persistence, and query composition in clear Django boundaries without turning the codebase into an unnecessary maze of layers.


---

## 1. Architecture Is About Boundaries

A Django app can use model methods for behaviour closely tied to one entity, services for workflows crossing multiple objects or external systems, and selectors/querysets for reusable read logic. These are conventions, not framework mandates. Start with the simplest code that remains clear and testable.

| Layer | Typical responsibility |
|---|---|
| Model/domain method | Invariant or behaviour of one entity |
| Manager/QuerySet | Reusable query composition |
| Selector | Application read query with clear intent |
| Service | Multi-step use case, transaction, external side effects |
| View/API endpoint | HTTP translation, auth, validation, response |

> [!note] Running example
> Refactor a post publishing flow in `blog`. No schema changes.

---

## 2. Core Mechanics: Explicit Service and QuerySet

```python
# blog/models.py
from django.db import models


class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status="published")


class Post(models.Model):
    title = models.CharField(max_length=200)
    status = models.CharField(max_length=20)
    objects = PostQuerySet.as_manager()
```

```python
# blog/services.py
from django.db import transaction


@transaction.atomic
def publish_post(*, post, actor):
    if not actor.has_perm("blog.change_post"):
        raise PermissionError("Actor cannot publish posts.")
    post.status = "published"
    post.save(update_fields=["status"])
    transaction.on_commit(lambda: notify_subscribers.delay(post.pk))
    return post
```

The view authenticates and validates the request, then calls the use case. Keep authorization policy explicit at the boundary and in the service where non-HTTP callers may also invoke it.

> [!important]
> A service layer is useful when it gives a workflow a name and test boundary. One-line wrappers around every ORM call add indirection without value.

---

## 3. Fat Models vs Services

"Fat models" means domain behaviour belongs near data; it does not mean every workflow belongs in `save()`. Use model methods for local invariants and state transitions. Use services for coordination, transactions, permissions, queues, and external side effects. Use QuerySets/managers for reusable filtering.

---

## 4. Wrong and Right

```python
# WRONG: view coordinates permissions, state, database, and notification side effects
post.status = "published"
post.save()
notify_subscribers.delay(post.pk)
```

```python
# RIGHT: view delegates an explicit use case with transactional semantics
post = publish_post(post=post, actor=request.user)
```

> [!warning]
> Moving code into a service does not automatically improve architecture. Preserve a clear dependency direction and avoid circular imports between apps.

---

## 5. Testing and Common Mistakes

Test model invariants as domain tests, services with transaction and side-effect boundaries, and views for HTTP/auth behaviour. Avoid mocking the service in every test; otherwise the main business flow is never exercised.

| Mistake | Fix |
|---|---|
| Service for every line | Add layers only for real reuse/orchestration |
| Business logic in views | Extract named workflows when complexity warrants |
| External side effects inside model `save()` | Use explicit services and `on_commit()` |
| Giant model methods | Split orchestration into collaborators |
| Duplicate query logic | Use a QuerySet method/selector when intent repeats |

---

## 6. Practice and Resources

- Implement `publish_post()` and test permission, transaction, and notification enqueue.
- Keep simple CRUD logic in a view; identify when an explicit service becomes valuable.
- Django docs: [Managers and QuerySets](https://docs.djangoproject.com/en/5.2/topics/db/managers/)
- Django docs: [Transactions](https://docs.djangoproject.com/en/5.2/topics/db/transactions/)

---

## Summary

> [!success] Key takeaways
> - Architecture is responsibility and dependency direction, not directory count.
> - Model methods hold entity behaviour; QuerySets compose reads; services coordinate workflows.
> - Keep views focused on HTTP concerns and explicit authorization.
> - Avoid both anemic models and massive god objects; follow actual complexity.
> - Test each boundary at the level it owns.
> - Next: Note 02 adds custom middleware only for cross-cutting request behaviour.
