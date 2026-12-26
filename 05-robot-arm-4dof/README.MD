# 05 – 4-DOF Robot Arm (Autodesk Fusion)

A desktop 4-DOF robot arm driven by four MG90S micro servos, assembled and animated in Autodesk Fusion. It has a base turntable, a shoulder, an elbow and a gripper. It is designed for a real 3D-printed build and is the starting point for a **ROS 2 / Webots digital twin**.

![Robot arm render](Robot_Arm_render.png)

▶ **Motion study video:** [Robot_Arm_pick_place.mp4](Robot_Arm_pick_place.mp4)

---

## Overview

| | |
|---|---|
| **Degrees of freedom** | 4: base yaw, shoulder pitch, elbow pitch, gripper |
| **Actuators** | 4 × MG90S metal-gear micro servo (13.4 g, 1.8 kg·cm stall at 4.8 V) |
| **Parts** | base, turntable + shoulder brackets, upper arm, forearm, fixed jaw, moving jaw |
| **Software** | Autodesk Fusion (Personal) |
| **Status** | CAD assembly and motion study done ✅ · URDF / ROS 2 next ⏳ · physical build planned |

The part geometry was first drafted for a planned physical build, with AI assistance. **My work in Fusion** was everything below: the assembly, joints, servo integration, interference checks, fixes, analysis and animation.

---

## Assembly drawing

![Assembly drawing](Robot_Arm_drawing.png)

---

## Joints

| Joint | Type | Connects | Limits |
|---|---|---|---|
| J1 – Base | Revolute | turntable ↔ base | ±90° |
| J2 – Shoulder | Revolute | upper arm ↔ turntable | ±90° |
| J3 – Elbow | Revolute | forearm ↔ upper arm | ±90° |
| J4 – Gripper | Revolute | moving jaw ↔ fixed jaw | −23° (closed, teeth touching) to +20° (open) |

The gripper's closed limit (−23°) was found by stepping the jaw angle and running **interference analysis** until the teeth just touched without overlapping.

---

## Servo integration

Each MG90S was modelled to its real dimensions (22.8 × 12.2 × 22.7 mm body, 32.2 mm ears, Ø5 shaft) and fitted to the printed parts:

| Servo | Location | Mounted to | Drives |
|---|---|---|---|
| S1 – Base | inside the base box, ears on the top ledge | base | turntable |
| S2 – Shoulder | turntable wall window, ears on the inner face | turntable | upper arm |
| S3 – Elbow | upper-arm top window | upper arm | forearm |
| S4 – Gripper | forearm window, ears on the top face | forearm | moving jaw |

Each servo body is **rigidly fixed to the part that carries it**. Its shaft is a **revolute joint on the same axis** as the joint it drives, so the bodies move correctly through the whole motion. Interference checks across the motion show only the expected shaft-in-horn contact at each horn pocket.

---

## Motion study: pick and place

Over 100 steps the arm turns to 45°, reaches down (shoulder −30°, elbow +30°), **closes the gripper at step 50**, lifts, swings to −45°, **releases at step 90** and closes again at the end.

---

## Engineering checks

**Shoulder torque (worst case, arm fully extended, 20 g object):**

| Item | Value |
|---|---|
| Masses (solid PLA) | upper arm 11.9 g, forearm 11.4 g, jaws 20.6 g |
| Required torque at the shoulder | ≈ 1.4 kg·cm |
| MG90S stall torque | 1.8 kg·cm at 4.8 V, 2.2 kg·cm at 6 V |
| Safety factor | ≈ 1.3 at 4.8 V, ≈ 1.6 at 6 V |

A safety factor of 1.3 at stall is too low for reliable lifting, so for the real build I plan to:
- upgrade the shoulder to an **MG996R** (9.4 kg·cm), **or** shorten the forearm and run the servos at **6 V**
- add a **608 bearing** under the turntable, so the base servo isn't carrying the arm's weight
- support the shoulder from **both sides** (servo on one wall, M3 bolt pivot on the other)
- power the servos from a **separate 5–6 V, 3 A supply** through a **PCA9685** driver

---

## Problems found and fixed

| Problem | How it showed up | Fix |
|---|---|---|
| Base servo rotated 180° out of its pocket | Interference ≈ 1014 mm³ | Matched the number to a calculated pose, then corrected the rotation |
| Base servo turning with the turntable | Interference came back whenever J1 moved | Re-locked the servo to the **base** instead of the turntable |
| **Gripper mounted on the underside of the forearm**, tilted 11° | Gripper servo would not fit in any orientation | Exported the assembly, measured every part's pose, and rebuilt the jaws in their correct positions |
| Servo joints jumping when deleted | Servo snapped back to its insert position | Changed the servo-to-driven-part joint to a **revolute** instead of deleting it |

Lesson learned: use **As-built joints** for parts that are already in place, because a normal joint **moves** parts to its snap points.

---

## Files

| File | Description |
|---|---|
| `Robot_Arm_pick_place.mp4` | Motion study video |
| `Robot_Arm_render.png` | Rendered views (Fusion render) |
| `Robot_Arm_drawing.png` | Assembly drawing with parts list |
| `Robot_Arm.f3z` | Fusion archive: open in Fusion with all joints, limits and the motion study |
| `Robot_Arm.step` | Full assembly (all parts and servos), for any CAD tool |

---

## Next steps

1. **URDF export** from Fusion
2. **ROS 2 Jazzy** (WSL2 Ubuntu 24.04): view and move the arm in RViz
3. **Webots digital twin** (webots_ros2): the same arm, driven from ROS 2
4. **Physical build** with the shoulder upgrade, driven by the same ROS 2 code

---

*Part of my [Fusion CAD portfolio](../README.md) · Prithvi Mishra*
