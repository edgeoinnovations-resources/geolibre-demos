# GeoLibre Demo Maps

Five classroom-ready web maps built with [GeoLibre](https://geolibre.app), the free, open-source browser GIS.

**Live site:** https://maps.edgeoinnovations.com/ (Cloudflare Pages, auto-deployed from `main`)
Mirror: https://edgeoinnovations-resources.github.io/geolibre-demos/ (GitHub Pages)

| Map | URL |
|---|---|
| Globe | https://maps.edgeoinnovations.com/demo-1-global-perspective |
| Dubai in 3D | https://maps.edgeoinnovations.com/demo-2-3d-dubai |
| Silk Roads story | https://maps.edgeoinnovations.com/demo-3-silk-roads-story |
| Natural History of the Emirates (sidebar map story) | https://maps.edgeoinnovations.com/natural-history-emirates |
| Natural History of the Emirates, Ch. 1 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch1 |
| Natural History of the Emirates, Ch. 2 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch2 |
| Natural History of the Emirates, Ch. 3 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch3 |
| Natural History of the Emirates, Ch. 4 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch4 |
| Natural History of the Emirates, Ch. 5 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch5 |
| Natural History of the Emirates, Ch. 6 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch6 |
| Natural History of the Emirates, Ch. 7 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch7 |
| Natural History of the Emirates, Ch. 8 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch8 |
| Natural History of the Emirates, Ch. 9 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch9 |
| Natural History of the Emirates, Ch. 10 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch10 |
| Natural History of the Emirates, Ch. 11 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch11 |
| Natural History of the Emirates, Ch. 12 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch12 |
| Natural History of the Emirates, Ch. 13 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch13 |
| Natural History of the Emirates, Ch. 14 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch14 |
| Natural History of the Emirates, Ch. 15 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch15 |
| Natural History of the Emirates, Ch. 16 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch16 |
| Natural History of the Emirates, Ch. 17 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch17 |
| Natural History of the Emirates, Ch. 18 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch18 |
| Natural History of the Emirates, Ch. 19 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch19 |
| Natural History of the Emirates, Ch. 20 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch20 |
| Natural History of the Emirates, Ch. 21 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch21 |
| Natural History of the Emirates, Ch. 22 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch22 |
| Natural History of the Emirates, Ch. 23 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch23 |
| Natural History of the Emirates, Ch. 24 (GeoLibre player) | https://maps.edgeoinnovations.com/natural-history-emirates-ch24 |
| Sunset Cliffs erosion, 1934 → 1998 → 2100 | https://maps.edgeoinnovations.com/sunset-cliffs-erosion |

(Cloudflare serves clean URLs, so the `.html` suffix is optional there.)

| Demo | What it shows | Page | Project file |
|---|---|---|---|
| 1 · Globe | World population choropleth on a 3D globe (Natural Earth 110m, 6 quantile classes) | `demo-1-global-perspective.html` | `projects/demo-1-global-perspective.geolibre.json` |
| 2 · 3D City | Dubai's OSM buildings in 3D with ten labelled landmarks and a five-stop fly-through | `demo-2-3d-dubai.html` | `projects/demo-2-3d-dubai.geolibre.json` |
| 3 · Story map | *Roads Across Afro-Eurasia* — nine-chapter Silk Roads scroll story for AP World History Unit 2 | `demo-3-silk-roads-story.html` | `projects/demo-3-silk-roads-story.geolibre.json` |
| 4 · Story map | *A Natural History of the Emirates* — sidebar map story, one GeoLibre project per book chapter (Ch. 1 Burt, Ch. 2 Feulner, Ch. 3 Paparella & Burt, Ch. 4 Burt & Paparella, Ch. 5 Brown & Feulner, Ch. 6 Feulner, Ch. 7 Friis & Killilea, Ch. 8 Mateos-Molina et al., Ch. 9 Al-Mansoori & Das, Ch. 10 John, Ch. 11 Burt, Ch. 12 Bejarano et al., Ch. 13 Brown & Feulner, Ch. 14 Judas, Ch. 15 Campbell, Ch. 16 Els, Carranza & Gardner, Ch. 17 Howarth, Ch. 18 Natoli & Al Hameli, Ch. 19 Yaghmour et al., Ch. 20 Henderson & Al Hameli, Ch. 21 Mitchell, Els & Seraphim, Ch. 22 Power, Ch. 23 Burt, Campbell & Judas, Ch. 24 Burt et al.; complete) | `natural-history-emirates.html`, `natural-history-emirates-ch*.html` | `projects/natural-history-emirates-ch*.geolibre.json` |

| 5 · Change over time | Sunset Cliffs, San Diego: cliff-edge retreat 1934–1998 (land lost in red) and projections to 2050/2100 from the historical rate and the USGS CoSMoS sea-level-rise model | `sunset-cliffs-erosion.html` | `projects/sunset-cliffs-erosion.geolibre.json` |

`index.html` is a launcher that links all five.

## How the files work

- **`natural-history-emirates.html`** — a MapLibre page with a chapter sidebar. It loads the `projects/natural-history-emirates-ch*.geolibre.json` files at run time and replays their GeoLibre story chapters (cameras, layer fades, text and images), so editing a project in GeoLibre and pushing it updates the page too. The chapter list comes from `assets/nhe/book.json`: to add a chapter, add its project to `projects/`, its images and tiles to `assets/nhe/chN/`, and one entry to `book.json`. Ch. 3's climate maps are the chapter's ERA5 figures fitted to the map and cut into XYZ tiles (`assets/nhe/ch3/tiles/`). Ch. 4's depth, flooding, sea-temperature, salinity and tide maps are made the same way (`assets/nhe/ch4/tiles/`, z4–8).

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
- Natural History of the Emirates, Ch. 3: text adapted from Paparella, F. & Burt, J.A. (2024), [doi:10.1007/978-3-031-37397-8_3](https://doi.org/10.1007/978-3-031-37397-8_3), CC BY 4.0; climate maps are the chapter's figures from ERA5 (© ECMWF, CC BY 4.0), georeferenced by coastline matching (approximate); Fig. 3.1 NOAA (Public Domain); winds and storm paths schematic.
- Natural History of the Emirates, Ch. 4: text adapted from Burt, J.A. & Paparella, F. (2024), [doi:10.1007/978-3-031-37397-8_4](https://doi.org/10.1007/978-3-031-37397-8_4), CC BY 4.0; map overlays are the chapter's figures, georeferenced by coastline matching (approximate): Fig. 4.1 GEBCO 2022 (public domain), Fig. 4.2 modified from Smith et al. (2022) CC BY 4.0, Figs. 4.7/4.10 GHRSST MUR and SMAP (NASA PO.DAAC), Figs. 4.14–4.15 TPXO (Egbert & Erofeeva 2002); photos John Burt; graphs de Verneil et al. (2021) and Paparella et al. (2019), CC BY 4.0; currents, eddies and winds schematic.
- Natural History of the Emirates, Ch. 5: text adapted from Brown, G. & Feulner, G.R. (2024), [doi:10.1007/978-3-031-37397-8_5](https://doi.org/10.1007/978-3-031-37397-8_5), CC BY 4.0; photos Gary Brown (CC BY 4.0); places approximate and plant-community belts schematic.
- Natural History of the Emirates, Ch. 6: text adapted from Feulner, G.R. (2024), [doi:10.1007/978-3-031-37397-8_6](https://doi.org/10.1007/978-3-031-37397-8_6), CC BY 4.0; photos as credited in the chapter (mainly Gary Feulner), CC BY 4.0; places approximate, region labels and wadi lines schematic.
- Natural History of the Emirates, Ch. 7: text adapted from Friis, G. & Killilea, M.E. (2024), [doi:10.1007/978-3-031-37397-8_7](https://doi.org/10.1007/978-3-031-37397-8_7), CC BY 4.0; photos Vidhyaa Chandramohan and Oscar Campbell as credited in the chapter (CC BY 4.0), giant mudcreeper from Lieb et al. (2010), CC BY 2.0; mangrove layer traced from Fig. 7.1 and fitted to the map (approximate); places approximate.
- Natural History of the Emirates, Ch. 8: text adapted from Mateos-Molina, D. et al. (2024), [doi:10.1007/978-3-031-37397-8_8](https://doi.org/10.1007/978-3-031-37397-8_8), CC BY 4.0; photos Daniel Mateos-Molina and Sabir Muzaffar as credited in the chapter (CC BY 4.0); ecosystem services diagram after Pittman et al. (2022), CC BY 4.0; vessel map Global Fishing Watch, CC BY 4.0; lagoon circles from the chapter's maps (Figs. 8.2–8.3), fitted to the coastline; places approximate.
- Natural History of the Emirates, Ch. 9: text adapted from Al-Mansoori, N. & Das, H.S. (2024), [doi:10.1007/978-3-031-37397-8_9](https://doi.org/10.1007/978-3-031-37397-8_9), CC BY 4.0; photos Noura Al-Mansoori, Himansu Das and Shamsa Al-Hameli as credited in the chapter (CC BY 4.0); seagrass areas shown as equal-area circles from Table 9.1 (the chapter's maps are not reused); places approximate.
- Natural History of the Emirates, Ch. 10: text adapted from John, D.M. (2024), [doi:10.1007/978-3-031-37397-8_10](https://doi.org/10.1007/978-3-031-37397-8_10), CC BY 4.0; photos David George, David John, Chris Teasdale and Laurence Vanneyre, diagram Oliver Farrell, as credited in the chapter (CC BY 4.0), panels cropped; places approximate.
- Natural History of the Emirates, Ch. 11: text adapted from Burt, J.A. (2024), [doi:10.1007/978-3-031-37397-8_11](https://doi.org/10.1007/978-3-031-37397-8_11), CC BY 4.0; photos John Burt, Maral Chreiki, Rita Bento, Samantha Allyson and John Murray, as credited in the chapter (CC BY 4.0), panels cropped; reef tiles traced from Fig. 11.1 (modified from the Allen Coral Atlas, CC BY 4.0), enlarged, not to scale; 2019 coral cover read from Fig. 11.8, approximate; Fig. 11.5 (Elsevier) left out; places approximate.
- Natural History of the Emirates, Ch. 12: text adapted from Bejarano, I. et al. (2024), [doi:10.1007/978-3-031-37397-8_12](https://doi.org/10.1007/978-3-031-37397-8_12), CC BY 4.0; photos Denise Krebs (CC BY 2.0), Adelina Kutterer, Mark Beech, Fadi Yaghmour, Daniel Mateos-Molina, Ivonne Bejarano and Nadia Solovieva, as credited in the chapter (CC BY 4.0), some cropped; Figs. 12.2 (CC BY-SA), 12.6 (Open Government Licence), 12.7 (Elsevier) and 12.10 (CC BY-NC-SA) left out; circles of equal area, not real outlines; places approximate.
- Natural History of the Emirates, Ch. 13: text adapted from Brown, G. & Feulner, G.R. (2024), [doi:10.1007/978-3-031-37397-8_13](https://doi.org/10.1007/978-3-031-37397-8_13), CC BY 4.0; photos Gary Brown, as credited in the chapter (CC BY 4.0), two cropped; sand deserts, mountain regions and ophiolite rocks reused from Chapter 2's traced maps; places approximate.
- Natural History of the Emirates, Ch. 14: text adapted from Judas, J. (2024), [doi:10.1007/978-3-031-37397-8_14](https://doi.org/10.1007/978-3-031-37397-8_14), CC BY 4.0; photos Jacky Judas (some with ENWWF), Gabor Csorba, Jeremy Dechartre and Eric Sansault, as credited in the chapter (CC BY 4.0), some cropped; Fig. 14.1 (reused with permission) left out; sand deserts and mountain regions reused from Chapter 2's traced maps; places approximate.
- Natural History of the Emirates, Ch. 15: text adapted from Campbell, O. (2024), [doi:10.1007/978-3-031-37397-8_15](https://doi.org/10.1007/978-3-031-37397-8_15), CC BY 4.0; photos Oscar Campbell and charts from the chapter (CC BY 4.0); sand deserts and mountain regions from Chapter 2, mangroves from Chapter 7; flyway arrows schematic; places approximate.
- Natural History of the Emirates, Ch. 16: text adapted from Els, J., Carranza, S. & Gardner, A. (2024), [doi:10.1007/978-3-031-37397-8_16](https://doi.org/10.1007/978-3-031-37397-8_16), CC BY 4.0; photos Johannes Els (CC BY 4.0); Fig. 16.1 (CC BY-SA) not reproduced; sand deserts and mountain regions from Chapter 2, mangroves from Chapter 7; range lines schematic; places approximate, threatened species' sites kept general.
- Natural History of the Emirates, Ch. 17: text adapted from Howarth, B. (2024), [doi:10.1007/978-3-031-37397-8_17](https://doi.org/10.1007/978-3-031-37397-8_17), CC BY 4.0; photos Brigitte Howarth and Gary Brown, charts from the chapter (CC BY 4.0); sand deserts and mountain regions from Chapter 2; places approximate, general-area labels mark habitats.
- Natural History of the Emirates, Ch. 18: text adapted from Natoli, A. & Al Hameli, S. (2024), [doi:10.1007/978-3-031-37397-8_18](https://doi.org/10.1007/978-3-031-37397-8_18), CC BY 4.0; photos Ada Natoli, Maitha Al Hameli, Chammika Kumara/NIOKWA and Jasmin Alice, Fig. 18.1 modified from Pixelsquid (CC BY 2.0); Figs. 18.2, 18.5, 18.9 and 18.11 not reproduced (other licences); depth, temperature and flooding maps from Chapter 4, seagrass from Chapter 9; lines schematic; places approximate.
- Natural History of the Emirates, Ch. 19: text adapted from Yaghmour, F., Els, J., Rodríguez-Zarate, C.J. & Whittington-Jones, B. (2024), [doi:10.1007/978-3-031-37397-8_19](https://doi.org/10.1007/978-3-031-37397-8_19), CC BY 4.0; photos Fadi Yaghmour, Johannes Els, Clara Jimena Rodriguez-Zarate, Nick Cochrane-Dyet, John Periera, Paul Rivers and Michael Rall (CC BY 4.0); depth and temperature maps from Chapter 4, mangroves from Chapter 7, seagrass from Chapter 9; migration lines schematic; places approximate.
- Natural History of the Emirates, Ch. 20: text adapted from Henderson, A.C. & Al Hameli, S. (2024), [doi:10.1007/978-3-031-37397-8_20](https://doi.org/10.1007/978-3-031-37397-8_20), CC BY 4.0; photos Shamsa Al Hameli, Aaron Henderson and Maitha Al Hameli, Fig. 20.7 map (CC BY 4.0); Figs. 20.1 and 20.9 (licensed stock images) not reproduced; depth and temperature maps from Chapter 4, mangroves from Chapter 7, reefs from Chapter 11; lines schematic; places approximate.
- Natural History of the Emirates, Ch. 21: text adapted from Mitchell, M.D., Els, J. & Seraphim, M. (2024), [doi:10.1007/978-3-031-37397-8_21](https://doi.org/10.1007/978-3-031-37397-8_21), CC BY 4.0; photos Johannes Els, Barbara Nicca, Matthew Mitchell, Noura Al-Mansoori and Shamsa Al-Hameli, plus Parviz Tavakoli Kolour (CC BY 3.0), Bernd, Leonard Low, Derek Keats, Rob and Rickard Zerpe (CC BY 2.0); survey chart (Fig. 21.2) and growth curves (Fig. 21.6), CC BY 4.0; share-alike/no-derivatives panels of Figs. 21.1, 21.5 and 21.7 and the Google imagery in Figs. 21.2 and 21.9 not reproduced; depth, temperature and flooding maps from Chapter 4, mangroves Chapter 7, seagrass Chapter 9, reefs Chapter 11, mountains Chapter 2; places approximate.
- Natural History of the Emirates, Ch. 22: text adapted from Power, T. (2024), [doi:10.1007/978-3-031-37397-8_22](https://doi.org/10.1007/978-3-031-37397-8_22), CC BY 4.0; photos Timothy Power and Derek Kennet, falaj drawing Julien Charbonnier; camel figurine photo (Fig. 22.9, CC BY-SA 4.0) not reproduced; landscape zones from Chapter 2, flooding map Chapter 4, mangroves Chapter 7, oyster grounds Chapter 12; routes and shorelines sketched; places approximate (Ghagha, Marawah, Tell Abraq from Wikipedia).
- Natural History of the Emirates, Ch. 23: text adapted from Burt, J.A., Campbell, O. & Judas, J. (2024), [doi:10.1007/978-3-031-37397-8_23](https://doi.org/10.1007/978-3-031-37397-8_23), CC BY 4.0; photos Oscar Campbell, Andrew Gardner, Gary Brown, Sabir Muzaffar, John Burt, Fouad Itani and Jay Alonzo; ISS photo courtesy of NASA JSC; population chart from World Bank data (CC BY 4.0); Figs. 23.3, 23.18, 23.19 (reused with permission) and 23.12 (CC BY-NC) not reproduced; night lights NASA Black Marble 2016 via GIBS; mangroves Chapter 7, reefs Chapter 11; places approximate.
- Natural History of the Emirates, Ch. 24: text adapted from Burt, J.A. et al. (2024), The Emirates at 2050, [doi:10.1007/978-3-031-37397-8_24](https://doi.org/10.1007/978-3-031-37397-8_24), CC BY 4.0; poster Oliver Farrel (Fig. 24.1); layers from Chapters 2, 4, 7, 9 and 11; night lights NASA Black Marble 2016 via GIBS; solar park and Barakah positions from Wikipedia; other labels general.
- Natural History of the Emirates, Ch. 2: text adapted from Feulner, G.R. (2024), [doi:10.1007/978-3-031-37397-8_2](https://doi.org/10.1007/978-3-031-37397-8_2), CC BY 4.0; photos by Gary Feulner and Binish Roobas, Fig. 2.3 by Gary Brown, Fig. 2.1 from The Met (Open Access); landscape and rock areas traced from Figs. 2.3 and 2.30 (approximate); plate boundaries from Bird (2003) PB2002; terrain from AWS Terrain Tiles.
- Natural History of the Emirates, Ch. 1: text adapted from Burt, J.A. (2024), [doi:10.1007/978-3-031-37397-8_1](https://doi.org/10.1007/978-3-031-37397-8_1), CC BY 4.0; chapter figures by Falvialoner (CC BY-SA 4.0, cropped), Gary Brown and Simon Nadim; satellite imagery and ocean basemap © Esri and partners; Natural Earth 1:10m regions and marine areas. Places marked approximate are not exact.

- Sunset Cliffs: historical (1934) and 1998 lidar cliff edges and end-point retreat rates from Hapke, C.J. & Reid, D. (2007), USGS Open-File Reports 2007-1112 and 2007-1133 (public domain); projected cliff positions from USGS CoSMoS Southern California v3.0 Phase 2 (Barnard et al. 2018, [doi:10.5066/F7T151Q4](https://doi.org/10.5066/F7T151Q4), public domain); sea-level amounts matched to years with the California 2024 Sea Level Rise Guidance scenarios for La Jolla (approximate); cliff-top retreat rates 1998–2023 from the Scripps Institution of Oceanography Coastal Processes Group's California Coastal Cliff Erosion viewer (1 km segment means from airborne lidar); "past rate continues" lines are a linear extension of the 1934–1998 rates, not a forecast; imagery © Esri and partners.

Made by [EdGeoInnovations](https://edgeoinnovations.com) · American School of Dubai, Social Sciences.
