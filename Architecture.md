# System map

Knotra executes a frozen Pipeline package: dependencies, data contracts, checks, approvals and resource grants.
Model output can vary between runs; freezing the package does not make models deterministic.

```mermaid
flowchart TD
    Client[CLI / desktop] -->|HTTP + SSE| API[API: validate and admit]
    API --> DB[(PostgreSQL + River)]
    DB <--> Scheduler[Scheduler: graph decisions]
    DB <--> Executor[Executors: physical work]
    Executor --> Models[Model adapters]
    Executor --> MCP[MCP tools]
    Executor --> Docker[Local Docker sandboxes]
    Executor <--> Objects[(Artifacts + outcome evidence)]
    Objects --> API
    DB --> API
```

## What owns what

| Layer | Responsibility | Source |
| --- | --- | --- |
| Contract compiler | Validate YAML, schemas, CEL, references and permissions | [contract](https://github.com/knotra-dev/engine/tree/main/internal/contract) |
| API | Definitions, admission, commands, inspection, artifacts | [api](https://github.com/knotra-dev/engine/tree/main/internal/api) |
| Scheduler | Persisted graph decisions, waits, deadlines, budgets | [scheduler](https://github.com/knotra-dev/engine/tree/main/internal/scheduler) |
| River runtime | Delivery, attempt ownership, publication, maintenance | [queue](https://github.com/knotra-dev/engine/tree/main/internal/queue) |
| Executors / adapters | Models, agent loops, MCP and sandboxes | [executor](https://github.com/knotra-dev/engine/tree/main/internal/executor), [adapters](https://github.com/knotra-dev/engine/tree/main/internal/adapters) |

## Durable state

| Location | Records |
| --- | --- |
| PostgreSQL | Plans, run state, requests, budgets, receipts, journals, events, River jobs |
| S3 or shared filesystem | Immutable artifacts, outcomes, MCP recovery evidence |
| Execution host | Local sandbox staging and resources |
| Client cache | Drafts, cursors and bounded observations; never execution authority |

Admission and its River wakeup commit together. Executors save validated outcomes before publishing them to PostgreSQL.
Independent nodes can run concurrently within granted budgets; downstream nodes receive complete validated outputs.

## Boundaries to remember

- A queue retry can recover saved work; it cannot authorize repeating an uncertain external effect. Resolve unknown outcomes explicitly.
- Any run-scoped MCP session pins the **whole run** to one worker process. A process restart cannot restore that in-memory session.
- Back up PostgreSQL **and all durable objects together**, with all writers stopped. See [Deployment](https://github.com/knotra-dev/engine/wiki/Deployment#river-backup-and-restore).
- Remote API access uses TLS and one bearer-token principal. Independent-user RBAC is not implemented.
- Docker grants constrain resources, secrets and network access. IP allowlists do not inspect HTTP Host or TLS SNI.
- Schema/file validation checks structure. Content quality needs an explicit code, agent or human check.

[Execution contracts](https://github.com/knotra-dev/engine/wiki/Pipelines) · [Deployment](https://github.com/knotra-dev/engine/wiki/Deployment) · [Security policy](https://github.com/knotra-dev/engine/blob/main/SECURITY.md)

The reference below retains the full architecture and persistence details.

<details>
<summary>Knotra architecture — full reference</summary>

# Knotra architecture

A Pipeline defines dependencies, data contracts, checks and approvals. Agents choose actions within
its granted tools and limits. Every run freezes the package and configuration; a new run can still
produce different model output.

The engine supports multiple hosts sharing PostgreSQL and S3-compatible object storage. API,
scheduler and executor are separate runtime roles; CLI and desktop are HTTP/SSE clients. The stack
is Go, River and Docker, with Tauri/Rust and React for desktop.

## Execution

| Component              | Responsibility                                                              |
| ---------------------- | --------------------------------------------------------------------------- |
| Contract compiler      | Strict YAML, JSON Schema, CEL, references, dependency graph and permissions |
| API                    | Admission, immutable definitions, commands, requests, events and artifacts  |
| Scheduler              | Bounded decisions over persisted graph state, waits, deadlines and budgets  |
| River runtime          | Transactional job delivery, attempt ownership, publication and maintenance  |
| Executors and adapters | Model calls, agent loops, MCP and Docker sandboxes                          |

1. The client submits an explicit package manifest, inputs and profile reference.
2. The engine validates the package and actual resources, then freezes the execution plan.
3. Admission commits the run and River wakeup in the same PostgreSQL transaction.
4. Executors claim attempts, journal external calls and save validated results before publication.
5. State transitions, projections and subsequent deliveries commit together; clients observe them.

Scheduling lives in `internal/scheduler`, delivery in `internal/queue`, and leaf execution in
`internal/executor` and `internal/adapters`. External I/O stays outside scheduler decisions and CEL.
The agent runtime owns its model/tool conversation; human review is a separate `human` node.

Independent nodes run concurrently within profile and ancestor budgets. Model text can stream to
observers, while downstream nodes receive complete validated outputs. JSON/file validation checks
structure; substantive quality needs explicit code, agent or human checks. Automatic agent context
truncation is not implemented.

See [notation](https://github.com/knotra-dev/engine/wiki/Pipelines) for the authoritative execution and permission contracts.

## Storage

| Data                                                                                 | Storage                                      |
| ------------------------------------------------------------------------------------ | -------------------------------------------- |
| Immutable definitions/plans, execution state, budgets, requests and command receipts | PostgreSQL                                   |
| River jobs, projections and event history                                            | The same PostgreSQL database                 |
| Artifact bytes, outcome envelopes and MCP recovery evidence                          | S3-compatible object storage or shared filesystem |
| Sandbox staging                                                                      | Host-local data directory                    |
| Desktop drafts, receipts and cursors                                                 | SQLite; browser preview uses browser storage |

Client caches and bounded previews never replace authoritative execution records. Artifact bytes are
immutable and become visible after validated publication. Input uploads are visible immediately.
Object storage uses immutable conditional writes for artifacts and outcome envelopes, and ETag
conditional replacement for current MCP call records. Every role
shares the configured bucket and prefix; engine identity separates object keys. Providers must
support conditional writes and strongly consistent reads. Shared filesystems remain an option and
must support hard links, atomic rename, durable sync and consistent reads across clients.
Recovery needs PostgreSQL and the complete durable objects together; see
[backup and restore](https://github.com/knotra-dev/engine/wiki/Deployment#river-backup-and-restore).

Run `serve --role api`, `scheduler` or `executor` to scale the roles independently. The default
`all` combines them for local operation. API processes publish commands and serve HTTP/SSE;
schedulers make persisted graph decisions; executors consume physical work and own local resources.
Executors require distinct host IDs. PostgreSQL ownership and delivery queues coordinate processes;
local staging directories are never used to exchange artifacts between hosts.

## Recovery

Queue redelivery alone does not authorize repeating an external action. Completed calls and nodes
reuse saved results. An attempt saves its outcome before database publication so recovery can finish
an interrupted commit.

An unconfirmed external effect requires verification or explicit `resolve`. Arbitrary external APIs
have no exactly-once guarantee. A lost agent workspace or MCP session cannot be silently recreated
as a continuation. A workflow using any run-scoped MCP session is pinned in full to its first
owning worker process, including unrelated leaves and human waits. Its leaves can run concurrently
within that process but cannot be spread across workers. Restarting a process on the same host
does not restore its in-memory session.
Cancellation stops admission and interrupts supported active work while keeping confirmed results.
Deadlines and spent budgets survive recovery.

Saved execution formats must remain compatible across updates; automatic conversion between
incompatible versions is not promised. [Execution semantics](https://github.com/knotra-dev/engine/wiki/Reference-Execution) define retries,
unknown outcomes and cancellation; [the API](https://github.com/knotra-dev/engine/wiki/HTTP-API) defines command receipts and
reconciliation.

## Isolation and access

Docker sandboxes have explicit image, resource, network and secret grants. Nodes use separate
workspaces and exchange only declared values/artifacts. Model credentials stay in trusted adapters;
passing secrets into a sandbox requires a separate grant. MCP supports Streamable HTTP and isolated
stdio, with permission and argument checks on every call. A discovered tool schema does not make the
remote service trustworthy or immutable.

The API defaults to loopback. Remote access requires TLS and a bearer token for one trusted
principal; independent-user RBAC is not available. Docker host filtering uses pinned IP addresses,
without HTTP Host/SNI checks. See [adapter guarantees](https://github.com/knotra-dev/engine/wiki/Reference-Adapters) and
[SECURITY](https://github.com/knotra-dev/engine/blob/main/SECURITY.md).

## Observation

SSE and paginated history expose state and bounded model/tool diagnostics. Detailed observations can
have explicitly marked gaps; operation journals retain authoritative outcomes. Provider-hidden
reasoning is excluded. JSON logs and optional OTLP traces/metrics are described in
[running](https://github.com/knotra-dev/engine/wiki/Deployment#observability-and-operational-limits). Monetary estimates are not implemented.

</details>

<details>
<summary>Persistence — full reference</summary>

# Persistence

`Store` owns PostgreSQL transactions, durable command receipts, external operation journals,
budgets, requests and read projections. `Artifacts` keeps immutable bytes in S3-compatible storage
or the engine data directory, with metadata in PostgreSQL. A runtime artifact becomes visible when
its producing node commits validated outputs; uploaded inputs are visible immediately.

PostgreSQL owns authoritative execution records and River queue delivery. Execution transitions and
their client projections commit together; bounded projections never replace complete execution
values. Clients do not schedule from these projections.

## Initial schema

`schema.sql` is the complete application schema for a new database. `Store.Open` creates it once
under a transaction advisory lock; concurrent opens share the same engine identity, and reopening
preserves existing data. There is no application migration history or schema-upgrade runner. The
project has not launched, so change this schema directly. Existing databases require a stopped,
offline migration before adopting a changed schema. River initializes and manages its own queue
tables through its library.

## Queries

`queries/*.sql` contains named sqlc queries. `sqlc.yaml` reads `schema.sql` and generates the pgx/v5
methods in `db/`. Store and scheduler code pass their existing pool, connection or transaction to
`db.New`; transaction ownership, savepoints and locking remain in the calling Go code. Only
executing schema DDL stays outside generated methods. River maintains its own schema through its
migration library.

Run `make generate-sql` after editing queries or the initial schema. The Makefile pins sqlc
**1.31.1**; generated Go files are checked in, so ordinary builds need no generator.
`make check-sql` regenerates and checks for a diff, and CI runs it before Go checks. An installed
copy of the pinned version can be used with `make generate-sql SQLC=sqlc`.

River's resource ledger records ownership before sandbox creation or HTTP MCP initialization. MCP
cleanup identities contain only a frozen connection name, session ID and protocol version; resolved
credentials stay out of the ledger. Late initialization evidence must match the original owner and
cannot replace an existing identity. Live run-scoped resources remain protected after their creating
attempt ends. The executor first saves immutable initialization evidence in durable outcome storage,
then updates PostgreSQL; recovery can import a missing database identity after checking the entire
owner. Include this evidence in database/outcome backups. A lost response before
evidence publication leaves an unresolved resource intent, not a record of successful remote
cleanup.

For owned HTTP MCP execution, the same store also keeps one atomically replaced current-call
record per resource. S3 replacements use ETag preconditions so a delayed write cannot replace a newer
call record. It contains the original session/owner and JSON-RPC request ID, without call
arguments or credentials, and is saved durably before physical admission/dispatch. A confirmed reply marks
it complete. After process loss, cleanup notifies cancellation of an unconfirmed call before
deleting the recorded session. Failed notifications/deletions remain retryable. Keep current-call
records with initialization evidence in the backup; remote cancellation requires server cooperation.
Evidence reads accept the caller's context and remote requests have bounded deadlines. HTTP MCP
cleanup can run on another executor using the frozen profile and original ownership evidence;
sandbox cleanup remains local to its recorded host.

`serve --s3-bucket BUCKET` stores artifacts and outcomes in a configurable S3-compatible endpoint;
all processes share the bucket and prefix, with the engine ID appended to object keys. Immutable
objects use conditional creation: identical writers reuse checked bytes and conflicting bytes fail.
Providers must support `If-None-Match` creation, `If-Match` replacement and strongly consistent reads. Storage binding
rejects mismatched durable backends; it does not migrate existing filesystem data to S3.

Filesystem deployments can use `serve --shared-data-dir DIR`; local sandbox staging stays in
`--data-dir`. Artifact content addresses use immutable hard links, with validation of existing bytes
and file types. Confined root initialization syncs newly created parent entries. Shared filesystems
need hard links, atomic rename, durable sync and cross-client read consistency; operators must ensure
every host's mount accesses the same storage. See
[deployment](https://github.com/knotra-dev/engine/wiki/Deployment#multiple-pods-or-servers).

## Checks and recovery

Set `KNOTRA_TEST_DATABASE_URL` to enable database tests. Each test creates and removes only its own
schema:

```sh
KNOTRA_TEST_DATABASE_URL='postgres://localhost/knotra_dev?sslmode=disable' \
  go test -mod=readonly -race -count=1 ./internal/store ./internal/api
```

River recovery requires PostgreSQL plus complete immutable artifact/outcome storage, including
uncommitted envelopes and MCP evidence. SQLite in the desktop app is an independent client store.
See the [River backup procedure](https://github.com/knotra-dev/engine/wiki/Deployment#river-backup-and-restore) and
[verification](https://github.com/knotra-dev/engine/wiki/Verification) for live recovery checks.

</details>
