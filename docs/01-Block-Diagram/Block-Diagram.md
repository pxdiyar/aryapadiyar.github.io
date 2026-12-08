---
title: Block Diagram
tags:
- block diagram
- Board B
---

## Overview

**Arya Padiyar — Team 102: Automatic Pill Dispenser**
**Subsystem: Board B — Cap / Lid Sensing (Rev 3, unchanged in Rev 4 and the final build)**

This block diagram shows how my subsystem, Board B, is laid out and how it connects to the team's hub board.

- **Power levels:** A 9V wall adapter enters through a DC barrel jack, then a 500 mA fuse and a 1N5819 reverse-polarity diode. An L7805CV linear regulator steps it down to 5V, which feeds the PIC18F57Q43 Curiosity Nano's VBUS through jumper JP1. The Nano's on-board LDO supplies 3.3V (VTG) to the sensor, op-amp, comparator and all logic, so no signal can go above the PIC's 3.3V pin limit.
- **Sensor:** A photoresistor (the same light-dependent resistor from our Resistive Sensor Lab) sits under the bottle cap in a voltage divider with R19 = 3.9 kΩ. With the cap closed the sensor is dark (high resistance, low voltage). When the cap opens, light reaches it and the divider voltage rises.
- **Signal chain:** The divider output goes two ways. One path runs through an MCP6004 non-inverting amplifier, a low-pass filter (fc ≈ 15.9 Hz) and a unity-gain buffer into the ADC on RA0, so I can read the actual light level. The other path goes to an LM393 comparator, which gives a clean open/closed digital signal on RB0.
- **Outputs and debug:** A red lid status LED on RC5, a yellow heartbeat LED on RF2, a debug push button on RD3, and a green power-good LED on the 5V rail.
- **Team connections:** Board B connects to the hub (J2) through 8-pin ribbon connector J1. I use pins 1–5 and 7 for signals, pin 8 for GND, and pin 6 is spare.

## Block Diagram

![Board B Block Diagram](individual-block-diagram.png)

**Figure 1:** Board B block diagram. It shows the design as drawn; on the final board the reverse-polarity diode in the input-protection block is a wire jumper because no 1N5819 was in stock (see the [schematic](../04-Schematic/schematic.md), Rev 4A).

Source files: [block diagram source (.drawio + .svg)](block-diagram-source.zip). Related pages: [Component Selection](../02-Component-Selection/Component-Selection.md) · [Schematic](../04-Schematic/schematic.md) · [Power Budget](../05-Power-Budget/Power-Budget.md)

## What changed since the last version

| Change | Why |
|---|---|
| Replaced the linear Hall-effect sensor (DRV5055) and cap magnet with a photoresistor + 3.9 kΩ (R19) voltage divider | Recommended by the teaching team (Zane Reynolds and Dr. Nichols, Oct 21). It still meets the analog-sensor requirement and works the same way (analog value → ADC + comparator), but it doesn't need a magnet mounted in the cap. It also reuses a circuit we already built and characterized in the light lab. |
| Added the MCP6004 signal-conditioning block (amplifier, low-pass filter, buffer) | The schematic already had this stage; the diagram now matches it. |
| Added input protection (fuse + reverse diode) and JP1 to VBUS | Matches the schematic's power section. |
| Added UART_RX (pin 4) and UART_TX (pin 7) to J1, the heartbeat LED, the debug button and the power-good LED | Matches the team pinout and the debug features in the schematic. |
| Removed the power arrows | Power is shown by the dashed supply-domain boxes, as the block diagram checklist requires. |

## Response to External Design Review feedback

| Feedback | Response |
|---|---|
| "Where is your 3.3V coming from? You only have a 5V reg." | The 3.3 V block is the Curiosity Nano's on-board regulator (MIC5353 LDO, 500 mA). The L7805 makes 5 V, the Nano turns it into 3.3 V on its VTG pin, and VTG powers the PIC, the photoresistor divider, the MCP6004 and the LM393. This is now explained in [Component Selection, Section 5](../02-Component-Selection/Component-Selection.md#5-33-v-supply-for-the-pic-and-the-analog-section). |
| "You have a 3.3V voltage regulator in your block diagram, which is missing in the component selection." | Added as Section 5 of Component Selection, with three options compared and the reason for the choice. |
| "VTG should be receiving 5V (not VBUS) … VBUS is output from your computer." | The board was built feeding 5 V into VBUS through jumper JP1, so the Nano's own regulator makes the 3.3 V. JP1 is removed whenever the USB cable is plugged in, so the L7805 and the computer's USB 5 V are never connected together. Putting 5 V on VTG would run the PIC and every analog part at 5 V, which would push signals above the team's 3.3 V bus and require redesigning the sensor, gain and threshold resistors. The better fix, planned for [Hardware V2.0](../08-Hardware-V2/Hardware-V2.md), is a separate 3.3 V LDO on Board B driving VTG, so nothing is fed into VBUS. |
| "Double check that your PIC can fully operate at 3.3V." | It can: the PIC18F57Q43 is rated from 1.8 V to 5.5 V, and the final board runs at 3.3 V. |

## How I structured the diagram

I grouped every block by the supply rail it runs on (9V, 5V, 3.3V dashed boxes) so the power path reads left to right: wall adapter → protection → regulator → Nano. The sensing path then reads left to right along the top (light → divider → conditioning → MCU), and everything that leaves the board goes straight down to J1, so each ribbon pin lines up with the MCU pin that drives it. Arrows always point at the receiving block, which makes the direction of each team signal obvious during review.

## How it meets the product requirements

- **Detect when the cap is opened:** the divider voltage rises sharply when light reaches the sensor. From my light-lab measurements (46.3 kΩ covered, 11.07 kΩ low light, 1.54 kΩ room light), the divider gives about 0.26 V with the cap closed and 0.86–2.37 V with the cap open on the 3.3 V rail.
- **Analog signal chain:** RA0 reads the conditioned light level, so firmware can set the open/closed threshold and flag LID_FAULT when the reading is outside the expected range (about 0 V for a disconnected sensor, or stuck at the 3.3 V rail).
- **Reliable digital state:** the LM393 with hysteresis gives the hub a clean LID_OPEN signal without chatter at the threshold.
- **Safe logic levels:** every analog part runs from 3.3 V, so nothing can exceed the PIC's pin limits.

## How each block meets the team's product requirements

The team's product requirements for the dispenser come down to: know whether the user actually opened the bottle when a dose was due, report problems instead of failing silently, run reliably every day from wall power, be safe to handle and service, and work as one system with the hub over the shared ribbon cable. This table shows what each block on the diagram does toward those requirements.

| Block | What it does | Product requirement it supports |
|---|---|---|
| Ambient light → photoresistor + R19 divider | Turns "cap open / closed" into a voltage (≈ 0.26 V closed, 0.86–2.37 V open) | Know when the user opens the bottle to take a dose |
| MCP6004 amplifier (gain about VREF) | Stretches the small closed/open difference across more of the ADC range | Reliable detection of the cap state; meets the analog signal-chain requirement |
| Low-pass filter (15.9 Hz) | Removes light flicker and electrical noise before the ADC | Reliable detection, no false "open" readings |
| Unity-gain buffer → RA0 (ADC) | Drives the ADC pin with low impedance so the reading is accurate | Lets firmware measure the light level and detect sensor faults |
| LM393 comparator with hysteresis → RB0 | Gives a clean open/closed signal that does not chatter at the threshold | Reliable cap state; independent second check for LID_FAULT |
| PIC18F57Q43 Curiosity Nano | Compares the ADC and comparator, decides open/closed and fault, drives the LEDs and the hub signals | Report the cap state and any fault to the hub |
| Lid status LED (RC5) | On while the cap is open, blinks when a dose is due, strobes on a fault | Prompt the user and show problems without a computer |
| Heartbeat LED (RF2) and HEARTBEAT_B | 1 Hz blink on the board and to the hub | Hub can tell Board B is alive and raise an alert if it stops |
| Debug button (RD3) | Re-sends the current status to the hub | Testing and servicing |
| J1 ribbon connector (DOSE_READY, LID_OPEN, LID_FAULT, HEARTBEAT_B, UART) | Carries every Board B signal to and from the hub on the team pinout | Work as one system with the hub and the other boards |
| 9 V barrel jack + wall adapter | Continuous power from an outlet | Run every day without batteries running out |
| Fuse (and reverse-polarity protection) | Limits current if something shorts | Safe to use and handle |
| L7805CV 5 V regulator → Nano VBUS (JP1) | Steady 5 V from the 9 V adapter | Reliable power for the whole board |
| Nano 3.3 V (VTG) rail for all analog parts | Keeps every signal at or below the PIC's 3.3 V pin limit | Safe logic levels, no damage to the microcontroller |
| Power-good LED | Shows the 5 V rail is up | Quick check during setup and servicing |

## Connector J1 → Hub J2

| J1 Pin | Signal | Direction | MCU Pin | Type |
|---|---|---|---|---|
| 1 | DOSE_READY | Hub → Board B | RD0 (DI) | Digital - Parallel (3.3V, 1 pin) |
| 2 | LID_OPEN | Board B → Hub | RD1 (DO) | Digital - Parallel (3.3V, 1 pin) |
| 3 | LID_FAULT | Board B → Hub | RD2 (DO) | Digital - Parallel (3.3V, 1 pin) |
| 4 | UART_RX | Hub → Board B | RC3 (UART1 RX) | Serial - UART (3.3V, 1 pin) |
| 5 | HEARTBEAT_B | Board B → Hub | RD4 (DO) | Digital - Parallel (3.3V, 1 pin) |
| 6 | — | Spare (analog) | — | — |
| 7 | UART_TX | Board B → Hub | RC2 (UART1 TX) | Serial - UART (3.3V, 1 pin) |
| 8 | GND | — | GND | — |

## Major Components

| Function | Manufacturer | Part Number | Supply |
|---|---|---|---|
| Microcontroller | Microchip | PIC18F57Q43 Curiosity Nano (DM164150) | 5V in / 3.3V logic |
| Photoresistor (light sensor) | Advanced Photonix (equivalent) | CdS LDR, PDV-P8001 type, with R19 = 3.9 kΩ | 3.3V |
| Op-amp (amp, filter, buffer) | Microchip | MCP6004 | 3.3V |
| Voltage comparator | Texas Instruments | LM393P | 3.3V |
| 5V linear regulator | STMicroelectronics | L7805CV | 9V in / 5V out |
| Reverse-polarity diode | — | 1N5819 Schottky | 9V |
| Input fuse | — | 500 mA slow-blow, TR5 socket | 9V |
| DC barrel jack | Same Sky | PJ-102AH | 9V |
