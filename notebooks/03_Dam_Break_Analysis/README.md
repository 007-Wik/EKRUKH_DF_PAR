# 03 · Dam Break Analysis (Overtopping & Piping)

**Notebook:** `EKRUKH_DAM_Break_Hydrograph.ipynb`
**Run in:** Google Colab

## What this does
Post-processes HEC-RAS breach simulation output for both failure modes into a publication-grade graph set:

- **Overtopping (OVTP)** — 78-hour simulation
- **Piping (PIP)** — 48-hour simulation

For each scenario, generates:
- Headwater / Tailwater elevation & flow vs. time
- Breach width growth vs. time
- Breach velocity vs. time
- Downstream flood hydrograph
- Comparison overlay (OVTP vs PIP) and a flood-arrival-time summary table

Every plot is produced as an interactive Plotly **HTML** chart first, then rendered to static **PNG** (via headless browser export) for direct embedding in the government report.

## Inputs expected
- HEC-RAS breach simulation exports (`.xlsx`) for the OVTP and PIP scenarios — paths set at the top of the notebook

## Outputs
- `outputs/02_Dam_Break_Graphs_HTML/` — interactive HTML versions
- `outputs/03_Dam_Break_Graphs_PNG/` — static PNG versions

These hydrographs are also the direct input to the PAR study (`notebooks/05_PAR_Population_At_Risk`), which overlays the resulting inundation rasters onto settlements and infrastructure.

## Reference standards
Dam Safety Act, 2021 · CDSO Guidelines for breach parameter estimation (Froehlich 2008 breach parameters)
