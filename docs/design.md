# Current design: ball of spikes

All dimensions are estimates from the [configurator](../configurator/index.html). This is a concept: sample parts were run through a slicer, but nothing has been printed and no STL files exist. The second star type is described in [flat star](flat-star.md).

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

## Shape

The default is the **14-spike star hung at a tip**. The 16-spike star stays available. Both examples below are 56 cm with a core of 27 % and a 0.6 mm wall:

| | 14 spikes (default) | 16 spikes |
|---|---|---|
| Example file | [`example-star.json`](../configurator/example-star.json) | [`example-star-16.json`](../configurator/example-star-16.json) |
| Spikes | 12 pentagonal, 2 hexagonal | 16 triangular, two lengths (8 of each) |
| Spike length | 20.4 cm | 19.7 and 20.8 cm |
| Points straight up | one spike | none |
| Core | 18.3 cm wide, 15.1 cm tall | 17.3 cm wide, 27.6 cm tall |
| Hangs from | printed tube through the top spike | cord between the spikes |
| LEDs | 15 (two at the top) | 16 |
| Cable ties in the core | 36 | 24 |
| PETG, with 10 % spare | about 680 g | about 880 g |
| Print time | about 16 h | about 21 h |

The configurator also offers 12, 20 and 32 spikes.

## Construction

The configurator's Core section shows all of this in 3D, and it generates the matching parts list and assembly guide.

- **Spikes:** vase mode with 3 mm of solid bottom layers. These layers form a stiff flange with a large opening for the light, and a single wall rises above it.
- **Socket plates:** one flat plate per spike, 5 mm thick, printed in white with the clips up.
- **Click joint:** one spring clip per side of the plate hooks 0.8 mm over the flange, not over the thin wall. The calculated pull-off force is about 20 N; it has not been tested. A straight pull at the base takes the spike off.
- **Core:** the plates have bevelled edges that set the angles. One cable tie holds each shared edge. There are no screws and no large core halves to print.
- **LEDs:** fixed on the plates while they lie flat on the table, shining straight into the spikes.
- **Hanging at a tip:** a printed tube with a collar that rests behind plate 1. The cord ties to the tube tip, and the power cable runs inside the tube.
- **Hanging between tips:** a cord with a printed button inside the core.

In PrusaSlicer, sample spikes came out with a single wall above the flange, and sample plates and spikes needed no supports.

## Small stars

- Base edge under about 6 cm: LED strip pieces no longer fit, use the 10 mm round modules.
- Base edge under about 4.5 cm: the D1 Mini probably has to sit outside the star.

## Risks to test

- Grip and feel of the click joint, and whether the clips survive repeated use.
- Light may be much brighter at the base of a spike than at the tip.
- The thin spike tip in vase mode.
- Stiffness of the core held by cable ties.

## Open points

- [ ] Confirm PETG colour and diameter
- [ ] Confirm nozzle size (0.6 mm assumed)
- [ ] Create STL files, starting with one spike and one socket plate
- [ ] Print those two parts; test the click joint and the light
- [ ] Create the full STL set
