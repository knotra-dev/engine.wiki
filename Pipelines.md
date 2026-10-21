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

The engine profile supplies model connections, MCP servers, Docker environments, secrets and limits. The standard image includes profile `local` ([source](https://github.com/knotra-dev/engine/blob/main/examples/local/profile.yaml)). In the starter, `writer` is just a pipeline alias for `model_main`; it is not a provider or model ID. Each alias may choose a model from its connection, so two blocks can use different models from the same provider. See [models, tools and environments](Resources) for the declaration fields and permission limits.

In Desktop, select the source and model on each Model or Agent block, select an environment on Code or Agent blocks, and enable tools on the block. The editor maintains these declarations. [Block connections](https://knotra-dev.github.io/docs/en/docs/guides/block-connections/) explains the controls; [MCP](MCP) covers external tools and assistant control of the editor.

A Human block declares the response fields a person must provide, such as an approval boolean or review text. Desktop renders supported schemas as a form with the prompt and context; advanced schemas retain JSON editing. See the [user guide](https://knotra-dev.github.io/docs/) for responding in the Inbox and reading the run timeline. CLI responses remain JSON objects matching those declared output fields.

For another step, copy a small section from a [working example](Examples), then validate. The [JSON Schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json) is available when you need exact field names.
