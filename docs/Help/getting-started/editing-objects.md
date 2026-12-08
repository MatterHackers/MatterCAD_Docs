---
title: Editing Objects
parent: "Getting Started"
nav_order: 3
description: Move, lift, turn and resize parts by dragging their handles, or click a handle and type an exact size.
keywords: move a part, drag, handles, nudge, arrow keys, right-click menu, change size, type a size, handle number
---
# Editing Objects

Select a part and handles appear on it in the 3D view: drag them to move, lift, turn and resize the part. Its settings appear in the Properties panel on the right, where you can type exact values.

On a Mac, press ⌘ (Command) wherever this page says Ctrl.

## Moving Parts

- **Drag the part** to slide it across the bed. It snaps to the snap grid (see [Camera Controls](../workspace/camera-controls.md#the-snap-button)).
- **Hold Shift while you drag** to keep the move along one direction.
- **Drag the arrow above the part** to lift it off the bed or lower it. Double-click the arrow to drop the part onto whatever is under it, or onto the bed.
- **Press the arrow keys** to nudge the selected part one snap step (at least 0.1 mm) across the bed, in the direction the key points on screen. Hold Shift for five steps, or Ctrl for a fifth of a step.
- **Press Escape during a drag** to put the part back where it was.
- For an exact position, use the [Translate](../operations/transform/translate.md) operation.

## Rotating Parts

<!-- AUTO_IMAGE: type=shot id=gs-edit-rotate -->
![A selected part being turned by its curved-arrow handle, the rotate ring around it and the angle reading -45](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-edit-rotate.png)

Drag one of the **curved-arrow handles** at the corners of the selected part. Each turns the part around one axis.

- The turn snaps to whole degrees. Move the mouse out onto the ring of marks to snap to a mark, or hold Shift to snap to 45 degrees.
- While you turn, the angle shows beside the handle. To turn by an exact angle, click the handle instead of dragging it, type the angle and press Enter (see [Typing a Size on a Handle](#typing-a-size-on-a-handle)).
- For a lasting, editable rotation, use the [Rotate](../operations/transform/rotate.md) operation.

## Resizing Parts

<!-- AUTO_IMAGE: type=shot id=gs-edit-resize -->
![A selected part with the pointer on a bottom corner handle, its size labels showing](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-edit-resize.png)

Drag one of the **small cube handles** at the bottom corners of the selected part. The opposite corner stays where it is.

- Hold Shift while you drag to keep the part's proportions.
- For exact sizes, click a handle and type the size (below), type them in the Properties panel, or use the [Scale](../operations/transform/scale.md) operation to scale each direction separately.

## Typing a Size on a Handle

<!-- AUTO_IMAGE: type=shot id=gs-edit-type-size -->
![A selected Cube after a click on the small handle on its top: the Height number 20 stays up, highlighted, ready to type over](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-edit-type-size.png)

Rest the pointer on a handle of the selected part and its number shows beside it: the size that handle changes. (The lift arrow's number is how high the part's bottom sits above the bed.) Click the handle and the number stays up, so you can let go of the mouse and use the keyboard:

- **Type a number and press Enter** to set it. The number stays up, so you can type another one.
- **Press Up or Down** to make the number 1 bigger or 1 smaller with each press. Each press is one step for Undo.
- **On a size handle, hold Shift with Enter, Up or Down** to keep the part's proportions, as Shift does while you drag.
- **Press Left or Right** to nudge the part, as when no number is up. To nudge it with Up and Down again, put the number away first: press Escape, or click the part itself.
- **Press Escape** to cancel what you are typing, and again to put the number away; the part stays selected. A click anywhere else puts the number away too.

<!-- AUTO_IMAGE: type=shot id=gs-edit-corner-numbers -->
![A selected 30 by 20 mm block after a click on its front bottom corner handle: both numbers stay up, the width 30 mm highlighted as the one typing changes, the depth 20 mm plain](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-edit-corner-numbers.png)

A corner handle shows two numbers, width and depth, and both stay up. The highlighted one is the one your typing and the Up and Down keys change; click the other number to type in it instead.

A rotate handle's number is the angle you have turned the part since you clicked the handle.

## Changing Settings

When you select a part, its settings appear in the Properties panel on the right. For example:

- A **Cube** has **Width**, **Depth** and **Height**, and **Round** with its **Radius** and **Round Segments** for rounded edges
- A **Cylinder** has **Diameter**, **Height** and **Sides**
- A **Text** part has **Text**, **Font**, **Point Size** and **Height**

Type a value, drag a slider, or type an [expression](../workspace/expressions.md) that starts with `=`, such as `=20 + 5` or `=wall_thickness * 2` (a value from a [Variable Sheet](../workspace/variable-sheet.md)).

## Parts Inside Parts

A group or an operation holds other parts. To change one of them:

1. Double-click the group or operation in the 3D view (or in the Design tree), or right-click it and choose **Edit Children**.
2. Select and change the part you want.
3. Click **‹ Back** at the top of the 3D view (or the design's name in the line above the Design tree) to go back out.

## The Right-Click Menu

Right-click a part to select it and open its menu. On a touch screen, hold a finger still on the part instead:

- **Hide**, **X-ray** and **Lock** (see [Lock and Hide](../workspace/lock-hide.md))
- **Rename** (or press F2)
- **Hide Others** and **Edit Children**
- **Modify** - every operation you can use on this part
- **Cut**, **Copy**, **Paste** and **Paste Into**
- **Save As** and **Export** - save or export just this part
- **Help Docs** - the help page for this kind of part, when there is one
- **Remove**

Right-click the empty bed (or hold a finger on it) for **Save**, **Save As**, **Export**, **Reload**, **Cut**, **Copy**, **Paste**, **Arrange All Parts**, **Measure**, **Show All**, **Unlock All** and **Clear Bed**.

## Tips

- Shift-click more parts to select several, then move or change them together. See [Selection](../workspace/selection.md).
- Press G to group the selected parts, and Shift+G to ungroup.
- Press Ctrl+Z to undo any change.
- Use [Align](../operations/placement/align.md) to line parts up against each other.
- Press Space to clear the selection.

## Related

- [Viewport Navigation](viewport-navigation.md) - Turn, move and zoom the view
- [Selection](../workspace/selection.md) - How selecting works
- [Transform Operations](../operations/transform/index.md) - Exact moves, turns and sizes
- [Keyboard Shortcuts](../workspace/keyboard-shortcuts.md) - Every shortcut
