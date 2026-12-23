# ⚙️ 4:1 Spur Gear Reduction Drive (775 DC Motor)

A single-stage spur gearbox designed to convert the high-speed, low-torque output of a **775 DC motor** into a slower, higher-torque output shaft. The design demonstrates the same fundamental principle used in electric vehicle reduction gearboxes.

Designed and assembled in **Autodesk Fusion**, featuring custom involute spur gears, a 3D-printable frame, bearing mounts, motion simulation, interference analysis, and hand-calculated engineering validation.

---

## 📸 Gearbox Render

[View Gearbox Renders](Gearbox_render.png)

## ⚙️ How It Works

The gearbox uses a 12-tooth pinion driving a 48-tooth spur gear, producing a **4:1 gear reduction**.

```text
775 DC Motor
     │
     ▼
12T Pinion
     │
     │  4 revolutions
     ▼
48T Spur Gear
     │
     │  1 revolution
     ▼
Output Shaft
     │
     ▼
    Wheel
```

- Speed is reduced by a factor of 4.
- Ideal torque increases by a factor of 4.
- The output shaft rotates in the opposite direction to the motor shaft.

## 🔩 Component Specifications

| Component | Specifications |
|---|---|
| Motor | 775 DC motor, Ø42 × 66 mm body |
| Motor shaft | Ø5 mm, 16 mm shaft length |
| Motor mounting | 2 × M4 holes, 29 mm apart |
| Pinion | 12 teeth, module 1.5, 20° pressure angle |
| Pinion pitch diameter | 18 mm |
| Pinion face width | 10 mm |
| Main gear | 48 teeth, module 1.5, 20° pressure angle |
| Main gear pitch diameter | 72 mm |
| Main gear face width | 8 mm |
| Output shaft | Ø8 × 60 mm steel shaft |
| Bearings | 2 × 608 bearings (Ø22 × Ø8 × 7 mm) |
| Frame | Custom 3D-printable frame with 5 mm walls |
| Wall spacing | 15 mm |

## 📐 Key Design Parameters

| Parameter | Value | Design Reason |
|---|---:|---|
| Gear ratio | 4:1 | 48 ÷ 12 teeth |
| Centre distance | 45 mm | (18 + 72) ÷ 2 |
| Frame wall thickness | 5 mm | Motor shaft and pinion clearance |
| Wall gap | 15 mm | Gear and pinion face clearance |
| Bearing pocket | Ø22 mm | 608 bearing outer diameter |
| Shaft clearance hole | Ø16 mm | Allows the bearing inner ring and shaft to rotate freely |
| Shaft height | 50 mm | Provides clearance between the gear and base |

## 🛠️ Assembly and Motion Simulation

The assembly was created using Autodesk Fusion joints and motion links.

| Connection | Joint Type |
|---|---|
| Motor → Frame | Rigid |
| Bearings → Frame | Rigid |
| Pinion → Motor shaft | Revolute |
| Output shaft → Bearings | Revolute |
| Main gear → Output shaft | Rigid |
| Pinion ↔ Main gear | Motion Link |

### Motion Study

The motion study drives the pinion through four complete revolutions (1440°).

The 48-tooth gear completes exactly one revolution (360°) in the opposite direction.

**Result:** A verified 4:1 reduction relationship.

## 🧮 Engineering Calculations

The following calculations use typical 12 V 775 motor parameters. Actual motor specifications vary by manufacturer.

### Motor Input Parameters

| Parameter | Value |
|---|---:|
| Supply voltage | 12 V |
| No-load speed | 12,000 RPM |
| Nominal torque | 0.10 N·m |
| Stall torque | 0.66 N·m |
| Gearbox efficiency assumption | 95% |

### 1. Output Speed

Loaded motor speed assumed: 10,200 RPM.

\[
N_{out}=\frac{10200}{4}
\]

\[
\boxed{N_{out}=2550\ RPM}
\]

### 2. Output Torque

\[
T_{out}=T_{in}\times GR\times\eta
\]

\[
T_{out}=0.10\times4\times0.95
\]

\[
\boxed{T_{out}=0.38\ N\cdot m}
\]

Theoretical stall output torque:

\[
0.66\times4\times0.95
=\boxed{2.51\ N\cdot m}
\]

### 3. Pinion Tooth Force

\[
F=\frac{T}{r}
\]

\[
F=\frac{0.10}{0.009}
\]

\[
\boxed{F=11.1\ N}
\]

At stall:

\[
F=\frac{0.66}{0.009}
=\boxed{73.3\ N}
\]

### 4. Gear Tooth Bending Stress

Using the Lewis bending equation with:

- Lewis form factor: Y = 0.245
- Face width: b = 8 mm
- Module: m = 1.5 mm

| Condition | Calculated Stress |
|---|---:|
| Nominal loading | 3.8 MPa |
| With 4.15 dynamic factor | 15.7 MPa |
| Stall loading | 24.9 MPa |

### 5. Pinion Safety Factor

Assuming printed PLA strength of approximately 40 MPa:

| Condition | Safety Factor |
|---|---:|
| Normal running | 2.5 |
| Stall condition | 1.6 |

### 6. Output Shaft Torsion

For a solid circular shaft:

\[
\tau=\frac{16T}{\pi d^3}
\]

At stall:

\[
\tau=\frac{16(2.51)}{\pi(0.008)^3}
\]

\[
\boxed{\tau\approx24.9\ MPa}
\]

Compared with an assumed steel shear strength of 250 MPa:

\[
SF\approx10
\]

### 7. Frame Strength Checks

| Check | Result |
|---|---:|
| Motor screw load at stall | 22.8 N per screw |
| Bearing stress in PLA | 1.1 MPa |
| Frame wall bending stress | 0.29 MPa |

## 📊 Engineering Analysis

The calculations highlight several important design considerations:

- **Gear reduction:** The 4:1 reduction achieves the intended speed reduction and torque multiplication.
- **Pinion strength:** The pinion is the critical component. It has a reasonable margin under nominal loading but a smaller margin under stall conditions.
- **Material selection:** PLA can soften around 55–60°C. PETG or nylon may be more suitable for improved thermal performance.
- **Shaft strength:** The steel output shaft has a considerably higher calculated safety margin than the printed pinion.
- **Frame strength:** The calculated frame stresses are relatively low, suggesting potential for weight optimization.

### Potential Improvements

1. Use a metal pinion to improve durability.
2. Increase gear face width where packaging allows.
3. Use a PETG or nylon frame.
4. Implement motor current limiting to reduce stall loading.
5. Introduce a second reduction stage for lower-speed robotics applications.

### Wheel Speed Estimation

For a 65 mm diameter wheel:

\[
v=\frac{\pi DN}{60}
\]

Using 2550 RPM:

\[
v\approx8.67\ m/s
\]

\[
\boxed{v\approx31.2\ km/h}
\]

This is considerably faster than desirable for many small robot applications.

A second reduction stage targeting approximately 20:1 or greater would be worth exploring.

---

## 🔍 Problems Encountered and Solutions

| Problem | How It Was Identified | Solution |
|---|---|---|
| Bearing not seated flush | Measured bearing face against collar face | Adjusted joint offset |
| Pinion misaligned by 2.5 mm | Interference analysis showed 119.6 mm³ overlap | Re-snapped joint to the centre of the motor shaft |
| Main gear intersecting frame wall | Interference analysis showed 13,183 mm³ overlap | Adjusted gear position along the output shaft |
| Gear teeth clashing | Interference analysis | Rotated gear by half a tooth pitch (3.75°) |
| Gears rotating in the same direction | Motion link simulation | Enabled Reverse in the motion link |

**Final assembly:** No interference detected in the completed assembly.

---

## 📁 Project Files

| File | Description |
|---|---|
| [Gearbox_render.png](Gearbox_render.png) | Assembled gearbox, top view and gear train renders |
| [Gearbox_motion.mp4](Gearbox_motion.mp4) | Motion study showing the 4:1 reduction |
| [Gearbox_drawing.png](Gearbox_drawing.png) | Assembly engineering drawing with parts list |
| [Gearbox_Assembly.f3z](Gearbox_Assembly.f3z) | Autodesk Fusion archive |
| [Gearbox_Assembly.step](Gearbox_Assembly.step) | STEP model for other CAD software |

---

## 🧠 Skills and Tools Used

**Software**
- Autodesk Fusion
- Fusion motion simulation
- CAD rendering and engineering drawings

**Mechanical Design**
- Involute spur gear design
- Gear ratio calculations
- Centre distance calculations
- Bearing and shaft mounting
- Mechanical assembly design
- Joint and motion link configuration

**Engineering Analysis**
- Lewis gear tooth bending calculations
- Shaft torsion calculations
- Structural stress estimation
- Safety factor calculations
- Interference detection and correction

---

## 🚀 Future Improvements

- Design a second gear reduction stage for approximately 20:1 total reduction.
- Replace the printed pinion with a metal or nylon component.
- Manufacture the frame using PETG.
- Perform Finite Element Analysis (FEA).
- Investigate thermal performance under continuous motor loading.

---

## 👨‍💻 About This Project

**Project 4 of a 5-project CAD and Robotics Portfolio.**

Previous Projects:
- Robot Chassis
- Robot Gripper
- Battery Module (4S2P)

**Designed by:** Prithvi Mishra  
**Date:** December 2026

**Designed and developed using Autodesk Fusion.**
