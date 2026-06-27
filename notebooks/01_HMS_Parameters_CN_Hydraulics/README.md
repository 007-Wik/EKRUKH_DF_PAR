# 01 · HMS Watershed Parameters — CN & Hydraulics

**Notebook:** `Ekrukh_CN_Hydraulics.ipynb`
**Run in:** Google Colab (first cell installs all dependencies)

## What this does
Extracts every sub-basin and reach parameter needed to build an HEC-HMS model of the Ekrukh catchment, entirely from satellite/global data — no field CN survey required:

- **Curve Number** (AMC I / II / III) per sub-basin, from ESA WorldCover (10 m) land cover × Hydrologic Soil Group
- **Hydrologic Soil Group (HSG)** from ISRIC SoilGrids clay/sand fraction (Rawls et al. 1982 method)
- **Lag time, Time of Concentration, Initial Abstraction (Ia)**
- **% Imperviousness** per sub-basin
- **Muskingum K & X** and Manning's n per routing reach (Cunge 1969 relations)
- Pixel-wise diagnostic grids (CN, Manning's n, LULC, soil class) as both PNG previews and exportable GeoTIFFs

## Inputs expected
- Sub-basin and reach delineation shapefiles (uploaded at the top of the notebook)
- Google Earth Engine authentication (interactive, first run only)

## Outputs → `outputs/04_GIS_Files/`
- `Ekrukh_Subbasin_HMS_Parameters.csv`
- `Ekrukh_Reaches_Muskingum_Parameters.csv`
- Pixel-wise CN / Manning's-n / LULC / soil PNGs
- GeoTIFF exports (via Earth Engine `Export.image` → Drive)

## Reference standards
USDA TR-55 Table 2-2 · NRCS NEH Part 630 Ch.7 (Table 7-1) & Ch.9 · Rawls et al. (1982)
