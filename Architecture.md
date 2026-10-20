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

The local `make dev` command starts one process with all three roles. PostgreSQL comes from `make infra`; output files live under `.knotra/` in the engine checkout. See [Getting started](Getting-started) for those commands and [Deployment](Deployment) for several servers.

## What happens after a restart?

- Completed steps reuse their saved results.
- Human requests remain available.
- If the engine cannot tell whether a tool acted, check the original run before retrying. See [command reconciliation](CLI#if-a-command-loses-its-response).
- An unfinished agent workspace or stateful MCP tool session cannot be silently recreated. A run using a session shared across its steps stays on one worker process.

Docker restricts each workload's files, tools, resources, and network access. Its host allowlist filters IP addresses; it does not verify HTTP Host or TLS SNI.

[Execution code](https://github.com/knotra-dev/engine/tree/main/internal/executor) · [Scheduler](https://github.com/knotra-dev/engine/tree/main/internal/scheduler) · [Adapters](https://github.com/knotra-dev/engine/tree/main/internal/adapters)
