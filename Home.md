# Knotra

Write an AI workflow in YAML. Run it, check its results, and approve steps that need a person.

First time? Follow [Getting started](Getting-started) to produce `greeting.txt` on your computer. Then connect [Desktop](https://github.com/knotra-dev/desktop/wiki/Development) if you prefer a graphical editor.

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
| Find a command | [CLI](CLI) |
| Connect your own app | [HTTP API](HTTP-API) |
| Understand the engine | [Architecture](Architecture) |
| Configure servers and storage | [Deployment](Deployment) |
| Work on the code | [Development](Development) |

[Source](https://github.com/knotra-dev/engine) · [Desktop](https://github.com/knotra-dev/desktop)
