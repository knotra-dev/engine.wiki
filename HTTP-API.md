# Connect an app

CLI and Desktop use the engine's HTTP API at `/v1`. To use Desktop, follow [connection settings](https://github.com/knotra-dev/desktop/wiki/Engine-connection); the steps below are for checking a connection or building a client.

To let an assistant create pipelines, configure saved sources and operate the same workspace visible in Desktop, use [Knotra's MCP control server](MCP#let-an-assistant-control-the-running-app). The engine HTTP API operates engine data; it does not edit Desktop's local drafts or OS credential store. Desktop's private admission-control handshake is for its owned child and is not a public source-editing API.

## Check the connection

1. Start the engine with [Getting started](Getting-started) and leave its terminal open.
2. Open another terminal on the **same computer**. No particular folder is needed. Run:

```sh
curl --fail http://127.0.0.1:8787/v1/info
```

Expected: JSON containing `"protocol":"knotra.desktop/1"`, an `engineId`, and `"principalId":"local"`. Other fields describe the engine version and supported features. A connection error means the engine is stopped or the address/port is wrong.

For a token-protected engine, get the address and token from its owner ([your own server](Deployment#access)). In your **client terminal**, replace the values below. Remote addresses use HTTPS; a local engine may still use `http://127.0.0.1:8787`. Leave `/v1` off the address:

```sh
export KNOTRA_ENDPOINT='https://engine.example.com:8787'
export KNOTRA_TOKEN='token-from-owner'
curl --fail "$KNOTRA_ENDPOINT/v1/info" \
  -H "Authorization: Bearer $KNOTRA_TOKEN"
```

Expected: the same protocol, with a `principalId` starting with `token-`. HTTP 401 means the token is missing or wrong. For TLS errors, check the hostname, certificate validity, and whether the client trusts its issuer.

## Make requests

Prefix each route below with the engine address; for example, local runs are at `http://127.0.0.1:8787/v1/runs`. Include the authorization header on every request if the engine uses a token.

| Action | Route |
| --- | --- |
| Engine info | `GET /v1/info` |
| Validate a package | `POST /v1/packages/validate` |
| Start a run | `POST /v1/runs` |
| List runs | `GET /v1/runs` |
| Inspect a run | `GET /v1/runs/{runId}` |
| Follow live events | `GET /v1/runs/{runId}/events` (SSE) |

Replace `{runId}` with the `id` of a run returned by the API, or copied from CLI/Desktop. The [OpenAPI file](https://github.com/knotra-dev/engine/blob/main/docs/api/desktop-v1.openapi.json) gives request bodies and response examples.

- Create `Idempotency-Key` once per write (for example, with JavaScript's `crypto.randomUUID()`); reuse that exact value when retrying after a lost response.
- For SSE, save the received event's `id` and send it as `Last-Event-ID` when reconnecting.
- Keep cached data separate for each `engineId` and `principalId` from `/info`.
- Browser clients need the page's origin allowed on the engine with `--cors-origin` ([configuration](Deployment#access)).

[Go client](https://github.com/knotra-dev/engine/tree/main/internal/client) · [API implementation](https://github.com/knotra-dev/engine/tree/main/internal/api)
