# How the engine works

```mermaid
flowchart TD
    Client["CLI / Desktop"] <-->|"HTTP + live events"| API["API"]
    API <--> DB[("PostgreSQL")]
    Scheduler["Scheduler: choose ready steps"] <--> DB
    Worker["Executor: run steps"] <--> DB
    Worker --> Tools["Models / MCP / Docker"]
    Worker --> Files[("Files / S3")]
    Files --> API
```

| Part | Job |
| --- | --- |
| API | Accept workflows, return results, serve files |
| Scheduler | Decide which steps can run next |
| Executors | Make model/tool calls and run Docker commands |
| PostgreSQL + River | Save execution state and deliver work |
| Filesystem or S3 | Keep output files and recovery records |

The local `make dev` command starts one process with all three roles. PostgreSQL comes from `make infra`; output files live under `.knotra/` in the engine checkout. See [Development](Development) for the source setup, [Getting started](Getting-started) for prebuilt containers and [Deployment](Deployment) for several servers.

## Connections and admitted runs

An engine profile defines available model connections, MCP servers, sandboxes and permission ceilings. Each pipeline selects connections and, for models, can override the connection's default model. Run admission checks capabilities and dependencies and records a resolved plan. [Resources](Resources) explains the user-facing choices.

Desktop stores desired, staged and applied connection snapshots separately. Saved credentials use OS credential storage; the child process receives environment references for the snapshot being applied. Changes queue while any run is unfinished, including paused runs and human waits. At idle, a lock shared with run admission closes the check/start race. Desktop stages the replacement child, commits the applied snapshot and releases admission. The normal engine endpoint stays stable, and Desktop refreshes its session without discarding open drafts. An explicitly selected remote engine is independent of local source settings.

External MCP discovery initializes a temporary session and lists capabilities without invoking tools. An admitted workflow uses the selected server/tool permissions and connection snapshot. Existing manual profiles can also run stdio MCP servers in Docker sandboxes.

Knotra's own [MCP control server](MCP#let-an-assistant-control-the-running-app) is a separate stdio process connected to a private local Desktop bridge. Its operations go through the live workspace and engine session, so edits are visible in the app. Pipeline/source revisions and edit guards protect concurrent changes. App request replay lasts for one app session; engine operation receipts are durable across restarts.

## What happens after a restart?

- Completed steps reuse their saved results.
- Human requests remain available.
- If the engine cannot tell whether a tool acted, check the original run before retrying. See [command reconciliation](CLI#if-a-command-loses-its-response).
- An unfinished agent workspace or stateful MCP tool session cannot be silently recreated. A run using a session shared across its steps stays on one worker process.

Docker restricts each workload's files, tools, resources, and network access. Its host allowlist filters IP addresses; it does not verify HTTP Host or TLS SNI.

[Execution code](https://github.com/knotra-dev/engine/tree/main/internal/executor) · [Scheduler](https://github.com/knotra-dev/engine/tree/main/internal/scheduler) · [Adapters](https://github.com/knotra-dev/engine/tree/main/internal/adapters)
