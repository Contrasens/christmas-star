# Flat star

The second star type in the [configurator](../configurator/index.html): a faceted star with its arms in one plane, thicker in the middle. This is a concept. Sample parts were run through a slicer, and a first test print is under way. Nothing is proven in print yet, and no print files are published.

## Parameters

- 4 to 12 arms, any of which can be shorter, with an adjustable length for the short arms
- Diameter, body size and thickness
- Hanging point at a tip or between tips

## Example

[`example-flat-star.json`](../configurator/example-flat-star.json), as estimated by the configurator:

| Item | Value |
|---|---|
| Arms | 8: 4 long (17.7 cm) and 4 short (11.2 cm) |
| Diameter | 56 cm |
| Body | 22.4 cm wide, 16.8 cm thick |
| LEDs | 11 round modules; strip pieces need at least 58 cm |
| PETG | about 620 g, including 10 % spare |
| Print time | about 18 h |

## Core concept

- **Arms:** vase mode with a diamond base and 3 mm of solid bottom layers that form a stiff flange.
- **Socket plates:** one flat plate per arm, 5 mm thick, with two fixed hooks, two spring clips on the far side and one fixed stop. It works like the joint on the [ball of spikes](design.md#construction): tilt an arm towards the hooks to take it off. The arm on the hanger tube has no hooks and pulls off straight. The plates are numbered.
- **Shells:** a front and a back shell, printed in the same PETG as the arms so the middle glows too. Each socket plate is screwed to both shells with two M3 x 8 screws, which cut their own thread.
- **Centre plate:** sits in notches between the shells. It carries the two middle LEDs and, if there is room, the controller.
- **Hanging:** a tube with a collar behind plate 1, or a cord with a printed button inside.
- **LEDs:** one per arm, two at the arm that holds the hanger tube, plus two for the middle.

In PrusaSlicer, sample arms, plates and the centre plate needed no supports. On shells hung between tips it only flagged tiny spots at the cord hole.

## To test

- Grip and feel of the joint
- Screws cutting their thread in the shells
- Light through the shell walls and evenness along the arms
