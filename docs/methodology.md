# Hull Flood Risk Exposure Map

**A GIS analysis of river/sea flood risk, surface water flood risk, and brownfield land allocation in Kingston upon Hull, England**

---

## 1. Project Overview

This project assesses flood risk exposure across Hull, one of the most flood-vulnerable cities in England, by combining Environment Agency hazard data with building footprints and the council's Brownfield Land Register. The aim is to answer three questions:

1. How many buildings in Hull sit within a mapped flood risk zone?
2. Does river/sea flood risk or surface water flood risk dominate, and how much do they overlap?
3. How much of Hull's planned future housing (via brownfield sites) sits within these flood risk zones?

The analysis follows a standard Hazard × Exposure framework: this project maps **hazard** (where flooding could occur) and **exposure** (what is physically located there), as a first-pass flood risk exposure assessment. It does not incorporate **vulnerability** (e.g. population demographics, building use, existing defence performance), which would be required for a full risk assessment.

---

## 2. Why Hull

Hull is one of the most flood-vulnerable cities in England, after London. Roughly 90% of the city sits below the high tide mark, relying on tidal defences and pumping stations rather than natural elevation to stay dry.

On 25 June 2007, Hull experienced its most damaging flood event in recent history: over 8,600 homes and 1,300 businesses were damaged after more than 100mm of rain fell in 24 hours, overwhelming the city's drainage system and pumping stations. Critically, this was a **pluvial (surface water) flood event**, not a river or tidal overtopping — the River Hull and Humber estuary did not breach their banks. This is the reason this project deliberately analyses surface water risk as a separate, equally important hazard alongside river/sea flood zones, rather than treating flood risk as a single category.

Since 2015, more than £260 million has been invested in flood infrastructure through the Living with Water partnership (Hull City Council, Yorkshire Water, East Riding of Yorkshire Council, the Environment Agency, and the University of Hull), including surface water storage schemes expected to benefit around 20,000 properties and the £42m Humber: Hull Frontages tidal defence scheme, completed in 2022.

---

## 3. Data Sources

| Dataset | Source | Format | Licence |
|---|---|---|---|
| Flood Zones 2 & 3 (river/sea, undefended) | Environment Agency (environment.data.gov.uk) | Shapefile | Open Government Licence v3.0 |
| Surface Water Risk (1 in 30, 1 in 100, 1 in 1000 AEP) | Environment Agency (environment.data.gov.uk) | Shapefile | OGL v3.0 |
| Administrative boundary | ONS Open Geography Portal (LAD, Dec 2025, BGC) | Shapefile | OGL v3.0 |
| Building footprints | OpenStreetMap, via Overpass Turbo (Overpass QL query) | GeoJSON | ODbL |
| Brownfield Land Register (87 sites) | planning.data.gov.uk API | JSON, converted to CSV | OGL v3.0 |

All spatial data was reprojected to **EPSG:27700 (British National Grid)** and clipped to Hull's administrative boundary before analysis.

---

## 4. Methodology

### 4.1 Data preparation
- Downloaded and clipped all datasets to Hull's boundary
- Reprojected all layers to British National Grid for consistency
- Converted the raw brownfield JSON (containing WKT point strings) into a clean CSV using a short Python script, extracting site address, hectares, maximum net dwellings, and coordinates
- Cleaned the building data from OpenStreetMap, which loaded as four separate layers (a duplicate set of building outlines plus two small, incomplete layers); kept only the correct 76,818-building layer and removed the rest

### 4.2 Exposure analysis (buildings)
Using QGIS's Select by Location tool, buildings were checked against each flood layer to see which ones overlap:
- Flood Zone 3 (high risk)
- Flood Zone 2 (medium risk)
- Combined river/sea risk (Zone 2 + Zone 3 together, checked as one query so buildings on the boundary between zones weren't counted twice)
- Combined surface water risk (all three risk bands merged into one layer, same reason)
- Buildings facing both types of flood risk at once, found by taking the river/sea list and checking which of those buildings also show up on the surface water list

### 4.3 Brownfield overlap analysis
The same Select by Location approach was applied to Hull's 87 registered brownfield sites, split into four mutually exclusive categories:
- No flood risk
- River/sea risk only
- Surface water risk only
- Both risks simultaneously

Land area (hectares) and housing capacity (maximum net dwellings) were summed per category using QGIS's Statistics Panel.

### 4.4 Note on the "intersects" predicate
A building was counted as "at risk" if any part of it touched a flood zone — even just a corner. This means the numbers show the widest possible picture of exposure, not how badly each building would actually be affected.

---

## 5. Findings

### 5.1 Building exposure

| Category | Buildings | % of total (76,818) |
|---|---|---|
| River/sea flood risk (Zone 2 + Zone 3 combined, each building counted once) | 67,474 | 87.8% |
| — of which, Zone 3 (high risk) alone | 66,918 | 87.1% |
| — of which, Zone 2 only (medium risk band) | 1,076 | 1.4% |
| Surface water flood risk (any risk band) | 17,257 | 22.5% |
| Both hazard types at once | 15,304 | 19.9% |

Interestingly, 88.7% of buildings facing surface water risk (15,304 of 17,257) also sit within the river/sea flood zone — so surface water risk in Hull mostly overlaps with areas that are already flood-prone, rather than affecting a separate part of the city. Only around 1,953 buildings face surface water risk on its own. Given that Flood Zone 3 covers 87.1% of all buildings, it's worth noting this is the *undefended* extent — without Hull's tidal barriers and pumping stations, this is roughly how much of the city would actually be at risk.

![Hull Flood Risk Exposure: River & Tidal Flood Zones](../outputs/maps/map1_river_sea_flood_risk.png)

![Hull Flood Risk Exposure: Surface Water Flood Risk](../outputs/maps/map2_surface_water_flood_risk.png)

### 5.2 Brownfield site exposure

Of Hull's 87 registered brownfield sites (identified for future housing):

| Category | Sites | Hectares | Potential dwellings |
|---|---|---|---|
| Both risks | 9 | 6.25 ha | 300 |
| River/sea risk only | 73 | 32.60 ha | 3,014 |
| Surface water risk only | 1 | 0.16 ha | 67 |
| No flood risk | 4 | 1.32 ha | 74 |
| **Total facing any river/sea risk** | **82 (94.3%)** | **38.85 ha** | **3,314** |
| **Total facing surface water risk** | **10 (11.5%)** | **6.41 ha** | **367** |
| **Total (all categories)** | **87 (100%)** | **40.33 ha** | **3,455** |

*Note: The hectares and dwelling figures for "Both risks" and "Surface water risk only" weren't measured directly — they were worked out by subtracting known totals (e.g. total river/sea hectares minus river/sea-only hectares gives the "both risks" hectares). Minor rounding may apply.*

**94% of Hull's registered brownfield housing sites — representing almost 39 hectares of land and up to 3,314 potential new homes — fall within the Environment Agency's undefended river and tidal flood risk zone.** This represents a genuine planning tension: brownfield land is prioritised nationally for new housing over greenfield sites, yet in Hull the overwhelming majority of this land also carries flood risk, which will need to be actively managed (through defences, raised floor levels, sustainable drainage, etc.) rather than avoided by site selection alone.

![Hull Flood Risk Exposure: Brownfield Sites & Flood Risk](../outputs/maps/map3_brownfield_flood_risk.png)

---

## 6. Limitations and Caveats

- **Flood zones don't account for defences.** Flood Zones 2 and 3 show risk as if Hull's tidal barriers and pumping stations didn't exist — this is the Environment Agency's own standard approach, not an assumption made for this project, since defences can fail and planning rules require considering that. So Hull's near-total Flood Zone 3 coverage doesn't mean the city floods constantly — it means the city's defences are actively holding back exactly this risk. Since this project doesn't include defence data, actual present-day risk in defended areas is likely lower than these figures suggest.
- **Surface water data is modelled, not historical.** It shows where rainfall modelling predicts flooding could happen, not a record of where the 2007 floods actually hit. The two are related but not the same thing.
- **Some newer flood defences may not be reflected.** Investments made since 2015 (like local drainage upgrades) might not show up in this national dataset, so some areas may be safer in reality than the map suggests.
- **A building only needs to touch a flood zone slightly to count as "at risk."** This means the numbers show the widest possible exposure, not severity.
- **One brownfield site is listed twice.** 135–141 George Street (former Valbon Nightclub) appears under two different reference codes, likely from two separate planning assessments. Both entries were kept as published, without removing either.
- **This only measures exposure, not real-world risk.** It doesn't account for who lives in these buildings, how vulnerable they are, or how the buildings are used — all of which matter for actual risk, not just location.

---

## 7. Suggested Further Work

A fuller risk assessment would add flood defence locations, population/deprivation data, and validate the surface water model against the real 2007 flood extent — this project focuses on hazard and exposure as a first, evidence-based step toward that.

---

*Data licensed under the Open Government Licence v3.0 (Environment Agency, Ordnance Survey, ONS, MHCLG) and the Open Database Licence (OpenStreetMap contributors). Contains public sector information licensed under the Open Government Licence v3.0.*
