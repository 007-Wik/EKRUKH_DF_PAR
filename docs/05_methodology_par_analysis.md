# Methodology — PAR (Population at Risk) Analysis

**Notebook:** [`notebooks/05_PAR_Population_At_Risk/EKRH-PAR.ipynb`](../notebooks/05_PAR_Population_At_Risk/EKRH-PAR.ipynb) (FINAL v5)

## Objective
Translate the OVTP/PIP dam-break inundation results into a concrete, village-by-village and infrastructure-by-infrastructure Population-at-Risk and impact assessment, suitable for the Emergency Action Plan submission.

## Inputs
- OVTP and PIP depth/velocity rasters (from `03_Dam_Break_Analysis`)
- Settlement, river-centreline and catchment boundary shapefiles
- Live OSM Overpass queries for roads (NH/SH/major), bridges, railway, temples, government buildings and schools

## Method

1. **Geometry setup** — Shapefiles are loaded and reprojected to an automatically detected local UTM zone (so all area/distance calculations are metric and accurate); the dam point and river chainage are located from the river/catchment geometry.

2. **Settlement smoothing** — Settlement polygons are smoothed with Chaikin's corner-cutting algorithm for cleaner cartographic output, with results cached to disk to avoid recomputation.

3. **Inundation polygons** — For each scenario, the raw depth raster is vectorised block-by-block (to control memory use on large rasters) and dissolved into a single inundation polygon via `unary_union`, with pre-simplification applied per block before the union.

4. **Hazard rasters** — Depth and velocity rasters are combined block-by-block into a hazard classification raster for each scenario (streaming reproject, not a full in-memory read, to stay within Colab's RAM limits).

5. **Zonal statistics** — For every settlement and infrastructure feature, depth, velocity, inundated %, and arrival time are computed against both scenario rasters using `rasterstats`/custom raster sampling.

6. **OSM infrastructure** — Roads, bridges, railway and points-of-interest are fetched live from the Overpass API (with retry/backoff), then each is point-sampled against the flood rasters to determine inundation status and lat/lon.

7. **Flood status classification** — Each settlement is classified (e.g. *village completely flooded*, *heavily flooded*, *moderately flooded*, *partially flooded*, *isolated — road access cut*, *surrounded by flood*) from its inundated percentage and isolation/surround tests.

8. **Population at Risk (PAR)** — Computed per village per scenario from population figures combined with flood-status/hazard classification.

9. **Annexure tables** — Filtered, "affected-only" tables are built for OSM infrastructure (so the report only lists what's actually impacted) and combined with the full village/PAR tables into Annexures 3A–3E, each with corrected lat/lon.

10. **Risk comparison & criticality scoring** — A scenario-comparison scatter plot (PIP PAR vs OVTP PAR, sized by average PAR) identifies high-priority settlements; infrastructure features are scored 0–10 on a criticality index combining flood depth and flood-arrival time.

11. **Executive summary** — Total population, total PAR (both scenarios), top-3 highest-risk villages, and infrastructure impact totals are compiled into a narrative summary for district administration use.

## Outputs
- [`outputs/05_Corrected_Reports_LatLon`](../outputs/05_Corrected_Reports_LatLon) — `Annexure_3A`–`3E` CSVs, `EKRUKH_Comprehensive_PAR_Report.xlsx`
- [`outputs/06_Evacuation_Shelters`](../outputs/06_Evacuation_Shelters) — shelter locations
- Risk-comparison and criticality-matrix figures, for inclusion in the final report

## ⚠️ Sensitivity
Outputs from this notebook contain real village names, coordinates and population figures. See the data-sensitivity note in the top-level [README](../README.md#-regulatory-compliance) before sharing or publishing.
