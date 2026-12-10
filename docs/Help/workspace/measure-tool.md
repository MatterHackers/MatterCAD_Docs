---
title: Measure Tool
articleKey: MeasureToolObject3D
parent: "Workspace"
nav_order: 7
description: Keep a measurement in your design that follows its parts as they move and change.
keywords: ruler, dimension, caliper, how big, size check, length, keep, kept measurement
---
# Measure Tool

The Measure Tool keeps a measurement in your design: a line between two points with its distance on it. It is saved with the design and is never exported.

<!--  Screenshot showing the Measure Tool with a distance measurement displayed between two points -->
<!-- AUTO_IMAGE: type=shot id=workspace-measure-tool -->
![The Measure Tool selected, its marker outlined on the bed: a line from the cube's top corner to the astronaut's chest, a sphere at each end, and the distance between them shown on the line](https://matterhackers.github.io/MatterCAD_Docs/assets/workspace-measure-tool.png)


## How to Use

The easiest way to get one is to measure first: click **Measure** on the toolbar, click two points, then click **Keep** on the Measure bar (see [Measuring](measuring.md#keeping-it-in-your-design)).

A Measure Tool made with Keep stays on the parts you clicked. When a part moves or changes size, the line and the distance follow it. A point on one of an Array's copies follows that copy when you change the Array. Two points on two different parts keep the gap between them. Putting its parts in an operation, then clicking **Apply** or **Cancel** on it, keeps it on the same parts. If a part it was on is deleted (or is an Array copy the Array no longer makes), or the corner or edge it was on is gone, the distance is replaced by "This measurement lost what it was on: measure again": undo the change, or delete the Measure Tool and measure again.

If one of its two parts gets a broken surface, so the gap can't be measured, the line says "Can't measure: broken surface" and the selected tool's panel says what to do: repair the part, then measure again and click **Keep** (see [Measuring](measuring.md#keeping-it-in-your-design)).

You can also place one by hand:

1. Open the Tools group in the library and drag **Measure Tool** onto the bed
2. Drag the two spheres to the locations you want to measure between
3. The distance is drawn in the viewport, on the line between them

Drop a sphere on a part and that end sits on the corner, edge or surface it landed on, and follows that part from then on. Dropped over empty space, it stays where you leave it.

Select a Measure Tool to see the distance split into its X, Y and Z lengths, drawn in the axis colours, with a panel of the numbers beside its end, as while measuring. When nothing is selected, it shows just its line and its distance.

## Parameters

- **Distance** - The straight-line distance between the two points, or for a kept measurement between two parts the gap between them, shown read-only in the Properties panel. It is the same number the viewport draws. While the measurement is lost, or the gap can't be measured, it shows no number
- **Reset** - A button that puts the two ends back to their starting positions and clears the reading

## Tips

- Use this to verify dimensions before you export
- The Measure Tool measures the straight-line distance between its two ends, whatever is in between
- Dragging a sphere is undoable, so you can step back to a previous measurement
- The Measure Tool is left out of STL, 3MF and OBJ exports, so you can leave it in your design

## Related

- [Measuring](measuring.md) - Measure with the Measure button on the toolbar, and keep a measurement with Keep
- [Description](description.md) - Place a Markdown note in the scene
- [Scale](../operations/transform/scale.md) - Resize objects to exact dimensions
- [Editing Objects](../getting-started/editing-objects.md) - View and edit object dimensions in the Properties panel
