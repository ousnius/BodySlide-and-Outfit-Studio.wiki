## ![Transform Tool](http://i.imgur.com/PiYJAb4.png) Transform Tool (F)
The transform tool allows you to move, rotate and scale meshes in all 3 dimensions. Drag the **arrows to move, the circles to rotate and the cubes to scale** the selected shapes. The black cube in the center scales evenly in all directions. Masked vertices stay where they are, so you can mask parts of a shape to only transform the rest.

For exact values, use **Shape > Move...**, **Shape > Rotate...**, **Shape > Scale...** and **Shape > Inflate...** instead.

[![Transform Tool](http://i.imgur.com/rl3KvqBb.png)](http://i.imgur.com/rl3KvqB.png)

## Pivot (P)
The pivot is a point you can drag around in the viewport with its arrows. While it's shown, it is the **center of mesh operations** like rotating and scaling with the transform tool.

## Move Vertex
The move vertex tool moves a single vertex directly in the viewport. Either drag it, or click it, move the mouse and click again to drop it. Press **Esc** to cancel the move.

It works with the tool options of the vertical toolbar, which are also in the **Edit** menu:

* **Merge Vertex** snaps to a nearby vertex on the same mesh and fills any gap.
* **Weld Vertex** snaps to a nearby vertex while keeping separate UV coordinates.
* **Edge Slide** (toolbar only) slides the selected vertex along a connected edge. While it's on, the **Correct UVs** checkbox in the top toolbar adjusts the UV coordinates as the vertex slides.
* **Restrict To Surface**, **Restrict To Plane**, and **Restrict To Normal** limit how the dragged vertex can move.

When using **Merge Vertex** or **Weld Vertex**, Outfit Studio warns you if the selected points are not on a mesh boundary, because boundary vertices are usually the safer targets.

If you only need numeric single-vertex editing instead of drag editing, press **V** over a vertex outside the **Colors** tab to open the Move Vertex dialog.

## ![Vertex Edit](http://i.imgur.com/qiGhRPw.png) Vertex Edit (Q)
This mode, like the mask brush, allows you to select and deselect single vertices. Click or drag the mouse over vertices to **unmask/select** them and hold down the CTRL key to **mask/unselect** them.

[![Vertex Edit](http://i.imgur.com/JUticrPb.png)](http://i.imgur.com/JUticrP.png)

## Mesh Editing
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
This tool allows you to click on a mesh edge to split in two with a new vertex. Neighboring triangles are also split in two. The new vertex will be at the midpoint of the edge, adjusted for surface curvature. Hold **Shift** while clicking to place it at the exact midpoint instead.

Before  
![Before](https://i.imgur.com/MpaoHHm.png)  
After  
![After](https://i.imgur.com/v14SWJn.png)

Before  
![Before](https://i.imgur.com/7KHGSKR.png)  
After  
![After](https://i.imgur.com/PascrIx.png)

#### Mesh commands
The **Shape** menu has commands that use the mask:
* **Delete Vertices...** (Shift+Del) deletes the unmasked vertices of the selected shapes.
* **Separate Vertices...** (CTRL+Shift+X) moves the masked part of the active shape into a new shape.
* **Refine Mesh** splits all edges between unmasked vertices, doubling the detail of that area. It only works with a single shape selected.

**Mirror Shape...** mirrors whole shapes. **Mask Symmetric Vertices...**, **Symmetrize Vertices...** and **Mask Symmetric Triangles** also help with mirrored meshes.

See [[Mesh Editing Examples (intermediate and advanced)]] for ways to combine these tools.

## Bones in the viewport
With **Show Bones** on (Shift+B), the bones are drawn in the viewport. Hovering a bone highlights it and shows its name in the status bar. Click a bone to select it with any tool, **CTRL+click** adds it to the selection or removes it. Right-click a bone for the bone menu: bones added from it become children of that bone.

Bones that are only drawn to connect the hierarchy, like a deleted bone that still has child bones, are grey. They can only be used to add bones below them.

## View options
The top toolbar has a **Depth Clip** checkbox, which simulates the lower depth buffer precision of the game to find depth-related clipping, and a **Field of View** slider.

The end of the vertical toolbar has toggle buttons for the wireframe (W), lighting (L), textures (T), vertex colors (Shift+V) and tints (Shift+T). With vertex colors off, shapes render as if they had none. With tints off, skin and hair tint colors and the face tint map aren't shown. The **Colors** tab always shows vertex colors.
