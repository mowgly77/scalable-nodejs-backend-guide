# How to Build a Scalable Node.js Backend: Express, TypeScript, SOLID and Design Patterns

> Published by [Brick & Mortar](https://brick-mortar.com.mx/en) · [Read it on the web](https://brick-mortar.com.mx/en/blog/scalable-nodejs-backend)

**A practical guide to designing a Node.js and Express backend that handles more traffic, more features and more developers without a rewrite.**

[Part 01](https://brick-mortar.com.mx/en/blog/mern-stack-project) of this series laid the foundation: a modular Express API with routes, controllers, services and repositories, validation at the edge and one error format. That structure keeps a codebase clean for its first months. This part is about what happens next, when two users edit the same record, a mobile client retries a request that already succeeded, an email provider goes down for ten minutes, and the API runs on six instances instead of one.

We keep the same example product, a multi-tenant project tracker, and build its **tasks** module the way we would for a client in production. Along the way we apply SOLID where it pays off and use the design patterns that solve real problems in a Node.js backend: repository, adapter, strategy, decorator, observer and the transactional outbox.

Every line of code in this article was compiled with TypeScript 7 on Node.js 26 LTS. Before publishing, we ran the test suite: 36 tests covering domain rules, services with fakes, a repository contract suite that runs against both implementations, and HTTP integration tests against a real MongoDB replica set. We also ran the compiled API and worker together, sent a request through to the outbox and stopped both processes with `SIGTERM`.

> Reference README with every diagram and AI agent instructions: [README.md](./README.md)

## What "scalable" means for a backend

"Scalable" is usually read as "handles more requests per second". In practice a backend has to cope with three kinds of growth, and most problems come from the two that are not about traffic:

| Dimension | Question | What breaks first |
| --- | --- | --- |
| **Load** | Can we add instances when traffic grows? | State kept in memory, connection pools, side effects done twice |
| **Change** | Can we add a feature without touching ten files? | Business rules scattered across controllers, hidden coupling |
| **Team** | Can five developers work in parallel without stepping on each other? | No boundaries, no contracts, tests that need the whole system |

The techniques in this article each address one of those rows:

| Technique | Problem it solves |
| --- | --- |
| Domain entities with explicit rules | Business logic duplicated or bypassed |
| Ports, adapters and a composition root | Code welded to Mongoose, Express or a provider SDK |
| Repository contract tests | Fakes that lie, so unit tests pass and production fails |
| Transactions behind an interface | Half-written data when a step fails |
| Transactional outbox | Emails sent for changes that rolled back, or never sent at all |
| Optimistic concurrency (ETag / If-Match) | Silent lost updates between users |
| Idempotency keys | Duplicate records when clients retry |
| Cursor pagination | Lists that slow down and skip items as data grows |
| Request context and structured logs | Incidents you cannot trace across instances |
| Stateless instances, readiness and graceful shutdown | Errors on every deploy and on every scale-down |

## The dependency rule: layers that point inward

Part 01 split each module into routes, controller, service and repository. That split is about **responsibility**. To make the code survive change, you also need a rule about **direction**: which layer may import which.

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

*Dependencies point inward. The domain imports nothing; infrastructure implements interfaces owned by the application.*

- **Domain** (`task.entity.ts`): plain TypeScript. Types, rules and errors. It imports nothing from Express, Mongoose or Node.
- **Application** (`task.service.ts`): one method per use case. It depends on the domain and on **ports**, interfaces that describe what it needs ("save a task", "publish an event", "run this atomically").
- **Adapters**: the HTTP side (routes, middleware, controller) calls the application; the infrastructure side (Mongo repositories, outbox, providers) implements its ports.
- **Composition root** (`container.ts`): the only file that knows every concrete class.

The practical test is simple: **can you delete Express and Mongoose from `package.json` and still compile the domain and the services?** If you can, a framework upgrade, a database migration or a second delivery channel (a queue consumer, a CLI, a GraphQL layer) stays a local change.

The API folder grows like this compared with part 01:

```text
apps/api/src/
├── config/env.ts
├── container.ts                 # composition root
├── app.ts                       # HTTP app: middleware, health checks, routes
├── server.ts                    # entry point: API process
├── worker.ts                    # entry point: outbox relay process
├── database/
│   ├── connection.ts
│   └── idempotency.store.ts
├── middleware/                  # validate, require-auth, idempotency, error-handler
├── outbox/                      # outbox model, publisher and relay
├── shared/                      # errors, events, transaction, cursor, etag, logger, request-context
└── modules/
    ├── tasks/
    │   ├── task.entity.ts       # domain: workflow and rules
    │   ├── task.events.ts
    │   ├── task.schemas.ts      # Zod: HTTP contract
    │   ├── task.repository.ts   # port
    │   ├── task.repository.mongo.ts
    │   ├── task.repository.memory.ts
    │   ├── task.repository.contract.ts
    │   ├── task.model.ts
    │   ├── task.service.ts
    │   ├── task.controller.ts
    │   ├── task.routes.ts
    │   └── *.test.ts
    ├── notifications/           # channels (strategy + adapter) and event handlers
    ├── projects/  users/  workspaces/
```

## SOLID in a Node.js backend, without the ceremony

SOLID is easy to recite and easy to over-apply. In a TypeScript backend each principle has one concrete, checkable meaning. This is where each one shows up in the code that follows:

| Principle | Concrete rule | In this module |
| --- | --- | --- |
| **S**ingle responsibility | A file changes for one reason | Entity = rules, service = orchestration, controller = HTTP, repository = persistence |
| **O**pen/closed | New behavior = new class, not an edited `if` chain | Adding Slack notifications is a new `NotificationChannel`, registered in one line |
| **L**iskov substitution | Every implementation honors the contract, not just the type | One contract test suite runs against the Mongo and the in-memory repository |
| **I**nterface segregation | Depend on the smallest interface you need | Tasks depend on a one-method `ProjectLookup`, not the whole project repository |
| **D**ependency inversion | Policy depends on abstractions; details implement them | `TaskService` receives ports; `container.ts` decides which classes back them |

Two things to avoid, because they are SOLID done wrong:

- **An interface for every class.** Controllers, entities and helpers do not need interfaces. Add a port when you have, or clearly will have, a second implementation: a fake in tests, a different provider, a cache in front.
- **A generic `BaseRepository<T>` with twenty methods.** It forces every collection to expose operations it should not have (`deleteMany` on audit logs?) and hides the queries that need indexes. Write repositories with the methods your use cases need, named in domain terms.

## Put business rules in the domain

In part 01 the business rules lived in the service. That works until a module has a real workflow. Tasks do: they move through states, and some moves are not allowed. When those rules sit in a service method, the next endpoint that changes a task (a bulk update, an import, a webhook) silently skips them.

The fix is a domain entity: an immutable object plus pure functions that enforce the rules. No Mongoose, no Express, no `async`.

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

*The task workflow. The transition table in task.entity.ts is this diagram, as data.*

`apps/api/src/modules/tasks/task.entity.ts`

```ts
import { DomainError } from "../../shared/errors.js";

export const TASK_STATUSES = ["todo", "in_progress", "in_review", "done", "canceled"] as const;
export type TaskStatus = (typeof TASK_STATUSES)[number];

/** The workflow, as data. Changing the process means changing this table, and its tests. */
const TRANSITIONS: Record<TaskStatus, readonly TaskStatus[]> = {
  todo: ["in_progress", "canceled"],
  in_progress: ["todo", "in_review", "canceled"],
  in_review: ["in_progress", "done"],
  done: [],
  canceled: ["todo"],
};

/** Plain, immutable domain object. No Mongoose, no Express: just data and rules. */
export type Task = Readonly<{
  id: string;
  workspaceId: string;
  projectId: string;
  title: string;
  status: TaskStatus;
  assigneeId: string | null;
  createdBy: string;
  version: number; // incremented on every write: the basis of optimistic concurrency
  createdAt: Date;
  updatedAt: Date;
}>;

export function isClosed(task: Task): boolean {
  return task.status === "done" || task.status === "canceled";
}

export function changeStatus(task: Task, to: TaskStatus): Task {
  if (task.status === to) return task;
  if (!TRANSITIONS[task.status].includes(to)) {
    throw new DomainError("TASK_STATUS_TRANSITION", `A task cannot move from ${task.status} to ${to}`);
  }
  return { ...task, status: to };
}

export function assign(task: Task, assigneeId: string | null): Task {
  if (task.assigneeId === assigneeId) return task;
  if (isClosed(task)) throw new DomainError("TASK_CLOSED", "Closed tasks cannot be reassigned");
  return { ...task, assigneeId };
}

export function rename(task: Task, title: string): Task {
  if (isClosed(task)) throw new DomainError("TASK_CLOSED", "Closed tasks cannot be renamed");
  return { ...task, title };
}
```

Three design choices matter here:

- **The workflow is data** (`TRANSITIONS`), so changing the process is a one-line change with an obvious test.
- **Functions return new objects** and return the *same* object when nothing changes. The service uses that identity check to skip writes and events for no-op updates.
- **Rules throw `DomainError`, not HTTP errors.** The domain does not know it is behind an API. The error handler translates it at the edge:

`apps/api/src/middleware/error-handler.ts`

```ts
export const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  const requestId = getRequestId();
  let error: AppError;

  if (err instanceof AppError) {
    error = err;
  } else if (err instanceof DomainError) {
    error = new AppError(422, "RULE_VIOLATION", err.message, { rule: err.rule });
  } else if (err instanceof mongoose.Error.CastError) {
    error = AppError.badRequest(`Invalid value for ${err.path}`);
  } else if (isDuplicateKeyError(err)) {
    error = AppError.conflict("A record with the same unique value already exists");
  } else {
    logger.error({ err }, "Unhandled error");
    error = new AppError(500, "INTERNAL_ERROR", "Something went wrong");
  }

  const body: ErrorEnvelope = {
    error: { code: error.code, message: error.message, details: error.details, requestId },
  };
  res.status(error.status).json(body);
};
```

`DomainError` becomes a **422 Unprocessable Content** with a stable `rule` code that clients can switch on, separate from validation errors (400) and permission errors (403/404):

```json
{
  "error": {
    "code": "RULE_VIOLATION",
    "message": "A task cannot move from todo to done",
    "details": { "rule": "TASK_STATUS_TRANSITION" },
    "requestId": "0b6f1c2e-4f61-4a5e-9a57-0f1f3c0f8d1a"
  }
}
```

## Ports, adapters and the repository pattern

The service talks to storage through a **port**: an interface written in domain terms. It returns `Task` objects, never Mongoose documents, and it says nothing about sessions, collections or `lean()`.

`apps/api/src/modules/tasks/task.repository.ts`

```ts
import type { Cursor } from "../../shared/cursor.js";
import type { Task, TaskStatus } from "./task.entity.js";

export type NewTask = Pick<Task, "workspaceId" | "projectId" | "title" | "assigneeId" | "createdBy">;
export type ListTasksOptions = { status?: TaskStatus; limit: number; cursor?: Cursor };
export type TaskPage = { items: Task[]; next: Cursor | null };

/**
 * Persistence contract, written in domain terms. Every implementation (Mongo, in-memory)
 * must pass the same contract tests: that is what makes them substitutable.
 */
export interface TaskRepository {
  create(data: NewTask): Promise<Task>;
  /** Scoped by workspace: a task id from another tenant behaves as "not found". */
  findById(workspaceId: string, taskId: string): Promise<Task | null>;
  /**
   * Writes `task` only if the stored version still equals `task.version`, and increments it.
   * Returns null when someone else saved first (optimistic concurrency).
   */
  save(task: Task): Promise<Task | null>;
  /** Newest first. Pages are stable while other users insert tasks. */
  listByProject(workspaceId: string, projectId: string, opts: ListTasksOptions): Promise<TaskPage>;
}
```

The MongoDB **adapter** implements it. Two methods deserve attention: `save`, which carries the version check used for optimistic concurrency, and `listByProject`, which uses keyset pagination. Both are explained in their own sections below.

`apps/api/src/modules/tasks/task.repository.mongo.ts`

```ts
import type { QueryFilter } from "mongoose";
import type { Task, TaskStatus } from "./task.entity.js";
import { TaskModel, type TaskDocument } from "./task.model.js";
import type { ListTasksOptions, NewTask, TaskPage, TaskRepository } from "./task.repository.js";

export class MongoTaskRepository implements TaskRepository {
  async create(data: NewTask): Promise<Task> {
    const doc = await TaskModel.create(data);
    return toTask(doc.toObject());
  }

  async findById(workspaceId: string, taskId: string): Promise<Task | null> {
    const doc = await TaskModel.findOne({ _id: taskId, workspaceId }).lean<TaskDocument>();
    return doc ? toTask(doc) : null;
  }

  async save(task: Task): Promise<Task | null> {
    const doc = await TaskModel.findOneAndUpdate(
      // The version in the filter is the whole trick: a stale write matches nothing.
      { _id: task.id, workspaceId: task.workspaceId, version: task.version },
      { $set: { title: task.title, status: task.status, assigneeId: task.assigneeId }, $inc: { version: 1 } },
      { returnDocument: "after" },
    ).lean<TaskDocument>();
    return doc ? toTask(doc) : null;
  }

  async listByProject(workspaceId: string, projectId: string, opts: ListTasksOptions): Promise<TaskPage> {
    const filter: QueryFilter<TaskDocument> = { workspaceId, projectId };
    if (opts.status) filter.status = opts.status;
    if (opts.cursor) {
      const { createdAt, id } = opts.cursor;
      // Keyset pagination: "after the last item I saw", not "skip N items".
      filter.$or = [{ createdAt: { $lt: createdAt } }, { createdAt, _id: { $lt: id } }];
    }
    const docs = await TaskModel.find(filter)
      .sort({ createdAt: -1, _id: -1 })
      .limit(opts.limit + 1) // one extra tells us whether there is a next page
      .lean<TaskDocument[]>();

    const items = docs.slice(0, opts.limit).map(toTask);
    const last = items.at(-1);
    return { items, next: docs.length > opts.limit && last ? { createdAt: last.createdAt, id: last.id } : null };
  }
}

function toTask(doc: TaskDocument): Task {
  return {
    id: doc._id.toString(),
    workspaceId: doc.workspaceId.toString(),
    projectId: doc.projectId.toString(),
    title: doc.title,
    status: doc.status as TaskStatus,
    assigneeId: doc.assigneeId?.toString() ?? null,
    createdBy: doc.createdBy.toString(),
    version: doc.version,
    createdAt: doc.createdAt,
    updatedAt: doc.updatedAt,
  };
}
```

The model declares the indexes that those queries need, with the equality fields first and the sort fields after them:

`apps/api/src/modules/tasks/task.model.ts`

```ts
import { Schema, model, type InferSchemaType, type Types } from "mongoose";
import { TASK_STATUSES } from "./task.entity.js";

const taskSchema = new Schema(
  {
    workspaceId: { type: Schema.Types.ObjectId, ref: "Workspace", required: true },
    projectId: { type: Schema.Types.ObjectId, ref: "Project", required: true },
    title: { type: String, required: true, trim: true, maxlength: 200 },
    status: { type: String, enum: TASK_STATUSES, default: "todo", required: true },
    assigneeId: { type: Schema.Types.ObjectId, ref: "User", default: null },
    createdBy: { type: Schema.Types.ObjectId, ref: "User", required: true },
    version: { type: Number, default: 1, required: true },
  },
  // Our own `version` replaces Mongoose's __v, which only guards array changes made with save().
  { timestamps: true, versionKey: false },
);

// Matches listByProject: equality fields first, then the sort, with _id as the tie-breaker.
taskSchema.index({ workspaceId: 1, projectId: 1, createdAt: -1, _id: -1 });
// "My open tasks" across a workspace.
taskSchema.index({ workspaceId: 1, assigneeId: 1, status: 1 });

export type TaskDocument = InferSchemaType<typeof taskSchema> & { _id: Types.ObjectId };
export const TaskModel = model("Task", taskSchema);
```

### Interface segregation: ask only for what you use

Creating a task requires one fact about projects: "does this project exist in this workspace?". Instead of depending on the whole project repository, the tasks module depends on a one-method port. Any class that can answer the question can be plugged in, and the tasks module cannot accidentally start writing projects.

`apps/api/src/modules/projects/project-lookup.ts`

```ts
import { ProjectModel } from "./project.model.js";

/**
 * Interface segregation: the tasks module needs one question answered about projects,
 * so it depends on this one-method port, not on the whole ProjectRepository.
 */
export interface ProjectLookup {
  existsInWorkspace(workspaceId: string, projectId: string): Promise<boolean>;
}

export class MongoProjectLookup implements ProjectLookup {
  async existsInWorkspace(workspaceId: string, projectId: string): Promise<boolean> {
    return (await ProjectModel.exists({ _id: projectId, workspaceId, status: "active" })) !== null;
  }
}
```

### Contract tests: proving the fake tells the truth

Unit tests run fast because they use an in-memory repository instead of MongoDB. They are only trustworthy if the fake behaves like the real thing. Liskov substitution is the formal version of that requirement, and a **contract test suite** is how you enforce it: one set of tests, run against every implementation.

`apps/api/src/modules/tasks/task.repository.contract.ts`

```ts
import { randomBytes } from "node:crypto";
import { describe, expect, it } from "vitest";
import type { NewTask, TaskRepository } from "./task.repository.js";

const oid = () => randomBytes(12).toString("hex");

/**
 * Liskov substitution, enforced: every TaskRepository implementation runs this same suite.
 * If the in-memory fake passes it, unit tests that use the fake are telling the truth.
 */
export function describeTaskRepositoryContract(name: string, makeRepository: () => TaskRepository): void {
  describe(`TaskRepository contract: ${name}`, () => {
    const workspaceId = oid();
    const projectId = oid();
    const newTask = (title: string): NewTask => ({ workspaceId, projectId, title, assigneeId: null, createdBy: oid() });

    it("creates tasks at version 1 in todo", async () => {
      const task = await makeRepository().create(newTask("First"));
      expect(task).toMatchObject({ title: "First", status: "todo", version: 1, assigneeId: null });
    });

    it("scopes reads by workspace", async () => {
      const repo = makeRepository();
      const task = await repo.create(newTask("Private"));
      expect(await repo.findById(workspaceId, task.id)).not.toBeNull();
      expect(await repo.findById(oid(), task.id)).toBeNull();
    });

    it("increments the version on save and rejects stale writes", async () => {
      const repo = makeRepository();
      const task = await repo.create(newTask("Draft"));

      const saved = await repo.save({ ...task, title: "Final" });
      expect(saved).toMatchObject({ title: "Final", version: 2 });

      expect(await repo.save({ ...task, title: "Stale" })).toBeNull(); // still says version 1
      expect((await repo.findById(workspaceId, task.id))?.title).toBe("Final");
    });

    it("paginates newest first without gaps or duplicates", async () => {
      const repo = makeRepository();
      for (const n of [1, 2, 3, 4, 5]) await repo.create(newTask(`Task ${n}`));

      const seen: string[] = [];
      let page = await repo.listByProject(workspaceId, projectId, { limit: 2 });
      seen.push(...page.items.map((t) => t.title));
      while (page.next) {
        page = await repo.listByProject(workspaceId, projectId, { limit: 2, cursor: page.next });
        seen.push(...page.items.map((t) => t.title));
      }

      expect(seen).toHaveLength(5);
      expect(new Set(seen).size).toBe(5);
      expect(seen[0]).toBe("Task 5");
    });

    it("filters by status", async () => {
      const repo = makeRepository();
      const task = await repo.create(newTask("Started"));
      await repo.create(newTask("Not started"));
      await repo.save({ ...task, status: "in_progress" });

      const page = await repo.listByProject(workspaceId, projectId, { limit: 10, status: "in_progress" });
      expect(page.items.map((t) => t.title)).toEqual(["Started"]);
    });
  });
}
```

Each implementation gets a three-line test file:

`apps/api/src/modules/tasks/task.repository.mongo.test.ts`

```ts
import { useTestDatabase } from "../../test/mongo.js";
import { describeTaskRepositoryContract } from "./task.repository.contract.js";
import { MongoTaskRepository } from "./task.repository.mongo.js";

useTestDatabase();
describeTaskRepositoryContract("mongo", () => new MongoTaskRepository());
```

`apps/api/src/modules/tasks/task.repository.memory.test.ts`

```ts
import { describeTaskRepositoryContract } from "./task.repository.contract.js";
import { InMemoryTaskRepository } from "./task.repository.memory.js";

describeTaskRepositoryContract("in-memory", () => new InMemoryTaskRepository());
```

When someone changes the Mongo query and the behavior drifts, the contract fails for one implementation and not the other, which tells you exactly what diverged. The in-memory version is about thirty lines of plain TypeScript: a `Map` plus the same ordering and version rules.

## The application service

With rules in the entity and storage behind ports, the service becomes a readable list of steps per use case: check access, load, apply domain rules, save, announce what happened.

`apps/api/src/modules/tasks/task.service.ts`

```ts
import { randomUUID } from "node:crypto";
import type { AuthUser } from "../../middleware/require-auth.js";
import { encodeCursor } from "../../shared/cursor.js";
import { AppError, DomainError } from "../../shared/errors.js";
import type { EventPublisher } from "../../shared/events.js";
import type { TransactionRunner } from "../../shared/transaction.js";
import type { ProjectLookup } from "../projects/project-lookup.js";
import type { WorkspaceAccess } from "../workspaces/workspace-access.js";
import { assign, changeStatus, rename, type Task } from "./task.entity.js";
import { taskAssigned } from "./task.events.js";
import type { TaskRepository } from "./task.repository.js";
import type { CreateTaskInput, ListTasksQuery, TaskDto, TaskPageDto, UpdateTaskInput } from "./task.schemas.js";

/** Everything the service needs, as interfaces. The composition root decides the implementations. */
export type TaskServiceDeps = {
  tasks: TaskRepository;
  projects: ProjectLookup;
  access: WorkspaceAccess;
  events: EventPublisher;
  tx: TransactionRunner;
  newId?: () => string;
  clock?: () => Date;
};

/** Application service: orchestrates one use case per method. Rules about tasks live in task.entity.ts. */
export class TaskService {
  private readonly newId: () => string;
  private readonly clock: () => Date;

  constructor(private readonly deps: TaskServiceDeps) {
    this.newId = deps.newId ?? randomUUID;
    this.clock = deps.clock ?? (() => new Date());
  }

  async create(workspaceId: string, projectId: string, input: CreateTaskInput, actor: AuthUser): Promise<TaskDto> {
    await this.requireMember(workspaceId, actor);
    if (!(await this.deps.projects.existsInWorkspace(workspaceId, projectId))) throw AppError.notFound("Project");
    if (input.assigneeId) await this.requireAssignable(workspaceId, input.assigneeId);

    return this.deps.tx.run(async () => {
      const task = await this.deps.tasks.create({ workspaceId, projectId, title: input.title, assigneeId: input.assigneeId, createdBy: actor.id });
      await this.announceAssignment(task, null, actor);
      return toTaskDto(task);
    });
  }

  async get(workspaceId: string, taskId: string, actor: AuthUser): Promise<TaskDto> {
    await this.requireMember(workspaceId, actor);
    const task = await this.deps.tasks.findById(workspaceId, taskId);
    if (!task) throw AppError.notFound("Task");
    return toTaskDto(task);
  }

  async update(workspaceId: string, taskId: string, patch: UpdateTaskInput, expectedVersion: number, actor: AuthUser): Promise<TaskDto> {
    await this.requireMember(workspaceId, actor);
    if (patch.assigneeId) await this.requireAssignable(workspaceId, patch.assigneeId);

    // The task write and its event are committed together, or not at all.
    return this.deps.tx.run(async () => {
      const current = await this.deps.tasks.findById(workspaceId, taskId);
      if (!current) throw AppError.notFound("Task");
      if (current.version !== expectedVersion) throw AppError.preconditionFailed();

      let next = current;
      if (patch.title !== undefined) next = rename(next, patch.title);
      if (patch.assigneeId !== undefined) next = assign(next, patch.assigneeId);
      if (patch.status !== undefined) next = changeStatus(next, patch.status);
      if (next === current) return toTaskDto(current); // nothing changed: no write, no event

      const saved = await this.deps.tasks.save(next);
      if (!saved) throw AppError.preconditionFailed(); // someone saved between our read and our write
      await this.announceAssignment(saved, current.assigneeId, actor);
      return toTaskDto(saved);
    });
  }

  async list(workspaceId: string, projectId: string, query: ListTasksQuery, actor: AuthUser): Promise<TaskPageDto> {
    await this.requireMember(workspaceId, actor);
    if (!(await this.deps.projects.existsInWorkspace(workspaceId, projectId))) throw AppError.notFound("Project");
    const page = await this.deps.tasks.listByProject(workspaceId, projectId, query);
    return { data: page.items.map(toTaskDto), nextCursor: page.next ? encodeCursor(page.next) : null };
  }

  private async requireMember(workspaceId: string, actor: AuthUser): Promise<void> {
    // Non-members get 404, not 403: the API does not confirm that the workspace exists.
    if (!(await this.deps.access.getRole(workspaceId, actor.id))) throw AppError.notFound("Workspace");
  }

  private async requireAssignable(workspaceId: string, userId: string): Promise<void> {
    if (!(await this.deps.access.getRole(workspaceId, userId))) {
      throw new DomainError("ASSIGNEE_NOT_MEMBER", "Tasks can only be assigned to members of the workspace");
    }
  }

  private async announceAssignment(task: Task, previousAssigneeId: string | null, actor: AuthUser): Promise<void> {
    if (!task.assigneeId || task.assigneeId === previousAssigneeId) return;
    await this.deps.events.publish(taskAssigned({ ...task, assigneeId: task.assigneeId }, actor.id, { id: this.newId(), at: this.clock() }));
  }
}

export function toTaskDto(t: Task): TaskDto {
  return {
    id: t.id,
    projectId: t.projectId,
    title: t.title,
    status: t.status,
    assigneeId: t.assigneeId,
    version: t.version,
    createdAt: t.createdAt.toISOString(),
    updatedAt: t.updatedAt.toISOString(),
  };
}
```

What to notice:

- **Every dependency is an interface**, passed as one `deps` object. Adding a dependency does not reorder constructor parameters, and tests pass only what they need.
- **Time and ids are injected** (`clock`, `newId`). Tests become deterministic without mocking globals.
- **Authorization runs before the transaction**, so a request that will be rejected never opens one.
- **The version is checked twice.** Once against what we read (fast rejection with a clear 412) and once in the database write (protection against a concurrent writer between our read and our write).
- **The event is published inside the transaction.** That is what makes the outbox work; more on it below.

## Composition root and dependency injection without a framework

Somewhere, someone has to decide that `TaskRepository` means `MongoTaskRepository` and `WorkspaceAccess` means the cached Mongo version. That decision lives in one file:

`apps/api/src/container.ts`

```ts
import type { Env } from "./config/env.js";
import { MongoIdempotencyStore } from "./database/idempotency.store.js";
import { idempotency } from "./middleware/idempotency.js";
import { requireAuth } from "./middleware/require-auth.js";
import { ConsoleMailer, EmailChannel, SlackWebhookChannel, type NotificationChannel } from "./modules/notifications/channels.js";
import { onTaskAssigned } from "./modules/notifications/on-task-assigned.js";
import { MongoProjectLookup } from "./modules/projects/project-lookup.js";
import { TaskController } from "./modules/tasks/task.controller.js";
import { TASK_ASSIGNED } from "./modules/tasks/task.events.js";
import { MongoTaskRepository } from "./modules/tasks/task.repository.mongo.js";
import { TaskService } from "./modules/tasks/task.service.js";
import { MongoUserDirectory } from "./modules/users/user-directory.js";
import { CachedWorkspaceAccess } from "./modules/workspaces/cached-workspace-access.js";
import { MongoWorkspaceAccess } from "./modules/workspaces/workspace-access.js";
import { OutboxEventPublisher } from "./outbox/outbox.publisher.js";
import type { EventHandlers } from "./shared/events.js";
import { MongoTransactionRunner } from "./shared/transaction.js";

/**
 * Composition root: the one place that chooses concrete classes and wires them together.
 * Swapping an implementation (a cache, a mail provider, a fake in tests) is a one-line change here.
 */
export function buildHttpDependencies(env: Env) {
  const access = new CachedWorkspaceAccess(new MongoWorkspaceAccess());
  const taskService = new TaskService({
    tasks: new MongoTaskRepository(),
    projects: new MongoProjectLookup(),
    access,
    events: new OutboxEventPublisher(),
    tx: new MongoTransactionRunner(),
  });

  return {
    auth: requireAuth(env),
    idempotency: idempotency(new MongoIdempotencyStore()),
    taskController: new TaskController(taskService),
  };
}

/** What the worker process runs. The API process never sends notifications itself. */
export function buildEventHandlers(env: Env, overrides: { channels?: NotificationChannel[] } = {}): EventHandlers {
  const channels = overrides.channels ?? [new EmailChannel(new ConsoleMailer())];
  if (!overrides.channels && env.SLACK_WEBHOOK_URL) channels.push(new SlackWebhookChannel(env.SLACK_WEBHOOK_URL));

  return {
    [TASK_ASSIGNED]: [onTaskAssigned({ users: new MongoUserDirectory(), channels })],
  };
}

export type HttpDependencies = ReturnType<typeof buildHttpDependencies>;
```

This is dependency injection with no library: constructors receive interfaces, one function creates the objects. You get the same benefits a DI container gives (swap implementations, inject fakes, see the whole object graph) and none of the costs (decorators, reflection metadata, errors at runtime instead of compile time). The TypeScript compiler checks the wiring.

The same file builds two graphs: the **HTTP dependencies** for the API process and the **event handlers** for the worker process. The API never sends emails; it only records that something happened.

## Design patterns that earn their place

Patterns are useful vocabulary when they name a solution you actually need. These are the ones a backend like this needs, and where they live:

| Pattern | Problem | Where |
| --- | --- | --- |
| **Repository** | Business code coupled to queries | `TaskRepository` and its two implementations |
| **Adapter** | A provider SDK's shape leaking into your code | `EmailChannel` adapts a `Notification` to the `Mailer` port |
| **Strategy** | One job, several interchangeable ways to do it | `NotificationChannel` (email, Slack…) |
| **Decorator** | Adding behavior without changing a class or its callers | `CachedWorkspaceAccess` wraps `MongoWorkspaceAccess` |
| **Observer** | Reacting to events without the source knowing the listeners | `onTaskAssigned` subscribes to `task.assigned` |
| **Unit of Work** | Several writes that must succeed or fail together | `TransactionRunner` |
| **Transactional Outbox** | Reliable side effects after a database write | `OutboxEventPublisher` + `OutboxRelay` |
| **Composition Root** | Knowing which implementation backs each interface | `container.ts` |

Absent on purpose: **Singleton** (module-level state makes tests order-dependent and breaks when you scale out) and **Service Locator** (a global `container.get()` hides dependencies that constructors make explicit).

### Decorator: caching without touching the service

Every request checks the user's role in the workspace. That is one indexed query, but at a few thousand requests per second it adds up. A decorator implements the same interface, wraps the real implementation and adds a short-lived cache. No caller changes; the composition root opts in.

`apps/api/src/modules/workspaces/cached-workspace-access.ts`

```ts
import type { WorkspaceAccess, WorkspaceRole } from "./workspace-access.js";

type Entry = { role: WorkspaceRole | null; expiresAt: number };

/**
 * Decorator: same interface as the class it wraps, plus a short in-process cache.
 * Callers cannot tell the difference, and nothing else in the codebase changes.
 * Trade-off: a removed member keeps access for up to `ttlMs`. Keep it short.
 */
export class CachedWorkspaceAccess implements WorkspaceAccess {
  private readonly cache = new Map<string, Entry>();

  constructor(
    private readonly inner: WorkspaceAccess,
    private readonly opts: { ttlMs: number; maxEntries: number } = { ttlMs: 5_000, maxEntries: 10_000 },
    private readonly now: () => number = Date.now,
  ) {}

  async getRole(workspaceId: string, userId: string): Promise<WorkspaceRole | null> {
    const key = `${workspaceId}:${userId}`;
    const hit = this.cache.get(key);
    if (hit && hit.expiresAt > this.now()) return hit.role;

    const role = await this.inner.getRole(workspaceId, userId);
    this.cache.delete(key); // re-insert at the end: Map keeps insertion order
    this.cache.set(key, { role, expiresAt: this.now() + this.opts.ttlMs });
    if (this.cache.size > this.opts.maxEntries) {
      const oldest = this.cache.keys().next().value;
      if (oldest !== undefined) this.cache.delete(oldest);
    }
    return role;
  }
}
```

Be explicit about the trade-off: a member removed from a workspace keeps access for up to `ttlMs` on each instance. Five seconds is usually acceptable; for sensitive actions, call the undecorated implementation. When several instances must share the cache or invalidate it together, move it to Redis behind the same interface.

### Strategy and Adapter: notification channels

Notifications are a classic open/closed case: today email, tomorrow Slack, next quarter SMS. Each channel is a strategy behind one interface, and the email channel is also an adapter that converts our `Notification` into whatever the email provider's SDK expects.

`apps/api/src/modules/notifications/channels.ts`

```ts
import { logger } from "../../shared/logger.js";
import type { UserContact } from "../users/user-directory.js";

export type Notification = {
  /** Stable per event: lets providers (and us) drop duplicates from at-least-once delivery. */
  idempotencyKey: string;
  to: UserContact;
  subject: string;
  text: string;
};

/**
 * Strategy: each channel is one interchangeable way of delivering a notification.
 * Adding SMS or Teams means adding a class and registering it in the composition root;
 * the code that sends notifications does not change (open/closed principle).
 */
export interface NotificationChannel {
  readonly name: string;
  send(notification: Notification): Promise<void>;
}

/** Port for whichever email provider you use (SES, Resend, Postmark...). */
export interface Mailer {
  send(message: { to: string; subject: string; text: string; idempotencyKey: string }): Promise<void>;
}

/** Adapter: translates our Notification into the Mailer's message format. */
export class EmailChannel implements NotificationChannel {
  readonly name = "email";
  constructor(private readonly mailer: Mailer) {}

  send(n: Notification): Promise<void> {
    return this.mailer.send({ to: n.to.email, subject: n.subject, text: n.text, idempotencyKey: n.idempotencyKey });
  }
}

export class SlackWebhookChannel implements NotificationChannel {
  readonly name = "slack";
  constructor(
    private readonly webhookUrl: string,
    private readonly fetchFn: typeof fetch = fetch,
  ) {}

  async send(n: Notification): Promise<void> {
    const res = await this.fetchFn(this.webhookUrl, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ text: `*${n.subject}* (${n.to.name})\n${n.text}` }),
      signal: AbortSignal.timeout(5_000), // never wait forever on a third party
    });
    if (!res.ok) throw new Error(`Slack webhook responded ${res.status}`);
  }
}

/** Development mailer: logs instead of sending. */
export class ConsoleMailer implements Mailer {
  async send(message: { to: string; subject: string }): Promise<void> {
    logger.info({ to: message.to, subject: message.subject }, "Email (not sent in development)");
  }
}
```

Two details that matter in production: the Slack call has a **timeout** (`AbortSignal.timeout`), because a third party that hangs must not hang your worker; and every notification carries an **idempotency key** derived from the event id, because delivery is at-least-once (see the outbox).

## Transactions without leaking Mongoose

Updating a task and recording its event must be atomic. MongoDB supports multi-document transactions on replica sets, but passing a `session` through every service and repository call couples them to Mongoose. The fix is a port with one method:

`apps/api/src/shared/transaction.ts`

```ts
import mongoose from "mongoose";

/**
 * Port: "run this unit of work atomically". Services use it without importing Mongoose,
 * and unit tests replace it with an implementation that just calls `work()`.
 */
export interface TransactionRunner {
  run<T>(work: () => Promise<T>): Promise<T>;
}

/**
 * MongoDB implementation. With `transactionAsyncLocalStorage` enabled (see database/connection.ts),
 * every Mongoose operation inside `work` joins the session automatically, so repositories do not
 * need a `session` parameter. Mongoose retries `work` on transient transaction errors:
 * keep side effects that are not database writes (emails, HTTP calls) out of it.
 */
export class MongoTransactionRunner implements TransactionRunner {
  constructor(private readonly connection: mongoose.Connection = mongoose.connection) {}

  run<T>(work: () => Promise<T>): Promise<T> {
    return this.connection.transaction(() => work());
  }
}
```

The Mongo adapter relies on a Mongoose feature that removes the session plumbing: with `transactionAsyncLocalStorage` enabled, every Mongoose operation that runs inside `connection.transaction()` joins the session automatically, through Node's `AsyncLocalStorage`.

`apps/api/src/database/connection.ts`

```ts
import mongoose from "mongoose";
import { logger } from "../shared/logger.js";

mongoose.set("strictQuery", true);
// Operations inside connection.transaction() pick up the session automatically.
mongoose.set("transactionAsyncLocalStorage", true);

export async function connectDatabase(uri: string, opts: { maxPoolSize?: number } = {}): Promise<void> {
  mongoose.connection.on("disconnected", () => logger.warn("MongoDB disconnected"));
  await mongoose.connect(uri, {
    serverSelectionTimeoutMS: 10_000,
    // Per process. Total connections = instances × maxPoolSize: size it against your cluster limit.
    maxPoolSize: opts.maxPoolSize ?? 20,
  });
  logger.info("MongoDB connected");
}

export function isDatabaseReady(): boolean {
  return mongoose.connection.readyState === mongoose.ConnectionStates.connected;
}

export async function disconnectDatabase(): Promise<void> {
  await mongoose.disconnect();
}
```

Rules for transactions in a scalable system:

- **Keep them short.** A transaction holds resources until it commits; MongoDB aborts transactions that run longer than 60 seconds by default. Read, decide, write, commit.
- **No external calls inside.** Mongoose may **retry the whole callback** on transient errors. An email sent inside it can be sent twice, or sent for a change that was rolled back. External effects go through the outbox.
- **In unit tests, replace the runner** with `{ run: (work) => work() }`. The transactional behavior itself is covered by an integration test that forces a failure and checks that nothing was half-written (shown in the testing section).

## The transactional outbox: reliable side effects

When a task is assigned, the assignee should be notified. The naive implementation sends the email right after saving. That has two failure modes, and both happen in production:

1. The save succeeds, the process crashes or the email provider is down: **the notification is lost.**
2. The email is sent, then the transaction aborts: **the user is notified about something that did not happen.**

The **transactional outbox** solves both. "Publishing" an event means inserting it into an `outbox` collection **in the same transaction** as the business change. A separate process, the relay, reads pending events and delivers them, retrying until it succeeds.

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

*Write and event commit together. Delivery happens afterwards, at least once, from a separate process.*

The publisher is an insert:

`apps/api/src/outbox/outbox.publisher.ts`

```ts
import type { DomainEvent, EventPublisher } from "../shared/events.js";
import { OutboxModel } from "./outbox.model.js";

/**
 * Transactional outbox: "publishing" is an insert into the outbox collection. Called inside
 * TransactionRunner.run(), it commits or rolls back together with the business write.
 * A separate relay delivers the events afterwards.
 */
export class OutboxEventPublisher implements EventPublisher {
  async publish(event: DomainEvent): Promise<void> {
    await OutboxModel.create({ _id: event.id, type: event.type, payload: event.payload, occurredAt: event.occurredAt });
  }
}
```

The outbox model stores delivery state, a lease and a retry schedule, plus a TTL index that removes delivered events after a week:

`apps/api/src/outbox/outbox.model.ts`

```ts
import { Schema, model, type InferSchemaType } from "mongoose";

const outboxSchema = new Schema(
  {
    _id: { type: String, required: true }, // the event id
    type: { type: String, required: true },
    payload: { type: Schema.Types.Mixed, required: true },
    occurredAt: { type: Date, required: true },
    status: { type: String, enum: ["pending", "processing", "done", "failed"], default: "pending", required: true },
    attempts: { type: Number, default: 0, required: true },
    availableAt: { type: Date, default: () => new Date(), required: true }, // retry backoff
    lockedUntil: { type: Date, default: null }, // lease: a crashed worker's claim expires
    lastError: { type: String },
    processedAt: { type: Date },
  },
  { versionKey: false, minimize: false },
);

outboxSchema.index({ status: 1, availableAt: 1 });
outboxSchema.index({ status: 1, lockedUntil: 1 });
// Delivered events are kept for a week for debugging, then removed by MongoDB.
outboxSchema.index({ processedAt: 1 }, { expireAfterSeconds: 7 * 24 * 60 * 60, partialFilterExpression: { status: "done" } });

export type OutboxDocument = InferSchemaType<typeof outboxSchema> & { _id: string };
export const OutboxModel = model("OutboxEvent", outboxSchema, "outbox");
```

The relay claims events with an atomic `findOneAndUpdate`, so **several worker processes can run at once** without two of them processing the same event concurrently. A claim is a lease: if a worker dies mid-delivery, the lease expires and another worker picks the event up. Failures go back to `pending` with exponential backoff, and after `maxAttempts` the event is parked as `failed` for a human to inspect.

`apps/api/src/outbox/outbox.relay.ts`

```ts
import { setTimeout as delay } from "node:timers/promises";
import type { DomainEvent, EventHandlers } from "../shared/events.js";
import { logger } from "../shared/logger.js";
import { OutboxModel, type OutboxDocument } from "./outbox.model.js";

export type RelayOptions = { pollIntervalMs: number; batchSize: number; leaseMs: number; maxAttempts: number };
const DEFAULTS: RelayOptions = { pollIntervalMs: 1000, batchSize: 50, leaseMs: 30_000, maxAttempts: 8 };

/**
 * Delivers outbox events to their handlers, at least once. Claims are atomic, so any number
 * of worker processes can run the relay at the same time without delivering an event twice
 * concurrently. Handlers must be idempotent: after a crash, an event can be delivered again.
 */
export class OutboxRelay {
  private readonly opts: RelayOptions;
  private loop: Promise<void> | null = null;
  private stopping = false;

  constructor(
    private readonly handlers: EventHandlers,
    opts: Partial<RelayOptions> = {},
  ) {
    this.opts = { ...DEFAULTS, ...opts };
  }

  /** Processes up to one batch. Returns how many events were handled. Used by start() and by tests. */
  async processBatch(): Promise<number> {
    let handled = 0;
    while (handled < this.opts.batchSize && !this.stopping) {
      const event = await this.claimNext();
      if (!event) break;
      await this.deliver(event);
      handled++;
    }
    return handled;
  }

  start(): void {
    this.stopping = false;
    this.loop ??= (async () => {
      while (!this.stopping) {
        try {
          if ((await this.processBatch()) === 0) await delay(this.opts.pollIntervalMs);
        } catch (err) {
          logger.error({ err }, "Outbox relay iteration failed");
          await delay(this.opts.pollIntervalMs);
        }
      }
    })();
  }

  /** Finishes the event in progress, then stops. Call it on SIGTERM. */
  async stop(): Promise<void> {
    this.stopping = true;
    await this.loop;
    this.loop = null;
  }

  private claimNext(): Promise<OutboxDocument | null> {
    const now = new Date();
    return OutboxModel.findOneAndUpdate(
      {
        $or: [
          { status: "pending", availableAt: { $lte: now } },
          { status: "processing", lockedUntil: { $lt: now } }, // lease expired: the worker died
        ],
      },
      { $set: { status: "processing", lockedUntil: new Date(now.getTime() + this.opts.leaseMs) }, $inc: { attempts: 1 } },
      { sort: { availableAt: 1 }, returnDocument: "after" },
    ).lean<OutboxDocument>();
  }

  private async deliver(doc: OutboxDocument): Promise<void> {
    const event: DomainEvent = { id: doc._id, type: doc.type, occurredAt: doc.occurredAt, payload: doc.payload as Record<string, unknown> };
    try {
      for (const handle of this.handlers[event.type] ?? []) await handle(event);
      await OutboxModel.updateOne({ _id: doc._id }, { $set: { status: "done", processedAt: new Date(), lockedUntil: null } });
    } catch (err) {
      const giveUp = doc.attempts >= this.opts.maxAttempts;
      const backoffMs = Math.min(1000 * 2 ** doc.attempts, 15 * 60_000); // 2s, 4s, 8s ... capped at 15 min
      await OutboxModel.updateOne(
        { _id: doc._id },
        {
          $set: {
            status: giveUp ? "failed" : "pending",
            availableAt: new Date(Date.now() + backoffMs),
            lockedUntil: null,
            lastError: err instanceof Error ? err.message : String(err),
          },
        },
      );
      logger.warn({ err, eventId: event.id, type: event.type, attempts: doc.attempts, giveUp }, "Outbox delivery failed");
    }
  }
}
```

The handler is an **observer**: the tasks module does not know it exists. It parses the payload with Zod, because events are stored data that outlive the code that wrote them, and it skips cases where retrying will not help.

`apps/api/src/modules/notifications/on-task-assigned.ts`

```ts
import type { EventHandler } from "../../shared/events.js";
import { TaskAssignedPayload } from "../tasks/task.events.js";
import type { UserDirectory } from "../users/user-directory.js";
import type { NotificationChannel } from "./channels.js";

/** Observer: reacts to task.assigned. The tasks module does not know this handler exists. */
export function onTaskAssigned(deps: { users: UserDirectory; channels: NotificationChannel[] }): EventHandler {
  return async (event) => {
    const p = TaskAssignedPayload.parse(event.payload);
    if (p.assigneeId === p.assignedBy) return; // nobody needs to be told they assigned themselves

    const to = await deps.users.findContact(p.assigneeId);
    if (!to) return; // user deleted since: nothing to deliver, and retrying will not help

    const notification = { idempotencyKey: event.id, to, subject: `New task: ${p.title}`, text: `You were assigned "${p.title}".` };
    // If one channel fails the relay retries the event; the idempotency key prevents duplicates downstream.
    await Promise.all(deps.channels.map((channel) => channel.send(notification)));
  };
}
```

The worker is a second entry point in the same codebase and the same container image:

`apps/api/src/worker.ts`

```ts
import { loadEnv } from "./config/env.js";
import { buildEventHandlers } from "./container.js";
import { connectDatabase, disconnectDatabase } from "./database/connection.js";
import { OutboxRelay } from "./outbox/outbox.relay.js";
import { logger } from "./shared/logger.js";

// Same codebase and image as the API, different entry point: scale it independently.
const env = loadEnv();
await connectDatabase(env.MONGODB_URI, { maxPoolSize: 5 });

const relay = new OutboxRelay(buildEventHandlers(env), { pollIntervalMs: env.OUTBOX_POLL_INTERVAL_MS });
relay.start();
logger.info("Outbox relay started");

async function shutdown(signal: string): Promise<void> {
  logger.info({ signal }, "Stopping outbox relay");
  await relay.stop(); // finish the event in progress; unfinished claims expire and are retried
  await disconnectDatabase();
  process.exit(0);
}

process.once("SIGTERM", () => void shutdown("SIGTERM"));
process.once("SIGINT", () => void shutdown("SIGINT"));
```

Delivery is **at least once**, never exactly once: a worker can send the email and crash before marking the event done. Design for it. Handlers must be idempotent, which is why the notification carries `event.id` as its idempotency key; most email and messaging APIs accept one. When several independent services need the same events, keep the outbox and have the relay publish to a broker (SQS, RabbitMQ, Kafka) instead of calling handlers directly.

## Optimistic concurrency with ETag and If-Match

Two people open the same task. Alice changes the status, Bob changes the title from his stale copy, and Bob's save overwrites Alice's change. Nobody gets an error. This is the **lost update** problem, and every multi-user application has it.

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

*The version travels as an ETag. A stale write matches no document and fails loudly with 412.*

The solution has three parts:

1. **A version field** on the document, incremented on every write (`version` in the task model; Mongoose's own `__v` only protects array changes made with `save()`).
2. **A conditional write**: `findOneAndUpdate({ _id, version })`. If someone else saved first, the filter matches nothing and the repository returns `null`. This check runs in the database, so it is correct across any number of API instances.
3. **HTTP semantics** clients already understand: `GET` returns the version as an `ETag`; `PATCH` must send it back in `If-Match`.

`apps/api/src/shared/etag.ts`

```ts
import { AppError } from "./errors.js";

/** The version is the entity tag: it changes on every write. */
export function etag(version: number): string {
  return `"${version}"`;
}

/** Parses If-Match into the version the client expects to overwrite. */
export function requireIfMatch(header: string | undefined): number {
  if (header === undefined) throw AppError.preconditionRequired();
  const match = /^(?:W\/)?"(\d+)"$/.exec(header.trim());
  if (!match) throw AppError.badRequest('If-Match must be an ETag such as "3"');
  return Number(match[1]);
}
```

`apps/api/src/modules/tasks/task.controller.ts`

```ts
import type { Request, Response } from "express";
import { etag, requireIfMatch } from "../../shared/etag.js";
import type { TaskService } from "./task.service.js";
import type { CreateTaskInput, ListTasksQuery, ProjectTasksParams, TaskDto, TaskPageDto, TaskParams, UpdateTaskInput } from "./task.schemas.js";

/** HTTP in, HTTP out. Headers and status codes are decided here, rules are not. */
export class TaskController {
  constructor(private readonly service: TaskService) {}

  create = async (req: Request<ProjectTasksParams, TaskDto, CreateTaskInput>, res: Response<TaskDto>) => {
    const task = await this.service.create(req.params.workspaceId, req.params.projectId, req.body, req.user!);
    res.status(201).set("ETag", etag(task.version)).json(task);
  };

  list = async (req: Request<ProjectTasksParams, TaskPageDto, unknown, ListTasksQuery>, res: Response<TaskPageDto>) => {
    res.json(await this.service.list(req.params.workspaceId, req.params.projectId, req.query, req.user!));
  };

  get = async (req: Request<TaskParams, TaskDto>, res: Response<TaskDto>) => {
    const task = await this.service.get(req.params.workspaceId, req.params.taskId, req.user!);
    res.set("ETag", etag(task.version)).json(task);
  };

  update = async (req: Request<TaskParams, TaskDto, UpdateTaskInput>, res: Response<TaskDto>) => {
    const expectedVersion = requireIfMatch(req.get("if-match"));
    const task = await this.service.update(req.params.workspaceId, req.params.taskId, req.body, expectedVersion, req.user!);
    res.set("ETag", etag(task.version)).json(task);
  };
}
```

The resulting contract, defined by HTTP (RFC 9110 and RFC 6585):

| Request | Response |
| --- | --- |
| `PATCH` without `If-Match` | **428 Precondition Required** |
| `PATCH` with an outdated `If-Match` | **412 Precondition Failed**: reload and re-apply |
| `PATCH` with the current `If-Match` | **200** with the new `ETag` |

On the frontend, a 412 should reload the task and show the user what changed rather than retrying blindly. Remember to list `ETag` in CORS `exposedHeaders`, or the browser hides it from your JavaScript.

## Idempotent POST requests

A mobile app sends `POST /tasks`, the server creates the task, and the response is lost in a tunnel. The app retries. Without protection you now have two tasks; for payments or orders, two charges.

`GET`, `PUT` and `DELETE` are idempotent by definition; `POST` is not. The standard fix, used by most payment APIs and described in an IETF draft, is the **`Idempotency-Key`** header: the client generates a unique key per logical operation and sends the same key on every retry.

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

*The unique index on the key is the lock. Retries get the stored response instead of a second write.*

`apps/api/src/middleware/idempotency.ts`

```ts
import { createHash } from "node:crypto";
import type { RequestHandler } from "express";
import { AppError } from "../shared/errors.js";
import { logger } from "../shared/logger.js";

export type StoredResponse = { status: number; body: unknown };
export type IdempotencyRecord = { fingerprint: string; response: StoredResponse | null };

/** Port. The Mongo implementation lives in database/idempotency.store.ts. */
export interface IdempotencyStore {
  /** Atomically reserves the key. Returns the existing record if the key was already used. */
  reserve(id: string, fingerprint: string): Promise<IdempotencyRecord | null>;
  complete(id: string, response: StoredResponse): Promise<void>;
  release(id: string): Promise<void>;
}

const KEY_FORMAT = /^[\w-]{8,128}$/;

/**
 * Makes unsafe requests safe to retry. A client sends `Idempotency-Key: <uuid>`; the first request
 * runs, later ones with the same key and payload get the stored response instead of a second write.
 * Mount it after authentication and validation.
 */
export function idempotency(store: IdempotencyStore): RequestHandler {
  return async (req, res, next) => {
    const key = req.get("idempotency-key");
    if (key === undefined) return next(); // optional; make it required on payment-like endpoints
    if (!KEY_FORMAT.test(key)) throw AppError.badRequest("Idempotency-Key must be 8-128 characters: letters, digits, _ or -");

    // Keys are scoped per user: two users can never collide or read each other's responses.
    const id = `${req.user?.id ?? "anonymous"}:${key}`;
    const fingerprint = createHash("sha256")
      .update(`${req.method} ${req.originalUrl}\n${JSON.stringify(req.body ?? null)}`)
      .digest("hex");

    const existing = await store.reserve(id, fingerprint);
    if (existing) {
      if (existing.fingerprint !== fingerprint) {
        throw new AppError(422, "IDEMPOTENCY_KEY_REUSED", "This Idempotency-Key was already used with a different request");
      }
      if (!existing.response) throw AppError.conflict("A request with this Idempotency-Key is still being processed");
      res.set("Idempotent-Replayed", "true");
      res.status(existing.response.status).json(existing.response.body);
      return;
    }

    // Capture the body the handler sends so it can be replayed.
    let body: unknown;
    const json = res.json.bind(res);
    res.json = (payload: unknown) => {
      body = payload;
      return json(payload);
    };
    res.on("finish", () => {
      // 5xx: release the key so the client can retry. Anything else is final and replayable.
      const done = res.statusCode >= 500 ? store.release(id) : store.complete(id, { status: res.statusCode, body });
      done.catch((err: unknown) => logger.error({ err }, "Could not persist idempotency record"));
    });
    next();
  };
}
```

The store uses MongoDB's unique `_id` as an atomic lock and a TTL index to forget keys after 24 hours:

`apps/api/src/database/idempotency.store.ts`

```ts
import { Schema, model } from "mongoose";
import type { IdempotencyRecord, IdempotencyStore, StoredResponse } from "../middleware/idempotency.js";

const idempotencySchema = new Schema(
  {
    _id: { type: String, required: true }, // "<userId>:<key>": the unique index does the locking
    fingerprint: { type: String, required: true },
    response: { type: Schema.Types.Mixed, default: null },
    createdAt: { type: Date, default: () => new Date(), expires: 60 * 60 * 24 }, // keys live 24 h
  },
  { versionKey: false, minimize: false },
);

const IdempotencyModel = model("IdempotencyKey", idempotencySchema);

export class MongoIdempotencyStore implements IdempotencyStore {
  async reserve(id: string, fingerprint: string): Promise<IdempotencyRecord | null> {
    try {
      await IdempotencyModel.create({ _id: id, fingerprint });
      return null; // reserved: this request goes ahead
    } catch (err) {
      if ((err as { code?: unknown }).code !== 11000) throw err;
      const existing = await IdempotencyModel.findById(id).lean<IdempotencyRecord>();
      return existing ?? { fingerprint, response: null }; // expired between the two calls: treat as in progress
    }
  }

  async complete(id: string, response: StoredResponse): Promise<void> {
    await IdempotencyModel.updateOne({ _id: id }, { $set: { response } });
  }

  async release(id: string): Promise<void> {
    await IdempotencyModel.deleteOne({ _id: id });
  }
}
```

Design notes:

- **Keys are scoped per user**, so one user cannot replay or collide with another user's key.
- **The fingerprint** (method, URL and body) catches a client bug that reuses a key for a different request: 422 instead of a wrong replay.
- **5xx responses release the key**, so a retry after a server error runs again. 4xx responses are stored: retrying an invalid request should give the same answer.
- **It is mounted after authentication and validation**, so invalid requests never reserve a key.
- **Limitation:** the key record and the business write are separate operations. If the process dies between them, the key stays "in progress" until it expires. For money-moving endpoints, write the key inside the same transaction as the business change.

## Cursor pagination that stays fast

`?page=500&limit=20` turns into `skip(9980)`, and MongoDB still walks the first 9,980 index entries to skip them. It gets slower as data grows, and when rows are inserted while a user pages, items shift between pages: some are shown twice, others never.

**Keyset (cursor) pagination** asks for "the items after the last one I saw" instead. With a sort on `createdAt` and `_id` as a tie-breaker, the query is an index range scan whose cost does not depend on how deep the page is:

| | Offset (`skip`) | Cursor (keyset) |
| --- | --- | --- |
| Cost of page N | Grows with N | Constant, one index seek |
| Inserts while paging | Duplicates and gaps | Stable |
| Jump to page 37 | Yes | No (next/previous only) |
| Best for | Small admin tables | Feeds, infinite scroll, APIs, exports |

The cursor is opaque to clients: base64url JSON that they pass back unchanged. Decoding happens in the Zod schema, so a tampered cursor is a 400 like any other invalid input:

`apps/api/src/shared/cursor.ts`

```ts
import { z } from "zod";

/** Position after the last item of a page, for lists sorted by createdAt desc, id desc. */
export type Cursor = { createdAt: Date; id: string };

export function encodeCursor(c: Cursor): string {
  return Buffer.from(JSON.stringify({ t: c.createdAt.toISOString(), id: c.id })).toString("base64url");
}

const CursorPayload = z.object({ t: z.iso.datetime(), id: z.string().regex(/^[a-f\d]{24}$/i) });

/** Opaque to clients: they pass back what they received. Invalid cursors fail validation (400). */
export const cursorParam = z
  .string()
  .max(256)
  .transform((raw, ctx) => {
    try {
      const { t, id } = CursorPayload.parse(JSON.parse(Buffer.from(raw, "base64url").toString("utf8")));
      return { createdAt: new Date(t), id } satisfies Cursor;
    } catch {
      ctx.addIssue({ code: "custom", message: "Invalid cursor" });
      return z.NEVER;
    }
  });
```

The repository query you saw earlier fetches `limit + 1` documents to know whether there is a next page without a separate `count`. The compound index `{ workspaceId, projectId, createdAt: -1, _id: -1 }` matches the filter and the sort exactly. Check it with `explain("executionStats")`: you want an `IXSCAN` and `totalDocsExamined` close to `limit`.

## Observability: a request id everywhere

With one instance you can read the log file. With six, a single failing request leaves lines in one of them, among thousands of others. Every log line needs the request id, including lines written deep inside a service that never sees `req`.

Node's `AsyncLocalStorage` carries a value through every `await` of a request without passing it as a parameter:

`apps/api/src/shared/request-context.ts`

```ts
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";
import type { RequestHandler } from "express";

type RequestContext = { requestId: string };

const storage = new AsyncLocalStorage<RequestContext>();
const VALID_ID = /^[\w-]{1,64}$/;

/** The id of the request being handled, from anywhere in the call stack. */
export function getRequestId(): string | undefined {
  return storage.getStore()?.requestId;
}

/**
 * First middleware in the chain. Reuses a trusted upstream X-Request-Id (load balancer,
 * API gateway) or creates one, and makes it available to everything that runs afterwards.
 */
export const requestContext: RequestHandler = (req, res, next) => {
  const incoming = req.get("x-request-id");
  const requestId = incoming && VALID_ID.test(incoming) ? incoming : randomUUID();
  res.set("X-Request-Id", requestId);
  storage.run({ requestId }, next);
};
```

The logger reads it through Pino's `mixin`, so `logger.warn(...)` anywhere in the call stack includes the id automatically:

`apps/api/src/shared/logger.ts`

```ts
import { pino } from "pino";
import { getRequestId } from "./request-context.js";

export const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",
  redact: ["req.headers.authorization", "req.headers.cookie", "*.password", "*.token"],
  // Every log line written while handling a request carries its id, even from deep inside a service.
  mixin() {
    const requestId = getRequestId();
    return requestId ? { requestId } : {};
  },
});
```

The same id is returned in the `X-Request-Id` header and in every error envelope. When a user reports an error, they can send you the id, and one log query finds every line of that request. If your load balancer or API gateway already generates an id, the middleware reuses it, so the trace spans both. When one user action crosses several services, add OpenTelemetry, which propagates trace context the same way.

## Scaling out: stateless instances, health checks and graceful shutdown

Horizontal scaling means running N identical copies behind a load balancer. That only works if any instance can serve any request:

- **No user state in memory.** Sessions, rate-limit counters and caches that must be consistent go to MongoDB or Redis. The only in-memory state above is the access cache, which is safe because it is short-lived and per-instance.
- **No side effects that assume one process.** Scheduled jobs and event delivery run in workers that coordinate through the database (the outbox's atomic claims), not in every API instance.
- **One Node.js process per container.** Let the orchestrator run more containers instead of using the `cluster` module inside one; health checks, memory limits and restarts stay per process.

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

*One image, two entry points, each tier scaled on its own signal.*

### Liveness vs. readiness

Orchestrators ask two different questions, and mixing them up causes outages:

`apps/api/src/app.ts`

```ts
  // Liveness: the process is up. Never check dependencies here, or a database blip restarts every pod.
  app.get("/health/live", (_req, res) => {
    res.json({ status: "ok" });
  });
  // Readiness: send me traffic. The load balancer stops routing to this instance when it fails.
  app.get("/health/ready", (_req, res) => {
    const ready = isReady();
    res.status(ready ? 200 : 503).json({ status: ready ? "ready" : "unavailable" });
  });
```

If liveness checked the database, a 30-second database failover would make the orchestrator restart every API instance at once, turning a blip into an outage. Readiness is what takes an instance out of rotation, while it starts, while the database is unreachable, and while it shuts down.

### Graceful shutdown

Every deploy and every scale-down sends `SIGTERM` to running instances. An API that exits immediately drops in-flight requests; one that ignores the signal is killed after the grace period (30 seconds by default in Kubernetes). The sequence that avoids both:

`apps/api/src/server.ts`

```ts
import { setTimeout as delay } from "node:timers/promises";
import { createApp } from "./app.js";
import { loadEnv } from "./config/env.js";
import { connectDatabase, disconnectDatabase, isDatabaseReady } from "./database/connection.js";
import { logger } from "./shared/logger.js";

const env = loadEnv();
await connectDatabase(env.MONGODB_URI, { maxPoolSize: env.MONGODB_MAX_POOL_SIZE });

let shuttingDown = false;
const app = createApp(env, { isReady: () => !shuttingDown && isDatabaseReady() });
const server = app.listen(env.PORT, () => logger.info(`API listening on port ${env.PORT}`));

// Keep idle connections open longer than the load balancer does (60 s on most), or it will
// reuse a socket Node just closed and return 502s under load.
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;
server.requestTimeout = 30_000;

async function shutdown(signal: string): Promise<void> {
  if (shuttingDown) return;
  shuttingDown = true; // readiness now answers 503
  logger.info({ signal }, "Shutting down");
  const force = setTimeout(() => {
    logger.error("Graceful shutdown timed out");
    process.exit(1);
  }, env.SHUTDOWN_TIMEOUT_MS);
  force.unref();

  await delay(env.SHUTDOWN_DELAY_MS); // let the load balancer notice and stop sending traffic
  await new Promise<void>((resolve) => server.close(() => resolve())); // finish in-flight requests
  await disconnectDatabase();
  logger.info("Shutdown complete");
  process.exit(0);
}

process.once("SIGTERM", () => void shutdown("SIGTERM"));
process.once("SIGINT", () => void shutdown("SIGINT"));
```

1. **Fail readiness** so the load balancer stops sending new requests.
2. **Wait** (`SHUTDOWN_DELAY_MS`, a few seconds in production) for the load balancer to notice.
3. **`server.close()`**: stop accepting connections and let in-flight requests finish. Since Node.js 19 it also closes idle keep-alive connections.
4. **Close the database pool** and exit with code 0.
5. **A hard timeout** shorter than the platform's grace period, so a stuck request cannot block the deploy.

Before publishing, we ran exactly this: the compiled API and worker against a MongoDB replica set, a request through the outbox, then `SIGTERM`. Readiness switched to 503 during the drain, the worker finished its event, and both processes exited with code 0.

### Two settings that cause 502s and pool exhaustion

- **`keepAliveTimeout`.** Node closes idle connections after 5 seconds by default; many load balancers (AWS ALB, for example) keep them for 60. The load balancer then reuses a socket Node just closed and returns a 502 under load. Set Node's value higher than the load balancer's, and `headersTimeout` slightly above that.
- **`maxPoolSize`.** It is per process. Ten instances with a pool of 20 open up to 200 connections, plus the workers. Size it against your cluster's connection limit before autoscaling, not after.

## Testing a scalable backend

The architecture pays for itself in tests. Each layer is tested at the cheapest level that can catch its bugs:

| Level | What it proves | Speed | In this module |
| --- | --- | --- | --- |
| Domain unit | Workflow rules | Microseconds | `task.entity.test.ts`, no setup at all |
| Service unit | Orchestration, authorization, events | Milliseconds | `task.service.test.ts` with in-memory fakes |
| Repository contract | Fake and real storage behave the same | Seconds | One suite, two implementations |
| HTTP integration | The real app against a real MongoDB | Seconds | Idempotency, 412/428, pagination, outbox, rollback |

Service tests need no mocking library. Fakes are a few lines because the ports are small:

`apps/api/src/modules/tasks/task.service.test.ts`

```ts
// Hand-written fakes: a few lines each, no mocking library, no database.
class FakeAccess implements WorkspaceAccess {
  constructor(private readonly roles: Record<string, WorkspaceRole>) {}
  async getRole(_workspaceId: string, userId: string) {
    return this.roles[userId] ?? null;
  }
}
class RecordingPublisher implements EventPublisher {
  readonly events: DomainEvent[] = [];
  async publish(event: DomainEvent) {
    this.events.push(event);
  }
}
const noTransaction: TransactionRunner = { run: (work) => work() };
const allProjects: ProjectLookup = { existsInWorkspace: async () => true };

const W = "a".repeat(24);
const P = "b".repeat(24);
const alice = { id: "1".repeat(24), email: "alice@example.com" };
const bob = { id: "2".repeat(24), email: "bob@example.com" };
const outsider = { id: "3".repeat(24), email: "eve@example.com" };

let events: RecordingPublisher;
let service: TaskService;

beforeEach(() => {
  events = new RecordingPublisher();
  service = new TaskService({
    tasks: new InMemoryTaskRepository(),
    projects: allProjects,
    access: new FakeAccess({ [alice.id]: "admin", [bob.id]: "member" }),
    events,
    tx: noTransaction,
    newId: () => "event-1",
    clock: () => new Date("2026-11-26T10:00:00Z"),
  });
});

describe("TaskService", () => {
  it("publishes task.assigned when a task is assigned", async () => {
    const task = await service.create(W, P, { title: "Draft", assigneeId: null }, alice);
    await service.update(W, task.id, { assigneeId: bob.id }, task.version, alice);

    expect(events.events).toEqual([
      expect.objectContaining({ id: "event-1", type: TASK_ASSIGNED, payload: expect.objectContaining({ assigneeId: bob.id, assignedBy: alice.id }) }),
    ]);
  });
```

Integration tests cover what only the real stack can prove. This one forces the outbox insert to fail (an event id that already exists) and checks that **the task change was rolled back**. It is the test that guarantees the outbox is truly transactional; we confirmed it fails as soon as the transaction runner is replaced by a plain function call.

`apps/api/src/modules/tasks/task.routes.test.ts`

```ts
  it("rolls the task change back when the event cannot be stored", async () => {
    // Same event id every time: the second outbox insert violates the primary key.
    const deps = buildHttpDependencies(env);
    const service = new TaskService({
      tasks: new MongoTaskRepository(),
      projects: new MongoProjectLookup(),
      access: new MongoWorkspaceAccess(),
      events: new OutboxEventPublisher(),
      tx: new MongoTransactionRunner(),
      newId: () => "duplicate-event-id",
    });
    const strictApp = createApp(env, { deps: { ...deps, taskController: new TaskController(service) } });
    await OutboxModel.create({ _id: "duplicate-event-id", type: "seed", payload: {}, occurredAt: new Date() });

    const { id } = await createTask("Atomic");
    const res = await request(strictApp).patch(taskUrl(id)).set("Authorization", `Bearer ${aliceToken}`).set("If-Match", '"1"').send({ assigneeId: bob.id });

    expect(res.status).toBe(409);
    expect(await TaskModel.findById(id).lean()).toMatchObject({ assigneeId: null, version: 1 }); // nothing was half-written
  });
```

And the concurrency contract, end to end over HTTP:

`apps/api/src/modules/tasks/task.routes.test.ts`

```ts
  it("requires If-Match, rejects stale versions and accepts the current one", async () => {
    const { id } = await createTask("Review contract");
    const read = await request(app).get(taskUrl(id)).set("Authorization", `Bearer ${aliceToken}`).expect(200);
    expect(read.headers.etag).toBe('"1"');

    const auth = { Authorization: `Bearer ${aliceToken}` };
    await request(app).patch(taskUrl(id)).set(auth).send({ title: "No precondition" }).expect(428);

    const ok = await request(app).patch(taskUrl(id)).set(auth).set("If-Match", read.headers.etag!).send({ status: "in_progress" });
    expect(ok.status).toBe(200);
    expect(ok.headers.etag).toBe('"2"');

    // A second client still holding version 1 loses, instead of silently overwriting.
    const stale = await request(app).patch(taskUrl(id)).set(auth).set("If-Match", '"1"').send({ title: "Overwrite" });
    expect(stale.status).toBe(412);
    expect(stale.body.error.code).toBe("PRECONDITION_FAILED");
  });
```

The full suite (36 tests in six files) runs in about four seconds, including starting a MongoDB replica set in memory.

## Common mistakes when scaling a Node.js backend

1. **Calling external services inside a database transaction.** Retries send emails twice; rollbacks leave notifications for things that never happened. Use the outbox.
2. **Sending side effects "after save" without a durable record.** A crash between the two loses them forever.
3. **Last write wins.** Without a version check, concurrent edits silently overwrite each other.
4. **Retrying `POST` without idempotency keys.** Network retries create duplicates, sometimes duplicate charges.
5. **`skip`/`limit` pagination on large or growing collections.** Slow deep pages, duplicated and missing items.
6. **Readiness and liveness on the same endpoint**, or a liveness check that depends on the database.
7. **Exiting immediately on `SIGTERM`.** Every deploy produces a burst of 502s.
8. **State in memory that must be shared**: sessions, rate limits or locks in a `Map` that only one instance can see.
9. **Interfaces and generic base classes everywhere.** Abstraction without a second implementation is just indirection.
10. **Unit tests that only test mocks.** If the fake is not verified against the real implementation, green tests prove nothing.

## Final checklist

- [ ] Domain rules in entities with no framework imports; violations return 422 with a rule code
- [ ] Services depend on ports; only `container.ts` instantiates concrete classes
- [ ] Repositories return domain objects; every fake passes the same contract tests as the real implementation
- [ ] Multi-document writes go through `TransactionRunner`; no external calls inside transactions
- [ ] Side effects go through the transactional outbox; handlers are idempotent; failed events are monitored
- [ ] Editable resources expose `ETag`; updates require `If-Match` (428/412)
- [ ] `POST` endpoints that create things accept `Idempotency-Key`
- [ ] Lists use cursor pagination backed by a matching compound index, verified with `explain()`
- [ ] Every log line and error response carries the request id
- [ ] Separate `/health/live` and `/health/ready`; graceful shutdown tested with `SIGTERM`
- [ ] `keepAliveTimeout` above the load balancer's idle timeout; `maxPoolSize` sized for the number of instances
- [ ] API and worker built from the same image, scaled on different signals

## Frequently asked questions

### Do I need a dependency injection container like InversifyJS or tsyringe in Node.js?

Usually not. Constructor injection plus one composition root file gives you the same testability with no decorators, no reflection and no runtime magic. A container starts paying off when you have hundreds of services, per-request scopes or plugin systems. Until then, a plain function that wires classes together is easier to read and to debug.

### Is clean or hexagonal architecture overkill for an Express API?

The full ceremony often is. The useful core is small: business rules in plain TypeScript with no framework imports, interfaces only where you need a second implementation (a fake for tests, a different provider), and one place that wires everything. That costs a few files and saves you from rewrites when the database, the framework or the team changes.

### When should I replace the outbox poller with a message broker such as Kafka, RabbitMQ or SQS?

When several services need to consume the same events, when you need replay or ordering guarantees per key, or when throughput exceeds what polling one collection comfortably handles. The outbox is still useful then: the relay publishes from the outbox to the broker, so writes and events stay atomic.

### Should I use optimistic or pessimistic locking with MongoDB?

Optimistic locking with a version field fits most web applications, where conflicts are rare and users can retry. It needs no locks, works across instances and maps cleanly to HTTP with ETag and If-Match. Reserve pessimistic approaches for hot records with constant contention, such as counters or inventory, where an atomic $inc or a dedicated queue is usually better.

### Should I use the Node.js cluster module to scale an Express API?

In containers, run one Node.js process per container and let the orchestrator run more containers. It keeps health checks, memory limits, restarts and logs per process simple. The cluster module or a process manager makes sense on a single VM where you manage processes yourself.

## Conclusion

A scalable backend is not a bigger server or a fashionable framework. It is a codebase where **each concern has one home**: rules in the domain, orchestration in services, infrastructure behind interfaces, wiring in one file. On top of that sit a few well-understood techniques for problems that only show up with real traffic: transactions, the outbox, version checks, idempotency keys, cursors and graceful shutdown.

None of them needs a new framework. Each one is a few dozen lines of TypeScript you can read, test and change, and that is what lets the system grow without a rewrite.

The downloadable README includes every diagram in this article and an **AI Coding Agent Instructions** section with the dependency rules and the definition of done, so Claude Code, Codex or Cursor can extend the backend without breaking its architecture. In the next part we move to the client: **modern React architecture** with components, hooks, server state and performance.

If you are scaling a product and want a team that has done this before, take a look at our [custom software solutions](https://brick-mortar.com.mx/en/custom-solutions) or [talk to us](https://brick-mortar.com.mx/en/contact).

### References

- [Express 5 documentation](https://expressjs.com/)
- [Mongoose: transactions](https://mongoosejs.com/docs/transactions.html)
- [MongoDB: transactions](https://www.mongodb.com/docs/manual/core/transactions/) and [production considerations](https://www.mongodb.com/docs/manual/core/transactions-production-consideration/)
- [MongoDB: the ESR (Equality, Sort, Range) guideline for indexes](https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-guideline/)
- [Node.js: AsyncLocalStorage](https://nodejs.org/api/async_context.html)
- [Node.js: http.Server timeouts](https://nodejs.org/api/http.html#serverkeepalivetimeout)
- [RFC 9110: HTTP Semantics, conditional requests](https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests)
- [RFC 6585: 428 Precondition Required](https://www.rfc-editor.org/rfc/rfc6585#section-3)
- [IETF draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Transactional outbox pattern (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html)
- [Kubernetes: liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Pino documentation](https://getpino.io/)
- [Zod documentation](https://zod.dev/)
