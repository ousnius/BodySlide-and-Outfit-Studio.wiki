When you **copy bone weights** in Outfit Studio, an options dialog pops up. It looks like the following.

![Weight Copy Options](http://i.imgur.com/bMV8lXi.png)

As the description in the dialog mentions, every single vertex of the source will **spread its bone weights to the maximum amount of vertices** in the target that you set it to, provided they are within the search radius.

In this amazingly painted example, the green circle is the source vertex, the red circles are all of the target vertices and the radius is shown in blue.

![Search Radius](http://i.imgur.com/q2yXsIk.png)

There are **5 vertices within the search radius**, but with a maximum of 4 vertex targets, **only 4 of them will receive weights** from that one source. Of course, they can and will still receive weights from other sources. Check **No Target Limit** to let a source vertex spread its weights to every target vertex within the radius.

All of the weights received will be averaged out. When the file is saved, each vertex keeps at most 4 bones (for Starfield, the number its mesh file allows) and its weights are normalized, see [[Weight Normalization]].

## Bones to copy
The dialog lists the bones that can be copied. Only the checked bones are copied, **Check All** and **Uncheck All** change all of them at once. With **Shape > Copy Bone Weights** all bones are checked, with **Shape > Copy Selected Weights** only the bones selected on the bones tab.

Click a bone in the list to preview its weights on the shapes. Bones that already have weights on the selected shapes are highlighted.

## Pose
The **Pose** choice puts the meshes into a saved pose while the dialog is open, so you can check how the previewed weights deform, for example with the arms lowered. The pose is undone when the dialog closes.

## Skin transforms
If the skin coordinate system of a shape doesn't match the reference shape's, the dialog offers to **Copy skin transform from reference**. **Recalculate geometry's coordinates so it doesn't move** keeps the shape in the same place while its transform changes.

## Preview
**Preview** runs the weight copy with the current options and shows the result. Click it again after changing options to update the preview. The preview is always taken back when the dialog closes; **OK** then copies the weights, **Cancel** leaves them as they were.

## Masks
Masks are used on both sides of the copy:

- **Masked vertices of the selected shapes keep their weights.** Mask the parts that already have the weights you want, like hanging parts that you weight separately or rigid pieces.
- **Masked vertices of the reference aren't copied from.** Mask a part of the reference whose weights shouldn't spread to the outfit, like the hands for long sleeves or the other leg for a skirt panel.

A vertex that only has masked reference vertices within the search radius gets no weights, the same as one that has none in range.

Each shape has its own mask, but masking with several shapes selected masks all of them, the reference included. If you only meant to mask the outfit, select the reference on its own and clear its mask before copying.
