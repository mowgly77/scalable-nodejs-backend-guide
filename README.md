# Scalable Node.js Backend — Reference Architecture

> Reference documentation for a production-grade **Node.js · Express · TypeScript · MongoDB** backend that scales in load, features and team size.
> Companion to the article [How to Build a Scalable Node.js Backend: Express, TypeScript, SOLID and Design Patterns](https://brick-mortar.com.mx/en/blog/scalable-nodejs-backend) by [Brick & Mortar](https://brick-mortar.com.mx/en). Part 02 of the MERN Engineering Series; part 01 is [mern-stack-architecture-guide](https://github.com/mowgly77/mern-stack-architecture-guide).

This repository is **documentation, not a finished application**. It defines the architecture, patterns, conventions and acceptance criteria that a team, or an AI coding agent such as Claude Code, Codex CLI or Cursor Agent, should follow when building or extending the API. Every code sample in the article was compiled and tested with the versions listed below.

**Example domain:** the multi-tenant project tracker from part 01. This part builds the **tasks** module: a workflow with rules, assignment notifications, concurrent editing and paginated lists.

---

## Table of contents

1. [What this architecture adds](#what-this-architecture-adds)
2. [Technology stack](#technology-stack)
3. [Dependency rule](#dependency-rule)
4. [Folder structure](#folder-structure)
5. [Domain model and workflow](#domain-model-and-workflow)
6. [Patterns used](#patterns-used)
7. [Reliability: transactions and the outbox](#reliability-transactions-and-the-outbox)
8. [HTTP contract](#http-contract)
9. [Scaling and operations](#scaling-and-operations)
10. [Environment variables](#environment-variables)
11. [Testing](#testing)
12. [AI Coding Agent Instructions](#ai-coding-agent-instructions)

---

## What this architecture adds

| Concern | Decision |
| --- | --- |
| Business rules | Immutable domain entities with pure functions; violations throw `DomainError` → 422 `RULE_VIOLATION` |
| Dependencies | Services depend on ports (interfaces); one composition root (`container.ts`) wires implementations |
| Persistence | Repository per aggregate, written in domain terms; every implementation passes one contract test suite |
| Atomicity | `TransactionRunner` port; MongoDB transactions with `transactionAsyncLocalStorage` |
| Side effects | Transactional outbox + relay in a separate worker process; at-least-once, idempotent handlers |
| Concurrent edits | `version` field, conditional writes, `ETag` / `If-Match` (412 / 428) |
| Retries | `Idempotency-Key` header on creating `POST` endpoints |
| Lists | Cursor (keyset) pagination on a matching compound index |
| Observability | Request id through `AsyncLocalStorage` in every log line and error envelope |
| Operations | Stateless API instances, separate liveness / readiness, graceful shutdown on `SIGTERM` |

## Technology stack

Versions verified in November 2026.

| Layer | Tool | Notes |
| --- | --- | --- |
| Runtime | **Node.js 26 LTS** | One process per container |
| Language | **TypeScript 7** | `strict`, `noUncheckedIndexedAccess`, `module: nodenext` |
| HTTP | **Express 5** | Async errors reach the error handler automatically |
| Database | **MongoDB 8** replica set | Required for transactions |
| ODM | **Mongoose 9** | `transactionAsyncLocalStorage` enabled |
| Validation | **Zod 4** | Params, query, body and event payloads |
| Auth | **jose** | Access-token verification from part 01 |
| Logging | **Pino 10** + **pino-http** | JSON logs, redaction, request id mixin |
| Tests | **Vitest 5**, **Supertest**, **mongodb-memory-server** | Real replica set in memory |

Optional, when the need is real: **Redis** (shared rate limits and caches across instances), a **message broker** such as SQS, RabbitMQ or Kafka (when several services consume the same events; the relay publishes from the outbox), **OpenTelemetry** (traces across services).

## Dependency rule

```mermaid
flowchart TB
  Root{{"Composition root · container.ts<br/>the only file that picks concrete classes"}}

  subgraph Http["HTTP adapter · knows Express"]
    Controller["Routes · middleware · controller<br/>validation, status codes, ETag, idempotency"]
  end

  subgraph App["Application · use cases"]
    Service["TaskService"]
    Ports["Ports (interfaces)<br/>TaskRepository · WorkspaceAccess · ProjectLookup<br/>EventPublisher · TransactionRunner"]
  end

  subgraph Domain["Domain · depends on nothing"]
    Entity["Task entity<br/>workflow rules · DomainError"]
  end

  subgraph Infra["Infrastructure adapters · know Mongoose and providers"]
    Adapters["MongoTaskRepository · OutboxEventPublisher<br/>MongoTransactionRunner · CachedWorkspaceAccess"]
  end

  Root -. "creates and injects" .-> Controller
  Root -. "creates and injects" .-> Adapters
  Controller -- "calls" --> Service
  Service -- "uses" --> Entity
  Service -- "depends on" --> Ports
  Adapters -- "implement" --> Ports
```

- **Domain** imports nothing from Express, Mongoose or Node.
- **Application services** import the domain and ports only.
- **Adapters** (HTTP and infrastructure) depend on the application; infrastructure implements its ports.
- **`container.ts`** is the only file that instantiates concrete classes.

## Folder structure

```text
apps/api/src/
├── config/env.ts                # Zod-validated environment, fail fast
├── container.ts                 # composition root: HTTP dependencies + event handlers
├── app.ts                       # Express app: middleware, health checks, routes
├── server.ts                    # API entry point (graceful shutdown)
├── worker.ts                    # outbox relay entry point
├── database/
│   ├── connection.ts            # connect, pool size, transactionAsyncLocalStorage
│   └── idempotency.store.ts     # Mongo IdempotencyStore (unique _id + TTL)
├── middleware/
│   ├── validate.ts  require-auth.ts  error-handler.ts
│   └── idempotency.ts           # Idempotency-Key middleware + store port
├── outbox/
│   ├── outbox.model.ts  outbox.publisher.ts  outbox.relay.ts
├── shared/
│   ├── errors.ts                # AppError, DomainError, ErrorEnvelope
│   ├── events.ts                # DomainEvent, EventPublisher, EventHandler
│   ├── transaction.ts           # TransactionRunner port + Mongo implementation
│   ├── cursor.ts  etag.ts  logger.ts  request-context.ts
├── test/mongo.ts                # replica set per test file
└── modules/
    ├── tasks/
    │   ├── task.entity.ts               # workflow, invariants
    │   ├── task.events.ts               # task.assigned + payload schema
    │   ├── task.schemas.ts              # HTTP contract (Zod) + DTOs
    │   ├── task.repository.ts           # port
    │   ├── task.repository.mongo.ts     # adapter
    │   ├── task.repository.memory.ts    # fake for unit tests
    │   ├── task.repository.contract.ts  # shared contract suite
    │   ├── task.model.ts  task.service.ts  task.controller.ts  task.routes.ts
    │   └── *.test.ts
    ├── notifications/
    │   ├── channels.ts                  # NotificationChannel (strategy), EmailChannel (adapter), Slack
    │   └── on-task-assigned.ts          # event handler (observer)
    ├── projects/project-lookup.ts       # one-method port used by tasks
    ├── users/user-directory.ts
    └── workspaces/
        ├── workspace-access.ts          # from part 01
        └── cached-workspace-access.ts   # decorator
```

## Domain model and workflow

```mermaid
stateDiagram-v2
  direction LR
  [*] --> todo: create
  todo --> in_progress: start
  todo --> canceled: cancel
  in_progress --> todo: put back
  in_progress --> in_review: request review
  in_progress --> canceled: cancel
  in_review --> in_progress: changes requested
  in_review --> done: approve
  canceled --> todo: reopen
  done --> [*]

  note right of done
    Final state
    Any other move: 422
  end note
```

| Rule | Code | Response |
| --- | --- | --- |
| Status moves only along the workflow | `TASK_STATUS_TRANSITION` | 422 |
| Closed tasks (`done`, `canceled`) cannot be renamed or reassigned | `TASK_CLOSED` | 422 |
| Assignees must be members of the workspace | `ASSIGNEE_NOT_MEMBER` | 422 |
| Non-members cannot see the workspace | — | 404 |

## Patterns used

| Pattern | Where | Why |
| --- | --- | --- |
| Repository | `TaskRepository` + Mongo / in-memory | Business code independent of queries |
| Adapter | `EmailChannel` → `Mailer` | Provider SDK shape stays out of the domain |
| Strategy | `NotificationChannel` | New channels without editing senders |
| Decorator | `CachedWorkspaceAccess` | Caching without changing callers |
| Observer | `onTaskAssigned` | Reactions decoupled from the module that emits events |
| Unit of Work | `TransactionRunner` | Atomic multi-document writes |
| Transactional Outbox | `OutboxEventPublisher` + `OutboxRelay` | Reliable side effects |
| Composition Root | `container.ts` | One place to choose implementations |

Not used on purpose: singletons with module-level state, service locators, generic `BaseRepository<T>`.

## Reliability: transactions and the outbox

```mermaid
sequenceDiagram
  autonumber
  participant API as API · TaskService
  participant DB as MongoDB
  participant R as Worker · OutboxRelay
  participant H as onTaskAssigned
  participant P as Email · Slack

  rect rgba(214, 163, 36, 0.12)
    Note over API,DB: One transaction
    API->>DB: update task (version check)
    API->>DB: insert outbox event · pending
    API->>DB: commit
  end
  Note over API: 200 to the client.<br/>No email sent yet.

  R->>DB: claim next event · lease 30 s
  DB-->>R: task.assigned
  R->>H: deliver(event)
  H->>P: send · idempotency key = event id
  alt delivered
    R->>DB: mark done
  else provider failed
    R->>DB: back to pending · retry after backoff
  end
  Note over R,DB: Worker crashed? The lease expires<br/>and another worker claims the event.
```

- Business write + outbox insert commit in **one transaction**.
- The relay runs in `worker.ts`, claims events atomically with a **30 s lease**, retries with **exponential backoff** (capped at 15 min) and parks events as `failed` after 8 attempts.
- Delivery is **at least once**. Handlers **must** be idempotent; notifications use the event id as idempotency key.
- Delivered events are removed by a TTL index after 7 days. Alert on any event in `failed` and on the age of the oldest `pending` event.

## HTTP contract

Base path `/api/v1/workspaces/:workspaceId`. Bearer token required.

| Method | Path | Headers | Success |
| --- | --- | --- | --- |
| GET | `/projects/:projectId/tasks?status&limit&cursor` | — | 200 `{ data, nextCursor }` |
| POST | `/projects/:projectId/tasks` | `Idempotency-Key` (optional) | 201 + `ETag` |
| GET | `/tasks/:taskId` | — | 200 + `ETag` |
| PATCH | `/tasks/:taskId` | `If-Match` (**required**) | 200 + new `ETag` |
| GET | `/health/live` · `/health/ready` | — | 200 / 503 |

Error envelope (unchanged from part 01), with the codes this part adds:

| Status | `code` | When |
| --- | --- | --- |
| 409 | `CONFLICT` | Same `Idempotency-Key` still in progress, or a unique constraint |
| 412 | `PRECONDITION_FAILED` | `If-Match` does not match the current version |
| 422 | `RULE_VIOLATION` | A domain rule was broken; `details.rule` names it |
| 422 | `IDEMPOTENCY_KEY_REUSED` | Same key sent with a different request |
| 428 | `PRECONDITION_REQUIRED` | `PATCH` without `If-Match` |

```mermaid
sequenceDiagram
  autonumber
  participant A as Client A
  participant B as Client B
  participant API as Express API
  participant DB as MongoDB

  A->>API: GET /tasks/42
  API-->>A: 200 · ETag "1"
  B->>API: GET /tasks/42
  API-->>B: 200 · ETag "1"

  A->>API: PATCH /tasks/42 · If-Match "1"
  API->>DB: update where version = 1 · $inc version
  DB-->>API: saved · version 2
  API-->>A: 200 · ETag "2"

  B->>API: PATCH /tasks/42 · If-Match "1"
  API->>DB: update where version = 1
  DB-->>API: no match · version is 2
  API-->>B: 412 Precondition Failed
  Note over A,B: B reloads, then re-applies.<br/>No edit is silently lost.
```

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant MW as Idempotency middleware
  participant S as idempotency_keys
  participant H as Controller · Service

  C->>MW: POST /tasks · Idempotency-Key k1
  MW->>S: insert user:k1 + fingerprint
  S-->>MW: inserted · key reserved
  MW->>H: run the request
  H-->>MW: 201 Created
  MW->>S: store status + body
  MW--xC: response lost on the network

  C->>MW: retry · same key, same body
  MW->>S: insert user:k1
  S-->>MW: duplicate key · existing record
  alt response stored, same body
    MW-->>C: 201 · stored body · Idempotent-Replayed
  else first request still running
    MW-->>C: 409 · retry later
  else different body
    MW-->>C: 422 · key reused
  end
```

Every response carries `X-Request-Id`. CORS exposes `ETag`, `X-Request-Id` and `Idempotent-Replayed`.

## Scaling and operations

```mermaid
flowchart TB
  Clients(["Web and mobile clients"])
  LB["Load balancer<br/>TLS · routes only to instances whose /health/ready is 200"]

  subgraph Compute["Same image, two entry points"]
    Api["API instances × N<br/>node dist/server.js<br/>stateless · scale on CPU and latency"]
    Worker["Worker instances × M<br/>node dist/worker.js<br/>scale on outbox backlog"]
  end

  subgraph Data["Data tier"]
    Mongo[("MongoDB replica set<br/>tasks · outbox · idempotency_keys")]
    Redis[("Redis · optional<br/>shared rate limits and cache")]
  end

  Providers["Email · Slack · other providers"]

  Clients --> LB --> Api
  Api -- "N × maxPoolSize connections" --> Mongo
  Api -. "when you outgrow per-instance state" .-> Redis
  Worker -- "atomic claims" --> Mongo
  Worker -- "HTTPS · timeouts · retries" --> Providers
```

- **API:** stateless; scale on CPU and latency. One Node.js process per container.
- **Worker:** same image, `node dist/worker.js`; scale on outbox backlog.
- **Readiness** returns 503 while starting, when MongoDB is unreachable and while draining. **Liveness** never checks dependencies.
- **Shutdown on `SIGTERM`:** fail readiness → wait `SHUTDOWN_DELAY_MS` → `server.close()` → close the pool → exit 0, with a hard timeout (`SHUTDOWN_TIMEOUT_MS`) below the platform's grace period.
- **Timeouts:** `keepAliveTimeout` 65 s (above the load balancer's idle timeout), `headersTimeout` 66 s, `requestTimeout` 30 s. Outbound HTTP calls always use `AbortSignal.timeout`.
- **Connections:** total MongoDB connections = instances × `MONGODB_MAX_POOL_SIZE` + workers × 5. Check against the cluster limit before enabling autoscaling.

## Environment variables

Part 01 variables, plus:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_MAX_POOL_SIZE` | `20` | Connection pool per API process |
| `SLACK_WEBHOOK_URL` | — | Enables the Slack notification channel (worker) |
| `OUTBOX_POLL_INTERVAL_MS` | `1000` | Relay polling interval when idle |
| `SHUTDOWN_DELAY_MS` | `0` | Wait after failing readiness; use 5000–10000 behind a load balancer |
| `SHUTDOWN_TIMEOUT_MS` | `25000` | Hard exit if graceful shutdown stalls |

## Testing

| Level | File(s) | Proves |
| --- | --- | --- |
| Domain unit | `task.entity.test.ts` | Workflow and invariants |
| Service unit | `task.service.test.ts` | Orchestration, authorization, events, using hand-written fakes |
| Contract | `task.repository.contract.ts` run by `*.memory.test.ts` and `*.mongo.test.ts` | Fake and real repository behave identically |
| Decorator unit | `cached-workspace-access.test.ts` | TTL and eviction |
| HTTP integration | `task.routes.test.ts` | Idempotency replay / reuse, 428 / 412, 422 rules, cursor pages, outbox delivery and retry, **rollback when the event cannot be stored**, request id, health checks |

Reference run: 36 tests, 6 files, about 4 s on Node.js 26 including an in-memory replica set.

---

## AI Coding Agent Instructions

> For AI coding agents (Claude Code, OpenAI Codex CLI, Cursor Agent) and the humans reviewing their work. Every **MUST** is a hard rule. These rules extend the ones in the part 01 README; where they overlap, follow this file.

### 1. Architecture to respect

- Dependencies **MUST** point inward: domain ← application ← adapters. See the dependency diagram.
- `*.entity.ts` files **MUST NOT** import `express`, `mongoose`, Node built-ins or anything under `middleware/`, `database/` or `outbox/`.
- `*.service.ts` files **MUST NOT** import `express` or `mongoose`, and **MUST** receive dependencies through the constructor as interfaces.
- `container.ts` is the **only** place that instantiates repositories, publishers, runners, channels and services. Tests may build their own graphs.

### 2. Where code goes

| You are adding… | Put it in | Not in |
| --- | --- | --- |
| A rule about what a task may do | `task.entity.ts` (throw `DomainError`) | The service or the controller |
| A new use case | A `TaskService` method | A controller or a repository |
| A query | A named repository method + an index in the model | A service via the model |
| A side effect (email, webhook, sync) | An event handler fed by the outbox | Inside `tx.run()` or the request path |
| A new notification channel | A class implementing `NotificationChannel`, registered in `container.ts` | An `if` in an existing handler |
| Caching | A decorator implementing the same port | Inside the repository or service |

### 3. Mandatory techniques

- Writes that touch more than one document **MUST** run inside `TransactionRunner.run()`.
- Code inside `run()` **MUST NOT** call external services, send messages or depend on running once (it can be retried).
- Every new event **MUST** have a Zod payload schema; handlers **MUST** parse it and **MUST** be idempotent.
- Every editable resource **MUST** expose `ETag` and require `If-Match` on update, using a `version` field and a conditional write.
- `POST` endpoints that create resources **MUST** mount the `idempotency` middleware after `validate`.
- List endpoints **MUST** use cursor pagination with a compound index whose order matches the sort (`createdAt: -1, _id: -1`). No `skip`.
- Outbound HTTP calls **MUST** set a timeout.
- No module-level mutable state that must be consistent across instances.

### 4. Code conventions

- Domain objects are `Readonly` and replaced, never mutated. Return the same object when nothing changes.
- Inject time and ids (`clock`, `newId`) instead of calling `Date.now()` or `randomUUID()` inside services.
- Repositories return domain objects, never Mongoose documents.
- Logs use `logger` from `shared/logger.ts`; never `console.log`. Never log tokens, cookies or full bodies.

### 5. Testing requirements

- Every domain rule: a unit test in `*.entity.test.ts`.
- Every service branch: a unit test with fakes. No mocking library is needed; write fakes that implement the port.
- Every new repository method: added to the **contract suite**, so both implementations are checked.
- Every endpoint: integration tests for success, 400, 401, 404, and, where relevant, 412, 428, 422 and idempotent replay.
- Any change to transactions or the outbox: keep the rollback test passing, and add one if a new multi-write use case is introduced.

### 6. Acceptance criteria

1. Layer and dependency rules in sections 1–3 hold.
2. New errors use `AppError` or `DomainError` and the standard envelope.
3. Tests in section 5 exist and pass; no test talks to a shared database.
4. This README is updated: HTTP contract, environment variables, diagrams if the architecture changed.

### 7. Definition of Done — how to validate

Every command **MUST** exit with code 0:

```bash
npm ci
npm run typecheck
npm test
npm run build
```

Then start MongoDB as a replica set, run `npm run start` and `npm run start:worker`, and check `curl -fsS localhost:4000/health/ready`. Send `SIGTERM` to both processes: both **MUST** exit with code 0.

Report: files changed, endpoints and events added, tests added, and any decision that deviates from this README, with the reason.

---

© Brick & Mortar — [brick-mortar.com.mx](https://brick-mortar.com.mx/en). Documentation licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
