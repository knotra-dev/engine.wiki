# Examples

Start the [local engine](Getting-started), then pick a workflow:

| Example | What happens |
| --- | --- |
| [Hello](https://github.com/knotra-dev/engine/tree/main/examples/starter/hello) | A model writes a greeting; a code step saves the file |
| [Research dossier](https://github.com/knotra-dev/engine/tree/main/examples/starter/research-dossier) | Agents read supplied sources; code checks their quotes and compares options |
| [Tic-tac-toe](https://github.com/knotra-dev/engine/tree/main/examples/starter/tic-tac-toe) | A model writes game logic, fixes failing tests, and exports playable HTML |
| [Publication](https://github.com/knotra-dev/engine/tree/main/examples/starter/publication) | A writer drafts, an editor reviews, and a person gives feedback |
| [Release gate](https://github.com/knotra-dev/engine/tree/main/examples/showcase/release-gate) | Service checks run before agent review and human approval |

## Try the game

```sh
bin/knotra run examples/starter/tic-tac-toe/pipeline.yaml --profile local --watch
bin/knotra artifacts --run RUN_ID
bin/knotra artifacts download HTML_ARTIFACT_ID -o index.html
```

Open `index.html` in a browser. The workflow allows four attempts; it fails if the fixed tests still don't pass.

## Respond to a review

```sh
bin/knotra requests --run RUN_ID --json
bin/knotra requests respond REQUEST_ID --outputs response.json
```

Fill `response.json` with the fields requested by that workflow. Pending requests and their files survive an engine restart.

Research examples use supplied exercise data, not live web searches. Release-gate reviewer names and ticket numbers are entered fields, not verified identities.
