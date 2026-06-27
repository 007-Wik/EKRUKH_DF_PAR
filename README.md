<div align="center">

<img src="assets/banner.svg" width="100%"/>

<img src="https://readme-typing-svg.demolab.com/?lines=Design+Flood+%26+PMF+Estimation+(CWC+FER+3(h));Dam+Break+Analysis+%E2%80%94+Overtopping+%26+Piping;HMS+Watershed+Parameters+via+GEE+%2B+SoilGrids;Elevation-Area-Capacity+%26+Reservoir+Hydraulics;Population-at-Risk+%26+Evacuation+Planning;Government-Grade+%7C+Dam+Safety+Act+2021+Compliant&font=Fira+Code&size=18&pause=2200&color=2E7D32&center=true&vCenter=true&width=800&height=40" />

<br>

![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)
![Engineer](https://img.shields.io/badge/engineer-Satwik-1565C0?style=flat-square)
![Org](https://img.shields.io/badge/Sparks%20Enterprises%20Pvt.%20Ltd.-Pune-9C27B0?style=flat-square)
![Client](https://img.shields.io/badge/client-Irrigation%20%26%20Water%20Resources%20Dept.%2C%20Maharashtra-orange?style=flat-square)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Standards](https://img.shields.io/badge/standards-CWC%20FER%20%7C%20IS%20Codes%20%7C%20Dam%20Safety%20Act%202021%20%7C%20CDSO-d62728?style=flat-square)
![License](https://img.shields.io/badge/distribution-restricted%20%2F%20internal-lightgrey?style=flat-square)

**A consolidated, reproducible record of every hydrological and hydraulic study carried out for the Ekrukh Medium Irrigation Project (Solapur District, Maharashtra)**

[Project Overview](#-project-overview) ·
[Repository Map](#-repository-map) ·
[Methodology](#-methodology) ·
[Outputs Index](#-outputs-index) ·
[How to Reproduce](#-how-to-reproduce) ·
[Regulatory Compliance](#-regulatory-compliance) ·
[Author](#-author--maintenance) ·
[Usage Notice](LICENSE.md)

</div>

---

## 📍 Project Overview

| | |
|---|---|
| **Dam** | Ekrukh Dam — British-era earthen embankment, Medium Irrigation Project |
| **Stream** | Adhella Nalla |
| **District / State** | Solapur, Maharashtra |
| **Client** | Irrigation & Water Resources Department, Government of Maharashtra |
| **Consultant** | Sparks Enterprises Pvt. Ltd., Pune |
| **Catchment Area** | 410.68 km² &nbsp;·&nbsp; **L** 37.73 km &nbsp;·&nbsp; **Lc** 16.84 km &nbsp;·&nbsp; **S** 2.147 m/km |
| **Key Reservoir Levels** | FRL 463.90 m &nbsp;·&nbsp; MWL 466.34 m &nbsp;·&nbsp; Dam Top 467.25 m |
| **Regulatory Basis** | CWC FER Sub-zone 3(h) (Rev. 2000) · IS 11223:1985 · IS 5542:1994 · IS 12056 · Dam Safety Act 2021 · CDSO DHARMA |

This repository is the single source of truth for five interlinked engineering studies carried out on the Ekrukh Dam, each built as a self-contained, re-runnable Python/Colab workflow rather than a one-off spreadsheet calculation. It exists so that **the entire technical basis of the project — inputs, method, code, and results — can be picked up again years later in minutes**, and so it can be handed to a government reviewer as a clean, traceable record rather than a folder of loose files.

---

## 🗂 Repository Map

```
EKRUKH_DF_PAR/
│
├── notebooks/                          ← All analysis source code (Colab-ready .ipynb)
│   ├── 01_HMS_Parameters_CN_Hydraulics/    GEE-based CN, Lag, Muskingum K-X extraction
│   ├── 02_Design_Flood_PMF/                Design Flood Study v7 (PMF/SPF/T-year floods)
│   ├── 03_Dam_Break_Analysis/              Overtopping & Piping breach hydrographs
│   ├── 04_Elevation_Area_Capacity/         EAC curve (HEC-RAS derived)
│   └── 05_PAR_Population_At_Risk/          Village/infra inundation, PAR & evacuation analysis
│
├── docs/                                ← Methodology write-ups, one per study
│   ├── 00_project_overview.md
│   ├── 01_methodology_design_flood.md
│   ├── 02_methodology_dam_break.md
│   ├── 03_methodology_hms_parameters.md
│   ├── 04_methodology_eac_curve.md
│   ├── 05_methodology_par_analysis.md
│   └── 06_regulatory_compliance.md
│
├── outputs/                             ← Generated results (plots, CSV, GIS, XLSX)
│   ├── 01_Design_Flood_Outputs/
│   ├── 02_Dam_Break_Graphs_HTML/
│   ├── 03_Dam_Break_Graphs_PNG/
│   ├── 04_GIS_Files/
│   ├── 05_Corrected_Reports_LatLon/
│   └── 06_Evacuation_Shelters/
│
├── reports/                             ← Final government-record DOCX / PDF reports
│
└── assets/                              ← Diagrams & images used in this README
```

Every folder above contains its own short `README.md` explaining exactly what belongs there and what filenames to expect — open any folder cold, years from now, and it explains itself.

---

## 🔬 Methodology

The five studies form one pipeline: **watershed characterisation → design flood → dam break → reservoir hydraulics → population at risk**, all referencing the same basin geometry and feeding the final government report.

```mermaid
flowchart LR
    A["01 · HMS Parameters\nCN · Lag · Muskingum K,X\n(GEE + WorldCover + SoilGrids)"] --> B["02 · Design Flood Study\nIMD Rainfall → Gumbel/PMP →\nCWC FER 3(h) SUH → PMF"]
    B --> C["03 · Dam Break Analysis\nOvertopping & Piping breach\n→ Downstream Hydrograph"]
    D["04 · Elevation-Area-Capacity\n(HEC-RAS Storage Curve)"] --> C
    C --> G["05 · PAR Analysis\nInundation × Villages/Infra/OSM\n→ Population at Risk"]
    G --> E["Final Report\nPAR · Breach Parameters · EAP\n(Dam Safety Act 2021 / CDSO)"]
    B --> E
```

### 01 · HMS Watershed Parameters ([notebook](notebooks/01_HMS_Parameters_CN_Hydraulics/Ekrukh_CN_Hydraulics.ipynb) · [methodology](docs/03_methodology_hms_parameters.md))
Derives sub-basin Curve Number (AMC I/II/III), lag time, time of concentration, % imperviousness, and reach-wise Muskingum K & X — pixel-wise from ESA WorldCover (10 m) land cover and ISRIC SoilGrids clay/sand fractions via Google Earth Engine, with no field survey required. CN lookup follows **USDA TR-55 Table 2-2 / NEH Part 630 Ch.9**; Hydrologic Soil Group is derived from clay% per **Rawls et al. (1982)**.

### 02 · Design Flood & PMF Study ([notebook](notebooks/02_Design_Flood_PMF/Ekrukh_Designflood_Final.ipynb) · [methodology](docs/01_methodology_design_flood.md))
End-to-end **CWC FER Sub-zone 3(h) (Revised 2000)** design flood pipeline: IMD gridded daily rainfall (`imdlib`) → 1/2/3-day annual maxima series → Mann-Kendall stationarity test → Gumbel EV-I (IS 5542:1994) and Log-Pearson III/Log-Normal frequency analysis → Hershfield statistical PMP (WMO No. 332) → Synthetic Unit Hydrograph (Table 3.3, Rev. 2000) → Areal Reduction Factor (Annexure 4.4) and time distribution (Annexure 4.3) → loss model (IL + φ-index) → convolution into T25/T50/T100, SPF and single-peak 1/2/3-day PMF design hydrographs, fully reconciled against the dam's spillway capacity and IS 11223 dam classification.

### 03 · Dam Break Analysis ([notebook](notebooks/03_Dam_Break_Analysis/EKRUKH_DAM_Break_Hydrograph.ipynb) · [methodology](docs/02_methodology_dam_break.md))
Post-processes HEC-RAS breach simulation output for both **Overtopping (OVTP)** and **Piping (PIP)** failure modes — headwater/tailwater elevation & flow, breach width & velocity growth, downstream flood hydrograph, and flood-arrival-time tables — into a publication-grade set of interactive (Plotly) and static graphs used directly in the government PAR/EAP report.

### 04 · Elevation–Area–Capacity Curve ([notebook](notebooks/04_Elevation_Area_Capacity/Dam_EAC_curve_Ekrukh.ipynb) · [methodology](docs/04_methodology_eac_curve.md))
Converts the HEC-RAS storage–elevation table into the dam's official EAC curve, styled to match the historical engineering drawing format, with FRL / MWL / Dam Top annotated for direct use in spillway and breach calculations.

### 05 · PAR (Population at Risk) Analysis ([notebook](notebooks/05_PAR_Population_At_Risk/EKRH-PAR.ipynb) · [methodology](docs/05_methodology_par_analysis.md))
Overlays the OVTP/PIP inundation rasters from study 03 onto settlement polygons, road/rail/bridge networks, and points of interest (via OSM Overpass) to compute village-wise **flood status, inundation %, depth/velocity hazard class, arrival time and Population at Risk** for both failure scenarios. Produces the affected-only infrastructure annexures (3A–3E), a comprehensive Excel PAR report, a comparative risk matrix between scenarios, and the executive disaster-management summary used directly in the government EAP/PAR submission.

---

## 📦 Outputs Index

| Folder | Produced by | Contents |
|---|---|---|
| [`outputs/01_Design_Flood_Outputs`](outputs/01_Design_Flood_Outputs) | `02_Design_Flood_PMF` | AMS/Gumbel/PMP/PMF plots, frequency-analysis CSVs, `Ekrukh_Design_Flood_v7.xlsx` |
| [`outputs/02_Dam_Break_Graphs_HTML`](outputs/02_Dam_Break_Graphs_HTML) | `03_Dam_Break_Analysis` | Interactive Plotly HTML — OVTP & PIP hydrographs |
| [`outputs/03_Dam_Break_Graphs_PNG`](outputs/03_Dam_Break_Graphs_PNG) | `03_Dam_Break_Analysis` | Static PNG exports of the same plots (report-ready) |
| [`outputs/04_GIS_Files`](outputs/04_GIS_Files) | `01_HMS_Parameters_CN_Hydraulics` | Sub-basin/reach CSVs, pixel-wise CN/Manning's-n/LULC/soil GeoTIFFs & PNGs |
| [`outputs/05_Corrected_Reports_LatLon`](outputs/05_Corrected_Reports_LatLon) | `05_PAR_Population_At_Risk` | Annexures 3A–3E (villages, PAR, roads, bridges, railway, infrastructure) with corrected lat/lon |
| [`outputs/06_Evacuation_Shelters`](outputs/06_Evacuation_Shelters) | `05_PAR_Population_At_Risk` | Evacuation shelter locations identified from the PAR/OSM analysis |
| [`reports/`](reports) | Final compilation | Government-record Dam Break Analysis & Design Flood reports (DOCX/PDF) |

> 📝 Folders currently contain a placeholder `README.md` describing the expected files. Drop your exported zip contents straight in — filenames already match what each notebook produces, so nothing needs renaming.

---

## ▶️ How to Reproduce

1. Open the relevant notebook in `notebooks/` with Google Colab (each one is self-contained and pip-installs its own dependencies in the first cell).
2. Upload the inputs it expects (shapefiles for `01`, nothing external for `02` beyond IMD access, the two HEC-RAS breach `.xlsx` exports for `03`, the HEC-RAS storage `.xlsx` for `04`, and the breach rasters + settlement/road/river shapefiles for `05`).
3. Run top to bottom — each notebook ends in a CSV/XLSX/HTML/PNG export cell and, where relevant, zips its own outputs.
4. Move the exported files into the matching `outputs/` subfolder in this repo.

Recommended environment: Python 3.10+, Google Colab (all notebooks are written and tested there).

---

## ✅ Regulatory Compliance

This work is prepared to satisfy, where applicable:

- **CWC Flood Estimation Report — Sub-zone 3(h)**, Revised 2000 (design flood, SUH, ARF, time distribution)
- **IS 11223:1985** — Guidelines for fixing spillway capacity / dam classification
- **IS 5542:1994** — Design flood estimation, frequency methods
- **IS 12056** — Criteria for design of small dams
- **Dam Safety Act, 2021** and **CDSO DHARMA** framework — dam break analysis, PAR, Emergency Action Plan inputs
- **WMO No. 332** — Hershfield statistical PMP estimation

> ⚠️ **Note on data sensitivity:** This repository includes breach-parameter, village-level PAR (population counts, coordinates) and evacuation-shelter material tied to critical dam-safety infrastructure. Per Dam Safety Act 2021 / CDSO norms around EAP disclosure, this repository should be kept **private**, with access granted only to named government reviewers (GitHub → Settings → Collaborators), rather than made public — even though it is structured to be share-ready the moment that access is granted.

---

## 👤 Author & Maintenance

**Satwik** — Hydraulic / Water Resources Engineer
Sparks Enterprises Pvt. Ltd., Pune
Technical studies undertaken on behalf of the Irrigation & Water Resources Department, Government of Maharashtra.

<sub>Last structured: 2026 · This README is the entry point — start here every time you reopen this project.</sub>

<div align="center">
<img src="assets/banner-footer.svg" width="100%"/>
</div>
