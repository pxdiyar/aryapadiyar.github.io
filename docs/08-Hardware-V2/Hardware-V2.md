---
title: Hardware V2.0
---

**Arya Padiyar | Team 102 | Board B: Cap / Lid Sensing**

## Overview

Board B works: it detects the cap opening, reports LID_OPEN, LID_FAULT and a heartbeat to the hub, and talks to the hub over UART. Building, testing and integrating the Rev 4 PCB still showed several things I would change in a second version. This page lists them in order of importance, with the reason for each and what I would do in Version 2.0. The current schematic (Rev 4A, as built) is shown below for reference.

![Board B Rev 4A schematic](../04-Schematic/BoardB_LidSensor_Schematic.png)
**Figure 1:** Board B schematic, Rev 4A (as built). The changes below refer to the reference designators on this sheet.

## What I would change, and why

### 1. Use through-hole footprints for the passives and LEDs

All resistors, capacitors and LEDs were drawn with 0805 surface-mount footprints, but the parts stocked in Peralta are through-hole. I had to bend the leads onto the 0805 pads, which made the joints weak: C4's left pad lifted during assembly, and I had to move C4 to the op-amp socket pins (U2 pin 4 to pin 11). In V2.0 every passive and LED would use a through-hole footprint (0.3 in or 0.4 in pitch resistors, 2.5 mm or 5 mm capacitors, 3 mm LEDs) that matches the parts actually available. This makes the board easier to assemble and much more reliable.

### 2. Match the fuse holder footprint to the real part

F1 was drawn as a TR5 fuse in a socket, but only 5×20 mm fuses and holders were available. The holder does not fit the TR5 footprint, so it is wired to the F1 pads. In V2.0 F1 would use a 5×20 mm PCB fuse-holder footprint so the fuse mounts properly.

### 3. Put reverse-polarity protection back, as a part that is in stock

No 1N5819 was available, so D1 is a wire jumper and the board has no reverse-polarity protection. The adapter plug is keyed, but a different 9 V adapter with the opposite polarity would damage the regulator and the Nano. In V2.0 I would use a diode that Peralta stocks (1N4001 or 1N4007; the extra 0.4 V drop still leaves the L7805 more than its 2 V dropout from a 9 V input) or a P-channel MOSFET for lower loss.

### 4. Stop feeding 5 V into VBUS

The L7805 feeds the Curiosity Nano's VBUS pin through jumper JP1, and the Nano's on-board regulator makes the 3.3 V on VTG. The teaching team flagged this at the External Design Review: VBUS is normally the USB 5 V output from the computer, and JP1 has to be removed whenever the USB cable is plugged in, or the regulator and the PC's USB port are tied together. In V2.0 I would add my own 3.3 V LDO (MCP1700-3302E) fed from the L7805's 5 V and drive VTG from it, with the Nano's on-board regulator turned off, so nothing is fed into VBUS and USB can stay connected for programming and debugging. This is Option 2 in [Component Selection, Section 5](../02-Component-Selection/Component-Selection.md#5-33-v-supply-for-the-pic-and-the-analog-section).

### 5. Make the 3.3 V feed to the analog section more robust

Every analog part (photoresistor divider, MCP6004, LM393) runs from the Nano's 3.3 V (VTG) pin, so a single header connection carries the whole analog supply. During integration this feed was open on my board, and I had to power the photoresistor from a Nano GPIO pin and bypass the op-amp stage until it was repaired. With the Board B 3.3 V LDO from item 4, the rail would be generated on Board B itself, with its own test point and power-good LED, so a bad Nano header connection cannot take the sensor down.

### 6. Add a pull-down on DOSE_READY

DOSE_READY (J1 pin 1) is an input from the hub with no pull resistor. When the ribbon is unplugged it floats and can read high, which made D4 blink as if a dose were due. The PIC18F57Q43 has internal weak pull-ups but no pull-downs, so this needs a 10 kΩ resistor to GND on the board. The same applies to any other input that comes over the ribbon.

### 7. Fix the debug button footprint

SW1 reads as permanently pressed on my board, most likely because the 6 mm button is rotated 90° on its footprint (two of its pins are internally connected). The firmware works around it by ignoring a button that is held for more than 3 s. In V2.0 I would mark pin 1 and the internally connected pin pairs clearly on the silkscreen, or use a 2-pin tactile switch that cannot be fitted the wrong way.

### 8. Use the parts and values that are actually in stock

R19 (3.9 kΩ) and R10 (51 kΩ) were not in stock, so the board uses 4.3 kΩ and two 100 kΩ in parallel. C1 is 1 µF instead of 0.33 µF. They all work, but V2.0 would be designed around stock values from the start so the board can be built straight from the schematic.

### 9. Improve the sensor itself

The photoresistor cannot tell an open cap from a closed one in a dark room, and its resistance varies a lot from part to part. V2.0 would add a small LED inside the bottle neck, switched by a PIC pin, so the sensor sees light reflected from the cap (closed) or no reflection (open) whatever the room light is. Moving the photoresistor to the J4 header on a short cable would also let it sit right under the cap instead of on the board.

## Summary

| Priority | V2.0 change | Problem it fixes |
|---|---|---|
| 1 | Through-hole footprints for passives and LEDs | Weak joints, lifted C4 pad |
| 2 | 5×20 mm fuse-holder footprint | Fuse holder wired to pads |
| 3 | Stocked reverse-polarity diode (1N4001) or P-MOSFET | No reverse-polarity protection |
| 4 | Board B 3.3 V LDO driving VTG, nothing into VBUS | 5 V fed into VBUS; JP1 must be removed for USB (design review feedback) |
| 5 | 3.3 V rail generated on Board B with test point and LED | Analog supply depends on one Nano pin |
| 6 | 10 kΩ pull-down on DOSE_READY | Input floats with the ribbon unplugged |
| 7 | Clear SW1 orientation or 2-pin switch | Button stuck "pressed" |
| 8 | Design around stocked values | Substituted resistors and capacitors |
| 9 | LED inside the bottle neck | Fails in a dark room |
