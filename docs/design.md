# Current design: ball of spikes

All dimensions are estimates from the [configurator](../configurator/index.html). This is a concept: sample parts were run through a slicer, and a first test print is under way. Nothing is proven in print yet, and no print files are published. The second star type is described in [flat star](flat-star.md).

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
| Spikes | 12 pentagonal, 2 hexagonal | 12 pentagonal, 4 hexagonal |
| Spike length | 20.4 cm | 20.4 cm |
| Core | 18.3 cm wide, 15.1 cm tall | 18.1 cm wide, 17.6 cm tall |
| LEDs | 15 (two at the top) | 17 (two at the top) |
| Glued edges in the core | 31 | 37 |
| Glue clamps, reused | 12 | 18 |
| Service plate, screwed | number 2 | number 2 |
| PETG, with 10 % spare | about 630 g | about 660 g |
| Print time | about 15 h | about 15 h |

Both hang from a printed tube through the top spike, which points straight up. They can also hang from a cord between the spikes; that changes the LED count and the service plate.

The configurator also offers 12, 20 and 32 spikes.

## Construction

The configurator's Core section shows all of this in 3D, and it generates the matching parts list and assembly guide.

- **Spikes:** vase mode with 3 mm of solid bottom layers. These layers form a stiff flange with a large opening for the light, and a single wall rises above it. The flange must be 3 mm thick to fit under the hooks: 15 layers at 0.2 mm, 12 at 0.25 mm or 10 at 0.3 mm.
- **Socket plates:** one flat plate per spike, 5 mm thick with rounded corners, printed in white with the clips up.
- **Joint:** each plate has two fixed hooks on one side, one spring clip on the far side and one fixed stop. The clip stays bent about 0.5 mm when closed, and its 45 degree tooth pushes the flange onto the plate, against the hooks and the stop, so there is no play by design.
- **Taking a spike off:** tilt it towards the hooks. A notch at the corner next to the clip takes a screwdriver. The spike on the hanger tube has no hooks and pulls off straight.
- **Core:** the plates have bevelled edges that set the angles. The edges are glued with thin superglue. While the glue sets, small printed clamps sit in notches in the middle of each edge; they come off afterwards and are reused.
- **Service plate:** one plate is never glued. M3 x 10 screws with nuts, only on sides without a clip, hold it, so the controller and the wiring stay reachable.
- **Numbers:** every plate has its own number cut through it and, at each edge, the engraved number of its neighbour, so they read in one colour. The 3D view, parts list, position maps and assembly guide use the same numbers.
- **LEDs:** on the outside of the plates, under the spikes, shining straight into them. The seat is shorter than a strip piece, so the solder pads hang in the air: the strip is stuck down first and soldered afterwards. The configurator checks that the LED board, its pads and the wire ends stay clear of the hooks, the stop and the moving clip, and names the smallest size that works.
- **Hanging at a tip:** a printed tube with a collar that rests behind plate 1. The cord ties to the tube tip, and the power cable runs inside the tube.
- **Hanging between tips:** a cord with a printed button inside the core.

In PrusaSlicer, sample spikes came out with a single wall above the flange, and sample plates, spikes and the glue clamp needed no supports.

## Small stars

On small stars the LED strip pieces may no longer fit, so use the 10 mm round modules, and the D1 Mini may have to sit outside the star. The configurator checks both for the chosen size.

## Risks to test

- Grip and feel of the joint, and whether the clip keeps its tension over days and after repeated use.
- Light may be much brighter at the base of a spike than at the tip.
- The thin spike tip in vase mode.
- Strength of the glued edges, and whether the clamps hold well and come off cleanly.

## Open points

- [ ] Confirm PETG colour and diameter
- [ ] Confirm nozzle size (0.6 mm assumed)
- [ ] Publish print files, starting with one spike and one socket plate
- [ ] Print those two parts; test the joint and the light
- [ ] Glue two sample plates with a clamp; test the joint
- [ ] Create the full STL set
