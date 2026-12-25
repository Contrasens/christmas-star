# Christmas Star

A 3D-printed, LED-lit hanging Christmas star (Weihnachtsstern). Hollow PETG spikes are printed in vase mode, clip onto a printed core, and are lit by addressable LEDs running WLED.

## Configurator

**[Open the configurator](https://contrasens.github.io/christmas-star/configurator/)**

[![Star configurator](images/configurator.png)](https://contrasens.github.io/christmas-star/configurator/)

The [configurator](configurator/index.html) is the centre of this project: it is where you set the parameters of your own star. It runs in any browser. You can also download `configurator/index.html`; it is one file and works offline.

- **Two star types:** a ball of 12 to 32 spikes, or a [flat faceted star](images/configurator-flat-star.png) with 4 to 12 arms, any of which can be shorter.
- **Design:** rotating 3D preview with a 19 cm banana for scale. Set the size and proportions, hanging point (at a tip or between tips), PETG colour, light, spike wall, LED type, controller, cord and cable length.
- **Core:** 3D model of the printed core for the current settings, which you can rotate, take apart, view from inside, with spikes or on the print bed. It is a concept model, not a print file. [Screenshot](images/configurator-core.png)
- **Checks:** choose your 3D printer from a list or enter its print volume. The configurator checks that every part fits, that the LEDs and controller fit, and that WLED has enough segments.
- **Parts list:** printed and bought parts for the chosen star, with estimated weight and print time. Exports as CSV.
- **Assembly guide:** step-by-step instructions with steps you can tick off. Exports as Markdown.
- **Save and load:** settings and progress are stored in a JSON file. Try [`example-star.json`](configurator/example-star.json) or [`example-flat-star.json`](configurator/example-flat-star.json) with "Open file". Files are format version 2; version 1 files still load.

Weights and times are estimates from the geometry, not from a slicer.

## Status

**Design phase. No STL or CAD files exist yet.** Clips and screw positions are still a concept, so the generated parts list and guide are a plan, not a tested build.

The main design documented here is a star with **16 triangular spikes**. A flat faceted star is available as a second type; see [`docs/flat-star.md`](docs/flat-star.md). Neither core is confirmed or test printed. The earlier 14-spike design is outdated and kept only in [`docs/archive`](docs/archive/).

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
| [`configurator/example-star.json`](configurator/example-star.json) | Example configuration, 16 spikes at 56 cm |
| [`configurator/example-flat-star.json`](configurator/example-flat-star.json) | Example configuration, flat star with 4 long and 4 short arms |
| [`docs/design.md`](docs/design.md) | Requirements, current design, dimensions, open points |
| [`docs/flat-star.md`](docs/flat-star.md) | The flat star: shape, core concept, risks |
| [`docs/electronics.md`](docs/electronics.md) | LEDs on hand, wiring, WLED notes |
| [`docs/design-history.md`](docs/design-history.md) | How the design evolved and why |
| [`docs/archive/`](docs/archive/) | Outdated 14-spike parts list, BOM and assembly order |
| [`images/`](images/) | Configurator screenshots, photos of the LEDs |
