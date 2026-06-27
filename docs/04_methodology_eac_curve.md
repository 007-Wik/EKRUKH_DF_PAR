# Methodology — Elevation-Area-Capacity (EAC) Curve

**Notebook:** [`notebooks/04_Elevation_Area_Capacity/Dam_EAC_curve_Ekrukh.ipynb`](../notebooks/04_Elevation_Area_Capacity/Dam_EAC_curve_Ekrukh.ipynb)

## Objective
Produce the dam's official Elevation–Area–Capacity (EAC) curve, used directly in spillway rating and dam-break breach calculations.

## Inputs
- `EKRUKH_Elev_Storage_1000m3_HECRAS.xlsx` — storage/elevation table derived from the HEC-RAS reservoir geometry, referenced against the CWC 2023 survey.

## Method
1. Read the elevation–storage table and (where required) interpolate to a consistent elevation interval.
2. Derive the corresponding surface-area curve from the storage curve's local gradient (dV/dh).
3. Plot elevation vs. area and elevation vs. capacity on a single figure, styled to match the historical engineering-drawing convention (gridlines, axis style, annotation format) used in the original project record.
4. Annotate the key reservoir levels:

| Level | Elevation (m) |
|---|---|
| FRL | 463.90 |
| MWL | 466.34 |
| Dam Top | 467.25 |

## Outputs
EAC curve figure and tabulated values — see [`outputs/05_Corrected_Reports_LatLon`](../outputs/05_Corrected_Reports_LatLon) / [`reports/`](../reports).

This curve is a direct input to the spillway and breach calculations in [`docs/02_methodology_dam_break.md`](02_methodology_dam_break.md).
