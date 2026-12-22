# Setup Sheet — `O3003` (13-Station Progressive Lamination Die)

## General Information
* **Die Reference:** 13-Station Progressive Die (`380 x 650 x 1180 mm`, `2180 kg`, pitch accuracy `0.005 mm`)
* **Material:** Tool Steel / Die Holder Plate `1.2379` (`D2`)
* **Operation:** OP10 — HSM roughing of 16 stator slots (22.5° indexing) leaving `0.150 mm/side` uniform stock for Wire-EDM (`AGIEcut Vertex`, `< 0.002 mm`)
* **Final Depth:** `Z-4.000 mm` (through-opening prep)

## Work Coordinate System (`G54`)
* **X0.0 / Y0.0:** Center of lamination / stator pattern
* **Z0.0:** Top surface of die insert

## Slot Geometry
* **Inner Arc Center:** `X25.000 mm` | Finished width: `3.000 mm` (`R1.500 mm`) | Roughing tool center radius: `0.350 mm`
* **Outer Arc Center:** `X48.000 mm` | Finished width: `4.400 mm` (`R2.200 mm`) | Roughing tool center radius: `1.050 mm`

## Tooling & Cutting Parameters

| Op | Tool | Description | Speed (`S`) | Feed (`F`) | Depth / Step | Coolant | Offsets |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OP1 Pilot Drill** | **`T04`** | Ø2.0 mm Solid Carbide Twist Drill, TiAlN, 130°, TSC | `9500 RPM` ($V_c \approx 60\text{ m/min}$) | `420 mm/min` | `Z-5.000 mm`, `Q = 0.800 mm` (`G83`) | High-pressure emulsion (`M08`) | `H04` = Laser preset |
| **OP2 Slot Roughing** | **`T05`** | Ø2.0 mm Micro-Endmill, Z4, R0.1, AlTiN-HSM (HSK-A63, runout ≤ 0.002 mm) | `18000 RPM` ($V_c = 113\text{ m/min}$) | `1400 mm/min` | `Z-4.000 mm`, `Q = 0.400 mm` | High-pressure emulsion (`M08`) | `H05` = Laser preset<br>`D05` = `0.000 mm` |

## Subprogram `O9030` Highlights
`G65 P9030 Z-4.000 Q0.400 F1400.0`
* Uses analytical trigonometry (`#14 = sin(α)`, `#15 = SQRT[1 - sin²(α)]`) to calculate exact tangent transition points between the inner and outer arcs for smooth continuous HSM toolpaths, ending with a spring pass at `Z-4.000 mm`.