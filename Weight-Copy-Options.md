When you **copy bone weights** in Outfit Studio, an options dialog pops up. It looks like the following.

![Weight Copy Options](http://i.imgur.com/bMV8lXi.png)

Every vertex of the selected shape **takes its bone weights from the nearest reference vertices** within the **Search Radius**, at most as many as **Max Vertex Targets** is set to. Their weights are averaged by distance, so closer reference vertices count more.

In this amazingly painted example, the green circle is a vertex of the outfit, the red circles are vertices of the reference and the radius is shown in blue.

![Search Radius](http://i.imgur.com/q2yXsIk.png)

There are **5 reference vertices within the search radius**, but with a maximum of 4 vertex targets, **only the nearest 4 are used** for that outfit vertex. Check **No Target Limit** to use every reference vertex within the radius.

After the copy, the weights of each changed vertex are normalized so they add up to 1, but the number of bones per vertex isn't limited. When the file is saved, only the strongest 4 bones of each vertex are kept (for Starfield, the number its mesh file allows), see [[Weight Normalization]].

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

- **Masked vertices of the selected shapes keep their weights**, partly masked ones too. Mask the parts that already have the weights you want, like hanging parts that you weight separately or rigid pieces.
- **Masked vertices of the reference aren't copied from.** Mask a part of the reference whose weights shouldn't spread to the outfit, like the hands for long sleeves or the other leg for a skirt panel.

A vertex that only has masked reference vertices within the search radius gets no weights, the same as one that has none in range.

Each shape has its own mask, but masking with several shapes selected masks all of them, the reference included. If you only meant to mask the outfit, select the reference on its own and clear its mask before copying.
