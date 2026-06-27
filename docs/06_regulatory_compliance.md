# Regulatory & Standards Compliance

This page lists the regulatory frameworks and technical standards each study in this repository is prepared against.

| Standard / Framework | Applies to | Used for |
|---|---|---|
| **Dam Safety Act, 2021** | All studies | Overall statutory basis — mandates Design Flood reassessment, Dam Break Analysis, EAP for specified dams |
| **CDSO DHARMA framework** | 03, 05 | National dam-safety data repository structure; breach parameter & PAR reporting conventions |
| **CWC Flood Estimation Report — Sub-zone 3(h)**, Rev. 2000 | 02 | Synthetic Unit Hydrograph, Areal Reduction Factor, storm time distribution |
| **IS 5542:1994** | 02 | Design flood estimation — frequency analysis methods |
| **IS 11223:1985** | 02, 04 | Guidelines for fixing spillway capacity / dam classification |
| **IS 12056** | 02 | Criteria for design of small dams |
| **WMO Technical Note No. 332** | 02 | Hershfield statistical PMP method |
| **USDA TR-55 / NRCS NEH Part 630** | 01 | Curve Number and Hydrologic Soil Group methodology |
| **Froehlich (2008) breach parameters** | 03 | Breach width, time-to-failure and peak breach discharge relations |

## Data handling note
Studies **03** and **05** in particular generate breach-parameter and Population-at-Risk material that is sensitive from a critical-infrastructure-security standpoint. Treat this repository as **restricted-distribution**:

- Keep the GitHub repository **private**.
- Grant access only to named reviewers (Department officials, CDSO reviewers) via GitHub collaborator invites — not a public link.
- If a public-facing summary is ever needed, share the methodology documents in `docs/` rather than the raw PAR/breach output tables.
