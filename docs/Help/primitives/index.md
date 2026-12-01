---
title: Primitives
has_children: true
nav_order: 7
description: "Find the basic 3D shapes to build designs from: boxes, cylinders, spheres, text and more."
keywords: shapes, basic shapes, building blocks, 3d shapes, solids
---
# Primitives

MatterCAD's 3D primitive shapes are the building blocks for your designs. Add one from the **3D Primitives** folder (in the Library, or under **Add to Bed**), or from the favorites bar down the left side of the design, then change its settings in the Properties panel to get the exact shape you need.

<!-- AUTO_IMAGE: type=shot id=primitives-index-library -->
![The Library's 3D Primitives folder: a thumbnail and name for each shape it holds, from Cube to 3D Curve](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-index-library.png)



## 3D Primitives

In the order the 3D Primitives folder lists them:

- [Cube](cube.md) - A box shape with adjustable width, depth, height, and optional rounding
- [Hole](hole.md) - A cube that cuts away whatever it overlaps when combined
- [Pyramid](pyramid.md) - A four-sided pyramid with adjustable base and height
- [Wedge](wedge.md) - A triangular prism shape, a ramp
- [Half Wedge](half-wedge.md) - A ridge with two sloped sides
- [Text](text.md) - 3D lettering in MatterCAD's fonts
- [Cylinder](cylinder.md) - A round column with configurable diameter, height, and sides
- [Cone](cone.md) - A tapered cylinder that comes to a point
- [Half Cylinder](half-cylinder.md) - A cylinder cut in half lengthwise
- [Torus](torus.md) - A donut shape with inner and outer diameter control
- [Tube](ring.md) - A hollow cylinder with inner and outer diameters
- [Sphere](sphere.md) - A round ball with adjustable diameter and detail level
- [Half Sphere](half-sphere.md) - The top half of a sphere
- [Image Converter](../operations/image/image-converter.md) - Turn a picture into a solid shape
- [3D Curve](../operations/path/curve-3d.md) - A curve through points in space, for Sweep and other operations


## Where a Shape Sits

A new shape stands on the bed: its bottom is at Z 0. A [Translate](../operations/transform/translate.md) moves the whole shape by its **Translation**, so for a shape centered at X 0, Y 0, the Translation's X and Y say where the shape's center goes and its Z says how high its bottom sits.

When you type a new number for a shape's size, it grows the same amount on each side, so its middle stays where it is, and a new height keeps its bottom where it is, so a taller part grows upward.

### Choosing Which Side Stays Put

A size you give a formula (a value that starts with `=`, such as `=20+10` or `=case_width` from a [Variable Sheet](../workspace/variable-sheet.md)) can keep one side in place instead. While a size holds a formula, a choice shows right beneath it in the Properties panel:

- **Grow Width From**, beneath **Width**: **Left**, **Center** or **Right**
- **Grow Depth From**, beneath **Depth**: **Front**, **Center** or **Back**
- **Grow Height From**, beneath **Height**: **Bottom**, **Center** or **Top**

Pick the side that must not move. **Left** keeps the left side where it is, so the part grows to the right; **Bottom** keeps it standing on the same floor. **Center** grows it the same amount both ways. Width and depth start at **Center**, height at **Bottom**.

<!-- AUTO_IMAGE: type=shot id=primitives-grow-from-width -->
![A Cube whose Width is the formula =20+10, with Grow Width From right beneath it: Left, Center and Right](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-grow-from-width.png)

A diameter grows a round shape in width and depth at once, so beneath a **Diameter** (or a Tube's or Torus's **Outer Diameter**) that holds a formula is one **Grow From** grid of nine dots instead, seen from above with the back on the top row. Click the side or corner that must stay put; rest the pointer on a dot to see its name, such as **Back Left**. The middle dot is **Center**.

<!-- AUTO_IMAGE: type=shot id=primitives-grow-from-diameter -->
![A Cylinder whose Diameter is the formula =20+10, with the Grow From grid of nine dots right beneath it](https://matterhackers.github.io/MatterCAD_Docs/assets/primitives-grow-from-diameter.png)

Good to know:

- A size typed as a plain number shows no choice and always grows from its middle (a height from its bottom). Your choice is kept: type a formula into that size again and it comes back.
- The sides are the part's own, so a part you have turned grows along its own sides.
- A size that doesn't move the part's outside has no choice: a Tube's or Torus's **Inner Diameter**, and the narrower of a Cylinder's **Diameter** and **Diameter Top**.
- In a [node graph](../workspace/node-graphs.md), a size wired from another node counts as a formula. A shape's node card shows a size's Grow From rows, each with its own socket, while that size holds a formula or is wired. A Grow From row whose own socket is wired always shows.

This is how a part pressed against a wall stays against it when a formula makes it bigger: keep the side that touches the wall.

## Other Shapes

These come from other places:

- [Braille](braille.md) and [Braille Card](braille-card.md) - Raised Braille, from **Included > Design Apps**
- [QR Code](qr-code.md) - A QR code picture plate, from **Included > Tools**
- [Image Object](image-object.md) - A picture you drop on the 3D view, the input for the image operations
- [SVG Object](svg-object.md) - What an .svg file opens as: solid parts or flat paths
