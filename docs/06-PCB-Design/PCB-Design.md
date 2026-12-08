---
title: PCB Design
---

**Arya Padiyar | Team 102 | Board B: Cap / Lid Sensing | Rev 4 PCB, Rev 4A as built**

## Overview

This page shows the printed circuit board for Board B, laid out in KiCad from the [Rev 4 schematic](../04-Schematic/schematic.md). It is a 98 mm x 98 mm two-layer board. The images and PDF below show the board exactly as it was manufactured; the as-built rework is listed under [As built](#as-built).

![Board B PCB, top copper](BoardB_LidSensor_PCB_Top.png)
**Figure 1:** Top layer (F.Cu), as manufactured.

![Board B PCB, bottom copper](BoardB_LidSensor_PCB_Bottom.png)
**Figure 2:** Bottom layer (B.Cu), viewed from the top.

## Layout

I grouped the board the same way as the block diagram, so each signal path stays short:

- **Power (top left):** barrel jack J2 at the board edge, then fuse F1, reverse-polarity diode D1 and the L7805CV regulator U3, with its input and output capacitors right next to the pins. The 5 V rail reaches the Nano's VBUS through jumper JP1.
- **Analog chain (top right):** the photoresistor R18 and R19 divider feeds the MCP6004 (U2) gain stage, the R4/C7 low-pass filter and the buffer. The LM393 comparator (U5) and its threshold and hysteresis resistors sit beside it. Test points TP5 to TP9 are on every analog stage.
- **Curiosity Nano (middle):** the Nano runs across the board. Its top row faces the analog section (ADC_IN on RA0, CMP_OUT on RB0, 3.3 V on VTG). Its bottom row faces the connectors.
- **Connectors (bottom):** ribbon header J1 to the hub, the spare expansion headers J5 to J7, the status and heartbeat LEDs and the debug button.

## Design rules

| Rule | Value | Why |
|---|---|---|
| Copper layers | 2 (top and bottom) | |
| Board size | 98.1 mm x 98.1 mm | Under the 100 mm x 100 mm limit (measured in KiCad) |
| Minimum track / clearance | 0.381 mm (15 mil) | Peralta PCB Mill Specs |
| Signal tracks | 0.5 mm | |
| Power tracks (VIN, +5 V, +3.3 V, VBUS) | 1.05 mm | Board current is under 100 mA, far below the 500 mA limit that needs a trace-width calculation on 0.5 oz copper |
| Vias | 1.2 mm pad, 0.6 mm drill | Large enough to wire through by hand |
| Copper to board edge | 0.5 mm | |
| Ground planes | GND pour on top and bottom copper | Shielding and a low-impedance return path |
| Initials | "AP", 6 mm bold, on top copper | Assignment requirement |

In KiCad 10 the design passes the Design Rules Check with **0 violations, 0 unconnected items and 0 schematic parity errors**, and the schematic passes the Electrical Rules Check with 0 errors and 0 warnings.

## Footprints

Every footprint is in my custom `AP_Footprints` library and has my initials in its name. I made a new footprint for the Curiosity Nano, `AP_PIC18F57Q43_Curiosity_Nano_2x28_W15.24mm`: two 1x28 rows at 2.54 mm pitch, 0.6 in (15.24 mm) apart, with pin 1 and pin 56 at the USB end. The Nano plugs into two 1x28 female headers, so it can be removed for programming or replacement.

## Photos of the real board

![Bare Board B PCB before soldering](BoardB_Raw_PCB.jpg)
**Figure 3:** The bare Rev 4 PCB as it came back, before any parts were soldered. The silkscreen shows every reference designator, my initials ("AP") and "BOARD B TEAM 102 REV 4".

## As built

![Assembled Board B PCB](BoardB_Assembled.jpg)
**Figure 4:** The assembled Board B PCB, with my initials ("AP") in copper and "BOARD B TEAM 102 REV 4" on the silkscreen, powered from USB. Yellow is the heartbeat LED (D3), red is the lid LED (D4), and green is the 5 V power-good LED (D2).

![Back of the assembled Board B PCB](BoardB_Assembled_Back.jpg){ width="450" }
**Figure 5:** The back of the finished board after soldering and testing. The yellow ceramic capacitor is C4, fitted across the op-amp socket pins after its pad lifted, and the red wire is a rework jumper added during testing and integration (see the table below and the [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md) page).

The copper layout did not change after manufacturing. These parts were substituted or reworked during assembly, and the [schematic](../04-Schematic/schematic.md) (Rev 4A) and the KiCad project below were updated to match:

| Ref | Designed | As built |
|---|---|---|
| R19 | 3.9 kΩ | 4.3 kΩ |
| R10 | 51 kΩ | Two 100 kΩ in parallel (50 kΩ) |
| C1 | 0.33 µF | 1 µF |
| D1 | 1N5819 | Wire jumper across the D1 holes |
| F1 | TR5 fuse in socket | 5×20 mm fuse holder wired to the F1 pads (the holder does not fit the TR5 footprint) |
| C4 | 0.1 µF on its pads | 0.1 µF across U2 pin 4 and pin 11 (C4's left pad lifted during assembly) |

These lessons, and the other changes I would make in a second board, are on the [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md) page.

## Resources

- PDF of the top and bottom PCB layers: [*here*](BoardB_LidSensor_PCB_Layers.pdf)
- Zip of the KiCad project, updated to Rev 4A as built (schematic, PCB, `AP_Symbols` and `AP_Footprints` libraries): [*here*](AryaPadiyar_BoardB_PCB_Project.zip)
- Zip of the Gerber and drill files sent to Peralta: [*here*](AryaPadiyar102.zip)
