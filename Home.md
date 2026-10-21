# Knotra

Write an AI workflow in YAML. Run it, check its results, and approve steps that need a person.

First time? Use [Desktop's guided tour](https://knotra-dev.github.io/docs/) to learn the editor, or follow [Getting started](Getting-started) to produce `greeting.txt` from the CLI. Desktop keeps saved model sources and MCP servers, lets each block select its model and tools, and can be controlled by an assistant through MCP.

```mermaid
flowchart TD
    Client["CLI or Desktop"] --> Engine["Engine"]
    Engine --> Work["Models, tools, Docker"]
    Engine --> Data[("Saved runs and files")]
```

| What do you need? | Page |
| --- | --- |
| Run your first workflow | [Getting started](Getting-started) |
| Find something to try | [Examples](Examples) |
| Write a workflow | [Pipelines](Pipelines) |
| Choose models, tools and code environments | [Resources](Resources) |
| Add MCP tools or let an assistant control Knotra | [MCP](MCP) |
| Find a command | [CLI](CLI) |
| Connect your own app | [HTTP API](HTTP-API) |
| Understand the engine | [Architecture](Architecture) |
| Configure servers and storage | [Deployment](Deployment) |
| Work on the code | [Development](Development) |

[Source](https://github.com/knotra-dev/engine) · [Desktop](https://github.com/knotra-dev/desktop)
