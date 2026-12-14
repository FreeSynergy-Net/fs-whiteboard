# FreeSynergy Whiteboard - design

Status: slice W1 is a description-only package (no program code, by design: rule 12). What is not built says so.

## Place in the model
A whiteboard is a board with the placement kind `free` (cut CUT-whiteboard-drawing, rev 3). The program places references: notes, tasks, pictures, documents and drawings are objects of their own modules; the board stores only where they sit.

## Parts
- Module `board`: placement `free` (x, y, width, height as exact decimals, stacking order), `board.place.set` writes only the moved card; connectors (`board.connector.add`, `board.connector.edit`, `board.connector.remove`) reference two cards; a connector whose card is gone stays and is marked dangling. Read scopes `board-places:<board>` and `board-connectors:<board>`. A free board refuses `card.move` and `lane.*`.
- Module `drawing`: the kind `Drawing`; a Drawing card is placed by reference (`drawing.get`). Editing drawings is the program `fs-draw`.
- Component `canvas` (`fs-components-canvas`): pan, zoom, children at positions. Not built yet.

## Slice W1
One window (`forms/W1-cards-on-canvas.toml`): the board on the canvas, drag = `board.place.set`, arrows via the connector commands. Sample data: a whiteboard of 6 cards and 2 connectors in `data/sample-board.toml` (interim). Not yet: a drawing preview on its card (W2), cards the viewer may not read are shown as "not visible to you" by the host.

## Rules that apply to every FreeSynergy program
- Layers are separate: the program delivers functions and data, a frontend arranges, a style styles. No colors, spacing or fonts here.
- Own data stays in the person's own data folder; sync and storage follow fs-objects and fs-files.

## Open
See `CHECKLIST.md`.
