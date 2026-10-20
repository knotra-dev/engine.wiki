# Work on the engine

Use Go from [go.mod](https://github.com/knotra-dev/engine/blob/main/go.mod), then run:

```sh
make install
make check
```

`make check` runs lint, formatting, vet, unit tests, and race checks. It needs no model, paid API key, PostgreSQL, or Docker.

## Where to change things

| Code | Purpose |
| --- | --- |
| `internal/contract` | YAML parsing and validation |
| `internal/scheduler` | Graph decisions |
| `internal/queue`, `internal/executor` | Job delivery and execution |
| `internal/adapters` | Models, MCP, and Docker |
| `internal/store` | PostgreSQL |
| `internal/api`, `internal/protocol` | HTTP API |
| `internal/client`, `internal/cli` | Client behavior and commands |

## Checks

| Change | Run |
| --- | --- |
| Go code | `make check` |
| SQL queries or schema | `make generate-sql`, then commit generated files |
| Pipeline syntax | `go test ./internal/contract` and the [fixtures](https://github.com/knotra-dev/engine/tree/main/contracts/v1/fixtures) |
| Database, Docker, or recovery | [Integration tests](https://github.com/knotra-dev/engine/blob/main/.github/workflows/go.yml) with disposable services |

Keep schema, diagnostics, fixtures, runtime, and these guides in sync when changing pipeline behavior. Don't repeat an external action just because its response was lost.

For engine and Desktop changes together, use [the development workspace](https://github.com/knotra-dev/dev). For all local commands: `make help`.

[Contributing](https://github.com/knotra-dev/engine/blob/main/CONTRIBUTING.md) · [Security reports](https://github.com/knotra-dev/engine/blob/main/SECURITY.md)
