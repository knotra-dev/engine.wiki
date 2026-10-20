# Run your first workflow

Install [Git](https://git-scm.com/downloads), [Go 1.27.1 or newer](https://go.dev/doc/install), Make, [Docker with Compose](https://docs.docker.com/get-started/get-docker/), and [Ollama](https://ollama.com/download). Commands below use a macOS/Linux terminal. On Windows, run the tools and Ollama inside WSL, with Docker Desktop’s WSL integration enabled.

On macOS, install Git and Make with `xcode-select --install`; on Ubuntu/WSL, use `sudo apt install git make`.

Start Docker and Ollama. If Ollama is not running as an app or service, run `ollama serve` in its own terminal and leave it open.

## 1. Start the engine

Open a terminal in the folder where you want to keep the source code:

```sh
git clone https://github.com/knotra-dev/engine.git
cd engine
make install
make infra
ollama pull qwen3.5:9b
make dev
```

The first setup downloads the model and Docker images. Wait for `Knotra engine listening`; keep this terminal open. `make dev` loads the included `examples/local/profile.yaml` as profile **local**, using Ollama on this computer.

## 2. Run a workflow

Open a second terminal in the same **engine** folder (the one containing `Makefile`):

```sh
bin/knotra info
bin/knotra run examples/starter/hello/pipeline.yaml --profile local --watch
```

`info` should show `Endpoint: http://127.0.0.1:8787`. The run prints `Accepted run …`, then events and finally `Status: succeeded`. Copy that run ID; use it wherever `RUN_ID` appears below.

## 3. Read the result

```sh
bin/knotra artifacts --run RUN_ID
```

In the table, find **NAME = greeting.txt** and copy its **ID** as `ARTIFACT_ID`. Replace that placeholder in:

```sh
bin/knotra artifacts download ARTIFACT_ID -o greeting.txt
cat greeting.txt
```

You should see a short greeting. The downloaded file is in your engine folder. If it already exists, choose another output filename.

Desktop on the same computer uses `http://127.0.0.1:8787`; leave its token field empty for this setup. For another server, see [connection settings](Deployment#access).

Ctrl-C in the **first** terminal stops the engine. `make stop` stops PostgreSQL and keeps its data. To restart, run `make infra`, then `make dev`, from the engine folder.

Next: [create your own pipeline](CLI#create-a-pipeline) or [try another example](Examples).
