> [!abstract] Goal
> Build a repeatable GitHub Actions pipeline that tests Django, builds an artifact or image, and deploys only validated commits using protected secrets and environment approvals.

---

## 1. CI and CD

Continuous integration runs checks on changes; continuous delivery/deployment prepares or releases validated artifacts. Separate build, test, and deploy responsibilities. Use immutable commit/image tags so a deployment can be traced and rolled back to a known artifact.

| Stage | Typical work |
|---|---|
| CI | Install dependencies, lint, test, coverage, build image |
| Release | Tag or publish immutable artifact |
| CD | Deploy artifact, run release commands, health-check |
| Approval | Gate production environment where required |

> [!note] Running example
> Build/test `bookshelf` with Python 3.12. Provider-specific deploy steps are intentionally not assumed.

---

## 2. Core Workflow Shape

```yaml
# .github/workflows/ci.yml (illustrative)
name: Django CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements-test.txt
      - run: ruff check .
      - run: python manage.py check
      - run: pytest
        env:
          DJANGO_SETTINGS_MODULE: config.settings.test
```

Pin actions according to repository policy and current security guidance. Add PostgreSQL/Redis services only when tests require them; use test-only credentials. Production deploy jobs should use GitHub Environments, least-privilege credentials, and approvals where appropriate.

> [!important]
> Do not expose production secrets to untrusted pull requests, fork workflows, build logs, or build-time image layers.

---

## 3. Artifact and Release Strategy

Build once and deploy the same image/artifact through environments. Tag images with commit SHA or release ID; avoid mutable `latest` as the only deployment reference. Run migrations as a controlled release step and verify health after deploy.

---

## 4. Wrong and Right

```yaml
# WRONG: expose production deploy credentials to every pull request job
env:
  DEPLOY_TOKEN: ${{ secrets.PRODUCTION_DEPLOY_TOKEN }}
```

```yaml
# RIGHT: scope production secrets to a protected deployment environment and trusted branch
# Use environment protection rules and least-privilege credentials.
```

> [!warning]
> A workflow running untrusted code with production secrets can exfiltrate them. Separate PR checks from protected deployment jobs.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Deploy mutable latest image | Deploy immutable SHA/tag |
| Run migrations in every web worker | One controlled release migration step |
| Secrets available to fork PR | Restrict secret scope and permissions |
| No rollback artifact | Keep prior known-good image and release record |
| CI and local dependency drift | Lock/pin dependencies and use same commands |

---

## 6. Practice and Resources

- Add lint, checks, tests, and image build to PR workflow.
- Create protected production environment and deploy an immutable artifact to staging.
- GitHub Actions: [Documentation](https://docs.github.com/en/actions)
- GitHub: [Deployment environments](https://docs.github.com/en/actions/deployment/targeting-different-environments)
- Docker: [Build and publish image](https://docs.docker.com/build/ci/github-actions/)

---

## Summary

> [!success] Key takeaways
> - CI validates changes; CD releases a known artifact.
> - Build once and deploy immutable artifacts.
> - Protect production credentials with environments, approvals, and least privilege.
> - Run migrations as a controlled release operation, not in every web worker.
> - Keep rollback and post-deploy health verification in the pipeline.
> - Next: Note 07 compares hosting platform choices.
