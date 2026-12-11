# Islands

A small browser visualization of the classic "Number of Islands" problem. It generates a random 10×10 grid of land and water, draws it on a canvas with [Konva](https://konvajs.org/), and shows how many islands the grid contains.

An island is a group of land cells joined horizontally or vertically. Cells that touch only at a corner are separate islands.

## Running it

There are no dependencies to install and no build step. Open `islands.html` in a browser:

```sh
open islands.html
```

Each page reload generates a new random grid.

## How it works

1. `generateIslandGrid` fills a 10×10 grid with `"1"` (land) and `"0"` (water). Each cell has a 40% chance of being land.
2. The grid is drawn as green (land) and blue (water) squares inside a 500×500 Konva stage.
3. A depth-first search visits each unvisited land cell, marks its whole island as visited, and increments the island count.
4. The count appears below the grid.

## Project layout

| Path | Purpose |
| --- | --- |
| `islands.html` | Entry page; loads Konva, the stylesheet and the script |
| `js/islands.js` | Grid generation, rendering and island counting |
| `css/islands.css` | Centers the canvas and the island count |
| `lib/konva.min.js` | Bundled Konva v10.14.0 |

## Configuration

The grid size, canvas size and border are constants at the top of `js/islands.js` (`ROWS`, `COLS`, `WORLD_WIDTH`, `WORLD_HEIGHT`, `BORDER`). The land probability is the third argument to `generateIslandGrid` (default `0.4`).

Note that the call to `generateIslandGrid` passes `10, 10` directly instead of `ROWS, COLS`. If you change `ROWS` or `COLS`, update that call as well.
