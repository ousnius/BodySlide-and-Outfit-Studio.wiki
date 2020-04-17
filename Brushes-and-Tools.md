## What are the brushes for?
Outfit Studio provides you with multiple brush tools that can be activated in the toolbar or menu bar. They can be used to **modify the meshes** of a project in all kinds of ways.

Most of them change their behavior while you hold down a **modifier key**, such as CTRL, ALT or SHIFT. You can **undo and redo** the changes with the CTRL+Z and CTRL+Y shortcuts.

![Brush](http://i.imgur.com/x9hrFQn.png)

## Brush Settings
You can **expand the settings panel** for brushes by clicking on **Brush Settings** at the top of the Outfit Studio frame. In here you can change the size of the brush circle, the strength and focus of the effect, and the spacing between brush actions.

The focus is a **falloff for the brush stroke** from the center to the border of the circle. A higher focus means that the outer areas of the brush circle are affected stronger.

The spacing is the **amount you have to drag the mouse** for the next brush action to happen. The higher the spacing, the fewer times the brush will update as you stroke.

![Brush Settings](http://i.imgur.com/fvrGByZ.png)

## Overview
#### ![Select](http://i.imgur.com/PnMwovk.png) Select Tool (0)
With this tool, you can simply click on a single shape in the viewport and it will **become the selection** for brushing and other actions.

#### ![Mask](http://i.imgur.com/vktbaTu.png) Mask Brush (1)
This brush allows you to **mask and unmask** certain parts of meshes. Hold down the ALT key to remove the mask by brushing.

You can also hold down the CTRL key while any of the other brushes are active to paint a mask without switching to the mask brush specifically.

Masked parts **can't be edited** with brushes or any of the other actions, and bone weights or slider data **won't be copied** to the masked area.

#### ![Inflate](http://i.imgur.com/38zarFZ.png) Inflate Brush (2)
Using the inflate brush pushes the vertices **towards the camera**, along the normal direction of the vertex under the mouse cursor. This is the brush used most often for **fixing clipping**. Hold down the ALT key to deflate instead.

#### ![Deflate](http://i.imgur.com/Zw3NA2b.png) Deflate Brush (3)
The deflate brush does the exact opposite of the inflate brush. It pushes the vertices **away from the camera**, along the normal direction of the vertex under the mouse cursor.

#### ![Move](http://i.imgur.com/qZ5i0mo.png) Move Brush (4)
With the move brush, you can **pull the affected parts** towards a certain direction. This is a **two-dimensional move**, based on where your camera is currently facing.

#### ![Smooth](http://i.imgur.com/LeSgjbh.png) Smooth Brush (5)
This smooths out the affected area and **evens out the vertices**. Watch out for texture warping or other distortions, as there can be cases where the algorithm isn't optimal for the mesh.

#### ![Weight](http://i.imgur.com/MFqYed2.png) Weight Brush (6)
The weight brush can only be selected while you're in the **bones tab** of Outfit Studio. There you can choose a bone and **edit the weighting** of it for one or multiple shapes. A **blue color** means that the weight factor is very weak, while a **red color** means it is very high.

Holding down the ALT key, you can weaken the weighting. With the SHIFT key, the brush will even out the weights and act like the smooth brush, just for weights instead.

#### ![Color](https://i.imgur.com/8q7MNve.png) Color Brush (7)
The color brush can only be selected while you're in the **colors tab** of Outfit Studio. There you can choose a color for the brush and edit the vertex colors for one or multiple shapes. For vertex colors to work, they need to be enabled in the shader properties.

#### ![Alpha](https://i.imgur.com/1kUetrF.png) Alpha Brush (8)
The alpha brush can only be selected while you're in the **colors tab** of Outfit Studio. There you can edit the vertex alpha (transparency) for one or multiple shapes. For vertex alpha to work, it needs to be enabled in the shader properties and the shape needs to have an alpha property assigned.

#### ![Collapse Vertex](https://i.imgur.com/xRYZ0kG.png) Collapse Vertex
This tool allows you to click on a mesh vertex to delete. The vertex must have no more than three connections to other vertices. If it has exactly three connections, a triangle is added connecting them, so no hole is created.

Before  
![Before](https://i.imgur.com/pk6gzG4.png)  
After  
![After](https://i.imgur.com/o0vfLx6.png)

Before  
![Before](https://i.imgur.com/AGbioQx.png)  
After  
![After](https://i.imgur.com/EE1Z83T.png)

#### ![Flip Edge](https://i.imgur.com/mS4jfga.png) Flip Edge
This tool allows you to click on a mesh edge to flip. The edge must not be on the boundary of the surface or on a weld. The two triangles to either side of the edge are replaced with two new triangles such that the opposite pair of vertices is connected.

Before  
![Before](https://i.imgur.com/ghQwnKF.png)  
After  
![After](https://i.imgur.com/OiHwAIb.png)

#### ![Split Edge](https://i.imgur.com/HpMM2LL.png) Split Edge
This tool allows you to click on a mesh edge to split in two with a new vertex. Neighboring triangles are also split in two. The new vertex will be at the midpoint of the edge, adjusted for surface curvature.

Before  
![Before](https://i.imgur.com/MpaoHHm.png)  
After  
![After](https://i.imgur.com/v14SWJn.png)

Before  
![Before](https://i.imgur.com/7KHGSKR.png)  
After  
![After](https://i.imgur.com/PascrIx.png)

## Options
#### ![X-Mirror](http://i.imgur.com/Lqe91Uj.png) X-Mirror (X)
While X-Mirror is enabled, all brush actions on a mesh will be **mirrored across the X-axis** of the scene. Turn this off, if you want to edit one side at a time only.

#### ![Edit Connected Only](http://i.imgur.com/P9iQS96.png) Edit Connected Only (C)
With this option enabled, brush actions only affect all vertices that are directly connected with the **vertex located right under the mouse cursor**. Use it, if you don't want to accidentally edit a disconnected area of a mesh.

#### ![Global Brush Collision](http://i.imgur.com/czoL9zQ.png) Global Brush Collision (B)
When you have multiple shapes selected at the same time, this option will decide if you can use the brushes on **all of them at once**, or merely the single **last selected shape**. With it turned off, the cursor/brush won't collide with the other meshes anymore.

## ![Transform Tool](http://i.imgur.com/PiYJAb4.png) Transform Tool (F)
The transform tool allows you to move, rotate and scale meshes in all 3 dimensions. Drag the **arrows to move, the circles to rotate and the cubes to scale** the selected shapes.

[![Transform Tool](http://i.imgur.com/rl3KvqBb.png)](http://i.imgur.com/rl3KvqB.png)

## ![Vertex Edit](http://i.imgur.com/qiGhRPw.png) Vertex Edit (Q)
This mode, like the mask brush, allows you to select and deselect single vertices. Drag the mouse over vertices to **unmask/select** them and hold down the CTRL key to **mask/unselect** them.

[![Vertex Edit](http://i.imgur.com/JUticrPb.png)](http://i.imgur.com/JUticrP.png)