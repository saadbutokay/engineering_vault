**Django is a high-level, open-source Python web framework designed for rapid development, secure design, and clean architectural paradigms**. Maintained by the [Django Software Foundation](https://www.djangoproject.com/foundation/), it adheres to a **"batteries-included" philosophy**, meaning it provides nearly everything a developer needs to build an application out of the box without relying heavily on third-party plugins.

**Target version:** Django 5.2 LTS or newer, with Django 6.0 features flagged. Each note that uses a version-specific feature names the minimum Django version and the alternative on 5.2 LTS.

**Python version:** 3.12 or newer, which both Django 5.2 and Django 6.0 support.

---
## PREREQUISITES

1. [[Django's Prerequisites]]

---
## PHASE 01: DJANGO CORE - THE BATTERIES-INCLUDED FRAMEWORK
_"Build secure, scalable, full-featured web applications."_

1. [[Databases, HTML Basics & JSON]]
2. [[Django Fundamentals & Architecture]]
3. [[Templates & Static Files]]
4. [[Models, ORM & Migrations]]
5. [[The Django Admin Interface]]
6. [[Forms, Validation & Security]]
7. [[Authentication, Authorization & Custom User Models]]
8. [[Class-Based Views, Middleware & Signals]]

---
## PHASE 02: DJANGO REST FRAMEWORK (DRF) - INDUSTRIAL API DEVELOPMENT
_"Decouple the backend and build modern, production-grade JSON REST APIs."_

### 3.1 REST API Fundamentals & Serialization

- **Why DRF?** Moving from returning HTML Templates to returning pure JSON for React, Vue, Mobile apps, and third-party integrations
- **Serializers (`serializers.Serializer`):** Converting complex Python objects/Models ↔↔ JSON and validating incoming JSON payloads
- **ModelSerializers (`serializers.ModelSerializer`):** Rapidly building serializers from Models, `read_only_fields`, `extra_kwargs`, and custom `SerializerMethodField`
- **Nested Serializers:** Representing ForeignKey and ManyToMany relationships in JSON (handling nested reads and custom `.create()` / `.update()` for nested writes)

### 3.2 DRF Views, ViewSets & Routers

- **Level 1 — Function-Based API Views:** `@api_view` decorator, DRF's `Request` (`request.data`, `request.query_params`) and `Response` objects, and explicit HTTP `status` codes
- **Level 2 — Class-Based API Views:** `APIView`, Generic Views (`ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`), and DRF Mixins
- **Level 3 — ViewSets & Routers:** `ViewSet`, `ModelViewSet`, `ReadOnlyModelViewSet`, adding custom endpoints with the `@action` decorator, and automatic URL generation with `DefaultRouter`

### 3.3 API Authentication & Permissions

- **Stateful vs Stateless Auth:** Session Authentication vs Token Authentication
- **JWT (JSON Web Tokens):** Implementing `djangorestframework-simplejwt` (Access Tokens, Refresh Tokens, Token Rotation, and Blacklisting)
- **DRF Permissions:** Built-in classes (`AllowAny`, `IsAuthenticated`, `IsAdminUser`, `IsAuthenticatedOrReadOnly`)
- **Custom Object-Level Permissions:** Writing `BasePermission` classes (`has_permission` and `has_object_permission`, e.g., `IsOwnerOrReadOnly`)

### 3.4 Advanced API Features (Production Standards)

- **Filtering, Searching & Ordering:** Using `django-filter` (`DjangoFilterBackend`), `SearchFilter`, and `OrderingFilter`
- **Pagination:** `PageNumberPagination`, `LimitOffsetPagination`, and `CursorPagination` (for massive datasets)
- **Throttling & Rate Limiting:** Protecting endpoints from abuse and DDoS (`AnonRateThrottle`, `UserRateThrottle`, `ScopedRateThrottle`, and custom throttle rates)
- **API Versioning & OpenAPI Documentation:** Versioning strategies and auto-generating interactive Swagger UI / Redoc documentation using `drf-spectacular`

---
## PHASE 03: PRODUCTION & INDUSTRIAL DJANGO
_"Take your Django application from `localhost` to handling real-world scale."_

### 4.1 Database Optimization & PostgreSQL

- **PostgreSQL Setup:** Moving from development SQLite to production PostgreSQL using `psycopg` (v3)
- **The N+1 Query Problem:** Detecting query bottlenecks with `django-debug-toolbar` and eliminating them with **`select_related()`** (JOINs for ForeignKeys/OneToOne) and **`prefetch_related()`** (separate queries for ManyToMany/Reverse lookups)
- **Database Transactions & Concurrency:** Ensuring atomic operations with `@transaction.atomic` and preventing race conditions with `select_for_update()`
- **Query & Index Optimization:** Adding database indexes (`models.Index`), partial indexes, and reducing memory overhead with `.values()`, `.values_list()`, `.only()`, `.defer()`, and `.iterator()`

### 4.2 Caching & Asynchronous Background Tasks

- **Caching with Redis:** Configuring `django-redis`, low-level cache API (`cache.get`, `cache.set`), view-level caching (`@cache_page`), and cache invalidation strategies
- **Background Jobs with Celery & Redis:** Setting up Celery workers to offload slow operations (sending emails, generating reports, webhook delivery, image processing) outside the HTTP request/response cycle
- **Scheduled Tasks:** Running periodic cron-like jobs with `celery-beat`

### 4.3 Testing & Code Quality

- **Testing Framework:** Writing automated tests using Django's `TestCase` and **`pytest-django`**
- **Comprehensive Test Coverage:** Testing Models, Forms, Custom Permissions, Celery tasks, and DRF API Endpoints (`APIClient`)
- **Test Data Generation:** Replacing brittle fixtures with dynamic factories using `factory_boy` and `Faker`
- **Mocking:** Using `unittest.mock` (`patch`, `MagicMock`) to mock third-party APIs and external services during tests

### 4.4 Security, Architecture & Deployment

- **Environment Variables & Secrets:** Managing configuration securely using `django-environ` (12-Factor App methodology)
- **Split Settings Architecture:** Organizing `settings/base.py`, `settings/local.py`, `settings/staging.py`, and `settings/production.py`
- **Service Layer Pattern:** Keeping views and serializers thin by extracting complex business logic into a dedicated `services.py` / `selectors.py` layer
- **Production Security Checklist:** `DEBUG = False`, `ALLOWED_HOSTS`, CORS (`django-cors-headers`), HTTPS/SSL enforcement (`SECURE_SSL_REDIRECT`, `HSTS`), secure cookies, XSS, and SQL injection prevention
- **Production Serving & Docker:** Running Django with `Gunicorn` / `Uvicorn`, serving static files via `WhiteNoise` and media files via AWS S3 (`django-storages`), and containerizing the entire stack (Django + PostgreSQL + Redis + Celery + Nginx) with **Docker & Docker Compose**

---
## MILESTONE PROJECTS

1. **Project 1 (After Phase 2.5): Task & Issue Tracker (Server-Side Rendered)**
    - _Focus:_ Models, Relationships, Migrations, Django Forms/ModelForms, CRUD operations, and Django Templates.
2. **Project 2 (After Phase 2.7): Multi-User Publishing / Blog Platform**
    - _Focus:_ Custom User Model, Session Authentication, Class-Based Views, Mixins, Permissions, Comments, and customized Django Admin.
3. **Project 3 (After Phase 3.4): E-Commerce / Marketplace REST API (DRF)**
    - _Focus:_ Pure JSON API, ModelSerializers, ViewSets, JWT Authentication, Custom Object Permissions, Filtering, Pagination, Rate Limiting, and Swagger Docs.
4. **Project 4 (After Phase 4.4): Industrial Production Upgrade**
    - _Focus:_ Migrate Project 3 to PostgreSQL, optimize queries with `select_related`/`prefetch_related`, add Redis caching, offload order confirmation emails to Celery + Redis, write a full `pytest-django` test suite, and containerize with Docker Compose.