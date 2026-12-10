# Christmas.exe — agent guide

Single-file canvas animation. Everything lives in `index.html` (HTML + inline CSS + inline JS). No build step, no dependencies.

## Run locally
Open `index.html` in a browser, or `python3 -m http.server` and visit http://localhost:8000. Press `R` to restart the 20 s loop.

## Deploy
GitHub Pages serves `main` / root. Every push to `main` goes live at https://kriangsakwork.github.io/christmas-exe/ within ~1 min. Work on a branch and only push/merge to `main` when the owner approves.

## Code map (`index.html`)
- `duration` — loop length (seconds). Timeline cues in `cues` must stay ≤ `duration`.
- Tree points: canopy, trunk, ribbon helix, ornaments, lights — each has a `reveal` time (s).
- `star`, `presents`, `sleighArt`, `deerArt` — ASCII / pixel art data.
- `code` + `cues` — the "winter.py" panel; `cues` = `[time, lineIndex]` pairs.
- `arrange()` — responsive layout (wide vs. portrait).
- `draw(t)` — per-frame render order: background → flight → tree → presents → code panel → progress bar.

## Rules
- Keep it one self-contained file; no external requests except fonts/CDN if really needed.
- Keep the seeded `random()` so the tree looks the same every load.
- Keep `<meta name="claude:search">` accurate if the scene changes.
- Test both a wide (desktop) and a tall (phone) viewport after layout changes.
