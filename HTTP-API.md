# Connect an app

The engine serves HTTP at `/v1`. CLI and Desktop use the same API.

```sh
curl http://127.0.0.1:8787/v1/info
```

Check that the response uses protocol `knotra.desktop/1` before connecting.

| Action | Route |
| --- | --- |
| Engine info | `GET /v1/info` |
| Validate a package | `POST /v1/packages/validate` |
| Start a run | `POST /v1/runs` |
| List runs | `GET /v1/runs` |
| Inspect a run | `GET /v1/runs/{runId}` |
| Follow live events | `GET /v1/runs/{runId}/events` (SSE) |

Use the [OpenAPI file](https://github.com/knotra-dev/engine/blob/main/docs/api/desktop-v1.openapi.json) for request bodies, responses, and the remaining routes.

- Keep the original `Idempotency-Key` when retrying a write after a lost response.
- Reconnect event streams with `Last-Event-ID`.
- Scope cached data to the engine and principal IDs returned by `/info`.
- Remote connections require HTTPS and a bearer token. Browser clients also need an allowed CORS origin.

[Go client](https://github.com/knotra-dev/engine/tree/main/internal/client) · [API implementation](https://github.com/knotra-dev/engine/tree/main/internal/api)
