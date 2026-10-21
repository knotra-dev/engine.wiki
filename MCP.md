# Use MCP tools and control Knotra

Knotra has two MCP roles: workflows can call external MCP servers, and an assistant can use Knotra's own MCP server to edit the running Desktop app. Configure both in Desktop Settings.

## Add tools to a workflow

1. In **Settings → MCP servers**, add a server name and its MCP endpoint URL. Use HTTPS, or HTTP for a loopback server. Enter an optional bearer token separately, without the `Bearer` prefix.
2. Choose **Connect and load tools**. Discovery lists tools and their input/output schemas; it does not call them.
3. Enable the tools you want to permit, then save the server.
4. On a Tool block, choose that server and a tool. Fill in its arguments. Simple object inputs appear as fields; advanced JSON and input mappings remain available.
5. On an Agent block, enable each tool the model may use.

The editor chooses a compatible result format: structured output for tools that advertise an output schema, otherwise the MCP content array. Existing custom output contracts are preserved; **Use tool response format** explicitly replaces the result schema when needed. Review downstream bindings when changing a tool or its output format.

Refreshing a server's catalog does not grant newly discovered tools. Changing a saved URL requires a new token or explicit token removal; an existing token is retained only for the same saved URL. Credentials are write-only and stored separately from pipeline packages. Connection changes wait for unfinished runs, including human waits, before the app replaces its local engine configuration. See [Resources](Resources#change-saved-sources-without-interrupting-work).

The Settings flow supports Streamable HTTP MCP. The engine also supports `stdio` MCP processes inside an engine-defined Docker sandbox through manual engine profiles. There is no Settings wizard for arbitrary host commands or `npx` processes. See the [graphical MCP guide](https://knotra-dev.github.io/docs/en/docs/guides/mcp-tools/).

## Inspect an HTTP server from the CLI

Use a current native CLI, or a source build. For an already running MCP server at `http://127.0.0.1:8000/mcp`:

```sh
printf '%s\n' '{"url":"http://127.0.0.1:8000/mcp"}' | knotra mcp discover --json
```

The command reads configuration from stdin and prints `{"tools":[...]}`, sorted by tool name. Each entry contains `name`, optional `title` and `description`, `inputSchema`, and optional `outputSchema`. It initializes an MCP session, lists tools and closes the temporary session. It never sends `tools/call`.

For authentication, the input format references an environment variable rather than containing the secret:

```json
{
  "url": "http://127.0.0.1:8000/mcp",
  "headers": {"Authorization": {"secretRef": "mcp_auth"}},
  "secrets": {"mcp_auth": {"env": "MCP_AUTHORIZATION"}}
}
```

Set `MCP_AUTHORIZATION` privately to the complete authorization header value, including `Bearer ` if the server uses bearer authentication, then pass this JSON file on stdin. Do not put the token in the URL, JSON file or command arguments. URLs cannot contain user credentials, query parameters or fragments; redirects are rejected.

Discovery has a 15-second request deadline and bounded cleanup. Catalogs are limited to 1,024 tools and an 8 MiB capability snapshot; each input/output schema is limited to 1 MiB. Tool names must match `[A-Za-z0-9_.-]{1,128}`. Invalid schemas, duplicates, unavailable credentials or an unreachable server fail discovery. The desktop wrapper also bounds the process lifetime and output.

To wire tools into hand-written YAML, declare a server alias under `spec.mcp`, reference its engine connection, and grant only the tool names needed by the block. The [Tool fixture](https://github.com/knotra-dev/engine/blob/main/contracts/v1/fixtures/positive/tool/pipeline.yaml) and [Agent fixture](https://github.com/knotra-dev/engine/blob/main/contracts/v1/fixtures/positive/agent/pipeline.yaml) show the exact shape. The engine profile's `allowedTools` remains the outer limit.

## Let an assistant control the running app

1. Open Knotra and wait for its workspace to load.
2. Open **Settings → Control Knotra with MCP → Copy configuration**.
3. Paste that configuration into your assistant's MCP settings and connect it. Keep Knotra open.
4. Ask the assistant to read `knotra://guide` and `knotra://schema/v1` before creating or editing pipelines.

The copied configuration supplies the bundled executable and private bridge descriptor. Do not make your own descriptor or copy its private contents into a pipeline. Its command is:

```text
knotra mcp serve --desktop --bridge-file <private descriptor path from Settings>
```

This is a stdio MCP server for the Desktop app. It does not start an engine or execute a workflow on connection. Tools update the same pipelines, sources and engine session that you see in Knotra.

The [Desktop control guide](https://knotra-dev.github.io/docs/en/docs/guides/control-knotra/) covers assistant setup and common tasks.

The server exposes 29 tools, grouped by purpose:

| Task | Tools |
| --- | --- |
| Inspect or navigate the app | `app_status`, `app_navigate` |
| Work on pipelines | `pipeline_list`, `pipeline_get`, `pipeline_create`, `pipeline_update`, `pipeline_delete`, `pipeline_validate`, `pipeline_publish` |
| Connect model providers | `model_source_list`, `model_source_catalog`, `model_source_save`, `model_source_refresh`, `model_source_remove`, `model_source_sign_in`, `model_source_sign_in_status`, `model_source_sign_in_cancel` |
| Connect external MCP servers | `mcp_server_list`, `mcp_server_discover`, `mcp_server_save`, `mcp_server_refresh`, `mcp_server_remove` |
| Manage the engine connection | `engine_status`, `engine_start`, `engine_stop`, `engine_connect`, `engine_disconnect` |
| Run work and inspect files | `engine_call`, `artifact_download` |

`engine_call` accepts a closed set of operations for profiles/resources, package validation and publishing, runs, node instances/history, human requests and artifacts. It is not an arbitrary HTTP proxy. Use its advertised schema for the required fields. `artifact_download` returns integrity-checked metadata and base64 content; the bridge limits responses to 8 MiB, so open larger files in the app.

### Preserve edits and retry safely

Read a pipeline before changing it. Pass its `revision` as `expectedRevision`; omit package fields you want to preserve. Unsaved drafts and active edits are protected. Use `allowDirty:true` only after reading and intentionally retaining or replacing those edits. A conflict requires a fresh read rather than an overwrite. Publishing creates an immutable engine definition; it does not start a run.

Before changing, refreshing or removing a saved model source or MCP server, list it and pass its current numeric `connection.revision` as `expectedRevision`. New sources omit `id` and `expectedRevision`. Provider login still needs the user to finish the account sign-in flow. Saved keys/tokens are write-only; changing a credential's endpoint requires explicit credential handling.

App mutations require a unique `requestId`. After an uncertain response, reuse the same ID and identical arguments **within the current app session**. These replay receipts do not survive an app restart: list/read and reconcile the resulting state before retrying an uncertain create or edit. After a definitive busy rejection, read the latest state and use a new request ID.

Engine writes use a separate durable `operationId`, including publishing, starting/cancelling/resuming runs and answering human requests. Reuse it for the same engine operation after a lost response. `pipeline_publish` requires both its app request ID and engine operation ID. Do not confuse the human request's `requestId` in `engine_call` with an app mutation replay ID.

[CLI commands](CLI) · [Connection and model declarations](Resources) · [Engine HTTP API](HTTP-API)
