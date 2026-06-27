# 04 · Elevation–Area–Capacity (EAC) Curve

**Notebook:** `Dam_EAC_curve_Ekrukh.ipynb`
**Run in:** Google Colab

## What this does
Converts the HEC-RAS-derived storage–elevation table for the Ekrukh reservoir into the dam's official **Elevation-Area-Capacity curve**, plotted in the historical engineering-drawing style used in the original project record, with key reservoir levels annotated:

| Level | Elevation |
|---|---|
| FRL | 463.90 m |
| MWL | 466.34 m |
| Dam Top | 467.25 m |

## Inputs expected
- `EKRUKH_Elev_Storage_1000m3_HECRAS.xlsx` — HEC-RAS storage/elevation export

## Outputs → `outputs/05_Corrected_Reports_LatLon/` (curve plot) / `reports/` (final figure)
- EAC curve plot (PNG), styled to match the historic drawing format
- Tabulated elevation–area–capacity values

This curve feeds directly into the spillway and breach calculations used in `03_Dam_Break_Analysis`.
