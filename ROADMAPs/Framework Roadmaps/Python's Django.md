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

1. [[REST Principles and API Design]]
2. [[DRF Basics]]
3. [[DRF Serializers]]
4. [[APIViews, Generics, ViewSets, and Routers]]
5. [[DRF Authentication]]
6. [[DRF Permissions and Throttling]]
7. [[Filtering, Search, and Ordering]]
8. [[API Pagination Styles]]
9. [[API Versioning and OpenAPI Documentation]]
10. [[Cross-Origin Resource Sharing]]
11. [[DRF Error Handling and Custom Exceptions]]
12. [[Django Ninja]] - (Optional)

**Mini project:** REST API for a social app, e-commerce backend, or a blog

---
## PHASE 06: ASYNC, BACKGROUND TASKS & REAL-TIME
_"Apply your async knowledge from Phase 03 of the Python roadmap."_

1. [[Async Views, ASGI, and WSGI]]
2. [[Django Async ORM Methods]]
3. [[Sync and Async Boundaries]]
4. [[Celery with Django]]
5. [[Periodic Tasks with Celery Beat]]
6. [[Celery Retries, Errors, and Idempotency]]
7. [[Django Channels and WebSockets]]
8. [[Asynchronous Email with Celery]]
9. [[Server-Sent Events]] - (Basic)

**Mini project:** Chat app, or an app with background email and report generation

---
## PHASE 07: PERFORMANCE & CACHING
_"Make it fast before it's slow."_

1. [[Profiling Django]] - (with Debug Toolbar and Silk)
2. [[Redis Fundamentals for Django]]
3. [[Django's Cache Framework]]
4. [[Cache Invalidation Strategies]]
5. [[Database Connection Pooling]]
6. [[Django Query Optimization Techniques]]
7. [[Bulk Operations]] - (`bulk_create` and `bulk_update`)
8. [[Pagination at Scale and Cursor Pagination]]
9. [[Static File Optimization]] - (WhiteNoise and CDN)

---
## PHASE 08: TESTING & CODE QUALITY
_"Test your code for what it can handle."_

1. [[Pytest Django Setup]]
2. [[Testing Models, Views, and Forms]]
3. [[Testing Serializers and APIs with APIClient]]
4. [[Fixtures vs Factories]]
5. [[Mocking External Services]]
6. [[Testing Celery Tasks]]
7. [[Integration Testing]]
8. [[Coverage with pytest-cov]]
9. [[Ruff, Black, mypy, and django-stubs]]
10. [[Pre-Commit Hooks]]
11. [[Load Testing with Locust]]

---
## PHASE 09: DEPLOYMENT & DEVOPS
_"Ship it."_

1. [[Production Settings and Secrets Management]]
2. [[Docker and Docker Compose for Django]]
3. [[Gunicorn and Uvicorn]]
4. [[Nginx as a Reverse Proxy]]
5. [[Serving Static and Media Files in Production]]
6. [[GitHub Actions - CICD]]
7. [[Choosing a Django Hosting Platform]]
8. [[Logging, Monitoring, and Sentry]]
9. [[Database Backups and Production Migrations]]
10. [[Zero-Downtime Deployment Basics]]

---
## PHASE 10: ADVANCED & PROFESSIONAL
_"Think like a senior Django developer."_

1. [[Project Architecture]]
2. [[Custom Middleware]]
3. [[Custom Management Commands]]
4. [[Custom Model Fields and Lookups]]
5. [[Multi-Tenancy in Django]]
6. [[Django Internals]]
7. [[Full Text Search]]
8. [[File Storage Backends and django-storages]]
9. [[Internationalization and Localization]]
10. [[Reusable Django Apps and Packaging]]
11. [[Frontend Integration]]
12. [[Reading Django's Source and Contributing]]

---
## Capstone Projects

|Level|Project|
|---|---|
|Beginner|Blog with auth and comments|
|Intermediate|E-commerce backend with cart, orders, and payments (Stripe)|
|Advanced|SaaS app with REST API, Celery, Redis, Docker, CI/CD, and tests at 85%+ coverage|

---