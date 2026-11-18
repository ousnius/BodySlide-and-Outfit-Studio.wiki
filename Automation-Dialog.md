# Outfit Studio Automation

The Automation dialog lets you define, save, and execute sequences of operations (called **steps**) on your project — either one at a time or in batch across many files or slider sets.

Open it from the **File** menu in Outfit Studio (**Open Automation...**, or press **Ctrl+Shift+A**). The dialog is modal: while it's open, the main window can't be used and the tools of the [[MCP server|MCP Server for AI agents]] report that Outfit Studio is busy.

---

## Running an Automation

### Loading a Script

Use the dropdown at the top of the dialog to select a previously saved automation script. Scripts are stored as `.xml` files in the `Automations` folder of the project path (the BodySlide folder unless the settings point somewhere else).

Scripts in subfolders of `Automations` are listed below a separator line for each top-level folder and are named by their path, such as `Folder/Name` or `Folder/Subfolder/Name`, also when you run them from the command line.

The buttons next to the dropdown **Save** the script, **Delete** it and **Open Folder** shows the `Automations` folder in the file explorer.

### Placeholder Variables

Expand the **Placeholder Variables** panel to define key/value pairs. Any text field in your steps can reference these using `{{KEY}}` syntax — when the automation runs, every occurrence of `{{KEY}}` is replaced with the corresponding value.

For example, if you define `BODY` = `CBBE`, then a step with target shapes set to `{{BODY}}Body` would resolve to `CBBEBody` at execution time.

In list fields such as **Target Shapes**, **Slider Names** or **Bone Names**, a value that contains commas becomes several entries, so one variable can hold a whole list of names.

Up to 10 variables can be defined. Variables are saved with the script. They aren't substituted in the batch settings (folder, extension and filters).

### Executing

- **Execute**: Runs every active (checked) step in order on the current project, after asking for confirmation. If a batch mode is enabled, it repeats the steps for each batch item.
- **Execute Selected** (right-click a step): Runs only that single step on the current project. This does not use batch mode.

While a run is going, the **Close** button turns into **Cancel**, and **Esc** cancels as well. The **Output Log** panel shows the messages of the run.

When a step fails, what happens next depends on how the automation runs:

- **In the dialog, without a batch**, you are asked whether to continue with the remaining steps or abort. The message includes the step's **Note**.
- **In a batch**, the remaining steps of that file or slider set are skipped, the error is logged, and the batch continues with the next item.
- **Headless, without a batch**, the error is logged and the run continues with the next step.

### Headless Execution

Saved scripts can also be run without opening the dialog by using the command-line automation flag (short form `-a`):

```text
OutfitStudio --automation "Script Name" [batch inputs...]
OutfitStudio --automation "Folder/Script Name" [batch inputs...]
```

Use the saved script name without the `.xml` extension. For batch scripts, positional arguments become batch inputs:

- **Folder Scan**: files or directories to process. A directory is scanned with the script's extension, subfolder and file name filter settings. A file is processed as given.
- **Slider Sets**: names of slider sets in the `SliderSets` folder of the project path. Names must match exactly, including upper and lower case.

Without positional arguments, a batch script uses its saved batch settings and still shows the checklist dialog to select the items. Non-batch scripts ignore positional arguments.

Headless runs answer every prompt with its default, and OBJ and FBX files are imported with the default import options instead of showing the options dialog. The MCP server isn't started in headless runs, even with `--mcp`.

The exit code tells you how the run went:

| Code | Meaning |
|---|---|
| 0 | Every step succeeded. |
| 2 | The script wasn't found. |
| 3 | The script has no active steps. |
| 4 | The batch settings found no files or slider sets. |
| 5 | The batch checklist was cancelled. |
| 6 | Nothing was selected in the batch checklist. |
| 7 | The positional arguments resolved to no files or slider sets. |
| 9 | The script couldn't be read. |
| 10 | At least one step failed, a batch file or slider set couldn't be loaded, or the run was cancelled. |

See [[Command‐line arguments]] for the other options.

### Batch Operations

Expand the **Batch Operation** panel to process multiple files or slider sets automatically. Choose a mode:

#### None
Steps run once on the currently loaded project.

#### Folder Scan
Repeats the automation for every matching file in a folder.

| Setting | Description |
|---|---|
| **Folder** | The folder to scan for files. |
| **File Extension** | File extension filter (e.g. `.nif`). Only files with this extension are processed. |
| **Include subdirectories** | Also scan subfolders recursively. |
| **File Filter** | Only process files whose name contains this text (case-insensitive substring match). |
| **Regex** | Treat the file filter as a regular expression instead of a substring. |

After **Execute**, a checklist dialog lets you select which of the found files to process. With more than 1000 files, a confirmation with the batch settings is shown instead.

**The open project is cleared when the batch starts**, so save your work first. For each file, the file is imported, the automation steps run, and the project is cleared again. Only `.nif`, `.obj` and `.fbx` files can be imported; other files are skipped with a warning. The following variables are automatically available in addition to your custom ones:

| Variable | Value |
|---|---|
| `{{BATCH_FILE}}` | Full path to the current file |
| `{{BATCH_NAME}}` | Filename without extension |
| `{{BATCH_FULLNAME}}` | Filename with extension |
| `{{BATCH_DIR}}` | Directory containing the file |

#### Slider Sets
Repeats the automation for every matching installed slider set (from BodySlide projects).

| Setting | Description |
|---|---|
| **Filter** | Only process slider sets whose name contains this text. |
| **Regex** | Treat the filter as a regular expression. |

After applying the filter, a checklist dialog appears letting you select which slider sets to process. The open project is cleared when the batch starts. For each selected set, the project is loaded from the slider set file, the automation steps run, and the project is cleared.

| Variable | Value |
|---|---|
| `{{BATCH_FILE}}` | Path to the slider set project file |
| `{{BATCH_NAME}}` | Display name of the slider set |
| `{{BATCH_SET}}` | Same as `{{BATCH_NAME}}` |
| `{{BATCH_DIR}}` | Directory containing the slider set file |

The batch modes change some options of the **Export: File** and **Export: Save Project** steps. See those steps below.

---

## Creating an Automation

The dialog opens with the last used script. Pick **<New>** in the script dropdown to start with an empty step list, add steps, then type a name and click **Save**. Type `Folder/Name` to save the script into a subfolder.

### Managing Steps

Right-click the step list to open the context menu:

- **Add Step**: Inserts a new step below the currently selected step. If no step is selected, adds to the end of the list.
- **Duplicate Step**: Inserts a copy of the selected step below it.
- **Remove Step**: Deletes the selected step.
- **Move Up / Move Down**: Reorders the selected step. You can also press **Ctrl+Up** / **Ctrl+Down** in the step list.
- **Execute Selected**: Runs only the selected step (without batch mode).

Each step has an **Active** checkbox. Inactive steps are skipped during execution.

### Common Step Settings

Every step has these fields:

| Field | Description |
|---|---|
| **Type** | The operation to perform (see below). |
| **Active** | Whether this step runs during execution. |
| **Target Shapes** | Comma-separated list of shape names this step applies to. See below for what an empty field means. |
| **Regex** | If checked, each entry of **Target Shapes** is a regular expression matched against shape names. |
| **Reference** | Only with **Regex**: lets the patterns match the reference shape too. |
| **Note** | A free-text note for your reference. Shown in error messages if the step fails. |

#### Empty Target Shapes

Leaving **Target Shapes** empty targets every shape of the project, **including the reference shape**. Some steps use a different default:

- **Conform Sliders**, **Copy Bone Weights**, **Transfer Selected Weights**, **Copy Segments/Partitions**, **Rigidify Parts** and **Fix Clipping** leave the reference out.
- **Export: File** ignores the field and exports every shape, with or without the reference. Only a head TRI export uses it.
- A head TRI export and **Export: Starfield Morphs** need exactly one non-reference shape.
- **Mask Covered Vertices** works on the reference.
- **Set Extra Data** and **Delete Extra Data** target the NIF root node.
- **Merge Geometry**, **Rename Shape** and **Set Reference Shape** name their own shapes, and they ignore the field like **Reset Transforms**.

So a **Delete Shape** step with an empty field deletes every shape, the reference included.

#### Regex targets

With **Regex**, each comma-separated entry is its own pattern, so a pattern can't contain a comma (such as `{1,3}`). Matching ignores upper and lower case and finds the pattern anywhere in the name: `top` also matches `Top Straps`. Use `^top$` for an exact name.

Patterns leave the reference shape out unless **Reference** is checked, so `.*` means every outfit shape and doesn't clear or mask the body as well. **Mask Covered Vertices** always lets patterns match the reference. A step meant for the reference can also name it without **Regex**.

#### Choosing a step type

The **Type** field opens a popup listing the step types grouped by category. The categories start collapsed, so all of them fit on screen at once; expand one to see its types, or type into the **Filter** box at the top to narrow the list to matching names. The filter matches the full name including the category, so typing `Masks` lists every mask step. Filtering expands the remaining groups automatically, and pressing **Enter** picks the first match. Arrow keys move through the tree and **Down** from the filter box jumps into it.

### Step Types

The dialog has **71** step types in ten categories: Bones, Export, Import, Project, Shapes, Sliders, Shaders, Masks, Nodes and Script.

Many of the geometry, slider and mask steps work off the current vertex mask. The mask is a per-shape state of the loaded project, not part of a step, so it survives from one step to the next — build it with the **Masks** steps first and then run the step that consumes it.

#### Bones

##### Add Custom Bone
Adds a new custom bone to the project.

| Option | Description |
|---|---|
| **Bone Name** | Name of the new bone. |
| **Parent Bone** | Name of the parent bone. |
| **Translation X / Y / Z** | Position of the bone. |
| **Rotation X / Y / Z** | Rotation of the bone. |

##### Add Bone
Adds bone references from the loaded skeleton to every shape of the project, the automation counterpart of *Add ▸ From Skeleton* in the bone list's context menu. Unlike **Add Custom Bone**, this only references bones that already exist in the skeleton.

| Option | Description |
|---|---|
| **Bone Names** | Comma-separated list of bone names. Names that are not in the loaded skeleton are skipped with a warning. |

##### Copy Bone Weights
Copies bone weights from the reference shape to target shapes. See [[Weight Copy Options]] for how the radius and result count work.

| Option | Description |
|---|---|
| **Proximity Radius** | Search radius for finding nearby reference vertices (default 10). |
| **Max Results** | Maximum number of nearby vertices to consider (default 10). |
| **Bone List** | Comma-separated list of specific bones to copy. Leave empty for all bones. |
| **Normalize** | Make the weights of each vertex add up to 1 after copying. Off by default. |

Leaving **Target Shapes** empty excludes the reference shape.

##### Transfer Selected Weights
Copies bone weights vertex by vertex from the reference shape, the automation counterpart of *Shape ▸ Transfer Selected Weights*. Unlike **Copy Bone Weights**, which searches for nearby reference vertices, this needs the target shape to have the same vertex count as the reference.

| Option | Description |
|---|---|
| **Bone Names** | Comma-separated list of bones to transfer. Leave empty to transfer every bone of the reference. |
| **Keep the weights of masked vertices** | On by default. The mask acts as a per-vertex blend factor: fully masked vertices keep the weights they already have. |

Leaving **Target Shapes** empty excludes the reference shape. Shapes with a different vertex count are skipped with a warning.

##### Delete Bones
Removes bones or bone weights.

| Option | Description |
|---|---|
| **Bone Names** | Comma-separated list of bone names to delete. |
| **Delete bone entirely from project** | If checked (the default), deletes the bone entirely. If unchecked, only removes weights from target shapes. |

##### Edit Custom Bone
Modifies an existing custom bone's transform and parent.

| Option | Description |
|---|---|
| **Bone Name** | Name of the bone to edit (must not be a standard skeleton bone). |
| **Parent Bone** | New parent bone name. |
| **Translation X / Y / Z** | New position. |
| **Rotation X / Y / Z** | New rotation. |

##### Set Bone Transform
Recalculates one of a bone's two transforms from the other one, the automation counterpart of *Bad Bone ▸ Set Skin Transform From Node / Set Node Transform From Skin* in the bone list's context menu.

| Option | Description |
|---|---|
| **Bone Names** | Comma-separated list of bones to recalculate. |
| **Mode** | *Set bone as skin* derives the skin-to-bone transform from the node transform, *set bone as node* does the opposite. |

##### Remove Skinning
Removes all bone weight data from target shapes. If no target shapes are specified, removes skinning from all shapes.

#### Export

##### Export: File
Exports the project to a file.

| Option | Description |
|---|---|
| **Export File Path** | Output path. Supported formats: `.nif`, `.obj`, `.fbx`, `.osd`, `.tri`. For `.osd` and `.tri`, the slider data (morphs) is exported rather than mesh geometry. |
| **Export with reference shape (.nif only)** | Include the reference shape in the export. On by default. OBJ and FBX exports always include it. |
| **Export head morphs of the target mesh (.tri only)** | Writes a head TRI file with the slider morphs of one shape instead of a body TRI file with the morphs of all shapes. Needs exactly one target shape; with **Target Shapes** empty, that's the only non-reference shape. |
| **Filename Prefix** | Prepend this text to the output filename. |
| **Filename Suffix** | Append this text to the output filename (before extension). |

In batch modes, the path field becomes **Export Folder**:

- **Folder Scan**: **Use original file path from batch operation** is always on, and the folder can't be chosen. Each file is exported to the path it was loaded from and **overwrites it**, unless **Prefix** or **Suffix** change the name.
- **Slider Sets**: each set is exported into the export folder as `<set name>.nif`. If the configured path ends in a file name with one of the export extensions, its folder is used and the extension picks the format.

When saving or exporting from the dialog after any cloth data (BSClothExtraData) was loaded, you're asked which source to write, or **None**. Headless runs take the preselected one.

##### Export: Starfield Morphs
Writes the sliders of one shape to a Starfield `morph.dat` file, like *Slider ▸ Export ▸ Export Starfield Morphs*.

| Option | Description |
|---|---|
| **Output Folder** | Folder that receives the `morph.dat` file. Relative paths are resolved against the game data path. Use e.g. `{{BATCH_NAME}}` for one folder per batch item. |

The shape is taken from **Target Shapes**. If that's empty, the project's morph target shape is used, or else the only non-reference shape.

##### Export: Save Project
Saves the current project as a BodySlide slider set. See [[Saving a project]] for what the fields mean.

| Option | Description |
|---|---|
| **Display Name** | Name shown in BodySlide. |
| **Output File Name** | The game output `.nif` filename. |
| **Output Data Path** | The game data path for the output. |
| **Slider Set File** | Path to the `.osp` project file. Required. |
| **Shape Data Folder** | Folder for shape data files (`.osd` and base `.nif`). |
| **Shape Data File** | The base shape data filename. |
| **Morph Data Path** | Starfield only: folder BodySlide writes the `morph.dat` file to, relative to the game data path. Leave empty to not write one. |
| **Morph Target Shape** | Starfield only: the shape whose morphs BodySlide writes to the `morph.dat` file. Leave empty to not write one. |
| **Generate low/high weight outputs** | Create `_0.nif` and `_1.nif` weight variants. On by default. |
| **Copy reference to output** | Include the reference shape in the output. On by default. |

**Output File Name** is required as well. **Batch-specific options:**

| Option | Description |
|---|---|
| **Use original project from batch** | Reads the save fields, including the Starfield morph path and target shape, from the original slider set being processed. Always on in **Slider Sets** mode and always off in **Folder Scan** mode. |
| **Replace (from) / Replace (to)** | Only with **Use original project from batch**: after loading the original settings, replace all occurrences of one string with another in the display name, output file name, output data path, shape data folder, shape data file, morph data path and slider set file name. Useful for redirecting output paths. |
| **Suffix** | Only with **Use original project from batch**: append a suffix to the display name, shape data folder, and slider set filename. |
| **Copy reference based on loaded project** | Only copy the reference shape if the loaded project had one. On by default in **Slider Sets** mode. Only used in **Slider Sets** batches. |
| **Ref shape names** | Comma-separated list of shape names. Only copy the reference if its name matches one of these. Leave empty to match any reference shape. |

#### Import

##### Import: File
Imports a mesh file into the project as a new shape.

| Option | Description |
|---|---|
| **File** | Path to a `.nif`, `.obj`, `.fbx` or head `.tri` file. |
| **Import all files from folder** | Imports all supported files from the specified folder instead. |
| **Load before batch file (step #1 only)** | In **Folder Scan** batch mode, if this is the first step, imports this file before each batch file so its root node and blocks become the base. |
| **Import morphs of head TRI files as sliders** | On by default. Uncheck to only import the mesh of a head TRI file without adding its morphs as sliders. |

When run from the dialog, OBJ and FBX imports show their import options dialog, once per file in a batch.

##### Import: Slider Data
Imports slider data from files.

Supported formats for single-file mode:
- **`.osd`** — Imports all slider diffs from the OSD file, auto-mapping to shapes by target name.
- **`.tri`** — Imports all morphs from the TRI file. Body TRI morphs are mapped to shapes by name, head TRI morphs go to the shapes with the same vertex count, preferring a shape named like the file. UV morphs are preserved.
- **`.nif`** / **`.obj`** / **`.fbx`** — Computes a slider diff by comparing the file's mesh geometry against the current shape. Requires a slider name (first entry of **Slider Names**, or the filename is used). Applied to all shapes that have a matching mesh in the file.
- **`.bsd`** — Imports binary slider data. Requires a slider name (same as above).

| Option | Description |
|---|---|
| **Slider Data File / Folder** | Path to a slider data file (`.osd`, `.bsd`, `.nif`, `.obj`, `.fbx`, `.tri`), or a folder containing them. |
| **Import all files from folder** | Scans the folder for slider data files. For `.osd` and `.tri` files, all sliders/morphs are imported automatically (shape mapping is built into the file format). For `.nif`, `.obj`, `.fbx`, and `.bsd` files, filenames must follow the `ShapeName#SliderName.ext` naming pattern. |
| **Merge into existing sliders** | Only import data for sliders that already exist (don't create new ones). |
| **Slider Names** | Comma-separated list of specific sliders to import. For `.osd`/`.tri`, filters which sliders to import. For a single `.nif`/`.obj`/`.fbx`/`.bsd` file, the first entry is used as the slider name. Leave empty to import all (`.osd`/`.tri`) or use the filename as slider name (others). In folder mode, these files take their names from `ShapeName#SliderName` and ignore this field. |

##### Import: From Other Game
Imports the shapes of another game's NIF or BodySlide set in global space, e.g. Fallout 4 outfits into a Skyrim project.

| Option | Description |
|---|---|
| **File** | NIF file of another game, or a slider set file (`.osp`) of another game's BodySlide folder. |
| **Set** | The set of the slider set file, needed when it has more than one. |
| **Data Folders** | Comma-separated Data folders of the source game or mod. Their material files (BGSM) set up the shaders. |
| **Shapes** | Comma-separated shapes to import. Leave empty to import all. |
| **Skip Shapes** | Comma-separated shapes to leave out, e.g. the source game's body. |
| **Slider Data** | Slider data to take over from a set: `local` (the default: the outfit's own morphs and all zaps), `all` (also the body's shared data), `zaps` or `none`. |

Bone weights aren't kept, since the skeletons differ: conform, copy bone weights from a body of this game and set partitions afterwards.

#### Project

##### Add Project
Adds shapes and sliders from another slider set project file into the current project.

| Option | Description |
|---|---|
| **Source File** | Path to the project file. |
| **Slider Set** | The slider set to add. |
| **Append New Sliders** | Add new sliders that aren't already in the project. |

##### Clear Project
Resets the entire project to a blank state, removing all shapes, sliders, and data.

##### Clear Reference
Removes the current reference shape from the project, keeping all other shapes and slider data intact.

##### Load Reference
Loads a reference (base) shape from a file, like *File ▸ Load Reference*.

| Option | Description |
|---|---|
| **Template** | Pick one of the [[reference templates|Reference Templates]] to fill in the fields below. |
| **Source File** | Path to a `.nif` file or a slider set project file (`.osp`, `.xml`). |
| **Slider Set** | If loading from a project file, the name of the slider set to load. Leave empty to use template matching. |
| **Shape** | The specific shape name to use as the reference. Leave empty to use the default. |
| **Load all shapes** | When using template matching (no set specified), load all shapes from the template. |
| **Merge sliders** | Merge incoming slider data with existing sliders of the same name. |
| **Merge zaps** | Merge incoming zap sliders with existing ones. |
| **Append new sliders** | Add sliders from the reference that don't already exist in the project. |
| **Load sliders of installed add-ons** | Also loads the sliders that installed add-on projects of the reference project add to it. Off by default. Sliders conformed from them are saved as needing their add-on, so BodySlide only shows them when it is installed. See [[Base projects and add-ons]]. |

##### Make Conversion Reference
Turns the currently applied slider values into a single conversion slider, the automation counterpart of *File ▸ Make Conversion Reference*. The deformed reference becomes the new base geometry and the new slider undoes that deformation, so a project built on the old body can be retargeted to the new one.

| Option | Description |
|---|---|
| **Slider Name** | Name of the conversion slider to create. It must not exist yet. |

Requires at least one non-zero slider value. **All other sliders of the project are deleted**, so put this step after the ones that set up the slider values and before anything that creates sliders you want to keep.

##### Set Base Shape
Bakes the current slider values into the base geometry of every shape. After this, the shapes' rest positions reflect the currently applied slider values, and all sliders are set to zero.

##### Set Reference Shape
Designates an existing shape in the project as the reference (base) shape, or clears the current reference when **Unset Reference** is enabled.

| Option | Description |
|---|---|
| **Shape Name** | Name of the shape to set as reference. Ignored if **Unset Reference** is enabled. |
| **Unset Reference** | Clears the current reference instead of selecting a shape. |
| **Skip if the shape doesn't exist** | Keep the current reference and continue with the next step instead of failing when no shape has this name. |

#### Shapes

##### Apply Pose
Applies a loaded pose to the mesh geometry, permanently deforming it.

| Option | Description |
|---|---|
| **Pose Name** | Name of the pose (must be loaded in Outfit Studio's pose list). |

##### Copy Segments/Partitions
Assigns every triangle of the target shapes to the segment or partition of the nearest reference triangle, clearing the existing ones. Requires a reference shape; leaving **Target Shapes** empty excludes it. Triangles that could not be matched are reported as a warning.

##### Delete Shape
Deletes shapes from the project. Uses the **Target Shapes** field to select which shapes to delete; when it's empty, every shape is deleted.

##### Delete Vertices
Deletes vertices and the triangles that use them from the target shapes, the automation counterpart of *Shape ▸ Delete Vertices*.

| Option | Description |
|---|---|
| **Delete the masked vertices instead of the unmasked ones** | Off by default, matching the menu item: the mask protects vertices and everything else is deleted. |
| **Delete shapes that lose all of their triangles** | On by default. Turn it off to leave such shapes untouched instead of removing them. |

Without a mask every vertex counts as unmasked, so a step with the default settings and no preceding **Masks** step deletes the whole shape. Bones that no longer have any weights are cleaned up afterwards.

##### Duplicate Shape
Creates a copy of target shapes with a new name.

| Option | Description |
|---|---|
| **New Name** | Name for the duplicated shape. If duplicating multiple shapes, the original name is appended to avoid conflicts. |

##### Change Partitions
Changes target shape triangle assignments from one body partition to another.

| Option | Description |
|---|---|
| **Source Partition** | Existing partition/body part to change from. |
| **Destination Partition** | Partition/body part to change to. |

Matching triangle assignments are updated and any empty partitions are removed afterward.

##### Fix Bad Bones
Runs Outfit Studio's bad-bones fixer and applies the recommended corrections automatically to bones with inconsistent NIF transforms.

##### Fix Clipping
Pushes target geometry or slider morphs outward to reduce clipping against the current reference shape.

| Option | Description |
|---|---|
| **Mode** | **Shapes** fixes the current base geometry of target shapes. **Sliders** fixes each slider's morph data individually. |
| **Strength** | Clipping-fix strength (0 to 100, default 50). |
| **Slider Names** | In **Sliders** mode, optional comma-separated list of sliders to process. Leave empty to process all non-zap/non-UV sliders. |

Requires a reference shape. The fix is weighted by the mask, so mask everything but the area that clips and start with a low strength.

##### Invert UVs
Flips UV coordinates for target shapes.

| Option | Description |
|---|---|
| **Invert U** | Flip the U (horizontal) texture coordinate. |
| **Invert V** | Flip the V (vertical) texture coordinate. |

##### Merge Geometry
Merges the geometry of one shape into another one, the automation counterpart of *Shape ▸ Merge Geometry*. This step names both shapes itself and ignores **Target Shapes**.

| Option | Description |
|---|---|
| **Source Shape** | Name of the shape whose geometry is copied. |
| **Target Shape** | Name of the shape the geometry is merged into. |
| **Delete the source shape afterwards** | Removes the source shape once the merge succeeded. |
| **Skip if either shape doesn't exist** | Continue with the next step instead of failing when the source or target shape is missing. |

The step fails if the shaders or alpha properties of the two shapes do not match, if they are the same shape, or if the result would exceed the vertex or triangle limit of the NIF version. Mismatching partitions, segments, textures and transforms only produce a warning: matching slots and IDs are reconciled, missing ones are created, the texture paths of the target shape are kept, and mismatching transforms are applied to the geometry of both shapes and cleared, without moving the meshes.

##### Mirror Shape
Mirrors target shapes along one or more axes.

| Option | Description |
|---|---|
| **Mirror X / Y / Z** | Which axes to mirror along. X is on by default. |
| **Swap bones left/right (X axis)** | Swap left/right bone names (e.g. `NPC L Hand` ↔ `NPC R Hand`). |

##### Recalculate Normals
Recalculates smooth vertex normals and tangents for the target shapes and writes them into the project right away. Unlike the *Edit ▸ Recalculate Normals* menu item, which only affects the viewport until the project is saved, this step modifies the loaded NIF data directly.

Leaving **Target Shapes** empty includes the reference shape, which a plain **Save Project** never touches. Vertices locked through a `LOCKEDNORM` extra data block are never changed.

| Option | Description |
|---|---|
| **Force** | Recalculate even if the shape's normals are locked. Also recalculates model space normals of Skyrim shapes, which are skipped otherwise. On by default. |
| **Seam Smoothing** | Sets the shape's *smooth seam normals* flag in the project before recalculating. Leave at *No change* to use each shape's current setting. |
| **Seam Angle** | Seam smoothing angle in degrees (default 60). Leave empty to keep the value of each shape. |
| **Lock Normals** | Sets the shape's *lock normals* flag in the project after recalculating, so later steps and the running application leave the normals alone. |

Setting any of the three options stores it for the target shapes in the project's slider set, so the setting is saved with the project.

The step works on the base geometry, so slider values don't change its result. Saving from the *File* menu afterwards rewrites the normals of non-reference shapes from the displayed meshes, so set all sliders to 0 before saving there, or the deformed normals are saved.

##### Refine Mesh
Subdivides the target shapes by splitting edges, increasing vertex and triangle density, like *Shape ▸ Refine Mesh*. Only the unmasked vertices are refined, so mask what should stay as it is. Shapes that would go over the vertex or triangle limit of the NIF version are skipped with a warning.

##### Rename Shape
Renames a single shape.

| Option | Description |
|---|---|
| **Old Name** | Current name of the shape. |
| **New Name** | New name for the shape. |
| **Skip if the shape doesn't exist** | Continue with the next step instead of failing when no shape has the old name. |

Shapes of an add-on belong to its base project and can't be renamed.

##### Apply Transforms
Applies the shape-to-global transform of each target shape to its geometry and clears it afterwards, so the meshes don't effectively move. This is the same as setting the origin/rotation to 0,0,0 and the scale to 1.0 in the "Coordinates" tab of [[Shape Properties]] with the option to recalculate the geometry's coordinates enabled. Shapes without a transform are left alone.

##### Reset Transforms
Resets the global-to-skin transforms of all skinned shapes, like *Edit ▸ Reset Transforms*: the transform is applied to the vertices and then cleared, together with the shape transform. The root node transform is only cleared when every shape is skinned. Unskinned shapes aren't changed, and **Target Shapes** is ignored. See [[Clearing all transforms]].

##### Separate Vertices
Moves the masked vertices of one shape into a new shape, the automation counterpart of *Shape ▸ Separate Vertices*.

| Option | Description |
|---|---|
| **New Shape Name** | Name of the new shape. It must not exist yet. |

Needs exactly one target shape and a non-empty mask.

##### Symmetrize Vertices
Mirrors the selected kinds of data across the X axis for the unmasked vertices of the target shapes, the automation counterpart of *Shape ▸ Symmetrize Vertices*. Masked vertices are left alone, just like in the vertex asymmetry dialog.

| Option | Description |
|---|---|
| **Vertex positions** | Mirror the rest positions of asymmetric vertex pairs. On by default. |
| **Unmatched vertices** | Also move vertices that have no mirrored counterpart onto the mirror plane. |
| **Slider data (all sliders)** | Mirror the morph data of every slider. |
| **Bone weights (all bones)** | Mirror the weights of every bone pair. |

Unlike the dialog, which lets you pick individual sliders and bones, the step applies its choice to all of them.

##### Smooth Vertices
Smooths the unmasked vertices of the target shapes like the smooth brush: the base shape, or the slider being edited. Partly masked vertices change less, so a smoothed mask border (see **Smooth Mask**) fades the smoothing out.

| Option | Description |
|---|---|
| **Iterations** | How many times the smoothing is applied (default 10). |
| **Strength** | Strength of each iteration, like the smooth brush strength (default 0.1). |
| **Follow Shapes** | Comma-separated shapes that move with the smoothed ones, such as trim or zippers lying on them. They take the moves of the nearest smoothed vertices. With **Regex** on, these are patterns too. |
| **Follow Radius** | How far (NIF units) a follow shape vertex can be from the smoothed shapes to move with them (default 1.5). |
| **Keep open mesh edges in place** | On by default. Smoothing pulls open edges in, opening gaps to zippers and trim attached there. |

##### Transform Shape
Applies movement, rotation, scaling, and/or inflation to target shapes.

| Option | Description |
|---|---|
| **Move X / Y / Z** | Translate by these amounts. |
| **Rotate X / Y / Z** | Rotate by these angles (degrees). |
| **Scale X / Y / Z** | Scale factors (1.0 = no change). |
| **Inflate X / Y / Z** | Move each vertex along its normal by this amount per axis. Useful for making shapes slightly larger/smaller while preserving form. |

##### Set Geometry Properties
Toggles geometry flags on target shapes.

| Option | Description |
|---|---|
| **Properties** | Add one or more property rows. Supported properties are `Skinned`, `Dynamic`, `Full Precision`, and `Sub Index`. |

`Skinned` adds or removes skinning data. `Dynamic` only applies to stream 100 NIFs. `Sub Index` requires stream 130 or newer. `Full Precision` only works on editable `BSTriShape` geometry.

##### Set Extra Data
Sets or creates named extra data blocks on target shapes, or on the NIF root node when **Target Shapes** is empty.

| Option | Description |
|---|---|
| **Block Type** | `NiStringExtraData`, `NiIntegerExtraData`, `NiFloatExtraData`, or `NiBooleanExtraData`. |
| **Name** | Extra data name. |
| **Value** | Value text. Boolean values accept `true/false`, `yes/no`, `on/off`, or `1/0`. |

If a block with the same name and type already exists, its value is updated. If the name already exists with a different type, automation logs a warning and does not create a duplicate block.

##### Delete Extra Data
Deletes named extra data blocks from target shapes, or from the NIF root node when **Target Shapes** is empty.

| Option | Description |
|---|---|
| **Name** | Extra data name to remove. |

#### Sliders

##### Clear Slider Data
Removes the slider morph data of the target shapes without deleting the sliders themselves.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of sliders to clear. Leave empty to clear every slider of the project. |
| **Keep the slider data of masked vertices** | On by default. With a mask set, only the unmasked vertices lose their data; without one, the whole slider is cleared for the shape. |

##### Clone Slider
Creates a copy of a slider, including its data for all shapes.

| Option | Description |
|---|---|
| **Source Slider** | Name of the slider to clone. |
| **New Slider** | Name of the copy. It must not exist yet. |

##### Conform Sliders
Generates slider data for target shapes by conforming them to the reference shape's slider deformations. Leaving **Target Shapes** empty excludes the reference shape.

| Option | Description |
|---|---|
| **Proximity Radius** | Search radius for finding nearby reference vertices (default 10). |
| **Max Results** | Maximum number of nearby vertices to consider (default 10). |
| **Smooth Results** | Smooth the generated result deltas after conforming. |
| **Smoothing Iterations** | Number of smoothing passes to run when **Smooth Results** is enabled (default 2). |
| **Smoothing Strength** | Strength used for smoothing result deltas (default 0.5). |
| **No Squeeze** | Prevent vertices from being pushed inward. |
| **Solid Mode** | Treat the reference as a solid volume instead of a surface. |
| **Axis X / Y / Z** | Which axes to conform along. All are on by default. |
| **Fix Clipping** | Run clipping fix immediately after conforming each shape/slider delta. |
| **Clipping Strength** | Strength percentage used by the conform-time clipping fix (default 50). |
| **Slider Names** | Comma-separated list of specific sliders to conform. Leave empty for all non-zap/non-UV sliders. |

##### Delete Slider
Removes a slider from the project.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of slider names to delete. |
| **Regex** | If checked, deletes all sliders that match the name as a regular expression (ignoring upper and lower case, anywhere in the name). The entries are joined with `, ` into one pattern, so use a single entry such as `^(Belly|Waist)$`. |

##### Negate Slider
Inverts the morph data of the given sliders for the target shapes.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of sliders to negate. |

##### Rigidify Parts
Makes the unmasked parts of the target shapes follow sliders without bending, e.g. buckles, gems and armor plates, like *Slider ▸ Rigidify Parts*. Mask everything else first. Masked vertices keep their morph, partly masked ones blend. The reference is never changed, and zap and UV sliders are skipped.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of sliders to rigidify. Leave empty for every slider with data on the target shapes. |
| **Mode** | *Each part moves and turns, keeping its size* (the default), *Each part moves, turns and scales evenly*, or *All unmasked vertices of a shape move as one part*. |
| **Clearance** | Moves each part out as a whole where it would sink into the reference with the slider at 100, keeping it this far outside (e.g. 0.02). Leave empty to leave the parts where the fit puts them. |
| **Max. Part Vertices** | Parts with more vertices keep bending with the morph, e.g. the cloth next to small clasps. 0 (the default) for no limit. |
| **Max. Part Length** | Parts longer than this along their longest side keep bending with the morph, e.g. wires and chains. 0 (the default) for no limit. |

##### New Combined Slider
Creates a new slider from the combined result of the currently applied slider values, the automation counterpart of *Slider ▸ Coalesce sliders*.

| Option | Description |
|---|---|
| **Slider Name** | Name of the new slider. It must not exist yet. |

##### New Zap Slider
Creates a zap slider that removes the **unmasked** vertices of the target shapes, so the mask marks what to keep. The automation counterpart of *Slider ▸ New Zap Slider*.

| Option | Description |
|---|---|
| **Slider Name** | Name of the new zap. It must not exist yet. |

Shapes without any unmasked vertices are skipped.

##### Set Slider Values
Sets slider values without baking them into geometry.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of slider names to set. Leave empty to set all sliders. |
| **Value** | The value to set (0% to 100%, default 100). |

##### Set Slider Properties
Sets metadata and default values on existing sliders.

| Option | Description |
|---|---|
| **Slider Names** | Comma-separated list of sliders to update. Leave empty to apply to all sliders. |
| **Zap** | Mark matching sliders as zap sliders, or leave unchanged. |
| **Hidden** | Mark matching sliders as hidden, or leave unchanged. |
| **Default (Small) / Default (Big)** | Default values (0-100) for regular sliders. Leave blank for no change. |
| **Default Zapped** | Shown when **Zap** is set to **Yes**. Controls whether matching zap sliders are zapped by default. |

#### Shaders

##### Set Shader Properties
Sets one or more shader values on target shapes.

| Option | Description |
|---|---|
| **Properties** | Add one or more property rows. Supported properties are `Shader Type`, `Specular Color`, `Specular Strength`, `Specular Power`, `Emissive Color`, `Emissive Multiple`, `Alpha`, `Env Map Scale`, `Eye Cubemap Scale`, `UV Offset`, `UV Scale`, `Lighting Effect 1`, `Lighting Effect 2`, `Skin Tint Color`, `Hair Tint Color`, and `Refraction Strength`. |

Properties that do not apply to the current shader or NIF version are skipped.

##### Set Texture Paths
Sets one or more texture slots on target shapes.

| Option | Description |
|---|---|
| **Paths** | Add one or more texture rows, each with a texture slot and path. |
| **Texture Slots** | Named slots include `Diffuse`, `Normal`, `Glow/Skin`, `Parallax`, `Environment`, `Env Mask`, and `Specular`. Raw slots `6` and `8` through `12` are also available for version-specific shaders. |

Only shapes with a `BSShaderTextureSet`-capable shader, and only slots valid for the current NIF version, are updated.

#### Masks

##### Clear Mask
Clears the current vertex mask on target shapes. Uses **Target Shapes** to choose which shapes to clear.

##### Grow/Shrink Mask
Moves the mask border of the target shapes outwards or inwards, like the *Tool ▸ Mask More/Mask Less* menu items.

| Option | Description |
|---|---|
| **Mode** | *Grow* extends the mask, *Shrink* pulls it back. |
| **Iterations** | How many times the border is moved by one ring of vertices (default 1). |

Each iteration first masks or unmasks the welded duplicates of the border vertices and only moves a full ring when there are none left, so the first iteration on a fresh mask usually only closes UV seams.

##### Invert Mask
Inverts the mask of the target shapes: fully masked vertices become unmasked and the other way around.

##### Load Mask
Loads a vertex mask from a mask file and applies it to target shapes.

| Option | Description |
|---|---|
| **Mask File** | Path to the mask file. |
| **Mask Name** | Name of the mask within the file. Must match the file's stored mask name. |

##### Mask Asymmetric
Masks everything **except** the asymmetric parts of the target shapes, so the steps that follow only work on those. This matches *Shape ▸ Mask Symmetric Vertices* and *Mask Symmetric Triangles*, where the mask protects the symmetric part of the mesh.

| Option | Description |
|---|---|
| **Mode** | *Asymmetric triangles* looks at the triangle layout only and ignores the checkboxes. *Asymmetric vertices* compares the selected kinds of data between mirrored vertex pairs. |
| **Vertex positions** | Vertex pairs whose rest positions do not mirror each other. |
| **Unmatched vertices** | Vertices that have no mirrored counterpart at all. |
| **Slider data (all sliders)** | Vertex pairs whose morph data does not mirror, for any slider. |
| **Bone weights (all bones)** | Vertex pairs whose weights do not mirror, for any bone pair. |

Like the menu items, this step only ever adds to the mask — it never unmasks anything, so it narrows an existing mask instead of replacing it.

##### Mask Box
Masks the vertices of the target shapes that are inside a box, as the shapes are shown at that moment (with the current slider values).

| Option | Description |
|---|---|
| **Min X / Y / Z** | Lower bounds of the box in NIF units (+X right, +Y front, +Z up). Default -100000. |
| **Max X / Y / Z** | Upper bounds of the box. Default 100000. |
| **Keep the mask outside the box** | Leave the mask of the vertices outside the box as it is instead of unmasking them. Off by default. |

With the default bounds, the box masks the whole shape.

##### Mask Covered Vertices
Masks the vertices of the target shapes that the cover shapes cover along the vertex normal, and unmasks the others. With **Target Shapes** empty, it works on the reference, so it finds the part of the body that an outfit hides. Invert the mask and add a zap slider (**New Zap Slider**) to hide what's covered.

| Option | Description |
|---|---|
| **Cover Shapes** | Comma-separated shapes that cover the target shapes. Leave empty for every outfit shape that isn't a target. |
| **Outside** | How far in front of a vertex (NIF units) the covering surface may be (default 2.0). |
| **Inside** | How far behind a vertex (NIF units) the covering surface may be, where it sinks in (default 1.0). |

A zap removes every triangle that touches a zapped vertex, so grow the mask a step or two after inverting it to keep the zapped area inside the outfit.

##### Mask Bone-Weighted Vertices
Same as **Mask Weighted Vertices**, but only for the given bones.

| Option | Description |
|---|---|
| **Bone Names** | Comma-separated list of bones whose weighted vertices are masked. |

##### Mask Slider-Affected Vertices
Replaces the mask of the target shapes with the vertices that the given slider has morph data for, like *Slider ▸ Mask Affected Vertices*.

| Option | Description |
|---|---|
| **Slider Name** | Name of the slider to read the affected vertices from. |

##### Mask Weighted Vertices
Replaces the mask of the target shapes with the vertices that have a weight greater than zero for any of their bones, like *Shape ▸ Mask Weighted Vertices*. Everything else becomes unmasked.

##### Save Mask
Writes the current mask of the target shapes into a named entry of an XML mask file, ready to be read back by **Load Mask**.

| Option | Description |
|---|---|
| **Mask File** | Path of the file to write. Relative paths are resolved against the project folder; missing folders are created. |
| **Mask Name** | Name of the entry inside the file. An entry of the same name is replaced. |
| **Keep the other entries of an existing file** | On by default. Turn it off to overwrite the file with just this entry. |

##### Smooth Mask
Smooths the mask of the target shapes, so a hard mask border becomes a gradient. Fixes and smoothing on the unmasked area then blend into their surroundings.

| Option | Description |
|---|---|
| **Iterations** | How many times the mask is smoothed (default 1). |

#### Nodes

##### Remove Unused Nodes
Deletes unreferenced NIF nodes from the current project.

#### Script

These two step types have no menu equivalent; they exist to make longer scripts easier to follow and to parameterize.

##### Set Variable
Defines a `{{KEY}}` placeholder for the steps that follow.

| Option | Description |
|---|---|
| **Name** | Name of the variable, without the curly braces. |
| **Value** | Value to substitute. Placeholders of variables that are already known are resolved first, so variables can be built from other variables. |

The placeholder variables from the collapsible section of the dialog are substituted once before the run, so a name that is already defined there has been replaced everywhere by the time the step executes and cannot be overridden — the step logs a warning in that case. In batch mode the runtime variables are reset for every file or slider set.

##### Log Message
Writes a message to the automation log.

| Option | Description |
|---|---|
| **Message** | Text to write. Placeholders are substituted, which makes this the simplest way to check what a variable resolved to. |
| **Level** | *Message*, *Warning* or *Error*. The message is written to the **Output Log** (and the log file in headless runs). The step itself never fails. |

---

## Tips

- Use **placeholder variables** to make scripts reusable. For example, define `{{OUTPUT}}` as your output folder and reference it in export paths.
- In batch mode, combine `{{BATCH_NAME}}` with custom variables to build dynamic paths, e.g. `{{OUTPUT}}/{{BATCH_NAME}}` as the **Output Folder** of **Export: Starfield Morphs**. **Export: File** names batch exports itself; use **Filename Prefix** or **Filename Suffix** (e.g. `_modified`) to change the name.
- Use the **Regex** option on target shapes to apply a step to shapes matching a pattern, e.g. `^(Hands|Feet)$`, or `.*` for every outfit shape. Patterns only match the reference shape with **Reference** checked.
- Steps that fail show the step's **Note** in the error dialog when running without a batch — use notes to remind yourself what each step does.
- The **Execute Selected** right-click option is useful for testing individual steps before running the full script.
- AI agents can run the same steps through the [[MCP server|MCP Server for AI agents]] (`run_steps`), with the step and field names of the saved XML.
