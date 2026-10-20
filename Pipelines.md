# Write a pipeline

A pipeline is a YAML file describing steps, their inputs, and their outputs. Start from a working example:

```sh
knotra init my-workflow
cd my-workflow
knotra validate
```

Edit `pipeline.yaml`, validate again, then run it with `knotra run --profile local --watch`.

For example, the [game workflow](https://github.com/knotra-dev/engine/blob/main/examples/starter/tic-tac-toe/pipeline.yaml) does this:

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

Your engine profile chooses the models, tools, secrets, and limits available to a pipeline. A pipeline cannot grant itself access.

See the [hello YAML](https://github.com/knotra-dev/engine/blob/main/examples/starter/hello/pipeline.yaml), [local profile](https://github.com/knotra-dev/engine/blob/main/examples/local/profile.yaml), and [JSON Schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json) for actual fields.
