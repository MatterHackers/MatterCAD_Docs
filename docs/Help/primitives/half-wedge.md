---
title: Half Wedge
articleKey: HalfWedgeObject3D
parent: "Primitives"
nav_order: 8
description: Add a ridge shaped like a roof, with two slopes meeting at a peak.
keywords: roof, ridge, peak, triangular prism, gable, a-frame
---
# Half Wedge

A ridge: a triangular prism whose two sloped sides meet at a peak centered across its Width, like a roof. Useful for roof shapes, ridges and pointed features.

<!-- AUTO_IMAGE: type=shot id=primitives-half-wedge -->
![A Half Wedge selected in the 3D view beside its Properties panel: Width, Depth and Height](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-half-wedge.png)


## Parameters

- **Width** - Size along the X axis, across the two slopes, in mm (default 20)
- **Depth** - Size along the Y axis, the length of the ridge, in mm (default 20)
- **Height** - How tall the peak is, in mm (default 10)
- **Grow Width From**, **Grow Depth From**, **Grow Height From** - Shown right beneath **Width**, **Depth** or **Height** only while that size is a formula (starts with `=`): which side stays where it is when the formula changes the size. Width: **Left**, **Center** (default) or **Right**; Depth: **Front**, **Center** (default) or **Back**; Height: **Bottom** (default), **Center** or **Top**. A size typed as a number grows from its middle, and a height from its bottom. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)

## Tips

- For a single slope, like a ramp, use a [Wedge](wedge.md)
- Combine with other shapes to create angled transitions

## Related

- [Wedge](wedge.md) - A full triangular prism
- [Pyramid](pyramid.md) - A four-sided pointed shape
- [Half Cylinder](half-cylinder.md) - A cylinder cut in half
