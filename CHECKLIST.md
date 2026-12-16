# Checklist fs-whiteboard

- [ ] Component `fs-components-canvas` (pan, zoom, children at positions; events CardPlaced, ConnectorAdded, ConnectorEdited, ConnectorRemoveRequested): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, components)
- [ ] Forms/block catalog: register block `canvas`, triggers `card-placed` -> `board.place.set`, `connector-added` -> `board.connector.add`, `connector-edited` -> `board.connector.edit`, `connector-remove-requested` -> `board.connector.remove`; check W1 and run `fs-starter --sample-data --picture` (owner: c2, forms)
- [ ] Form `cards-on-canvas@1.0.0` over the read scopes `board-places:<board>` and `board-connectors:<board>` in the board catalog; needs the capnp/read scopes (owner: c2)
- [ ] `board.capnp`: additive step for placement `free`, places and connectors (owner: c3, contracts)
- [ ] fs-blueprint catalog knows the board capabilities `board.place.set`, `board.connector.add`, `board.connector.edit`, `board.connector.remove` and the module `drawing`; capability `whiteboards` in `schema/capabilities.txt` (owner: c1)
- [ ] Sample data: the module board ships a free-placement sample (6 cards, 2 connectors); then remove `data/sample-board.toml` and point to it (owner: board module)
- [ ] Modules merged to main: fs-module-board (now branch unreviewed/wb2b-read-scope, head 2c45446) and fs-module-drawing (now branch unreviewed/d1-drawing-kind, head b03a095); then pin their tags in scaffold.toml
- [ ] The program opens as the command `fs-whiteboard`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] W2: a Drawing card shows a thumbnail on the canvas and opens `fs-draw` (needs drawing thumbnails and the canvas)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contracts have ids and the CI pin is chosen
- [ ] Sample data: the Note refs (`note-idea`, `note-question`, `note-result`) in `data/sample-board.toml` are placeholders (no notes module or note sample exists); the Task refs use the task sample ids 101 and 102 of fs-tasks-testdata. Replace when a notes module ships samples; `z` is left out until the board sample shows the rank key text.
- [ ] capabilities.txt lines for the topic `whiteboards` and the four board keys `board.place.set`, `board.connector.add`, `board.connector.edit`, `board.connector.remove` (c3 row 5f)
- [ ] The action `board.connector.remove` is left out of forms/W1-cards-on-canvas.toml: the trigger words (forms 0.10.0, components contract/triggers.toml) have no word for removing a connector. The missing word is ONE line in the components `contract/triggers.toml` (C4, additive data) plus the interim enum of forms, which ends at forms 0.11.0 (ruling B: one source, no third list); then put the action back (16.12.2026, C2, 3d N1)
- [ ] The three actions use the contract words `move` (card placed), `connect` and `connector-edit` (canvas slots of C4's model); the window needs the block `canvas` (components contract, `unreviewed/canvas-block-r3`) and a starter on forms 0.10.0 or newer before it opens
- [ ] The `[[message]]` rows at the end of forms/W1-cards-on-canvas.toml copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (owner: forms)
- [ ] The `[[sample.set]]` no longer names `data = "data/sample-board.toml"` (not a field of the host's sample spec: source, form, type, count, distinct, empty, cases, invalid, fixed, fields, full); the sample board needs a fixed source `board.sample` in fs-forms-testdata (owner: C2) or the module board's own sample
- [ ] The empty view says why and offers its first step as an action: today text only; no create command fits yet (whiteboard: placing needs a card to place; marketplace and sound: the module is missing).
