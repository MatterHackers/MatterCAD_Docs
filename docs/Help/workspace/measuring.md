---
title: Measuring
parent: "Workspace"
nav_order: 26
description: Measure your parts in the 3D view with the Measure button on the toolbar, without adding anything to the design.
keywords: measure, ruler, distance, how big, size, dimensions, volume, caliper, gap, touching
---
# Measuring

The **Measure** button measures your parts right in the 3D view: where a corner is, how far apart two points are, and how big a part is. Measuring is only a way of looking. It adds nothing to your design, nothing goes into Undo, and your design isn't marked as changed.

To keep a measurement in your design, where it follows the parts as they change, click **Keep** (see [Keeping It in Your Design](#keeping-it-in-your-design)).

## Starting and Stopping

- Click the ruler button, **Measure**, on the toolbar, right after **Arrange All Parts**. It stays pressed until you stop.
- Or right-click an empty spot of the bed and choose it from the menu.
- Or type its name in the search box and pick it from the actions.
- On a phone, tap **Tools**, then **Measure**.

A bar shows at the top of the 3D view with what to do. To stop, click **Done** on the bar, press **Escape**, or click the ruler button again. If Exploded View is on, it is turned off first, so you see the parts where they really are.

## Pointing and Clicking

Move the pointer over a part. MatterCAD lights what a click would pick, and a small label names it:

- **Corner** - a corner of a part, shown as a dot.
- **Edge** - a whole sharp edge, lit with its length, such as **Edge 40 mm**. A curved edge that follows a circle shows its radius, **Edge R 5 mm**.
- **Face** - a flat face, lit with its size, such as **Face 40 × 30 mm**. A face that isn't a rectangle shows its area.
- **Surface** - a point on a part's surface.
- **Hole**, **Cylinder** or **Round** - a hole, a peg or rod, or a rounded edge, with its rims and centre line lit. The label gives its size: **Hole Ø 5 mm** is a 5 mm hole, and a rounded edge shows its radius, **Round R 2 mm**.

Corners and edges are easy to hit: the pointer catches one a few pixels away. Hidden and locked parts are passed over.

Dragging still turns the view, so you can turn the part to reach the far side between clicks. Clicking empty space clears the measurement and leaves the Measure bar open.

On a touch screen, tap where you want to measure.

## Holes and Rounds

Point at the inside wall of a hole, the side of a peg or a rounded edge and click. The panel shows its **Diameter**, **Radius** and **Depth** (for a hole) or **Length**, then the **X**, **Y** and **Z** of its centre.

Click a second hole to read the distance **Center to center**, split into how far it goes along X, Y and Z. When both holes point the same way, it is the distance between their centre lines, so two holes of different depths still read their spacing.

MatterCAD only gives a radius it can prove from the part's facets. On a surface that isn't one round shape, such as a ball, a cone or a scanned part, the click reads the point you clicked and a note under the numbers says why there is no radius. A flat face beside a rounded edge reads as a face. A part stretched more one way than another turns its holes into ovals, which have no single radius either.

On a touch screen, just tap the hole; on a big part you may see "Measuring the part..." for a moment first.

Click **Keep** to keep a hole-to-hole measurement in your design. It stays on the holes' centres when the part moves or turns, and reads **Center to center** when selected. If you later stretch the part unevenly, it says the hole is now an oval; undo the stretch and it reads again.

## Faces, Edges and Angles

Click a face or an edge to see its numbers, followed by the X, Y and Z of the point you clicked, so clicking a top reads its height. A face shows its size and **Area** (holes in it left out), and an edge its **Length**. A curved edge shows a radius only when its points prove a circle, so a bend of two pieces shows its length only.

Click two to measure between them:

- Two flat faces that face the same or opposite ways show the **Gap** between them, such as a wall's thickness or a slot's width. So do two parallel straight edges, such as a slot's two rims.
- Two faces at an angle show the **Angle**, drawn as an arc where they meet. It is the angle inside the part: a 45° chamfer against the top it cuts reads 135°.
- Two straight edges that meet, or would if they kept going, show the angle between them.
- A hole and a face its centre line runs along (a hole and the plate's end) show **Center to face**, and a hole and an edge show **Center to edge**.
- Two things that lie on one another, such as two clicks on one face or the tops of two boxes of the same height, show the distance between the two points you clicked.
- Anything else shows the **Shortest distance**, and a note under the numbers says so. On a big part it may take a moment to appear.

Click **Keep** to keep any of these. A kept angle's label shows its degrees, and a kept gap follows the faces when the part changes size.

## Point to Point

To measure the distance between two points:

1. Click the first point. A panel beside it shows its **X**, **Y** and **Z**. Z is its height above the bed.
2. Click the second point. A line is drawn between the two, and the panel shows the **Distance** between them.
3. The distance is also split into how far it goes along **X**, **Y** and **Z**. Each part is drawn as its own line in the colour of that axis (the same colours as the bed's grid), with its length on it when there's room. Every length is always in the panel. A part of no length is left out: two corners side by side along X read only the X length.

A third click starts a new measurement from that point.

## What a Part Reads

When your first click lands on a part, the panel also shows the whole part's numbers:

| Row | What it is |
|-----|------------|
| **Size** | The part's width, depth and height (along X, Y and Z), for example "40 x 30 x 25 mm" |
| **Volume** | How much space the part takes, for example "30 cm³" |
| **Surface area** | The area of all of the part's surface, for example "5900 mm²". This includes the walls of any hollow inside it |
| **1 piece**, **2 pieces**, ... | How many separate pieces the part is |

The part measured is the one a click there would select: clicking a part inside a group measures the whole group. With several parts selected together, clicking one of them measures just that one.

The size shows at once. A big part's volume, area and pieces can take a moment, and the panel says "Measuring the part..." until they arrive. In the desktop app you can keep working meanwhile. In the browser, the page keeps drawing while a part with many holes is measured; on a part with hundreds of holes it can still stop for a moment while the holes are cut out. Clicking a second point or closing the bar stops the measuring.

The numbers follow the design. If the part changes after you click it (Undo, a new size in Properties, an edit by the AI), it is measured again. If it is deleted, its numbers go away and the point you clicked stays.

The numbers are in the design's units. A millimetre design gives volume in cm³ (1 cm³ is 1000 mm³) and area in mm². An inch design gives in³ and in².

These are the same numbers the AI reads when it measures a part, so you and the AI see one answer.

### Notes Under the Numbers

- **"Its pieces don't touch each other."** The part is more than one piece, for example "2 pieces". Check that this is what you meant: parts in a group that don't touch stay separate pieces when you export them.
- **"This part is only holes: these are the holes' numbers."** A part made only of holes has nothing solid of its own. Its numbers are the size of the holes, as if they were solid.
- **"This part has gaps in its surface, so it has no volume."** The part's surface isn't closed, so it has no inside to measure. Its size and surface area still show. To close the gaps, click **Done** (while measuring, a click measures rather than selects), select the part, then click [Repair](../operations/mesh/repair.md) in the Mesh group of the toolbar. Then measure it again.
- **"This part has no solid to measure."** An empty group, or a Variable Sheet, has no shape, so no numbers are shown.
- **"This part couldn't be measured."** MatterCAD couldn't combine the part's shapes to measure them, usually because one of them is broken. Click **Done**, select the part, click [Repair](../operations/mesh/repair.md) in the Mesh group of the toolbar, then measure it again.

## Between Two Parts

When your two clicks land on two different parts, the panel also says how those parts sit against each other:

- **Gap** - the shortest distance between the two parts, for example "Gap 5 mm".
- **Touching** - the parts meet without going into each other, like a part resting on another.
- **Overlapping** - the parts share space: part of one is inside the other. A note says when one part is wholly inside the other.

The view marks the closest place on each part with a dot, with a line between them. This is a quick way to check a part you dropped onto another: **Touching** means it sits on top, **Overlapping** means it sank in.

The gap is measured between the parts' surfaces, with holes cut, so it does not depend on where you clicked. It follows the design the same way a part's numbers do, and it is the same answer the AI gets when it measures two parts.

The two parts are the ones your clicks would select. Two clicks on two parts inside the same group measure between those two parts, so you can check that a grouped lid sits on its base, with any holes the group cuts already cut; the first click's panel still shows the whole group. When one click lands inside a smaller group within that group, the gap is to that whole smaller group.

Two clicks on the same part, or on parts made by Combine, Subtract, Array or another operation, measure one part, so only the distance between the points shows. The same goes for two parts inside a group set to be a hole, or inside a group whose hole still shows uncut in the view.

### Notes Under the Gap

- **"One of these parts is only holes: this is where its holes are."** A part made only of holes is measured as if its holes were solid, so the gap is to where the holes are.
- **"One of these parts has no solid to measure a gap to."** An empty group, or a Variable Sheet, has no shape, so there is no gap to show.
- **"The gap between these parts couldn't be measured."** MatterCAD couldn't combine one of the parts' shapes, usually because one is broken. Click **Done**, select each part, click [Repair](../operations/mesh/repair.md) in the Mesh group of the toolbar, then measure again.

## Keeping It in Your Design

Once you've clicked two points, a **Keep** button shows on the bar. Click it to add the line and its number to your design as a [Measure Tool](measure-tool.md). The bar closes and the new tool is selected. One Undo takes it away again.

A kept line stays on what you clicked. Move a part, change its size, or undo a change, and the line and its number follow. A point on one of an Array's copies follows that copy when you change the Array's spacing or count. Two points on two different parts keep the gap between those parts. Putting the parts in an Align, Translate or other operation, and later clicking **Apply** or **Cancel** on it (or Ungroup), keeps the line on the same parts.

A kept line also stays on what you see when a part goes into an operation that makes something new from it:

- After [Repair](../operations/mesh/repair.md), the line measures the repaired part.
- In a Select Child, it measures the part while the Select Child shows it. When it shows another part, the line says it lost what it was on.
- A hole cut through the part, or an Array of it, keeps the line on the part (on the copy in the part's place).
- A part **Hold Z to 0** brings down is measured where it now is.
- A Combine keeps a line between corners that are still corners of the result.

Undo gives back the earlier reading. A line is never moved onto a part you made with Duplicate.

If a part it was on is deleted (or is an Array copy the Array no longer makes), or the corner or edge it was on is gone, the number is replaced by "This measurement lost what it was on: measure again". Undo the change to bring the number back, or delete the tool and click two new points.

If one of the two parts of a kept gap gets a broken surface, so its shape can no longer be made into one solid, the line says "Can't measure: broken surface" instead of an old number, and the selected tool's panel says what to do. Take the broken piece out and the gap comes back. Or select the broken part and click [Repair](../operations/mesh/repair.md) in the Mesh group of the toolbar: the gap reads again.

If you click **Keep** while the AI is changing the design, nothing is kept and a message says so. Measuring stays open with your two points, so click **Keep** again when the AI finishes.

While measuring, the numbers and notes of kept measurements and Descriptions don't get in the way: a click on a corner under one of them picks the corner.

## Copying a Number

Click any number in the panel to copy it. The panel says "Copied" with the number, and you can paste it into a field, a note or a message. Clicking a number doesn't pick a point.

## Related

- [Measure Tool](measure-tool.md) - Keep a measurement in your design
- [Camera Controls](camera-controls.md) - The cube and the buttons around it, view styles and units
- [Section View](section-view.md) - Cut the design open to see inside
