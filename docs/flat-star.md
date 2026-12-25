# Flat star

The second star type in the [configurator](../configurator/index.html): a faceted star with its arms in one plane, thicker in the middle. This is a concept. No STL exists, nothing has been test printed and the core is not confirmed.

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
| LEDs | 11 |
| PETG | about 410 g, including 10 % spare |
| Print time | about 12 h |

## Core concept

- **Shells:** a front and a back shell, printed in the same PETG as the arms so the middle glows too. Planned open side down, without supports.
- **LED wheel:** a white wheel clamped between the shells. It holds the LEDs and carries the star's weight.
- **Screws:** M3, one at each valley between arms, through both shells and a spoke of the wheel.
- **Arms:** hollow vase-mode shells with a diamond base that slide over four clips.
- **LEDs:** one per arm, two at the arm that holds the hanger tube, plus two for the middle.

## To test

- Clip fit and screw lugs
- Light through the shell walls and evenness along the arms
- Printing the shells without supports
