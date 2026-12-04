# IR Proximity Sensor Board (LM358 + IR204A + Photodiode)

An infrared proximity sensing PCB designed in KiCad using an **IR204A** IR emitter, a **photodiode** receiver, and an **LM358** (`U1`) op-amp/comparator.

## Main Components & Circuit Overview
- **Comparator / Op-Amp IC:** `LM358` (`U1`) for signal conditioning and threshold comparison
- **Optical Sensing Pair:** **IR204A** IR LED (`D1`) and **photodiode** (`D2`) for proximity/reflected IR detection
- **Threshold & Passives:** Sensitivity/threshold adjustment potentiometer (`RV1`), decoupling capacitor (`C1`), resistors (`R1`–`R3`), and indicator/diode (`D3`)
- **Connectors & Output:** Power/interface connector (`J1`), header/interface pads (`J2`), and on-board buzzer/alert element

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill files generated in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
