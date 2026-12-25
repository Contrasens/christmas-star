# Current design: 16 spikes

All dimensions are estimates from the [configurator](../configurator/index.html). Nothing has been printed or tested yet.

## Requirements

- Look close to a classic yellow paper star with long, slim spikes and one spike pointing straight up, hanging and lit from inside.
- Diameter of at least 50 cm, and adjustable so smaller stars can be made.
- Fits a printer with a 40 x 40 x 40 cm build volume.
- Spikes printed in vase mode; no supports on any part.
- Detachable spikes, for storage and transport.
- Hanging system that carries the weight separately from the electrical wires.
- LED light without visible shadows, with animations and different colours on different spikes.
- Easy assembly and short print time.
- The [configurator](../configurator/index.html) is the central tool: it sets the parameters, saves and loads them as JSON, and generates the BOM and a step-by-step assembly guide.

## Geometry

The core has 16 equal equilateral triangular faces, with one spike on each face. All bases are identical, so any spike fits any position, but there are two spike lengths, 8 of each.

| Diameter | Core setting | Base edge | Spike lengths | Spike filament (0.6 mm wall) |
|---|---|---|---|---|
| 56 cm | 27 % (default) | 12.2 cm | 19.7 and 20.8 cm | about 460 g |
| 56 cm | 22 % | 10.0 cm | 21.3 and 22.2 cm | about 400 g |
| 56 cm | 20 % | 9.1 cm | 21.9 and 22.7 cm | about 370 g |
| 20 cm | 27 % | 4.4 cm | 7.0 and 7.4 cm | about 60 g |

At 56 cm the default core gives rather wide spikes. A core of 20-22 % makes them slimmer.

**Trade-off:** no spike points straight up, unlike in the original inspiration.

## Construction

Proposed, not yet drawn in CAD or tested. The [configurator](../configurator/index.html) generates the parts list and assembly guide for it:

- **Core:** two halves that meet in a zigzag line, joined from inside with 4 M3 screws. At the default 56 cm it is about 17.3 cm wide and 27.6 cm tall, and both halves weigh about 160 g. Printing is planned open side down, without supports, with a brim. This core is a concept shown in the configurator and is not confirmed yet.
- **Spikes:** hollow vase-mode shells that slide over one clip per side on the core and snap into place.
- **Hanging:** cord tied directly to the core, passing between the 4 top spikes. No tube or special top spike is needed.
- **LEDs:** one per spike, 16 in total.

An earlier design review also proposed the following for the 14-spike star. They have not been accepted or adapted to 16 spikes:

- LEDs directly on the core faces, without an LED ball or light funnels, because the spikes themselves separate the colours.
- Small bumps on the spikes for the click fit, instead of glued-in rings.
- A core that prints flat, folds up and is tied with thin wire.

## Small stars

- Base edge under about 6 cm: LED strip pieces no longer fit, use the 10 mm round modules.
- Base edge under about 4.5 cm: the D1 Mini probably has to sit outside the star.

## Risks to test

- Light may be much brighter at the base of a spike than at the tip.
- The click fit and any folding hinge are untested.
- The thin spike tip in vase mode is untested.

## Open points

- [ ] Confirm shape, PETG colour and diameter
- [ ] Accept or reject the simplified core
- [ ] Choose strip pieces or round modules
- [ ] Confirm nozzle size (0.6 mm assumed)
- [x] Add JSON save/load, BOM and assembly guide to the configurator
- [ ] Print test pieces: one spike and one core face with its click fit
- [ ] Test light evenness with one spike
- [ ] Generate the full STL set
