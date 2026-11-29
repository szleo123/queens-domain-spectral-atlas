# Queen’s Domain · Spectral Atlas

An unofficial browser atlas for studying Queen’s Domain’s architecture, vertical structure and area relationships.

**Live atlas:** https://szleo123.github.io/queens-domain-spectral-atlas/

## Run locally

From this directory, run `python -m http.server 8766 --bind 127.0.0.1 --directory .`, then open http://127.0.0.1:8766/ in a current browser. The geometry and rendering library are bundled. Fonts may load from Google Fonts, with local fallbacks.

## Explore

- Drag to orbit; right-drag to pan; scroll to zoom.
- Select an area from the list or click its geometry. Double-click geometry to focus.
- Compare two areas using **Compare with**, or Shift-click a second area.
- Use **Isolate**, **Transparency**, **Outlines**, and **Slice height** to reveal interiors.
- **Separate layers** is diagrammatic and alters distances. Return to the actual layout before interpreting spatial relationships.
- **Connections** shows 14 community-reported relationships, with linked sources. Selecting a pair compares their real geometry.
- **Altars** shows ten source-verified Wing Altar positions. It does not draw fictional travel corridors.
- **F** fits the selection; **Esc** clears it; **Reset view** restores defaults.

## Data and limitations

The atlas uses architectural geometry from [Queen’s Domain Atlas](https://queensdomainatlas.com/), build 26496428, retrieved 2026-11-29. All 15 named areas are included, with 2,201,356 architectural triangles. World coordinates and scale are preserved; no geometric decimation is applied. Source area partitions were validated against the original mesh using the geometry SHA-256 and witness vertices/triangles.

Source-identified cinematic/separate sets, temporary flesh/overgrowth, and nonarchitectural curtain/effect faces are excluded. The extraction itself omits some dynamic and inherited objects; this is not a complete collision model.

The physical connection network is incomplete and comes from community walkthroughs. Exact entrance endpoints, traversal direction, and route polylines are not verified. It is deliberately shown as a schematic, not as paths through the mesh. Petrified Garden’s reported access is a drop during fast travel.

See `data/provenance.json` for geometry preparation, `data/connections.json` for relationship evidence, and the About dialog for credits. Queen’s Domain and its geometry belong to Freshly Baked Games LLC and Future Friends Games; extraction/partition data is credited to Queen’s Domain Atlas. Three.js is MIT licensed.

## Source layout

- `index.html`, `style.css`, `app.js`: original viewer and interface.
- `data`: compressed geometry, area metadata, connection evidence and provenance.
- `vendor`: bundled Three.js, OrbitControls and MIT license.
- `.nojekyll`: serves these static files directly through GitHub Pages.

No package installation or build step is required.
