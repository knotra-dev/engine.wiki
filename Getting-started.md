# Run your first workflow

Prefer the graphical editor? [Desktop's user guide](https://knotra-dev.github.io/docs/) starts with an interactive tour and an optional connection step. Save several model sources in Settings, choose a model on each block, and add external MCP tools when needed. The commands below are the independent Docker/CLI route.

Install [Docker with Compose](https://docs.docker.com/get-started/get-docker/) and [Ollama](https://ollama.com/download). The engine and CLI use prebuilt images; no Go, Make or source checkout is needed. Commands below use a macOS/Linux terminal. On Windows, use a WSL shell with Docker Desktop's WSL integration and Linux containers.

This setup uses host networking. Linux Docker Engine supports it; in Docker Desktop 4.34+, enable **Settings → Resources → Network → Enable host networking**. See [Docker's requirements](https://docs.docker.com/engine/network/drivers/host/).

Start Docker and Ollama. If Ollama is not running as an app or service, run `ollama serve` in its own terminal and leave it open.

## 1. Start the engine

Open a terminal where you want to keep your workflows and engine data:

```sh
mkdir knotra && cd knotra
curl -fsSLO https://raw.githubusercontent.com/knotra-dev/engine/main/compose.container.yaml
docker compose -f compose.container.yaml --profile tools pull
ollama pull qwen3.5:9b
docker compose -f compose.container.yaml up -d --wait
```

The first setup downloads about **6.6 GB** for the model, plus Docker images. Wait for Compose to report the engine as healthy. It runs in the background with profile **local**, using Ollama on this computer at `http://127.0.0.1:11434`.

If `ollama pull` reports `redirect target not allowed` with a non-public `198.18.*` address, your VPN is returning fake IPs. Try disconnecting the VPN and repeating `ollama pull qwen3.5:9b`; reconnect afterward. `ollama list` should show `qwen3.5:9b` before you continue.

## 2. Run a workflow

Stay in the folder containing `compose.container.yaml`. Define a short CLI command for this terminal, then create and run a workflow:

```sh
knotra() {
  docker compose -f compose.container.yaml run --rm -T \
    --user "$(id -u):$(id -g)" cli "$@"
}
knotra info
knotra init hello
knotra run hello/pipeline.yaml --profile local --watch
```

`info` should show `Endpoint: http://127.0.0.1:8787`. `init` creates `hello/pipeline.yaml` beside Compose; `/workspace` in its output means this folder. The run prints `Accepted run …`, then events and finally `Status: succeeded`. Copy that run ID; use it wherever `RUN_ID` appears below.

## 3. Read the result

```sh
knotra artifacts --run RUN_ID
```

In the table, find **NAME = greeting.txt** and copy its **ID** as `ARTIFACT_ID`. Replace that placeholder in:

```sh
knotra artifacts download ARTIFACT_ID -o greeting.txt
cat greeting.txt
```

You should see a short greeting. The downloaded file is beside `compose.container.yaml`. If it already exists, choose another output filename. The CLI runs as your user; receipts and event cursors persist in `.knotra-cli` beside Compose.

To use this separately started engine from Desktop, select **Connect to an existing engine** and use `http://127.0.0.1:8787`; leave its token field empty for this setup. Desktop's local source settings do not rewrite this engine's profiles. For another server, see [connection settings](Deployment#access).

Stop with `docker compose -f compose.container.yaml down`; restart from the same folder with `docker compose -f compose.container.yaml up -d --wait`. Engine files persist in `.knotra-container` and PostgreSQL uses a Docker volume. Keep both; `down --volumes` deletes the database. The engine controls the host Docker socket and needs a trusted operator; workflows still execute in their separate sandboxes.

Prefer a native binary? [Release archives](https://github.com/knotra-dev/engine/releases) need no compiler; keep both helpers beside the executable. Native `init` and offline `validate` also work without Docker.

Next: [create your own pipeline](CLI#create-a-pipeline) or [try another example](Examples).
