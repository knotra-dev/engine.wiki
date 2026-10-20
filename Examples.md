# Example gallery

Start with a small run, then inspect its graph, saved activity and artifacts. [Getting started](https://github.com/knotra-dev/engine/wiki/Getting-started) prepares the engine.

```mermaid
flowchart LR
    Hello[Hello] --> Research[Research dossier]
    Research --> Review[Durable human review]
    Hello --> Game[Game generation / repair]
    Research --> Portfolio[Six-scenario portfolio]
    Review --> Release[Service release gate]
```

## Pick a package

| Package | Demonstrates | Result |
| --- | --- | --- |
| [hello](https://github.com/knotra-dev/engine/tree/main/examples/starter/hello) | Model connectivity + a code step | `greeting.txt` |
| [research-dossier](https://github.com/knotra-dev/engine/tree/main/examples/starter/research-dossier) | Scoped evidence extraction, code-checked facts and scoring | Dossier, comparison JSON, source ZIP |
| [research review](https://github.com/knotra-dev/engine/blob/main/examples/starter/research-dossier/review.yaml) | Approval surviving restart | Unchanged reviewed bytes + hashes |
| [tic-tac-toe](https://github.com/knotra-dev/engine/tree/main/examples/starter/tic-tac-toe) | Fixed tests and a bounded correction loop | Playable HTML, JS, test report |
| [publication](https://github.com/knotra-dev/engine/tree/main/examples/starter/publication) | Writer, independent editor, human feedback, revision | Publication + review history |
| [game-repair](https://github.com/knotra-dev/engine/tree/main/examples/showcase/game-repair) | Test feedback from an intentionally faulty supplied module | Corrected game if verification passes |
| [portfolio-review](https://github.com/knotra-dev/engine/tree/main/examples/showcase/portfolio-review) | Six scenarios, deterministic selection, one approval | Reports, briefs and portfolio ZIP |
| [release-gate](https://github.com/knotra-dev/engine/tree/main/examples/showcase/release-gate) | Executed service checks, cited advice, exact-file approval | `authorized-release.zip` |
| [integration](https://github.com/knotra-dev/engine/tree/main/examples/integration) | All nine node types, MCP, concurrent runs and recovery | Verified report + acceptance evidence |

## First CLI run

The starter profile supplies `model_main` through Ollama `qwen3.5:9b`; Python/Node run in Docker sandboxes. Prepare PostgreSQL, helper and `python:3.13-alpine` / `node:22-alpine` images via [Deployment](https://github.com/knotra-dev/engine/wiki/Deployment).

```sh
bin/knotra validate examples/starter/hello/pipeline.yaml --profile examples/local/profile.yaml
bin/knotra run examples/starter/hello/pipeline.yaml --profile local --wait
bin/knotra artifacts list --run RUN_ID
bin/knotra artifacts download ARTIFACT_ID --output FILE_NAME
```

For a remote engine, use `--endpoint https://ENGINE_HOST:PORT` with `KNOTRA_TOKEN`; HTTP is restricted to loopback. The same logical model connection can use a cloud profile; see [Profiles](https://github.com/knotra-dev/engine/wiki/Reference-Profiles).

## Evidence before publication

```mermaid
flowchart LR
    Input[Declared input files] --> Execute[Execute / extract]
    Execute --> Verify[Deterministic checks]
    Verify --> Review[Human request]
    Review --> Publish[Publish reviewed bytes + hashes]
```

Research and portfolio sources are fictional exercise data. Agents extract/describe; code verifies quotations and facts, computes eligibility and selects winners. These packages do not perform live web research.

The game allows at most four candidates and fails without publishing a playable game if fixed tests cannot establish its contract. The repair showcase seeds a supplied mistake; it does not claim the model made that mistake.

Release-gate runs regression, API and deployment checks before agents or approval. Model recommendations remain advice. A typed reviewer name/ticket is not authenticated identity or a digital signature.

## Repeat the deterministic checks

```sh
go test ./examples/starter
PYTHONDONTWRITEBYTECODE=1 python3 examples/starter/research_test.py
python3 -m unittest discover -s examples/showcase/portfolio-review/tests -v
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s examples/showcase/release-gate/tests -v
```

These checks do not call a model. Real integration is opt-in and needs Docker, PostgreSQL, Ollama and a development database; ordinary `go test ./...` skips it. See [Verification](https://github.com/knotra-dev/engine/wiki/Verification) and the expanded package instructions below.

<details>
<summary>Local starter pipelines — full reference</summary>

# Local starter pipelines

Five scenarios demonstrate increasingly substantial work with
[the local profile](https://github.com/knotra-dev/engine/blob/main/examples/local/profile.yaml). The default profile uses Ollama `qwen3.5:9b` through
`model_main`, with a 4096-token response budget. The same logical connection can use OpenAI or
Anthropic in a cloud profile; the pipeline package stays unchanged. Python steps use `python_box`;
the game uses `node_box`. No MCP servers, secrets, external search, or package installations are
required by these pipelines. Prepare PostgreSQL, Docker/helper and Ollama with the
[running guide](https://github.com/knotra-dev/engine/wiki/Deployment), including both `python:3.13-alpine` and `node:22-alpine`
images. The engine uses River with PostgreSQL.

| Package                                            | What happens                                                                                                                                                               | Deliverables                                                                       |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [hello](https://github.com/knotra-dev/engine/blob/main/examples/starter/hello/pipeline.yaml)                       | A short model response is saved by a code step. This is the first connectivity check.                                                                                      | A personal greeting and `greeting.txt`.                                            |
| [research-dossier](https://github.com/knotra-dev/engine/blob/main/examples/starter/research-dossier/pipeline.yaml) | Three independent agents extract quoted evidence; code verifies facts, calculates scores and selects an eligible offer; a model explains the supplied decision.            | `dossier.md`, `comparison.json`, and `dossier.zip` including the original sources. |
| [reviewed research](https://github.com/knotra-dev/engine/blob/main/examples/starter/research-dossier/review.yaml)  | Reuses the research package, pauses for human review of the verified files, then publishes after approval. Restart the engine while it waits.                              | Byte-identical approved dossier, review record with source hashes, and ZIP.        |
| [tic-tac-toe](https://github.com/knotra-dev/engine/blob/main/examples/starter/tic-tac-toe/pipeline.yaml)           | A model plans and generates game logic; the engine runs fixed tests and carries failures into a bounded correction loop; another sandbox verifies and packages the result. | Playable `index.html`, `game.js`, and `test-report.json`.                          |
| [publication](https://github.com/knotra-dev/engine/blob/main/examples/starter/publication/pipeline.yaml)           | A writer drafts an announcement; a separate editor checks it against the brief; a person approves and provides feedback; the writer revises it.                            | `publication.md` and `review-history.json` recording the drafts and reviews.       |

Every input has a useful default. In the application, open a card on **Pipelines**, or use **New
pipeline → Ready to run** to create another copy. Connect in **Settings**, choose **Run**, and
select profile `local`. New workspace titles and descriptions follow the selected interface
language. Prompts, defaults, files and model output remain editable content; language switching does
not rewrite them.

## Research from supplied materials

The sources compare three **fictional sample offers** for launching a help center: a hosted service,
the team's existing CMS, and a custom documentation site. This is research over supplied materials,
not live web research or independent verification of vendor claims.

Each `foreach` iteration gives a separate agent one source and only `files.read`. Concurrency is
bounded at one to suit a local model; iterations retain independent contexts and history. Agents
return exact quotations, extracted costs and setup estimates, and limitations. The comparison step
checks quotations and the numerical/categorical facts against the original files before ranking. It
selects the highest-scoring eligible offer, or no offer when none meets both constraints. The model
explains this supplied decision and evidence gaps. The dossier prints the selected source and
eligible/ineligible source lists directly from code, independently of model prose.

Change `monthly_budget`, `launch_days`, and the `cost`, `speed`, `control`, `support` weights to
explore the decision. All criteria receive scores from 0 to 5. Cost and speed scores decrease
linearly toward zero at the budget and deadline. Control and support use the explicit rubric in
`scripts/compare.py`. The weighted average is scaled to 100. Budget and deadline are also hard
eligibility constraints, so a high score cannot silently override them. Labor and taxes are excluded
from the supplied prices and called out in the dossier.

Replace files under `sources/` with your own offers while retaining their structured cost, setup,
control and support labels; the deterministic checker relies on those labels. The Markdown dossier
includes the calculated table, scoring method, source filenames, verified quotations and evidence
gaps. The ZIP includes the dossier, JSON comparison and all three complete source files.

## Approve and recover the dossier

Use `research-dossier/review.yaml` as the entrypoint. Its child `pipeline.yaml` shares the same
package root and source files. When review opens, inspect the dossier and comparison in Inbox. Stop
and restart the engine using the same database and complete engine data directories: the request ID
and artifacts remain available. Submit `approved: true`, a nonempty `reviewer` and `comments` (which
may be empty). Cancel the run if the evidence is insufficient.

Publication copies the reviewed dossier without model revision and verifies it against the source
ZIP. `review.json` records the reviewer, comments and SHA-256 of both reviewed files. The final ZIP
contains the original evidence, comparison, dossier and review record. The
[review entrypoint](https://github.com/knotra-dev/engine/blob/main/examples/starter/research-dossier/review.yaml) declares the response schema and artifact outputs.

## Play the generated game

The model generates `game.js` from the fixed API contract and a short plan. The engine writes this
source into a Node sandbox and runs read-only package tests for move legality, wins/draws,
immutability, determinism and an unbeatable computer as either player. A failed test result and the
previous source become inputs to the next model call. The engine controls this loop: at most four
iterations, stopping on passing tests or failing at the limit. A separate sandbox tests the
collected code again before assembling `index.html` with the supplied interface. Download the HTML
artifact and open it in a browser to play offline. The source and test report are separate artifacts
for inspection.

Optionally supply an existing module through `initial_source`. The engine tests it as the first
candidate before requesting a correction. The [repair exercise](https://github.com/knotra-dev/engine/wiki/Examples)
provides an intentionally incorrect opponent to demonstrate actual test feedback and correction.
Leave the input empty to generate from scratch.

## Review a publication

The editor receives the original brief and the writer's draft in a separate model call. When the
pipeline pauses, open **Inbox** to inspect the draft and editorial review. Submit `approved: true`
and a `feedback` string, which may be empty when no further changes are needed. The response schema
rejects `approved: false`; cancel the run to stop it. Revision receives the brief, draft, editorial
review and human feedback. Artifacts are produced only after approval and revision.

## CLI and checks

From the repository root after starting the engine:

```sh
bin/knotra validate examples/starter/hello/pipeline.yaml --profile examples/local/profile.yaml
bin/knotra run examples/starter/hello/pipeline.yaml --profile local --wait
bin/knotra run examples/starter/research-dossier/pipeline.yaml --profile local --wait
bin/knotra run examples/starter/tic-tac-toe/pipeline.yaml --profile local --wait
bin/knotra run examples/starter/publication/pipeline.yaml --profile local
```

For publication, find the request with `bin/knotra requests list --run RUN_ID --all --json`, then
submit a `response.json` containing, for example:

```json
{ "approved": true, "feedback": "Use two short paragraphs and a warmer closing invitation." }
```

Use `bin/knotra requests respond REQUEST_ID --outputs response.json`, then
`bin/knotra runs watch RUN_ID`. Download any result with
`bin/knotra artifacts download ARTIFACT_ID --output FILE_NAME`.

`go test ./examples/starter` checks all five scenarios against the actual bundled profile without
model calls. `PYTHONDONTWRITEBYTECODE=1 python3 examples/starter/research_test.py` checks scoring,
eligibility, and rejection of invented evidence. Frontend contract tests verify packaging, localized
metadata and data bindings. Opt-in browser acceptance against a real engine exercises generated
results, independent tests, human approval and exact downloaded artifact bytes.

</details>

<details>
<summary>Repair a playable game — full reference</summary>

# Repair a playable game

Start here before the [service fleet release gate](https://github.com/knotra-dev/engine/wiki/Examples). This exercise uses
the existing [game starter](https://github.com/knotra-dev/engine/blob/main/examples/starter/tic-tac-toe/pipeline.yaml), with a deliberately incorrect
module supplied through `initial_source`. Its opponent chooses the first empty square and can lose.
The engine tests this module first, supplies the actual failure and source to the model, then tests
the correction. The tests are fixed package files; the model cannot edit them.

From the repository root, with quickstart running:

```sh
bin/knotra run examples/starter/tic-tac-toe/pipeline.yaml \
  --profile local --inputs examples/showcase/game-repair/inputs.json
bin/knotra runs watch RUN_ID
bin/knotra artifacts list --run RUN_ID
bin/knotra artifacts download HTML_ARTIFACT_ID --output index.html
```

Use `--endpoint` if quickstart prints a different address. Open the downloaded HTML to play offline.
The independent final verifier also publishes `test-report.json`; `game.js` is retained separately.
There are at most four loop iterations, including the initial candidate. The run fails at the limit
and publishes no playable game if the verifier cannot establish the contract.

In desktop, inspect **build · Iteration 1 → check** for the failure and **Iteration 2 → generate**
for the supplied feedback. Then inspect the passing check and final verifier. A model may need more
than one correction. With no `initial_source`, the same pipeline generates from scratch, and can
pass in one iteration. This exercise does not portray its seeded mistake as a model-generated error.

To repair your own module, provide a JSON file with an `initial_source` string instead of the sample
inputs. The exact CommonJS API and test expectations are in
[game-contract.md](https://github.com/knotra-dev/engine/blob/main/examples/starter/tic-tac-toe/game-contract.md).

</details>

<details>
<summary>Six teams, one evidence portfolio — full reference</summary>

# Six teams, one evidence portfolio

This showcase evaluates six different help-center launch plans against the same three fictional
offers. Independent agents extract evidence, code checks that evidence against the original files,
and six branches apply different budgets, deadlines and priorities. Paired decision briefs converge
into one dossier for human approval.

The root graph contains 24 executable nodes:

- Three source-reading agents, each granted only `files.read`.
- Three verifiers checking quotations, monthly prices, setup times and control/support codes.
- Six parallel scenario comparisons using the starter workflow's scoring rules.
- Six scenario reports containing the calculated selection, eligibility and next checks.
- Three decision briefs comparing launch feasibility, cost/ownership and support/design priorities.
- One portfolio assembler, one human review and one publication step.

The scenarios include a three-day launch, a lean startup, engineering ownership, managed support,
design control and an impossible combination of budget and deadline. The last case must select no
offer. Scores and eligibility are calculated by code; the agents cannot invent a winner.

## Run

Start the local quickstart engine with Docker, Compose and Ollama. Its `local` profile supplies
`model_main` (`qwen3.5:9b` with tool calling) and the isolated `python_box` sandbox. From the
repository root:

```sh
bin/knotra validate examples/showcase/portfolio-review/pipeline.yaml \
  --profile examples/local/profile.yaml
bin/knotra run examples/showcase/portfolio-review/pipeline.yaml --profile local
```

Pass `--endpoint http://127.0.0.1:8788` if the engine uses a different address. Inspect the run graph and
the agents' saved model/tool activity in the app. Each source agent reads its assigned package file
and submits structured evidence through `knotra_finish`.

When Inbox receives the portfolio review, inspect the dossier and machine-readable comparison. The
request and its files persist across engine restarts. Approve with `approved: true`, your `reviewer`
name and `comments`, or cancel the run if the evidence is insufficient.

Publication preserves the reviewed dossier bytes and adds `review.json` with the reviewer, comments
and reviewed file hashes. The ZIP contains all six scenario reports, three briefs, the original
source files, the dossier and the comparison.

The pipeline caps execution at six concurrent nodes, 128 node instances, 40 model calls, 100 tool
calls and 30 minutes. Only the three extraction nodes call the model; all later analysis and
packaging use Python in isolated Docker sandboxes.

## Check the deterministic stages

```sh
python3 -m unittest discover -s examples/showcase/portfolio-review/tests -v
```

These checks use the actual bundled source files. They reject corrupted quotations and facts,
confirm all six expected selections including the infeasible scenario, and check the portfolio ZIP
and byte-preserving approval record. The sources are exercise data, not current vendor facts.

</details>

<details>
<summary>Service fleet release gate — full reference</summary>

# Service fleet release gate

A release owner needs more than an AI opinion: executed checks against one repository version, clear
blockers, reviewable risks and authorization tied to the exact files. This package runs that process
through isolated sandboxes and saved human requests.

The supplied commerce snapshot contains six small executable Python services: orders, billing,
identity, inventory, notifications and search. Their regression tests exercise prices, rounding,
authorization expiry, stock reservations, duplicate delivery and Unicode search normalization. Every
result shown in the screenshots comes from executing the supplied snapshot.

## What executes

The default graph has 30 nodes and six parallel service lanes. Each lane runs three checks:

- Python `unittest` regression tests, including a minimum executed-test count and source-byte
  checks.
- Request/response compatibility against the declared baseline API contract.
- Nine rules on the declared deployment configuration: non-root UID, read-only root, no privilege or
  host networking, dropped capabilities, pinned image, memory limit, bounded canary and pinned
  rollback image.

The matrix checks complete service coverage and the snapshot hash on every result. Any failed check
blocks the run **before agents, human authorization or publication**. Check artifacts remain
available to diagnose the failure. Unsupported API schema constructs fail rather than reporting a
pass.

Three independent agents review security configuration, API compatibility and operational readiness.
Each can only read its scoped evidence and the release policy. They return recommendations with
exact citations; code rejects invented citations. Recommendations remain model advice, separately
labeled from executed checks. A human then authorizes the packet with a reviewer, change ticket and
comments.

Publication preserves the reviewed bytes and packages the snapshot, executed results, cited reviews
and `authorization.json` with their SHA-256 hashes.

## Run the supplied snapshot

Start `knotra quickstart` with Docker and Ollama, then open another terminal at the repository root.
Use `bin/knotra` after `make build helper`, or replace it with the absolute path to a downloaded
CLI. Python 3 is needed on the host only for the snapshot utilities; sandbox checks use
`python_box`.

```sh
mkdir -p .knotra/release-gate
python3 examples/showcase/release-gate/scripts/pack_snapshot.py \
  examples/showcase/release-gate/sample \
  --output .knotra/release-gate/repository.zip
bin/knotra validate examples/showcase/release-gate/pipeline.yaml \
  --profile examples/local/profile.yaml
bin/knotra artifacts upload .knotra/release-gate/repository.zip \
  --media-type application/zip --json
```

Copy the returned `artifact.id`:

```sh
bin/knotra run examples/showcase/release-gate/pipeline.yaml \
  --profile local --artifact repository=ARTIFACT_ID
bin/knotra runs watch RUN_ID
```

Pass `--endpoint http://127.0.0.1:8788` if you chose another engine address. The same pipeline uses an
OpenAI or Anthropic connection when its engine profile supplies `model_main` and `python_box`. See
[model profiles](https://github.com/knotra-dev/engine/wiki/Deployment); no model name is embedded in the pipeline.

Open the actual run in desktop. Select a service test node to inspect its execution and metrics;
select an agent to inspect its evidence reads and model iterations. In Inbox, inspect the dossier
and raw checks, then submit:

```json
{
  "approved": true,
  "reviewer": "Release owner",
  "change_ticket": "CHG-1042",
  "comments": "Reviewed executed gates, canary monitoring and rollback ownership."
}
```

While waiting, stop quickstart and restart with the same directory. The request and reviewed files
remain available without repeating completed checks. Cancel to withhold authorization. Download
`authorized-release.zip` after approval.

## Use your own service inventory

Prepare an explicit snapshot directory with a `release.json` manifest and the referenced source,
tests, baseline/candidate API contracts and deployment files. The
[sample manifest](https://github.com/knotra-dev/engine/blob/main/examples/showcase/release-gate/sample/release.json) is the input contract. No working-directory files are
implicitly sent to the engine. Inspect the snapshot before uploading; archive paths, duplicate
files, links and size limits are checked.

Generate lanes for another inventory, then pack and upload that snapshot:

```sh
python3 examples/showcase/release-gate/scripts/build_pipeline.py \
  /path/to/release-snapshot/release.json \
  --output examples/showcase/release-gate/pipeline.json
python3 examples/showcase/release-gate/scripts/pack_snapshot.py \
  /path/to/release-snapshot --output .knotra/release-gate/repository.zip
bin/knotra run examples/showcase/release-gate/pipeline.json \
  --profile YOUR_PROFILE --artifact repository=ARTIFACT_ID
```

Upload the new ZIP first and use its new ID. The generated JSON is valid YAML 1.2 and stays in the
same package directory as the adapters and policy. The snapshot's service set must match the
compiled lanes exactly; adding a service cannot silently leave it unchecked. The manifest supports
1–50 services. Concurrency remains capped at six; each service adds three executable nodes.

The regression adapter discovers `test_*.py` with Python `unittest`. Supply the project dependencies
in a trusted, pinned sandbox image; this package does not install dependencies during a run. For
other languages or CI systems, replace that adapter while retaining the evidence IDs, snapshot
identity, nonzero executed-test count and explicit failure result. API contracts use `type`,
`properties`, `required`, `enum` and `items`. Deployment configuration uses the JSON structure in
the [sample](https://github.com/knotra-dev/engine/blob/main/examples/showcase/release-gate/sample/orders/deployment.json).

This is a reusable release evidence gate for controlled production and enterprise experiments. Its
workflow combines actual test execution, deterministic blockers, scoped model analysis, durable
review and immutable files. Authenticated approval identities and organization-specific policy
remain separate integration work. A typed reviewer string is not an identity verification or digital
signature.

## Verify and exercise a blocker

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover \
  -s examples/showcase/release-gate/tests -v
```

The checks execute all 36 sample regression tests, reject incompatible contracts and unsafe
configurations, check archive paths and service coverage, reject invented agent citations and verify
byte-preserving authorization. To try a blocked run, make a copy of the sample snapshot, add a new
value to an existing **response** enum or set `privileged` to `true`, pack it again and upload it as
a new artifact. The release gate fails and no authorization request is created.

</details>

<details>
<summary>Real integration pipeline — full reference</summary>

# Real integration pipeline

This package exercises all nine Knotra node types in **15 static node declarations** (12 in the root
graph, one foreach body, one loop body, and one child pipeline). Each successful run creates 18
dynamic node instances.

The process builds a CSV file, calculates statistics through MCP, asks a local model for a summary,
and runs an agent that reads the CSV, calls MCP, writes a Markdown report and checks it with Python.
A switch selects human approval; the unused fallback is skipped. Concurrent foreach iterations
double the input numbers, a bounded loop counts two iterations, and a child pipeline assembles the
approved report. A second MCP tool archives the summary with an idempotency key. The last code node
verifies the published file.

The package is used by `internal/integration/TestRealConcurrentPipelines`. That test starts the real
engine and a separate functional MCP service, then submits three independent runs with different
markers: one through the CLI, two through the HTTP client. Ollama, Docker, PostgreSQL and the model
are real services; their execution is not replaced by test doubles. The generated EngineProfile
grants only the resources needed by this package.

## Run the acceptance test

Start PostgreSQL, Ollama with `qwen3.5:9b`, and Docker/Colima. Build the Linux sandbox helper as
described in the repository README and pull `python:3.13-alpine`. Then run from the repository root:

```sh
export KNOTRA_TEST_REAL=1
export KNOTRA_TEST_DATABASE_URL='postgres://localhost/knotra_dev?sslmode=disable'
export KNOTRA_TEST_OLLAMA='http://127.0.0.1:11434'
go test -mod=readonly -race -count=1 -timeout 30m ./internal/integration \
  -run '^TestReal(ConcurrentPipelines|ProcessRecovery)$' -v
```

Use the PostgreSQL credentials appropriate for your local installation. With the bundled Compose
setup, start `docker compose up -d --wait`; PostgreSQL uses port `25432`. The
[running guide](https://github.com/knotra-dev/engine/wiki/Deployment) contains the development connection string and
helper/firewall setup. The test creates and drops its own schema; it does not reset existing tables.

Optional environment variables:

| Variable                     | Default                                           |
| ---------------------------- | ------------------------------------------------- |
| `KNOTRA_TEST_HELPER`         | `.knotra/bin/sandbox-helper` under the repository |
| `KNOTRA_TEST_WORKDIR`        | `.knotra/integration-work` under the repository   |
| `KNOTRA_TEST_FIREWALL_IMAGE` | `knotra-firewall:dev`                             |
| `DOCKER_HOST`                | Current Docker context                            |

On macOS, keep the work directory under a directory shared with Colima. The test listens only on
loopback addresses. Its MCP service computes statistics and saves actual archive records to disk.
The sandbox secret is a harmless generated test value.

## Assertions

- All three runs finish successfully through the public CLI/client/API.
- Invalid human answers are rejected before valid answers are accepted.
- Concurrent foreach results retain input order; the loop stops after two bodies.
- The unselected branch is skipped and the declared child permissions are checked.
- Each agent uses its own input file, tools and workspace.
- Each final report contains its run marker and excludes markers from other runs.
- Artifact byte count and SHA-256 match the downloaded content.
- MCP run sessions are separate, and archival writes happen once per run.
- Execution events show overlapping leaf work across multiple runs.
- No containers belonging to the completed runs remain.

Ordinary `go test ./...` checks that this package compiles offline but skips the real service test
unless `KNOTRA_TEST_REAL=1` is set. Failed acceptance runs keep their local evidence directory for
diagnosis; successful runs clean it up.

## Recovery without a model

`recovery.yaml` publishes a JSON artifact containing a random nonce, asks for human approval, and
checks the file in a second sandbox. The recovery test starts the actual River engine in a separate
process and kills it while the approval is open. It restarts the engine using the same database and
data directory, then answers through the CLI. The test checks that the engine and request IDs,
deadline, artifact bytes and SSE event history survive, and that completed code does not execute
again. A second run is cancelled through the CLI; a later human answer must return HTTP 409 and
downstream code must remain unexecuted.

This test needs Docker and PostgreSQL, but no model or MCP service:

```sh
export KNOTRA_TEST_RECOVERY=1
export KNOTRA_TEST_DATABASE_URL='postgres://localhost/knotra_dev?sslmode=disable'
go test -mod=readonly -race -count=1 -timeout 10m ./internal/integration \
  -run '^TestRealProcessRecovery$' -v
```

The same helper, work directory and Docker settings apply. Setting `KNOTRA_TEST_REAL=1` also enables
this recovery test.

</details>
