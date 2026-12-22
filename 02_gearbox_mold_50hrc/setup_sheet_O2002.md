# Setup Sheet — `O2002` (4-Cavity Gearbox Injection Mold)

## General Information
* **Mold ID:** `MOLD-GH-004` (`600 x 600 x 650 mm` / `1900 kg`)
* **Material:** Hardened Hot-Work Tool Steel `1.2344` (`X40CrMoV5-1`, 50 HRC)
* **Operation:** OP10 — Roughing, semi-finishing, and fine finishing
* **Cavity Geometry:** `Ø90.000 mm` [`+0.015 / -0.000 mm`], Depth: `25.000 mm`

## Work Coordinate Systems
* `G54`: Cavity 1 | `G55`: Cavity 2 | `G56`: Cavity 3 | `G57`: Cavity 4
* **X0.0 / Y0.0:** Center of each respective cavity
* **Z0.0:** Top surface of mold block

## Tooling & Cutting Parameters

| Op | Tool | Description | Stock Allowance | Speed (`S`) | Feed (`F`) | Step-Down (`Q`) | Coolant | Offsets |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OP1 Roughing** | **`T02`** | Ø16.0 mm High-Feed Rougher, Z4, R1.5, TiAlN | `0.30 mm` R / `0.20 mm` Z | `6500 RPM` ($V_c = 326\text{ m/min}$) | `4200 mm/min` | `0.80 mm` | Dry air (`M07`) | `H02` = Laser preset<br>`D02` = `0.000 mm` |
| **OP2 Semi-Finish** | **`T03`** | Ø10.0 mm Bull-Nose Endmill, Z4, R1.0, AlCrN | `0.08 mm` | `11000 RPM` ($V_c = 345\text{ m/min}$) | `3200 mm/min` | `0.50 mm` | Dry air (`M07`) | `H03` = Laser preset<br>`D03` = `0.000 mm` |
| **OP3 Finish** | **`T04`** | Ø10.0 mm Ball-Nose Endmill, Z2, R5.0, TiAlN-HSM | `0.00 mm` ($R_a \le 0.4\ \mu\text{m}$) | `15000 RPM` | `2800 mm/min` | `0.15 mm` | Dry air (`M07`) | `H04` = Laser preset<br>`D04` = `0.000 mm` |

## Subprograms
* **`O9020`:** High-feed roughing cycle with helical entry and concentric spiral (`ae = 8.0 mm`).
* **`O9021`:** Semi-finishing cycle with tangential arc lead-in/lead-out (`G41 D03`).
* **`O9022`:** Helical fine finishing with bottom cleanup pass and spring pass (`G41 D04`).