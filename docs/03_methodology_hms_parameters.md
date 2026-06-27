# Methodology — HMS Watershed Parameters

**Notebook:** [`notebooks/01_HMS_Parameters_CN_Hydraulics/Ekrukh_CN_Hydraulics.ipynb`](../notebooks/01_HMS_Parameters_CN_Hydraulics/Ekrukh_CN_Hydraulics.ipynb)

## Objective
Derive every sub-basin and reach parameter an HEC-HMS model needs, directly from open satellite/global datasets via Google Earth Engine (GEE) — removing the need for a field CN survey.

## Data sources
- **ESA WorldCover v200** (10 m resolution) — land cover classification
- **ISRIC SoilGrids** (via OpenLandMap on GEE) — clay % and sand % at relevant depths

## Method

1. **Hydrologic Soil Group (HSG) classification** — Clay percentage from SoilGrids is converted to USDA Hydrologic Soil Group (A/B/C/D) following Rawls et al. (1982) and NRCS NEH Part 630 Ch.7 Table 7-1 thresholds.

2. **Curve Number (CN) assignment** — Each WorldCover land-cover class is cross-tabulated against HSG using the standard USDA TR-55 Table 2-2 / NEH Part 630 Ch.9 lookup table, under Antecedent Moisture Condition II (AMC-II) as the baseline, with AMC-I and AMC-III also computed via the standard conversion formulae.

3. **Sub-basin aggregation** — Pixel-wise CN is averaged (area-weighted) within each sub-basin polygon to give a representative sub-basin CN for each AMC condition.

4. **% Imperviousness** — Computed from the built-up/impervious WorldCover classes within each sub-basin.

5. **Lag time & Time of Concentration** — Computed from sub-basin geometry (length, slope) and the assigned CN, using standard SCS lag-time relations.

6. **Initial Abstraction (Ia)** — Computed from CN via the standard SCS relation (Ia = 0.2 × S, where S = 1000/CN − 10, in inches, converted to mm).

7. **Reach routing parameters** — For each routing reach, Manning's n is assigned from land cover/channel characteristics, and **Muskingum K & X** are derived from reach length, slope and an estimated kinematic wave celerity (Cunge, 1969 relations).

8. **Diagnostic exports** — Pixel-wise CN, Manning's n, LULC and soil-class grids are exported both as quick-look PNGs and as GeoTIFFs (via `Export.image` to Drive) for QA and for use in GIS.

## Outputs
See [`outputs/04_GIS_Files`](../outputs/04_GIS_Files) — `Ekrukh_Subbasin_HMS_Parameters.csv`, `Ekrukh_Reaches_Muskingum_Parameters.csv`, and the diagnostic grids.

## Standards referenced
USDA TR-55 Table 2-2 · NRCS NEH Part 630 Ch.7 (Table 7-1) & Ch.9 · Rawls et al. (1982) · Cunge (1969)
