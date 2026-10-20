# CLI

Run these commands in the **engine checkout**, the folder containing `Makefile`. [Getting started](Getting-started) builds `bin/knotra` and starts the local engine. `init` and offline `validate` do not need an engine; execution and run inspection do.

## Create a pipeline

```sh
bin/knotra init my-workflow
bin/knotra validate my-workflow/pipeline.yaml
bin/knotra run my-workflow/pipeline.yaml --profile local --input 'name="Ada"' --watch
```

`init` creates `my-workflow/pipeline.yaml`; validation should print `Package is valid for the checks performed.` The run should end with `Status: succeeded` and a greeting for Ada. Edit that YAML file in your text editor before your next run; keep working from the engine folder.

`local` is the profile loaded by `make dev`. For another engine, `bin/knotra profiles` lists the IDs you can pass to `--profile`.

## Inspect and control a run

Replace `RUN_ID` with the ID printed by `run` or found in the **ID** column of `bin/knotra runs`.

| Command | What you should see or do |
| --- | --- |
| `bin/knotra runs` | Runs with their IDs and statuses |
| `bin/knotra status RUN_ID` | Status, node states, outputs, and errors |
| `bin/knotra logs RUN_ID` | Live events; Ctrl-C stops watching, the run continues |
| `bin/knotra cancel RUN_ID` | Request cancellation; check `status` for `cancelled` |
| `bin/knotra requests --run RUN_ID --json` | Human requests with inputs and response fields; [worked example](Examples#respond-to-a-review) |
| `bin/knotra artifacts --run RUN_ID` | Files; copy the **ID** beside the filename you want |
| `bin/knotra artifacts download ARTIFACT_ID -o result.txt` | Save that file in the current folder |

`ARTIFACT_ID` is the ID from the artifacts table. Choose a different `-o` filename if the destination already exists.

Use `--wait` instead of `--watch` to print only the final result. Choose one. Add `--json` when you need machine-readable output.

## If a command loses its response

Run `bin/knotra operations`; copy the **ID** of the original command as `OPERATION_ID`. `bin/knotra operations retry OPERATION_ID` reconciles that saved command with its original payload and key.

A run waiting for resolution of an external action needs evidence of what actually happened. Verify that action first; `bin/knotra runs resolve --help` explains how to record the outcome. Retrying an operation does not settle an unknown external effect.

For command options, run e.g. `bin/knotra artifacts download --help`.
