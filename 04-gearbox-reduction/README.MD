# 4:1 Spur Gear Reduction Drive (775 Motor)

A single-stage gearbox that turns a fast, low-torque **775 DC motor** into a slower, stronger output shaft, the same idea as the reduction gear in an electric vehicle. Designed in **Autodesk Fusion**, including the printable frame, involute gears, bearing mounts and an engineering check by hand calculation.

![Gearbox renders](Gearbox_renders.png)

## How it works

```
775 motor ──► pinion (12 teeth) ──► gear (48 teeth) ──► output shaft ──► wheel
 fast, weak        turns 4 times    =    turns once        slower, ~4× torque
```

| Part | Details |
| --- | --- |
| Motor | 775 DC motor, Ø42 × 66 mm body, Ø5 shaft, 2 × M4 mounting holes 29 mm apart |
| Pinion | 12 teeth, module 1.5, 20° pressure angle, pitch Ø18, 10 mm wide |
| Gear | 48 teeth, module 1.5, 20° pressure angle, pitch Ø72, 8 mm wide |
| Output shaft | Ø8 × 60 mm steel, sticks out 21 mm for a wheel |
| Bearings | 2 × 608 (Ø22 × Ø8 × 7), one in each wall |
| Frame | My own printable design: two 5 mm walls 15 mm apart on a base, bearing collars, M4 mounting holes |

## Key design numbers

| Number | Reason |
| --- | --- |
| **4 : 1** ratio | 48 ÷ 12 teeth |
| **45 mm** centre distance | (18 + 72) ÷ 2, the pitch radii of the two gears added together |
| 5 mm walls | the motor shaft is 16 mm long: 5 mm through the wall leaves 11 mm for the 10 mm pinion |
| 15 mm gap | room for the 10 mm pinion and the 8 mm gear with clearance |
| Ø16 shaft hole behind each bearing | the bearing rests only on its outer ring, so the inner ring spins freely |
| Shafts 50 mm above the base | the gear's radius is 37.5 mm, so it clears the base by 7.5 mm |

## Assembly and motion

| Joint | Type |
| --- | --- |
| Motor → frame, bearings → frame, gear → output shaft | Rigid |
| Pinion → motor shaft | Revolute |
| Output shaft → bearings | Revolute |
| Pinion ↔ output shaft | Motion link: 360° ↔ 90° (4 : 1), opposite directions |

The **motion study** drives the pinion 4 full turns (1440°), and the gear makes exactly 1 turn the other way.

## Engineering calculations

Inputs (typical 12 V 775 motor; exact values vary between manufacturers): about 12,000 rpm no-load, about 0.10 N·m nominal torque, and about 0.66 N·m stall torque at 12 V. Single spur stage efficiency assumed at 0.95.

| Check | Result |
| --- | --- |
| Output speed (rated) | 10,200 rpm ÷ 4 = **2,550 rpm** |
| Output torque | rated 0.10 × 4 × 0.95 = **0.38 N·m**, stall **2.5 N·m** |
| Tooth force at the pinion | F = T ÷ r = 0.10 ÷ 0.009 = **11.1 N** (stall: 73.3 N) |
| Tooth bending stress (Lewis, Y = 0.245 for 12 teeth, b = 8 mm, m = 1.5) | rated **3.8 MPa**, ×4.15 dynamic factor at 9.6 m/s = **15.7 MPa**; stall **24.9 MPa** |
| Pinion safety factor (printed PLA ≈ 40 MPa) | running **2.5** ✅, stall **1.6** ⚠️ |
| Output shaft torsion at stall | τ = 16T ÷ πd³ = **24.9 MPa** vs steel ≈ 250 MPa → SF ≈ 10 ✅ |
| Frame: motor screw load at stall | 22.8 N per screw, 1.1 MPa bearing stress in PLA ✅ |
| Frame: wall bending from motor weight | 0.29 MPa ✅ |

### What the numbers show
- **The 4 : 1 reduction works as designed.**
- **The pinion is the weak link.** It is safe in normal running but marginal if the motor stalls. Improvements: a metal pinion on the motor shaft, a wider face, or current limiting in the motor driver.
- **Heat:** PLA softens around 55–60 °C and 775 motors run warm, so PETG or nylon would be a better material.
- **The shaft and frame have large safety margins**, so the frame could be made lighter.
- **With a 65 mm wheel the output would reach about 8.7 m/s (31 km/h)**, far too fast for a small robot. A robot drive would need a second stage (around 20 : 1 or more).

## Problems solved

| Problem | How it was found | Fix |
| --- | --- | --- |
| Bearing not seated flush in its pocket | Measure between bearing face and collar face | Adjusted the joint offset until the faces were level |
| Pinion 2.5 mm off-centre on the motor shaft (interference 119.6 mm³) | The overlap of two Ø5 circles offset by 2.5 mm over 10 mm is 119.6 mm³: an exact match | The joint had snapped to a point on the edge of the circle; re-snapped to the centre so the pinion spins in place |
| Gear partly inside the frame wall (interference 13,183 mm³) | 13,183 ÷ gear face area (≈ 4,021 mm²) ≈ 3.3 mm | Moved the gear along the shaft by the calculated amount |
| Gear teeth clashing with pinion teeth | Interference check | Rotated the gear by half a tooth (360° ÷ 48 ÷ 2 = 3.75°) |
| Gears turning the same direction | Motion link animation | Toggled Reverse in the motion link |

**Final assembly: no interference.**

## Files

| File | Description |
| --- | --- |
| [`Gearbox_renders.png`](Gearbox_renders.png) | Renders: assembled, top view and gear train |
| [`Gearbox_motion.mp4`](Gearbox_motion.mp4) | Motion study: pinion 4 turns, gear 1 turn |
| [`Gearbox_drawing.png`](Gearbox_drawing.png) | Assembly drawing with parts list (PM-GBX-001) |
| [`Gearbox_Assembly.f3z`](Gearbox_Assembly.f3z) | Fusion archive (opens in Autodesk Fusion) |
| [`Gearbox_Assembly.stp`](Gearbox_Assembly.stp) | STEP file (opens in any CAD software) |

## Skills used

Autodesk Fusion · involute spur gears (SpurGear script) · gear ratio and centre distance design · bearing mounting · assembly joints and motion links · interference analysis · Lewis gear tooth strength · torsion and bending checks · rendering · engineering drawings

## Next steps

- Second gear stage for a robot-speed drive (≈ 20 : 1)
- Metal or nylon pinion, and a PETG frame
- Stress simulation (FEA) once a licence with Simulation is available

## About

Project 4 of a 5-project CAD + robotics portfolio. Previous: [Robot Chassis](../03-robot-chassis/) · [Robot Gripper](../02-robot-gripper/) · [Battery Module](../01-battery-module-4s2p/).

**Author:** Prithvi Mishra · December 2026
