# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development

No build step — all files are plain HTML/JS served statically. To run locally:

```bash
python3 -m http.server
# then open http://localhost:8000
```

The pages must be served (not opened as `file://`) because they `fetch()` the style JSON files.

## Architecture

This is a static map platform showcase with three pages and three MapLibre GL style files.

### Pages

| File | Purpose |
|---|---|
| `index.html` | Landing page — live map hero with cinematic auto-tour background |
| `demo.html` | Interactive style demo with animated tourist tour (Bangkok/Chiang Mai/Phuket) |
| `editor.html` | Split-pane style editor — Monaco on the left, live map on the right |

### Map Stack

- **MapLibre GL JS v4** — renderer (`unpkg.com/maplibre-gl@4`)
- **PMTiles v3** — tile protocol (`unpkg.com/pmtiles@3`); registered via `maplibregl.addProtocol('pmtiles', ...)` before any map is created
- **Tile source** — `pmtiles://https://atlas.awhere.online/tiles/earth` (single PMTiles archive, source name `protomaps`)
- **Glyphs** — `https://mapboss.github.io/atlas-assets/fonts/{fontstack}/{range}.pbf`
- **Sprites** — `https://mapboss.github.io/atlas-assets/sprites/v4/{light|dark}`

### Style Files (`styles/`)

Three MapLibre GL style JSONs, all using the same `protomaps` source and 9 source-layers (`earth`, `landcover`, `landuse`, `water`, `roads`, `buildings`, `boundaries`, `places`, `pois`):

- `light.json` — Atlas Standard Light (sprite: `v4/light`)
- `dark.json` — Atlas Standard Dark (sprite: `v4/dark`)
- `mbstyle.json` — Atlas MAPBOSS / Standard (sprite: `v4/light`)

All three have a `3d-buildings` layer (`fill-extrusion`, `minzoom: 15`) that is **hidden by default** (`visibility: none`). Toggle it with `map.setLayoutProperty('3d-buildings', 'visibility', 'visible'|'none')`.

The `mapboss:flavor` metadata field identifies the style variant (`light`, `dark`, `mbstyle`).

### Editor key details (`editor.html`)

- Monaco Editor loads asynchronously from jsDelivr (`cdn.jsdelivr.net/npm/monaco-editor@0.47.0`)
- A `<textarea>` fallback is shown while Monaco loads or if it fails to load
- **`suppressApply` flag** — must be set to `true` before any programmatic `setValue()` call, then cleared via `requestAnimationFrame`, to prevent the auto-apply timer from firing on non-user edits
- Map is created once on page load; subsequent style changes use `map.setStyle()` (never `map.remove()` + recreate)

### `tiles/` directory

Gitignored. Contains local PMTiles files used during development; not committed.
