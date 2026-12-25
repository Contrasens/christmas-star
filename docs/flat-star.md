# Flat star

The second star type in the [configurator](../configurator/index.html): a faceted star with its arms in one plane, thicker in the middle. This is a concept, and no print files are published. No part of the flat star has been printed yet; sample parts were checked in a slicer. For the state of the shared joint see [current design](design.md).

## Parameters

- 4 to 12 arms, any of which can be shorter, with an adjustable length for the short arms
- Diameter, body size and thickness
- Straight or spiral arms, with sharp or rounded edges. Twisted arms can come too close to each other; the configurator warns when that happens.

## Example

[`example-flat-star.json`](../configurator/example-flat-star.json), as estimated by the configurator:

| Item | Value |
|---|---|
| Arms | 8: 4 long (17.7 cm) and 4 short (11.2 cm) |
| Diameter | 56 cm |
| Body | 22.4 cm wide, 16.8 cm thick |
| LEDs | 10, cut from 30 LED/m strip |
| PETG | about 590 g, including 10 % spare |
| Print time | about 27 h |

## Core concept

- **Arms:** vase mode with a diamond base and 1 mm of solid bottom layers that form a stiff flange.
- **Socket plates:** one flat plate per arm, 5 mm thick, with two fixed hooks on neighbouring sides, two spring clips across from them, and a lip with ribs that take up the play. It works like the joint on the [ball of spikes](design.md#construction): tilt an arm towards the hooks to take it off. The plates are numbered.
- **Shells:** a front and a mirrored back shell, printed in the same PETG as the arms so the middle glows too. Each socket plate is screwed to both shells with two M3 x 8 screws, which cut their own thread.
- **Centre plate:** sits in notches between the shells. It carries the two middle LEDs and, if there is room, the controller.
- **Hanging:** a cord with a printed button inside, led out between two arms.
- **LEDs:** one per arm plus two for the middle.

In PrusaSlicer, sample arms, plates and the centre plate needed no supports. On the shells it only flagged tiny spots at the cord hole.

## To test

- Grip and feel of the joint
- Screws cutting their thread in the shells
- Light through the shell walls and evenness along the arms
