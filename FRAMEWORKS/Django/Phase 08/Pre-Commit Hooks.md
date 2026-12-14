> [!abstract] Goal
> Automate fast formatting, linting, and lightweight checks before commits with pre-commit, while keeping CI as the authoritative verification environment.

---

## 1. What Pre-Commit Does

Pre-commit runs configured hooks against staged files before Git creates a commit. It improves local feedback and consistent formatting, but hooks can be skipped and developers may use different environments. CI must run the same checks independently.

| Hook type | Good fit |
|---|---|
| Formatter | Format staged Python files |
| Linter | Catch clear issues quickly |
| File hygiene | Trailing whitespace, YAML/JSON validity |
| Heavy checks | Usually CI, not every commit |

> [!note] Running example
> Configure hooks in the `bookshelf` repository. No schema changes.

---

## 2. Core Mechanics

Install `pre-commit`, then add a version-pinned configuration:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.11.0
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
```

Verify current hook IDs and releases before pinning; the versions above are examples and will age. Install and run:

```bash
pre-commit install
pre-commit run --all-files
```

> [!important]
> Hooks should be fast and deterministic. Keep slow type checking, database tests, and load tests in CI or an explicit local command.

---

## 3. CI and Hook Skips

CI should run formatting checks, lint, typing, and tests regardless of local hooks. `SKIP` and `--no-verify` are escape hatches for emergencies, not standard workflow; document any exception and fix it promptly.

---

## 4. Wrong and Right

```text
WRONG: rely on local hooks as the only quality gate; a commit can skip them.
```

```text
RIGHT: use hooks for fast feedback and repeat equivalent checks in CI.
```

> [!warning]
> A hook that rewrites too much on every commit frustrates developers and gets disabled. Keep scope focused and configuration stable.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Floating hook versions | Pin revisions |
| Slow full test suite as pre-commit hook | Run tests in CI or opt-in local command |
| Hook not installed after clone | Document `pre-commit install` and enforce in CI |
| Local/CI commands differ | Share config and exact commands |
| Auto-fix changes unnoticed | Review staged diff after hook runs |

---

## 6. Practice and Resources

- Add Ruff and file hygiene hooks; run on all files.
- Add the same Ruff command to CI and verify it catches a deliberately introduced issue.
- pre-commit: [Documentation](https://pre-commit.com/)
- Ruff: [pre-commit integration](https://docs.astral.sh/ruff/integrations/)

---

## Summary

> [!success] Key takeaways
> - Pre-commit gives quick feedback on staged files.
> - Pin hook versions and keep hooks fast.
> - CI remains authoritative because hooks can be skipped.
> - Review auto-fix diffs and keep local/CI commands aligned.
> - Next: Note 11 load-tests endpoints with Locust.
