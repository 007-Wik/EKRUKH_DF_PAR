# 05 · PAR (Population at Risk) Analysis

**Notebook:** `EKRH-PAR.ipynb` (FINAL v5 — speed-optimised)
**Run in:** Google Colab (12 GB RAM recommended)

## What this does
Takes the OVTP/PIP inundation rasters from `03_Dam_Break_Analysis` and overlays them on settlements, river network, roads, bridges, railway and points of interest to produce a full Population-at-Risk and infrastructure-impact assessment:

1. Load & reproject breach rasters and settlement/river/catchment shapefiles to a detected local UTM zone
2. Smooth settlement polygons (Chaikin smoothing) for clean cartography
3. Locate dam point and river chainage
4. Build dissolved inundation polygons and hazard-class rasters (depth × velocity) from the raw OVTP/PIP rasters, for both scenarios
5. Zonal statistics (depth, velocity, inundated %, arrival time) per village and per infrastructure feature, scenario-by-scenario
6. Fetch roads (NH/SH/major), bridges, railway, temples, government buildings and schools from **OSM Overpass**, then point-sample flood status at each
7. Compute village-wise **flood status classification** (isolated / surrounded / % flooded), **hazard class**, and **Population at Risk (PAR)**
8. Build affected-only annexures (3A village & PAR, 3B PAR detail, 3C roads, 3D bridges/railway, 3E infrastructure) with corrected lat/lon
9. Comparative risk matrix (OVTP vs PIP) and an infrastructure criticality scoring matrix
10. Executive disaster-management summary (top high-risk villages, total PAR, infrastructure impact) for the Solapur District administration

## Inputs expected
- OVTP/PIP depth & velocity rasters (from `03_Dam_Break_Analysis`)
- Settlement, river and catchment shapefiles
- Internet access for OSM Overpass queries (roads/bridges/rail/POI)

## Outputs
- `outputs/05_Corrected_Reports_LatLon/` — `Annexure_3A/3B/3C/3D/3E_*.csv`, `EKRUKH_Comprehensive_PAR_Report.xlsx`
- `outputs/06_Evacuation_Shelters/` — shelter location dataset
- Risk-comparison scatter plot and criticality matrix (figures, for the final report)

## ⚠️ Sensitivity
This notebook's outputs contain real village names, coordinates and population figures. Treat exports from this notebook as restricted-distribution material — see the sensitivity note in the top-level [README](../../README.md#-regulatory-compliance).
