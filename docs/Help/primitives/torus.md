---
title: Torus
articleKey: TorusObject3D
parent: "Primitives"
nav_order: 17
description: Add a donut-shaped ring, with its overall size and the thickness of the ring set separately.
keywords: donut, doughnut, o-ring, loop, bagel
---
# Torus

A donut-shaped ring with independent control over the overall size and the thickness of the ring cross-section.

<!-- AUTO_IMAGE: type=shot id=primitives-torus -->
![A Torus seen from above so its hole shows, selected beside its Properties panel: Outer Diameter, Inner Diameter, Sides and Advanced, with the line saying Advanced gives more options](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-torus.png)


## Parameters

- **Outer Diameter** - The overall width across the torus, in mm (default 20)
- **Inner Diameter** - The width of the hole in the center, in mm (default 10)
- **Grow From** - A grid of nine dots shown right beneath **Outer Diameter** only while it is a formula (starts with `=`): click the side or corner that stays where it is when the formula changes the size (**Center**, the middle dot, is the default; the back is the top row). An outer diameter typed as a number grows from the middle. **Inner Diameter** has none, and the torus always keeps its bottom where it is. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Sides** - Number of segments around the main ring (default 40; 3 to 360). Without Advanced, the cross-section gets half as many sides (at least 3)
- **Advanced** - Off by default. Turn it on for the options below

### Advanced Parameters

- **Starting Angle** - Where the torus begins around its axis, in degrees (default 0)
- **Ending Angle** - Where the torus ends, in degrees (default 360). Less than 360 makes an open ring or arc
- **Ring Sides** - Number of segments around the cross-section (default 15; the slider runs 3 to 260). More is a smoother, rounder ring
- **Ring Phase Angle** - Turns the cross-section about its own center, in degrees (default 0). It shows most with few Ring Sides: with 4 at the default 0 the cross-section is a diamond (points at the outer edge, top, inner edge and bottom), and at 45 it becomes a square with a flat top

## Tips

- The ring tube thickness is determined by the difference between Outer and Inner Diameter
- Use Starting and Ending Angles to create open ring segments, arcs, or C-shapes
- Useful for creating O-rings, handles, decorative rings, and pipe bends

## Related

- [Tube](ring.md) - A straight-walled hollow cylinder
- [Sphere](sphere.md) - A solid ball shape
- [Half Sphere](half-sphere.md) - A dome shape
