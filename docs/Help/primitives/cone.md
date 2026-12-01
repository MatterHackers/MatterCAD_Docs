---
title: Cone
articleKey: ConeObject3D
parent: "Primitives"
nav_order: 3
description: Add a cone, a round shape that comes to a point, for tips, funnels and spikes.
keywords: point, spike, funnel, tapered cylinder, tip, truncated cone
---
# Cone

A tapered cylinder that comes to a point at the top. Useful for creating pointed features, funnels, and chamfers.

<!-- AUTO_IMAGE: type=shot id=primitives-cone -->
![A Cone selected in the 3D view beside its Properties panel: Diameter, Height and Sides](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-cone.png)


## Parameters

- **Diameter** - The width across the base (default: 20mm)
- **Height** - How tall the cone is (default: 20mm)
- **Grow From** - A grid of nine dots shown right beneath **Diameter** only while it is a formula (starts with `=`): click the side or corner that stays where it is when the formula changes the size (**Center**, the middle dot, is the default; the back is the top row). A diameter typed as a number grows from the middle. **Height** gets **Grow Height From** (**Bottom**, the default, **Center** or **Top**) the same way. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Sides** - Number of segments around the perimeter (default: 40)

## Tips

- For a truncated cone (flat top instead of a point), use a [Cylinder](cylinder.md) with Advanced mode and set different Diameter and Diameter Top values
- Cones are useful for creating chamfered edges when combined with [Subtract](../operations/boolean/subtract.md)

## Related

- [Cylinder](cylinder.md) - A round column without taper
- [Pyramid](pyramid.md) - A four-sided pointed shape
