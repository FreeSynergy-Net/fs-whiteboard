# FreeSynergy Whiteboard - description package

fs-whiteboard is a **description package**: it holds no program code. A whiteboard is a board whose cards sit at free places on a canvas. The arrangement is served by the module `board` (repo `fs-module-board`: placement kind `free`, command `board.place.set`, connectors), the vector content by the module `drawing` (repo `fs-module-drawing`), the canvas by the component `canvas` (`fs-components-canvas`, not built yet).

- `scaffold.toml` - the blueprint: program `whiteboard`, modules `board` and `drawing`, component `canvas`, one frontend.
- `forms/` - W1: one board on the canvas; drag a card (`board.place.set`), draw arrows between cards (`board.connector.add`, `board.connector.edit`, `board.connector.remove`), a Drawing card placed by reference.
- `texts/` - words (en, de) as text objects.
- `data/` - interim sample whiteboard (6 cards, 2 connectors), until the module board ships its own.
- Opens as `fs-whiteboard`. The drawing editor is a different program, `fs-draw`.

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Working version, only lightly tested, may change. Slice W1: descriptions and texts only. **Nothing is visible yet**: the canvas component does not exist and the form `cards-on-canvas` is not in the board catalog. Not run against the host, not released (no tag). Open items: `CHECKLIST.md`. Design: [DESIGN.md](DESIGN.md).
