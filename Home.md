# Knotra Engine

Define AI workflows in YAML. Inspect results, approve steps and resume after restarts.

```mermaid
flowchart LR
    YAML["YAML package"] --> Engine["Knotra Engine"]
    Client["CLI / Desktop"] <-->|"HTTP + SSE"| Engine
    Engine --> Model["Models"]
    Engine --> Tools["MCP + Docker"]
    Engine <-->|"State"| DB[("PostgreSQL")]
    Engine <-->|"Files + outcomes"| Storage[("Filesystem / S3")]
```

| I want to… | Go to |
| --- | --- |
| Start the engine and run a workflow | [Getting started](Getting-started) |
| Try games, research or release review | [Examples](Examples) |
| Write a pipeline | [Pipelines](Pipelines) |
| Use commands or connect a client | [CLI](CLI) · [HTTP API](HTTP-API) |
| Understand execution and recovery | [Architecture](Architecture) |
| Configure storage, workers and backups | [Deployment](Deployment) |
| Change the engine or run checks | [Development](Development) · [Verification](Verification) |

Detailed contracts are collapsed on reference pages. Expand them when implementing or changing behavior.

[Source](https://github.com/knotra-dev/engine) · [Desktop](https://github.com/knotra-dev/desktop) · [Development workspace](https://github.com/knotra-dev/dev) · [User docs](https://knotra-dev.github.io/docs/)
