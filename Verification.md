# Verification map

Default checks need no model weights or paid credentials. Service checks are opt-in and use disposable development resources.

```mermaid
flowchart LR
    A[Unit / race / fixtures] --> B[PostgreSQL + Docker + MCP]
    B --> C[Process kill + backup / restore]
    C --> D[Distributed roles + S3]
    D --> E[Kubernetes acceptance]
    A --> F[Opt-in live models]
```

## Re-run the baseline

From the repository root:

```sh
make check
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s examples/showcase/release-gate/tests -v
```

[Development](https://github.com/knotra-dev/engine/wiki/Development) contains service setup and exact opt-in commands. [Desktop checks](https://github.com/knotra-dev/desktop#checks-and-build) cover frontend/native clients.

## What each layer establishes

| Layer | Checks | Boundary |
| --- | --- | --- |
| Unit + race | Contract, scheduler, adapters, clients, recovery rules | No real infrastructure by default |
| Database + Docker/MCP | Ownership, budgets, publication, isolation, cleanup | Requires explicitly enabled services |
| SIGKILL + restore | Saved results, stable requests/deadlines, retained files/events | Recorded backup check uses a stopped engine |
| Distributed roles + S3 | Independent processes/directories, drain, remote outcomes | Fixture models; limited provider/fault coverage |
| Kubernetes | Pod distribution, scale-down, API replacement, forced executor loss, artifact transfers | Recorded pods share one physical node |
| Live models | Selected local or paid-provider paths | Passing examples do not establish general model quality or throughput |

## Historical acceptance evidence

The rows below summarize records from **20–21 October 2026**. They are historical results, not tests newly run while writing this Wiki.

| Recorded environment | Observed result |
| --- | --- |
| OrbStack Kubernetes `v1.35.6+orb1`, PostgreSQL 18.6, MinIO; engine `4ac73bf` | 11 workflows, 33 fixture calls/debits; active scale-down and saved-outcome recovery passed |
| Kubernetes Docker sidecars | Five Python executions; three consumers on distinct executor pods; artifact hashes, tool debits and cleanup checked |
| Independent API/scheduler/executor processes, PostgreSQL/River 0.48.0 + S3 | 30 fixture calls/debits; worker drain, API replacement and recovery after S3 write before database publication passed |
| Real MinIO + fault fixtures | Conditional creation/replacement and selected ambiguous/timed-out upload cases passed |
| Local three-executor processes | 18 three-node workflows; 54 fixture calls/debits before and after worker drain |
| Real Ollama `qwen3.5:9b` | Structured output, replay without a new call, and Docker agent completion passed |

Full commands, versions, fault details and recorded caveats are retained below.

## Before service acceptance

Use a development database and disposable bucket/namespace. Tests create isolated database schemas; S3 tests leave objects under isolated prefixes. Clean those test resources explicitly.

Live S3 tests require both endpoint and bucket, AWS-chain credentials, atomic `If-None-Match: *` creation, ETag/`If-Match` replacement and consistent reads. With neither endpoint nor bucket set, distributed tests use a local S3 fixture.

Kubernetes fixtures require caller-prepared deployments, matching engine profiles, local Docker for API/executors and shared PostgreSQL/S3; they create neither a cluster nor a production deployment. The tested setup used privileged Docker sidecars.

The Kubernetes harness needs `client_connection_check_interval=1s` on disposable PostgreSQL before queries start, API port-forward restart after pod replacement, and exclusive model-fixture use for exact call counts. Keep the supplied namespace disposable; the harness does not delete it.

## Limits to retain

- One-node Kubernetes success does not cover physical node loss or cross-machine network faults.
- Selected S3 fault fixtures do not establish availability during provider outages or compatibility with every provider.
- Real-model adapter checks do not cover River/PostgreSQL restart recovery.
- Typed approval fields do not verify identity or provide digital signatures.
- Unknown external effects require [explicit resolution](https://github.com/knotra-dev/engine/wiki/Reference-Execution); detailed observations can be incomplete/truncated.

<details>
<summary>Verification — full reference</summary>

# Verification

Default checks need no model weights or paid credentials. Integration checks use explicitly enabled
services and disposable test databases. Passing examples demonstrate their tested paths; they do not
establish throughput or universal model quality.

## Reproduce

From the repository root:

```sh
make check
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover \
  -s examples/showcase/release-gate/tests -v
```

[CONTRIBUTING](https://github.com/knotra-dev/engine/wiki/Development#integration-tests) describes PostgreSQL, Docker, MCP and recovery
test setup. [Desktop](https://github.com/knotra-dev/desktop#checks-and-build) covers frontend,
native and real-engine client checks. Contract fixtures are documented
[separately](https://github.com/knotra-dev/engine/wiki/Reference-Validation).

| Suite                  | Scope                                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| Go unit/race checks    | Contract validation, scheduler decisions, adapters, clients and recovery rules                           |
| PostgreSQL integration | Transactions, ownership, budgets, receipts, requests and publication                                     |
| Distributed roles      | Public service processes, independent local directories, S3 protocol, worker drain and remote outcome recovery |
| Kubernetes acceptance  | Executor pod distribution, active scale-down, API replacement, forced pod deletion and Docker sandbox artifact transfers |
| Docker/MCP integration | Isolation, tool execution, cancellation and resource cleanup                                             |
| Process recovery       | SIGKILL boundaries, saved outcomes, stable requests, original deadlines and no repeated confirmed calls  |
| Backup/restore         | Stopped River engine, real pg_dump/pg_restore, complete files and retained SSE/artifact bytes            |
| Client fixtures        | HTTP/SSE, mutation reconciliation, review and binary integrity; fixture providers return fixed responses |
| Live-model acceptance  | Selected Ollama or explicitly enabled paid-provider scenarios                                            |

River uses PostgreSQL; start the development database with `docker compose up -d --wait`. Tests
create their own runs/artifacts; use a development engine. To inspect scheduler resource costs, use
`python3 scripts/benchmark_scheduler.py --help`; record the binary and environment with new
measurements.

## Recorded examples

On 21 October 2026, Kubernetes acceptance passed against OrbStack Kubernetes `v1.35.6+orb1`,
PostgreSQL 18.6 and MinIO `RELEASE.2025-09-07T16-13-09Z`. The host test harness used `-race`;
pods ran a Linux arm64 build of engine commit `4ac73bf`. API, scheduler and three executors used
independent local directories and shared PostgreSQL/S3, with no shared filesystem between pods.
`TestKubernetesWorkersShareS3AndRecoverPodLoss` completed 11 workflows with exactly 33 model-fixture
calls and matching budget debits. Scaling three executors to two while calls were active preserved
all workflows. A replacement API pod served the original binary artifact. Force-deleting an
executor after its S3 write and before database publication recovered its saved result without
another model call.

`TestKubernetesCodeTransfersArtifactsAcrossPods` completed five real Python executions through
local Docker sidecars. Three parallel consumers ran on three distinct executor pods, read the
producer's artifact from S3 through read-only mounts, and produced reports for an aggregation step.
Artifact bytes/hashes, five tool debits, released execution slots and five closed sandbox resources
were verified. The sidecars used Docker 29.4.0 and its DinD setup wrapper for cgroup nesting.
Initial fixture runs exposed missing PostgreSQL disconnected-client checks, an omitted DinD
wrapper and stale port forwarding after API rollout; those setup issues were corrected before
the passing runs. No engine runtime change was needed. See the
[Kubernetes fixture setup](https://github.com/knotra-dev/engine/wiki/Verification) to reproduce.
All pods used one Kubernetes node; physical node loss and cross-machine network faults remain
untested. These checks exercise the existing Docker sandbox backend inside pods.

On 21 October 2026, `TestMultiworkerServeWithS3AndIndependentDataDirectories` and
`TestMultiworkerRecoversS3OutcomeAfterExecutorCrash` passed with the race detector, PostgreSQL 18.6
and River 0.48.0. Public `app.Serve` ran in independent API, scheduler and executor OS processes,
each with a separate local data directory and a shared S3 HTTP fixture. Three workers completed
work, one drained, and the remaining two completed more: 30 physical model calls, matching budget
debits and remote outcomes. An API replacement read the original binary artifact from remote
storage. A separate SIGKILL check stopped an executor after its S3 write but before PostgreSQL
publication; the scheduler recovered that result and a new executor finished the graph without
repeating the call. Run these checks with:

```sh
KNOTRA_TEST_DATABASE_URL='postgres://USER:PASSWORD@127.0.0.1:5432/TEST_DATABASE?sslmode=disable' \
  go test -race ./internal/integration -run '^TestMultiworker' -count=1 -v
```

The default fixture enforces conditional writes and serves stored bytes. The same two checks and
`TestMultiworkerS3StorageContract` also passed with the race detector against real MinIO
`RELEASE.2025-09-07T16-13-09Z` in an isolated, loopback-only Docker container, using the official
image digest `minio/minio@sha256:14cea493d9a34af32f524e538b8346cf79f3321eff8e708c1e2960462bd8936e`.
The storage contract checks concurrent identical creation, preservation after conflicting writes,
ETag-based replacement and stale-write rejection, metadata reads, and missing-object classification.
The model provider remained a fixed HTTP fixture. These checks do not cover other S3 providers,
cross-host network faults, Kubernetes sandbox configuration, or communication between separate machines.

`TestAttemptLeaseCoversBlockedOutcomeUpload` also passed with the race detector and PostgreSQL:
attempt ownership renewed while a remote upload stayed blocked beyond an injected shorter lease,
then published once with one model call and budget debit. S3 fault fixtures passed under the race
detector for late timed-out mutable writes, retries after a lost successful upload response,
ambiguous HTTP 404s, unavailable duplicate verification, and missing ETags or unsupported conditional
replacement. These controlled faults do not establish availability during real provider outages.

The Docker-enabled queue SIGKILL suite passed with the race detector (720.613 seconds), as did
the Docker adapter suite (59.739 seconds) and stopped backup/restore acceptance. The broader
integration run exposed an outdated run-session operation-count expectation: affinity now fences
the second tool before creating its intent. That assertion was updated and the case passed on
rerun; the other integration cases passed. The final upload-lease change was checked separately
with the blocked-upload regression, runtime/affinity race tests and another real-MinIO run.

To use a live S3-compatible provider, supply a disposable existing bucket and credentials through
the normal AWS credential chain, then run the same test command above with these additional values:

```sh
export KNOTRA_TEST_S3_ENDPOINT='http://127.0.0.1:9000'
export KNOTRA_TEST_S3_BUCKET='knotra-acceptance'
export KNOTRA_TEST_S3_REGION='us-east-1'
export KNOTRA_TEST_S3_PREFIX='acceptance'
export KNOTRA_TEST_S3_PATH_STYLE='true'
```

Both endpoint and bucket are required for live tests. With neither set, tests use the local fixture.
The provider must implement atomic conditional creation (`If-None-Match: *`) and replacement
(`If-Match` with ETags), plus consistent reads. Tests leave objects under their isolated engine/test
prefixes; remove the disposable bucket or prefixes after testing.

On 20 October 2026, `TestThreeExecutorProcessesShareWorkAndSurviveDrain` passed with the race
detector, real PostgreSQL 18.6 and River 0.48.0. Three executor OS processes shared local storage:
12 three-node workflows completed before one worker drained, then six completed on the remaining
two. All exports matched; exactly 54 physical fixture-model calls and root debits were recorded.
This checks local work sharing and graceful removal, without measuring inference throughput or
covering separate machines, network storage or an in-flight crash.

The same day, `TestOllamaRealStructuredWithoutDocker` and `TestOllamaRealStructuredAndAgent` passed
against actual Ollama `qwen3.5:9b`: structured output, replay without another model call, and agent
completion in Docker. These adapter checks do not exercise River/PostgreSQL restart recovery.

## Boundaries

- Recommendations remain advice; substantive quality requires the workflow's explicit checks.
- Approval stores typed reviewer/ticket fields without authenticated identity or digital signatures.
- Detailed observations can be truncated or incomplete; authoritative results remain separate.
- Unknown external effects require explicit resolution under
  [execution semantics](https://github.com/knotra-dev/engine/wiki/Reference-Execution).
- The recorded backup check covers a stopped engine; online snapshots, network filesystem faults,
  and recovery across separate machines need separate acceptance.

</details>

<details>
<summary>Kubernetes acceptance fixtures — full reference</summary>

# Kubernetes acceptance fixtures

`TestKubernetesWorkersShareS3AndRecoverPodLoss` uses a disposable namespace supplied by the caller.
It scales the `executor` Deployment from three pods to two during active model calls, replaces an
API pod, and force-deletes an executor after its S3 outcome is saved but before database publication.
It checks 33 physical calls, matching budgets, unchanged artifact bytes and recovery without replay.
The harness creates no cluster or infrastructure and does not remove the namespace.

The full `-run '^TestKubernetes'` command also runs
`TestKubernetesCodeTransfersArtifactsAcrossPods`. Load the `kubernetes-sandbox` profile on every
engine role, using the exact `kubernetesSandboxProfile` fixture in
[kubernetes_sandbox_test.go](https://github.com/knotra-dev/engine/blob/main/internal/integration/kubernetes_sandbox_test.go). It requires a `python_box` sandbox with
`python:3.13-alpine`, network `none`, CPU 1, memory 256 MiB, disk 64 MiB and 64 PIDs, with
`process.exec`, `files.read` and `files.write` allowed. The profile needs at least three concurrent
nodes and five tool calls. Every Docker daemon must have the same sandbox image ID.

API and executor pods need local Docker for sandbox admission/execution. In the tested setup, each
has its own Docker sidecar sharing matching absolute data and helper paths (`/var/lib/knotra` and
`/shared`) with its engine container. Pods exchange artifacts through S3 and have no shared
filesystem between them. This exercises the existing Docker backend; no Kubernetes sandbox backend
or production deployment manifests are supplied by these fixtures.
The tested sidecars were privileged and ran the Docker image's `/usr/local/bin/dind` setup wrapper
before starting `dockerd`, enabling the nested cgroup controllers needed for sandbox limits.

Prepare Deployments named `api`, `scheduler`, `executor`, `postgres`, `minio` and `model-fixture`,
with matching `app` labels. Executors need `--execution-workers=1` and their pod name as `--host-id`.
All engine roles share PostgreSQL, S3 configuration and a profile named `kubernetes` containing an
Ollama connection `local`, model `fixture`, pointing to the fixture's port 11434. The Python fixture
is `kubernetes_model_fixture.py`; its `/control` endpoint holds/releases calls and reports counts.

Set `client_connection_check_interval=1s` on the disposable PostgreSQL server before starting engine
queries. The test deliberately blocks publication with an advisory-lock trigger and waits for the
deleted pod's database backend to disappear before releasing it. PostgreSQL's default `0` cannot
detect that dead client while the query waits; reloading the setting after a query has started does
not arm its timer. This is test-fixture configuration, not a production engine change.
See PostgreSQL's [connection settings](https://www.postgresql.org/docs/18/runtime-config-connection.html#GUC-CLIENT-CONNECTION-CHECK-INTERVAL).

Forward API, PostgreSQL, MinIO and model-fixture services to local ports. API forwarding must restart
after the API pod is replaced. Export:

```sh
export KNOTRA_TEST_KUBERNETES=1
export KNOTRA_TEST_KUBE_CONTEXT=YOUR_DISPOSABLE_CONTEXT
export KNOTRA_TEST_KUBE_NAMESPACE=knotra-acceptance
export KNOTRA_TEST_KUBE_API=https://localhost:18487
export KNOTRA_TEST_KUBE_TOKEN=YOUR_FIXTURE_TOKEN
export KNOTRA_TEST_KUBE_CA_CERT=/absolute/path/to/fixture-ca.crt
export KNOTRA_TEST_KUBE_MODEL=http://127.0.0.1:11487
export KNOTRA_TEST_DATABASE_URL=YOUR_DISPOSABLE_POSTGRES_URL
export KNOTRA_TEST_S3_ENDPOINT=http://127.0.0.1:19087
export KNOTRA_TEST_S3_BUCKET=knotra
export KNOTRA_TEST_S3_REGION=us-east-1
export KNOTRA_TEST_S3_PREFIX=YOUR_ENGINE_PREFIX
export KNOTRA_TEST_S3_PATH_STYLE=true
# Set AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for the disposable MinIO service.
go test -race ./internal/integration -run '^TestKubernetes' -count=1 -v
```

Standard `KUBECONFIG` is honored. S3 bucket, prefix, region and credentials must match the deployed
engine. `KNOTRA_TEST_KUBE_PROFILE` optionally selects another profile name. Use this fixture without
other model callers; the test verifies exact call counts. Pods may share one Kubernetes node, so
passing this test alone does not establish recovery across physical machines or node loss.

</details>
