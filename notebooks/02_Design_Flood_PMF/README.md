# 02 · Design Flood & PMF Study

**Notebook:** `Ekrukh_Designflood_Final.ipynb` (v7)
**Run in:** Google Colab

## What this does
A complete **CWC Flood Estimation Report — Sub-zone 3(h) (Revised 2000)** design flood pipeline, end to end:

1. Download IMD gridded daily rainfall via `imdlib` for the catchment
2. Build 1-day / 2-day / 3-day annual maximum series (AMS)
3. **Mann-Kendall** trend/stationarity test on the AMS
4. Frequency analysis — **Gumbel EV-I** (method of moments, IS 5542:1994), with Log-Pearson III / Log-Normal cross-checks
5. **Hershfield statistical PMP** (WMO No. 332), with the regional PMP comparison/validation
6. **Synthetic Unit Hydrograph** per CWC FER 3(h) Table 3.3 (Rev. 2000) from basin geometry (L, Lc, S)
7. **Areal Reduction Factor** (Annexure 4.4) and **storm time-distribution** (Annexure 4.3)
8. Loss model — Initial Loss + φ-index
9. Convolution into design hydrographs for **T25 / T50 / T100, SPF, and single-peak 1-day/2-day/3-day PMF**

## Inputs expected
- Basin geometry (catchment area, L, Lc, slope) — set as constants at the top of the notebook
- IMD rainfall access (handled by `imdlib` inside the notebook)

## Outputs → `outputs/01_Design_Flood_Outputs/`
- Plots: AMS series, Gumbel probability paper, PMP comparison, individual & combined PMF hydrographs, 3-day PMF detail, single-peak PMF overlay & hyetograph, HMS hyetograph plot
- CSVs: `AMS_Rainfall_Events`, `Gumbel_Quantiles_Statistics`, `PMP_Summary_Statistics`, `Mann_Kendall_Test_Results`, `Regional_Validation_Results`
- `Ekrukh_Design_Flood_v7.xlsx` — consolidated workbook

## Reference standards
CWC FER Sub-zone 3(h), Rev. 2000 · IS 5542:1994 · IS 11223:1985 · WMO Technical Note No. 332 (Hershfield)
