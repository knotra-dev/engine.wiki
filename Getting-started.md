# Getting started

These examples use a CLI built from `main`.
See [CLI migration](CLI#migrate-existing-commands) when updating an older binary.

Create and validate a pipeline without a running engine, Docker, database or model. To build the CLI, use Go from [go.mod](https://github.com/knotra-dev/engine/blob/main/go.mod) and Make:

```sh
git clone https://github.com/knotra-dev/engine.git
cd engine
make install
make build
bin/knotra init my-pipeline
bin/knotra validate my-pipeline/pipeline.yaml
```

`init` creates an editable `pipeline.yaml` without overwriting an existing file. `validate` and `run` use `pipeline.yaml` in the current directory when no file is given. See [CLI](https://github.com/knotra-dev/engine/wiki/CLI) for profile selection and migration from older commands.

## Run on a local engine

Execution needs a running engine. For the bundled local examples, start Docker and Ollama and use Docker Compose. From the same checkout:

```sh
make infra
ollama pull qwen3.5:9b
make dev
```

Leave the engine running. In a second terminal, from the same checkout:

```sh
bin/knotra validate examples/starter/hello/pipeline.yaml --remote --profile local
bin/knotra run examples/starter/hello/pipeline.yaml --profile local --wait
bin/knotra runs
bin/knotra status RUN_ID
```

```mermaid
flowchart LR
    Start["make infra + make dev"] --> Submit["run hello"]
    Submit --> Inspect["runs / artifacts"]
    Inspect --> Download["greeting.txt"]
```

Use the returned run and artifact IDs:

```sh
bin/knotra artifacts --run RUN_ID
bin/knotra artifacts download ARTIFACT_ID --output greeting.txt
```

| Connection / data | Default |
| --- | --- |
| Engine / desktop Settings | `http://127.0.0.1:8787` |
| PostgreSQL | Loopback port `25432`, persistent Docker volume |
| Local model | Ollama at `http://127.0.0.1:11434`, `qwen3.5:9b` |
| Stop infrastructure, keep data | `make stop` |

For a [published CLI archive](https://github.com/knotra-dev/engine/releases), keep both helpers beside the binary and run `./knotra doctor`, then `./knotra quickstart --dir "$PWD/knotra-data"`. Quickstart downloads missing images/model; repeat the same command and directory to reuse data. On Windows, use Docker Desktop with Linux containers/WSL 2 and `.\knotra.exe` in PowerShell.

Next: [Examples](https://github.com/knotra-dev/engine/wiki/Examples) · [Cloud models and deployment](https://github.com/knotra-dev/engine/wiki/Deployment) · [CLI](https://github.com/knotra-dev/engine/wiki/CLI).

<details>
<summary>Your first useful workflow — full reference</summary>

# Your first useful workflow

For a developer who wants to check an AI process with artifacts and human involvement. Docker,
Compose, and Ollama are required; the prebuilt CLI includes examples and helpers.

## Get the first file

Build from source using the [running guide](https://github.com/knotra-dev/engine/wiki/Deployment#build-and-start-from-source), or unpack a
published [CLI archive](https://github.com/knotra-dev/engine/releases) and open its directory:

```sh
./knotra doctor
./knotra quickstart --dir "$PWD/knotra-data"
```

Leave the terminal running. Quickstart prints the engine address and the directory with
`greeting.txt`. The first run loads infrastructure images and, if they are not present, the model.
Repeating the command uses the previous greeting. To build from a repository, use
`make build helper` and `bin/knotra`.

## Generate a playable game

In a second terminal from the same archive directory:

```sh
./knotra run knotra-data/examples/tic-tac-toe/pipeline.yaml --profile local
./knotra runs
./knotra logs RUN_ID
./knotra artifacts --run RUN_ID
./knotra artifacts download HTML_ARTIFACT_ID --output index.html
```

Open `index.html` in your browser. The model implements the fixed game API; the engine runs tests
for wins, draws, legal moves, immutability, deterministic choices and an unbeatable opponent as both
X and O. A failed test and the candidate source become inputs to the next iteration. The engine
stops when tests pass or fails after four attempts. A separate sandbox verifies the final source
again before packaging the game. A first attempt can pass without a correction.

For a visible correction, use the repository's
[repair exercise](https://github.com/knotra-dev/engine/wiki/Examples). Its intentionally incorrect initial
module fails the same tests before the model receives it. The optional `initial_source` input also
accepts your own existing game module; leaving it empty keeps generation from scratch.

## Check a service release

Next use the repository's [service fleet release gate](https://github.com/knotra-dev/engine/wiki/Examples).
This larger package is separate from the five bundled starters. Its instructions pack a selected
repository directory, upload it and start the pipeline. Six parallel service lanes execute actual
regression tests, compare API schemas and enforce configuration policy. Agents review only the
resulting evidence, and code checks their quotations. A failing gate blocks the run before agent
review or human authorization.

To use your own services, supply their inventory and repository snapshot, and configure the
documented check interfaces for your test runner, API contracts and deployment policy. The workflow
produces an authorized evidence packet.

## Restart and approve

Wait for **release_authorization** to reach `waiting_human`. The overall run can still show
Running. List requests to inspect the inputs and response schema, then save the request ID:

```sh
./knotra requests --run RUN_ID --json
```

Review the dossier and executed checks using the artifact IDs in the request inputs and
`artifacts download`. Stop quickstart via Ctrl-C and repeat **the same command with the same
directory**. List requests again: the saved request and its files remain available. Respond with
`approved`, `reviewer`, `change_ticket` and `comments`:

```sh
./knotra requests respond REQUEST_ID \
  --output 'approved=true' \
  --output 'reviewer="Your name"' \
  --output 'change_ticket="CHANGE-1042"' \
  --output 'comments="Reviewed executed gates and risk recommendations."'
./knotra logs RUN_ID
./knotra artifacts --run RUN_ID
./knotra artifacts download ZIP_ARTIFACT_ID --output authorized-release.zip
```

Approval publishes the exact reviewed bytes. The ZIP contains the repository snapshot, check
results, agent reviews, dossier and `authorization.json` with the reviewer, ticket and hashes. To
refuse publication, cancel the run; `approved: false` does not match the schema. Reviewer and ticket
are recorded response fields, not authenticated identities or verified ticket-system records.

[Implementation Checks](https://github.com/knotra-dev/engine/wiki/Verification) record actual executions and their boundaries.

</details>
