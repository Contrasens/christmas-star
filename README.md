# Christmas Star

A 3D-printed, LED-lit hanging Christmas star (Weihnachtsstern). Hollow PETG spikes are printed in vase mode, clip onto a printed core, and are lit by addressable LEDs running WLED.

## Configurator

The [configurator](configurator/index.html) is the centre of this project: it is where you set the parameters of your own star. Download `configurator/index.html` and open it in a browser; it needs no installation or internet connection.

| Function | State |
|---|---|
| Rotating 3D preview; number of spikes, colour, light, diameter and core size | Available |
| Spike length, base size, LED count and estimated filament | Available |
| Save and load the star's parameters as a JSON file | Planned |
| Parts list and BOM generated for the chosen star | Planned |
| Step-by-step assembly guide generated for the chosen star | Planned |

## Status

**Design phase. No STL or CAD files exist yet.**

The current direction is a star with **16 triangular spikes**. The earlier 14-spike design is outdated and kept only in [`docs/archive`](docs/archive/).

| Item | Current direction | State |
|---|---|---|
| Shape | 16 spikes on equal equilateral triangles, two spike lengths (8 of each) | Preferred, final look to be confirmed |
| Spikes | Vase mode, detachable | Required |
| Supports | None | Required |
| Size | 56 cm used so far (at least 50 cm wanted), scalable for smaller stars | Diameter to be confirmed |
| Material | PETG; white proposed, clear and translucent red also available | Colour to be confirmed |
| Light | Addressable LEDs, animations and separate colours per spike | Required |
| Controller | D1 Mini (ESP8266) with WLED | On hand |

## Contents

| Path | What it holds |
|---|---|
| [`configurator/index.html`](configurator/index.html) | The star configurator |
| [`docs/design.md`](docs/design.md) | Requirements, current design, dimensions, open points |
| [`docs/electronics.md`](docs/electronics.md) | LEDs on hand, wiring, WLED notes |
| [`docs/design-history.md`](docs/design-history.md) | How the design evolved and why |
| [`docs/archive/`](docs/archive/) | Outdated 14-spike parts list, BOM and assembly order |
| [`images/`](images/) | Photos of the LEDs |
