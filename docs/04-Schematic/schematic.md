---
title: Schematics
---

**Arya Padiyar | Team 102 | Board B: Cap / Lid Sensing | Rev 4A (as built)**

## Overview

![Board B subsystem schematic](BoardB_LidSensor_Schematic.png)
**Figure 1:** Board B (Cap / Lid Sensing) subsystem schematic, Rev 4A. It matches the assembled Rev 4 PCB, and the as-built changes are listed in the notes at the bottom left of the sheet.

Board B detects when the pill bottle cap is opened. A photoresistor sits under the cap: with the cap closed it is dark, and when the cap opens light reaches it, its resistance drops and the divider voltage rises. The signal is amplified, filtered and read by the PIC's ADC, and an LM393 comparator also gives a clean open/closed signal. The board reports to the hub over the team's 8-pin ribbon cable.

> **Rev 3 (Oct 27):** the DRV5055 Hall-effect sensor and cap magnet were replaced by a photoresistor (R18) and a 3.9 kΩ divider resistor (R19), as recommended by the teaching team. The gain, reference and comparator-threshold resistors were re-calculated for the new signal range. Everything else is unchanged from Rev 2.

> **Rev 4 (Nov 9):** updated for the PCB layout. Every part now uses a footprint from my `AP_Footprints` library, including a new custom footprint for the Curiosity Nano (`AP_PIC18F57Q43_Curiosity_Nano_2x28_W15.24mm`: two 1x28 headers, rows 0.6 in apart). The circuit and part values are unchanged from Rev 3.

> **Rev 4A (Nov 25), as built:** while assembling and testing the Rev 4 PCB for Subsystem Hardware Verification, a few parts were substituted or reworked. The schematic values now match the board on my bench:
>
> | Ref | Designed | As built | Effect |
> |---|---|---|---|
> | R19 | 3.9 kΩ | 4.3 kΩ (lab stock) | Still close to the 4.1 kΩ optimum; divider levels change by under 5 % |
> | R10 | 51 kΩ | Two 100 kΩ in parallel (50 kΩ) | Comparator threshold 0.55 V instead of 0.54 V |
> | C1 | 0.33 µF | 1 µF | Larger regulator input capacitor; no 0.33 µF in stock |
> | D1 | 1N5819 | Wire jumper | No 1N5819 available; reverse-polarity protection removed (the adapter plug is keyed) |
> | F1 | TR5 fuse in socket | 500 mA 5×20 mm fuse in a holder wired to the F1 pads | The 5×20 holder does not fit the TR5 footprint |
> | C4 | 0.1 µF on its pads | 0.1 µF across U2 pin 4 (VDD) and pin 11 (VSS) | C4's left pad lifted during assembly; same connection, moved to the op-amp socket pins |
>
> Resistors, capacitors and LEDs are through-hole parts with their leads formed onto the 0805 pads. The connections are unchanged from Rev 4, so the PCB layout itself did not change.

---

## Power

| Item | Part | Notes |
|---|---|---|
| Input | Same Sky PJ-102AH barrel jack (J2) | 9 V wall adapter (Adafruit #63); accepts 9–12 V |
| Fuse | 500 mA fuse (F1) | As built: 5×20 mm fuse in a holder wired to the F1 pads |
| Reverse protection | 1N5819 Schottky (D1) | As built: replaced by a wire jumper |
| Regulator | STMicroelectronics L7805CV, TO-220 (U3) | 0.33 µF in (1 µF as built), 0.1 µF + 10 µF out, per datasheet |
| 5 V → Nano | Jumper JP1 to VBUS | Remove JP1 when the Nano's USB cable is plugged in |
| 3.3 V rail | Curiosity Nano VTG | Powers all analog parts, so no signal can exceed the PIC's pin limits |

Load is under 100 mA, so the L7805 dissipates at most (12 − 5) × 0.1 = 0.7 W and needs no heatsink.

## Amplified analog sensor

| Stage | Parts | Design |
|---|---|---|
| Sensor | CdS photoresistor R18 (custom symbol `LDR_AP`, footprint `AP_R_LDR_5.0x4.1mm_P3mm`) + R19 to GND (3.9 kΩ designed, 4.3 kΩ as built) | V = 3.3 × R19 / (R18 + R19): 0.26 V cap closed (46.3 kΩ dark), 0.86 V low light (11.07 kΩ), 2.37 V room light (1.54 kΩ). With 4.3 kΩ: 0.28 V, 0.92 V and 2.43 V |
| R19 choice | Geometric mean of the lab readings | √(11.07k × 1.54k) ≈ 4.1 kΩ → 3.9 kΩ standard value, maximizes the swing between low and room light |
| Reference | R8 = 120 kΩ / R9 = 10 kΩ divider, buffered by MCP6004 channel C | VREF = 3.3 × 10k / 130k ≈ 0.25 V, set to the cap-closed level |
| Gain | MCP6004 channel A, non-inverting about VREF | G = 1 + R3/R2 = 1 + 3.3k/10k ≈ 1.33, so ADC sees ≈ 0.26 V closed, 1.06 V low light, 3.07 V room light |
| Low-pass filter | R4 = 10 kΩ, C7 = 1 µF | fc = 1 / (2π·R·C) ≈ 15.9 Hz |
| Buffer | MCP6004 channel B, unity gain | Low-impedance drive into ADC pin RA0 |
| Isolation | JP2 (sensor), JP3 (ADC) | Lets each stage be tested on its own |

The photoresistor can sit on the board or next to the cap through header J4 (pin 1 = 3.3 V, pin 2 = LDR_OUT); R19 stays on the board.

## Lid comparator

| Item | Value |
|---|---|
| Part | TI LM393P (U5) |
| Input | Raw divider output (LDR_OUT) vs. a 0.54 V threshold (R10 51k / R11 10k), inside the LM393's 0–1.8 V input range on 3.3 V. As built, R10 is two 100k in parallel (50k), giving 0.55 V |
| Hysteresis | R14 10k / R12 470k ≈ 69 mV |
| Output | Open collector, 10k pull-up to 3.3 V, to RB0 |
| Logic | RB0 = 1 when the cap is open |

## Pin table (PIC18F57Q43 Curiosity Nano)

| MCU pin | Mode | Direction | Connected to | Signal | Ribbon J1 pin |
|---|---|---|---|---|---|
| RA0 | ADC | In | Buffered, filtered light level | ADC_IN | — |
| RB0 | Digital | In | LM393 output | CMP_OUT (cap open/closed) | — |
| RC5 | Digital | Out | Lid status LED (D4) | LED_LID | — |
| RF2 | Digital | Out | Heartbeat debug LED (D3) | LED_DBG | — |
| RD3 | Digital | In | Debug button SW1, 10k pull-up | BTN_DBG | — |
| RD0 | Digital | In | Hub | DOSE_READY | 1 |
| RD1 | Digital | Out | Hub | LID_OPEN | 2 |
| RD2 | Digital | Out | Hub | LID_FAULT | 3 |
| RC3 | UART1 RX | In | Hub | UART_RX | 4 |
| RD4 | Digital | Out | Hub | HEARTBEAT_B | 5 |
| RC2 | UART1 TX | Out | Hub | UART_TX | 7 |
| GND | — | — | Hub | GND | 8 |

Ribbon pin 6 is spare. Unused Nano pins are broken out to expansion headers J5 (GPIO), J6 (analog) and J7 (I²C/SPI/UART3).

## Debug and test features

- Heartbeat LED (D3, yellow) and lid status LED (D4, red), 330 Ω each: (3.3 − 2.0) / 330 ≈ 4 mA
- Push button SW1 with 10k pull-up and 0.1 µF debounce capacitor
- Test points TP1–TP9 on every power rail and every analog stage
- Jumpers JP1–JP3 for isolating sections during debugging
- Power expansion header J3 (VIN, 5 V, 3.3 V, GND)
- 0.1 µF bypass capacitor on every power pin
- Unused op-amp (U2D) and comparator (U5B) inputs tied off through 10k pull-up/pull-down resistors
- Every capacitor lists a working voltage (≥25% margin) and every resistor a power rating (1/8 W, ≥50% margin)

Rev 4 passes ERC in KiCad 10 with 0 errors and 0 warnings, and the PCB matches it with 0 schematic-parity errors in DRC. Rev 3 only changed the sensor parts and resistor values (U4 → R18/R19, HALL_OUT → LDR_OUT); Rev 4 only adds footprints, so the circuit is unchanged.

## How the schematic meets the product requirements

| User need / requirement | Circuit that meets it |
|---|---|
| Know when the cap is opened | R18/R19 divider → LM393 comparator (with ≈ 69 mV hysteresis) → RB0 → LID_OPEN on ribbon pin 2 |
| Analog signal chain into the ADC | R18/R19 → U2A gain about VREF → R4/C7 15.9 Hz low-pass → U2B buffer → RA0 |
| Detect a problem (sensor unplugged, sensor stuck, comparator and ADC disagree) | Firmware compares the ADC level with the comparator state and checks for a reading at 0 V or the 3.3 V rail, then drives LID_FAULT on pin 3 |
| Work with the rest of the dispenser | 8-pin ribbon J1: DOSE_READY in, LID_OPEN / LID_FAULT / HEARTBEAT_B out, UART1 both ways |
| Safe, reliable power | 9 V adapter → 500 mA fuse → 1N5819 → L7805CV → 5 V VBUS (JP1); all analog on the Nano's 3.3 V rail |
| Easy to test and debug | TP1–TP9 on every rail and analog stage, JP1–JP3 isolation jumpers, heartbeat LED, debug button, expansion headers J3, J5–J7 |

## Resources

- High-resolution PDF of the Rev 4A (as built) schematic: [*here*](BoardB_LidSensor_Schematic.pdf)
- Zip of the KiCad ECAD project (schematic, PCB and the custom `AP_Symbols` and `AP_Footprints` libraries), Rev 4A as built: [*here*](../06-PCB-Design/AryaPadiyar_BoardB_PCB_Project.zip)

Improvements for a second version of this schematic are on the [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md) page.
