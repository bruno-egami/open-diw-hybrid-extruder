# Open DIW Hybrid Extruder

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Open Source Hardware](https://img.shields.io/badge/Open_Source-Hardware-blue.svg)](https://www.oshwa.org/)

Open-source mechanical design files for a **low-cost, two-stage hybrid extrusion system** (pneumatic pre-pressurization + Archimedean screw dosing) developed to convert conventional Fused Deposition Modeling (FDM) 3D printers into ceramic **Direct Ink Writing (DIW / robocasting)** platforms.

This hardware assembly was designed, fabricated, and experimentally validated using aqueous kaolin suspensions (60.8–65.7 wt% solids) on a converted Cliever CL2Pro CoreXY printer.

<p align="center">
  <img src="Perspectiva-conjunto_R02.png" width="300" alt="Open DIW Hybrid Extruder isometric CAD perspective">
</p>
<p align="center">
  <em>Isometric CAD view of the secondary DIW extrusion printhead (PETG housing, NEMA 17 drive with 3:1 belt reduction, tangential pneumatic feed inlet, and 10G Luer-Lock nozzle).</em>
</p>

---

## Key Features & Architecture

The extruder employs a **two-stage hybrid architecture** to separate bulk material feeding from fine volumetric dosing at the moving printhead:

1. **Primary Stage (Stationary Pneumatic Feeder)**
   - Sealed **DN 50 mm PVC** reservoir equipped with an internal floating piston that isolates compressed air from the homogenized ceramic paste.
   - Feeds the paste continuously through polyurethane tubing into the secondary printhead (tested over **1.0–6.0 bar**), reducing air entrapment and stabilizing feeding pressure.

<p align="center">
  <img src="reservatorio.png" width="780" alt="Primary pneumatic PVC reservoir cutaway CAD view">
</p>
<p align="center">
  <em>CAD cutaway of the primary pneumatic reservoir: PVC cylinder and threaded caps (white), isolating piston (yellow), ceramic paste (brown), and compressed-air/feed polyurethane tubing (blue).</em>
</p>

2. **Secondary Stage (Moving Screw Printhead)**
   - **Body:** 3D-printed in **PETG** and internally coated with a **405 nm UV-curable acrylate resin** (*Standard Clear, 3DLab*) to promote hydraulic sealing under elevated pressure gradients (up to 6.0 bar).
   - **Drive:** **NEMA 17** stepper motor coupled to a **3:1 timing belt reduction**.
   - **Feed Pocket:** Tangentially offset inlet designed to minimize fluid stagnation zones and favor initial mechanical drag into the screw channels.
   - **Archimedean Screw:** **16 mm** nominal outer diameter, **97 mm** effective length, variable pitch decreasing from **20 mm** (feed zone) to **10 mm** (discharge zone) — a **2:1 initial-to-final pitch ratio** — combined with a **1° internal core taper** to promote local compaction and shear-thinning flow.
   - **Nozzle Interface:** 3D-printed conical transition adapter coupled to a **10G Luer-Lock blunt needle** (**3.0 mm ID / 3.5 mm OD**).

### Secondary Stage CAD Views

<table>
  <tr>
    <td align="center" valign="bottom"><img src="Montagem-geral_R02.png" height="320" alt="General assembly view"></td>
    <td align="center" valign="bottom"><img src="Extrusora_R02.png" height="320" alt="Exploded mechanical drive view"></td>
    <td align="center" valign="bottom"><img src="Extrusora2_R02.png" height="320" alt="Exploded extrusion chamber and screw view"></td>
    <td align="center" valign="bottom"><img src="Corte_R02.png" height="320" alt="Cross-sectional helical profile view"></td>
  </tr>
  <tr>
    <td align="center"><em>(a) General printhead assembly</em></td>
    <td align="center"><em>(b) NEMA 17 drive &amp; 3:1 belt reduction</em></td>
    <td align="center"><em>(c) Extrusion chamber &amp; Archimedean screw</em></td>
    <td align="center"><em>(d) Cross-section &amp; helical profile</em></td>
  </tr>
</table>

---

## Technical Specifications

| Subsystem | Parameter / Component | Specification |
| :--- | :--- | :--- |
| **Primary reservoir** | Cylinder body | Sealed PVC (`DN 50 mm`) + internal isolating piston |
| **Pneumatic operating range** | Pre-pressurization pressure | `1.0–6.0 bar` (formulation-dependent) |
| **Printhead body** | Structural material | 3D-printed `PETG` + `405 nm` UV acrylate resin seal |
| **Mechanical drive** | Actuator & transmission | `NEMA 17` stepper motor + `3:1` timing belt reduction |
| **Extrusion screw** | Geometry | `16 mm` OD, `97 mm` length, `20 → 10 mm` pitch (`2:1`), `1°` core taper |
| **Extrusion nozzle** | Tip & transition | Conical adapter + `10G` Luer-Lock needle (`3.0 mm` ID / `3.5 mm` OD) |
| **Dosing control** | Nominal firmware scaling | `80–150%` dosing multiplier (`15 mm/s` print speed, `2.0 mm` layer height) |

---

## Fabrication & Hydraulic Sealing Notes

During experimental validation with dense kaolin pastes requiring **4.0–6.0 bar** pre-pressurization, unsealed inter-layer microporosity in 3D-printed PETG walls and threaded PVC joints caused liquid-phase exudation (*filter pressing*), leading to progressive paste stiffening. To achieve reliable continuous deposition in the developed prototype:

- **Seal the internal PETG chamber walls** using a thin uniform coat of `405 nm` UV-curable acrylate resin (or equivalent low-viscosity pore-sealing epoxy/acrylate coating) prior to assembly.
- **Reinforce all threaded PVC and pneumatic connections** (sealant/PTFE tape, shaft seal, and bearings rated for the operating pressure range).
- **Compact pastes incrementally** inside the PVC reservoir to minimize entrapped air pockets before pressurization.

See [CAD/STL/INSTRUCTIONS.md](CAD/STL/INSTRUCTIONS.md) for complete 3D printing, UV-resin sealing, assembly, operation, and maintenance guidelines.

---

## Repository Structure

```text
open-diw-hybrid-extruder/
├── CAD/
│   └── STL/
│       ├── Camisa.stl                  # Secondary extrusion chamber housing (with tangential inlet)
│       ├── Embolo-A.stl                # Primary reservoir piston assembly (part A)
│       ├── Embolo-B.stl                # Primary reservoir piston assembly (part B)
│       ├── Rosca16_R02.stl             # Variable-pitch 16 mm Archimedean screw (20 → 10 mm, 1° taper)
│       ├── Rosca-femea-BSP-meia .stl   # 1/2" BSP female-thread adapter / fitting component
│       ├── Suporte-motor-topo.stl      # Top stepper-motor & pulley support plate
│       ├── espacador.stl               # Drive carriage spacer
│       ├── suporte-motor_R02.stl       # Lower NEMA 17 motor & reduction mount
│       ├── suporte_extrusora.stl       # X-carriage extruder mounting bracket
│       └── INSTRUCTIONS.md             # 3D printing, UV-resin sealing, assembly & cleaning guide
├── Corte_R02.png                       # Cross-sectional view of the assembled printhead
├── Extrusora_R02.png                   # Exploded view of the mechanical drive assembly
├── Extrusora2_R02.png                  # Exploded view of the extrusion chamber and screw
├── Montagem-geral_R02.png              # General assembly view of the printhead
├── Perspectiva-conjunto_R02.png        # Isometric CAD view of the secondary printhead
├── reservatorio.png                    # CAD cutaway of the primary pneumatic PVC reservoir
├── CITATION.cff                        # Machine-readable citation metadata
├── LICENSE                             # CC BY-SA 4.0 full license text
└── README.md                           # Project documentation
```

---

## Direct Conversion Cost Breakdown (Reference: July 2026)

Actual acquisition and fabrication costs reported in Brazilian reais (**BRL, R$**), differentiating direct conversion items from pre-existing/donated laboratory hardware:

| Component | Acquisition Condition | Cost (R$) |
| :--- | :--- | ---: |
| Cliever CL2Pro FDM printer (base chassis) | Donated (no cost) | 0.00 |
| Control board and stepper drivers (`MKS Robin Nano V3.1` + `TMC2209`) | Purchased | 245.00 |
| Transmission system (`3:1` timing belt drive) | Purchased | 55.00 |
| Shaft seal and bearings | Purchased | 15.00 |
| PVC components (`DN 50 mm` reservoir & fittings) | Purchased | 100.00 |
| Pneumatic components | Purchased | 50.00 |
| 3D-printed parts (`PETG` + UV sealing resin) | In-house fabricated | 50.00 |
| Pneumatic supply system (compressor) | Pre-existing (laboratory) | 0.00 |
| **Total direct conversion cost** | — | **515.00** |

---

## Related Open-Source Repositories

This mechanical project is part of an integrated open-source FDM-to-DIW ecosystem:

- **Marlin Firmware & Printer Configuration:** [bruno-egami/Marlin-2.1.2_Cliever-CL2Pro](https://github.com/bruno-egami/Marlin-2.1.2_Cliever-CL2Pro) — Zenodo DOI: [`10.5281/zenodo.20834948`](https://doi.org/10.5281/zenodo.20834948)
- **Parametric G-code Generation (*FullControl*):** Zenodo DOI: [`10.5281/zenodo.20834973`](https://doi.org/10.5281/zenodo.20834973)
- **OpenCV Green-State Dimensional Metrology:** Zenodo DOI: [`10.5281/zenodo.20834980`](https://doi.org/10.5281/zenodo.20834980)

---

## Citation

If you use, adapt, or manufacture parts based on this repository in academic work or derived hardware, please cite this repository and the associated research article:

> Egami, B. K. N., & Villanova, D. L. (2026). *Conversion of an FDM printer into a low-cost open-source DIW platform for 3D ceramic printing*. Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Sul (IFRS), Campus Farroupilha. GitHub repository: https://github.com/bruno-egami/open-diw-hybrid-extruder

```bibtex
@misc{egami2026open_diw_hybrid_extruder,
  author       = {Egami, Bruno Kenji Nishitani and Villanova, Daniela Lupinacci},
  title        = {Open DIW Hybrid Extruder: Two-Stage Pneumatic and Archimedean Screw Extrusion System for Ceramic 3D Printing},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/bruno-egami/open-diw-hybrid-extruder}},
  note         = {Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Sul (IFRS), Campus Farroupilha}
}
```

---

## Authors & Contact

- **Bruno Kenji Nishitani Egami** — [ORCID: 0009-0000-7493-4306](https://orcid.org/0009-0000-7493-4306) — `bruno.egami@farroupilha.ifrs.edu.br`
- **Daniela Lupinacci Villanova** — [ORCID: 0000-0003-3145-1456](https://orcid.org/0000-0003-3145-1456)
- *Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Sul (IFRS), Campus Farroupilha, 95174-274, Farroupilha, RS, Brazil.*

---

## License

Copyright © 2026 Bruno Kenji Nishitani Egami and Daniela Lupinacci Villanova.

This work is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International License (`CC BY-SA 4.0`)**. See the [LICENSE](LICENSE) file for full legal terms.

You are free to:
- **Share** — copy and redistribute the material in any medium or format;
- **Adapt** — remix, transform, and build upon the material for any purpose, even commercially.

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made;
- **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the **same license (`CC BY-SA 4.0`)**.
