---
title: Pyramid
articleKey: PyramidObject3D
parent: "Primitives"
nav_order: 11
description: Add a four-sided pyramid with a rectangular base and a point at the top.
keywords: square pyramid, apex, obelisk, pointed top
---
# Pyramid

A four-sided pyramid shape with an adjustable rectangular base and height.

<!-- AUTO_IMAGE: type=shot id=primitives-pyramid -->
![A Pyramid selected in the 3D view beside its Properties panel: Width, Depth and Height](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-pyramid.png)


## Parameters

- **Width** - Base size along the X axis (default: 20mm)
- **Depth** - Base size along the Y axis (default: 20mm)
- **Height** - How tall the pyramid is from base to apex (default: 20mm)
- **Grow Width From**, **Grow Depth From**, **Grow Height From** - Shown right beneath **Width**, **Depth** or **Height** only while that size is a formula (starts with `=`): which side stays where it is when the formula changes the size. Width: **Left**, **Center** (default) or **Right**; Depth: **Front**, **Center** (default) or **Back**; Height: **Bottom** (default), **Center** or **Top**. A size typed as a number grows from its middle, and a height from its bottom. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)

## Tips

- Set Width and Depth to the same value for a regular square-base pyramid
- Use different Width and Depth values for a rectangular-base pyramid
- Useful for decorative elements, rooflines, and pointed features

## Related

- [Cone](cone.md) - A round-base pointed shape
- [Wedge](wedge.md) - A triangular prism (like half a cube)
