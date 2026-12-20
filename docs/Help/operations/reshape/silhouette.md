---
title: Silhouette
articleKey: SilhouetteObject3D
parent: "Reshape Operations"
grand_parent: "Operations"
nav_order: 13
description: Get the flat 2D outline of a part as seen from straight above, holes included where you can see through it.
keywords: outline from above, footprint, top view, shadow, projection, plan view, silhouette path, pocket outline
---
# Silhouette

Silhouette makes the **outline of a part seen from straight above**: a flat 2D path of everything you would see looking down on it. Use it to make a pocket a part can drop into, a footprint to cut or emboss, or a base shaped exactly like the part.

<!-- AUTO_IMAGE: type=shot id=silhouette -->
![A Silhouette selected: the flat outline seen from above of a ball standing on a block, a rectangle with the ball's round outline merged into it where it overhangs, beside its Properties panel](https://matterhackers.github.io/MatterCAD_Docs/assets/silhouette.png)

Unlike [Slice to Path](slice-to-path.md), which takes the outline at one height, Silhouette looks at the whole part from above, so it gets the outline of its widest parts, whatever height they are at. A ball gives a circle as wide as the ball's middle, not the small circle you would get slicing near its top. That is why a pocket made from a Silhouette always lets its part drop in: even when the part sits so deep in the pocket that its widest point is below the top edge, the opening is as wide as that widest point.

Nothing is removed from the source. The solid goes in and an outline comes out; the original is kept underneath and hidden, and the outline follows it when the part changes.

## How to Use

1. Select one or more solids
2. Click **Silhouette** in the Deform group of the toolbar
3. Apply a path operation to the result -- [Linear Extrude](../path/linear-extrude.md) gives it height again, as a straight-sided block of the part's outline

The outline lies flat at the bottom of the Silhouette: at height zero of the Silhouette itself, wherever you move it. Turning or tilting the part before Silhouette changes the outline: a cylinder standing up gives a circle, the same cylinder lying on its side gives a rectangle.

## What Counts as Seen

- **Holes** show only where you can see through the part from above. A washer gives a ring. A hole drilled in from the side, which you cannot see from above, leaves no hole in the outline
- **Several parts** give one outline of all of them together. Parts that overlap from above merge into one shape; parts apart stay separate shapes
- **Hole parts** beside solids are left out, since a loose hole cuts nothing until it is grouped. A Hole selected on its own is outlined, so you can take the outline of a hole shape too
- Silhouette works on **solids**. A path or a picture has no solid to look at, so Silhouette asks for a solid instead. Extrude a path first if you want its outline; turn a picture into a solid with [Image Converter](../image/image-converter.md), or with [Image to Path](../image/image-to-path.md) and then Linear Extrude

## In a Node Graph

Silhouette takes parts on its **Source** and gives the outline as a path, ready for a Linear Extrude or another path node. Growing the part with [Dilate](dilate.md) first gives a slightly larger outline, which is how a pocket gets room around its part. When nothing reaches its Source -- an empty part slot -- it passes nothing on, and the rest of the graph still builds.

## Tips

- For a pocket a part can be lifted out of, use Silhouette, then Linear Extrude, then subtract the result: the walls go straight down, so nothing overhangs the part
- **Apply** turns the result into an editable [Custom Path](../../2d-paths/custom-path.md), which you can then reshape point by point
- The outline is accurate to well under a thousandth of a millimetre; points that lie in a straight line are merged, so a box gives exactly four corners

## Related

- [Slice to Path](slice-to-path.md) - The outline at one height, where a plane crosses the part
- [Linear Extrude](../path/linear-extrude.md) - Give the outline height
- [Dilate](dilate.md) - Grow a part before taking its outline
- [Custom Path](../../2d-paths/custom-path.md) - What an applied Silhouette becomes
