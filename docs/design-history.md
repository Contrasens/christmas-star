# Design history

All steps took place on 2026-12-25, in this order.

1. **20 triangular spikes, 56 cm.** Two options: vase-mode spikes (A) or folded flat sheets (B).
2. **Hanging system.** A steel wire through a cut-off top spike was rejected: in wind the thin tip would press on the wire and break. A threaded lamp tube was rejected because the tube should be printed too. The result was a printed tube with an integrated tip, first 16 mm and then reduced to 10 mm outside and 5 mm inside.
3. **Addressable LEDs.** D1 Mini with WLED inside the core, one LED per spike and two at the top, on both sides of the tube.
4. **32 spikes** (20 hexagonal, 12 pentagonal), because the spikes in the inspiration photo look hexagonal. It turned out much denser than the inspiration.
5. **Fewer hexagons and pentagons:** 12, 14 and 16 spikes compared. 14 was recommended because it has one spike straight up and one straight down. The 16-spike version compared here used hexagons and pentagons, not triangles.
6. **Configurator** built to compare shape, colour, light and size.
7. **LED strip** chosen over round modules because it is self-adhesive.
8. **Light funnels** and an 8 cm LED ball added, so that each spike can have its own colour.
9. **Detachable spikes** with glued-in snap rings.
10. **Parts list and BOM** written for the 14-spike version. [Archived document](archive/14-spike-parts-and-bom.md)
11. **Design review** of the 14-spike version. Shape and size were fine, but the core was too complicated and could not be printed without supports. The LED ball and funnels were hard to assemble, the glued rings unnecessary, and the thin tube fragile. A simplified design was proposed:

    | Estimate, not sliced | 14-spike design | Simplified proposal |
    |---|---|---|
    | Printed parts | about 36* | 18 |
    | Print time | 28-35 h | 16-19 h |
    | Filament | about 1 kg | about 600 g |

    \* Figure from the review. The quantities in the archived parts list add up to 47.

12. **16 triangular spikes** chosen as the new direction at that point: vase mode kept, all bases identical, no tube needed, and scalable to smaller stars.
13. **Configurator extended** with JSON save and load, printer and fit checks, a generated parts list and a step-by-step assembly guide.
14. **3D core model** added to the configurator, still as a concept.
15. **Flat faceted star** added as a second star type, together with a choice of hanging point. See [flat star](flat-star.md).
16. **Core rebuilt.** Clips on the thin spike wall and core halves printed as one part were rejected, as were magnets. The new concept uses spikes with a solid flange, flat socket plates with spring clips, and cable ties (ball) or shells with screws (flat star). The default went back to **14 spikes hung at a tip**; 16 spikes stay available. See the [current design](design.md).
17. **Glue instead of cable ties** on the ball star. Printed clamps hold the numbered plates while the glue sets, and one screwed service plate keeps the electronics reachable.
18. **Round 16-spike star.** The 16 triangles gave a long core, so this version now uses 12 pentagonal and 4 hexagonal spikes on a round core. Plates got rounded corners, cut-through numbers and shorter LED seats.
19. **Joint redesigned.** Spring clips on every side were replaced by two fixed hooks, a stop and a spring clip on the far side (two on flat-star arms) that stays slightly bent, so the spike has no play. A spike now comes off by tilting.
20. **No hanger tube.** Every star now hangs by a cord from its core, between the spikes, and the choice of hanging point is gone. Superglue gel replaced thin superglue, because it fills the small gaps between the plates.
21. **Thinner flange, less play.** A first printed plate, with only one stop, clicked in PETG but had a little play. The flange went from 3 mm to 1 mm, the clip bends further, and a lip with short ribs takes up the play. The service plate screws moved into small glued brackets instead of holes through the frame.
22. **Spiral spikes and sharp edges** added to the configurator, together with a separate Settings tab for printer, electronics, cord and cable. Sharp edges are the default.
23. **Hooks on two sides, letters on the spikes.** A plate with both hooks on one side was printed and held a spike almost perfectly. To reduce sideways play further, the hooks moved to two neighbouring sides where the LED strip leaves room. Spikes and plates of stars with two spike types now carry a matching letter A or B.
