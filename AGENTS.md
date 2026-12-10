# Christmas.exe — agent guide

Single-file canvas animation. Everything lives in `index.html` (HTML + inline CSS + inline JS). No build step, no dependencies.

## Run locally
Open `index.html` in a browser, or `python3 -m http.server` and visit http://localhost:8000. Press `R` to restart the 20 s loop (two 10 s scenes).

## Deploy
GitHub Pages serves `main` / root. Every push to `main` goes live at https://kriangsakwork.github.io/christmas-exe/ within ~1 min. Work on a branch and only push/merge to `main` when the owner approves.

## Code map (`index.html`)
- `duration` — loop length (seconds). Timeline cues in `cues` must stay ≤ `duration`.
- Tree points: canopy, trunk, ribbon helix, ornaments, lights — each has a `reveal` time (s).
- Shared renderer: `clearGrid()` → `plot()` per point → `flushGrid()`. Every 3D object (tree, gifts, snowman, glass, plinth, globe snow) is a glyph point cloud fed through it, so all objects share one look and occlude each other. Add new objects as points, not vector shapes.
- `presents` (box point clouds), `floorRings`, `star`, `sleighArt` / `deerArt` (drawn with the same glyph `sprite()`).
- Scene 02: `glassPoints`, `basePoints`, `snowman`, `globeSnow`; `drawGlobeScene(t)`.
- `code` + `cues` — the "winter.py" panel; `cues` = `[time, lineIndex]` pairs.
- `arrange()` — responsive layout (wide vs. portrait).
- `draw(t)` — background → (flight → `drawTreeScene`) or `drawGlobeScene` → code panel → progress bar.

## Rules
- Keep it one self-contained file; no external requests except fonts/CDN if really needed.
- Keep the seeded `random()` so the tree looks the same every load.
- Keep `<meta name="claude:search">` accurate if the scene changes.
- Test both a wide (desktop) and a tall (phone) viewport after layout changes.
