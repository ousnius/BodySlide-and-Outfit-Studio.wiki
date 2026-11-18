## Overview
Besides the brushes and tools (see [[Brushes]] and [[Tools]]), Outfit Studio has several panes and separate editor windows. This page describes them.

The panel on the right has the tab buttons **Meshes**, **Bones**, **Segments**, **Partitions**, **Colors** and **Lights** at the top. Some of the panes below only show on one of these tabs:

| Pane | Shown on |
|------|----------|
| Masks | Meshes tab |
| Posing | Bones tab |
| Physics | Bones tab, when a loaded mesh links an SMP physics XML |
| Animation | Bones tab |
| Notes | Below the slider list, on every tab |

Each pane can be collapsed by clicking its title. The light settings aren't a pane; they fill the **Lights** tab.

## Masks
The **Masks** pane keeps named masks, so you can switch between several masked areas while working. Saved masks remember the mask of every shape.

* **Save** stores the current masks of all shapes under the name typed into the box. A name that already exists is replaced.
* Choosing a name from the list applies its masks again.
* **Delete** removes the selected mask from the list.
* **Export...** writes all masks in the list to an XML file (`masks.xml` by default), and **Import...** adds the masks of such a file to the list and applies the first one.
* **Copy...** copies the current mask of one shape to other shapes, even if their vertices are different.

Saved masks are only kept while the project is open. Export them to keep them for later.

#### Copy Mask
Each target vertex takes the mask of the closest part of the source shape's surface, so the shapes should overlap where the mask is needed. This is useful for moving the masks of zaps or fixes to a new body when refitting an outfit.

* **Source**: the shape to copy the mask from. A masked shape that isn't selected is chosen by default, the reference first.
* **Max Distance**: target vertices farther than this from the source surface don't get any mask. Keep it low so that unrelated geometry nearby isn't masked.
* **Targets**: the shapes to copy the mask to. The selected shapes are checked by default.
* **Add to the existing mask**: keeps the current mask of the targets and only adds the copied mask. Otherwise the target mask is replaced.

## Posing
The **Posing** pane on the Bones tab poses the skeleton, so you can check how an outfit deforms with movement.

* **Show Pose** displays the meshes with the pose applied. The pose is only shown on the Bones tab.
* Choose a bone in the bone list, then change its **Rotation X/Y/Z**, **Offset X/Y/Z** and **Scale** with the sliders or the text fields. **Reset Bone** resets the chosen bone, **Reset All** every bone.
* **Apply to Mesh** bakes the current pose into the shapes, so the posed shape becomes the new base shape, and resets the pose.

Poses can be kept in the pose list:

* **Save** saves the current pose under the name typed into the box, as an XML file in the `PoseData` folder of the project path.
* **Delete** removes the selected pose and its file.
* **Import...** loads a pose file: HKX poses (Skyrim and Fallout 4), SAM JSON poses or SAM YAML poses.
* **Export...** saves the current pose as an HKX, JSON or YAML pose file. HKX poses can only be saved for Skyrim LE/SE/VR and Fallout 4/VR.

Poses of the game's posing mods are listed as well, with a `SAM:` prefix: YAML poses in `Data\SAM\Poses` for Skyrim SE/VR and JSON poses in `Data\F4SE\Plugins\SAF\Poses` for Fallout 4/VR. These are read-only.

## Physics
The **Physics** pane previews HDT-SMP physics. It only shows when a loaded mesh links an SMP physics XML (through the `HDT Skinned Mesh Physics Object` extra data), and only in builds with physics support.

* **Simulate** runs the physics of the XML. Physics only moves while a pose is shown or an animation plays, so checking it also turns on **Show Pose**.
* **Show Colliders** draws the collision shapes and constraints of the simulation.
* **Grab** lets you drag the simulated mesh around with the left mouse button, within what its constraints and gravity allow. The brush size is the grab radius.
* **Ball** puts a ball into the scene that the simulated mesh collides with. Drag it with the left mouse button; the mouse wheel moves it towards and away from the camera (hold Shift to zoom instead). Its **X**, **Y**, **Z** position and **Size** can also be set with the sliders, in NIF units. The brush size is the ball radius.
* **Wind** sets the strength of a wind (0 is off), and the choice next to it the direction it blows in (up, down, forward, backward, left or right as seen in the viewport). The direction stays fixed to the mesh while the camera turns.

## Animation
The **Animation** pane plays HKX animations on the skeleton, for example to check physics or how an outfit moves.

* **Load...** loads an HKX animation file and adds it to the list.
* The star button marks the animation as a favorite. Favorites are listed in both Outfit Studio and BodySlide without loading them again (kept in `AnimationFavorites.xml`).
* **Play** / **Pause** plays the animation; the slider below shows and changes the current frame.
* **Interpolate** blends between the animation's frames during playback instead of stepping from one to the next.
* **Speed** plays it at 0.25x to 2x.

While an animation plays, editing is locked: menu commands, toolbar buttons and editing shortcuts do nothing until you pause it.

## Lights
The **Lights** tab sets up the lighting of the viewport.

* **Background** lights the scene with an HDRi image and shows it as the background. Shapes without a cube map, or with the 1x1 placeholder that asks for a dynamic one, reflect it as well. Add your own `.exr` files to the `res\hdri` folder to have them listed here. When a project has Complex Material, True PBR or Starfield material shapes, a background is chosen automatically (the last one you picked by hand, or `sunrise.exr`).
* **Ambient**, **Frontal** and **Directional 1-3** set the strength of each light.
* **Reset** goes back to the default lights, and **Save** keeps the current ones in Config.xml for the next start.

## Notes
The **Notes** pane below the slider list holds free text notes about the project, e.g. what's left to do or how it was converted. They are saved with the project in its slider set file and opened again with it.

## UV Editor
**Shape > UV > Edit...** opens the UV editor for the selected shape. It shows the texture with the shape's UV map on top, which you can select and transform.

When a slider is in edit mode, the UV changes are saved to that slider instead of the base shape (a UV slider).

#### Tools
* **Box Selection (1)**, **Rope Selection (2)** and **Vertex Selection (3)** select UV vertices. Box and Rope Selection replace the selection; hold **Shift** to add to it instead. Vertex Selection always adds. Hold **Alt** to remove from the selection.
* **Move (4)**, **Scale (5)** and **Rotate (6)** transform the selected vertices by dragging. Hold **Shift** while scaling to scale uniformly.
* **Show Seam Edges** highlights the edges where the UV map is split.
* Middle mouse button drag pans the view, **Shift** + middle mouse button drag or the mouse wheel zooms.

#### Menu
* **File > Export UV Template... (Ctrl+E)** saves an image of the UV map, for painting textures over: resolution 512 to 4096, wire and background colors, a transparent background, the texture underneath, wrap or clamp, and anti-aliasing. PNG, TGA, BMP, JPG and DDS are supported.
* **Edit > Undo (Ctrl+Z)** and **Redo (Ctrl+Y)**.
* **Edit > Select All (Ctrl+A)**, **Invert Selection (Ctrl+I)**, **Select Less (A)** and **Select More (D)**.
* **Edit > Mask Selection** masks the selected vertices on the shape in the main window, and unmasks the rest.
* **Edit > Translate... (T)**, **Rotate... (R)** and **Scale... (S)** transform the selection by exact values.

**OK** applies the changes to the shape, **Cancel** throws them away.

## Archive Browser
**File > Browse Archives...** lists the files in the game's BSA/BA2 archives: the archives of the game data path that are checked under Data Files in the settings, and every archive in the extra data folders (see [[Installation and Settings]]).

* The search box shows only files whose path contains the text.
* The file type box lists one extension at a time, `.nif` first. `*` lists all files.
* **Load** (or double-clicking a mesh) loads the shapes of the selected mesh into the project, next to the current outfit.
* **Replace Outfit** replaces the current outfit shapes with the selected mesh.
* **Export...** saves the selected files to a folder. Hold Ctrl or Shift to select several. If two of the selected files have the same name, all files keep their archive folders.
* **Refresh** reads the file lists of the archives again, e.g. after changing the archive list.

Only meshes (`.nif`, `.bto`, `.btr`) can be loaded; other files can only be exported.

## Convert / Replace Reference
**File > Convert / Replace Reference... (Ctrl+Shift+R)** runs the steps of an outfit conversion in one go (see [[Conversion references and using them]]):

1. Choose a **Conversion Body Reference**, or None to skip converting, and the **New Body Reference** to convert to. Both lists are [[reference templates|Reference Templates]].
2. Options:
   * **Merge Sliders** and **Merge Zaps** keep the project's existing sliders and zaps instead of deleting them.
   * **Conform Sliders** conforms the outfit to the sliders of the new reference, **Copy Bone Weights** copies the new reference's weights. The "Skip ... popup" options use the default settings instead of showing their dialogs.
   * **Delete reference after completion** removes the new reference at the end.
3. On the second page you can rename the project by removing text from its name (comma-delimited) or adding text in front of it. The output path of the game files doesn't change.
4. Extras: shapes to delete before the conversion (every shape whose name contains one of the comma-delimited texts) and bones to add after it.

The wizard then deletes the listed shapes and the old reference, conforms the outfit to the conversion reference, sets its last slider to 100% and makes that the base shape, loads the new reference, copies its bone weights, conforms the sliders and adds the bones.

## Add Project
**File > Add Project... (Ctrl+Shift+O)** adds the shapes and sliders of another slider set to the open project. After choosing the slider set file and the set, these options are shown:

* **Make slider data of added shapes local**: stores the slider data of the added shapes in this project instead of linking to the other project's files.
* **Append new sliders**: adds the sliders of the added set that the project doesn't have yet. Otherwise only data for the project's existing sliders is merged.
* **Set added body as reference if none exists**: when the project has no reference yet, a skin-tinted added shape becomes the reference.
