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

On your laptop, one process runs all three roles. On several servers, the roles share PostgreSQL and file storage. See [Deployment](Deployment).

## What happens after a restart?

- Completed steps reuse their saved results.
- Human requests remain available.
- An uncertain external action needs an operator decision before it can continue.
- An unfinished agent workspace or run-scoped MCP session cannot be silently recreated. A run using such a session stays on one worker process.

Docker restricts each workload's files, tools, resources, and network access. Its host allowlist filters IP addresses; it does not verify HTTP Host or TLS SNI.

[Execution code](https://github.com/knotra-dev/engine/tree/main/internal/executor) · [Scheduler](https://github.com/knotra-dev/engine/tree/main/internal/scheduler) · [Adapters](https://github.com/knotra-dev/engine/tree/main/internal/adapters)
