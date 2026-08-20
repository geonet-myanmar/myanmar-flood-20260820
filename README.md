# Myanmar flood inundation dashboard — 27 July → 20 August 2026

Sentinel-1 SAR flood mapping over a 39,541 km² corridor running from the Rakhine
coast at Gwa and Thandwe, across the Rakhine Yoma, over the whole Ayeyarwady
delta and the Bago (West) plain, to the Yangon River — summarised per MIMU
township and village point.

**Live dashboard → https://geonet-myanmar.github.io/myanmar-flood-20260820/**

## Headline figures

| | |
|---|---|
| New inundation | **4,018 km²** (10.2 % of the AOI) |
| Land assessed | **100.0 %** (422 km² of the AOI is sea) |
| Townships affected | **47 of 52** (MIMU adm3, clipped to the AOI) |
| Villages with water at the settlement | **4,526** of 13,214 MIMU village points |
| Villages with water within 500 m | **10,377** (includes the 4,526 above) |
| Resolution | **10 m native**, every layer and every statistic |

### By region

| Region | Flooded km² | % of its area in AOI | Villages hit / total | Townships |
|---|---:|---:|---:|---:|
| Ayeyarwady | 2,444 | 10.5 | 3,205 / 9,129 | 26 |
| Bago (West) | 1,302 | 17.8 | 1,104 / 2,731 | 13 |
| Yangon | 260 | 7.3 | 212 / 1,083 | 11 |
| Rakhine | 9 | 0.2 | 5 / 271 | 2 |

Worst affected townships by area: **Hinthada** 297 km² (29.4 % of its area in
the AOI), **Thayarwady** 220 km² (30.9 %), Yegyi 196 km² (15.1 %), Ingapu
191 km² (11.4 %), Kyonpyaw 190 km² (23.0 %), Zalun 173 km² (27.7 %).

Every figure is also in [flood_stats.json](flood_stats.json).

## Method

Change detection on VV backscatter. Flooded open water reflects radar away from
the sensor, so new water shows as a sharp drop in VV.

| | |
|---|---|
| Pre-flood | 2026-07-27 — 3 scenes, 100 % AOI coverage |
| Post-flood | 2026-08-20 — 3 scenes, 100 % AOI coverage |
| Orbit | ASCENDING, relative orbit 143 — **the same track on both dates**, 24 days = 2 repeat cycles |
| Overpass | 11:45 UTC = 18:15 local, an evening pass |
| Collection | COPERNICUS/S1_GRD (both composites from one collection, never split) |
| Date window | ± 0 days — the two dates requested are the two dates used |
| Threshold | VV drop < −3 dB |
| Speckle filter | focal mean, 30 m radius |
| Excluded | JRC permanent water (seasonality ≥ 4 months); slope ≥ 5° (HydroSHEDS) |
| Village impact | new water within 150 m (settlement) and 500 m (surroundings) of each MIMU point |

Change detection is only valid when both images share a viewing geometry, so the
pair is pinned to one orbit pass *and* one relative orbit. Mixing ascending and
descending scenes introduces a backscatter bias that destroys the flood signal.

## Read the numbers correctly

- **This is change, not total water.** 27 July is itself a monsoon image, so
  ground already flooded then is not counted. The figure is a *lower bound* on
  standing water on 20 August.
- **Blank is not dry** — but on this AOI nothing on land is blank. Coverage is
  judged against *land*: the terrain model carries no data over the sea, which
  is deliberate (it is what keeps open ocean out of the flood class) and
  accounts for the 422 km² of this AOI that sits offshore. 100.0 % of the land
  was assessed on both dates.
- **Radar sees water, not damage.** Smooth dry surfaces — fresh tarmac, sand, a
  dry riverbed — can mimic the specular drop, and vegetation or buildings
  standing in water can hide it. Ground-truth before operational use.
- **Village points are locations, not outlines.** MIMU publishes settlement
  points, so "water at the settlement" means new water covering at least 5 % of
  the 150 m around that point — not a count of flooded buildings.
- **Percentages are of the clipped area.** A township's "% flooded" is of the
  part of it inside the AOI, not of the whole township. District and region
  figures are sums of their townships' 10 m pixel areas, never re-measured and
  never averaged.

## Data sources

- **Imagery** — Copernicus Sentinel-1 GRD IW (ESA) via Google Earth Engine.
- **Permanent water** — JRC Global Surface Water v1.4.
- **Terrain** — WWF HydroSHEDS void-filled DEM.
- **Boundaries and village points** — [Myanmar Information Management Unit
  (MIMU)](https://geonode.themimu.info), GeoNode GeoServer WFS: township
  boundaries mmr_polbnda_adm3_250k_mimu_1 (adm3, 250k, v9.4) and village points
  mmr_ady / mmr_bgo / mmr_rke / mmr_ygn _pplp2_250k_mimu (PCode v9.7). Joins are
  by **P-code, never by name** — village and township names repeat across
  Myanmar.
- **Basemaps** — Esri World Imagery / World Terrain, OpenStreetMap.

## Repository layout

```
index.html                        the dashboard — GENERATED, never hand-edit
assets/                           132 palette PNGs, 636 MB, 10 m native
flood_stats.json                  every figure, machine-readable
flood_mapping.py                  the whole pipeline: GEE to rasters to dashboard
watch_and_run.py                  waits for a scene to land, then runs the above
aoi.geojson                       the area of interest
MyanmarTownshipBoundaries.geojson MIMU adm3, national
data/mimu/                        cached MIMU village-point layers
```

`assets/` **is committed on purpose.** The two 10 m SAR backdrops are ~328 MB
each — far past what can be base64-embedded in a page — so `index.html`
references them by relative path. Publishing the page without `assets/` gives a
dashboard with dead layers. They are hidden by default, so a visitor only
downloads them by switching them on.

Nothing on the page points at a Google Earth Engine tile server. GEE tile URLs
expire after about two days; every pixel here is served by the site itself, so
the map does not go blank.

## Rebuilding

```
pip install earthengine-api geemap rasterio numpy Pillow shapely
earthengine authenticate

python flood_mapping.py --check      # is the imagery in the GEE catalogue yet?
python flood_mapping.py              # full run, ~2 h at 10 m
python flood_mapping.py --page-only  # re-render index.html, same numbers
python watch_and_run.py              # poll until the scene lands, then run
```

Set the Earth Engine project in GEE_PROJECT at the top of `flood_mapping.py`.

### Two traps this AOI surfaced

**Ingestion of a Sentinel-1 pass is not atomic.** This pass was watched landing
live: 12 % of the AOI at 14:41 UTC, 75 % at 15:01, 100 % at 15:22. A collection
holding part of a pass looks perfectly healthy and will produce a finished map
with most of the AOI silently unassessed. Availability is therefore judged on
**coverage, not scene presence**, and thin coverage on a pass younger than
FRESH_PASS_HOURS stops the run rather than mapping a fraction of the area.

**Coverage QA has to be judged against land, and every band clipped to the AOI.**
On a coastal AOI the absence of DEM over sea reads as "unassessed" unless land
is measured separately. And township polygons, simplified after clipping,
overhang the AOI by ~55 m — where a global DEM says land but the AOI-clipped
flood mask says nothing. That rind invented a 28 km² data gap and put false
warning icons on three coastal townships; clipping every statistics band to the
AOI cut it to 0.54 km².

## Verification

The published rasters were cross-checked against the reported statistic:
42,378,255 flood pixels in `assets/flood_*.png` sum to 4,040 km² against Earth
Engine's 4,018 km² — a 0.56 % difference, which is the geodesic-versus-planar
gap over 2.6° of latitude. The map draws what the number says.

## Licence and attribution

Analysis and code: © 2026 GeoNet Myanmar. Contains modified Copernicus
Sentinel data (2026). Administrative boundaries and village points © MIMU,
used under MIMU terms. Basemap tiles © Esri and © OpenStreetMap contributors.
