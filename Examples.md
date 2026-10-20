# Examples

Start the [local engine](Getting-started) and use its `knotra` shell helper. Run these commands beside `compose.container.yaml`.

Download the examples once (skip this if you already have an `examples` folder):

```sh
curl -fsSL https://github.com/knotra-dev/engine/archive/refs/heads/main.tar.gz | tar -xz --strip-components=1 engine-main/examples
```

You should now have `examples/starter/tic-tac-toe/pipeline.yaml`. No build or engine restart is needed. The walkthroughs use default inputs.

| Example | What happens |
| --- | --- |
| [Hello](https://github.com/knotra-dev/engine/tree/main/examples/starter/hello) | A model writes a greeting; a code step saves the file |
| [Research dossier](https://github.com/knotra-dev/engine/tree/main/examples/starter/research-dossier) | Agents read supplied sources; code checks their quotes and compares options |
| [Tic-tac-toe](https://github.com/knotra-dev/engine/tree/main/examples/starter/tic-tac-toe) | A model writes game logic, fixes failing tests, and exports playable HTML |
| [Publication](https://github.com/knotra-dev/engine/tree/main/examples/starter/publication) | A writer drafts, an editor reviews, and a person gives feedback |
| [Release gate](https://github.com/knotra-dev/engine/tree/main/examples/showcase/release-gate) | Advanced: checks a repository ZIP, then asks for review and approval |

## Try the game

```sh
knotra run examples/starter/tic-tac-toe/pipeline.yaml --profile local --watch
```

Wait for `Status: succeeded`. Copy the ID from `Accepted run …` as `RUN_ID`. List its files with `knotra artifacts --run RUN_ID`; find **NAME = index.html** and copy its **ID** as `HTML_ARTIFACT_ID`:

```sh
knotra artifacts download HTML_ARTIFACT_ID -o index.html
```

Open `index.html` from this folder in a browser to play. If that filename exists, choose another `-o` name. The workflow fails if its tests still fail after four attempts.

## Respond to a review

Start the publication example:

```sh
knotra run examples/starter/publication/pipeline.yaml --profile local
```

Copy its **Run** value as `RUN_ID`. The model needs time to draft and review; repeat these checks until `approve` shows `waiting_human` and a request appears:

```sh
knotra status RUN_ID
knotra requests --run RUN_ID --json
```

Read that request's `prompt`, `inputs` (brief, draft, editor findings), and `responseSchema`. Copy the **id** of the request with **status = open** as `REQUEST_ID`.

For **this publication example**, if you approve, create `response.json` beside `compose.container.yaml` using your text editor:

```json
{"approved": true, "feedback": "Keep it concise and apply the editor's corrections."}
```

Edit `feedback` to your own instructions, then submit:

```sh
knotra requests respond REQUEST_ID --outputs response.json
knotra runs wait RUN_ID
```

Expect `Status: succeeded`; [list and download](CLI#inspect-and-control-a-run) `publication.md` and `review-history.json`. This only creates files. If you do not approve, leave the request open or use `knotra cancel RUN_ID`. Other workflows require the fields in their own `responseSchema`.

Research examples use supplied exercise data, not live web searches. For release-gate, its [packer script](https://github.com/knotra-dev/engine/blob/main/examples/showcase/release-gate/scripts/pack_snapshot.py) creates the ZIP from the included `sample` folder; reviewer names and ticket numbers are entered fields, not verified identities.
