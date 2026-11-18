## BodySlide
### Main window
* Press **CTRL+O** to edit the selected project in Outfit Studio.
* Press **CTRL+S** to save the selected preset and **CTRL+ALT+S** to save it as a new preset.
* Press **CTRL+G** to open the Group Manager.
* Press **CTRL+P** to show or hide the preview window.
* Press **Page Up/Page Down** to select the previous or next preset.
* Press **CTRL+Page Up/Page Down** to select the previous or next outfit/body.
* Press **F5** while the outfit list has focus to refresh the outfit list.
* Press **CTRL+Shift+A** to clear all filter boxes (outfits, groups, sliders and presets).
* Type the start of a name while the outfit or preset list has focus to jump to it. While the list is open, typing only moves the highlight until you press **Enter** or click.

### Building
* Hold **CTRL** while clicking the Build button to build to the current working directory.
* Hold **CTRL** while clicking the Batch Build button to select a target directory.
* Hold **ALT** while clicking the Build button to delete the target files.
* Hold **ALT** while clicking the Batch Build button to delete all target files of the batch.
* In the batch build list, press **Space** to check or uncheck all selected rows. Right-click the list for **Select None**, **Select All**, **Invert Selection**, **Select Built** and **Select Not Built With This Preset**.

### Preview
* Press **W** to toggle the wireframe mode.
* Press **T** to toggle texture rendering.
* Press **L** to toggle the lighting.
* Drag with the **right mouse button** to rotate the view, hold **Shift** to pan instead.
* Drag with the **left** or **middle mouse button** to pan the view.
* Use the **mouse wheel** or drag with **Shift+middle mouse button** to zoom.

## Outfit Studio
### Projects
* Press **CTRL+N** to show the New Project dialog.
* Press **CTRL+O** to show the Load Project file selection.
* Press **CTRL+Shift+O** to add another project to the current one.
* Press **CTRL+W** to unload the current project.
* Press **CTRL+S** to save a project.
* Press **CTRL+Shift+S** to show the Save Project As dialog.
* Press **CTRL+Shift+R** to convert or replace the reference.
* Press **CTRL+Shift+A** to open the Automation dialog.
* Press **ALT+F4** to exit.

### Files
* Press **CTRL+E** to export a NIF file.
* Press **CTRL+ALT+E** to export a NIF file including the reference.

### Editing
* Press **CTRL+Z** to undo the last action and **CTRL+Y** to redo it.
* Press **X** to toggle the X-Mirror.
* Press **C** to toggle the Edit Connected Only mode.

### Shapes
* Press **Del** to delete what is selected on the current tab:
  * **Meshes** tab: the selected shape(s).
  * **Bones** tab: the selected bones from the selected shape(s). Press **CTRL+Shift+Del** to delete the selected bones from the whole project.
  * **Partitions** and **Segments** tabs: the selected partition or segment.
* Press **F2** to rename the currently selected shape.
* Press **Shift+Del** to delete the unmasked vertices of the selected shape(s).
* Press **CTRL+Shift+X** to move the masked part of the selected shape into a new shape.
* Press **V** over a vertex to open the Move Vertex dialog for it (outside of the **Colors** tab).

### Sliders
* Press **Tab** to show the properties of the slider in edit mode.
* Press **CTRL+Space** to enter or leave the edit mode of the last edited slider.
* Hold **CTRL** and use the mouse wheel to switch the edit mode to the next or previous slider.
* Press **CTRL+Del** to delete the active slider.
* Press **CTRL+C** to conform the selected shapes and **CTRL+Shift+C** to conform all shapes.
* Hold **Shift** while clicking a slider check box to check or uncheck all sliders between it and the last one you clicked.

### Tools and brushes
* Press **0-9** to select a tool: **0** Select, **1** Mask, **2** Inflate, **3** Deflate, **4** Move, **5** Smooth, **6** Undiff, **7** Weight Paint, **8** Color Paint, **9** Alpha Paint. The key does nothing for a tool that isn't available on the current tab.
* Press **F** to toggle the transform tool and **P** to toggle the pivot.
* Press **Q** to toggle the Vertex Edit mode.
* Press **Space** to show or hide the brush settings. Press **Esc** to close them.
* Hold **S** and use the mouse wheel to change the brush size, hold **Shift+S** for finer steps.
* Press **Shift++** / **Shift+-** to increase or decrease the brush size.
* Press **CTRL++** / **CTRL+-** to increase or decrease the brush strength.
* Press **Esc** to cancel a vertex move or edge slide of the Move Vertex tool.
* Press **V** in the **Colors** tab to pick the vertex color under the cursor for the color brush.

### Brush modifiers
* Hold **CTRL** to paint the mask with any brush selected.
* Hold **CTRL+ALT** to erase the mask with any brush selected.
* Hold **ALT** to reverse a brush: Inflate deflates, Deflate inflates, Mask unmasks, Weight Paint weakens the weights, Color Paint and Alpha Paint remove color and alpha.
* Hold **Shift** with the Mask brush to smooth the mask, with the Weight Paint brush to smooth the weights and with any other brush to smooth the mesh.
* Hold **Shift** while splitting an edge to disable curvature/smoothing.

### Masks
* Press **CTRL+A** to clear the mask.
* Press **CTRL+I** to invert the mask.
* Press **A** to mask less and **D** to mask more (shrinks or grows the masked area).

### View
* Press **W** to toggle the wireframe mode.
* Press **T** to toggle texture rendering.
* Press **L** to toggle the lighting.
* Press **Shift+V** to toggle vertex colors.
* Press **Shift+T** to toggle skin, hair and face tints.
* Press **G** to toggle the floor grid.
* Press **E** to toggle the visibility mode of the selected shape(s).
* Press **R** to frame the selected shape(s), ignoring masked vertices. This also turns on automatic framing, which frames the shapes again whenever the selection changes. Press **R** again to turn it off.
* Press **Shift+R** to switch the rotation center between the origin and the center of the selected shape(s). This also turns off automatic framing.
* Press **Shift+N** to toggle the nodes and **Shift+B** to toggle the bones.
* Press **Shift+1/2/3/4** to change the view to Front/Back/Left/Right.
* Press **Shift+5** to toggle the perspective mode.

### Mouse
* Drag with the **right mouse button** to rotate the view, hold **Shift** to pan instead. Hold **ALT** while rotating to put the rotation center on the vertex under the cursor.
* Drag with the **middle mouse button** to pan the view, hold **Shift** to zoom instead.
* Use the **mouse wheel** to zoom.
* Drag with the **left mouse button** to pan the view when **Left Mouse Pan** is enabled in the settings (see [[Installation and Settings]]).
* With bones shown (**Shift+B**), click a bone to select it with any tool. **CTRL+click** adds it to the selection or removes it. Right-click a bone for the bone menu, for example to add bones below it.

### UV editor
The UV editor is opened from **Shape > UV > Edit...**, see [[Outfit Studio panes and editors]].
* Press **1-6** to select a tool: **1** Box Selection, **2** Rope Selection, **3** Vertex Selection, **4** Move, **5** Scale, **6** Rotate.
* Hold **Shift** while selecting with Box or Rope Selection to add to the selection, otherwise it replaces the selection. Vertex Selection always adds. Hold **ALT** with any selection tool to remove from the selection.
* Hold **Shift** while scaling to scale uniformly.
* Press **CTRL+A** to select all and **CTRL+I** to invert the selection.
* Press **A** to select less and **D** to select more.
* Press **T**, **R** or **S** to translate, rotate or scale the selection by exact values.
* Press **CTRL+Z** / **CTRL+Y** to undo and redo.
* Press **CTRL+E** to export a UV template.
* Drag with the **middle mouse button** to pan, hold **Shift** to zoom.
