---
title: Sphere
articleKey: SphereObject3D
parent: "Primitives"
nav_order: 14
description: Add a ball of any diameter, as smooth as you like.
keywords: ball, globe, orb, round ball, bead
---
# Sphere

A round ball shape with adjustable diameter and detail level.

<!-- AUTO_IMAGE: type=shot id=primitives-sphere -->
![A Sphere selected in the 3D view beside its Properties panel: Diameter, Sides and Advanced, with the line saying Advanced gives more options](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-sphere.png)


## Parameters

- **Diameter** - The width across the sphere, in mm (default 20)
- **Grow From** - A grid of nine dots shown right beneath **Diameter** only while it is a formula (starts with `=`): click the side or corner that stays where it is when the formula changes the size (**Center**, the middle dot, is the default; the back is the top row). A diameter typed as a number grows from the middle. The sphere always keeps its bottom where it is, so it grows upward. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Sides** - Number of segments around the sphere (default 40; 3 to 360). More is smoother. Without Advanced, the same number is used from top to bottom
- **Advanced** - Off by default. Turn it on for the options below

### Advanced Parameters

- **Starting Angle** - Where the sphere begins around its vertical axis, in degrees (default 0)
- **Ending Angle** - Where the sphere ends, in degrees (default 360). Less than 360 cuts out a wedge, like an orange with segments removed
- **Latitude Sides** - Number of segments from top to bottom (default 30; 3 to 180). More is smoother

## Tips

- 40 sides is smooth enough for most parts. Higher values create smoother surfaces but larger files
- Starting and Ending Angle cut the sphere from top to bottom, like orange segments. For a dome, use a [Half Sphere](half-sphere.md)
- Combine with [Subtract](../operations/boolean/subtract.md) to create spherical cavities

## Related

- [Half Sphere](half-sphere.md) - Just the top hemisphere
- [Torus](torus.md) - A donut shape
