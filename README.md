# Christmas Star

A 3D-printed, LED-lit hanging Christmas star (Weihnachtsstern). Hollow PETG spikes are printed in vase mode, clip onto a printed core, and are lit by addressable LEDs running WLED.

## Configurator

**[Open the configurator](https://contrasens.github.io/christmas-star/configurator/)**

[![Star configurator](images/configurator.png)](https://contrasens.github.io/christmas-star/configurator/)

The [configurator](configurator/index.html) is the centre of this project: it is where you set the parameters of your own star. It runs in any browser. You can also download `configurator/index.html`; it is one file and works offline.

- **Two star types:** a ball of 12 to 32 spikes, or a [flat faceted star](images/configurator-flat-star.png) with 4 to 12 arms, any of which can be shorter.
- **Design:** rotating 3D preview with a 19 cm banana for scale. Set the size and proportions, straight or spiral spikes (turned left or right by 10 to 360 degrees), sharp or rounded edges, PETG colour and light.
- **Settings:** your 3D printer, spike wall, LED type, controller, cord and cable length.
- **Core:** 3D model of the printed core for the current settings, which you can rotate, take apart, view from inside, with spikes or on the print bed, plus close-ups of the spike and plate joints. It is a concept model, not a print file. [Screenshot](images/configurator-core.png)
- **Checks:** choose your 3D printer from a list or enter its print volume. The configurator checks that every part fits, that the LEDs, their wires and the controller fit, and that WLED has enough segments. It warns when spiral spikes lean too far to print or come too close to each other.
- **Parts list:** printed and bought parts for the chosen star, with estimated weight and print time. Exports as CSV.
- **Assembly guide:** step-by-step instructions with steps you can tick off. Includes PrusaSlicer settings. Exports as Markdown.
- **Save and load:** settings and progress are stored in a JSON file. Try [`example-star.json`](configurator/example-star.json), [`example-star-16.json`](configurator/example-star-16.json) or [`example-flat-star.json`](configurator/example-flat-star.json) with "Open file". Files are format version 5. Older files still load, and the configurator says what changed, such as the shape of the 16-spike star or how the star hangs.

Weights are estimates from the geometry. Print times are estimates too, fitted to two test prints.

## Status

**Design phase. No print files are published yet.** A socket plate with both hooks on one side was printed in PETG; a spike with the 1 mm flange clicked into it and sat almost perfectly. The current hook positions on two sides, the letters that tell the spike types apart, the service plate brackets and the spiral spikes have been checked in a slicer and by calculation only, not printed yet. No complete star has been built, so the generated parts list and guide are a plan, not a tested build.

The default is a **14-spike star**, built from flat, numbered socket plates that are glued together; see [`docs/design.md`](docs/design.md). A 16-spike version and a [flat faceted star](docs/flat-star.md) are also available. An earlier 14-spike construction with an LED ball and light funnels is outdated and kept only in [`docs/archive`](docs/archive/).

| Item | Current direction | State |
|---|---|---|
| Shape | 14 spikes: 12 pentagonal, 2 hexagonal, hung from the core between the spikes | Default |
| Spikes | Vase mode with a solid flange, held by hooks and a spring clip, detachable | Required |
| Supports | None | Required |
| Size | 56 cm used so far (at least 50 cm wanted), scalable for smaller stars | Diameter to be confirmed |
| Material | PETG; white proposed, clear and translucent red also available | Colour to be confirmed |
| Light | Addressable LEDs, animations and separate colours per spike | Required |
| Controller | D1 Mini (ESP8266) with WLED | On hand |

## Contents

| Path | What it holds |
|---|---|
| [`configurator/index.html`](configurator/index.html) | The star configurator |
| [`configurator/example-star.json`](configurator/example-star.json) | Example configuration, 14 spikes at 56 cm (default) |
| [`configurator/example-star-16.json`](configurator/example-star-16.json) | Example configuration, 16 spikes at 56 cm |
| [`configurator/example-flat-star.json`](configurator/example-flat-star.json) | Example configuration, flat star with 4 long and 4 short arms |
| [`docs/design.md`](docs/design.md) | Requirements, current design, dimensions, open points |
| [`docs/flat-star.md`](docs/flat-star.md) | The flat star: shape, core concept, risks |
| [`docs/electronics.md`](docs/electronics.md) | LEDs on hand, wiring, WLED notes |
| [`docs/design-history.md`](docs/design-history.md) | How the design evolved and why |
| [`docs/archive/`](docs/archive/) | Outdated first 14-spike construction: parts list, BOM and assembly order |
| [`images/`](images/) | Configurator screenshots, photos of the LEDs |
