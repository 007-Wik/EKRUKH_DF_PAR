# Methodology — Design Flood & PMF Study

**Notebook:** [`notebooks/02_Design_Flood_PMF/Ekrukh_Designflood_Final.ipynb`](../notebooks/02_Design_Flood_PMF/Ekrukh_Designflood_Final.ipynb)

## Objective
Estimate the design flood and Probable Maximum Flood (PMF) for the Ekrukh catchment, per CWC's Flood Estimation Report for Sub-zone 3(h) (Revised 2000), for use in spillway adequacy and dam-break analysis.

## Basin parameters used
- Catchment area: 410.68 km²
- Longest flow path (L): 37.73 km
- Length to centroid (Lc): 16.84 km
- Equivalent slope (S): 2.147 m/km

## Method

1. **Rainfall data acquisition** — Daily gridded rainfall for the catchment is pulled from IMD's gridded rainfall product via the `imdlib` Python package, for the full available period of record.

2. **Annual Maximum Series (AMS)** — 1-day, 2-day and 3-day maximum rainfall is extracted for each year to build three AMS datasets.

3. **Stationarity check** — A Mann-Kendall trend test is run on each AMS series to confirm there is no significant non-stationarity that would invalidate a standard frequency analysis.

4. **Frequency analysis** —
   - **Gumbel EV-I** distribution fitted by the method of moments (per IS 5542:1994), giving rainfall quantiles for return periods including 25, 50 and 100 years.
   - Cross-checked against **Log-Pearson Type III** and **2-parameter Log-Normal** fits for consistency.
   - Results plotted on Gumbel probability paper.

5. **Probable Maximum Precipitation (PMP)** — Estimated using the **Hershfield statistical method** (WMO Technical Note No. 332), using an enveloping frequency factor (Km) appropriate to peninsular India, then compared against regional PMP studies for validation.

6. **Synthetic Unit Hydrograph (SUH)** — Derived using the CWC FER 3(h) (Rev. 2000) Table 3.3 regional equations, which relate peak discharge (qp) and time-to-peak (tp) to basin geometry (L, Lc, S). The rising-limb interpolation uses PCHIP (monotonic cubic) interpolation.

7. **Areal Reduction Factor (ARF)** — Applied per CWC FER 3(h) Annexure 4.4 to convert point rainfall to areal rainfall over the catchment.

8. **Storm time distribution** — The design storm's temporal pattern follows CWC FER 3(h) Annexure 4.3.

9. **Loss model** — Initial loss plus a constant φ-index infiltration loss is subtracted from the storm hyetograph to derive effective rainfall.

10. **Convolution** — Effective rainfall is convolved with the SUH to produce the final design flood hydrographs for: T25, T50, T100 return periods, the Standard Project Flood (SPF), and the single-peak 1-day / 2-day / 3-day PMF hydrographs.

## Outputs
See [`outputs/01_Design_Flood_Outputs`](../outputs/01_Design_Flood_Outputs) — plots, frequency-analysis tables, and the consolidated `Ekrukh_Design_Flood_v7.xlsx` workbook.

## Standards referenced
- CWC Flood Estimation Report, Sub-zone 3(h), Revised 2000
- IS 5542:1994 — Design flood estimation, frequency methods
- IS 11223:1985 — Guidelines for fixing spillway capacity
- WMO Technical Note No. 332 — Hershfield statistical PMP method
