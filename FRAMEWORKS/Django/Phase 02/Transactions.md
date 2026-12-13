> [!abstract] Goal
> Understand what a database transaction is, how Django handles transactions by default, how to use `atomic()` (including nesting and savepoints), how to run side effects safely with `on_commit()`, and how to prevent race conditions with `F()`, `select_for_update()` and isolation levels.

---
## 1. What a Transaction Is

A transaction groups several database operations into one unit: either all of them are saved, or none are.

Classic example: moving money between two accounts. Debiting one account and crediting the other must succeed or fail together.

| Property | Meaning |
|---|---|
| Atomicity | All statements succeed, or all are undone |
| Consistency | The database moves from one valid state to another (constraints hold) |
| Isolation | Concurrent transactions do not see each other's half-finished work (to a degree, see section 8) |
| Durability | After commit, the data survives a crash |

Together these are called ACID.

```mermaid
flowchart LR
    A["BEGIN"] --> B["Statement 1"]
    B --> C["Statement 2"]
    C --> D{"Everything OK?"}
    D -->|Yes| E["COMMIT: changes saved"]
    D -->|"No (exception)"| F["ROLLBACK: changes discarded"]
```

---

## 2. Django's Default: Autocommit

By default Django runs in **autocommit** mode. Each query is its own tiny transaction and is committed immediately.

```python
post.title = "New title"
post.save()          # committed right now
post.author.profile.bio = "Hi"
post.author.profile.save()   # a separate commit
```

If the second save fails, the first one is already permanent. That is the problem `atomic()` solves.

> [!note]
> Operations that issue several statements internally, such as `delete()` with cascades, already run inside a transaction that Django opens for you. `get_or_create()` and `update_or_create()` also use one. The trouble starts with multiple separate ORM calls that must belong together.

---

## 3. `transaction.atomic()`

`atomic()` wraps a block of code in a transaction. It works as a context manager and as a decorator.

```python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(user=user)
    OrderItem.objects.create(order=order, product=product, quantity=2)
    # if anything above or here raises, both rows are rolled back
```

```python
@transaction.atomic
def place_order(user, items):
    ...
```

Behavior:

- On normal exit, Django commits (if this is the outermost block).
- If an exception leaves the block, Django rolls back and the exception continues to propagate.
- The rollback only undoes **database** work. Python variables, files, emails and API calls are not undone.

> [!note] Running example
> This note uses the shop models from earlier notes with these assumed fields: `Product(name, price, stock)`, `Order(user, status, total)` and `OrderItem(order, product, quantity, unit_price)`. Adjust names to match your project.

### 3.1 Let exceptions leave the block

```python
# WRONG: the exception is swallowed inside the block, so atomic() never rolls back
with transaction.atomic():
    try:
        Order.objects.create(user=user)
        OrderItem.objects.create(order_id=999999, product=product, quantity=1)
    except IntegrityError:
        pass   # the first insert is still pending and will be committed
```

```python
# RIGHT: catch outside the atomic block
try:
    with transaction.atomic():
        Order.objects.create(user=user)
        OrderItem.objects.create(order_id=999999, product=product, quantity=1)
except IntegrityError:
    ...   # everything inside was rolled back
```

On PostgreSQL there is a second problem with the WRONG version. Once a statement fails, the whole transaction is in an error state, and Django raises `TransactionManagementError: An error occurred in the current transaction. You can't execute queries until the end of the 'atomic' block.` on the next query.

> [!important] The rule
> Catch database errors **outside** the `atomic()` block, or wrap the risky statement in its own inner `atomic()` (next section).

### 3.2 Forcing a rollback without an exception

```python
with transaction.atomic():
    ...
    if something_is_wrong:
        transaction.set_rollback(True)   # rolls back when the block exits
```

This is rarely needed. Raising an exception is usually clearer.

---

## 4. Nesting and Savepoints

`atomic()` blocks can be nested. Only the **outermost** block starts a real transaction and commits it. Each inner block creates a **savepoint**, a marker you can roll back to without losing the whole transaction.

```python
@transaction.atomic
def import_posts(rows):
    for row in rows:
        try:
            with transaction.atomic():          # savepoint per row
                Post.objects.create(**row)
        except IntegrityError:
            skipped.append(row)                 # only this row is undone
    # all successful rows are committed together when the function returns
```

```mermaid
flowchart TD
    A["Outer atomic: BEGIN"] --> B["Insert row 1"]
    B --> C["Inner atomic: SAVEPOINT s1"]
    C --> D["Insert row 2 raises IntegrityError"]
    D --> E["ROLLBACK TO s1: row 2 undone, row 1 kept"]
    E --> F["Insert row 3"]
    F --> G["Outer exits normally: COMMIT rows 1 and 3"]
```

Useful options:

| Option | Meaning |
|---|---|
| `atomic(savepoint=False)` | Inner block does not create a savepoint. An error inside marks the whole outer transaction for rollback. Saves a little overhead. |
| `atomic(durable=True)` | Raises `RuntimeError` if the block is nested inside another `atomic()`. Use it to guarantee that the block really commits when it exits. |
| `atomic(using="other_db")` | Use a different database alias. |

Manual savepoint functions (`transaction.savepoint()`, `savepoint_rollback()`, `savepoint_commit()`) exist, but nested `atomic()` blocks are almost always clearer.

### 4.1 Handling a unique collision with a retry

```python
from django.db import IntegrityError, transaction
from django.utils.text import slugify


def create_post(*, title, body, author):
    base = slugify(title)
    for attempt in range(5):
        slug = base if attempt == 0 else f"{base}-{attempt + 1}"
        try:
            with transaction.atomic():
                return Post.objects.create(title=title, slug=slug, body=body, author=author)
        except IntegrityError:
            continue
    raise ValueError("Could not find a free slug")
```

The inner `atomic()` is what keeps this safe even if the caller is already inside a transaction. A catch: if the `IntegrityError` was caused by a different constraint (for example the unique title per author), this loop retries pointlessly. In real code, check which constraint failed or validate first.

---

## 5. Transactions in Web Requests

### 5.1 `ATOMIC_REQUESTS`

```python
DATABASES = {
    "default": {
        # ...
        "ATOMIC_REQUESTS": True,
    }
}
```

With this setting, Django wraps **each view call** in `atomic()`. If the view returns a response normally, Django commits. If the view raises an exception, it rolls back.

Things to know:

- Only the view is wrapped. Middleware and the rendering of template responses run outside the transaction.
- A view that returns a 4xx or 5xx response **without raising** still commits. Only exceptions cause a rollback.
- If you catch an exception inside the view, Django does not see it and commits.
- Every request, even a plain read-only page, opens a transaction. That has a small cost and can hold connections longer under heavy traffic.
- Opt a view out with `@transaction.non_atomic_requests`. Class-based views (covered in the next phase) need this applied to `dispatch` with `method_decorator`.

### 5.2 Which approach to use

| Approach | Good for | Drawback |
|---|---|---|
| `ATOMIC_REQUESTS = True` | Small and medium projects, simple safety net | Wraps everything, including slow views and read-only views |
| Explicit `atomic()` in services | Larger projects, precise control | You must remember to add it |

A common professional style: leave `ATOMIC_REQUESTS` off, and put `@transaction.atomic` on service functions that write to more than one table. The transaction then covers exactly the writes that belong together.

> [!warning] Async
> `atomic()` does not work as an async context manager. In async views, run the transactional code in a synchronous function and call it with `sync_to_async`. Async Django is covered in a later phase.

---

## 6. `transaction.on_commit()`: Side Effects That Wait

Anything that cannot be rolled back (sending email, calling an API, enqueueing a background job, clearing a cache) should run **after** the data is really committed.

```python
@transaction.atomic
def place_order(user, items):
    order = Order.objects.create(user=user)
    ...
    transaction.on_commit(lambda: send_confirmation_email(order.pk))
    return order
```

How it behaves:

| Situation | What happens to the callback |
|---|---|
| Transaction commits | Runs right after the commit, in registration order |
| Transaction rolls back | Never runs |
| Registered inside a savepoint that is rolled back | Discarded |
| Registered when no transaction is active (autocommit) | Runs immediately |

```mermaid
sequenceDiagram
    participant V as Service function
    participant DB as Database
    participant C as on_commit callback
    V->>DB: BEGIN
    V->>DB: INSERT order
    V->>C: register callback
    V->>DB: COMMIT
    DB-->>V: committed
    V->>C: run callback now
```

Details:

- Pass **primary keys**, not full objects, to anything that runs later or in another process. The callback should re-read fresh data.
- If one callback raises an exception, later callbacks do not run, and the exception propagates (the data is already committed). Pass `robust=True` (Django 4.2+) to log the error and continue with the others:

```python
transaction.on_commit(send_confirmation_email_task, robust=True)
```

- The commit has already happened when the callback runs, so a failing callback cannot undo the data. Make callbacks safe to retry, or hand the work to a background task queue (covered in a later phase).

> [!tip]
> Enqueueing a background job with a plain call inside `atomic()` is a classic bug: the worker starts, looks up the row by id, and does not find it because the transaction has not committed yet. `on_commit` fixes that.

---

## 7. Preventing Race Conditions

A race condition happens when two requests read the same data, both decide something based on it, and both write.

```mermaid
sequenceDiagram
    participant A as Request A
    participant DB as Database
    participant B as Request B
    A->>DB: read stock = 1
    B->>DB: read stock = 1
    A->>DB: write stock = 0 (sold)
    B->>DB: write stock = 0 (also sold)
    Note over A,B: Two customers bought the last item
```

`atomic()` alone does **not** fix this. Under the default isolation level both transactions can still read the same old value. You need one of the tools below.

### 7.1 Single atomic update with `F()`

```python
from django.db.models import F

updated = Product.objects.filter(pk=product.pk, stock__gte=qty).update(
    stock=F("stock") - qty
)
if updated == 0:
    raise OutOfStock(product)
```

- The check and the write happen in **one SQL statement**, so there is no gap.
- `update()` returns the number of rows changed, which tells you whether the condition held.
- This is the best solution when it fits: no explicit lock, fast.
- It skips `save()` and signals (as covered in earlier notes).

### 7.2 Pessimistic locking with `select_for_update()`

When you need to read several rows, make decisions, then write, lock the rows first.

```python
@transaction.atomic
def place_order(*, user, quantities):
    # quantities: {product_id: qty}
    products = (
        Product.objects.select_for_update()
        .filter(pk__in=quantities)
        .order_by("pk")                 # consistent lock order avoids deadlocks
    )
    order = Order.objects.create(user=user, status="pending")
    total = 0
    for product in products:            # the query runs here and the rows get locked
        qty = quantities[product.pk]
        if product.stock < qty:
            raise OutOfStock(product)
        product.stock -= qty
        product.save(update_fields=["stock"])
        OrderItem.objects.create(
            order=order, product=product, quantity=qty, unit_price=product.price
        )
        total += product.price * qty
    order.total = total
    order.save(update_fields=["total"])
    transaction.on_commit(lambda: send_confirmation_email(order.pk))
    return order
```

What `select_for_update()` does:

- Locks the selected rows until the transaction ends. Other transactions that try to lock or modify them **wait**.
- Must run inside `atomic()`. Outside a transaction it raises `TransactionManagementError`.
- The lock is taken when the queryset is **evaluated**, not when it is built. Make sure it is evaluated inside the `atomic()` block.
- Has no effect on SQLite (the database is locked differently), so concurrency behavior must be tested on PostgreSQL.

Options:

| Option | Effect |
|---|---|
| `nowait=True` | Do not wait. Raise `DatabaseError` immediately if a row is locked. |
| `skip_locked=True` | Skip rows that are locked. Useful for job-queue style "take the next free item". |
| `of=("self",)` | Lock only the main table's rows, not tables pulled in with `select_related()`. Required when joining nullable relations. |
| `no_key=True` | PostgreSQL only: a weaker lock that still lets other transactions insert rows referencing this one. |

### 7.3 Optimistic locking

Instead of locking, add a `version` field. Update only if the version has not changed, and retry or report a conflict otherwise.

```python
updated = Product.objects.filter(pk=product.pk, version=product.version).update(
    stock=new_stock, version=F("version") + 1
)
if updated == 0:
    raise ConflictError("Someone else changed this product")
```

This suits data that is rarely edited by two people at once (for example an admin editing a product page), where holding locks would be wasteful.

### 7.4 Choosing a tool

| Situation | Tool |
|---|---|
| Increment, decrement, or conditional change of one row | `F()` with a conditional `update()` |
| Read several rows, decide, then write them | `select_for_update()` inside `atomic()` |
| Conflicts are rare, user edits take a long time | Optimistic version field |
| "At most one row may exist" | Unique constraint (and catch `IntegrityError`) |

---

## 8. Isolation Levels

Isolation decides what one transaction can see of another's work.

| Level | What it prevents | Notes |
|---|---|---|
| Read committed | Reading uncommitted data | **PostgreSQL default.** Each statement sees the latest committed data. |
| Repeatable read | Also: the same row changing between two reads in one transaction | Transaction works on a snapshot. Conflicting updates raise serialization errors. |
| Serializable | Also: all anomalies; behaves as if transactions ran one at a time | Highest safety, highest chance of serialization failures. |

You can change the level for the whole connection:

```python
from psycopg import IsolationLevel

DATABASES = {
    "default": {
        # ...
        "OPTIONS": {"isolation_level": IsolationLevel.REPEATABLE_READ},
    }
}
```

> [!warning]
> At repeatable read and serializable levels, PostgreSQL can abort a transaction with a serialization failure. Django raises it as a database `OperationalError`. Your code must be ready to **retry the whole transaction**. Most applications stay on read committed and use `F()` and `select_for_update()` for the few places that need more.

---

## 9. Deadlocks

A deadlock happens when two transactions each hold a lock the other needs:

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant P1 as Row 1
    participant P2 as Row 2
    participant B as Transaction B
    A->>P1: lock row 1
    B->>P2: lock row 2
    A->>P2: wait for row 2
    B->>P1: wait for row 1
    Note over A,B: Each waits for the other
```

PostgreSQL detects this, aborts one transaction, and Django raises `OperationalError`. The other transaction continues.

How to reduce deadlocks:

- Lock rows in the **same order** everywhere (for example `order_by("pk")`, as in the order example).
- Keep transactions short.
- Lock only what you need, and use `nowait` or `skip_locked` when waiting makes no sense.
- Be ready to retry a transaction that was chosen as the deadlock victim.

---

## 10. Keeping Transactions Healthy

Open transactions hold locks and database connections. Long ones hurt everyone.

| Do | Do not |
|---|---|
| Keep the transaction to database work | Call external HTTP APIs inside `atomic()` |
| Compute and validate **before** opening it | Send emails or wait on user input inside it |
| Use `on_commit` for side effects | Hold a transaction open while rendering templates or uploading files |
| Wrap writes that must go together | Wrap whole views that do mostly reads |
| Retry on serialization failures and deadlocks | Assume a transaction always succeeds |

> [!note]
> Constraints and transactions work together. A constraint violation raises `IntegrityError` and aborts the transaction. A transaction decides what is rolled back. Rules that span several rows are protected by transaction plus locking or unique constraints, since a check constraint only sees one row.

---

## 11. Testing Transactions

| Test class | Behavior |
|---|---|
| `TestCase` | Wraps each test in a transaction and rolls back at the end. Fast. `on_commit` callbacks never fire on their own. |
| `TransactionTestCase` | Really commits and truncates tables afterwards. Slower. Needed for testing real commit behavior and concurrency. |

Testing rollback:

```python
from django.db import IntegrityError
from django.test import TestCase


class PlaceOrderTests(TestCase):
    def test_out_of_stock_rolls_back_everything(self):
        product = Product.objects.create(name="Book", price=10, stock=1)
        with self.assertRaises(OutOfStock):
            place_order(user=self.user, quantities={product.pk: 5})
        self.assertEqual(Order.objects.count(), 0)
        product.refresh_from_db()
        self.assertEqual(product.stock, 1)
```

Testing `on_commit`:

```python
def test_email_sent_after_commit(self):
    with self.captureOnCommitCallbacks(execute=True) as callbacks:
        place_order(user=self.user, quantities={self.product.pk: 1})
    self.assertEqual(len(callbacks), 1)
    self.assertEqual(len(mail.outbox), 1)
```

When a test intentionally triggers an `IntegrityError` inside a `TestCase`, wrap that call in its own `transaction.atomic()`. Otherwise the test's outer transaction is broken and later queries in the same test fail.

---

## 12. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Several related writes without `atomic()` | Partial data after a failure | Wrap them in `atomic()` |
| Catching `IntegrityError` inside the `atomic()` block | Transaction stays broken, `TransactionManagementError` | Catch outside, or use an inner `atomic()` |
| Swallowing exceptions in a view with `ATOMIC_REQUESTS` | Django commits partial work | Re-raise, or use `set_rollback(True)` |
| Returning an error response without raising | Transaction is committed | Raise an exception or roll back explicitly |
| Sending email or enqueueing a job inside `atomic()` | Side effect happens even on rollback, or the worker cannot find the row yet | `transaction.on_commit()` |
| Read-then-write without locking | Lost updates, overselling | `F()` conditional `update()` or `select_for_update()` |
| `select_for_update()` outside `atomic()` | `TransactionManagementError` | Use it inside a transaction |
| Building the `select_for_update()` queryset but evaluating it later | Rows not locked when you think they are | Evaluate inside the block |
| Locking rows in a different order in different code paths | Deadlocks | Lock in a consistent order such as `order_by("pk")` |
| External API calls inside a transaction | Long-held locks and connections | Do them before or after |
| Testing locking on SQLite | `select_for_update()` is ignored, tests pass falsely | Test on PostgreSQL |
| Using `atomic()` in async code | Not supported | Run synchronous transactional code through `sync_to_async` |
| Expecting `on_commit` callbacks in `TestCase` | They never run | `captureOnCommitCallbacks(execute=True)` |
| Using higher isolation levels without retry logic | Random serialization errors | Retry the whole transaction |

---

## 13. Practice Exercises

- In the shell, create an `Order` and an `OrderItem` that fails halfway, first without `atomic()` and then with it. Compare what remains in the database.
- Write the nested example that imports rows with one savepoint per row. Feed it duplicates and verify that only the duplicates are skipped.
- Reproduce `TransactionManagementError` by catching an `IntegrityError` inside `atomic()` and running another query, then fix it.
- Turn on `ATOMIC_REQUESTS` and write a view that creates a row and then raises an exception. Confirm that the row does not exist. Then catch the exception inside the view and confirm that it does.
- Write `place_order()` with `select_for_update()`. Add a test showing that an out-of-stock order leaves no `Order` row behind.
- Rewrite the stock decrement using the `F()` conditional `update()`. Compare how many queries each version uses.
- Register an `on_commit` callback inside a transaction that rolls back, and confirm that it never runs.
- Use two shell windows on PostgreSQL: lock a row with `select_for_update()` in one, then try `select_for_update(nowait=True)` and `skip_locked=True` in the other.
- Create a deliberate deadlock with two shells locking two rows in opposite order, and read the PostgreSQL error.
- Add a `version` field to `Product` and write an optimistic update that reports a conflict.

---

## 14. Resources

- Django docs, database transactions: https://docs.djangoproject.com/en/5.2/topics/db/transactions/
- Django docs, `select_for_update()`: https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-for-update
- Django docs, `ATOMIC_REQUESTS`: https://docs.djangoproject.com/en/5.2/ref/settings/#atomic-requests
- Django docs, PostgreSQL notes (isolation level): https://docs.djangoproject.com/en/5.2/ref/databases/#isolation-level
- Django docs, testing tools (`TransactionTestCase`, `captureOnCommitCallbacks`): https://docs.djangoproject.com/en/5.2/topics/testing/tools/
- PostgreSQL docs, transaction isolation: https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL docs, explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html

---

## Summary

> [!success] Key takeaways
> - A transaction makes several statements succeed or fail together. Django runs in autocommit mode by default, so each query commits on its own.
> - Use `transaction.atomic()` (decorator or context manager) around writes that belong together. Rollback only undoes database work.
> - Let exceptions leave the `atomic()` block. Catch `IntegrityError` outside it, or put the risky statement in its own inner `atomic()`.
> - Nested `atomic()` blocks create savepoints. Only the outermost block commits. `durable=True` guarantees a real commit.
> - `ATOMIC_REQUESTS` wraps each view. Only exceptions cause a rollback, and middleware runs outside the transaction. Many larger projects prefer explicit `atomic()` in service functions.
> - Run side effects with `transaction.on_commit()`. Callbacks are skipped on rollback, run immediately outside a transaction, and can use `robust=True`.
> - `atomic()` alone does not prevent race conditions. Use an `F()` conditional `update()` for single-row changes, `select_for_update()` for read-decide-write, or an optimistic version field.
> - `select_for_update()` needs a transaction, locks when the queryset is evaluated, and does nothing on SQLite. Lock rows in a consistent order to avoid deadlocks.
> - PostgreSQL defaults to read committed. Higher isolation levels require retry logic for serialization failures.
> - Keep transactions short: no external API calls, no emails, no waiting inside them.
> - In tests, `TestCase` rolls back and skips `on_commit`. Use `captureOnCommitCallbacks(execute=True)`, or `TransactionTestCase` for real commits.

---