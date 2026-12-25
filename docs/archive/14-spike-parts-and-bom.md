# Printed parts and BOM: first 14-spike construction

> **OUTDATED.** This describes the first 14-spike construction, with an LED ball, light funnels and glued snap rings. The [current design](../design.md) also has 14 spikes but is built differently. Do not print or buy parts from this list. The [configurator](../../configurator/index.html) generates the current list.

56 cm hanging star with 14 detachable spikes and one addressable LED per spike (two at the top).

| Item | Value |
|---|---|
| Shape | 14 spikes: 12 pentagonal, 2 hexagonal |
| Diameter | 56 cm |
| Frame (core) | about 15 cm |
| Spike length | about 20.5 cm |
| Material | PETG, white (proposed) |
| Controller | D1 Mini inside the LED ball, WLED |
| Power | 5 V USB |

## Printed parts

| ID | Part | Qty | Function | Print mode |
|---|---|---|---|---|
| P1 | Pentagonal spike | 12 | Visible shell, about 20.5 cm | Vase |
| P2 | Hexagonal spike, bottom | 1 | Visible shell | Vase |
| P3 | Hexagonal spike, top, cut at 13 cm | 1 | Sits under the tube tip | Vase |
| P4 | Snap ring, pentagonal | 12 | Glued in P1, clicks on the frame | Normal |
| P5 | Snap ring, hexagonal | 2 | Glued in P2 and P3 | Normal |
| P6 | Frame half, upper | 1 | Carries spikes and tube | Normal |
| P7 | Frame half, lower | 1 | Carries spikes | Normal |
| P8 | LED ball half, about 8 cm ball | 2 | Holds strip pieces and D1 Mini | Normal |
| P9 | Light funnel, pentagonal | 12 | Stops colours mixing | Normal, 1.6 mm wall |
| P10 | Light funnel, hexagonal | 2 | Same, top and bottom | Normal, 1.6 mm wall |
| P11 | Tube with tip, 10 mm outside, 5 mm inside, about 23 cm | 1 | Carries the weight and the wires | Normal, vertical |
| P12 | U-clip | 1 | Locks the tube in the frame | Normal, flat |

## Bought parts

| ID | Item | Qty | Note |
|---|---|---|---|
| B1 | WS2812B-type LED strip, 30 LED/m | 15 pieces (about 50 cm) | One per spike, two at the top |
| B2 | D1 Mini ESP8266 | 1 | Enough for 14 separate effects: WLED documents 16 segments on ESP8266 |
| B3 | Resistor 330 ohm | 1 | In series with data, pin D4 |
| B4 | Capacitor 1000 uF, 6.3 V or more | 1 | Across 5 V and GND |
| B5 | Wire 22 AWG, red and black | length to the socket | Power through the tube |
| B6 | Thin wire 26 AWG | about 2 m | Data links between LEDs |
| B7 | USB power supply 5 V, 2 A, and USB plug | 1 | Plug soldered after threading the tube |
| B8 | M3 screws and nuts | 3 each | Join the frame halves; length set in CAD |
| B9 | Hanging cord and ceiling hook | 1 each | Rated well above 1 kg |
| B10 | Glue (superglue or PETG-compatible) | 1 | Rings into spikes |
| B11 | PETG filament, 1.75 mm assumed | 1 kg spool | Spikes alone about 340 g |

15 LEDs at full white draw about 0.9 A, plus the controller.

## Print settings

| Setting | Spikes | Other parts |
|---|---|---|
| Line width | 0.6 mm (assumed nozzle) | 0.6 mm |
| Walls | 1 (vase) | set per part in CAD |
| Supports | none | none intended, unchecked |

The 14 spikes take roughly 8 hours, estimated at 10 mm3/s. Other parts were not estimated.

## Assembly order

1. Glue the snap rings (P4, P5) into the spikes.
2. Fit strip pieces on the LED ball and solder the chain.
3. Mount the D1 Mini, resistor and capacitor in the ball.
4. Thread the power wires through the tube, then solder the USB plug.
5. Slide spike P3 and the tube into the upper frame half; lock with the U-clip.
6. Fit the ball and funnels, then test every LED.
7. Close the frame with the M3 screws.
8. Hang the core by the tip and click on the spikes.
