# CLI

Run these commands in the folder containing `compose.container.yaml`, prepared in [Getting started](Getting-started). Define this shell function in each new terminal:

```sh
knotra() {
  docker compose -f compose.container.yaml run --rm -T \
    --user "$(id -u):$(id -g)" cli "$@"
}
```

The CLI uses the same prebuilt image as the engine. Your current folder is mounted at `/workspace`; files and downloads remain yours, and `.knotra-cli` preserves command receipts and event cursors. `init` and offline `validate` need no running engine or model; execution and run inspection do. With a native CLI on your `PATH`, use the same commands without defining the function.

## Create a pipeline

```sh
knotra init my-workflow
knotra validate my-workflow/pipeline.yaml
knotra run my-workflow/pipeline.yaml --profile local --input 'name="Ada"' --watch
```

`init` creates `my-workflow/pipeline.yaml` without overwriting an existing file; validation should print `Package is valid for the checks performed.` The run should end with `Status: succeeded` and a greeting for Ada. Edit that YAML file in your text editor before your next run; keep working beside Compose.

`local` is the profile loaded by the container setup. For another engine, `knotra profiles` lists the IDs you can pass to `--profile`. `--profile-file FILE` is for offline validation against a local profile file; it is separate from the engine profile ID.

## Inspect and control a run

Replace `RUN_ID` with the ID printed by `run` or found in the **ID** column of `knotra runs`.

| Command | What you should see or do |
| --- | --- |
| `knotra runs` | Runs with their IDs and statuses |
| `knotra status RUN_ID` | Status, node states, outputs, and errors |
| `knotra logs RUN_ID` | Live events; Ctrl-C stops watching, the run continues |
| `knotra cancel RUN_ID` | Request cancellation; check `status` for `cancelled` |
| `knotra requests --run RUN_ID --json` | Human requests with inputs and response fields; [worked example](Examples#respond-to-a-review) |
| `knotra artifacts --run RUN_ID` | Files; copy the **ID** beside the filename you want |
| `knotra artifacts download ARTIFACT_ID -o result.txt` | Save that file in the current folder |

`ARTIFACT_ID` is the ID from the artifacts table. Choose a different `-o` filename if the destination already exists.

Use `--wait` instead of `--watch` to print only the final result. Choose one. Add `--json` when you need machine-readable output.

## If a command loses its response

Run `knotra operations`; copy the **ID** of the original command as `OPERATION_ID`. `knotra operations retry OPERATION_ID` reconciles that saved command with its original payload and key.

A run waiting for resolution of an external action needs evidence of what actually happened. Verify that action first; `knotra runs resolve --help` explains how to record the outcome. Retrying an operation does not settle an unknown external effect.

## Choose another model source

A current native CLI's `quickstart` supports `ollama`, `openai`, `anthropic`, `openai-compatible`, `codex` and `claude`. Codex and Claude require their installed CLI and account login on the engine machine, under the same OS user that runs the engine:

```sh
codex login
knotra quickstart --provider codex --dir ./knotra-codex --no-run
```

For Claude Code, use `claude auth login`, then `knotra quickstart --provider claude --dir ./knotra-claude --no-run`. Run one setup at a time; select a free `--postgres-port` and `--listen` address if keeping another setup running. The CLI account integrations use account login and usage limits, while OpenAI/Anthropic API connections use their API keys. They are separate choices.

For multiple simultaneous sources, use Desktop Settings or an advanced [connection manifest](Deployment#managed-connection-manifests) with `--connections-file`. See [Resources](Resources) for selecting a model per block.

## MCP commands

| Command | Purpose |
| --- | --- |
| `knotra mcp discover --json` | Read `{url, headers, secrets}` from stdin; list HTTP MCP tools without calling them |
| `knotra mcp serve --desktop --bridge-file …` | Serve MCP over stdio for the running Desktop app; use the configuration copied from its Settings |

[MCP](MCP) has setup steps, credential-reference examples, limits and retry rules. The Desktop control server edits the live app; it does not start workflows merely by connecting.

For command options, run e.g. `knotra artifacts download --help`. To inspect the CLI without Compose, use `docker run --rm ghcr.io/knotra-dev/engine:latest --help`. The image includes the Docker CLI but not the Compose plugin; use the downloaded Compose file instead of the native CLI's `quickstart` command. Desktop MCP control uses the local executable supplied by the app's copied configuration.
