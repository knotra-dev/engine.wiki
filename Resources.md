# Choose models, tools and code environments

In Desktop, save connections in **Settings**, then choose a source and model on each Model or Agent block. Choose a code environment on Code or Agent blocks, and enable the tools an Agent may use. The editor writes the resource declarations for you. See [block connections](https://knotra-dev.github.io/docs/en/docs/guides/block-connections/) for the graphical workflow and [model sources](https://knotra-dev.github.io/docs/en/docs/guides/connect-models/) for provider setup.

When writing YAML, distinguish the engine's connections from the pipeline's short names:

| Item | Defined in | Example |
| --- | --- | --- |
| Model connection | Engine profile / saved model source | `model_main` points to Ollama, an API provider or a CLI account |
| Pipeline model alias | Pipeline `spec.models` | `writer` selects a connection and optionally a model |
| MCP connection | Engine profile / saved MCP server | `search_remote` defines a server and allowed tools |
| Code environment | Engine profile `spec.sandboxes` | `python_box` defines a Docker image, limits and allowed tools |
| Pipeline sandbox alias | Pipeline `spec.sandboxes` | `work` selects `python_box` |

`writer` is just a name in the starter YAML. It is not a provider, installed model or special Knotra role. The `llm.model` or `agent.model` field refers to that name:

```yaml
models:
  writer:
    connection: model_main
    model: qwen3.5:9b
```

This is the `spec.models` section of a pipeline using the standard local profile. Omitting `model` uses the connection's default. To use different models in two blocks, give them separate model aliases and choose a model for each; both aliases can use the same connection. Desktop manages those aliases when you change a block's source or model.

## Connect more than one provider

An engine profile can contain several model connections at once. Desktop saves several named sources, fetches their available models, and presents them in each block's selectors. Adding a provider does not select it for every pipeline.

| Provider | Authentication / setup |
| --- | --- |
| `ollama` | A running Ollama server with the chosen model installed |
| `openai` | Direct OpenAI API connection and API key |
| `anthropic` | Direct Anthropic API connection and API key |
| `openai_compatible` | Chat Completions base URL; key if the server requires one |
| `codex` | Installed Codex CLI, signed in with its account login on the engine computer |
| `claude` | Installed Claude Code CLI, signed in with its account login on the engine computer |

The CLI flag spells the compatible provider `--provider openai-compatible`; profile and connection-manifest JSON use `openai_compatible`. Codex/Claude connections use their CLI account login and its usage limits; they do not read an API key. The engine checks the CLI's required isolation features before use. Those CLIs generate model responses; Knotra executes the pipeline's tools under its declared permissions.

At run admission, the engine checks the selected model's access, required capabilities and dependencies. A connection shown as available is not a guarantee that every model supports every block. The admitted run records its selected configuration.

## Select a code environment

The standard local profile provides `python_box` and `node_box`. They run in Docker with networking disabled and bounded CPU, memory, disk and process counts. Selecting one does not run commands on the host.

This pipeline fragment selects Python for a Code block:

```yaml
sandboxes:
  work:
    profile: python_box
nodes:
  calculate:
    type: code
    sandbox: work
    code:
      command:
        - python3
        - -c
        - "import json, os; json.dump({'answer': 6 * 7}, open(os.environ['KNOTRA_OUTPUT_JSON'], 'w'))"
    outputs:
      answer:
        schema: {type: integer}
outputs:
  answer:
    schema: {type: integer}
    bind: {from: nodes.calculate.outputs.answer}
```

Put these keys under `spec`; the command writes its declared result to `KNOTRA_OUTPUT_JSON`. See [working code examples](Examples) for file exports and output contracts. Custom images, network access and resource limits are configured in a trusted engine profile. Desktop selects existing environments; it does not create arbitrary host command runners.

## Grant an Agent only the tools it needs

The engine profile is the outer permission limit. Pipeline defaults and block-level permissions can narrow it. In Desktop, select individual MCP tools and file/process permissions on an Agent block. In YAML, the equivalent block section is:

```yaml
tools:
  inherit: false
  mcp:
    search:
      - search
  sandbox:
    - files.read
```

Here `search` must be declared in `spec.mcp` and its engine connection must allow the `search` tool. `files.read` also requires a selected sandbox that allows it. Enable `files.write` or `process.exec` only when that block needs them. A pipeline cannot grant access that its engine profile does not permit.

For Tool blocks, select a server and one allowed tool, then provide its arguments. For Agent blocks, choose the allowed tools the model may call. [MCP setup and discovery](MCP) covers both uses.

## Change saved sources without interrupting work

Desktop persists model sources and MCP servers across app restarts. Credentials stay in the OS credential store; pipeline YAML contains connection references. Save changes normally: the local engine applies them automatically at a safe idle point. Running, paused and human-waiting runs keep their admitted configuration until they finish or are cancelled. A small admission gate prevents a new run from arriving during the final idle swap.

Start the local engine from its own Settings section. Once configured and enabled, it starts when the app opens. Explicitly stopping it prevents automatic restart for that app session. Saving a source alone does not start an unconfigured engine. A separately connected remote engine keeps its own profiles; saving local sources does not replace that connection.

[Managed connection manifests](Deployment#managed-connection-manifests) describe the advanced CLI format. [Pipeline schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json) defines the exact fields.
