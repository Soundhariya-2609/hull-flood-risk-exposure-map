# Hull Flood Risk Exposure Map

A GIS analysis of river/sea and surface water flood risk exposure in Kingston upon Hull, England — built to explore how flood risk overlaps with the city's existing buildings and its planned future housing (brownfield land).

Built in QGIS and Python, using open data from the Environment Agency, Ordnance Survey, ONS, OpenStreetMap, and Hull's Brownfield Land Register.

---

## Why Hull

Hull is one of the most flood-vulnerable cities in England, sitting largely below the high tide mark and relying on tidal defences and pumping stations rather than natural elevation. Its most damaging recent flood event (2007) was caused by surface water overwhelming drainage, not a river or tidal breach — which is why this project treats river/sea flood risk and surface water flood risk as two separate, equally important hazards, rather than a single category.

## Key findings

- **87.8%** of Hull's 76,818 buildings sit within a mapped river/sea flood risk zone (Zone 2 or Zone 3 combined)
- **22.5%** face surface water flood risk
- **19.9%** face both hazard types at once — and of those facing surface water risk, 88.7% are also within the river/sea flood zone, meaning surface water risk mostly overlaps existing flood-prone areas rather than affecting new parts of the city
- **94%** of Hull's 87 registered brownfield housing sites (almost 39 hectares, up to 3,314 potential new homes) fall within the undefended river/sea flood risk zone — a real tension between national housing policy (prioritising brownfield land) and flood risk management

See [`docs/methodology.md`](docs/methodology.md) for full methodology, data sources, findings, and limitations.

## Maps

| River/Sea Flood Risk | Surface Water Flood Risk | Brownfield Sites vs Flood Risk |
|---|---|---|
| ![Map 1](outputs/maps/map1_river_sea_flood_risk.png) | ![Map 2](outputs/maps/map2_surface_water_flood_risk.png) | ![Map 3](outputs/maps/map3_brownfield_flood_risk.png) |

## Data sources

- Environment Agency — Flood Zones 2 & 3, Surface Water Risk (environment.data.gov.uk)
- ONS Open Geography Portal — Hull administrative boundary
- OpenStreetMap (via Overpass Turbo) — building footprints
- planning.data.gov.uk — Hull Brownfield Land Register

## Tools

QGIS · Python · British National Grid (EPSG:27700)

---

## A note on reuse

© 2026 Soundhariya Ganapathy Raja. This repository is shared publicly for portfolio and demonstration purposes. Please don't reproduce, redistribute, or reuse the analysis, write-up, or maps without permission — happy to discuss if you're interested in the methodology or data sources.
