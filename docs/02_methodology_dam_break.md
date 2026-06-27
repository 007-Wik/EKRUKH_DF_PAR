# Methodology — Dam Break Analysis

**Notebook:** [`notebooks/03_Dam_Break_Analysis/EKRUKH_DAM_Break_Hydrograph.ipynb`](../notebooks/03_Dam_Break_Analysis/EKRUKH_DAM_Break_Hydrograph.ipynb)

## Objective
Characterise the downstream consequences of a hypothetical Ekrukh Dam failure under two failure modes, to support the Population-at-Risk (PAR) study and the Emergency Action Plan, per Dam Safety Act 2021 / CDSO requirements.

## Failure scenarios modelled
| Scenario | Mechanism | Simulation window |
|---|---|---|
| **OVTP** | Overtopping failure | 78 hours |
| **PIP** | Piping (internal erosion) failure | 48 hours |

Breach geometry and timing for both scenarios are derived upstream in HEC-RAS using empirical breach-parameter relations (e.g. Froehlich 2008), then simulated through the reservoir and downstream reach in HEC-RAS to produce the raw time-series this notebook visualises.

## Method
1. **Load HEC-RAS breach simulation exports** for both scenarios (headwater/tailwater elevation & flow, breach width, breach velocity, downstream hydrograph at multiple cross-sections).
2. **Build interactive (Plotly) time-series charts** for each variable, scenario by scenario:
   - Headwater/Tailwater elevation & flow vs. time
   - Breach width growth vs. time
   - Breach velocity vs. time
   - Downstream flood hydrograph
3. **Overlay comparison** of OVTP vs PIP on shared axes to highlight which scenario is governing.
4. **Flood arrival time summary** — tabulates the time for the flood wave to reach each downstream cross-section/location of interest, for both scenarios.
5. **Export** — each chart is saved as a standalone interactive HTML file, then rendered to static PNG (headless browser export) for direct embedding in the Word/PDF report.

## Outputs
- [`outputs/02_Dam_Break_Graphs_HTML`](../outputs/02_Dam_Break_Graphs_HTML) — interactive versions
- [`outputs/03_Dam_Break_Graphs_PNG`](../outputs/03_Dam_Break_Graphs_PNG) — static, report-ready versions

These inundation results are the direct input to [`docs/05_methodology_par_analysis.md`](05_methodology_par_analysis.md).

## Standards referenced
Dam Safety Act, 2021 · CDSO breach parameter guidelines (Froehlich, 2008)
