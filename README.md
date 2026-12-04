# GeoLibre Demo Maps

Three classroom-ready web maps built with [GeoLibre](https://geolibre.app), the free, open-source browser GIS.

**Live site:** https://maps.edgeoinnovations.com/ (Cloudflare Pages, auto-deployed from `main`)
Mirror: https://edgeoinnovations-resources.github.io/geolibre-demos/ (GitHub Pages)

| Map | URL |
|---|---|
| Globe | https://maps.edgeoinnovations.com/demo-1-global-perspective |
| Dubai in 3D | https://maps.edgeoinnovations.com/demo-2-3d-dubai |
| Silk Roads story | https://maps.edgeoinnovations.com/demo-3-silk-roads-story |

(Cloudflare serves clean URLs, so the `.html` suffix is optional there.)

| Demo | What it shows | Page | Project file |
|---|---|---|---|
| 1 · Globe | World population choropleth on a 3D globe (Natural Earth 110m, 6 quantile classes) | `demo-1-global-perspective.html` | `projects/demo-1-global-perspective.geolibre.json` |
| 2 · 3D City | Dubai's OSM buildings in 3D with ten labelled landmarks and a five-stop fly-through | `demo-2-3d-dubai.html` | `projects/demo-2-3d-dubai.geolibre.json` |
| 3 · Story map | *Roads Across Afro-Eurasia* — nine-chapter Silk Roads scroll story for AP World History Unit 2 | `demo-3-silk-roads-story.html` | `projects/demo-3-silk-roads-story.geolibre.json` |

`index.html` is a launcher that links all three.

## How the files work

- **`*.html`** — standalone exports. Each page embeds the hosted GeoLibre viewer and carries the whole project inside it, so it opens in any browser with no install and no login.
- **`projects/*.geolibre.json`** — the editable GeoLibre projects. Open one in GeoLibre Desktop, or deep-link it into the web app:
  `https://web.geolibre.app/?url=<raw URL of the project file>`
  (the launcher page builds these links for you).

## Updating

The projects are authored on a local machine with the [geolibre-mcp](https://github.com/opengeos/geolibre-mcp) server and re-exported with `export_html`. To publish a change, replace the `.html` and `.geolibre.json` files and push to `main`; both Cloudflare Pages and GitHub Pages redeploy automatically.

## Data and credits

- Countries: [Natural Earth](https://www.naturalearthdata.com/) 1:110m Admin 0 (public domain)
- 3D buildings: OpenStreetMap contributors, via Cesium OSM Buildings (Cesium Ion asset 96188)
- Basemaps: [OpenFreeMap](https://openfreemap.org/) (Liberty, Dark, Fiord styles)
- Silk Roads routes are schematic teaching geometry, not historical GPS tracks.

Made by [EdGeoInnovations](https://edgeoinnovations.com) · American School of Dubai, Social Sciences.
