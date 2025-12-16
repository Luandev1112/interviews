# Python, Django, Flask Backend Interview Questions and Answers

## Core Python
### 1. Explain the difference between `list`, `tuple`, and `set`.
**Answer**: `list` is mutable and ordered; `tuple` is immutable and ordered; `set` is mutable, unordered, and stores unique elements.

### 2. What are Python data model (dunder) methods and why are they useful?
**Answer**: Special methods like `__init__`, `__repr__`, `__len__`, `__iter__` let classes integrate with Python’s language features (construction, printing, length, iteration) enabling idiomatic, composable APIs.

### 3. How do `*args` and `**kwargs` work?
**Answer**: `*args` collects positional arguments into a tuple; `**kwargs` collects keyword arguments into a dict. They enable flexible function signatures and argument forwarding.

### 4. Describe variable scoping (LEGB).
**Answer**: Python resolves names in Local, Enclosing, Global, Built-in scopes, in that order.

### 5. What’s the difference between shallow and deep copy?
**Answer**: Shallow copy copies the top-level container, referencing nested objects; deep copy recursively copies all nested objects. Use `copy.copy` vs `copy.deepcopy`.

### 6. When should you use `dataclass`?
**Answer**: For concise value objects with automatic init/eq/repr and optional immutability via `frozen=True`.

### 7. Explain `__repr__` vs `__str__`.
**Answer**: `__repr__` is an unambiguous developer-facing representation; `__str__` is user-facing. If `__str__` isn’t defined, `__repr__` is used.

### 8. What’s the difference between `is` and `==`?
**Answer**: `is` checks identity (same object in memory); `==` checks value equality via `__eq__`.

### 9. How do generators differ from iterators?
**Answer**: Generators are a convenient way to create iterators using `yield`, supporting lazy evaluation and backpressure-friendly pipelines. All generators are iterators, but not all iterators are generators. Generators are created with functions containing `yield` and maintain state between calls.

### 10. What is list comprehension vs generator expression?
**Answer**: List comprehension builds a list immediately; generator expression yields items lazily, conserving memory.

### 11. What is `typing` and why use it?
**Answer**: `typing` adds static type hints improving readability, tooling (linters, IDEs), and catching errors early. Common types: `Optional`, `Union`, `TypedDict`, `Protocol`.

### 12. How do context managers work?
**Answer**: Via `__enter__` and `__exit__` methods or `contextlib`; they guarantee setup/teardown (closing files, acquiring/releasing locks) even on exceptions.

### 13. Explain the GIL and its impact.
**Answer**: The Global Interpreter Lock allows one thread to execute Python bytecode at a time; I/O-bound threads benefit, CPU-bound workloads prefer multiprocessing or native extensions.

### 14. How do you handle precision and currency?
**Answer**: Use `decimal.Decimal` with appropriate context settings; avoid floating-point for currency.

### 15. How to avoid mutable default arguments?
**Answer**: Use `None` as default and set the actual mutable object inside the function.

### 16. What is `__slots__`?
**Answer**: Declares fixed attributes for instances to reduce memory footprint and prevent dynamic attribute creation.

### 17. How do you profile Python code?
**Answer**: Use `cProfile`, `line_profiler`, `timeit`, or sampling profilers; measure before optimizing.

### 18. How to structure a Python project?
**Answer**: Use a package layout (`src/`), `pyproject.toml`, virtualenvs, clear modules, tests under `tests/`, and code style enforcement (Black, Ruff, isort).

## Concurrency and Async
### 19. When to use threads vs processes vs asyncio?
**Answer**: Threads for I/O bound with blocking libraries; processes for CPU-bound; asyncio for high-concurrency I/O with async-capable libraries.

### 20. How does `asyncio` event loop work?
**Answer**: It schedules coroutines and callbacks, handling non-blocking I/O; `await` yields control back to the loop until awaited tasks complete.

### 21. What are common pitfalls with `asyncio` in web apps?
**Answer**: Blocking calls in async endpoints, mixing thread-blocking DB drivers, forgetting `await`, and not limiting concurrency (semaphores).

### 22. Explain `concurrent.futures`.
**Answer**: Provides thread/process pools with futures to execute work asynchronously and collect results without manual thread/process management.

## HTTP, APIs, and Web Basics
### 23. What is idempotency and why is it important?
**Answer**: Idempotent operations yield the same result on repeated requests (e.g., `GET`, `PUT`). Prevents duplicate side effects from retries.

### 24. What distinguishes REST from RPC and GraphQL?
**Answer**: REST emphasizes resources and statelessness; RPC focuses on actions and procedures; GraphQL lets clients specify fields and avoids over/under-fetch.

### 25. How to design pagination?
**Answer**: Prefer cursor-based for stability and performance; include `next`, `prev` cursors; enforce consistent sorting.

### 26. How to version APIs?
**Answer**: Common approaches: path-based (`/v1/...`), header-based (`Accept: application/vnd.api+json;version=1`), query parameter (`?version=1`), or content negotiation. Document changes, maintain backward compatibility, and deprecate gracefully with clear timelines.

### 27. What are safe, idempotent, and cacheable HTTP methods?
**Answer**: Safe methods (no side effects): `GET`, `HEAD`, `OPTIONS`. Idempotent methods (same result on repeat): `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`. `POST` and `PATCH` are not idempotent. Cacheable methods: `GET`, `HEAD`, `POST` (with proper headers).

### 28. How to handle partial failures?
**Answer**: Return detailed error payloads with appropriate HTTP status codes, use retries with exponential backoff for transient errors, implement circuit breakers, and consider compensating transactions for distributed operations.

### 29. What is rate limiting?
**Answer**: Restricts request frequency per identity (user, IP, API key) using algorithms like token bucket, leaky bucket, or sliding window. Communicate limits via headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) and return `429 Too Many Requests` when exceeded.

## Django Fundamentals
### 30. Describe Django request lifecycle.
**Answer**: WSGI/ASGI server receives request → middleware chain → URL resolver → view → template/response → middleware on response → server returns to client.

### 31. Why use Django?
**Answer**: Batteries-included framework for rapid development: ORM, auth, admin, forms, migrations, robust ecosystem.

### 32. How to structure Django apps?
**Answer**: Multiple apps per project, each with clear models/views/urls; shared utilities; settings per environment via modules or env vars.

### 33. Explain Django’s settings management best practices.
**Answer**: Use environment variables; split settings; avoid committing secrets; use `django-environ` or `pydantic-settings` style; default secure values.

### 34. What are Django models and QuerySets?
**Answer**: Models map tables; QuerySets are lazy, composable database queries supporting filters, annotations, prefetch/select_related.

### 35. How do `select_related` and `prefetch_related` differ?
**Answer**: `select_related` uses joins for FK/OneToOne; `prefetch_related` does separate queries for Many-to-Many/Reverse FK.

### 36. How to create and run migrations?
**Answer**: `makemigrations` generates migration files; `migrate` applies them; maintain reversible operations and watch for data migrations.

### 37. What is the admin site for?
**Answer**: Admin provides CRUD for models with auth/permissions, inline relations, and custom actions.

### 38. How to validate data in Django?
**Answer**: Use model/field validators, `clean()` methods, forms/serializers; enforce at DB for critical invariants.

### 39. How to organize URLs?
**Answer**: Each app exposes `urls.py`, include in project’s root `urls.py`, namespace routes to avoid collisions.

### 40. How to paginate in Django?
**Answer**: Use `django.core.paginator` or DRF pagination classes; prefer cursor pagination for large datasets.

## Django REST Framework (DRF)
### 41. Why use DRF?
**Answer**: Provides serializers, viewsets, routers, pagination, filtering, permissions, throttling; accelerates API development.

### 42. Serializer vs ModelSerializer?
**Answer**: Serializer is generic; ModelSerializer infers fields from models; customize `create`, `update`, and validations.

### 43. Common DRF permissions?
**Answer**: `IsAuthenticated`, `IsAdminUser`, `IsAuthenticatedOrReadOnly`, custom permissions based on request/user/object.

### 44. How to implement throttling?
**Answer**: Use DRF throttle classes (Anon/User/Scoped), define rates, return `429` when exceeded.

### 45. How to handle nested relationships?
**Answer**: Use nested serializers, `depth`, or explicit related fields; manage N+1 via `select_related`/`prefetch_related` in viewsets.

## Authentication and Authorization
### 46. Session vs Token (JWT) auth?
**Answer**: Session stores server-side state bound to cookie; JWT is stateless, signed token; sessions integrate CSRF protection better; JWT suits APIs if implemented securely.

### 47. How to implement CSRF protection?
**Answer**: Use framework-provided middleware, ensure cookies are `HttpOnly`, `SameSite`, and rotate tokens; exempt legitimate non-browser clients.

### 48. How to implement RBAC?
**Answer**: Define roles and permissions; enforce via decorators/mixins/permissions; store grants at DB; audit changes.

### 49. OAuth2/OIDC basics?
**Answer**: Authorization Code flow for web; PKCE for SPA/native; ID Token for identity, Access Token for resource access; validate tokens and use short expiries.

## Middleware, Signals, and Tasks
### 50. What’s middleware used for?
**Answer**: Cross-cutting concerns (security headers, request logging, caching, locale). Order matters.

### 51. What are signals?
**Answer**: Event hooks (`post_save`, `pre_delete`) for decoupled reactions; avoid heavy logic, prefer explicit service calls.

### 52. Background jobs in Django/Flask?
**Answer**: Use Celery/RQ for distributed task queues; schedule periodic tasks with beat/cron; ensure idempotency and observability.

## Flask Fundamentals
### 53. Why use Flask?
**Answer**: Lightweight microframework offering flexibility; choose your own ORM, auth, and extensions; great for small services.

### 54. Blueprint pattern?
**Answer**: Modularizes routes into reusable units; register on app with URL prefixes.

### 55. How to manage configuration?
**Answer**: Use environment variables, instance folders, `config.from_object`, `from_mapping`; separate dev/prod settings.

### 56. Common Flask extensions?
**Answer**: `Flask-Login`, `Flask-Migrate`, `Flask-WTF`, `Flask-RESTful`, `Flask-JWT-Extended`, SQLAlchemy.

### 57. Request lifecycle in Flask?
**Answer**: WSGI server → app → before_request → route function → after_request/teardown → response.

## Databases and ORM
### 58. SQLAlchemy vs Django ORM?
**Answer**: SQLAlchemy offers lower-level control and expressive queries; Django ORM is integrated and convention-driven; choose based on framework needs.

### 59. How to avoid N+1 queries?
**Answer**: Eager loading (`joinedload`, `selectinload` in SQLAlchemy; `select_related`/`prefetch_related` in Django), careful access patterns.

### 60. Transactions and isolation levels?
**Answer**: Use ACID transactions; choose isolation (Read Committed, Repeatable Read) per workload; handle retries on serialization errors.

### 61. Migrations best practices?
**Answer**: Apply frequently, avoid destructive changes without backups, write data migrations carefully, keep schema and app in sync.

## Caching and Performance
### 62. When to cache?
**Answer**: Cache expensive reads, computed responses, or query results; define invalidation strategy; use Redis/Memcached.

### 63. How to measure performance?
**Answer**: Use APM (New Relic, Datadog), built-in metrics, and profiling; track latency percentiles and throughput.

### 64. What is CDN and when to use it?
**Answer**: Content Delivery Network caches static/media geographically; improves latency and offloads servers.

### 65. How to compress responses?
**Answer**: Enable `gzip`/`brotli` at proxy or framework; set `Content-Encoding` and negotiate via `Accept-Encoding`.

## Security
### 66. Common OWASP vulnerabilities in web apps?
**Answer**: Injection, XSS, CSRF, broken auth, sensitive data exposure, SSRF, insecure deserialization; mitigate via validation, escaping, least privilege, secure defaults.

### 67. How to store secrets?
**Answer**: Use environment variables, secret managers (Vault, AWS Secrets Manager), never commit secrets; rotate regularly.

### 68. HTTPS and HSTS?
**Answer**: Always use TLS, set HSTS header to enforce HTTPS; use secure cookies and modern cipher suites.

### 69. Password storage?
**Answer**: Hash with `bcrypt`, `argon2`, or `pbkdf2` with salts and strong parameters; never store plaintext.

## Testing and Quality
### 70. How to structure tests?
**Answer**: Unit tests for pure logic, integration for DB/services, functional for endpoints; use fixtures/factories; aim for meaningful coverage.

### 71. How to test Django/Flask apps?
**Answer**: Use `pytest` with `pytest-django` or Flask’s test client; leverage factories, DB transactions, and request context utilities.

### 72. What’s the role of mocks?
**Answer**: Replace external systems (HTTP, DB) to isolate logic; avoid over-mocking; test contracts in integration.

### 73. How to implement CI?
**Answer**: Run tests, linters, type checks on every PR; cache dependencies; use matrix builds and artifacts.

## Deployment and Operations
### 74. WSGI vs ASGI?
**Answer**: WSGI for synchronous Python web apps (Gunicorn/uWSGI); ASGI supports async and websockets (Uvicorn/Daphne).

### 75. Common production stack?
**Answer**: Reverse proxy (Nginx), app server (Gunicorn/Uvicorn), app code, cache (Redis), DB (PostgreSQL), observability stack, containerization with Docker/Kubernetes.

### 76. Blue-green vs rolling deployments?
**Answer**: Blue-green swaps traffic between two environments; rolling replaces instances gradually; choose based on risk and scale.

### 77. How to handle static files in Django?
**Answer**: Use `collectstatic` to gather assets; serve via CDN or Nginx; avoid serving static via app server in production.

### 78. Health checks and readiness?
**Answer**: Provide endpoints that verify DB/cache connectivity and internal status; integrate with orchestrators.

## Observability
### 79. Logging best practices?
**Answer**: Structured logs (JSON), correlation IDs, consistent levels, no PII; centralize with ELK/Datadog.

### 80. Metrics and tracing?
**Answer**: Publish application metrics (latency, errors), and distributed tracing (OpenTelemetry) for service graphs.

### 81. Error handling strategy?
**Answer**: Catch and classify errors, return appropriate status codes, surface alerts, and implement retry/backoff for transient failures.

## Architecture and Patterns
### 82. Monolith vs microservices?
**Answer**: Monolith: simpler deployment and transactions; microservices: independent scaling and boundaries; choose per team size and domain complexity.

### 83. Hexagonal/Clean Architecture?
**Answer**: Separate domain from infrastructure via ports/adapters; increases testability and maintainability.

### 84. CQRS and Event Sourcing?
**Answer**: Split read/write models and persist events as primary source; enables auditability and complex projections at operational cost.

### 85. Message queue usage?
**Answer**: Use for async communication, buffering, and retries; pick RabbitMQ/Kafka; design dead-letter handling and idempotency.

## Practical Scenarios
### 86. How to diagnose slow queries?
**Answer**: Enable query logging, inspect execution plans, add indexes, tune ORM access patterns, and cache results.

### 87. How to implement file uploads safely?
**Answer**: Validate type/size, store in object storage (S3), scan for malware, generate signed URLs, and avoid path traversal.

### 88. How to implement feature flags?
**Answer**: Use a flag service or DB table; evaluate at request time; ensure fallbacks and guardrails.

### 89. How to handle time zones?
**Answer**: Store UTC in database, convert at application boundaries (API input/output), use `zoneinfo` (Python 3.9+) or `pytz` for timezone handling; avoid naive datetimes. Always work with timezone-aware datetime objects internally.

### 90. How to handle email sending?
**Answer**: Use email service providers (AWS SES, SendGrid, Mailgun), send asynchronously via task queues (Celery, RQ), use templates for consistency, localize content, track bounces and delivery status, implement retry logic, and handle rate limits.

### 91. How to paginate and filter large datasets efficiently?
**Answer**: Index filter columns, use cursor pagination and keyset queries; avoid offset for deep pages.

### 92. How to build rate-limited endpoints?
**Answer**: Use Redis-based counters or tokens; return `429` with reset info; differentiate per user/IP.

### 93. How to protect admin endpoints?
**Answer**: Enforce strong auth, IP allowlisting, 2FA, audit logging, and rate limits; hide behind VPN if needed.

### 94. How to manage media files in Django?
**Answer**: `FileField/ImageField` with storage backends; serve via CDN; clean up orphans.

### 95. How to migrate large tables with minimal downtime?
**Answer**: Use online DDL, backfills, shadow writes, batching, and dual-write strategies; monitor impact.

---

## System Design

### 96. Design a URL shortener (like bit.ly).
**Answer**: Requirements: short URLs, redirect, analytics. Components: API servers, hash service (base62 encoding), database (URL mappings), cache (Redis for hot URLs), CDN for redirects. Scale: 100M URLs/day = ~1,157 writes/sec, 1B reads/day = ~11,574 reads/sec. Use consistent hashing for sharding, cache frequently accessed URLs.

### 97. Design a distributed cache system.
**Answer**: Requirements: low latency, high availability, consistency. Use consistent hashing for sharding, replication for availability, LRU eviction, cache-aside pattern. Handle cache stampede with locks or probabilistic early expiration. Monitor hit rates and latency.

### 98. Design a notification system.
**Answer**: Components: notification service, message queue (RabbitMQ/Kafka), delivery channels (email, SMS, push), templates, user preferences, rate limiting. Use queues for async delivery, batch processing, retry with exponential backoff, dead-letter queues for failures.

### 99. Design a rate limiting system.
**Answer**: Algorithms: token bucket, sliding window, fixed window. Store counters in Redis with TTL. Distributed rate limiting using Redis with atomic operations. Return `429` with `Retry-After` header. Different limits per user/IP/endpoint.

### 100. Design a search system for products.
**Answer**: Use Elasticsearch/Solr for full-text search, inverted indexes, faceted search. Components: indexing pipeline, search API, ranking algorithm (TF-IDF, BM25), filters, autocomplete. Handle synonyms, typo tolerance, relevance tuning.

### 101. Design a real-time analytics dashboard.
**Answer**: Components: event ingestion (Kafka), stream processing (Kafka Streams/Flink), time-series DB (InfluxDB/TimescaleDB), aggregation service, API, WebSocket for real-time updates. Use windowing for aggregations, materialized views for common queries.

### 102. Design a file storage system.
**Answer**: Requirements: upload, download, metadata. Use object storage (S3), CDN for distribution, database for metadata, chunked uploads for large files, virus scanning, access control. Handle concurrent uploads, resumable uploads, versioning.

### 103. Design a chat/messaging system.
**Answer**: Components: message service, WebSocket servers, message queue, presence service, notification service. Store messages in DB, use queues for delivery, WebSockets for real-time, Redis for presence. Handle offline messages, read receipts, typing indicators.

### 104. Design a recommendation system.
**Answer**: Approaches: collaborative filtering, content-based, hybrid. Components: feature store, model service, ranking service, A/B testing framework. Use matrix factorization, nearest neighbors, deep learning. Handle cold start, scalability, real-time updates.

### 105. Design a distributed task queue.
**Answer**: Components: task producers, message broker (RabbitMQ/Redis), workers, result backend, monitoring. Features: priority queues, scheduled tasks, retries, rate limiting, task routing. Use idempotency keys, dead-letter queues, circuit breakers.

## Database Design

### 106. How to design a database schema for a social media platform?
**Answer**: Tables: users, posts, comments, likes, follows, messages. Use indexes on foreign keys, composite indexes for common queries (user_id + created_at). Normalize to 3NF, denormalize for read-heavy queries. Use partitioning for large tables, archive old data.

### 107. How to handle database sharding?
**Answer**: Shard by user_id hash, geographic location, or time. Use consistent hashing for rebalancing. Challenges: cross-shard queries, transactions, joins. Solutions: denormalize, use distributed transactions sparingly, materialized views.

### 108. How to design for high write throughput?
**Answer**: Use write-ahead logs, batch writes, connection pooling, write replicas, partitioning, async writes where possible. Optimize indexes (fewer indexes on write-heavy tables), use append-only patterns, consider NoSQL for high writes.

### 109. How to design for high read throughput?
**Answer**: Use read replicas, caching layers (Redis, application cache), materialized views, denormalization, CDN for static content. Optimize queries, use appropriate indexes, connection pooling, query result caching.

### 110. How to handle database migrations in production?
**Answer**: Use expand-contract pattern: add new column (nullable), deploy code, backfill data, make column required, remove old column. Test migrations on staging, use feature flags, rollback plan, monitor during migration.

### 111. How to design indexes effectively?
**Answer**: Index columns in WHERE, JOIN, ORDER BY. Use composite indexes for multi-column queries, partial indexes for filtered queries. Monitor index usage, avoid over-indexing (slows writes), use covering indexes when possible.

### 112. How to handle database transactions across services?
**Answer**: Use distributed transactions (2PC) sparingly (high latency). Prefer saga pattern: orchestrate local transactions, compensate on failure. Use outbox pattern: write to local DB and outbox, publish events from outbox.

### 113. How to design for data consistency?
**Answer**: Choose consistency model: strong (ACID), eventual (BASE). Use transactions for critical operations, idempotency keys, version numbers for optimistic locking. Accept eventual consistency for scalability where possible.

### 114. How to handle time-series data?
**Answer**: Use time-series DBs (InfluxDB, TimescaleDB) or partitioned tables by time. Compress old data, use retention policies, optimize for time-range queries. Consider downsampling for historical data.

### 115. How to design a multi-tenant database?
**Answer**: Approaches: separate DB per tenant (isolation), shared DB with tenant_id (efficiency), hybrid. Use row-level security, tenant_id in all queries, connection pooling per tenant, data isolation policies.

## Scalability and Distributed Systems

### 116. How to scale a web application horizontally?
**Answer**: Use load balancers, stateless application servers, shared session storage (Redis), database connection pooling, caching layers, CDN. Design for statelessness, use consistent hashing, monitor and auto-scale.

### 117. How to handle database scaling?
**Answer**: Vertical scaling (bigger machines), horizontal scaling (read replicas, sharding, partitioning). Use connection pooling, query optimization, caching, read replicas for reads, sharding for writes. Consider NoSQL for specific use cases.

### 118. How to implement distributed locking?
**Answer**: Use Redis with SET NX EX, ZooKeeper, or database locks. Handle lock expiration, renewal, deadlock detection. Use for critical sections, coordinate distributed operations, implement with retries and timeouts.

### 119. How to handle eventual consistency?
**Answer**: Accept temporary inconsistencies, use version vectors, conflict resolution strategies (last-write-wins, merge, user resolution). Design idempotent operations, use event sourcing, implement reconciliation processes.

### 120. How to implement service discovery?
**Answer**: Use service registry (Consul, etcd, Eureka), health checks, load balancing. Services register on startup, deregister on shutdown. Clients query registry, cache results, handle failures gracefully.

### 121. How to handle circuit breakers?
**Answer**: Monitor failure rates, open circuit after threshold, fail fast when open, half-open state for testing, close when healthy. Use libraries (Hystrix, resilience4j), implement in API clients, prevent cascade failures.

### 122. How to implement distributed tracing?
**Answer**: Generate trace IDs, propagate through services, instrument key operations, collect spans, visualize in tools (Jaeger, Zipkin). Use correlation IDs, sample traces, add metadata, track latency.

### 123. How to handle message ordering in distributed systems?
**Answer**: Use single partition per entity, sequence numbers, idempotency keys. Accept eventual ordering where possible, use message queues with ordering guarantees, handle out-of-order gracefully.

### 124. How to implement leader election?
**Answer**: Use distributed consensus (Raft, Paxos), ZooKeeper, etcd, or database locks. Handle leader failures, re-election, split-brain scenarios. Use for coordination, single-writer patterns, scheduled tasks.

### 125. How to handle data replication?
**Answer**: Use master-replica (async/sync), multi-master, or quorum-based replication. Handle replication lag, conflict resolution, failover. Monitor replication health, automate failover, test disaster recovery.

## Behavioral and Problem-Solving

### 126. Describe a challenging technical problem you solved.
**Answer**: Structure: problem context, approach, trade-offs considered, solution, results/impact. Show problem-solving, technical depth, communication, and impact measurement.

### 127. How do you handle production incidents?
**Answer**: Process: acknowledge, assess impact, communicate, investigate (logs, metrics, traces), implement fix, verify, post-mortem. Emphasize calmness, systematic approach, learning, prevention.

### 128. How do you prioritize technical work?
**Answer**: Consider: business impact, user impact, technical debt, dependencies, risk. Use frameworks (RICE, value vs effort), stakeholder input, data-driven decisions. Balance short-term and long-term.

### 129. Describe a time you disagreed with a technical decision.
**Answer**: Show: respectful disagreement, data/evidence, alternative proposals, collaboration, acceptance of final decision. Demonstrate communication, critical thinking, teamwork.

### 130. How do you learn new technologies?
**Answer**: Methods: documentation, tutorials, projects, code review, communities, conferences. Show initiative, practical application, teaching others, staying current.

### 131. How do you handle tight deadlines?
**Answer**: Approach: assess scope, communicate constraints, prioritize, simplify where possible, ask for help, manage expectations. Show time management, communication, pragmatism.

### 132. Describe a project where you improved performance.
**Answer**: Include: baseline metrics, investigation (profiling, monitoring), root cause, solution, results (quantified). Show measurement, analysis, optimization skills.

### 133. How do you ensure code quality in a team?
**Answer**: Practices: code reviews, testing, linting, documentation, pair programming, standards. Show leadership, collaboration, quality mindset.

### 134. Describe a time you had to refactor legacy code.
**Answer**: Approach: understand system, incremental changes, tests first, document, communicate. Show risk management, technical skill, patience.

### 135. How do you handle conflicting requirements?
**Answer**: Process: understand all perspectives, find common goals, propose solutions, facilitate discussion, make data-driven decisions. Show communication, negotiation, problem-solving.

---

Use these questions to prepare for backend roles focusing on Python, Django, and Flask. Emphasize practical, measurable outcomes and secure, maintainable implementations.
 
## Professional Catalog

### Python Language & Internals (Advanced)
### 136. Explain Python’s data model and how descriptors/metaclasses enable frameworks.
**Answer**: The data model defines protocol hooks (`__getattr__`, descriptors `__get__`, `__set__`, metaclasses via `type.__new__`) allowing frameworks (ORMs, serializers) to inject behavior at attribute access and class creation time.

### 137. How does the import system and module caching work?
**Answer**: Python loads modules once and caches them in `sys.modules`. Re-import returns the cached module, so side effects occur once; use `importlib.reload` when needed.

### 138. When to use `contextvars`?
**Answer**: For context-local state in async code (e.g., correlation IDs) where thread-locals don’t apply due to concurrency within a single thread.

### 139. Contrast CPython and PyPy for backend workloads.
**Answer**: CPython offers widest compatibility and native extension support; PyPy’s JIT yields faster pure-Python but extension compatibility and memory trade-offs matter.

### 140. Advanced typing features for large codebases?
**Answer**: Use `Protocol` for structural typing, `TypedDict` for dict shapes, generics for collections/services, `Literal` for enums, and `Final` for constants; enforce with `mypy` or `pyright`.

### 141. Packaging best practices with `pyproject.toml`.
**Answer**: Declare build system and dependencies, pin versions, separate dev/test groups, use wheels, and avoid editable deployments in production.

### 142. Efficient string handling in web apps?
**Answer**: Prefer `join` for concatenation, avoid repeated `+` in loops, use streaming responses and generators for large payloads.

### 143. Memory profiling techniques?
**Answer**: Use `tracemalloc`, `objgraph`, sampling profilers; identify leaks (global references, caches), and bound growth with LRU caches.

### 144. Error hierarchy design.
**Answer**: Create base `AppError` with subclasses for domain and transport errors; include codes and context; avoid catching `Exception` broadly.

### 145. Logging configuration for services.
**Answer**: Use dictConfig, JSON format, correlation IDs, structured fields; configure handlers per environment and avoid PII.

### Concurrency & Async (Advanced)
### 146. Managing thread safety in shared caches.
**Answer**: Use locks/RLocks for critical sections, prefer immutable snapshots, minimize lock scope, and consider process-based caches for CPU-bound tasks.

### 147. Async cancellation and timeouts.
**Answer**: Propagate cancellations with `asyncio.CancelledError`, wrap awaits in `wait_for`, ensure finally blocks release resources.

### 148. Backpressure and concurrency limits.
**Answer**: Use semaphores/queues to cap concurrent tasks; apply circuit breakers and bulkheads to isolate failures.

### 149. Bridging sync libraries in async endpoints.
**Answer**: Offload blocking calls to threadpools (`run_in_executor`) or swap to async drivers; measure impact.

### HTTP and API Design (Advanced)
### 150. Conditional requests and caching strategy.
**Answer**: Use ETags/`If-None-Match` and `Last-Modified`/`If-Modified-Since`; control caches via `Cache-Control`, `Vary`, and `Expires` to reduce bandwidth.

### 151. Designing a consistent error envelope.
**Answer**: Include `code`, `message`, `details`, `request_id`, and `hint`; map to HTTP statuses; avoid leaking internals.

### 152. Idempotency keys for POST.
**Answer**: Accept a unique key in headers to deduplicate retries; store key-result mapping with TTL in Redis; enforce per user/resource.

### Django Core (Advanced)
### 153. Settings strategy across environments.
**Answer**: Split modules per env, load from env vars, validate with `pydantic` or similar, default-secure values, and feature flags for risky changes.

### 154. Transaction management.
**Answer**: Use `atomic()` contexts, choose isolation per DB, guard writes with uniqueness/constraints, and retry on serialization/Deadlock errors.

### 155. Advanced ORM querying.
**Answer**: Use `F`, `Q`, `Subquery`, `Exists`, window functions via `Func`, annotations, and database functions; prefer keyset pagination.

### 156. Indexes and constraints.
**Answer**: Add composite/partial indexes, `UniqueConstraint` with conditions, `CheckConstraint` for invariants; verify with `EXPLAIN`.

### 157. Data migrations.
**Answer**: Use `RunPython` with reversible functions, batch in chunks, disable signals, and backfill with progress logging.

### 158. Admin hardening and customization.
**Answer**: Restrict access, audit changes, add custom list filters/actions, and guard against mass updates.

### 159. Middleware ordering and behavior.
**Answer**: Place security headers and CORS early; error handling and tracing around view execution; test order explicitly.

### DRF (Advanced)
### 160. Serializer performance tuning.
**Answer**: Avoid heavy nested serializers, prefetch relations, override `to_representation`, and use `SerializerMethodField` sparingly.

### 161. Partial updates and nested writes.
**Answer**: Implement `update` carefully, validate ownership/permissions, and guard against over-posting.

### 162. Throttling policies.
**Answer**: Use scoped throttles per endpoint/user, include reset headers, and integrate with Redis for distribution.

### 163. Versioning approach.
**Answer**: Path-based versions with compatibility windows; deprecation headers; run contract tests across versions.

### Flask (Advanced)
### 164. Application factory pattern.
**Answer**: Create app via a function, register blueprints/extensions conditionally, and isolate test configuration.

### 165. Request/app context.
**Answer**: Understand `g`, `current_app`, context push/pop; avoid global state; clean up in `teardown_appcontext`.

### 166. Error handlers and CLI.
**Answer**: Register global error handlers returning consistent payloads; use `Flask CLI` for tasks and migrations.

### SQLAlchemy (Advanced)
### 167. Sessions and unit-of-work.
**Answer**: Manage one session per request, define clear boundaries, avoid long-lived sessions; commit/rollback with error handling.

### 168. Relationship mapping and cascades.
**Answer**: Configure `back_populates`, cascade rules (save-update, delete), and orphan removal per domain needs.

### 169. Eager loading strategies.
**Answer**: Choose `joinedload` vs `selectinload` based on cardinality; measure query counts.

### 170. Connection pooling and isolation.
**Answer**: Configure pool sizes/timeouts; pick isolation levels; handle deadlocks and retries.

### Security (Advanced)
### 171. JWT hardening.
**Answer**: Short expiries, refresh rotation, token revocation lists, audience/issuer checks, and store in `HttpOnly` cookies.

### 172. CSRF in API contexts.
**Answer**: Protect cookie-auth endpoints; for token-auth, avoid cookies and use headers; validate origins.

### 173. SSRF and template injection mitigation.
**Answer**: Restrict outbound requests, validate URLs, use allowlists; escape templates and avoid `safe` without sanitization.

### 174. Content Security Policy and clickjacking.
**Answer**: Set strict CSP, `X-Frame-Options`/`frame-ancestors`; audit third-party scripts.

### Testing & Quality (Advanced)
### 175. Property-based testing.
**Answer**: Use Hypothesis to explore edge cases, generating data to discover invariants and bugs.

### 176. Ephemeral test databases.
**Answer**: Spin containers for DBs, run migrations, isolate per test module; use transactions and rollbacks.

### 177. Contract testing.
**Answer**: Validate OpenAPI schemas against responses, and generate client types for compile-time safety.

### 178. Coverage and flakiness.
**Answer**: Focus on meaningful coverage, detect flaky tests, and quarantine with reruns and deterministic seeds.

### Deployment & Ops (Advanced)
### 179. Gunicorn/Uvicorn worker tuning.
**Answer**: Choose sync/async workers per app, set worker counts by CPU/IO, configure timeouts and graceful shutdown.

### 180. 12‑factor configuration.
**Answer**: Store config in env, back services via URLs, stateless app servers, and externalize logs.

### 181. Blue‑green vs canary.
**Answer**: Blue‑green for safe swaps; canary for gradual exposure; monitor error rates and roll back fast.

### 182. Static/media handling.
**Answer**: Serve via CDN/S3 with signed URLs, lifecycle policies, and cache invalidation.

### Observability (Advanced)
### 183. Distributed tracing with OpenTelemetry.
**Answer**: Instrument HTTP, DB, queue spans; propagate trace context; sample strategically.

### 184. SLOs and alerting.
**Answer**: Define latency/error SLOs, alert on burn rates, and include runbooks.

### Architecture & Patterns (Advanced)
### 185. Saga and outbox patterns.
**Answer**: Coordinate multi‑service transactions via sagas; use outbox table to reliably emit events after commits.

### 186. Event‑driven design.
**Answer**: Model events with clear schemas; ensure idempotency and replay handling; monitor lag.

### Scenario‑Based (Advanced)
### 187. Rolling out a breaking DB change safely.
**Answer**: Use expand‑migrate‑contract: add new column, dual‑write, backfill, switch reads, remove old column; guard with flags.

### 188. Handling a spike causing DB saturation.
**Answer**: Enable read replicas, add caching, degrade non‑essential features, apply rate limits, and batch writes.