## What are the brushes for?
Outfit Studio provides you with multiple brush tools that can be activated in the toolbar, the **Tool > Current Tool** menu or with the number keys. They can be used to **modify the meshes** of a project in all kinds of ways.

Most of them change their behavior while you hold down a **modifier key**, such as CTRL, ALT or SHIFT. You can **undo and redo** the changes with the CTRL+Z and CTRL+Y shortcuts.

While a slider is in edit mode, the geometry brushes change the **slider's morph** instead of the base shape.

![Brush](http://i.imgur.com/x9hrFQn.png)

## Brush Settings
Press **Space** in the viewport or click **Brush Settings** in the top toolbar to show the brush settings. By default they open next to the cursor (**Brush Settings Near Cursor** in the settings, see [[Installation and Settings]]). Press **Space** again or **Esc** to close them.

You can change the **size** of the brush circle, and the **strength**, **focus** and **spacing** of the current brush. The size is shared by all brushes, the other values are kept per brush. Every value has a slider and a field to type an exact value into. The size and strength sliders give small values more travel, so fine adjustments are easier. **Reset** restores the defaults of the current brush and the default brush size.

The focus is a **falloff for the brush stroke** from the center to the border of the circle. A higher focus means that the outer areas of the brush circle are affected stronger.

The spacing is the **amount you have to drag the mouse** for the next brush action to happen. The higher the spacing, the fewer times the brush will update as you stroke.

To change the brush size without opening the settings, hold **S** and use the mouse wheel. Hold **Shift+S** for finer steps. **Shift++** and **Shift+-** change the size, **CTRL++** and **CTRL+-** the strength.

![Brush Settings](http://i.imgur.com/fvrGByZ.png)

## Overview
#### ![Select](http://i.imgur.com/PnMwovk.png) Select Tool (0)
With this tool, you can simply click on a single shape in the viewport and it will **become the selection** for brushing and other actions.

#### ![Mask](http://i.imgur.com/vktbaTu.png) Mask Brush (1)
This brush allows you to **mask and unmask** certain parts of meshes. Hold down the ALT key to remove the mask by brushing, and the SHIFT key to smooth the mask border into a gradient.

You can also hold down the CTRL key while any of the other brushes are active to paint a mask without switching to the mask brush specifically. CTRL+ALT removes the mask.

Masked parts **can't be edited** with brushes or any of the other actions, and bone weights or slider data **won't be copied** to the masked area. Partly masked vertices are only partly affected by the brushes, but keep all of their weights during a weight copy.

#### ![Inflate](http://i.imgur.com/38zarFZ.png) Inflate Brush (2)
Using the inflate brush pushes the vertices **towards the camera**, along the normal direction of the vertex under the mouse cursor. This is the brush used most often for **fixing clipping**. Hold down the ALT key to deflate instead.

#### ![Deflate](http://i.imgur.com/Zw3NA2b.png) Deflate Brush (3)
The deflate brush does the exact opposite of the inflate brush. It pushes the vertices **away from the camera**, along the normal direction of the vertex under the mouse cursor. Hold down the ALT key to inflate instead.

#### ![Move](http://i.imgur.com/qZ5i0mo.png) Move Brush (4)
With the move brush, you can **pull the affected parts** towards a certain direction. This is a **two-dimensional move**, based on where your camera is currently facing.

#### ![Smooth](http://i.imgur.com/LeSgjbh.png) Smooth Brush (5)
This smooths out the affected area and **evens out the vertices**. Watch out for texture warping or other distortions, as there can be cases where the algorithm isn't optimal for the mesh.

Holding down the SHIFT key with any brush other than the mask and weight brushes smooths the mesh as well.

#### Undiff Brush (6)
The undiff brush can only be used while a **slider is in edit mode**. It removes the slider's morph in the brushed area, so those vertices go back to the base shape for that slider.

#### ![Weight](http://i.imgur.com/MFqYed2.png) Weight Brush (7)
The weight brush can only be selected while you're in the **bones tab** of Outfit Studio. There you can choose a bone and **edit the weighting** of it for one or multiple shapes. A **blue color** means that the weight factor is very weak, while a **red color** means it is very high.

Holding down the ALT key, you can weaken the weighting. With the SHIFT key, the brush will even out the weights and act like the smooth brush, just for weights instead.

The bones tab has these options for the weight brush:
* **Fixed Weight Brush** paints towards a fixed weight, the brush strength, instead of adding to the current weight.
* **Normalize Weights** keeps the weights of each vertex adding up to 1 while you paint. See [[Weight Normalization]].
* **X-Mirror Bone** is the bone that receives the mirrored weights while X-Mirror is on. **Auto** picks the bone with the mirrored name.

#### ![Color](https://i.imgur.com/8q7MNve.png) Color Brush (8)
The color brush can only be selected while you're in the **colors tab** of Outfit Studio. There you can choose a color for the brush and edit the vertex colors for one or multiple shapes. Hold down the ALT key to remove color. For vertex colors to work in game, they need to be enabled in the shader properties.

While you are in the **colors tab**, press **V** to pick a vertex color directly from the mesh under your cursor.

The colors tab has these options:
* **Brush Color** is the color the brush paints with.
* **Mask matching color** replaces the mask of the selected shapes with the vertices that have the hue of the brush color, so lighter and darker shades of it match too. Grey, white and black only match the exact same color. All other vertices are unmasked.
* **Edit Alpha** switches to the alpha brush, **Edit Color** back to the color brush.

#### ![Alpha](https://i.imgur.com/1kUetrF.png) Alpha Brush (9)
The alpha brush can only be selected while you're in the **colors tab** of Outfit Studio. There you can edit the vertex alpha (transparency) for one or multiple shapes. The brush makes vertices more transparent, but not below the **Clamp Max Value** (0-255) of the colors tab. Hold down the ALT key to remove alpha (make vertices opaque again). For vertex alpha to work, it needs to be enabled in the shader properties and the shape needs to have an alpha property assigned.

## Options
#### ![X-Mirror](http://i.imgur.com/Lqe91Uj.png) X-Mirror (X)
While X-Mirror is enabled, all brush actions on a mesh will be **mirrored across the X-axis** of the scene. Turn this off, if you want to edit one side at a time only.

#### ![Edit Connected Only](http://i.imgur.com/P9iQS96.png) Edit Connected Only (C)
With this option enabled, brush actions only affect vertices that are **connected to the ones under the brush** within the brush radius. Use it, if you don't want to accidentally edit a disconnected area of a mesh.

#### Restrict To Plane / Restrict To Normal
These options of the vertical toolbar also apply to the Move and Smooth brushes. **Restrict To Plane** only lets them move vertices parallel to the surface, **Restrict To Normal** only perpendicular to it. The Inflate and Deflate brushes ignore **Restrict To Plane**. With **Restrict To Normal**, they push each vertex along its own normal instead of the normal under the cursor.

#### Multiple shapes
When you have multiple shapes selected at the same time, the brushes work on **all of them at once**. Select a single shape to only edit that one.
