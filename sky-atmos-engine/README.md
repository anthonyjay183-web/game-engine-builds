# Sky Atmos Engine — project copy

Extracted from `sky-atmos-engine-slim-v2.html` (60 FPS locked build) into normal project files for Google AI Studio import. No base64-embedded assets: models, JS, and CSS are separate files referenced relatively from `index.html`.

## Layout

- `index.html` — editor page + inline scene scripts; references `assets/app.css`, `assets/app.js`, and preloads each model in `assets/models/`
- `assets/app.js` — bundled scene/editor code (minified)
- `assets/app.css` — editor stylesheet
- `assets/models/*.glb` — 13 vegetation models (trees, LODs, fern, grass)

The model loader maps the app's original logical paths (e.g. `assets/trees/island_tree_01.glb`, kept in each preload link's `data-sky-asset`) to the real files under `assets/models/`.

## Run locally

Serve over HTTP (model fetch does not work reliably from `file://`):

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Import into Google AI Studio

Upload/import this zip as a project (files at zip root), or upload the folder contents keeping the `assets/` structure. Do not paste the old single-file HTML into chat — its base64 payload exceeds context limits. If AI Studio asks what to change, point it at `index.html` / `assets/app.js`; the `.glb` files are binary assets and should be kept as-is.

## File sizes

- `assets/app.css` — 22,447 bytes
- `assets/app.js` — 1,118,880 bytes
- `assets/models/fern_02.glb` — 1,059,376 bytes
- `assets/models/fir_sapling.glb` — 1,133,632 bytes
- `assets/models/fir_sapling_lod.glb` — 252,180 bytes
- `assets/models/grass_bermuda.glb` — 419,840 bytes
- `assets/models/grass_seed.glb` — 291,836 bytes
- `assets/models/grass_tall.glb` — 676,076 bytes
- `assets/models/island_tree_01.glb` — 1,977,144 bytes
- `assets/models/island_tree_01_lod.glb` — 454,124 bytes
- `assets/models/island_tree_02.glb` — 1,848,768 bytes
- `assets/models/island_tree_02_lod.glb` — 432,744 bytes
- `assets/models/meadow_weeds.glb` — 1,216,328 bytes
- `assets/models/tree_small_02.glb` — 1,755,376 bytes
- `assets/models/tree_small_02_lod.glb` — 466,788 bytes
- `index.html` — 226,603 bytes
