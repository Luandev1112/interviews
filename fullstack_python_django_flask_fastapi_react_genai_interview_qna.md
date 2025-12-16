# Full‑Stack (Python Django/Flask/FastAPI + React + Generative AI) Interview Q&A

## Architecture and Integration
### 1. Describe a typical full-stack architecture with Python backend and React frontend.
**Answer**: React SPA or SSR app communicates with Python APIs (Django/Flask/FastAPI) via HTTPS; reverse proxy (Nginx) terminates TLS; authentication via sessions or JWT; cache (Redis), DB (PostgreSQL); CI/CD deploys containers; observability collects logs/metrics/traces.

### 2. When choose Django vs Flask vs FastAPI?
**Answer**: Django for batteries-included monoliths (ORM, auth, admin); Flask for lightweight, customizable microservices; FastAPI for async, high-throughput APIs with strong typing via Pydantic.

### 3. How does CORS work and how to configure it?
**Answer**: Browser enforces origin policy; server must set `Access-Control-Allow-Origin`, methods, headers; preflight `OPTIONS` for non-simple requests; configure framework middleware/extensions.

### 4. How to integrate React with Django/Flask/FastAPI in production?
**Answer**: Serve static builds via CDN/proxy; deploy API and frontend separately; configure environment-specific base URLs; ensure CORS, CSRF/JWT, and consistent versioning.

### 5. How to secure an API consumed by a React SPA?
**Answer**: Use short-lived tokens, refresh flows, `SameSite` cookies where possible, CSRF protections for cookie-auth, rate limits, scopes/permissions, input validation, and content security policies.

## Authentication Flows
### 6. Session vs JWT for SPA?
**Answer**: Session cookies with `HttpOnly`, `Secure`, `SameSite` offer robust CSRF protection; JWT suits stateless APIs but must be stored securely (prefer cookies), rotated, and validated.

### 7. Implementing OAuth2/OIDC for SPA?
**Answer**: Use Authorization Code with PKCE; the SPA obtains tokens via redirect; backend validates and proxies sensitive calls; store tokens securely and manage refresh.

### 8. CSRF in full-stack apps?
**Answer**: For cookie-based auth, include CSRF tokens and set proper cookie attributes; for token-based, prefer `Authorization` headers and avoid CSRF.

## React Frontend
### 9. State management choices?
**Answer**: Local hooks for component state; Context for light global state; Redux Toolkit or Zustand for complex global state; React Query for server state.

### 10. Data fetching best practices?
**Answer**: Use React Query or SWR; cache by key, handle retries/backoff, maintain loading/error states, and normalize server responses.

### 11. Performance optimization?
**Answer**: Memoization (`memo`, `useMemo`, `useCallback`), virtualization for long lists, code-splitting, avoiding unnecessary re-renders, and using `startTransition` for UX.

### 12. Accessibility considerations?
**Answer**: Semantic HTML, ARIA roles, keyboard navigation, focus management, color contrast, and form labels.

### 13. Error handling UI?
**Answer**: Use error boundaries, consistent toasts, fallback UIs, and telemetry for user-impacting errors.

## API Design and DX
### 14. Designing versioned APIs used by multiple clients?
**Answer**: Use path-based versions, consistent contracts, compatibility windows, deprecation policies, and schema validators/tests.

### 15. Pagination strategies for feeds?
**Answer**: Prefer cursor/keyset pagination; include `next` cursors; avoid deep offset; document sorting guarantees.

### 16. File uploads from React?
**Answer**: Use signed URLs, chunk uploads, virus scanning, limits; show progress and resume support.

### 17. WebSockets in React and Python?
**Answer**: Use ASGI (FastAPI/Django Channels); manage reconnects, heartbeats, auth; in React, abstract socket to a hook and handle presence/state updates.

## FastAPI and Async
### 18. Advantages of FastAPI for microservices?
**Answer**: High performance due to async I/O, automatic docs via OpenAPI, Pydantic-based validation, strong typing.

### 19. Pitfalls when mixing sync and async?
**Answer**: Blocking DB drivers or CPU work in async endpoints; solve with threadpools or async drivers; ensure proper lifetime management.

### 20. Pydantic usage?
**Answer**: Define request/response models, validations, defaults; helps documentation and guarantees type-safe payloads.

## Django for Full‑Stack
### 21. Role of DRF with React?
**Answer**: Provides consistent REST APIs, serializers, viewsets, pagination and auth; simplifies client integration.

### 22. Serving React from Django?
**Answer**: Optionally serve via `collectstatic` or a dedicated CDN; keep API separate for scalability; configure CORS and security headers.

## Flask for Full‑Stack
### 23. Organizing a Flask app for a React frontend?
**Answer**: Use Blueprints for modules, separate API from frontend, configure CORS, integrate SQLAlchemy, and align URL base paths.

## CI/CD and Deployment
### 24. What is a robust CI/CD pipeline for full-stack?
**Answer**: Lint, test, typecheck for both frontend and backend; build artifacts; run security scans; deploy with environment config and migrations; smoke tests and feature flags.

### 25. Infrastructure choices?
**Answer**: Containers (Docker), orchestrators (Kubernetes), managed DBs, CDN, secrets manager, observability stack, load balancer.

## Security
### 26. Common security pitfalls in SPA + API?
**Answer**: Insecure token storage, missing CSRF protections, overbroad CORS, XSS via unsanitized data, insufficient rate limiting, and weak input validation.

### 27. Handling sensitive PII?
**Answer**: Minimize collection, encrypt in transit and at rest, strict access controls, audit logs, and data retention policies.

## Generative AI Integration
### 28. How to integrate LLMs into a product?
**Answer**: Define tasks where LLMs add value (assistants, summarization, classification); design prompt chains; implement guardrails; observe and iterate with feedback.

### 29. Prompt engineering basics?
**Answer**: Provide clear instructions, context, constraints, and examples; use role/system prompts; control output format; evaluate systematically.

### 30. What is RAG and why use it?
**Answer**: Retrieval-Augmented Generation fetches relevant context (embeddings + vector search) to ground LLM responses in proprietary data, improving accuracy and reducing hallucinations.

### 31. Choosing a vector database?
**Answer**: Options include FAISS, Pinecone, Weaviate, Qdrant; choose based on scalability, latency, filtering, cost, and ops preferences.

### 32. Embedding strategies?
**Answer**: Chunk content with stable IDs, choose embedding model appropriate to modality and language, store metadata for filtering, and update embeddings on content changes.

### 33. Streaming responses to the UI?
**Answer**: Use server-streamed responses over HTTP or WebSockets; in React, render tokens incrementally for better UX; handle backpressure and cancellation.

### 34. Managing latency and cost?
**Answer**: Cache results, precompute summaries, choose model size per task, batch requests, and monitor token usage with budgets and alerts.

### 35. Safety and moderation?
**Answer**: Use content filters, policy checks, red-teaming, and user-reporting; log prompts/responses for audits; block sensitive actions.

### 36. Evaluation of LLM features?
**Answer**: Define evaluation benchmarks and metrics (accuracy, faithfulness, utility); use human-in-the-loop reviews; A/B test prompts and retrieval configurations.

### 37. Handling PII and privacy with LLMs?
**Answer**: Avoid sending PII to external models, anonymize where possible, use enterprise offerings with data controls, and comply with regulations.

### 38. Function calling/tools with LLMs?
**Answer**: Provide tool schemas; the model chooses tools to fetch data or perform actions; enforce strict validation and least privilege for executed tools.

### 39. Multi‑modal LLMs?
**Answer**: Support text, image, audio inputs; use appropriate encoders and content safety; evaluate tasks like OCR, captioning, or visual Q&A.

### 40. RAG architecture end‑to‑end?
**Answer**: Ingest (ETL) → chunk & embed → index → query with retrieval → compose prompt → generate → post‑process → evaluate and log; update index regularly.

### 41. Guardrails for hallucinations?
**Answer**: Limit prompts to retrieved context, use citations, set refusal policies, and use constrained decoding where supported.

## Frontend–Backend Contracts
### 42. How to ensure contract stability?
**Answer**: Use OpenAPI/JSON Schema for backend; generate client types; implement contract tests to detect breaking changes.

### 43. Error handling between layers?
**Answer**: Consistent error envelope with codes/messages; map backend statuses to UI behaviors; retry transient errors and show actionable messages.

## Performance and Scaling
### 44. How to scale read-heavy applications?
**Answer**: Add caching layers, replicas, CDNs; optimize queries and payloads; leverage pagination and conditional requests.

### 45. How to scale write-heavy applications?
**Answer**: Use queues, batch writes, sharding or partitioning, and enforce idempotency to handle retries.

### 46. Frontend performance metrics?
**Answer**: Monitor LCP, FID, CLS, TTFB, and user-centric metrics; optimize images, code splitting, and minimize blocking scripts.

## Testing
### 47. Testing strategy across stack?
**Answer**: Unit tests for logic, integration for API/contracts, end-to-end tests for flows (Playwright/Cypress), and load tests for performance.

### 48. Mocking LLMs in tests?
**Answer**: Stub model calls with static outputs, simulate errors/timeouts, and assert prompt construction and retrieval logic deterministically.

## Practical Scenarios
### 49. Implementing chat with streaming LLM responses?
**Answer**: Use FastAPI/Django Channels for streaming; maintain conversation state; chunk responses for progressive UI; add moderation and audit logs.

### 50. Upload → summarize → search feature?
**Answer**: React uploads file → backend extracts text → embeddings added to index → user queries with RAG retrieval → LLM generates summary/answers.

### 51. Migrating from monolith to services?
**Answer**: Identify bounded contexts, carve out APIs, share auth and contracts, implement observability and gradual routing; avoid premature decomposition.

### 52. Feature flagging across stack?
**Answer**: Use a flag service; evaluate flags on backend responses and frontend rendering; implement kill‑switches.

---

## System Design for Full-Stack Applications

### 53. Design a full-stack e-commerce platform.
**Answer**: Frontend: React with product catalog, cart, checkout, user dashboard. Backend: Django/FastAPI with product service, order service, payment service, inventory service. Database: PostgreSQL for transactional data, Redis for caching, Elasticsearch for search. Infrastructure: CDN, load balancers, message queues for async processing, monitoring.

### 54. Design a social media platform with real-time features.
**Answer**: Frontend: React with feed, posts, comments, real-time notifications. Backend: FastAPI/Django Channels for WebSocket, REST APIs, notification service. Database: PostgreSQL for structured data, Redis for caching and real-time, S3 for media. Real-time: WebSockets for live updates, Server-Sent Events for notifications, message queues for background jobs.

### 55. Design a collaborative document editor.
**Answer**: Frontend: React with rich text editor, real-time collaboration UI, presence indicators. Backend: WebSocket server for operational transforms/CRDTs, document service, version control. Database: PostgreSQL for documents, Redis for real-time state. Handle conflict resolution, offline support, and synchronization.

### 56. Design a video streaming platform.
**Answer**: Frontend: React with video player, recommendations, user profiles. Backend: FastAPI for API, video processing service, recommendation engine. Infrastructure: CDN for video delivery, transcoding pipeline, storage (S3), database for metadata. Handle adaptive bitrate streaming, DRM, analytics.

### 57. Design a food delivery application.
**Answer**: Frontend: React with restaurant listings, menu, cart, order tracking, maps. Backend: Django/FastAPI with restaurant service, order service, delivery service, payment service. Real-time: WebSocket for order tracking, location updates. Database: PostgreSQL, Redis for caching, message queues for order processing.

### 58. Design a healthcare appointment booking system.
**Answer**: Frontend: React with calendar, appointment booking, patient portal. Backend: Django with appointment service, notification service, payment integration. Database: PostgreSQL with proper data privacy, encryption. Features: availability management, reminders, cancellations, HIPAA compliance considerations.

### 59. Design a learning management system (LMS).
**Answer**: Frontend: React with course catalog, video player, assignments, progress tracking. Backend: Django with course service, user service, assessment service, file storage. Database: PostgreSQL, S3 for content, Redis for caching. Features: video streaming, progress tracking, certificates, analytics.

### 60. Design a financial trading dashboard.
**Answer**: Frontend: React with real-time charts, order placement, portfolio view. Backend: FastAPI for high-throughput APIs, WebSocket for market data, order processing service. Database: PostgreSQL for orders, time-series DB for market data, Redis for caching. Handle low-latency requirements, real-time updates, security.

### 61. Design a content management system (CMS).
**Answer**: Frontend: React admin panel, public-facing site (SSR/SSG). Backend: Django with content service, media service, user management. Database: PostgreSQL, S3 for media, Elasticsearch for search. Features: versioning, workflows, preview, publishing, SEO optimization.

### 62. Design a ride-sharing application.
**Answer**: Frontend: React with map, ride booking, real-time tracking, payment. Backend: FastAPI with ride service, matching service, payment service, location service. Real-time: WebSocket for location updates, ride status. Database: PostgreSQL, Redis for geospatial data, message queues.

## Database Design for Full-Stack

### 63. How to design database schema for a multi-tenant SaaS application?
**Answer**: Approaches: separate database per tenant (isolation), shared database with tenant_id (efficiency), hybrid. Use row-level security, tenant_id in all queries, connection pooling, data isolation. Consider: data privacy, performance, scalability, backup/restore per tenant.

### 64. How to handle database migrations in a full-stack application?
**Answer**: Backend: Django migrations, Alembic for Flask/FastAPI. Process: test on staging, use expand-contract pattern, feature flags, rollback plan, monitor during migration. Frontend: handle API versioning, graceful degradation, feature flags for UI changes.

### 65. How to design for read-heavy vs write-heavy workloads?
**Answer**: Read-heavy: read replicas, caching (Redis, CDN), materialized views, denormalization, connection pooling. Write-heavy: partitioning, sharding, batch writes, async processing, optimized indexes, connection pooling, write-ahead logs.

### 66. How to implement full-text search in a full-stack app?
**Answer**: Backend: Elasticsearch or PostgreSQL full-text search. Frontend: search UI with autocomplete, filters, faceted search, highlighting. Process: index data, handle updates, implement ranking, handle synonyms, typo tolerance.

### 67. How to handle time-series data in a full-stack application?
**Answer**: Backend: time-series database (InfluxDB, TimescaleDB) or partitioned tables. Frontend: charts, time-range queries, aggregation. Features: downsampling, retention policies, real-time updates, historical data.

### 68. How to design for data consistency across services?
**Answer**: Use transactions for critical operations, saga pattern for distributed transactions, eventual consistency where acceptable, idempotency keys, version numbers, conflict resolution strategies.

### 69. How to implement database sharding strategy?
**Answer**: Shard by user_id, geographic location, or time. Use consistent hashing, handle cross-shard queries (denormalize, materialized views), implement rebalancing, monitor shard health.

### 70. How to handle database backups and disaster recovery?
**Answer**: Regular backups (full, incremental), point-in-time recovery, test restore procedures, off-site backups, replication for high availability, documented recovery procedures, RTO/RPO targets.

### 71. How to optimize database queries in a full-stack application?
**Answer**: Use indexes appropriately, analyze query plans, avoid N+1 queries, use eager loading, pagination, caching, query optimization, connection pooling, monitor slow queries.

### 72. How to design for data privacy and GDPR compliance?
**Answer**: Encrypt sensitive data, implement access controls, audit logging, data retention policies, right to deletion, data portability, consent management, pseudonymization.

## Authentication & Authorization Patterns

### 73. How to implement single sign-on (SSO) in a full-stack application?
**Answer**: Use OAuth2/OIDC, SAML, or JWT. Backend: identity provider integration, token validation, session management. Frontend: handle redirects, token storage, refresh flows, logout.

### 74. How to implement role-based access control (RBAC) across stack?
**Answer**: Backend: define roles and permissions, enforce in APIs, middleware, database level. Frontend: conditionally render UI, protect routes, handle unauthorized access, show appropriate errors.

### 75. How to handle token refresh in a SPA?
**Answer**: Short-lived access tokens, longer refresh tokens, automatic refresh before expiration, handle refresh failures, secure storage (HttpOnly cookies preferred), handle concurrent requests.

### 76. How to implement multi-factor authentication (MFA)?
**Answer**: Backend: TOTP generation/validation, SMS/email codes, backup codes, enforce MFA for sensitive operations. Frontend: MFA setup UI, challenge flow, remember device option.

### 77. How to handle session management in a distributed system?
**Answer**: Use shared session store (Redis), stateless tokens (JWT), or database sessions. Handle session expiration, concurrent logins, device management, session hijacking prevention.

### 78. How to implement API key authentication?
**Answer**: Generate keys, store hashed, associate with users/apps, rate limiting per key, scopes/permissions, rotation policy, audit logging, revocation.

### 79. How to handle OAuth2 for third-party integrations?
**Answer**: Implement OAuth2 provider, handle authorization flows, token management, refresh tokens, webhook verification, scope management, revocation.

### 80. How to implement passwordless authentication?
**Answer**: Magic links, OTP via SMS/email, WebAuthn/FIDO2. Backend: generate secure tokens, time-limited, one-time use. Frontend: handle flow, UX for passwordless entry.

### 81. How to handle authentication in microservices?
**Answer**: Centralized identity service, token validation at API gateway, service-to-service auth, propagate user context, handle token refresh across services.

### 82. How to implement social login (Google, Facebook, etc.)?
**Answer**: OAuth2 integration, handle callbacks, create/link accounts, handle email conflicts, profile data sync, handle revocations.

## API Design & Integration

### 83. How to design RESTful APIs for a React frontend?
**Answer**: Resource-based URLs, proper HTTP methods, status codes, consistent response format, pagination, filtering, sorting, versioning, error handling, documentation (OpenAPI).

### 84. How to implement GraphQL in a full-stack application?
**Answer**: Backend: GraphQL server (Graphene for Django, Strawberry for FastAPI), schema definition, resolvers, data loaders for N+1. Frontend: Apollo Client or React Query, queries, mutations, subscriptions, caching.

### 85. How to handle API versioning?
**Answer**: Common approaches: URL versioning (`/v1/...`), header versioning (`Accept: application/vnd.api+json;version=1`), query parameter (`?version=1`), or content negotiation. Maintain backward compatibility, deprecation strategy, migration path, documentation, and contract testing. Choose based on team preferences and client requirements.

### 86. How to implement rate limiting across stack?
**Answer**: Backend: use algorithms (token bucket, sliding window, fixed window), limit per user/IP/endpoint, use Redis for distributed limiting, return `429` with `Retry-After` header and rate limit headers (`X-RateLimit-*`). Frontend: handle rate limit errors gracefully, show user-friendly messages, implement retry logic with exponential backoff.

### 87. How to handle API errors consistently?
**Answer**: Standard error format (code, message, details, request_id), appropriate HTTP status codes, client-friendly messages, logging for debugging, error tracking, retry hints.

### 88. How to implement request/response logging?
**Answer**: Structured logging, correlation IDs, request/response bodies (sanitized), timing, user context, log levels, centralized logging, avoid PII.

### 89. How to handle file uploads in a full-stack application?
**Answer**: Frontend: chunked uploads, progress tracking, validation, preview. Backend: handle multipart/form-data, validate, scan for malware, store in object storage, generate signed URLs, handle large files.

### 90. How to implement WebSocket communication?
**Answer**: Backend: ASGI server (FastAPI, Django Channels), handle connections, authentication, message routing, reconnection, heartbeats. Frontend: WebSocket client, connection management, message handling, reconnection logic, error handling.

### 91. How to implement server-sent events (SSE)?
**Answer**: Backend: SSE endpoint, keep connection open, send events, handle disconnections. Frontend: EventSource API, handle events, reconnection, error handling.

### 92. How to handle API contract testing?
**Answer**: OpenAPI/Swagger schemas, generate TypeScript types, contract tests, validate requests/responses, version compatibility testing, CI/CD integration.

## Performance Optimization

### 93. How to optimize full-stack application performance?
**Answer**: Frontend: code splitting, lazy loading, image optimization, caching, CDN, minimize bundle size, optimize renders. Backend: database optimization, caching, connection pooling, async processing, load balancing, monitoring.

### 94. How to implement caching strategy?
**Answer**: Multiple layers: browser cache, CDN, application cache (Redis), database query cache. Cache invalidation strategy, TTL, cache-aside pattern, write-through/write-back, monitor hit rates.

### 95. How to handle database connection pooling?
**Answer**: Configure pool size, max connections, timeout, idle connections, monitor pool usage, use connection poolers (PgBouncer), handle connection errors, graceful degradation.

### 96. How to optimize API response times?
**Answer**: Database query optimization, caching, pagination, field selection, compression, CDN, async processing, monitoring, profiling, load testing.

### 97. How to implement lazy loading in a full-stack app?
**Answer**: Frontend: route-based code splitting, component lazy loading, image lazy loading, infinite scroll. Backend: pagination, cursor-based pagination, field selection, conditional loading.

### 98. How to handle large file processing?
**Answer**: Chunked uploads, async processing, background jobs, progress tracking, streaming, resumable uploads, error handling, cleanup of temporary files.

### 99. How to optimize database queries?
**Answer**: Proper indexes, avoid N+1 queries, use eager loading, query optimization, explain plans, connection pooling, read replicas, caching, denormalization where appropriate.

### 100. How to implement CDN strategy?
**Answer**: Static assets, media files, API responses (where appropriate), cache headers, invalidation, geographic distribution, monitoring, cost optimization.

### 101. How to handle high traffic scenarios?
**Answer**: Horizontal scaling, load balancing, caching, database optimization, async processing, rate limiting, monitoring, auto-scaling, graceful degradation.

### 102. How to measure and monitor performance?
**Answer**: APM tools, metrics (latency, throughput, error rates), logging, tracing, real user monitoring, synthetic monitoring, alerting, dashboards, SLOs.

## Testing Strategy

### 103. How to test a full-stack application?
**Answer**: Unit tests (logic), integration tests (API, database), E2E tests (Playwright, Cypress), contract tests, performance tests, security tests. Test pyramid: many unit, some integration, few E2E.

### 104. How to test React components with backend APIs?
**Answer**: Mock API responses, use MSW (Mock Service Worker), test in isolation, integration tests with test backend, E2E tests with real backend (test environment).

### 105. How to test async operations?
**Answer**: Use async/await in tests, waitFor, mock timers, test loading states, error states, success states, cleanup, cancellation.

### 106. How to implement test data management?
**Answer**: Fixtures, factories, seed data, test databases, cleanup strategies, isolation, parallel test execution, data builders.

### 107. How to test authentication flows?
**Answer**: Mock auth providers, test token handling, refresh flows, protected routes, unauthorized access, session management, logout.

### 108. How to test real-time features?
**Answer**: Mock WebSocket/SSE, test connection handling, message sending/receiving, reconnection, error handling, presence, state synchronization.

### 109. How to test file uploads?
**Answer**: Mock file objects, test validation, progress tracking, error handling, success flow, file size limits, file types, cleanup.

### 110. How to implement contract testing?
**Answer**: OpenAPI schema validation, generate types, test request/response contracts, version compatibility, CI/CD integration, consumer-driven contracts.

### 111. How to test performance?
**Answer**: Load testing (Locust, k6), stress testing, performance benchmarks, monitor metrics, set performance budgets, regression testing.

### 112. How to test security?
**Answer**: Security scanning, penetration testing, OWASP checks, input validation, authentication/authorization, data encryption, secure headers, dependency scanning.

## Deployment & DevOps

### 113. How to deploy a full-stack application?
**Answer**: Separate deployments for frontend and backend, CI/CD pipelines, containerization (Docker), orchestration (Kubernetes), blue-green or canary deployments, rollback strategies, monitoring.

### 114. How to handle environment configuration?
**Answer**: Environment variables, separate configs per environment, secrets management (Vault, AWS Secrets Manager), 12-factor app principles, validation, documentation.

### 115. How to implement CI/CD pipeline?
**Answer**: Source control, automated tests, linting, type checking, build artifacts, security scanning, deployment to staging, smoke tests, production deployment, monitoring.

### 116. How to handle database migrations in deployment?
**Answer**: Automated migrations, test on staging, rollback plan, feature flags, monitor during migration, backup before migration, zero-downtime strategies.

### 117. How to implement feature flags?
**Answer**: Feature flag service, evaluate in backend and frontend, gradual rollouts, A/B testing, kill switches, monitoring, cleanup old flags.

### 118. How to handle secrets in deployment?
**Answer**: Never commit secrets, use secret managers, rotate regularly, least privilege, audit access, encrypt at rest and in transit, separate per environment.

### 119. How to implement monitoring and alerting?
**Answer**: Application metrics, logs, traces, error tracking, uptime monitoring, alerting rules, dashboards, on-call rotation, runbooks.

### 120. How to handle rollbacks?
**Answer**: Version control, database migration rollbacks, feature flags, blue-green deployments, canary rollbacks, monitoring, communication, post-mortem.

### 121. How to implement health checks?
**Answer**: Liveness probes (is app running), readiness probes (can app serve traffic), database connectivity, external service checks, return appropriate status codes.

### 122. How to handle zero-downtime deployments?
**Answer**: Blue-green deployments, canary deployments, rolling updates, health checks, graceful shutdown, connection draining, database migration strategies.

## Behavioral & Problem-Solving

### 123. Describe a challenging full-stack feature you implemented.
**Answer**: Structure: requirements, technical challenges, architecture decisions, implementation approach, testing, deployment, results. Show end-to-end thinking, trade-offs, problem-solving.

### 124. How do you handle disagreements about technical decisions?
**Answer**: Show: data-driven approach, respectful discussion, consider alternatives, seek consensus, accept decisions, learn from outcomes. Demonstrate collaboration and communication.

### 125. How do you prioritize work across frontend and backend?
**Answer**: Consider: user impact, dependencies, technical debt, risk, business value. Coordinate with team, communicate, balance short-term and long-term, use frameworks.

### 126. Describe a time you debugged a production issue.
**Answer**: Process: acknowledge, assess impact, investigate (logs, metrics, traces), identify root cause, implement fix, verify, communicate, post-mortem. Show systematic approach, calmness, learning.

### 127. How do you ensure code quality across the stack?
**Answer**: Code reviews, testing, linting, type checking, documentation, standards, automation, pair programming, continuous improvement.

### 128. How do you handle technical debt?
**Answer**: Identify, prioritize, create tickets, refactor incrementally, prevent new debt, communicate impact, balance with features, allocate time.

### 129. How do you learn new technologies?
**Answer**: Documentation, tutorials, projects, communities, conferences, experimentation, teaching others, staying current, practical application.

### 130. How do you handle tight deadlines?
**Answer**: Assess scope, communicate, prioritize, simplify, ask for help, manage expectations, focus on value, maintain quality standards.

### 131. How do you mentor junior developers?
**Answer**: Pair programming, code reviews, share knowledge, encourage questions, provide feedback, set examples, celebrate learning, create growth opportunities.

### 132. How do you stay updated with full-stack technologies?
**Answer**: Follow blogs, read documentation, participate in communities, build projects, attend conferences, contribute to open source, experiment, network.

---

Use these questions to prepare for full‑stack roles involving Python backends, React frontends, and generative AI features. Focus on reliable contracts, secure auth, performance, and responsible AI practices.
 
## Professional Catalog

### React & Frontend (Advanced)
### 133. SSR vs SSG vs CSR trade‑offs.
**Answer**: SSR improves TTFB and SEO with server rendering; SSG prebuilds for static hosting and low latency; CSR simplifies deployment but relies on client JS; choose per page characteristics.

### 134. React concurrency features.
**Answer**: Use transitions for non‑urgent updates, Suspense for async data/loading, memoization to prevent re‑renders; avoid blocking the main thread.

### 135. State management strategy in complex apps.
**Answer**: Distinguish UI/local state (hooks), global client state (Redux Toolkit/Zustand), and server state (React Query/SWR) with cache invalidation and normalization.

### 136. Accessibility at scale.
**Answer**: Enforce a11y checks, semantic components, focus traps, keyboard navigation, and automated tooling (axe) in CI.

### 137. Performance budgeting.
**Answer**: Set budgets for bundle size and key metrics (LCP, CLS, TBT); track and fail builds that exceed thresholds.

### 138. Error boundaries and monitoring.
**Answer**: Wrap risky areas, capture stack traces, enrich with user and trace IDs, and display recoverable UIs.

### API Contracts & DX (Advanced)
### 139. Contract enforcement.
**Answer**: Use OpenAPI for backend schemas; generate TypeScript clients/types; run contract tests in CI to detect breaking changes.

### 140. Consistent error payloads.
**Answer**: Standardize envelope (`code`, `message`, `details`, `request_id`), map to frontend behaviors, and add retry hints.

### 141. Pagination and filtering at scale.
**Answer**: Prefer cursor pagination; implement filter whitelists and documents; ensure stable sorting keys.

### Python Backend Choices (Advanced)
### 142. Selecting Django vs Flask vs FastAPI.
**Answer**: Django for integrated monoliths; Flask for customizable microservices; FastAPI for async throughput and typed models; consider team experience and ecosystem.

### 143. CORS/CSRF strategies.
**Answer**: Configure precise origins/headers/methods; use CSRF for cookie‑auth; prefer header tokens for JWT; audit preflights.

### 144. WebSockets and streaming.
**Answer**: Use ASGI servers; implement heartbeats/reconnects; secure with auth; stream responses for chat and live updates.

### FastAPI (Advanced)
### 145. Dependency injection and lifespans.
**Answer**: Use `Depends` for scoped dependencies; manage startup/shutdown events; inject DB sessions safely.

### 146. Pydantic v2 specifics.
**Answer**: Use `BaseModel` with validators/field constraints; leverage `model_validate` and strict types; avoid heavy model nesting.

### Django + React (Advanced)
### 147. DRF integration patterns.
**Answer**: Viewsets/routers, serializers for contracts, pagination/filtering, and cache server state in the frontend with React Query.

### 148. Serving assets.
**Answer**: Use `collectstatic` to publish assets to CDN; set cache headers; avoid serving static from app servers in prod.

### Flask + React (Advanced)
### 149. Blueprint modularity and configuration.
**Answer**: Separate API and frontend, align base paths, configure environments via instance folders and env vars.

### Generative AI (Advanced)
### 150. RAG pipeline design.
**Answer**: Ingest → chunk → embed → index → retrieve → compose prompt → generate → post‑process → evaluate; maintain freshness and deduplication.

### 151. Chunking strategies.
**Answer**: Balance chunk size vs recall; preserve semantic boundaries; include overlap; store metadata (source, timestamps) for filtering.

### 152. Embedding management.
**Answer**: Track embedding versions, re‑embed on content change, and support multi‑tenant isolation with filters.

### 153. Vector DB selection.
**Answer**: Consider latency, filter expressiveness, cost, operational burden, and recall/precision trade‑offs.

### 154. Prompt engineering at scale.
**Answer**: Standardize templates, enforce output schemas, few‑shot examples, guardrails, and systematic evaluation; cache prompts and responses.

### 155. Function/tool calling safety.
**Answer**: Validate tool inputs strictly, enforce least privilege, audit invocations, and sandbox side effects.

### 156. Streaming to UI.
**Answer**: Prefer SSE/WebSockets for token streaming; support cancellation; maintain conversation context and message IDs.

### 157. Cost and latency controls.
**Answer**: Route requests by task complexity, batch where safe, choose model sizes, and track token budgets with alerts.

### 158. Safety/moderation.
**Answer**: Apply content filters before/after generation, refuse policy‑violating requests, and enable user reports.

### 159. Evaluation frameworks.
**Answer**: Use task‑specific metrics (accuracy, faithfulness), human review, A/B tests, and golden datasets.

### 160. Privacy and compliance.
**Answer**: Avoid PII in prompts, anonymize, use enterprise models with data controls, and honor data retention policies.

### Contracts & Error Handling (Advanced)
### 161. Client type generation.
**Answer**: Generate TS clients from OpenAPI to ensure compile‑time safety and reduce runtime errors.

### 162. Error mapping.
**Answer**: Map backend statuses to UI behaviors: retries, toasts, inline messages, and escalation.

### Performance & Scaling (Advanced)
### 163. Frontend performance engineering.
**Answer**: Lazy load heavy routes, compress assets, prefetch critical data, and optimize images (responsive, modern formats).

### 164. Backend scaling.
**Answer**: Add caches, replicas, and queues; use idempotent writes; apply rate limits and load shedding.

### Testing (Advanced)
### 165. Cross‑stack E2E tests.
**Answer**: Use Playwright/Cypress to validate flows; seed data; mock external services and LLMs; assert streaming behaviors.

### 166. Contract and schema tests.
**Answer**: Verify OpenAPI schemas; ensure frontend types match; run compatibility suites for versioned APIs.

### Scenario‑Based (Advanced)
### 167. Implementing real‑time chat with LLM streaming.
**Answer**: Use ASGI websockets/SSE; enforce auth; chunk and stream tokens; rate limit; add moderation and audit logs.

### 168. Document upload and semantic search.
**Answer**: Extract text, embed and index, query with filters, retrieve top‑k, and generate answers with citations.

### 169. Monolith to microservices migration.
**Answer**: Carve bounded contexts, share auth/contracts, set observability, and route incrementally; avoid premature splits.

### 170. Feature flag rollout.
**Answer**: Evaluate flags in backend and frontend; implement kill switches; monitor impact.