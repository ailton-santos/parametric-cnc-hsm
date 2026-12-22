# 5-Axis HSM CNC G-Code Portfolio (Fanuc Macro B)

![Controller](https://img.shields.io/badge/Controller-Fanuc_30i%2F31i--B5-blue)
![Machines](https://img.shields.io/badge/Machines-Hermle_C40_%7C_DMG_DMF180-informational)
![Code](https://img.shields.io/badge/Code-ISO_G--Code_%2F_Macro_B-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A curated portfolio of production-grade, parametric **ISO G-Code (Custom Macro B)** programs engineered for 5-axis High-Speed Machining (HSM) centers (**Hermle C40 / DMG DMF180**). Each program incorporates standardized safety headers, modular subroutines (`G65`), smooth tangential arc lead-ins/lead-outs, and strict wear-only cutter radius compensation.

> [!WARNING]
> **Critical Tool Offset Convention:** All toolpaths in this repository are programmed to the **tool center**. Enter **wear offset values only** (`0.000 mm`) into the `D` offset registers (`D01`–`D05`). Do **NOT** enter physical tool radius values. Always verify tool stickout, fixture clearances, and dry-run in a CNC simulator (e.g., Vericut, CIMCO Edit, NC Viewer) prior to physical machining.

---

## Programs Overview

| Program | Part / Application | Material | Kinematics / WCS | Key Macro & HSM Features | Setup Sheet |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **`O1001`** | V8 Engine Block (8x Cylinder Bores, Ø92 H6/H7) | Cast Aluminum `AlSi10Mg` (~100 HB) | 3+2 Axis (`B±45°`, `G68.2` + `G53.1`) | Helical interpolation, `G05.1 Q1` look-ahead, spring pass (`O9010`) | [View](01_v8_engine_block_al/setup_sheet_O1001.md) |
| **`O2002`** | 4-Cavity Gearbox Injection Mold (Ø90 mm) | Hardened Tool Steel `1.2344` (50 HRC) | 3-Axis HSM (Multi-WCS `G54`–`G57`) | High-feed concentric spiral, bull-nose semi-finish, ball-nose finish (`O9020`–`O9022`), dry air (`M07`) | [View](02_gearbox_mold_50hrc/setup_sheet_O2002.md) |
| **`O3003`** | 13-Station Progressive Die (16x Stator Slots) | Tool Steel `1.2379` / D2 (EDM prep, 0.15 mm stock) | 3-Axis HSM (`G68` rotation) | Peck pilot drilling (`G83`), analytical tangent-point calculation in Macro B (`O9030`) | [View](03_progressive_die_stator/setup_sheet_O3003.md) |

---

## Repository Structure

```text
hsm-5axis-gcode-portfolio/
├── README.md
├── LICENSE
├── .gitignore
├── 01_v8_engine_block_al/
│   ├── O1001_v8_block_hsm.nc
│   ├── setup_sheet_O1001.md
│   └── images/                      # Backplot / simulation screenshots
├── 02_gearbox_mold_50hrc/
│   ├── O2002_gearbox_mold_4cav.nc
│   ├── setup_sheet_O2002.md
│   └── images/
└── 03_progressive_die_stator/
    ├── O3003_stator_lamination_die.nc
    ├── setup_sheet_O3003.md
    └── images/
```

---

## Heidenhain iTNC 530i Controller Equivalents

For reference when porting these Fanuc ISO programs to Heidenhain iTNC 530i machines:

| Function | Fanuc 30i/31i-B5 | Heidenhain iTNC 530i |
| :--- | :--- | :--- |
| HSM Contour Tolerance / Look-Ahead | `G05.1 Q1` | `CYCL DEF 32.0 TOLERANCE` |
| 3+2 Tilted Working Plane | `G68.2` + `G53.1` | `PLANE SPATIAL` |
| 2D Coordinate Rotation | `G68 X0 Y0 R#100` | `CYCL DEF 10.0 ROTATION` |
| Tool Center Point Management | `G43.4` / `G49` | `M128` / `FUNCTION TCPM` |

---

## Author
**Ailton José dos Santos (Tom)**  
Engineering & Manufacturing Specialist | Automation, AI & CNC/HSM Programming