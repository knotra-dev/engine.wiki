# Configure the engine

For one machine, use [Getting started](Getting-started). The default API address is `http://127.0.0.1:8787`.

| Setting | Use it for |
| --- | --- |
| `KNOTRA_DATABASE_URL` | PostgreSQL connection |
| `--profile FILE` | Models, tools, secrets, and sandbox limits |
| `--data-dir DIR` | Local engine files |
| `--listen HOST:PORT` | API listener |
| `--cors-origin URL` | Allow one browser client origin |

Use [the local profile](https://github.com/knotra-dev/engine/blob/main/examples/local/profile.yaml) as a starting point. Model providers are Ollama, OpenAI, and Anthropic. Provider keys come from the engine environment through profile secret references.

## Multiple servers

```mermaid
flowchart TD
    API["API"] --> DB[("Shared PostgreSQL")]
    Scheduler["Scheduler"] --> DB
    Workers["Executors"] --> DB
    API --> S3[("Shared S3 bucket")]
    Scheduler --> S3
    Workers --> S3
```

Set the same database, bucket, prefix, and profile on each server. Create the bucket first; supply AWS credentials through workload identity or the standard AWS environment variables.

Commands below assume `knotra` is on your `PATH`.

```sh
export KNOTRA_DATABASE_URL='postgres://USER:PASSWORD@DATABASE/knotra?sslmode=require'
export KNOTRA_S3_BUCKET='knotra'
export KNOTRA_S3_PREFIX='production'
export KNOTRA_S3_REGION='us-east-1'

# Run each command on its intended server.
knotra serve --role api --profile profile.yaml
knotra serve --role scheduler --profile profile.yaml
knotra serve --role executor --host-id worker-1 --profile profile.yaml
```

Give each executor a distinct, stable host ID. For another S3 provider, set `KNOTRA_S3_ENDPOINT` and, if needed, `KNOTRA_S3_PATH_STYLE=true`. The service must support consistent reads and conditional writes (`If-None-Match` / `If-Match`). API and executor hosts need Docker/helper access for workflows using sandboxes.

## Access

Remote access needs `KNOTRA_TOKEN`, `--tls-cert`, `--tls-key`, and a non-loopback listener. Clients use HTTPS and the same token. There is one trusted operator identity; per-user permissions are not implemented.

## Backups

Stop every engine process that can write. Back up PostgreSQL and the complete file/S3 storage together. Restore both before starting the engine again. A database-only backup cannot recover output files or pending results.

For every flag: `knotra serve --help`.
