# Pipelines

A package contains YAML and explicitly included supporting files. A trusted `EngineProfile` supplies connections, permissions and limits.

```mermaid
flowchart TD
    Input["Typed inputs"] --> Model["llm / agent"]
    Model --> Check["code / tool"]
    Check --> Decide{"switch"}
    Decide -->|"ready"| Human["human approval"]
    Decide -->|"revise"| Loop["bounded loop"]
    Loop --> Model
    Human --> Output["Values + artifacts"]
```

This is a design sketch: cycles are expressed with a `loop` node, while each graph remains acyclic.

| Node | Use it for |
| --- | --- |
| `llm` | One structured model response |
| `agent` | A bounded model/tool conversation |
| `code` | An isolated command with typed inputs/outputs |
| `tool` | One MCP tool call |
| `switch` | Selecting a branch |
| `human` | A saved request awaiting a validated response |
| `foreach` | Bounded collection processing |
| `loop` | Sequential, bounded correction |
| `pipeline` | Calling another packaged pipeline |

Start from the [hello YAML](https://github.com/knotra-dev/engine/blob/main/examples/starter/hello/pipeline.yaml) or [other examples](https://github.com/knotra-dev/engine/wiki/Examples). Validate locally, then against the engine:

```sh
bin/knotra validate examples/starter/hello/pipeline.yaml --profile-file examples/local/profile.yaml
bin/knotra validate examples/starter/hello/pipeline.yaml --remote --profile local
```

| Contract | Covers |
| --- | --- |
| [Notation](https://github.com/knotra-dev/engine/wiki/Reference-Notation) | Documents, ports, bindings and all nine node types |
| [Execution](https://github.com/knotra-dev/engine/wiki/Reference-Execution) | Readiness, publication, retries, cancellation and unknown effects |
| [Profiles](https://github.com/knotra-dev/engine/wiki/Reference-Profiles) | Models, secrets, MCP, sandboxes and permission narrowing |
| [Validation](https://github.com/knotra-dev/engine/wiki/Reference-Validation) | Package paths, CEL, limits, diagnostics and conformance fixtures |
| [JSON Schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json) | Machine validation |

The four reference pages and JSON Schema jointly define v1. `missing` differs from `null`; completed outputs are validated before publication. A pipeline cannot grant itself permissions, and nested permissions can only narrow.

<details>
<summary>Knotra Notation — full reference</summary>

# Knotra Notation

Status: implemented contract v1, verified on October 5, 2026. The compiler lives in
`internal/contract`; execution lives in `internal/scheduler`, `internal/queue`, `internal/executor`
and `internal/adapters`. Setup is described in the [running guide](https://github.com/knotra-dev/engine/wiki/Deployment).

The contract specifies exact YAML fields, data types, references, states, and observable behavior.
Contract fixtures and tests verify these rules.

| Document                                                | What it defines                                                       |
| ------------------------------------------------------- | --------------------------------------------------------------------- |
| [Contract v1](https://github.com/knotra-dev/engine/wiki/Reference-Notation)                           | Pipeline, ports, Binding, scopes, and nine types of node              |
| [Execution Semantics](https://github.com/knotra-dev/engine/wiki/Reference-Execution)            | Ready, skip/null/error, loops, ABI, retry, cancellation, and recovery |
| [EngineProfile](https://github.com/knotra-dev/engine/wiki/Reference-Profiles)             | Models, MCP, secrets, sandbox, capabilities, and permissions          |
| [Validation and Package](https://github.com/knotra-dev/engine/wiki/Reference-Validation)        | YAML/CEL/DataSchema, files, limits, and diagnostics                   |
| [JSON Schema](https://github.com/knotra-dev/engine/blob/main/schemas/knotra-v1.schema.json)         | Structural validation of Pipeline and EngineProfile                   |
| [Contract fixtures](https://github.com/knotra-dev/engine/wiki/Reference-Validation) | 39 positive and negative cases                                        |
| [Client APIs](https://github.com/knotra-dev/engine/wiki/HTTP-API)                        | Package reception, commands, events, human requests, and artifacts    |

Supported: `llm`, `agent`, `code`, `tool`, `switch`, `human`, `foreach`, `loop`, and `pipeline`.
Portable process description is separated from engine trusted configuration; JSON values are
separated from file artifacts.

JSON Schema validates structure. The semantic compiler additionally validates references, DAG, CEL,
and permissions; admission validates actual resources. Execution tests validate states and recovery.
Python fixture checks cover only parsing and structure; the Go suite also validates semantics.

Implemented model adapters are Ollama, OpenAI Responses and Anthropic Messages. Unknown providers
are rejected at admission. Real scenarios and check limits are described in
[report](https://github.com/knotra-dev/engine/wiki/Verification), further directions in [roadmap](https://github.com/knotra-dev/engine/wiki/Development).

</details>
