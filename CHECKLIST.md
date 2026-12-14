# Checklist fs-whiteboard

- [ ] Component `fs-components-canvas` (pan, zoom, children at positions; events CardPlaced, ConnectorAdded, ConnectorEdited, ConnectorRemoveRequested): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, components)
- [ ] Forms/block catalog: register block `canvas`, triggers `card-placed` -> `place.set`, `connector-added` -> `connector.add`, `connector-edited` -> `connector.edit`, `connector-remove-requested` -> `connector.remove`; check W1 and run `fs-starter --sample-data --picture` (owner: c2, forms)
- [ ] Form `cards-on-canvas@1.0.0` over the read scopes `places:<board>` and `connectors:<board>` in the board catalog; needs the capnp/read scopes (owner: c2)
- [ ] `board.capnp`: additive step for placement `free`, places and connectors (owner: c3, contracts)
- [ ] fs-blueprint catalog knows the board capabilities `place.set`, `connector.add`, `connector.edit`, `connector.remove` and the module `drawing`; capability `whiteboards` in `schema/capabilities.txt` (owner: c1)
- [ ] Sample data: the module board ships a free-placement sample (6 cards, 2 connectors); then remove `data/sample-board.toml` and point to it (owner: board module)
- [ ] Modules merged to main: fs-module-board (now branch unreviewed/wb2b-read-scope, head 9840c24) and fs-module-drawing (now branch unreviewed/d1-drawing-kind, head b03a095); then pin their tags in scaffold.toml
- [ ] The program opens as the command `fs-whiteboard`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] W2: a Drawing card shows a thumbnail on the canvas and opens `fs-draw` (needs drawing thumbnails and the canvas)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contracts have ids and the CI pin is chosen
