> [!abstract] Goal
> Isolate Django tests from email, payment, and other network services by mocking at the correct boundary, while verifying the application reacts correctly to success and failure.

---

## 1. What to Mock

Mock the boundary where your application communicates with a third-party system, not every internal function. This keeps tests fast and deterministic while still checking that your code sends the correct request and handles provider outcomes. Keep a smaller integration suite against sandbox services when necessary.

| Boundary | Typical test tool |
|---|---|
| Django email backend | `mail.outbox` with locmem backend |
| Payment SDK wrapper | `unittest.mock` or provider sandbox |
| HTTP API | Mock transport/client or local stub server |
| Clock/randomness | Inject dependency or patch precise symbol |

> [!note] Running example
> Test email and a payment wrapper in `blog`. No schema changes.

---

## 2. Core Mechanics: Mock a Payment Boundary

```python
# billing/gateway.py
from payment_sdk import Client


def charge_customer(customer_id, amount_cents, idempotency_key):
    return Client.charge(
        customer_id=customer_id,
        amount=amount_cents,
        idempotency_key=idempotency_key,
    )
```

```python
# billing/tests/test_gateway.py
from unittest.mock import patch
from billing.gateway import charge_customer


@patch("billing.gateway.Client.charge")
def test_charge_uses_idempotency_key(mock_charge):
    mock_charge.return_value = {"id": "ch_test", "status": "succeeded"}
    result = charge_customer("cus_test", 1200, "order-42")
    assert result["status"] == "succeeded"
    mock_charge.assert_called_once_with(
        customer_id="cus_test", amount=1200, idempotency_key="order-42"
    )
```

Patch where the dependency is looked up (`billing.gateway.Client.charge`), not necessarily where it was originally defined.

> [!important]
> Never use real payment credentials or charge real accounts in unit tests. Use provider sandbox environments for integration tests.

---

## 3. Email Testing

```python
# pytest settings: use django.core.mail.backends.locmem.EmailBackend
from django.core import mail


def test_receipt_email_is_sent(order):
    send_receipt(order)
    assert len(mail.outbox) == 1
    assert mail.outbox[0].to == [order.customer.email]
```

For Celery email tasks, call the task function directly for logic tests or use a separate worker integration test. Avoid relying on actual delivery in unit tests.

---

## 4. Wrong and Right

```python
# WRONG: mock every internal helper, so test passes even when business flow is broken
@patch("app.services.validate_order")
@patch("app.services.save_order")
def test_order(mock_save, mock_validate):
    process_order(order)
```

```python
# RIGHT: keep application logic real and mock only the provider boundary
@patch("billing.gateway.Client.charge")
def test_failed_charge_marks_order_failed(mock_charge):
    mock_charge.side_effect = ProviderDeclined()
    ...
```

> [!warning]
> Over-mocking produces tests that verify mocks were called while the real code is wrong. Exercise business logic and mock the outside world.

---

## 5. Failure Scenarios and Common Mistakes

Test timeout, provider rejection, malformed response, and retry behaviour. Ensure no secret appears in logged exceptions or API responses.

| Mistake | Fix |
|---|---|
| Patch wrong import path | Patch dependency as imported by system under test |
| Mock all internal functions | Mock only external boundary |
| Real provider call in unit test | Use deterministic mocks or sandbox integration suite |
| Test only successful provider result | Include timeout, refusal, malformed response |
| Mock return shape unlike real SDK | Match provider contract and add contract/integration test |

---

## 6. Practice and Resources

- Mock a payment success, decline, and timeout; assert order state.
- Test email with `mail.outbox` and test provider integration in sandbox separately.
- Python docs: [unittest.mock](https://docs.python.org/3/library/unittest.mock.html)
- Django docs: [Email testing](https://docs.djangoproject.com/en/5.2/topics/testing/tools/#email-services)
- pytest: [Monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html)

---

## Summary

> [!success] Key takeaways
> - Mock external boundaries, not the business logic under test.
> - Patch symbols where the application imports them.
> - Test both success and provider failures, including timeouts.
> - Use locmem email and payment sandbox credentials.
> - Keep a small integration suite to catch contract drift.
> - Next: Note 06 tests Celery task logic and worker integration.
