# Run your first workflow

Install Go ([version](https://github.com/knotra-dev/engine/blob/main/go.mod)), Make, Docker with Compose, and Ollama. Start Docker and Ollama.

```sh
git clone https://github.com/knotra-dev/engine.git
cd engine
make install
make infra
ollama pull qwen3.5:9b
make dev
```

Keep that terminal open. In another terminal, from the same checkout:

```sh
bin/knotra run examples/starter/hello/pipeline.yaml --profile local --watch
```

The workflow asks the model for a greeting and saves it as a file. Copy the printed run ID:

```sh
bin/knotra artifacts --run RUN_ID
bin/knotra artifacts download ARTIFACT_ID -o greeting.txt
```

To use Desktop, enter `http://127.0.0.1:8787` in its connection settings.

Ctrl-C stops the engine. `make stop` stops PostgreSQL and keeps its data. Repeat `make infra` and `make dev` to start again.

Next: [create your own pipeline](CLI#create-a-pipeline) or [try another example](Examples).
