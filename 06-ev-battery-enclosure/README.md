# 06 · EV Battery Pack Enclosure (13S4P, 52 × 18650)

A **parametric 48 V-class Li-ion battery pack** designed in **Autodesk Fusion**. It has a **2 mm aluminium sheet-metal tray**, a bolted vented lid, nickel busbars and a BMS, and comes with a **flat pattern for laser cutting**, a **manufacturing drawing with a bend table**, and a **static FEA validation**.

![Render](images/Battery_Pack_render.png)

---

## Specifications

| Item | Value |
|---|---|
| Configuration | **13S4P**, 52 × 18650 cells |
| Voltage | 46.8 V nominal (13 × 3.6 V), 54.6 V full charge |
| Capacity (example) | with 3.0 Ah cells: 12 Ah, ≈ 560 Wh |
| Cell pitch | 19 mm (Ø18 cells, 1 mm gap) |
| Tray | Al 5052-H32, 2 mm sheet metal, 75 mm walls, 10 mm bolting rim |
| Lid | 2 mm plate, 12 vent slots (40 × 4 mm), 2 × Ø8 terminal holes |
| Fasteners | 12 × M3 through Ø3.4 clearance holes |
| Busbars | 7 × 0.3 mm nickel strips (6 double-column + 1 end strip) |
| BMS | 100 × 50 mm board on a 1 mm insulation gap |
| Pack mass (est.) | ≈ 3 kg |

---

## How it was built

| Day | Work | Key Fusion skills |
|---|---|---|
| 1 | Cell block | **User parameters** (`cell_d`, `cell_h`, `pitch`, `n_series`, `n_parallel`), rectangular pattern |
| 2 | Sheet-metal tray | **Derive** (parameters linked from the cell file), sheet-metal rule (Al, 2 mm, K = 0.44), base flange, edge flanges, mitred corners, rim with 12 holes |
| 3 | Lid | Projected geometry, terminal and vent cut-outs, feature patterns |
| 4 | Electrical | Nickel busbars (offset + slot sketches), BMS board, M3 screws |
| 5 | Manufacturing + validation | **Flat pattern + DXF**, drawing with **bend table**, render, **static stress FEA** |

**Parametric:** the tray is sized from the cell parameters,
`length = n_series × pitch + 12 mm` and `width = n_parallel × pitch + 12 mm`.
Change the cell count and the tray follows.

**Interference checks:** 0 mm³ between the cells, tray, busbars, BMS, lid and screws. An early check found a 508.9 mm³ overlap per cell (π · 9² · 2 mm), which showed the floor flange was growing *into* the cells. Flipping the flange side fixed it.

---

## Manufacturing: flat pattern and drawing

![Drawing](images/Battery_Tray_flat_pattern_drawing.png)

- **Flat blank:** 415.1 × 244.1 mm, laser-cut from 2 mm Al 5052-H32
- **8 bends, all 90°, R2:** bends 1–4 fold the walls (down), bends 5–8 fold the bolting rim (up)
- **12 × Ø3.4 THRU** for M3, cut in the flat blank before bending
- Files: [`drawings/Battery_Tray_flat_pattern_drawing.pdf`](drawings/Battery_Tray_flat_pattern_drawing.pdf) · DXF for laser cutting: [`Battery_Tray.dxf`](Battery_Tray.dxf)

---

## FEA: is 2 mm aluminium strong enough?

![FEA](images/Battery_Tray_FEA.png)

**Load case:** the pack hangs under the vehicle from its rim, so the **12 M3 holes are fixed**. The **150 N** load on the floor is the ≈ 3 kg pack × 9.81 m/s² × a **5 g shock factor**.

| Result | Value |
|---|---|
| Material | Al 5052: E = 70.3 GPa, yield 193 MPa |
| Max von Mises stress | **≈ 13.8 MPa** |
| Max displacement | **0.043 mm** |
| Min safety factor (yield) | **13.96** (target > 2) ✅ |
| Mesh | 22,189 elements / 44,127 nodes |

**Engineering takeaways**

1. **Strong:** the peak stress is about 7% of yield, even at a 5 g shock.
2. **Over-designed for this load case.** 1.5 mm sheet would probably still be safe and would cut tray mass by about 25%. I kept 2 mm for handling, vibration and side impacts, which this single static case doesn't cover.
3. **The unbolted short ends deflect the most.** Adding 1–2 screws per end would stiffen them.
4. **Next check:** a mesh-refinement study (a finer mesh through the 2 mm thickness at the bends) to confirm the stress value.

Full Fusion simulation report: [`Battery_Tray_FEA_Report.html`](Battery_Tray_FEA_Report.html) (download it and open it in a browser)

---

## Files

| File / folder | Contents |
|---|---|
| `Battery_Tray.f3z` | Fusion archive of the design (includes the linked cell file) |
| `Battery_Tray.step` | STEP model, opens in any CAD tool |
| `Battery_Tray.dxf` | Flat pattern for laser cutting, with bend lines |
| `Battery_Tray_FEA_Report.html` | Fusion static stress report |
| `drawings/` | Flat pattern drawing with bend table (PDF) |
| `images/` | Renders, drawing, FEA results |

---

**Tools:** Autodesk Fusion: parametric modelling, derive, sheet metal, flat pattern, drawings, rendering, Simulation (static stress)

**Prithvi Mishra**, mechanical design · EV & robotics
