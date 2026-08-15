# Python & FastAPI Mastery Plan for AI Engineers

A build-first prerequisite track for engineers who want to create production AI systems. It teaches
the Python and backend engineering behind LLM applications, retrieval-augmented generation (RAG),
agents, document processing, model-serving APIs, and AI platform services.

The target is not “I finished a Python course.” The target is:

> **I can design, build, test, deploy, observe, and defend a Python service that calls an AI model
> under real concurrency, cost, security, and failure constraints.**

> **Seniority warning:** no curriculum can turn a beginner into a senior engineer in twelve weeks.
> Seniority comes from repeated ownership of production systems, incidents, migrations, trade-offs,
> and team decisions. This track teaches the technical surface and decision-making habits expected in
> senior interviews. The [senior-depth extension](#senior-depth-extension-6-to-8-additional-weeks)
> explains how to produce stronger evidence after the core track.

---

## 1. Which AI roles this prepares you for

“AI role” is not one job. Use the right interpretation of this plan:

| Target role | How this plan fits | What else is required |
|---|---|---|
| Applied AI / LLM Engineer | Direct preparation; complete the full track | Main AI curriculum, two production-quality projects |
| AI Backend Engineer | Direct preparation; emphasize Weeks 5–12 | Distributed systems and one cloud platform |
| RAG / Agent Engineer | Direct preparation; emphasize async, retrieval APIs, eval, and safety | Chapters 4, 5, and 7 of this repository |
| ML Engineer | Strong serving/backend foundation | NumPy, Pandas, scikit-learn, PyTorch, training and experiment tracking |
| MLOps / AI Platform Engineer | Useful application foundation | Terraform, Kubernetes, CI/CD, model registry, GPU and platform operations |
| Data Scientist | Helpful for productionizing work | Statistics, experimentation, data analysis, and modeling depth |
| Applied Scientist / Research Engineer | Only a software foundation | Advanced mathematics, papers, training systems, and research evidence |

The core track is therefore optimized for an **engineering-first Applied AI role**, not for training a
foundation model from scratch.

## 2. Time and study routes

Assume 10–15 focused hours each week. The named “week” is a unit of work, not a deadline.

| Starting point | Recommended route | Core duration | Core + senior-depth |
|---|---|---:|---:|
| New to programming | Split Weeks 1–4 into two weeks each | 16–20 weeks | 24–30 weeks |
| Know Python syntax but have not built services | Follow all gates in order | 10–12 weeks | 16–20 weeks |
| Experienced in Java, Go, Node.js, C#, or another backend | Use gates as diagnostics; skip only what you can demonstrate | 6–8 weeks | 10–14 weeks |
| Already use Python/FastAPI professionally | Attempt milestone reviews and the capstone first | 3–5 weeks | 8–10 weeks |

If you can study only 5–7 hours per week, double the calendar duration. If you can study full-time, do
not compress the whole track below six weeks: debugging, forgetting, revisiting, and explaining are
part of learning.

### The skip rule

Do not skip a topic because it looks familiar. Skip it only if you can pass its **gate** from a blank
file, explain the trade-off aloud, and test the failure path without copying a complete solution.

## 3. The four levels of mastery

Use these levels to judge yourself honestly:

1. **Recall:** you can define the concept or recognize syntax.
2. **Implementation:** you can use it in a small isolated exercise.
3. **Production application:** you can use it with validation, tests, failures, security, and
   observability.
4. **Senior judgment:** you can choose it over alternatives, quantify the consequence, review another
   implementation, and change the design when constraints change.

Weeks 1–4 move from Levels 1 to 2. Weeks 5–12 target Level 3. The senior-depth extension starts Level
4. Watching videos mostly produces Level 1, so videos cannot be the majority of the work.

## 4. Definition of done

You are ready to use Python/FastAPI in the main AI curriculum when you can do all of the following:

### Python

- Build a typed Python package with intentional modules and stable interfaces.
- Model data with dataclasses, Pydantic models, enums, protocols, and ordinary classes appropriately.
- Explain mutability, references, iterators, generators, context managers, exceptions, and decorators
  through practical consequences.
- Choose synchronous code, `async`/`await`, threads, processes, or a job queue for a stated workload.
- Profile before optimizing and distinguish CPU, memory, database, and network bottlenecks.

### Backend and FastAPI

- Design a versioned HTTP API with validation, pagination, consistent errors, and OpenAPI docs.
- Use dependency injection without putting business logic into route functions.
- Use PostgreSQL with constraints, transactions, migrations, indexes, and bounded connection pools.
- Write unit, integration, API, and provider-contract tests with no accidental paid model calls.
- Implement streaming and cancellation without blocking the event loop.

### Production AI integration

- Hide model providers behind a stable internal interface.
- Validate structured outputs and tool arguments rather than trusting model-generated JSON.
- Add connect/read/write timeouts, bounded retries, a circuit breaker, and graceful fallback.
- Record prompt/model version, tokens, cost, latency, outcome, and trace id for each model call.
- Enforce authentication, tenant isolation, request limits, and token/cost budgets.
- Run the service through Docker and CI, then deploy it on one cloud platform.

### Communication

- Draw the request path and explain the purpose of each component.
- Defend every major design decision and name a reasonable rejected alternative.
- Report quality, latency, throughput, error rate, and cost with numbers rather than adjectives.
- Describe one failure you caused, how you diagnosed it, and how the test prevents recurrence.

---

## 5. How to work each week

Use approximately this 10–15 hour rhythm:

| Session | Time | Activity |
|---|---:|---|
| Concept lab | 2–3 h | Read official docs; create tiny examples; write predictions before running code |
| Focused drills | 2 h | Solve small problems without a tutorial |
| Main build | 4–6 h | Add the week's capability to the same growing service |
| Break and test | 2 h | Force malformed input, concurrency, provider, database, and security failures |
| Explain and review | 1–2 h | Update README/design log; answer review questions aloud; make a clean commit |

Spend roughly **70% building/debugging, 20% reading, and 10% explaining**. Keep one “failure log” with
four columns:

| Symptom | Root cause | How I found it | Permanent prevention |
|---|---|---|---|

A useful failure log is better interview evidence than a flawless tutorial repository.

---

# Core Track — 12 Units

## Setup — one or two days

### Goal

Create a repeatable environment so every later exercise is linted, typed, tested, and easy for
another developer to run.

Use a currently supported Python version. Python 3.12 is a reasonable local baseline for this track;
a real employer may require another supported version, so make that a project configuration choice,
not a hard-coded assumption.

### Recommended toolchain

- `uv` for Python versions, virtual environments, dependencies, and commands
- `pyproject.toml` as the central project configuration
- Ruff for formatting and linting
- mypy or pyright for static type checking
- pytest and pytest-asyncio for tests
- Git with small, descriptive commits
- Docker and Docker Compose for local dependencies

One possible start:

```bash
uv init --package ai-backend
cd ai-backend
uv add fastapi "uvicorn[standard]" pydantic-settings
uv add --dev pytest pytest-asyncio httpx ruff mypy
uv run ruff check .
uv run mypy src
uv run pytest
```

Do not memorize the commands. Understand what environment each command changes and where the
resulting dependency declaration is stored.

### Growing project structure

Use one project throughout the course so later concerns collide with earlier decisions:

```text
ai_backend/
├── pyproject.toml
├── .env.example
├── compose.yaml
├── Dockerfile
├── alembic.ini
├── migrations/
├── src/ai_backend/
│   ├── api/
│   │   ├── dependencies.py
│   │   ├── errors.py
│   │   └── routes/
│   ├── core/
│   │   ├── config.py
│   │   ├── logging.py
│   │   └── telemetry.py
│   ├── domain/
│   │   ├── documents.py
│   │   └── answers.py
│   ├── integrations/
│   │   ├── llm/
│   │   └── storage/
│   ├── repositories/
│   ├── services/
│   └── main.py
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── contract/
│   └── conftest.py
└── README.md
```

This is a starting boundary map, not a law. Do not create an empty file for every box on day one.
Add a boundary when real code earns it.

### Setup gate

From an empty directory, without copying an entire starter repository:

1. Create the package and environment.
2. Add one runtime and one development dependency.
3. Run a module through the package.
4. Write and run one test.
5. Make formatting, linting, and type checking pass.
6. Commit the result without `.env`, secrets, caches, or a virtual environment.

---

## Week 1 — Core Python and data processing

### Why an AI engineer needs it

AI applications spend a large amount of time transforming input: reading API payloads, normalizing
text, walking model responses, batching documents, and moving metadata between systems. Weakness with
Python collections and iteration turns simple pipelines into slow, memory-heavy code.

### Learn

- Values, names, assignment, truthiness, and control flow
- Function parameters, return values, keyword arguments, and scope
- `list`, `tuple`, `dict`, `set`, comprehensions, slicing, sorting, and unpacking
- Mutability, identity versus equality, shallow versus deep copies
- Strings, bytes, Unicode, file paths, and text encodings
- Iterables, iterators, generators, and lazy pipelines
- JSON and CSV at a practical level
- Exceptions, `try`/`except`/`else`/`finally`, and useful error messages

### Derive the important ideas

A Python variable is a name pointing to an object, not a box containing an independent copy. That is
why two names can observe the same mutated list and why mutable default arguments are dangerous.
A generator produces values on demand, which is why processing ten thousand documents does not have
to mean loading all ten thousand into memory.

### Focused drills

1. Count words case-insensitively and return the ten most frequent words with deterministic tie
   ordering.
2. Flatten a nested list first eagerly, then lazily with a generator.
3. Merge metadata dictionaries without mutating either input.
4. Read newline-delimited JSON and report malformed line numbers without discarding valid lines.
5. Write a batching generator: `batch(items, size) -> iterator[list[T]]`.
6. Reproduce the mutable-default-argument bug, explain it, and fix it.

### Main build

Build a command-line **document inspector** that:

- Accepts a file or directory path.
- Supports `.txt` and `.json` documents.
- Normalizes whitespace while preserving original text separately.
- Produces word, line, character, and approximate chunk counts.
- Yields one result at a time instead of loading a directory eagerly.
- Continues past a malformed file and returns a useful failure summary.

### Break it deliberately

Test empty files, Unicode text, a one-gigabyte-sized simulated stream, malformed JSON, missing paths,
permission errors, duplicate filenames, and a file that disappears after discovery.

### Review questions

1. When would a tuple be better than a list?
2. What is the practical difference between `is` and `==`?
3. Why can a generator be iterated only once?
4. When should an exception be caught, transformed, or allowed to propagate?
5. What data did your implementation hold in memory at peak usage?

### Gate

Given an unfamiliar JSON-lines file, write a typed function that validates record shape, handles
malformed input, and yields normalized records lazily. Explain the memory behavior and test at least
three failures without searching for a complete solution.

---

## Week 2 — Modeling data and designing maintainable Python

### Why an AI engineer needs it

An AI backend moves through several representations: untrusted request, validated request, domain
object, provider payload, raw model response, validated output, and database row. Treating all of
these as untyped dictionaries makes invalid states easy to create and bugs hard to locate.

### Learn

- Functions as contracts: inputs, outputs, side effects, preconditions, and invariants
- Modules, import boundaries, and avoiding circular imports
- Classes, constructors, properties, and ordinary methods
- Composition versus inheritance
- Dataclasses, enums, Pydantic models, and plain dictionaries
- Type hints, unions, type aliases, `TypedDict`, generics, and `Protocol`
- Context managers for deterministic cleanup
- Callable dependencies and dependency inversion
- Closures and decorators at practical depth

### Decision ladder for models

1. Use a **plain value or collection** when the shape is tiny and local.
2. Use a **`TypedDict`** when a dictionary shape must cross typed internal code but runtime
   validation is not needed.
3. Use a **dataclass** for an internal domain value with useful behavior.
4. Use a **Pydantic model** at an untrusted boundary where runtime parsing and validation matter.
5. Use a **normal class** when identity, lifecycle, and behavior matter more than data serialization.

Do not use Pydantic for every internal object merely because FastAPI uses it.

### Focused drills

1. Model `DocumentStatus` with an enum and reject impossible transitions.
2. Implement a context manager that measures elapsed time and always logs completion.
3. Define a `DocumentLoader` protocol and two implementations.
4. Create a generic `Page[T]` model for paginated results.
5. Write a decorator that records duration while preserving metadata and exceptions.
6. Refactor one long function into pure transformation functions plus one I/O coordinator.

### Main build

Extend the inspector with:

- `Document`, `Chunk`, `DocumentFailure`, and `IngestionResult` models.
- Stable ids separate from filenames.
- A `DocumentLoader` protocol.
- Text and JSON loader implementations.
- A chunking service that depends on the protocol, not concrete loaders.
- An explicit domain exception hierarchy.

A useful dependency boundary looks like this:

```python
from collections.abc import Iterable
from typing import Protocol

class DocumentLoader(Protocol):
    def load(self, source: str) -> Iterable["Document"]: ...

class IngestionService:
    def __init__(self, loader: DocumentLoader) -> None:
        self.loader = loader
```

The point is not the syntax. The point is that a fake loader can replace disk I/O in a unit test.

### Break it deliberately

Pass invalid status values, duplicate ids, an object with the wrong protocol behavior, partially
valid input, and a loader that fails halfway through iteration. Ensure already-produced records have
a defined outcome.

### Review questions

1. Which models belong at the API boundary and which belong in the domain?
2. Why is structural typing useful for provider adapters?
3. What behavior would justify a class instead of a function?
4. When is inheritance the correct choice?
5. Which invalid states can your model no longer represent?

### Gate

Add a third loader without changing the ingestion service. Replace it with a fake in a unit test.
Explain why composition is preferable here and identify one case where inheritance would still make
sense.

---

## Week 3 — Packaging, configuration, logging, and resources

### Why an AI engineer needs it

A model demo often assumes one machine, one key, and one developer. A service has development, test,
staging, and production environments; provider secrets; database pools; HTTP clients; and logs that
must help without leaking customer prompts.

### Learn

- `src` layout, package imports, `__init__.py`, and public interfaces
- Runtime dependencies versus development dependencies
- Environment-based configuration with `pydantic-settings`
- Secrets versus ordinary configuration
- Resource creation during FastAPI lifespan rather than at import time
- Standard logging, structured logging, log levels, and correlation fields
- Domain errors versus infrastructure errors
- Context managers and cleanup for files, clients, and pools
- README setup instructions and an `.env.example`

### Focused drills

1. Load settings from environment variables and reject missing production secrets.
2. Make test settings deterministic without editing application code.
3. Log a nested exception while preserving its original cause with `raise ... from ...`.
4. Add a redaction filter for keys such as `authorization`, `api_key`, and `token`.
5. Demonstrate why opening a network client at module import time is hard to test.

### Main build

Create configuration for development, test, and production. Add structured events for:

- ingestion started/completed/failed
- document id and tenant id
- duration and result count
- error category, not only an unstructured message
- correlation/request id when available

Never log raw documents, API keys, access tokens, full prompts, or provider responses by default.

### Break it deliberately

Start with a missing key, malformed database URL, invalid log level, unwritable path, and a secret
embedded in an exception message. Verify startup fails early when it should and cleanup still runs.

### Review questions

1. Why should configuration be loaded once but not hidden in a global import side effect?
2. Which fields help diagnose an incident without exposing user content?
3. What is the difference between a domain error and a provider timeout?
4. Which resources need application-lifespan cleanup?

### Gate

Run identical application code in test and development modes using configuration only. Prove through
a test that a representative secret is not committed, returned to a client, or written to logs.

---

## Week 4 — Testing, typing, and code quality

### Why an AI engineer needs it

LLM behavior is probabilistic, but most surrounding code is deterministic. Parsing, authorization,
SQL queries, token budgets, tool validation, retries, and error mapping should be tested normally.
Calling every test an “AI eval” hides preventable software bugs.

### Learn

- Unit, integration, contract, API, and end-to-end test boundaries
- Arrange–Act–Assert and Given–When–Then
- Fixtures, factories, parametrization, fakes, stubs, spies, and mocks
- Mocking at the boundary you own
- Testing expected exceptions and negative paths
- Property-based testing awareness
- Static typing as an executable design check
- Coverage as a gap detector, not a percentage game
- CI checks and pre-commit automation

### The testing pyramid for this project

| Layer | Example | External systems? | Speed |
|---|---|---|---|
| Unit | chunking and token-budget functions | None | Milliseconds |
| Integration | repository against temporary PostgreSQL | Real database | Seconds |
| API | request validation and status mapping | App with controlled dependencies | Seconds |
| Contract | provider response parser against saved fixtures | No live paid call by default | Seconds |
| End-to-end | deployed request through real dependencies | Yes | Slow; small suite |
| AI evaluation | answer quality over a permanent dataset | Usually model calls | Slow and potentially paid |

### Focused drills

1. Parametrize empty, Unicode, oversized, and malformed documents.
2. Replace the loader with a deterministic fake rather than mocking every method call.
3. Test that an exception preserves its cause and maps to the intended public error.
4. Make one type error fail CI.
5. Write a test that would catch a tenant filter being accidentally removed.
6. Save a representative provider response as a redacted contract fixture.

### Main build

Build a useful suite for the document pipeline and add CI stages:

```text
format check → lint → type-check → unit tests → integration tests
```

The suite must not call a paid provider or a developer's local database accidentally.

### Break it deliberately

Introduce a boundary bug, a mutation bug, a missing tenant filter, and an invalid return type one at a
time. Confirm a focused check fails for the correct reason before fixing it.

### Review questions

1. Why is an in-memory SQLite test not always a valid substitute for PostgreSQL?
2. What behavior belongs in a provider contract test?
3. When does mocking make a test less trustworthy?
4. Why does 100% line coverage not imply correct behavior?
5. Which tests should block a pull request?

### Gate and Milestone 1

From a clean clone, one command must install the project and another must run all local checks. The
pipeline must have typed interfaces, deterministic tests, documented setup, and no live network call.
Give a five-minute explanation of its architecture without opening the code.

---

## Week 5 — HTTP and FastAPI fundamentals

### Why an AI engineer needs it

FastAPI is not the architecture; it is the delivery boundary. A production route must translate an
untrusted HTTP request into a validated application command and translate the result into a stable
HTTP response. Putting model calls, SQL, and policy logic directly in a route makes all three harder
to test and change.

### Learn

- Request/response anatomy: method, path, query, headers, body, status, and content type
- HTTP semantics: safe methods, idempotency, caching, and conditional requests
- REST resource design and practical API versioning
- FastAPI routers, request/response models, dependencies, and OpenAPI
- Pydantic field and model validation
- Consistent error envelopes and exception handlers
- Middleware versus dependencies
- Application lifespan, liveness, and readiness
- Pagination and request-size limits

### First API contract

```text
POST   /v1/documents
GET    /v1/documents?cursor=...&limit=...
GET    /v1/documents/{document_id}
DELETE /v1/documents/{document_id}
GET    /health/live
GET    /health/ready
```

Use status codes intentionally:

- `201 Created` after successful creation
- `202 Accepted` when durable work continues asynchronously
- `204 No Content` for a successful deletion without a body
- `400 Bad Request` for a semantically invalid request not covered by field parsing
- `401 Unauthorized` when authentication is absent/invalid
- `403 Forbidden` when identity is valid but not allowed
- `404 Not Found` without leaking whether another tenant owns the resource
- `409 Conflict` for a duplicate/idempotency conflict
- `422 Unprocessable Content` for validation failure
- `429 Too Many Requests` for an enforced limit

### Keep routes thin

```python
@router.post("/documents", response_model=DocumentResponse, status_code=201)
async def create_document(
    request: CreateDocumentRequest,
    service: DocumentService = Depends(get_document_service),
) -> DocumentResponse:
    result = await service.create(request.to_command())
    return DocumentResponse.from_result(result)
```

The route owns HTTP translation. The service owns the use case. The repository owns persistence.

### Focused drills

1. Design an error envelope with `code`, `message`, `request_id`, and optional safe details.
2. Add cursor-based pagination and reject unreasonable limits.
3. Map a domain duplicate error to `409` in one centralized place.
4. Compare a middleware with a dependency for request ids and authentication.
5. Generate OpenAPI and use it to make a request without reading route code.

### Main build

Expose the document pipeline through FastAPI. Add API tests for successful creation, invalid input,
duplicate content, not found, pagination, oversized content, and dependency failure.

### Break it deliberately

Send the wrong content type, extra fields, missing fields, enormous input, duplicate idempotency key,
invalid cursor, and unexpected service exception. Ensure internal exception text never becomes a
public response.

### Review questions

1. Why is `async def` not automatically faster?
2. What belongs in a dependency rather than middleware?
3. When should creation return `201` versus `202`?
4. Why should response models be explicit even if the service already returns a dictionary?
5. Which API changes are backward incompatible?

### Gate

A client can discover the contract from OpenAPI. Invalid input cannot reach the service layer. Routes
contain no SQL or provider SDK calls. API tests cover every promised status code.

---

## Week 6 — PostgreSQL, SQLAlchemy, and data correctness

### Why an AI engineer needs it

AI services still depend on ordinary data correctness. A perfect model cannot compensate for a
missing tenant filter, duplicated job, stale status transition, exhausted pool, or slow unindexed
query.

### Learn

- SQL selection, joins, aggregation, ordering, subqueries, and window functions
- Primary, foreign, unique, and check constraints
- Transactions, isolation at practical depth, and rollback
- Indexes and `EXPLAIN`
- SQLAlchemy 2.x models, sessions, repositories, and explicit queries
- Async database access and connection pools
- Alembic migrations and migration history
- N+1 queries
- Optimistic concurrency awareness
- Soft deletion versus hard deletion

### Data model

Start with:

```text
tenants(id, name, created_at)
documents(id, tenant_id, content_hash, status, created_at, updated_at)
ingestion_jobs(id, tenant_id, document_id, status, attempt, error_code, created_at)
```

Enforce invariants in the database as well as Python. For example, a unique key on
`(tenant_id, content_hash)` prevents duplicate content within a tenant under concurrent requests.

### Focused drills

1. Write SQL that reports document count and failed jobs per tenant.
2. Add a check constraint for allowed job state.
3. Reproduce a transaction rollback.
4. Compare a query before and after an index using `EXPLAIN`.
5. Trigger and fix an N+1 query.
6. Write a repository method where tenant scope is mandatory, not optional.

### Main build

Persist documents and jobs in PostgreSQL. Add migrations, repository integration tests, transactions,
and a tenant-scoped unique constraint. Configure bounded pools and close them during application
shutdown.

### Break it deliberately

Run two duplicate creates concurrently, kill a transaction midway, remove an index during a load
test, exhaust a tiny pool, and attempt cross-tenant access. Record which failures Python catches and
which invariants PostgreSQL guarantees.

### Review questions

1. Why is “check then insert” unsafe without a constraint or lock?
2. What should be inside one transaction?
3. Why can a large pool make database performance worse?
4. When does a repository abstraction help, and when does it hide useful SQL?
5. How will a deletion affect chunks, logs, cache, and backups later?

### Gate and Milestone 2

From an empty database, migrations create the schema. API operations persist correctly. Two
concurrent duplicate writes produce one defined success and one defined conflict. An automated test
proves tenant A cannot read, update, or delete tenant B's data.

---

## Week 7 — `asyncio`, concurrency, streaming, and cancellation

### Why an AI engineer needs it

Model and embedding calls are dominated by network waiting. A server that waits efficiently can
serve many requests; a server that blocks its event loop turns one slow provider call into latency
for unrelated users. Streaming introduces another lifecycle: the client can disconnect while work is
still running.

### Learn

- Event loop and cooperative scheduling
- Coroutines, tasks, task groups, and async context managers
- Blocking I/O inside async code
- `httpx.AsyncClient` lifecycle and connection reuse
- Connect, read, write, and pool timeouts
- Bounded concurrency with semaphores
- Cancellation and cleanup
- Server-Sent Events (SSE)
- Concurrency versus parallelism
- Global Interpreter Lock (GIL), threads, and processes at decision depth

### Decision table

| Work | Default |
|---|---|
| Waiting for an async HTTP/database client | `asyncio` |
| Calling a blocking library briefly | Thread pool, with a bound |
| Heavy CPU parsing or OCR | Process pool or separate worker |
| Long, retryable work that must survive an API restart | Durable queue + worker |
| Low-volume operation that may safely die with the process | In-process background task, explicitly accepted |

### Focused drills

1. Run ten simulated one-second I/O calls sequentially and concurrently; measure both.
2. Accidentally use `time.sleep()` in an async route, observe the effect, then fix it.
3. Limit twenty tasks to four concurrent provider calls.
4. Cancel a task and prove its resource cleanup executes.
5. Stream five SSE events and include a terminal event.
6. Handle a client disconnect without continuing an expensive fake generation.

### Main build

Add a fake LLM provider that can:

- Return a complete response.
- Yield tokens with configurable delay.
- Raise a 429, timeout, malformed-response error, or hard-down error.
- Observe cancellation.

Expose a streaming endpoint. Reuse one correctly-scoped HTTP client rather than constructing a new
client per token or request.

### Break it deliberately

Disconnect the client mid-stream, block the event loop, open too many tasks, cancel during cleanup,
and fail after partial output. Define whether the client receives an error event, truncated stream,
or closed connection—do not leave it accidental.

### Review questions

1. Why does `asyncio.gather()` not make CPU work parallel?
2. What happens if every incoming request creates twenty unbounded tasks?
3. Can a streamed response be safely retried after tokens reach the client?
4. Which cleanup must happen on cancellation?
5. Why should an `AsyncClient` usually be reused?

### Gate

Twenty slow fake-provider calls overlap under a stated concurrency limit. A disconnected client stops
unneeded work. The service shuts down cleanly with no unclosed-client warnings, and no blocking
`time.sleep()` or synchronous network SDK call runs on the event loop.

---

## Week 8 — External providers, retries, idempotency, and queues

### Why an AI engineer needs it

A provider is not a function call; it is an unreliable remote dependency with quotas, ambiguous
timeouts, changing schemas, and cost. Reliability controls must match the failure rather than blindly
retrying everything.

### Learn

- Adapter pattern and stable internal provider interfaces
- Typed error taxonomy: rate limit, timeout, authentication, bad request, malformed response, outage
- Timeouts per phase
- Exponential backoff with jitter
- Retry eligibility and retry budgets
- Idempotency keys for mutating operations
- Circuit breaker states: closed, open, half-open
- Provider fallback and capability differences
- Durable job queues, acknowledgement, visibility timeout, and dead-letter queues
- Backpressure and overload rejection

### Provider boundary

```python
from collections.abc import AsyncIterator
from typing import Protocol

class ChatProvider(Protocol):
    async def complete(self, request: "ChatRequest") -> "ChatResult": ...
    def stream(self, request: "ChatRequest") -> AsyncIterator["ChatEvent"]: ...
```

Keep provider SDK objects outside the domain. Translate them into your own request, result, usage,
and error types at the adapter boundary.

### Retry decision ladder

1. Is the operation safe/idempotent? If not, require an idempotency mechanism or do not retry.
2. Is the error transient (`429`, selected `5xx`, connect timeout)? If not, fail immediately.
3. Has partial output or an external action already occurred? If yes, do not replay blindly.
4. Is the total deadline still large enough? If not, fail before starting a doomed retry.
5. Apply bounded attempts, exponential backoff, jitter, and telemetry.

### Focused drills

1. Classify ten representative HTTP/provider failures as retryable or terminal.
2. Add a total deadline that bounds all attempts, not only each attempt.
3. Implement/test a simple circuit breaker around the fake provider.
4. Submit the same idempotency key concurrently and prove one operation is created.
5. Move ingestion to a worker and recover a job after the worker dies mid-process.
6. Route poison messages to a dead-letter state after bounded attempts.

### Main build

Wrap a fake and one real model provider behind the same interface. Add timeouts, retry, circuit
breaker, and a limited fallback. Run document ingestion through a worker if the job must survive API
restart. Record attempt count and terminal error category.

### Break it deliberately

Force a 429, connect timeout, read timeout, malformed body, authentication failure, provider outage,
worker crash, duplicate delivery, and poison job. Verify none produces an infinite retry or duplicate
external action.

### Review questions

1. Why is retrying a timeout sometimes dangerous?
2. What problem does jitter solve?
3. What does a circuit breaker protect that retries do not?
4. When should fallback return a degraded response instead of pretending equivalence?
5. Why is FastAPI `BackgroundTasks` not a durable queue?

### Gate

Every forced provider and worker failure has a bounded, tested outcome. Logs/traces show attempts and
final category. A repeated idempotency key cannot create duplicate work, and the service remains
responsive while the provider is hard down.

---

## Week 9 — Authentication, authorization, multi-tenancy, and API security

### Why an AI engineer needs it

AI systems amplify ordinary API failures: one missing tenant filter can send another customer's
private document to a model, and one unlimited endpoint can turn a small denial-of-service attack
into a large provider bill.

### Learn

- Authentication versus authorization
- OAuth2/OIDC and JWT validation at implementation depth
- Issuer, audience, signature, expiry, and scopes
- Role-based and resource-based authorization
- Deriving `user_id` and `tenant_id` from verified claims
- CORS, request limits, security headers, and safe output rendering
- Secret storage and log redaction
- Request-rate versus token/cost limits
- OWASP API risks and AI-specific abuse
- Audit events without logging sensitive content

Do not build a production identity provider or implement cryptography yourself. Validate tokens from
a trusted identity system and make authorization decisions in your application.

### Focused drills

1. Distinguish `401`, `403`, and tenant-safe `404` cases.
2. Reject a token with wrong issuer, wrong audience, expired timestamp, and invalid signature.
3. Derive tenant scope only from verified claims.
4. Apply a cheap request limit before parsing expensive content.
5. Apply a token/cost budget before the model call.
6. Redact authorization headers and provider keys from errors and traces.

### Main build

Protect document and answer routes. Introduce a `RequestIdentity` dependency created from verified
claims. Pass its tenant scope through the service to every repository query. Add per-user request and
cost limits plus audit events for privileged operations.

### Break it deliberately

Edit a body-supplied tenant id, use another tenant's resource id, replay an expired token, send a huge
body, request excessive output tokens, cause an exception containing a secret, and render model
output containing HTML/script content.

### Review questions

1. Why is a body-supplied `tenant_id` unsafe even with a SQL filter?
2. Which limit protects CPU, which protects provider spend, and which protects storage?
3. What belongs in an audit event versus an application debug log?
4. Why might returning `403` leak that another tenant's document exists?
5. Which security checks should become permanent regression tests?

### Gate and Milestone 3

Tests prove valid access, missing/invalid authentication, insufficient scope, cross-tenant access,
cost abuse, oversized input, and secret redaction. Tenant A cannot infer or retrieve tenant B's data
by editing any request parameter.

---

## Week 10 — AI integration as an application subsystem

### Why an AI engineer needs it

A production AI backend needs more than `client.chat(...)`. It needs provider independence,
versioned prompts, validated outputs, context budgets, refusal behavior, token/cost accounting, and a
clear boundary between deterministic logic and model judgment.

### Learn

- Provider-neutral chat and embedding interfaces
- Prompt templates as versioned deployable artifacts
- Structured output and Pydantic validation
- Tool/function argument validation and allowlists
- Input/output token counting and cost calculation
- Context-window budgeting
- Model capability, quality, latency, and cost routing
- Deterministic tests versus model evaluations
- Streaming error and cancellation behavior
- Refusal when required evidence is absent

### Answer API

```text
POST /v1/answers
POST /v1/answers:stream
GET  /v1/answer-jobs/{job_id}      # only if asynchronous jobs are justified
```

The request path should be visible:

```text
HTTP validation
  → authenticated identity and limits
  → retrieve(question, tenant_id)
  → context-budget assembly
  → provider adapter
  → structured-output validation
  → citation/refusal policy
  → response + usage/cost telemetry
```

### Focused drills

1. Parse malformed “JSON” from the fake provider and return a controlled internal failure.
2. Reject a tool argument containing an unapproved path, URL, or tenant scope.
3. Build context until a token budget is reached; report what was omitted.
4. Calculate per-call cost from input/output usage and a versioned price table.
5. Switch fake providers through configuration without changing the answer service.
6. Create a test that proves no relevant chunks means refusal, not unsupported generation.

### Main build

Use a simple `retrieve(question, tenant_id) -> chunks` interface. An in-memory retriever is sufficient
here; [Chapter 4](chapters/04-rag.md) later replaces it with a real RAG pipeline. Call the model only
after assembling bounded context. Validate answer/citation output and refuse when evidence is absent.

Every answer event should record:

- request, tenant, trace, prompt, and model version identifiers
- retrieval result count
- input/output tokens
- estimated cost
- latency and outcome category
- refusal and fallback flags

Do not record raw private content merely because logging it is convenient.

### Break it deliberately

Return malformed output, nonexistent citations, unsupported tool arguments, an over-budget prompt,
provider partial stream, missing usage fields, context with an injection attempt, and a question with
no supporting document.

### Review questions

1. Why should a provider SDK response not leak through the service interface?
2. Which changes require prompt-version increments?
3. How do deterministic tests differ from an answer-quality eval?
4. Why can structured output still be semantically wrong after schema validation?
5. What is the contract when fallback uses a weaker model?

### Gate

The same service runs against fake and real providers. Tests make no paid calls. Output and tool
arguments are validated. Unsupported questions refuse. Every real call has bounded context and
usage/cost telemetry.

---

## Week 11 — Observability, performance, and load behavior

### Why an AI engineer needs it

“Slow” is not a diagnosis. An answer can wait in an API queue, database pool, retriever, provider rate
limit, first-token generation, output stream, or validator. Senior engineers make the path observable
before guessing.

### Learn

- Structured logs and correlation/request ids
- Metrics: rate, errors, duration, and saturation
- AI metrics: tokens, cost, time to first token, refusal, fallback, and quality signal
- OpenTelemetry traces and parent/child spans
- p50, p95, and p99 latency
- CPU and memory profiling
- Load-test traffic models
- HTTP/database pool sizing
- Backpressure, queues, and graceful degradation
- Cardinality control in metric labels

### Minimum trace

```text
POST /v1/answers                    1.82 s
├── auth + limits                   0.01 s
├── retrieve                        0.11 s
│   └── postgres/vector query       0.08 s
├── assemble_context                0.01 s
├── llm.complete                    1.61 s
└── validate + persist              0.08 s
```

A trace explains one request. Metrics reveal a population trend. Logs preserve discrete events. You
usually need all three.

### Focused drills

1. Propagate one request id through logs and child spans.
2. Add time-to-first-token separately from total streaming duration.
3. Prevent `user_id`, question, and document id from becoming unbounded metric labels.
4. Run constant-rate and burst load tests; compare their behavior.
5. Profile one CPU-heavy parser and one slow SQL query.
6. Reduce one measured bottleneck and preserve before/after results.

### Main build

Instrument API → repository/retrieval → provider → validation. Add a small dashboard or documented
query set for request rate, error rate, p95 latency, provider 429s, token usage, cost, and pool
saturation. Run a realistic load test with a fake provider so cost is controlled.

### Break it deliberately

Use a slow database, exhausted pool, provider concurrency limit, CPU-heavy parser, high-cardinality
metric, and traffic burst. Observe how each appears differently.

### Review questions

1. When is p95 more useful than an average?
2. Why must model time and retrieval time have separate spans?
3. What is metric-cardinality explosion?
4. How does a semaphore create backpressure, and where does waiting occur?
5. What result proves an optimization helped rather than moved the bottleneck?

### Gate

Given a slow request id, find the slow component from its trace. Given a load-test report, identify
whether capacity is constrained by CPU, database pool, provider concurrency, or rate limit. Show one
before/after improvement with throughput, p95, error rate, and resource cost.

---

## Week 12 — Containers, CI/CD, cloud deployment, and operations

### Why an AI engineer needs it

A service that runs only from a developer terminal is a prototype. Production readiness includes
repeatable images, non-root execution, secret injection, health checks, migrations, graceful
shutdown, safe rollout, and rollback.

### Learn

- Docker image layers, dependency caching, small runtime images, and non-root users
- Environment configuration and external secret injection
- Liveness versus readiness checks
- Graceful shutdown of streams, tasks, clients, and pools
- CI stages: check → test → build → scan → deploy
- Migration compatibility during rolling deployment
- Rolling, blue/green, canary, and shadow release concepts
- Rollback of code, configuration, prompt, and model version
- Basic deployment to one cloud platform

### Focused drills

1. Build the image twice and inspect layer caching.
2. Run as a non-root user with a read-only filesystem where practical.
3. Send termination during an active request and observe cleanup.
4. Make readiness fail when the database is unavailable without failing liveness immediately.
5. Design an expand/migrate/contract database change compatible with two application versions.
6. Roll a prompt version back independently from application code.

### Main build

Deploy the accumulated service. Keep cloud scope modest: one container service, one managed
PostgreSQL database, one secret store, central logs, and a basic alert are more valuable than a large
unused platform diagram.

### Break it deliberately

Deploy an incompatible environment value, unavailable database, failed migration, hard-down
provider, termination during stream, and bad prompt version. Exercise rollback rather than merely
describing it.

### Review questions

1. Why should liveness not fail because one downstream dependency is briefly unavailable?
2. What work must finish or be abandoned during graceful shutdown?
3. Which migrations are unsafe in a rolling release?
4. What artifacts need independent versions?
5. What evidence shows the deployed service matches the tested image?

### Gate and Milestone 4

Another developer can clone and run the service from the README. CI produces the deployable image.
The deployed service has central logs, health checks, a defined rollback, and no baked-in secrets.
Demonstrate one normal request, one cross-tenant attempt, one provider outage, one cancelled stream,
and one rollback.

---

# Final Production Exercise

## Product brief

Ship a small **multi-tenant document answer service**. A user uploads a document and asks questions.
The service answers only from available document context and includes citations; otherwise it refuses.
A fake provider keeps tests deterministic, while one real provider proves integration.

This is intentionally smaller than the repository's final AI capstone. Its purpose is to prove Python
and FastAPI engineering before advanced RAG complexity is added.

## Required architecture

```text
Client
  → FastAPI boundary
  → authentication + request/cost limits
  → document/answer application services
  → PostgreSQL repository
  → ingestion worker (if work must survive request/process death)
  → retrieval interface
  → provider adapter
  → output/citation validator
  → logs + metrics + traces
```

## Required API behavior

- Create/list/read/delete a document.
- Submit and inspect durable ingestion if ingestion is asynchronous.
- Ask synchronously and through SSE streaming.
- Refuse unsupported questions.
- Never expose another tenant's resources.
- Return a stable public error envelope.
- Expose liveness and readiness.

## Required test evidence

| Test | Minimum proof |
|---|---|
| Unit | parsing, chunking, budgeting, pricing, validation, retry decisions |
| Repository integration | migrations, transactions, constraints, tenant scope |
| API | validation and every promised status code |
| Provider contract | saved/redacted representative responses and malformed variants |
| Concurrency | bounded overlap and duplicate-idempotency request |
| Security | invalid token, scope failure, cross-tenant attempt, secret redaction, cost abuse |
| Resilience | 429, timeout, malformed response, outage, worker crash |
| Streaming | cancellation and partial failure |
| Operational | health behavior, graceful shutdown, migration, rollback |

## Required numbers

Record a reproducible baseline and final result for:

- request throughput under stated hardware and fake-provider delay
- p50 and p95 latency
- time to first streamed token
- error rate under normal and forced-failure traffic
- maximum provider concurrency
- database/HTTP pool limits
- input/output tokens and estimated cost for one representative real request

Numbers without test conditions are not meaningful. Include traffic shape, duration, concurrency,
hardware/container limits, provider mode, and dataset size.

## Design-decision log

Write at least eight decisions using:

| Decision | Chosen option | Build consequence | Rejected option | Trigger to reconsider |
|---|---|---|---|---|

Include boundaries, sync versus async, worker durability, database constraints, provider abstraction,
retry policy, tenant isolation, observability, and deployment strategy.

## Definition of done

- [ ] Clean clone works from documented commands.
- [ ] Formatting, linting, typing, tests, and image build run in CI.
- [ ] Database starts from migrations, not ad-hoc table creation.
- [ ] Routes contain no raw SQL or direct provider SDK calls.
- [ ] Authentication and tenant isolation have negative tests.
- [ ] Async code has bounded concurrency and cancellation behavior.
- [ ] Provider failures have bounded retry/fallback outcomes.
- [ ] Paid calls are impossible in the default test suite.
- [ ] Logs, metrics, and traces diagnose one request end to end.
- [ ] Token usage, cost, and p95 latency are reported.
- [ ] Docker image runs as non-root and contains no secret.
- [ ] A deployed version and rollback have been exercised.
- [ ] README includes architecture, decisions, numbers, limitations, and a short demo.

---

# Senior-Depth Extension: 6 to 8 Additional Weeks

The core exercise proves implementation. The extension changes constraints and asks you to defend the
system rather than merely add more libraries.

## Extension 1 — Architecture under change

- Write a short design document for ten times the traffic and ten times the corpus.
- Identify which boundaries remain one deployable unit and which genuinely need separation.
- Add a second provider with different capabilities without leaking provider conditionals everywhere.
- Add a second document-processing path without duplicating the workflow.
- Draw data ownership and failure boundaries.

**Evidence:** a reviewed design with alternatives, risks, migration sequence, and rollback—not a
microservices diagram created without need.

## Extension 2 — Data and performance

- Diagnose slow queries with `EXPLAIN (ANALYZE, BUFFERS)` on safe test data.
- Tune the correct index and show write/read trade-offs.
- Set pool sizes from measured concurrency rather than defaults.
- Profile CPU and memory for document processing.
- Add caching only after naming invalidation, isolation, and staleness behavior.

**Evidence:** reproducible before/after numbers and an explanation of what became the next bottleneck.

## Extension 3 — Reliability and SLOs

- Define quality, latency, availability, and cost service-level indicators (SLIs).
- Set realistic service-level objectives (SLOs) and an error budget.
- Add deadline propagation across retries and downstream calls.
- Run timeout, 429, hard-down, worker-crash, and database-unavailable exercises.
- Write one incident report with timeline, impact, root cause, contributing factors, and actions.

**Evidence:** an alert tied to user impact and a tested runbook, not an alert for every exception.

## Extension 4 — Security and privacy

- Write a threat model covering assets, actors, entry points, trust boundaries, and abuse cases.
- Add prompt-injection and tool-argument security regression tests.
- Prove tenant isolation at API, repository, cache, job, and retrieval boundaries.
- Define retention and deletion fan-out across primary data, chunks, cache, logs, and backups.
- Review dependency and container vulnerabilities.

**Evidence:** a control map tied to named risks and one documented residual risk.

## Extension 5 — Delivery and platform operations

- Add backward-compatible schema and API migrations.
- Automate canary or shadow verification.
- Version code, prompt, model, configuration schema, and evaluation dataset.
- Add infrastructure as code for the minimal deployment.
- Exercise rollback while old and new requests are active.

**Evidence:** a recorded release and rollback with gates, observed metrics, and no manual secret copy.

## Extension 6 — Leadership and external evidence

- Review another engineer's pull request constructively.
- Ask another engineer to review and change your design.
- Write a one-page decision for technical and non-technical readers.
- Triage a deliberately vague product requirement into measurable acceptance criteria.
- Mentor someone through one bug without taking over their keyboard.

Then obtain at least one form of external evidence:

- Real users and production telemetry
- A meaningful open-source contribution
- Freelance/contract delivery to a real stakeholder
- Ownership of an AI feature in your current role
- A team project where other engineers operate and modify your code

A solo repository can demonstrate technical skill, but it cannot fully prove production ownership or
team leadership. Do not claim senior experience solely from completing this extension.

---

# Optional ML/Model-Serving Branch — 4 Additional Weeks

Complete this branch if target descriptions say **ML Engineer**, **model serving**, **PyTorch**, or
**Hugging Face**, rather than only Applied AI/LLM Engineer.

## ML Week 1 — Numerical and tabular Python

- NumPy arrays, shapes, dtypes, broadcasting, vectorization, and memory behavior
- Pandas indexing, joins, group operations, missing data, and avoiding accidental copies
- scikit-learn pipelines and preprocessing
- Train/validation/test split and leakage

**Deliverable:** a reproducible classification pipeline with typed loading, validation, baseline
metrics, and tests for data assumptions.

## ML Week 2 — PyTorch fundamentals

- Tensors, devices, datasets, data loaders, modules, losses, optimizers, and checkpoints
- Training versus evaluation mode
- Batching, reproducibility, and basic GPU memory awareness
- Saving model weights plus preprocessing/configuration metadata

**Deliverable:** train a small model and explain every artifact needed to reproduce inference.

## ML Week 3 — Model-serving API

- Load model artifacts once during lifespan
- Batch and validate inference requests
- CPU versus GPU execution
- Dynamic batching awareness
- Model warm-up, readiness, and version routing
- Latency and throughput benchmarks

**Deliverable:** serve two model versions through FastAPI with health checks, metrics, and a safe
rollback.

## ML Week 4 — Experiment and model lifecycle

- Experiment tracking and model registry concepts
- Dataset/model lineage
- Offline evaluation gates
- Shadow/canary release
- Input and output drift signals
- Retraining trigger versus automatic retraining

**Deliverable:** move one version from experiment to registered artifact to shadow deployment to
promotion or rejection using recorded evidence.

---

# Interview Preparation Lane

Practice 30–45 minutes three times per week instead of cramming after the project.

## Python coding and explanation

Be able to explain and demonstrate:

- references, mutability, copying, hashing, and mutable defaults
- list/dict/set complexity and choosing the right collection
- iterables, iterators, generators, and comprehensions
- closures, decorators, context managers, and descriptors at basic practical depth
- dataclasses, Pydantic, protocols, composition, and dependency inversion
- exception chaining and cleanup
- type narrowing and generic interfaces
- GIL, threads, processes, and `asyncio`
- memory and CPU profiling

Example prompts:

1. Build a memory-bounded batching iterator.
2. Add a TTL cache and discuss concurrency and invalidation.
3. Parse a stream of provider events into complete tool calls.
4. Diagnose why a supposedly async service handles requests serially.
5. Refactor a provider-specific service into a testable abstraction.

## FastAPI and backend design

Prepare to discuss:

- request validation and public error design
- dependencies versus middleware
- transaction boundaries
- authentication and authorization
- cursor pagination
- idempotency
- retries and deadlines
- streaming and cancellation
- queues and at-least-once delivery
- caching and invalidation
- database and HTTP pools
- observability and deployment

Example prompts:

1. Design an endpoint for a five-minute document-processing job.
2. Design an SSE chat endpoint that handles disconnects and provider failure.
3. Prevent duplicate billing when clients retry a timed-out request.
4. Isolate tenants across database, cache, queue, and vector retrieval.
5. Migrate a response schema without breaking old clients.

## SQL and data structures

Practice:

- joins, aggregation, window functions, constraints, indexes, and transactions
- arrays, strings, dictionaries, sets, stacks, queues, heaps, trees, and graphs
- time and space complexity
- basic concurrency-safe design reasoning

Basic-to-medium problem solving is enough for many Applied AI roles, but weak fundamentals can still
block an otherwise strong AI candidate.

## Project defense

Prepare a ten-minute narrative:

1. User problem and measurable constraints
2. Architecture and request/data flow
3. Hardest decision and rejected alternative
4. Quality, latency, reliability, and cost numbers
5. Failure discovered and diagnosis path
6. Security and privacy boundaries
7. What changes at ten times the traffic
8. What remains intentionally unfinished

Then practice interruptions and follow-up questions. Senior interviews rarely let a candidate deliver
a memorized monologue uninterrupted.

---

# Progress Scorecard

Score each row from 0 to 3:

- **0:** cannot explain it
- **1:** can explain or follow an example
- **2:** can implement and test it independently
- **3:** can make/defend trade-offs and review another implementation

| Area | Target after core | Target for senior-depth evidence |
|---|---:|---:|
| Python language and data model | 2 | 3 |
| Typing and interface design | 2 | 3 |
| Testing and deterministic fakes | 2 | 3 |
| HTTP/FastAPI contracts | 2 | 3 |
| SQL/PostgreSQL correctness | 2 | 3 |
| Async, streaming, cancellation | 2 | 3 |
| Provider resilience | 2 | 3 |
| Authentication and tenant isolation | 2 | 3 |
| AI integration and cost control | 2 | 3 |
| Observability and performance | 2 | 3 |
| Containers, CI/CD, deployment | 2 | 3 |
| Architecture communication | 2 | 3 |
| Incident/leadership experience | 1 | 3 through real team/production work |

A total score can hide a dangerous zero, so every core row must reach at least 2 before calling the
track complete.

---

# What Not to Study Yet

Do not delay the main AI curriculum for:

- Metaclasses, custom descriptors, bytecode, or obscure language tricks
- Competitive-programming-level algorithms
- Every Python web framework
- Multiple ORMs, queue systems, or cloud providers
- Kubernetes before you can operate one Dockerized service
- Premature microservices
- Building your own authentication or cryptography
- Replacing measured engineering with certificates

Learn these when a target role or a demonstrated system constraint creates the need.

# Primary Resources

Prefer official documentation and use tutorials only to unblock a specific build step:

- [Python documentation](https://docs.python.org/3/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Python typing documentation](https://typing.python.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/)
- [SQLAlchemy 2.x](https://docs.sqlalchemy.org/en/20/)
- [Alembic](https://alembic.sqlalchemy.org/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [pytest](https://docs.pytest.org/)
- [HTTPX](https://www.python-httpx.org/)
- [Ruff](https://docs.astral.sh/ruff/)
- [uv](https://docs.astral.sh/uv/)
- [Docker documentation](https://docs.docker.com/)
- [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/)
- [OWASP API Security](https://owasp.org/www-project-api-security/)

After passing Week 10, begin [Chapter 2 — APIs & Integration](chapters/02-apis-and-integration.md) in
parallel. After Week 12, continue through the [AI Training Plan](training-plan.md). Reuse this backend
for [Chapter 4 — RAG](chapters/04-rag.md), [Chapter 7 — Evaluation](chapters/07-evaluation.md), and the
[Chapter 9 capstone](chapters/09-capstone.md) instead of abandoning it as a one-off exercise.
