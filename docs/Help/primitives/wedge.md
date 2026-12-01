---
title: Wedge
articleKey: WedgeObject3D_2
parent: "Primitives"
nav_order: 18
description: Add a wedge, a box cut corner to corner, for ramps, slopes and supports.
keywords: ramp, slope, incline, triangle, angled block, gusset
---
# Wedge

A triangular prism shape -- like a cube cut diagonally from one edge to the opposite edge. Useful for ramps, supports, and angled surfaces.

<!-- AUTO_IMAGE: type=shot id=primitives-wedge -->
![A Wedge selected in the 3D view, its slope toward you, beside its Properties panel: Width, Depth, Height and Round](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-wedge.png)


## Parameters

- **Width** - Size along the X axis (default: 20mm)
- **Depth** - Size along the Y axis (default: 20mm)
- **Height** - How tall the wedge is at its tallest point (default: 20mm)
- **Grow Width From**, **Grow Depth From**, **Grow Height From** - Shown right beneath **Width**, **Depth** or **Height** only while that size is a formula (starts with `=`): which side stays where it is when the formula changes the size. Width: **Left**, **Center** (default) or **Right**; Depth: **Front**, **Center** (default) or **Back**; Height: **Bottom** (default), **Center** or **Top**. A size typed as a number grows from its middle, and a height from its bottom. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Round** - Shapes the sloped face: **None** (default) keeps it flat, **Up** bulges it outward in a curve, **Down** curves it inward
- **Round Segments** - How many steps make the curved face (default 15; 2 to 90). More is smoother. Shown only with Round set to Up or Down

## Tips

- Wedges are great for creating ramps, angled brackets, and support structures
- Use Round **Down** for a curved ramp, or **Up** for a quarter-round molding

## Related

- [Half Wedge](half-wedge.md) - A ridge with two sloped sides
- [Pyramid](pyramid.md) - A four-sided pointed shape
- [Cube](cube.md) - A rectangular box
