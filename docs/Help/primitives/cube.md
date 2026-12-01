---
title: Cube
articleKey: CubeObject3D
parent: "Primitives"
nav_order: 4
description: Add a box of any width, depth and height, with optional rounded edges.
keywords: box, block, brick, cuboid, rounded box, rectangular block
---
# Cube

A rectangular box shape with adjustable width, depth, height, and optional rounded edges. The Cube is one of the most commonly used primitives for building designs.

<!-- AUTO_IMAGE: type=shot id=primitives-cube -->
![A Cube selected in the 3D view beside its Properties panel: Width, Depth, Height and Round](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-cube.png)


## Parameters

- **Width** - Size along the X axis (default: 20mm)
- **Depth** - Size along the Y axis (default: 20mm)
- **Height** - Size along the Z axis (default: 20mm)
- **Grow Width From**, **Grow Depth From**, **Grow Height From** - Shown right beneath **Width**, **Depth** or **Height** only while that size is a formula (starts with `=`): which side stays where it is when the formula changes the size. Width: **Left**, **Center** (default) or **Right**; Depth: **Front**, **Center** (default) or **Back**; Height: **Bottom** (default), **Center** or **Top**. A size typed as a number grows from its middle, and a height from its bottom. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Round** - Off by default. Turn it on to round every edge
- **Radius** - The size of the rounding, in mm (default 3; the slider runs 0 to 20). Shown only with Round on
- **Round Segments** - How many steps make each rounded edge (default 9; the slider runs 1 to 20, and you can type up to 90). More is smoother. Shown only with Round on

## Tips

- Use a Cube as the starting point for boxes, plates, brackets, and enclosures
- Enable Round for smooth, professional-looking edges
- The Radius cannot exceed half of the smallest dimension
- Combine a Cube with [Subtract](../operations/boolean/subtract.md) to create rectangular cutouts and slots

## Related

- [Cylinder](cylinder.md) - Round column shape
- [Pyramid](pyramid.md) - Tapered four-sided shape
- [Hole](hole.md) - A cube pre-configured for boolean subtraction
