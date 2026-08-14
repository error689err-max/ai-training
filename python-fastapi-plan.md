# Python & FastAPI Plan for AI Engineers

A practical prerequisite track for engineers who want to build production AI applications. The goal
is not to learn every Python feature. The goal is to become strong enough to build, test, deploy,
and debug the backend behind an LLM, RAG pipeline, agent, or model-serving API.

> **Important:** finishing a course does not make someone senior. Seniority comes from repeatedly
> owning production systems, incidents, trade-offs, and other engineers' code. This track teaches the
> technical foundation expected in senior interviews; the final section explains how to turn it into
> senior-level evidence.

## Time

Assume 10–15 focused hours per week.

| Starting point | Core track | Core + senior-depth work |
|---|---:|---:|
| New to programming | 16–20 weeks | 24–30 weeks |
| Know basic Python | 10–12 weeks | 16–20 weeks |
| Experienced in another backend language | 6–8 weeks | 10–14 weeks |

Do not advance because a week ended. Advance when you pass that week's **gate** without following a
tutorial.

## Definition of done

You are ready to use Python/FastAPI in the main AI curriculum when you can:

- Build a typed Python package with clean modules, configuration, logging, and custom exceptions.
- Write unit, integration, and API tests with `pytest`.
- Design a versioned FastAPI API with validation, dependency injection, and consistent errors.
- Use PostgreSQL safely with transactions, migrations, indexes, and connection pooling.
- Explain when to use synchronous code, `async`/`await`, threads, processes, and a job queue.
- Stream model output without blocking the server or leaking work after client cancellation.
- Add authentication, authorization, tenant isolation, rate limits, timeouts, retries, and idempotency.
- Instrument requests with structured logs, metrics, traces, latency, and per-request AI cost.
- Run the service in Docker and through a CI pipeline.
- Explain every major design decision and one reasonable alternative.

---

## Setup — one day

Use a currently supported Python version; Python 3.12 is a good local default, while CI can also test
the oldest version your target jobs use.

Recommended tools:

- `uv` for environments, dependencies, and commands
- `pyproject.toml` for project configuration
- Ruff for formatting and linting
- mypy or pyright for static type checking
- pytest for tests
- Git with small, descriptive commits

Create one repository that grows throughout the track. Use this shape by Week 3:

```text
ai_backend/
├── pyproject.toml
├── src/ai_backend/
│   ├── api/
│   ├── core/
│   ├── domain/
│   ├── integrations/
│   ├── repositories/
│   └── services/
├── tests/
│   ├── unit/
│   └── integration/
└── README.md
```

**Gate:** From an empty directory, create an environment, install a dependency, run one module, run
one test, and make Ruff plus the type checker pass.

---

## Week 1 — Core Python

Learn:

- Values, variables, control flow, functions, and imports
- `list`, `tuple`, `dict`, `set`, comprehensions, and slicing
- Mutability, identity versus equality, and copying
- Iterables, iterators, generators, and lazy processing
- File and JSON handling
- Exceptions and useful error messages

Build: a command-line document inspector that reads `.txt` and `.json` files, normalizes their text,
and reports word, line, and character counts. Process files lazily rather than loading the entire
directory into memory.

**Gate:** Given an unfamiliar JSON file, write a function that validates its shape, handles malformed
input, and yields normalized records without searching for a complete solution.

## Week 2 — Data modeling and maintainable code

Learn:

- Functions as small contracts: inputs, outputs, side effects, and invariants
- Classes, composition, protocols/interfaces, and when a class is unnecessary
- Dataclasses, enums, Pydantic models, and validation
- Type hints, unions, generics, `Protocol`, and `TypedDict`
- Context managers and resource cleanup
- Dependency inversion for external services

Extend the document inspector with typed `Document`, `Chunk`, and `IngestionResult` models. Put file
loading behind a protocol so a fake loader can replace the real one during tests.

**Gate:** Add a second loader without changing the document-processing service. Explain why
composition is preferable to a large inheritance tree here.

## Week 3 — Packaging, configuration, and logging

Learn:

- `src` project layout and package imports
- Public versus internal interfaces
- Environment-based configuration with `pydantic-settings`
- Secrets versus normal configuration
- Standard logging and structured JSON logging
- Domain errors versus infrastructure errors
- Basic Git workflow and useful README documentation

Add development, test, and production settings. Log document id, duration, outcome, and error type,
but never raw document contents or secrets.

**Gate:** Run the same application in test and development modes without code changes, and prove a
secret is neither committed nor written to logs.

## Week 4 — Testing and code quality

Learn:

- Unit, integration, contract, and end-to-end tests
- Arrange–Act–Assert and parametrization
- Fixtures, fakes, mocks, and when not to mock
- Testing exceptions and boundary cases
- Coverage as a gap detector, not a target to game
- Ruff, static typing, pre-commit hooks, and CI

Test the document pipeline. Include empty files, Unicode, malformed JSON, duplicate documents, and a
simulated loader failure. Add a CI workflow that runs linting, typing, and tests.

**Gate:** Introduce a bug deliberately. A focused test must fail for the right reason, then pass after
the fix. The suite must not make real network calls.

---

## Week 5 — HTTP and FastAPI fundamentals

Learn:

- HTTP methods, status codes, headers, JSON, and content types
- REST resource design and API versioning
- FastAPI routes, request/response models, and OpenAPI
- Pydantic validation at the boundary
- Dependency injection
- Exception handlers and a consistent error envelope
- Application lifespan and health endpoints

Turn the document pipeline into an API:

```text
POST   /v1/documents
GET    /v1/documents/{document_id}
DELETE /v1/documents/{document_id}
GET    /health/live
GET    /health/ready
```

Return `201`, `404`, `409`, and `422` intentionally rather than returning `200` for everything.

**Gate:** A client can discover the contract from OpenAPI, invalid input cannot reach the service
layer, and API tests cover both success and failure responses.

## Week 6 — PostgreSQL and persistence

Learn:

- SQL fundamentals: joins, grouping, indexes, and query plans
- PostgreSQL transactions and constraints
- SQLAlchemy 2.x sessions and repositories
- Alembic migrations
- Connection pools
- The N+1 query problem
- Tenant-aware queries

Persist document metadata and ingestion status in PostgreSQL. Add a unique constraint that makes a
repeated upload detectable. Write migrations rather than creating tables at application startup.

**Gate:** Start from an empty database, run migrations, create/read/delete data through the API, and
show with a test that tenant A cannot access tenant B's document.

## Week 7 — Async programming and streaming

Learn:

- The event loop and cooperative concurrency
- Coroutines, tasks, cancellation, and async context managers
- Blocking I/O inside async routes
- `httpx.AsyncClient`
- Timeouts and bounded concurrency with semaphores
- Server-Sent Events (SSE) for token streaming
- The difference between concurrency and parallelism
- The Global Interpreter Lock (GIL), threads, and processes at decision-making depth

Add a fake LLM provider that can stream tokens, respond slowly, fail, or be cancelled. Stream its
output through FastAPI. Put a hard limit on concurrent provider calls.

**Gate:** Twenty slow fake-provider requests overlap instead of running serially, a disconnected
client cancels unnecessary work, and no blocking `time.sleep()` appears in async code.

## Week 8 — External services and resilience

Learn:

- Provider adapters and stable internal interfaces
- Connect/read/write/pool timeouts
- Retry only transient, idempotent operations
- Exponential backoff with jitter
- Circuit breakers and fallback behavior
- Idempotency keys
- Rate limiting and token/cost budgets
- Durable queues versus FastAPI `BackgroundTasks`

Wrap the fake provider and one real provider behind the same interface. Add timeout, retry, circuit
breaker, and fallback behavior. Move document ingestion to a worker/queue if it can outlive a request;
do not pretend an in-process background task is durable.

**Gate:** Force a 429, timeout, malformed response, and provider outage. Each failure must have a
bounded, tested outcome; none may create an infinite retry storm.

## Week 9 — Authentication, authorization, and API security

Learn:

- Authentication versus authorization
- JWT/OIDC validation at a practical level
- Scopes and role-based access control
- Deriving `user_id` and `tenant_id` from verified claims
- CORS, request-size limits, security headers, and safe output rendering
- Secret management and log redaction
- OWASP API basics and AI-specific cost abuse

Protect document routes. Never trust a tenant id supplied in the body or query string. Apply both a
request-rate limit and a token/cost budget.

**Gate:** Automated tests prove that a valid user can access their data, an unauthenticated request is
rejected, and a user cannot select another tenant by editing request data.

---

## Week 10 — Build an AI backend, not an API demo

Learn:

- Provider-neutral chat interfaces
- Prompt templates as versioned artifacts
- Structured model output validated with Pydantic
- Tool argument validation and allowlists
- Token counting and per-request cost
- Context-window budgeting
- Request cancellation and partial streaming failure
- Separating deterministic code from model behavior

Add:

```text
POST /v1/answers
POST /v1/answers:stream
```

The service should retrieve document context through a simple `retrieve(question) -> chunks`
interface, call the provider, validate citations, and refuse when no relevant context exists. It can
use a small in-memory retriever for now; Chapter 4 replaces it with a real RAG pipeline.

**Gate:** The API works with both a fake and real provider, structured output is validated, every
answer logs prompt version/tokens/cost, and tests remain deterministic with no paid calls.

## Week 11 — Observability and performance

Learn:

- Structured request logs and correlation ids
- Metrics: request rate, errors, duration, saturation, tokens, and cost
- OpenTelemetry traces and parent/child spans
- p50, p95, and p99 latency
- Profiling CPU and memory before optimizing
- Load testing with realistic traffic
- Database and HTTP pool sizing
- Backpressure and graceful degradation

Trace one answer across API → retrieval → provider → validation. Run a small load test and record
throughput, p95 latency, error rate, and cost. Fix one measured bottleneck and show before/after
numbers.

**Gate:** Given one slow request id, locate the slow component from its trace. Given a load-test
result, explain whether the bottleneck is CPU, database, provider concurrency, or an external rate
limit.

## Week 12 — Deployment and the final production exercise

Learn:

- Docker images, non-root users, and graceful shutdown
- Environment-specific configuration and secret injection
- CI stages: lint → type-check → test → build → deploy
- Readiness versus liveness
- Database migration safety
- Rolling release, canary, rollback, and backward compatibility
- Basic cloud deployment on one provider

Ship the accumulated service. Include:

- FastAPI and PostgreSQL
- Fake and real LLM-provider adapters
- Authentication and tenant isolation
- Non-blocking streaming
- Timeout, retry, circuit breaker, and fallback
- Durable ingestion or a written reason it is not required
- Unit, integration, API, and provider-contract tests
- Logs, metrics, traces, token usage, cost, and p95 latency
- Docker and CI
- Architecture diagram and design-decision log

**Gate:** Another developer can clone the project and run it from the README. Demonstrate one normal
request, one cross-tenant attack, one provider outage, one cancelled stream, and one rollback. Show
numbers rather than saying it is "fast" or "reliable."

---

## Senior-depth extension — repeat for 6–8 weeks

The core track proves you can build the service. Senior preparation means proving you can make and
defend production decisions. Add one item from each row:

| Area | Senior-depth exercise |
|---|---|
| Architecture | Split API, worker, database, cache, and provider boundaries; write why each boundary exists. |
| Data | Diagnose a slow query with `EXPLAIN`; add the correct index; show before/after latency. |
| Concurrency | Set an explicit capacity limit and backpressure policy; prove behavior under overload. |
| Reliability | Define an SLO and error budget; exercise timeout, 429, and hard-down incidents. |
| Security | Write a threat model; test tenant isolation, cost abuse, injection, and secret leakage. |
| Delivery | Add backward-compatible migrations, canary release, automatic checks, and rollback. |
| Leadership | Review another person's change, write a design document, and explain trade-offs without jargon. |

Then obtain external evidence through at least one of:

- Real users and production telemetry
- A meaningful open-source contribution
- Freelance/contract delivery with a real stakeholder
- Ownership of an AI feature in your current job
- A team project where another engineer reviews and changes your code

A solo project can demonstrate skill, but it cannot fully simulate production ownership or team
leadership.

---

## Interview lane — 30–45 minutes alongside the plan

Practice three times per week rather than cramming at the end.

### Python

Be able to explain and code with mutability, closures, decorators, generators, context managers,
typing, exceptions, object composition, memory references, the GIL, threads, processes, and
`asyncio`. Favor practical consequences over definitions.

### FastAPI/backend

Be ready to design an endpoint and discuss validation, dependency injection, transaction boundaries,
auth, pagination, idempotency, timeouts, streaming, cancellation, rate limits, queues, caching,
testing, observability, and deployment.

### SQL and coding

Practice joins, aggregation, window functions, indexes, and transactions. Solve basic-to-medium data
structure problems involving arrays, strings, dictionaries, stacks, queues, trees, and complexity.
AI roles still assess general engineering ability.

### Project defense

Prepare a ten-minute explanation of the final service:

1. User problem and constraints
2. Architecture and request flow
3. One important design decision
4. Quality, latency, reliability, and cost numbers
5. A failure you found and fixed
6. What you would change at ten times the traffic

---

## Weekly working rhythm

Use this simple loop:

1. **Learn:** read the official documentation and make a small isolated example.
2. **Build:** add the concept to the growing service.
3. **Break:** force invalid input, concurrency, provider, database, and auth failures.
4. **Test:** make the expected behavior permanent in the suite.
5. **Explain:** write a short design note and record the measured result.

Spend approximately 70% of the time building/debugging, 20% reading, and 10% explaining. Do not copy
a complete tutorial project—the struggle to connect the pieces is part of the training.

## What not to study yet

Do not delay the main AI curriculum for:

- Metaclasses, custom descriptors, or obscure language tricks
- Competitive-programming-level algorithms
- Every Python web framework
- Kubernetes before you can operate one Dockerized service
- Multiple ORMs, queue systems, or cloud providers
- Premature microservices

Learn these only when a real role or system creates the need.

## Primary resources

Prefer official documentation:

- [Python documentation](https://docs.python.org/3/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/)
- [SQLAlchemy 2.x](https://docs.sqlalchemy.org/en/20/)
- [Alembic](https://alembic.sqlalchemy.org/)
- [pytest](https://docs.pytest.org/)
- [HTTPX](https://www.python-httpx.org/)
- [Ruff](https://docs.astral.sh/ruff/)
- [uv](https://docs.astral.sh/uv/)
- [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/)

After passing Week 10, continue into [Chapter 2 — APIs & Integration](chapters/02-apis-and-integration.md)
and then the rest of the [AI Training Plan](training-plan.md). The same backend should grow into the
Chapter 4 RAG deliverable and, eventually, the Chapter 9 capstone rather than being abandoned as a
one-off exercise.
