---
title: Cylinder
articleKey: CylinderObject3D
parent: "Primitives"
nav_order: 5
description: Add a round column of any diameter and height for pins, rods, posts and round holes.
keywords: rod, pin, post, column, peg, hexagon prism
---
# Cylinder

A round column shape with configurable diameter, height, and number of sides. The Cylinder is essential for creating pins, rods, holes, and round features.

<!-- AUTO_IMAGE: type=shot id=primitives-cylinder -->
![A Cylinder selected in the 3D view beside its Properties panel: Diameter, Height, Sides and Advanced, with the line saying Advanced gives more options](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-cylinder.png)


## Parameters

- **Diameter** - The width from one side to the opposite side, in mm (default 20)
- **Height** - How tall the cylinder is, in mm (default 20)
- **Grow From** - A grid of nine dots shown right beneath **Diameter** only while it is a formula (starts with `=`): click the side or corner that stays where it is when the formula changes the size (**Center**, the middle dot, is the default; the back is the top row). A diameter typed as a number grows from the middle. If Advanced makes **Diameter Top** the wider one, the grid moves beneath Diameter Top. **Height** gets **Grow Height From** (**Bottom**, the default, **Center** or **Top**) the same way. The sides are the part's own, so a turned part grows along its own sides. See [Where a Shape Sits](index.md#where-a-shape-sits)
- **Sides** - Number of segments around the perimeter (default 40; 3 to 360). Lower values create polygonal shapes (e.g., 6 for a hexagon)
- **Advanced** - Off by default. Turn it on for the options below

### Advanced Parameters

- **Diameter Top** - The diameter of the top, in mm (default 20). It is separate from Diameter, so changing Diameter leaves it alone; set it differently for a tapered shape
- **Starting Angle** - Where the cylinder begins around its axis, in degrees (default 0; 0 to 359). Use with Ending Angle to create partial cylinders
- **Ending Angle** - Where the cylinder ends, in degrees (default 360). Less than 360 makes a pie-slice shape

## Tips

- Set Sides to a low number to create regular polygons -- 6 for hexagons, 8 for octagons, etc.
- Use different Diameter and Diameter Top values to create truncated cones and tapered shapes
- Set Starting and Ending Angles to create pie-slice or arc shapes
- For a round hole, set a Cylinder's **Output** to **Hole**, or cut it out with [Subtract](../operations/boolean/subtract.md)

## Related

- [Cone](cone.md) - A cylinder that tapers to a point
- [Half Cylinder](half-cylinder.md) - A cylinder cut in half lengthwise
- [Tube](ring.md) - A hollow cylinder
