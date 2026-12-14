> [!abstract] Goal
> Measure which code your tests execute with coverage.py and pytest-cov, interpret missing lines intelligently, and avoid treating a coverage percentage as proof of correctness.

---

## 1. What Coverage Measures

Coverage records which lines or branches ran during tests. It helps identify untested code paths, but it cannot tell whether assertions are meaningful or whether the tests check correct outcomes. Branch coverage can reveal untested conditional paths and is more informative than line coverage alone for decision-heavy code.

| Metric | Meaning |
|---|---|
| Line coverage | Executed source lines |
| Branch coverage | Executed outcomes of conditions |
| Missing lines | Lines not executed during collected tests |
| Exclusion | Explicitly omit code such as debug-only paths, sparingly |

> [!note] Running example
> Measure `blog` app test coverage. No schema changes.

---

## 2. Core Mechanics

```bash
pip install pytest-cov
pytest --cov=blog --cov-report=term-missing --cov-branch
pytest --cov=blog --cov-report=html
```

```toml
# pyproject.toml
[tool.coverage.run]
branch = true
source = ["blog"]

[tool.coverage.report]
show_missing = true
fail_under = 80
```

Choose a threshold that encourages useful tests without rewarding meaningless line execution. Exclude migrations and generated code only where justified.

> [!important]
> A test suite can hit 100% coverage while asserting nothing useful. Pair coverage with mutation thinking: would a wrong implementation make a test fail?

---

## 3. Reading a Report

Prioritize uncovered security branches, validation error paths, permission checks, and retry/failure handling. A missing line in a rarely used adapter may be lower risk than a missing unauthorized-access branch.

---

## 4. Wrong and Right

```bash
# WRONG: assert a high coverage percentage is the only quality gate
pytest --cov=blog --cov-fail-under=95
```

```bash
# RIGHT: use a reasonable threshold plus focused tests of critical behaviour and failure paths
pytest --cov=blog --cov-branch --cov-report=term-missing
```

> [!warning]
> Raising the threshold without improving test intent can encourage tests that execute code but do not verify outcomes.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Coverage as quality score | Review assertions and risk-based paths |
| Measure only app code but miss critical modules | Configure sources deliberately |
| Ignore branch coverage | Track important conditional outcomes |
| Exclude large files to pass threshold | Keep exclusions small and reviewed |
| Run coverage only locally | Add report to CI |

---

## 6. Practice and Resources

- Generate a branch coverage report and cover an untested permission denial.
- Temporarily introduce a bug and confirm a meaningful test fails.
- pytest-cov: [Documentation](https://pytest-cov.readthedocs.io/en/latest/)
- Coverage.py: [Documentation](https://coverage.readthedocs.io/en/latest/)

---

## Summary

> [!success] Key takeaways
> - Coverage measures execution, not assertion quality.
> - Branch coverage helps reveal missed decisions.
> - Use reports to prioritize high-risk uncovered paths.
> - Set reasonable CI thresholds and review exclusions.
> - Ask whether a plausible bug would fail the test.
> - Next: Note 09 configures linting, formatting, and typing.
