# Fabrication, Sealing, and Operating Instructions

General fabrication, hydraulic sealing, assembly, and operation guidelines for the **Open DIW Hybrid Extruder** (`open-diw-hybrid-extruder`).

---

## 1. 3D Printing Material & Slicing Guidelines

### Recommended Filament: PETG
All 3D-printed structural and wetted parts of the secondary printhead (extrusion housing/barrel, Archimedean screw, conical transition nozzle adapter, and reservoir piston) should be fabricated in **PETG** rather than PLA:
- **Water & Chemical Resistance:** Aqueous ceramic suspensions (such as 60.8–65.7 wt% kaolin pastes) remain in prolonged contact with the printed surfaces during printing and cleaning; PETG resists moisture uptake better than PLA and tolerates cleaning washes and UV resin coatings.
- **Mechanical Toughness:** The extrusion chamber experiences sustained internal pressures up to **6.0 bar** and continuous torsional shear stress from the stepper-driven screw. PETG provides superior interlaminar toughness and reduced brittleness compared with standard PLA.

### Recommended Slicing Practices (General Guidelines)
To withstand internal pressurization and avoid delamination or dimensional bind:
- **High Perimeter Count & Solid Infill for Pressurized Parts:** Use multiple outer perimeters (e.g., ≥ 4–5 walls) and solid (100%) infill on the pressurized extrusion barrel, conical transition adapter, and Archimedean screw flights so loads are transmitted without internal voids.
- **Dry Filament & Good Layer Adhesion:** Ensure the PETG spool is dry before printing and tune extrusion temperature/cooling moderately so adjacent layers fuse tightly (minimizing inter-layer microporosity prior to resin sealing).
- **Clearance Verification:** Verify smooth manual rotation of the **16 mm** outer-diameter screw inside the chamber bore and check fitment of the tangentially offset feed pocket before applying the sealing coating. Do not force tight screw fits that could bind once coated.

---

## 2. Hydraulic Sealing Coating (Critical Step)

### Why Sealing Is Required
In FDM-printed PETG parts, microscopic inter-layer voids allow water under pressure gradients of **4.0–6.0 bar** to permeate through the chamber walls. This pressure-driven water loss (*filter pressing*) progressively dries out the ceramic paste inside the extruder, increasing viscosity until mechanical clogging or crumbling occurs.

### Resin Coating Protocol (`405 nm` UV-Curable Acrylate Resin)
In the validated prototype, hydraulic sealing was restored using a **405 nm UV-curable acrylate resin** (*Standard Clear, 3DLab*, Brazil) or an equivalent low-viscosity photopolymer/pore-sealing resin:

1. **Surface Preparation:** Remove all stringing, loose filament debris, and dust from the interior barrel walls, tangential feed pocket, and internal conical nozzle adapter. Degrease if necessary with isopropyl alcohol and let dry completely.
2. **Wear PPE:** Perform resin handling in a ventilated area wearing nitrile gloves, safety glasses, and skin protection.
3. **Thin Internal Application:** Apply a thin, uniform coat of `405 nm` UV resin over the **entire internal wetted surface** of the PETG extrusion chamber, tangential feed inlet, and conical transition adapter (using a fine brush or controlled pour-and-drain rotation).
4. **Drain Excess Resin:** Allow excess liquid resin to drain completely so it does **not** pool in the lower bore, thread seats, or shaft-seal housing—preserving radial clearance for the **16 mm** Archimedean screw.
5. **UV Curing:** Cure thoroughly under a `405 nm` UV light source (rotating parts for uniform exposure across internal walls and ports) until tack-free and fully hardened.
6. **Post-Cure Check:** Verify again that the screw rotates freely without rubbing against cured resin droplets, and inspect that all shaft-seal and bearing seats remain clean.

---

## 3. Mechanical & Pneumatic Assembly

### Secondary Stage (Moving Printhead)
- **Drive & Transmission:** Mount the **NEMA 17** stepper motor and **3:1 timing belt reduction** pulley assembly, checking belt alignment and tension to transmit torque reliably without belt slip.
- **Bearings & Shaft Seal:** Press-fit the bearings and install the rotary shaft seal (*retentor*) properly seated against the drive end of the chamber to prevent paste or water migration along the screw shaft toward the belt/motor.
- **Archimedean Screw:** Install the variable-pitch screw (**16 mm** nominal OD, **97 mm** effective length, pitch decreasing from **20 mm** to **10 mm** — **2:1 initial-to-final pitch ratio** — with a **1°** internal core taper).
- **Nozzle Assembly:** Attach the 3D-printed conical transition adapter and fit a **10G Luer-Lock blunt needle** (**3.0 mm ID / 3.5 mm OD**). Ensure a flush internal transition to minimize fluid stagnation zones.

### Primary Stage (Stationary Pneumatic Reservoir)
- **PVC Cylinder & Threads:** Assemble the **DN 50 mm** threaded white PVC reservoir and end caps. Wrap all threaded PVC joints and pneumatic fittings thoroughly with **PTFE thread-seal tape** (or suitable thread sealant) to eliminate air and water leaks under pressure.
- **Internal Isolating Piston:** Lubricate the piston seal lightly if needed so the piston slides smoothly inside the DN 50 mm bore while separating compressed air from the ceramic paste.
- **Tubing & Air Supply:** Connect the polyurethane feed tube firmly between the reservoir outlet and the tangential feed pocket on the secondary head. Install a **pressure regulator and pressure gauge** upstream from the compressor.

> **Pressure Safety Warning:** The validated platform was operated up to **6.0 bar**. Inspect all PVC caps, hose clamps/push-to-connect fittings, and tubing rated pressure before pressurizing. **Always shut off the air supply and vent the reservoir completely to 0 bar before opening caps, removing the tubing, or disassembling the printhead.**

---

## 4. Paste Loading & Empirical Process Calibration

1. **Incremental Loading (Air Removal):** Fill the PVC reservoir with aged ceramic paste incrementally, mechanically compacting each portion to reduce trapped air pockets that cause discontinuous filament extrusion.
2. **Seat Piston & Close Cap:** Insert the isolating piston squarely against the paste surface without trapping large air cushions, then tighten the top cap.
3. **Line Priming:** Before launching a print job, gradually raise pneumatic pressure until the paste fills the polyurethane tube and reaches the tangential feed pocket continuously without air bursts, then rotate the screw at low speed until a uniform bead exits the `10G` nozzle.
4. **Empirical Calibration per Formulation:**
   - **Pneumatic pressure (`1.0–6.0 bar`):** Set high enough to maintain continuous feeding into the screw channels without cavitation/starvation, while avoiding excessive feeding pressure.
   - **Dosing multiplier (`80–150%`):** Adjust the firmware flow scaling multiplier empirically until extruded bead width matches the nominal target (baseline reference used for `63.2 wt%` kaolin paste: `2.3–3.0 bar`, `100%` multiplier, `15 mm/s` print speed, `2.0 mm` layer height, minimal retraction).

---

## 5. Disassembly, Cleaning, and Maintenance

- **Immediate Post-Print Cleaning:** Never allow clay or ceramic paste to dry inside the **16 mm** screw flights, conical transition adapter, `10G` needle, or polyurethane tube.
- **Safe Depressurization:** Close the air supply valve and bleed pressure to **0 bar** prior to disconnecting pneumatic lines or removing end caps.
- **Water Flush & Inspection:** Disassemble the nozzle, screw, and reservoir, rinse thoroughly with clean water, and dry components before storage.
- **Periodic Inspection:** Periodically inspect the internal `405 nm` UV-resin sealing layer for scratches or peeling, check the shaft seal lip for wear, and renew PTFE tape on PVC threads whenever fittings are opened and reassembled.
