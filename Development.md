# Work on the engine

Install Git, Make, and the Go version listed in [go.mod](https://github.com/knotra-dev/engine/blob/main/go.mod). Commands below use a macOS/Linux shell. In a terminal, clone the source (skip cloning if you already have it):

```sh
git clone https://github.com/knotra-dev/engine.git
cd engine
make install
make build
make check
```

Run later commands from this same `engine` folder. `make install` downloads dependencies; `make build` creates `bin/knotra`. `make check` must finish without errors: it runs lint, formatting, vet, and race tests. No model, paid key, PostgreSQL, or Docker is needed for these checks.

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

For SQL changes, run `make generate-sql` from the checkout and include changed files under `internal/store/db` in your commit. For pipeline behavior, update the schema, diagnostics, [fixtures](https://github.com/knotra-dev/engine/tree/main/contracts/v1/fixtures), runtime, and relevant Wiki page together.

## Test with PostgreSQL and Docker

Start Docker first. In a **fresh terminal**, from the `engine` checkout, run this isolated test setup (port 25433 must be free):

```sh
export COMPOSE_PROJECT_NAME=knotra-tests
export KNOTRA_PG_PORT=25433
make infra
export KNOTRA_TEST_DATABASE_URL='postgres://knotra:knotra-development@127.0.0.1:25433/knotra?sslmode=disable'
export KNOTRA_TEST_HELPER="$PWD/.knotra/bin/sandbox-helper"
export KNOTRA_TEST_WORKDIR="$PWD/.knotra/test-work"
export KNOTRA_TEST_FIREWALL_IMAGE=knotra-firewall:dev
export KNOTRA_TEST_RECOVERY=1
make integration
```

`make infra` starts disposable PostgreSQL and builds/downloads sandbox helpers and images. The URL above matches that test database's default credentials; do not replace it with production credentials. Expected: Go package results marked `ok`, with no `FAIL`; real model, Desktop, S3, and Kubernetes tests still require their separate opt-ins.

When finished, in the **same test terminal**, remove only this test database and its data:

```sh
docker compose down --volumes
```

For the full CI setup, see [the integration job](https://github.com/knotra-dev/engine/blob/main/.github/workflows/go.yml). To run the app while developing, follow [Getting started](Getting-started); for engine and Desktop together, use [the development workspace](https://github.com/knotra-dev/dev).

All local tasks: `make help`. [Contributing](https://github.com/knotra-dev/engine/blob/main/CONTRIBUTING.md) · [Security reports](https://github.com/knotra-dev/engine/blob/main/SECURITY.md)
