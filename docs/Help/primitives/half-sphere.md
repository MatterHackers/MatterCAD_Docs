---
title: Half Sphere
articleKey: HalfSphereObject3D
parent: "Primitives"
nav_order: 7
description: Add a dome, the top half of a ball, for rounded caps, covers and lenses.
keywords: dome, hemisphere, cap, half ball, rounded cover
---
# Half Sphere

The top hemisphere of a sphere -- a dome shape. Useful for creating domed tops, lens shapes, and rounded covers.

<!-- AUTO_IMAGE: type=shot id=primitives-half-sphere -->
![A Half Sphere, its dome up, selected beside its Properties panel: Diameter, Longitude Sides and Latitude Sides](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-half-sphere.png)


## Parameters

- **Diameter** - The width across the base of the dome (default: 20mm)
- **Grow From** - A grid of nine dots shown right beneath **Diameter** only while it is a formula (starts with `=`): click the side or corner that stays where it is when the formula changes the size (**Center**, the middle dot, is the default; the back is the top row). A diameter typed as a number grows from the middle. The dome always keeps its bottom where it is, so it grows upward. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Longitude Sides** - Number of segments around the perimeter (default: 40)
- **Latitude Sides** - Number of segments from base to top (default: 10). More = smoother dome

## Tips

- Combine two half spheres with a cylinder for a capsule shape
- Place on top of a cylinder to create a domed lid or button
- Use with [Subtract](../operations/boolean/subtract.md) to create dome-shaped cavities

## Related

- [Sphere](sphere.md) - A full ball shape
- [Half Cylinder](half-cylinder.md) - A cylinder cut in half
