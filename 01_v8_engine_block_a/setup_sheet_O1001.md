# Setup Sheet — `O1001` (V8 Engine Block Cylinder Finishing)

## General Information
* **Part Number:** `V8-BLK-AL-001`
* **Material:** Cast Aluminum Alloy `AlSi10Mg` (~100 HB)
* **Operation:** OP20 — Semi-finish & finish of 8 cylinder bores (Banks A & B)
* **Target Bore:** `Ø92.000 mm` [`+0.015 / -0.000 mm`] (H6/H7 range)
* **Bore Depth:** `120.000 mm` from deck surface
* **Cylinder Spacing:** `100.000 mm` center-to-center (4 bores per bank, 90° V-angle)

## Work Coordinate System (`G54`)
* **X0.0:** First bore centerline (Bank A & B reference)
* **Y0.0:** Crankshaft axis centerline
* **Z0.0:** Block bottom deck / fixture datum
* **Bank A / B Tilted Deck Height:** `Z+140.0 mm` along tilted axis (`B+45°` / `B-45°`)

## Tooling & Cutting Parameters

| Tool | Description | Holder | Length / Stickout | Speed (`S`) | Feed (`F`) | Depth / Step | Coolant | Offsets |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`T01`** | Ø20.0 mm Solid Carbide Endmill, Z3, R1.0, DLC/uncoated | HSK-A63 Shrink-Fit (runout ≤ 0.003 mm) | LOC: 135 mm / Stickout: 150 mm | `14000 RPM` ($V_c = 880\text{ m/min}$) | `4800 mm/min` ($f_z = 0.114\text{ mm}$) | `ap = 1.500 mm/rev`, `ae = 0.250 mm` | 40 bar TSC emulsion (`M08`) | `H01` = Laser preset<br>`D01` = `0.000 mm` (wear only) |

## Subprogram `O9010` Arguments
`G65 P9010 X#112 Y0.0 Z#105 W#106 R#102 Q#104 F4800.0`
* `X` (`#24`): Bore center X
* `Y` (`#25`): Bore center Y
* `Z` (`#26`): Top Z surface (`140.000 mm`)
* `W` (`#23`): Final bottom Z (`20.000 mm`)
* `R` (`#18`): Tool center path radius (`36.000 mm`)
* `Q` (`#17`): Helical pitch per revolution (`1.500 mm`)
* `F` (`#9`): Helical feedrate (`4800.0 mm/min`)