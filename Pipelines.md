# Write a pipeline

A pipeline is a YAML file describing steps, their inputs, and their outputs. After [setup](Getting-started), use its `knotra` shell helper in the folder containing `compose.container.yaml`:

```sh
knotra init my-workflow
knotra validate my-workflow/pipeline.yaml
```

This creates `my-workflow/pipeline.yaml`. Validation runs offline and should print `Package is valid for the checks performed.` The `ADMISSION_PENDING` warning means model and Docker access will be checked when you run it.

Open that file in your text editor. Try changing `spec.inputs.name.default` from `Knotra` to your name; keep the YAML indentation. Validate again, then run from the same folder:

```sh
knotra run my-workflow/pipeline.yaml --profile local --watch
```

Execution needs the [running local engine](Getting-started). Expect `Status: succeeded` and a greeting using your chosen name; [download the file](Getting-started#3-read-the-result).

For a larger example, the [game workflow](https://github.com/knotra-dev/engine/blob/main/examples/starter/tic-tac-toe/pipeline.yaml) does this:

```mermaid
flowchart TD
    Write["Generate game code"] --> Test{"Tests pass?"}
    Test -->|"Yes"| Export["Export playable HTML"]
    Test -->|"No"| Fix["Send failures to the model"]
    Fix -->|"Up to 4 attempts"| Write
```

The YAML expresses that cycle with a bounded `loop` node.

| Step type | Use it to… |
| --- | --- |
| `llm` | Ask a model for a structured answer |
| `agent` | Let a model use selected tools |
| `code` | Run a command in Docker |
| `tool` | Call an MCP tool |
| `switch` | Choose a branch |
| `human` | Wait for a person's response |
| `foreach` | Process a collection |
| `loop` | Repeat with an attempt limit |
| `pipeline` | Call another workflow |

The engine profile supplies models, tools, secrets, and limits. The standard image includes profile `local` ([source](https://github.com/knotra-dev/engine/blob/main/examples/local/profile.yaml)); the starter's `writer` uses its `model_main` connection. A pipeline cannot grant itself access.

For another step, copy a small section from a [working example](Examples), then validate. The [JSON Schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json) is available when you need exact field names.
