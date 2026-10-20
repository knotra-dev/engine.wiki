# CLI

Commands below assume `knotra` is on your `PATH`. From a source checkout, use `bin/knotra`.

## Create a pipeline

```sh
knotra init my-workflow
cd my-workflow
knotra validate
knotra run --profile local --watch
```

`init` creates `pipeline.yaml`; edit it before your next run. Execution needs a [running engine](Getting-started). Validation works offline.

## Inspect and control a run

| Command | What it does |
| --- | --- |
| `knotra runs` | List runs |
| `knotra status RUN_ID` | Show the result or current state |
| `knotra logs RUN_ID` | Follow events |
| `knotra cancel RUN_ID` | Cancel execution |
| `knotra requests --run RUN_ID --json` | Show human requests and required response fields |
| `knotra requests respond REQUEST_ID --outputs response.json` | Submit a response matching those fields |
| `knotra artifacts --run RUN_ID` | List output files |
| `knotra artifacts download ARTIFACT_ID -o result.txt` | Download a file |

Use `--input 'name="Ada"'` to pass a value, `--json` for scripts, and `--wait` for only the final result instead of live events. Choose either `--wait` or `--watch`.

Ctrl-C stops watching; the run continues. If a command loses its response, check `knotra operations`, then use `knotra operations retry OPERATION_ID` to reconcile it.

For all options: `knotra COMMAND --help`.
