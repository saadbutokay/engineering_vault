> [!abstract] Goal
> Use Locust to generate realistic concurrent user traffic, measure latency and failure rates, and identify capacity bottlenecks without confusing load testing with ordinary functional tests.

---

## 1. What Load Testing Measures

Load testing observes system behaviour under concurrent demand: request latency, throughput, error rate, resource saturation, and scaling limits. Locust describes user behaviour in Python and can run a web UI locally or in distributed workers. Test only systems you own or are authorized to exercise.

| Metric | Meaning |
|---|---|
| Throughput | Completed requests per unit time |
| Latency percentiles | Response-time distribution, especially p95/p99 |
| Failure rate | Errors/timeouts under load |
| Users / spawn rate | Concurrent simulated users and ramp-up |
| Saturation | CPU, memory, DB connections, queue or network limit |

> [!note] Running example
> Test a staging `bookshelf` app with dedicated non-production accounts and data. No schema changes.

---

## 2. Core Mechanics: Locust User

Install Locust in a dedicated test environment:

```python
# locustfile.py
from locust import HttpUser, between, task


class BlogReader(HttpUser):
    wait_time = between(1, 3)

    @task(3)
    def list_posts(self):
        self.client.get("/api/v1/posts/", name="GET /api/v1/posts/")

    @task(1)
    def health(self):
        self.client.get("/health/", name="GET /health/")
```

Run `locust -f locustfile.py --host https://staging.example.com`, then use the UI to set user count and spawn rate. Begin with a low ramp-up and observe service health.

> [!important]
> Never load-test production without written authorization, capacity coordination, and a rollback plan. A load test can cause outages and costs.

---

## 3. Realistic Workloads

Model a mix of read and write flows, authentication, think time, and realistic payloads. Avoid one hot endpoint unless doing a targeted stress test. Use named request groups, ensure test data is bounded, and include warm/cold cache scenarios when relevant.

---

## 4. Wrong and Right

```text
WRONG: spawn thousands of users instantly against an unannounced production host.
```

```text
RIGHT: test staging with permission, ramp gradually, monitor database/cache/workers, and stop at defined limits.
```

> [!warning]
> A successful load test on an empty database does not predict performance with production-scale data or cache churn.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| No defined success target | Set p95, throughput, and error budget goals |
| Sudden ramp-up | Increase gradually |
| Fake workload mix | Model representative user journeys |
| Ignore DB and cache metrics | Monitor all dependency saturation |
| Run on unauthorized host | Use staging and explicit approval |

---

## 6. Practice and Resources

- Load-test a list endpoint in staging at increasing user levels; record p95 and failures.
- Compare with query optimization or caching enabled and validate correctness.
- Locust: [Documentation](https://docs.locust.io/en/stable/)
- Django docs: [Performance and optimization](https://docs.djangoproject.com/en/5.2/topics/performance/)

---

## Summary

> [!success] Key takeaways
> - Load tests evaluate capacity under realistic concurrent traffic.
> - Model user journeys and ramp gradually in authorized environments.
> - Track percentiles, failure rate, and dependent resource saturation.
> - Empty datasets and one-endpoint tests can give misleading results.
> - Compare optimizations against explicit performance targets.
> - Next: Note 12 combines the phase into a repeatable quality gate.
