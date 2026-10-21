# Configure the engine

Start with [a local run](Getting-started) using prebuilt Docker images.

## Images and local settings

The public images `ghcr.io/knotra-dev/engine` and `ghcr.io/knotra-dev/firewall` support Linux `amd64` and `arm64`. The engine image includes the CLI, Linux sandbox helper and Docker CLI.

| Tag | Meaning |
| --- | --- |
| `latest`, `main` | Follow successful main-branch builds |
| `sha-<full-commit>` | Pin one commit |
| `v…` | Pin a tagged release; release tags do not move `latest` |

To pin Compose, set `KNOTRA_IMAGE=ghcr.io/knotra-dev/engine:TAG` and `KNOTRA_FIREWALL_IMAGE=ghcr.io/knotra-dev/firewall:TAG` in your environment or a `.env` file beside `compose.container.yaml`, replacing `TAG` with the same chosen tag. Then run `docker compose -f compose.container.yaml --profile tools pull` and `docker compose -f compose.container.yaml up -d --wait`.

Engine files default to `${PWD}/.knotra-container`; `KNOTRA_CONTAINER_DATA_DIR` selects another **absolute** host path. Compose mounts it at the identical container path so sandbox containers can access staged files. PostgreSQL persists in a separate Docker volume on loopback port `25432`. The engine controls the local Docker socket; use `KNOTRA_DOCKER_SOCKET` if it is not `/var/run/docker.sock`.

`docker compose -f compose.container.yaml down` keeps data; adding `--volumes` deletes PostgreSQL. Keep both stores and the same data path across restarts. Remote access still requires a token and TLS; the local Compose setup binds the API to loopback.

## Configure a source installation

The advanced commands below use the optional [source development setup](https://github.com/knotra-dev/engine#develop-from-source). Run them on the **engine machine**, from the cloned `engine` folder. The Docker quickstart above does not require this toolchain.

`examples/local/profile.yaml` is included in the checkout; local Ollama needs no API key. `make dev` supplies the local database URL and creates `.knotra` for engine files. Keep that folder across restarts.

For cloud models, create a key in [OpenAI API keys](https://platform.openai.com/api-keys) or [Claude Console](https://platform.claude.com/settings/keys). Your profile's `secrets` entries name the environment variables the engine reads. The engine access token below is a separate setting.

For account-backed CLI models, use `codex` or `claude` instead. Install the corresponding CLI on the engine machine and finish `codex login` or `claude auth login` as the engine OS user. API keys are not used by those adapters. Their required isolation flags and account state are checked before use; workflow tools still run through Knotra's permissions. The standard container image does not configure those host account logins for you. [Resources](Resources) lists all supported provider choices.

## Managed connection manifests

Desktop normally writes and applies this configuration for its own local engine. Use **Settings → Model sources** and **MCP servers**, then select connections on blocks. See [model setup](https://knotra-dev.github.io/docs/en/docs/guides/connect-models/) and [MCP tools](https://knotra-dev.github.io/docs/en/docs/guides/mcp-tools/).

For an advanced native CLI setup, `quickstart` and `doctor` accept `--connections-file`. This JSON manifest overlays several connections onto the persistent quickstart profile. For example, save this as `connections.json`:

```json
{
  "models": {
    "local_ollama": {
      "provider": "ollama",
      "model": "qwen3.5:9b",
      "baseUrl": "http://127.0.0.1:11434"
    },
    "account_codex": {"provider": "codex", "model": "default"}
  },
  "mcp": {
    "local_tools": {
      "transport": "streamable_http",
      "url": "http://127.0.0.1:8000/mcp",
      "allowedTools": []
    }
  },
  "secrets": {},
  "remove": [],
  "removeMcp": []
}
```

The example declares local Ollama, a Codex account and a local MCP endpoint. The empty MCP allowlist grants no tools; discover the server and explicitly add the names you need. Install/sign in to each provider and start the specified server before using it. The manifest can also contain only MCP connections or no model connections.

With a native release bundle and Docker available, run:

```sh
knotra quickstart --connections-file ./connections.json --dir ./knotra-managed --no-run
```

Infrastructure starts independently of model availability; admission checks the selected model/tools when a run is submitted. This command reads the manifest at startup. Editing the file does not hot-reload a manually started engine. Keep the same `--dir` and ports to retain its runs and files; use `--no-run` to avoid submitting the built-in example.

| Manifest field | Effect |
| --- | --- |
| `models` | Add or replace model connections by ID |
| `mcp` | Add or replace MCP connections by ID |
| `secrets` | Map secret IDs to environment variable names, such as `{"provider_key":{"env":"OPENAI_API_KEY"}}` |
| `remove` | Remove explicitly named model connection IDs from the base profile |
| `removeMcp` | Remove explicitly named MCP connection IDs from the base profile |

Omitted connections are preserved; removing an entry from the manifest alone does not remove an editable base-profile connection. The overlay preserves unrelated sandboxes and other base settings, and writes a separate `managed-profile.json` without rewriting `profile.json`. If an ID is both removed and supplied, the supplied connection wins. The input limit is 4 MiB; unknown fields and inline credential values are rejected.

Model `auth` and MCP `headers`/`env` credentials use `{"secretRef":"provider_key"}` with a corresponding `secrets` environment reference. MCP Authorization environment values include the full header value, while model key references contain the API key. Keep secrets out of the manifest, pipeline YAML and source control. [MCP discovery](MCP#inspect-an-http-server-from-the-cli) shows the header-reference format.

Desktop uses immutable per-launch manifest and credential references, and tracks desired, staged and applied snapshots. It waits until all unfinished runs are terminal before switching its owned engine to new sources, including when a run is paused or waiting for a human. The idle admission handshake closes the final check/start race. A manually connected remote engine is not reconfigured by local Settings. See [Architecture](Architecture#connections-and-admitted-runs).

## Access

For Desktop on the same computer, skip this section. Otherwise, complete local setup and stop the engine with Ctrl-C.

1. Obtain a TLS certificate for your server's hostname from your certificate issuer/server admin. Replace the two paths below with its PEM certificate and private-key files on the engine machine.
2. In that terminal, create a token with OpenSSL and start the listener:

```sh
export KNOTRA_TLS_CERT='/absolute/path/to/certificate.pem'
export KNOTRA_TLS_KEY='/absolute/path/to/private-key.pem'
export KNOTRA_TOKEN="$(openssl rand -hex 32)"
printf '%s\n' "$KNOTRA_TOKEN"
KNOTRA_LISTEN=0.0.0.0:8787 make dev
```

Save the printed token privately for clients and restarts. Expected: `Knotra engine listening`; leave the terminal open. Allow client access to TCP port 8787 in your firewall.

Connect to `https://YOUR-CERTIFICATE-HOSTNAME:8787` with the same token ([Desktop settings](https://github.com/knotra-dev/desktop/wiki/Engine-connection), [API check](HTTP-API)). For someone else's server, get both values from its owner.

All token holders have operator access. For browser clients, set `--cors-origin` to the page's scheme, hostname, and port, without a path.

## Multiple servers

Advanced setup: for separate API, scheduler, and executor machines, build a checkout on each with `make build`. Use a **new database/storage setup**: changing settings does not migrate existing files.

```mermaid
flowchart TD
    API["API"] --> DB[("Shared PostgreSQL")]
    Scheduler["Scheduler"] --> DB
    Workers["Executors"] --> DB
    API --> S3[("Shared S3 bucket")]
    Scheduler --> S3
    Workers --> S3
```

Before starting processes, set these environment variables in **each server's terminal**:

| Variable | Value to obtain or choose |
| --- | --- |
| `KNOTRA_DATABASE_URL` | Same PostgreSQL URL everywhere; database admin/provider supplies host, database, username and password |
| `KNOTRA_S3_BUCKET`, `KNOTRA_S3_REGION` | Create a bucket in your storage provider's console; copy its name and region |
| `KNOTRA_S3_PREFIX` | Choose a folder-like prefix, such as `production`; use the same value everywhere |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Bucket credentials from your storage provider; alternatively configure workload identity |

For another S3 provider, set `KNOTRA_S3_ENDPOINT` to its endpoint URL and `KNOTRA_S3_PATH_STYLE=true` if required. Storage must support consistent reads and conditional writes (`If-None-Match` / `If-Match`).

Copy the same profile to each checkout. Model URLs must work from executors; `127.0.0.1` means that machine. For sandbox workflows, API and executor hosts need Docker running, `make helper firewall`, and the profile's sandbox images pulled locally.

Run **one command per intended machine**, from its `engine` folder. The API machine also needs the token/TLS settings above:

```sh
bin/knotra serve --role api --listen 0.0.0.0:8787 --profile examples/local/profile.yaml
bin/knotra serve --role scheduler --profile examples/local/profile.yaml
bin/knotra serve --role executor --host-id worker-1 --profile examples/local/profile.yaml
```

Expected: API logs `Knotra engine listening`; others log `Knotra worker started`. Keep a unique, stable `--host-id` per executor. Clients connect to the API machine.

## Backups

Stop all engine processes first. Back up PostgreSQL and all file storage (`.knotra-container` for Compose, `.knotra` for source setup, or your configured shared directory/S3 bucket) together; restore both before restarting. A database-only backup cannot recover output files or pending results.

All flags: run `docker run --rm ghcr.io/knotra-dev/engine:latest serve --help`, or `bin/knotra serve --help` from a built checkout.
