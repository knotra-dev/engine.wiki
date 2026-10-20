# Command guide

These commands are available when building the CLI from `main`; older release archives may use
the previous interface.

Create and validate pipeline packages locally, then run them on an engine and inspect their results.
The CLI connects over HTTP/SSE; workloads execute on the engine.

**Migrating an existing command?** Offline profile files now use `--profile-file FILE`.
`--profile ID` selects an engine profile for `run` and `validate --remote`.
See [migration](#migrate-existing-commands) for the preferred command names and retained aliases.

```mermaid
flowchart TD
    Init[Create a pipeline] --> Validate[Validate offline]
    Validate --> Run[Publish + run on engine]
    Run --> Observe[Inspect status / follow logs]
    Observe --> Human[Answer human requests]
    Human --> Observe
    Observe --> Download[Download artifacts]
```

## Create and run a pipeline

Put the built or extracted `knotra` binary on your `PATH` for these examples.
Create a starter and validate it without Docker, a model or an engine:

```sh
knotra init my-workflow
cd my-workflow
knotra validate
```

`init` refuses to overwrite an existing `pipeline.yaml`. Both `run` and `validate` default to that
filename in the current directory. Before running, prepare an engine with the `local` profile as
shown in [Getting started](Getting-started), then submit the workflow:

```sh
knotra run --profile local --watch
```

`--watch` follows events and prints the final result; `--wait` prints only the final result.
Choose one. Ctrl-C stops observation; the submitted run continues on the engine.

## Everyday commands

```sh
knotra runs
knotra status RUN_ID
knotra logs RUN_ID
knotra cancel RUN_ID
knotra pipelines publish pipeline.yaml
knotra pipelines show PIPELINE_ID --json
knotra requests --run RUN_ID --json
knotra requests respond REQUEST_ID --outputs response.json
knotra artifacts --run RUN_ID
knotra artifacts download ARTIFACT_ID --output greeting.txt
```

Bare `runs`, `pipelines`, `requests`, `artifacts` and `operations` list items. Detail commands use
`show`; publishing a reusable package uses `pipelines publish`. Existing `definitions`, `get`,
`create` and explicit `list` spellings remain available.

Request filters search all remaining pages. `artifacts --run RUN_ID` returns all output artifacts
from that run and cannot be combined with `--all` or `--cursor`. Downloads verify size and SHA-256;
replacing an existing file requires `--force`.

## Inputs, connections and scripts

| Need | Setting |
| --- | --- |
| Engine address | `--endpoint` / `-e` / `KNOTRA_ENDPOINT`; default `http://127.0.0.1:8787` |
| Authentication | `KNOTRA_TOKEN`; never a command flag |
| Profile ID | `--profile` / `-p` / `KNOTRA_PROFILE` for execution or remote validation |
| Offline profile file | `validate --profile-file engine-profile.yaml` |
| Durable receipts / event cursors | `--state-dir` / `KNOTRA_STATE_DIR` |
| Machine output | `--json` / `-j` / `--format json`; events use JSON Lines |
| JSON inputs | `--inputs inputs.json` or repeated `--input 'name="Ada"'` |
| Artifact inputs | `--artifacts artifacts.json` or repeated `--artifact NAME=ID` |
| Published package | `run --definition PIPELINE_ID --profile local` |

Text output uses summaries and tables. JSON preserves the existing response fields; results go to
stdout and structured errors go to stderr. [Full output and exit-code rules](#configure-output-and-connections)
include event streams and error envelopes. Use `knotra --help` for grouped commands and examples.

## Recover an interrupted command

| Situation | Action |
| --- | --- |
| Stop watching | Ctrl-C; inspect the run later with `knotra status RUN_ID` |
| Cancel execution | `knotra cancel RUN_ID` |
| Command response lost | `knotra operations`, then `knotra operations retry OPERATION_ID` |
| Replay observations | `knotra logs RUN_ID --from-start` |
| External effect is uncertain | Verify the effect, then use `runs resolve` with evidence |

```sh
knotra runs resolve RUN_ID INSTANCE_ID --outcome succeeded --evidence 'Verified external result' --outputs outputs.json
```

Use `succeeded`, `not_started` or `failed` only when supported by verified evidence. The engine
decides whether continuation is valid; `resume` cannot bypass uncertainty. `operations retry`
preserves the original command key.

[Full command reference below](#knotra-cli) · [HTTP/SSE API](HTTP-API) · [Deployment](Deployment) · [Source code](https://github.com/knotra-dev/engine/tree/main/internal/cli)

<details>
<summary>CLI — full reference</summary>

# Knotra CLI

Create and validate pipeline packages, submit them to an engine, and inspect their runs from a
terminal. Pipeline workloads execute on the engine. `init` and offline `validate` need no running
engine, model, database or Docker.

Upgrading existing scripts? Offline profile files now use `--profile-file FILE`; see
[migration](#migrate-existing-commands) for the command changes.

The CLI shares the [versioned HTTP/SSE contract](HTTP-API) with desktop.
[Running](Deployment) covers installation and infrastructure;
[first run](Getting-started) walks through complete workflows.

## Start a pipeline

```sh
knotra init my-pipeline
cd my-pipeline
knotra validate
```

`init [DIRECTORY]` writes an editable hello pipeline to `pipeline.yaml` in the selected directory
(the current directory by default). It creates missing directories and refuses to overwrite an
existing `pipeline.yaml`.

With an engine running and its `local` profile prepared:

```sh
knotra run --profile local --wait
knotra runs
knotra status RUN_ID
knotra logs RUN_ID
knotra artifacts --run RUN_ID
knotra artifacts download ARTIFACT_ID --output greeting.txt
```

`run` and `validate` use `pipeline.yaml` in the current directory when the file argument is omitted.
Use `knotra --help` for grouped commands and examples, or append `--help` to any command.

## Choose a profile

A profile ID selects configuration already trusted by the engine. A profile file is local YAML
used for offline checks or configuring `serve`. These are separate inputs:

```sh
knotra validate --profile-file engine-profile.yaml
knotra validate --remote --profile local
knotra run --profile local
```

Offline validation checks package structure, semantics and any supplied input values. Add
`--profile-file FILE` to check local resource bindings. Artifact registration, access permissions
and authoritative resource checks require `validate --remote --profile ID` or run admission.
`validate --profile ID` requires `--remote`; `--profile-file` cannot be combined with `--remote`.

`run` and `validate --remote` require `--profile ID` (short form `-p`) or `KNOTRA_PROFILE`.
An explicit flag takes precedence. Offline validation ignores `KNOTRA_PROFILE`:

```sh
export KNOTRA_PROFILE=local
knotra run --wait
knotra run --profile staging
knotra profiles
```

`serve --profile FILE` still loads a trusted profile file; see [serve an engine](#serve-an-engine).

## Commands

Daily commands:

| Command | Purpose |
| --- | --- |
| `init [DIRECTORY]` | Create a hello `pipeline.yaml` without overwriting files. |
| `validate [PIPELINE.yaml]` | Check a package offline; add `--remote --profile ID` for engine admission checks. |
| `run [PIPELINE.yaml]` | Publish a package and start a run using `--profile ID`. |
| `status RUN_ID` | Show one run, including outputs, instances and diagnostics. Same as `runs show`. |
| `logs RUN_ID` | Follow durable run events. Same as `runs watch`. |
| `cancel RUN_ID` | Request run cancellation. Same as `runs cancel`. |

Resource commands:

| Command | Purpose |
| --- | --- |
| `runs [list]` | List runs. |
| `runs show RUN_ID` | Inspect a run. |
| `runs instances RUN_ID` | List a run's instances, including pages beyond the run snapshot. |
| `runs watch RUN_ID` | Follow events; `--from-start` replays retained history and `--cursor ID` selects a position. |
| `runs wait RUN_ID` | Wait for final status; `--timeout 5m` limits observation time. |
| `runs cancel RUN_ID` | Request cancellation. |
| `runs resume RUN_ID` | Ask the engine to resume a run. |
| `runs resolve RUN_ID INSTANCE_ID` | Record evidence for an uncertain execution. |
| `pipelines [list]` | List published immutable pipeline packages. |
| `pipelines show PIPELINE_ID` | Inspect package metadata; `--json` includes its exact bytes. |
| `pipelines publish PIPELINE.yaml` | Publish a package without starting a run. |
| `requests [list]` | List human requests; `--json` includes inputs and response schemas. |
| `requests respond REQUEST_ID` | Submit a schema-checked response to one request. |
| `artifacts [list]` | List registered files; `--run RUN_ID` lists one run's output artifacts. |
| `artifacts show ARTIFACT_ID` | Inspect file metadata; `--output FILE` also downloads its bytes. |
| `artifacts upload FILE` | Register immutable input bytes; requires `--media-type TYPE`. |
| `artifacts download ARTIFACT_ID --output FILE` | Download and verify bytes. |
| `operations [list]` | Inspect locally journaled command receipts for the current endpoint. |
| `operations retry OPERATION_ID` | Reconcile the original payload with its original idempotency key. |
| `profiles`, `resources`, `info` | Inspect engine configuration and identity. |

The resource groups `runs`, `pipelines`, `requests`, `artifacts` and `operations` list by default.
`list` also accepts `ls`. Detail commands use `show`; `get` remains an alias where available.

Paginated lists accept `--cursor CURSOR` and `--all`; without `--all`, they read one page and print
its next cursor. `requests --run RUN_ID` and `requests --status STATUS` scan the remaining pages
before filtering, so a match on a later page is included. `artifacts --run RUN_ID` returns the
artifacts published as outputs by that run, rather than filtering the global registry. It returns
all run output artifacts and cannot be combined with `--cursor` or `--all`.

## Pass inputs and files

`run` and `validate` accept JSON inputs from a file or repeated assignments. Values after `=` must
be JSON: strings need double quotes inside the shell's single quotes. Booleans, numbers, arrays and
objects keep their JSON types.

```sh
knotra run --profile local --input 'name="Ada"'
knotra run --profile local --inputs inputs.json
printf '%s\n' '{"name":"Ada"}' | knotra run --profile local --inputs -
```

For the hello pipeline, `inputs.json` can contain `{"name":"Ada"}`. For a pipeline declaring an
object input named `config`, use `--input 'config={"attempts":3,"review":true}'`.

`--inputs FILE` must contain one JSON object. It can be combined with `--input NAME=JSON` for
other names; duplicate names are rejected. `--package-root DIRECTORY` sets the root used to resolve
package-relative files.

For pipelines with artifact input ports, upload files before binding their IDs:

```sh
knotra artifacts upload input.txt --media-type text/plain --json
knotra run --profile local --artifact source=ARTIFACT_ID
knotra run --profile local --artifact 'sources=["ARTIFACT_ID_1","ARTIFACT_ID_2"]'
knotra run --profile local --artifacts artifacts.json
```

`artifacts.json` maps input port names to one ID or an array of IDs. The literal `-` reads a JSON
object from stdin for `--inputs`, `--artifacts` or `--outputs`. `artifacts upload -` reads bytes from
stdin and also requires `--name FILE_NAME` and `--media-type TYPE`.

For a human response, use `--outputs FILE` or repeated `--output NAME=JSON`:

```sh
knotra requests --run RUN_ID --status open --json
knotra requests respond REQUEST_ID --output 'approved=true' --output 'reviewer="Your name"'
knotra requests respond REQUEST_ID --outputs response.json
```

Use a file containing `{}` when the request requires an empty response. The engine validates the
response against that exact request's schema.

## Publish, observe and recover

`run` publishes an immutable package version, then admits a run. To reuse an already published
package, supply its ID instead of a file:

```sh
knotra pipelines publish pipeline.yaml
knotra pipelines show PIPELINE_ID
knotra run --definition PIPELINE_ID --profile local --wait
```

A file argument and `--definition ID` are mutually exclusive. `--wait` prints final state;
`--watch` prints events followed by final state. Choose one. Ctrl-C stops observation while the
engine continues executing. `runs wait --timeout 5m` also leaves the run untouched when observation
times out; durations must be nonnegative and `0` waits without a deadline. Use `cancel RUN_ID` to
request cancellation.

Event journals are scoped by endpoint, engine, principal and run identity. Each event and cursor is
atomically persisted before display. Up to 1000 recent events (bounded to 8 MiB) are cached; the
engine retains authoritative history. `logs RUN_ID --from-start` replays retained events;
`logs RUN_ID --cursor ID` resumes after an explicit event. These flags are mutually exclusive.

Mutating commands accept `--idempotency-key KEY`. Keep the key for retries of the same command and
payload. `run` derives distinct stable keys for package publication and run admission. After
transport loss, inspect `operations` and use `operations retry OPERATION_ID` to reconcile the
original command without creating a fresh identity.

`runs resolve` requires `--outcome succeeded|not_started|failed` and `--evidence TEXT`; verified
JSON outputs use `--outputs FILE` or `--output NAME=JSON`. The engine decides whether the evidence
permits continuation. `runs resume` is a separate request and cannot bypass an uncertain external
operation.

Artifact downloads verify both size and SHA-256 before publishing any bytes. Files are created
atomically and never overwritten unless `--force` is explicit. `--output -` emits exact binary
bytes and cannot be combined with JSON output.

## Configure output and connections

| Option or environment variable | Behavior |
| --- | --- |
| `--endpoint URL`, `-e URL`, `KNOTRA_ENDPOINT` | Engine base URL; defaults to `http://127.0.0.1:8787`. |
| `KNOTRA_TOKEN` | Bearer token for engine authentication; never passed as a flag or persisted in receipts. |
| `--state-dir DIRECTORY`, `KNOTRA_STATE_DIR` | Durable command receipts and event cursors; defaults to the OS configuration directory's `knotra` subdirectory. |
| `--json`, `-j`, `--format json` | Machine-readable JSON; events use JSON Lines. |
| `--format text` | Human-readable output (the default). |
| `--version`, `-v` | Print the CLI version. |

Explicit flags override environment defaults. Successful command results go to stdout; command
errors go to stderr. JSON mode preserves the HTTP response objects, including `definition` and
`definitionId` field names, and emits structured errors to stderr. List results have `items` and
`nextCursor`; `operations` returns `items`. Run results have `run` and, for submissions,
`operationId`. `run --watch --json` emits one JSON event per line followed by a final
`{run,operationId}` object. `logs --json` emits event objects only. `init --json` returns `path`
with the absolute filename. `--json` cannot be combined with `--format text`.

JSON errors have an `error` object with `code`, `message`, `hint` and `diagnostics`, plus the process
`exitCode`:

```json
{"error":{"code":"COMMAND_ERROR","message":"--format must be text or json","hint":"Run 'knotra --help' for usage and examples.","diagnostics":null},"exitCode":1}
```

Engine errors retain their error code and diagnostics. Local failures use `COMMAND_ERROR`,
`CONNECTION_ERROR`, `INTERRUPTED` or `TIMEOUT`.

Text mode uses tables for lists and summaries for runs, metadata and mutation receipts. Structured
run outputs may include formatted JSON. Use JSON mode when scripts need stable fields.

| Exit code | Meaning |
| --- | --- |
| `0` | Command succeeded; a status snapshot can describe any run state. |
| `1` | Usage, file, transport, engine or observation timeout error. |
| `2` | Pipeline validation failed. |
| `3` | An observed run failed or was cancelled (`--wait`, `--watch`, `logs` or `runs wait`). |
| `130` | Observation or command interrupted. |

## Migrate existing commands

Offline validation now uses `--profile-file FILE`; `--profile ID` is reserved for remote validation
and execution. `run` and `validate` default to `pipeline.yaml` when no file is given.

| Previous spelling | Preferred spelling |
| --- | --- |
| `validate pipeline.yaml --profile engine-profile.yaml` | `validate --profile-file engine-profile.yaml` |
| `runs list` | `runs` |
| `runs get RUN_ID` | `status RUN_ID` or `runs show RUN_ID` |
| `runs watch RUN_ID` | `logs RUN_ID` |
| `runs cancel RUN_ID` | `cancel RUN_ID` |
| `definitions list` | `pipelines` |
| `definitions get ID` | `pipelines show ID` |
| `definitions create pipeline.yaml` | `pipelines publish pipeline.yaml` |
| `artifacts get ID` | `artifacts show ID` |

`definitions`, `get`, `create`, `list` and the full `runs` commands remain available as aliases or
explicit subcommands. The published package IDs, HTTP routes, JSON schemas, idempotency identities
and event cursors retain their existing meanings.

## Prepare local infrastructure

`doctor` checks local prerequisites without changing infrastructure. `quickstart` prepares
persistent Compose services, extracts editable examples, runs the greeting and serves until Ctrl-C.
Both print human-readable progress and reject JSON output. Use `--dir` to select saved state,
`--provider` and `--model` for cloud models, and `--no-run` to omit greeting submission. The cloud
path reads `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`; see [running](Deployment).

## Serve an engine

Run `knotra serve --help` for infrastructure options. The service requires at least one trusted
`--profile FILE` and a PostgreSQL URL through `KNOTRA_DATABASE_URL` or `--database-url`. River is
the execution backend. Engine logs go to stderr.

`knotra serve` starts the embedded River queues. For an isolated test database, start PostgreSQL
with `docker compose up -d --wait postgres`. `--role` / `KNOTRA_ROLE` defaults to `all`; `api` serves HTTP/SSE,
`scheduler` advances runs and `executor` performs work. Scheduler and executor roles are headless.
Split roles require S3 storage or an explicit shared data directory. `--execution-workers` bounds
simultaneous River leaf deliveries per executor (default 16); existing profile concurrency and
budgets still apply. The queue timeout covers current
profile limits and the original durations of active admitted runs, with a one-minute margin.

`--host-id` (`KNOTRA_HOST_ID`, default `local`) identifies the execution host across restarts. Use a
stable ASCII name containing letters, digits, dots, underscores or hyphens, up to 128 characters,
starting with a letter or digit. Explicit host names have separate sandbox staging directories.
`--shared-data-dir` (`KNOTRA_SHARED_DATA_DIR`) places `artifacts/` and `outcomes/` in a separate
directory while `--data-dir` retains local staging. Without that flag, the existing storage layout
is unchanged. Back up the shared directory together with PostgreSQL. The filesystem must support
hard links, atomic same-directory rename, file/directory syncing and consistent reads between
clients. See
[deployment and recovery](Deployment#data-recovery-and-deployment-boundaries).

S3-compatible storage uses `--s3-bucket`, `--s3-prefix`, `--s3-region`, `--s3-endpoint` and
`--s3-path-style`, with corresponding `KNOTRA_S3_BUCKET`, `KNOTRA_S3_PREFIX`, `KNOTRA_S3_REGION`,
`KNOTRA_S3_ENDPOINT` and `KNOTRA_S3_PATH_STYLE` environment variables. Omit the endpoint for AWS S3;
set it for another provider. Use path-style addressing when required by the provider. Credentials
use the standard AWS credential chain, including environment credentials and workload identity.
Every process must use the same database, bucket and prefix. S3 and `--shared-data-dir` are mutually
exclusive. With S3, the data directory contains local staging; durable files are stored remotely.
See [multiple pods or servers](Deployment#multiple-pods-or-servers).

</details>
