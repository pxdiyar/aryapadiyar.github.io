---
title: Power Budget
---

**Arya Padiyar | Team 102 | Board B: Cap / Lid Sensing | Rev 4** (power design unchanged since Rev 3)

## Overview

Board B runs from a 9 V, 1 A wall adapter. The power path is 9 V adapter → 500 mA fuse + 1N5819 reverse-polarity diode → STMicroelectronics L7805CV → 5 V on the Curiosity Nano's VBUS (through jumper JP1) → the Nano's on-board MIC5353 LDO → 3.3 V for the PIC and every analog part. The budget below uses the course power budget template and the absolute maximum (worst-case) current of each part, with a 25 % safety margin on each rail.

Downloads: [power budget spreadsheet (.xlsx)](BoardB_Power_Budget.xlsx) · [PDF](BoardB_Power_Budget.pdf)

## Summary

| Rail | Source | Max available | Worst-case required (incl. 25 % margin) | Remaining |
|---|---|---|---|---|
| +3.3 V | MIC5353 LDO on the Curiosity Nano | 500 mA | 454.8 mA | 45.2 mA |
| +5 V | L7805CV | 1500 mA | 628.8 mA | 871.3 mA |
| +9 V input | Adafruit #63 wall adapter | 1000 mA | 628.8 mA | 371.3 mA |

### +3.3 V rail loads

| Component | Part number | Qty | Max current (mA) | Total (mA) |
|---|---|---|---|---|
| Microcontroller (max current into VDD) | PIC18F57Q43 | 1 | 350 | 350 |
| Quad op-amp (gain, VREF buffer, ADC buffer) | MCP6004-I/P | 1 | 0.68 | 0.68 |
| Dual comparator | LM393P | 1 | 2.5 | 2.5 |
| Photoresistor divider, bright light | CdS LDR + 3.9 kΩ | 1 | 0.83 | 0.83 |
| Heartbeat + lid status LEDs (330 Ω) | D3, D4 | 2 | 4 | 8 |
| Pull-ups and bias dividers | R6, R8–R11, R13, R15–R17 | 1 | 1.8 | 1.8 |
| **Subtotal / with 25 % margin** | | | | **363.8 / 454.8** |

### +5 V rail loads

| Component | Part number | Qty | Max current (mA) | Total (mA) |
|---|---|---|---|---|
| Curiosity Nano through VBUS (limited by its 500 mA LDO) | DM164150 | 1 | 500 | 500 |
| Power-good LED + 1 kΩ | D2, R1 | 1 | 3 | 3 |
| **Subtotal / with 25 % margin** | | | | **503 / 628.8** |

## Budget pages

![Power budget page 1](budget-1.png)
![Power budget page 2](budget-2.png)
![Power budget page 3](budget-3.png)

## What the power budget showed

- **Every rail has margin, even in the worst case.** The tightest is the 3.3 V rail, where the PIC's 350 mA absolute maximum dominates. Even with that and a 25 % margin, the load stays under the Nano's 500 mA LDO. In normal operation the PIC draws a few milliamps, so the real margin is much larger.
- **The 9 V, 1 A adapter is more than enough.** The worst-case draw is about 630 mA. The expected draw is roughly 15–30 mA (PIC, op-amp, comparator, two LEDs).
- **The L7805 needs no heatsink in normal use.** At the expected load it dissipates about (9 − 5) × 0.03 ≈ 0.12 W. Only at the theoretical worst case (≈ 630 mA) would it reach ≈ 2.5 W and need a heatsink, which the TO-220 package allows if it is ever needed.
- **Changing to the photoresistor cut the sensor current.** The LDR divider draws at most 0.83 mA (bright light) and about 0.07 mA with the cap closed.
- **VBUS feed (External Design Review feedback):** the teaching team pointed out that VBUS is normally the USB 5 V output from the computer and asked where the 3.3 V comes from. The 3.3 V comes from the Nano's on-board MIC5353 regulator, which the board feeds with 5 V into VBUS through JP1. See [Component Selection, Section 5](../02-Component-Selection/Component-Selection.md#5-33-v-supply-for-the-pic-and-the-analog-section) for the options compared. JP1 must be removed whenever the Nano's USB cable is plugged in so the L7805 and the PC's USB port are never tied together. A diode on the regulator output would remove that risk; it is on the [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md) list.

## How I used the power budget

I built the budget before ordering parts, rail by rail, starting from the loads and working back to the source:

1. **List every load on each rail** from the schematic, and take its worst-case (absolute maximum) current from its datasheet rather than the typical value, so the result is a guaranteed upper bound.
2. **Add a 25 % margin** to each rail's total to cover tolerances and parts added later.
3. **Compare each rail's total with what its source can supply.** The 3.3 V loads are checked against the Nano's 500 mA LDO, the 5 V loads (including everything the Nano draws) against the L7805's 1.5 A, and the 5 V total against the 9 V adapter's 1 A.
4. **Check heat in the linear regulator** with P = (V<sub>in</sub> − V<sub>out</sub>) × I, at both the expected and the worst-case current.

**Conclusions I drew from it:**

- The design is safe to build as drawn: no rail is over budget even in the worst case, so no regulator or adapter needs to change.
- The 9 V adapter was the right choice over 12 V. With the same load, 12 V would make the L7805 dissipate 75 % more heat for no benefit.
- No heatsink is needed on the L7805 at the real operating current (about 0.12 W). The TO-220 package leaves room to add one if a future board draws much more.
- The worst-case 3.3 V number is dominated by the PIC's absolute maximum rating, not by Board B's own circuits. The sensor, op-amp, comparator and LEDs together draw under 15 mA, so the analog section could run from a small separate 3.3 V LDO in a future version without any power concern.
- The switch from the Hall-effect sensor to the photoresistor did not change the budget in any meaningful way (the divider draws at most 0.83 mA).

> **Final build note:** the as-built board replaced D1 (1N5819) with a wire jumper and uses a 5×20 mm fuse holder (see the [schematic](../04-Schematic/schematic.md), Rev 4A). Neither change affects the current budget; removing D1 actually removes its 0.3–0.4 V drop.
