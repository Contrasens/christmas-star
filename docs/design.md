# Current design: ball of spikes

All dimensions are estimates from the [configurator](../configurator/index.html). This is a concept, and no print files are published. A socket plate with both hooks on one side was printed in PETG; a spike with the 1 mm flange clicked into it and sat almost perfectly. The current hook positions on two sides, the letters that tell the spike types apart, the service plate brackets and the spiral spikes have been checked in a slicer and by calculation only, not printed yet. The second star type is described in [flat star](flat-star.md).

## Requirements

- Look close to a classic yellow paper star with long, slim spikes, hanging and lit from inside.
- Diameter of at least 50 cm, and adjustable so smaller stars can be made.
- Fits a printer with a 40 x 40 x 40 cm build volume.
- Spikes printed in vase mode; no supports on any part.
- Detachable spikes, for storage and transport.
- Hanging system that carries the weight separately from the electrical wires.
- LED light without visible shadows, with animations and different colours on different spikes.
- Easy assembly and short print time.
- The [configurator](../configurator/index.html) is the central tool: it sets the parameters, saves and loads them as JSON, and generates the BOM and a step-by-step assembly guide.

## Shape

The default is the **14-spike star**. The 16-spike star stays available. Both examples below are 56 cm with a core of 27 % and a 0.6 mm wall:

| | 14 spikes (default) | 16 spikes |
|---|---|---|
| Example file | [`example-star.json`](../configurator/example-star.json) | [`example-star-16.json`](../configurator/example-star-16.json) |
| Spikes | 12 pentagonal, 2 hexagonal | 12 pentagonal, 4 hexagonal |
| Spike length | 20.4 cm | 20.4 cm |
| Core | 18.3 cm wide, 15.1 cm tall | 18.1 cm wide, 17.6 cm tall |
| LEDs | 14 | 16 |
| Glued edges in the core | 31 | 36 |
| Glue clamps, reused | 12 | 14 |
| Service plate, screwed | number 2 | number 1 |
| PETG, with 10 % spare | about 590 g | about 620 g |
| Print time | about 22 h | about 24 h |

Every star hangs from its core, between the spikes, so no spike points straight up. This replaced a printed hanger tube through the top spike.

The configurator also offers 12, 20 and 32 spikes.

Spikes can be straight or spiral, turned left or right by 10 to 360 degrees from base to tip, with sharp (default) or rounded edges. The twist starts above the joint, so the joint stays the same. The configurator warns when twisted spikes lean too far for vase mode or come too close to each other.

## Construction

The configurator's Core section shows all of this in 3D, and it generates the matching parts list and assembly guide.

- **Spikes:** vase mode with 1 mm of solid bottom layers. These layers form a stiff flange with a large opening for the light, and a single wall rises above it. The hooks and the clip are made for this height: 5 layers at 0.2 mm, 4 at 0.25 mm or 3 at 0.3 mm. The printed flange should measure 0.9 to 1.05 mm; a thinner one rattles, a thicker one does not fit.
- **Socket plates:** one flat plate per spike, 5 mm thick with rounded corners and legs that join the frame fully, printed in white with the clip up.
- **Joint:** each plate has two fixed hooks and one spring clip across from them. The hooks sit on two neighbouring sides, which reduces sideways play. On plates where the LED strip needs that room, such as the hexagonal ones, both hooks stay on one side and a fixed stop is added. The clip stays bent about 0.8 mm when closed, and its sloped tooth pushes the flange onto the plate, against the hooks and, where there is one, the stop. A thin lip runs around the other sides, 0.3 mm from the flange. Ribs on it, 3.5 mm long, take up the play; on the sides where the clip does not press they keep 0.1 mm of air, so that a tight print still goes on.
- **Taking a spike off:** tilt it towards the hooks. If it sits tight, a small flat screwdriver pushed into the slot at the corner next to the clip opens the clip.
- **Core:** the plates have bevelled edges that set the angles. The edges are glued with superglue gel, which fills the small gaps between them. While the glue sets, small printed clamps in notches in the middle of each edge press the plates together; they come off afterwards and are reused.
- **Service plate:** one plate is never glued. Three M3 x 10 screws hold it, so the controller and the wiring stay reachable. The nuts sit in small printed brackets glued under the neighbouring plates, so no screw hole weakens the thin frame.
- **Numbers:** every plate has its own number cut through it and, at each edge, the engraved number of its neighbour, so they read in one colour. The 3D view, parts list, position maps and assembly guide use the same numbers.
- **Letters:** on stars with two kinds of spikes, the letter A or B is cut into the underside of each spike and into the rim of its plates. Turn the spike until letter lies on letter.
- **LEDs:** on the outside of the plates, under the spikes, shining straight into them. The seat is shorter than a strip piece, so the solder pads hang in the air: the strip is stuck down first and soldered afterwards. The configurator checks that the LED board, its pads and the wire ends stay clear of the hooks, any stop and the moving clip, and names the smallest size that works.
- **Hanging:** a cord with a printed button inside the core, led out at a corner where three plates meet. The power cable leaves beside it with some slack, so the cord carries all the weight.

In PrusaSlicer, sample spikes came out with a single wall above the flange, and sample plates, spikes and the glue clamp needed no supports.

## Small stars

On small stars the LED strip pieces may no longer fit, so use the 10 mm round modules, and the D1 Mini may have to sit outside the star. The configurator checks both for the chosen size.

## Risks to test

- Grip, play and feel of the current joint, and whether the clip keeps its tension over days and after repeated use.
- Light may be much brighter at the base of a spike than at the tip.
- The thin spike tip in vase mode.
- Spiral spikes: how they print and how evenly they glow.
- Strength of the glued edges and of the glued brackets, and whether the clamps hold well and come off cleanly.

## Open points

- [ ] Confirm PETG colour and diameter
- [ ] Confirm nozzle size (0.6 mm assumed)
- [ ] Publish print files, starting with one spike and one socket plate
- [ ] Print the current socket plate; test the joint and the light
- [ ] Print a spiral spike
- [ ] Glue two sample plates with a clamp; test the joint
- [ ] Create the full STL set
