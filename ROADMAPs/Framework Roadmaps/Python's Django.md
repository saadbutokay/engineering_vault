**Django is a high-level, open-source Python web framework designed for rapid development, secure design, and clean architectural paradigms**. Maintained by the [Django Software Foundation](https://www.djangoproject.com/foundation/), it adheres to a **"batteries-included" philosophy**, meaning it provides nearly everything a developer needs to build an application out of the box without relying heavily on third-party plugins.

**Target version:** Django 5.2 LTS or newer, on Python 3.12+

---
## Before You Start
*"Study these properly before starting django."*

- **OOP**
- **Functions & Scope**
- **Virtual environments**
- **Git basics**
- **How the internet works**

---
## PHASE 00: WEB FOUNDATIONS
_"Understand what Django is actually abstracting."_

1. [[HTTP in Depth]]
2. [[Client-Server Model and Request-Response Lifecycle]]
3. [[HTML and CSS Essentials]]
4. [[Basic SQL]]
5. [[Intro to REST]]
6. [[Browser DevTools Network Tab]]

---
## PHASE 01: DJANGO CORE
_"Learn the MVT mental model."_

1. [[Project Setup]] - (`venv`, `startproject`, `startapp`)
2. [[Project vs App Structure]]
3. [[MVT Architecture]] - (Model-View-Template)
4. [[Settings.py Deep Dive]] - (`INSTALLED_APPS`, `MIDDLEWARE`, `DATABASES`)
5. [[URL Routing]] - (`path`, `re_path`, `include`, named URLs, `reverse`)
6. [[Function-Based Views]]
7. [[Request and Response Objects]]
8. [[Django Template Language]]
9. [[Static and Media Files]]
10. [[Environment Variables and Settings Split]]

**Mini project:** Personal blog or portfolio site (no database yet)

---
## PHASE 02: MODELS & THE ORM
_"The database is the heart of your app."_

1. [[Models and Field Types]]
2. [[Migrations]]
3. [[Relationships]]
4. [[QuerySets and CRUD]]
5. [[Field Lookups]]
6. [[Aggregation and Annotation]]
7. [[Query Optimization]]
8. [[Custom Managers and QuerySet Methods]]
9. [[Model Methods, Meta Options and Constraints]]
10. [[Signals]] - (and when _not_ to use them)
11. [[Transactions]] - (`atomic`)
12. [[Database Indexes and Query Optimization]]
13. [[PostgreSQL as Your Default Database]]

**Mini project:** Library or bookstore with relational data.

---
## PHASE 03: VIEWS, FORMS & THE ADMIN
_"Build full server-rendered applications."_

1. [[Class-Based Views]]
2. [[Mixins and View Composition]]
3. [[FBVs vs CBVs]]
4. [[Forms and ModelForms]]
5. [[Validation]]
6. [[Formsets and Inline Formsets]]
7. [[File Uploads]]
8. [[Pagination]]
9. [[Messages Framework]]
10. [[Django Admin]]
11. [[Custom Template Tags and Filters]]

**Mini project:** Task manager or CRUD-based app with an admin dashboard

---
## PHASE 04: AUTHENTICATION & SECURITY
_"Never trust the user."_

1. [[Django's Authentication System]]
2. [[Login, Logout, and Password Reset]]
3. [[Custom User Model]]
4. [[Permissions and Decorators]]
5. [[Sessions and Cookies in Django]]
6. [[Social Login with django-allauth]]
7. [[Django Security Built-ins]]
8. [[OWASP Top 10 Applied to Django]]
9. [[Check Deploy & Production Checklist]]
10. [[HTTPS, HSTS, and Secure Cookies]]
11. [[Rate Limiting and Brute-Force Protection]]

**Mini project:** Multi-user app with roles (e.g., author, editor, admin)

---
## PHASE 05: REST APIs WITH DRF
_"Make Django talk to the world."_

- REST principles and API design
- Django REST Framework (DRF) basics
- Serializers (`Serializer`, `ModelSerializer`, nested serializers)
- API views (`APIView`, generics, `ViewSet`, routers)
- Authentication (Session, Token, **JWT** with `simplejwt`)
- Permissions and throttling
- Filtering, searching, ordering (`django-filter`)
- Pagination styles
- Versioning
- API documentation (OpenAPI/Swagger with `drf-spectacular`)
- CORS (`django-cors-headers`)
- Error handling and custom exceptions
- _(Optional)_ Django Ninja as a modern, async-friendly alternative

**Mini project:** REST API for a social app, e-commerce backend, or a blog

---
## PHASE 06: ASYNC, BACKGROUND TASKS & REAL-TIME
_"Apply your async knowledge from Phase 03 of the Python roadmap."_

- Async views in Django
- ASGI vs. WSGI (Uvicorn, Daphne)
- Async ORM methods (`aget`, `acreate`, `async for`)
- Sync vs. async pitfalls (`sync_to_async`, `async_to_sync`)
- **Celery** with Redis or RabbitMQ
- Periodic tasks (Celery Beat)
- Task retries, error handling, idempotency
- Django Channels and WebSockets
- Sending emails asynchronously
- Server-Sent Events (basic)

**Mini project:** Chat app, or an app with background email and report generation

---
## PHASE 07: PERFORMANCE & CACHING
_"Make it fast before it's slow."_

- Profiling (`django-debug-toolbar`, `silk`)
- Redis fundamentals
- Django's cache framework (per-view, template fragment, low-level)
- Cache invalidation strategies
- Database connection pooling
- Query optimization techniques
- Bulk operations (`bulk_create`, `bulk_update`)
- Pagination at scale (cursor pagination)
- Static file optimization (WhiteNoise, CDN)

---
## PHASE 08: TESTING & CODE QUALITY
_"Test your code for what it can handle."_

- `pytest-django` setup
- Testing models, views, forms, and serializers
- Django's test client and DRF's `APIClient`
- Fixtures vs. **factories** (`factory_boy`, `model_bakery`)
- Mocking external services (email, payment APIs)
- Testing Celery tasks
- Integration testing
- Coverage (`pytest-cov`)
- Linting and formatting (`ruff`, `black`, `mypy`, `django-stubs`)
- Pre-commit hooks
- Load testing (`locust`)

---
## PHASE 09: DEPLOYMENT & DEVOPS
_"Ship it."_

- Production settings and secrets management
- **Docker** and Docker Compose (Django + Postgres + Redis + Celery)
- Gunicorn (WSGI) and Uvicorn (ASGI)
- Nginx as a reverse proxy
- Serving static and media files in production (S3 or similar)
- CI/CD with GitHub Actions
- Deploying to a VPS, Render, Railway, Fly.io, or AWS
- Logging and monitoring (Sentry, structured logging)
- Database backups and migrations in production
- Zero-downtime deployment basics

---
## PHASE 10: ADVANCED & PROFESSIONAL
_"Think like a senior Django developer."_

- Project architecture (fat models, service layers, selectors)
- Custom middleware
- Custom management commands
- Custom model fields and lookups
- Multi-tenancy
- Django internals (request lifecycle, ORM compilation, app registry)
- Full-text search (PostgreSQL search, Elasticsearch)
- File storage backends (`django-storages`)
- Internationalization (i18n/l10n)
- Reusable apps and packaging
- Frontend integration: HTMX + Alpine.js (server-driven), or a React/Vue frontend consuming your API
- Reading Django's source code and contributing

---
## Capstone Projects

|Level|Project|
|---|---|
|Beginner|Blog with auth and comments|
|Intermediate|E-commerce backend with cart, orders, and payments (Stripe)|
|Advanced|SaaS app with REST API, Celery, Redis, Docker, CI/CD, and tests at 85%+ coverage|

---