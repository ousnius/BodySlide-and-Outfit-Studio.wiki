## Introduction
Projects for BodySlide are created and saved in the Outfit Studio part of the program. Their files store the information about the meshes and sliders that are used to make up the project.

Once you've created a conversion or project in Outfit Studio, for example after following one of the guides, you can use the **File > Save Project As...** (CTRL+Shift+S) menu item and the following dialog will appear. Once a project has been saved, **File > Save Project** (CTRL+S) saves it again with the same settings.

![Save Project As](http://i.imgur.com/OXkWcBT.png)

## Filling out the fields
#### Display Name
The **name of the project**, as it will appear in the outfit list in BodySlide. This can be anything you want, but try to keep it relevant to the content.

#### To Project
This button **copies the current display name to the Slider Set File, Shape Data Folder and Shape Data File** fields below (as name.osp, name and name.nif). Unless you're creating a big pack of projects that requires custom folder structures, this button may be helpful to you.

#### Output File Name
The name of the output file of the project that **will end up in the game data path** after a build in BodySlide. **For Skyrim** (low/high weight output), this should **not** include _0 or _1 in the name. The file extension is not required, as it will automatically be appended when building.

#### Output Data Path
The location in the game's data path **where the output files will be placed** when building in BodySlide. This does **not** include the output file name (see image above).

#### SF Morph Path and Morph Target Shape (Starfield only)
These fields only show when the target game is Starfield.

* **SF Morph Path** is the folder for the `morph.dat` file that BodySlide builds, relative to the game data path, e.g. `meshes\morphs\human\female\chargen\body`. Leave it empty to build no `morph.dat`.
* **Morph Target Shape** is the shape that gets the morphs. Only one shape per armor addon can have morphs in Starfield. Choose **(None)** to build no morphs.

#### Weight Output
This selection decides if the project will show a separate **low and high weight section** in the BodySlide UI and if the output files have **_0 and _1** appended to their file names, or not. Low/High weight output is currently used **for Skyrim only**.

#### Slider Set File
The name of the **project .osp file** that will be saved to the **SliderSets** folder. There can be **multiple projects** inside of one .osp file, so if you make a pack of multiple projects, you can reuse the same file.

#### Shape Data Folder
The folder inside of the **ShapeData** directory, where the **mesh and slider data** files will be saved to. This can include multiple subfolders, such as **Dress\Torso** or **Dress\Necklace**.

#### Shape Data File
The file name for the **meshes of the project** that will be saved to the shape data folder from above.

#### Slider Data File (add-ons only)
The **.osd file** that holds the add-on's own slider data. It is saved to the shape data folder of the base project. For add-ons, the **Shape Data Folder** and **Shape Data File** are those of the base project and can't be changed, because an add-on uses the base project's NIF file and never writes it.

#### Base Project
The project whose sliders this project inherits, if it is a variant or an add-on. Only the slider data that the project adds or changes is saved with it.

* **Choose...** picks a slider set file and set to base the project on. You then choose between a **variant**, which has a NIF file of its own, and an **add-on**, which uses the shapes and NIF file of the base project. Add-on is only offered when the shapes of the project match those of the base project.
* **Clear** makes the project one of its own again, with all of its sliders and slider data.

See [[Base projects and add-ons]] for how these projects work.

#### Shared files hint
Below the fields, the dialog says whether other projects use the same NIF or .osd file. It is green when no other project uses them and orange when some do, listing those projects. Saving keeps the slider data of other projects in a shared .osd file. If saving would remove shapes from a shared NIF that other projects need, Outfit Studio asks before saving. It only asks when the dialog had finished looking for other projects when you clicked save, and **File > Save Project** (CTRL+S) never asks.

If a project only adds sliders to another project that uses the same NIF file, make it an add-on of that project with **Base Project > Choose...**, so that it saves only its own slider data.

#### Copy reference shape into output
While you're working on a project in Outfit Studio, it's possible that you have a **reference shape** loaded, highlighted in green. This toggle decides if said reference shape should be **saved permanently into the project** for BodySlide, or if it should be ignored. It's disabled when no reference is loaded.

#### Prevent morph file building in BodySlide
BodySlide won't build morph .tri files for this project, even when the user enables them.

#### Prevent removal of fully zapped shapes in BodySlide
BodySlide normally removes a shape from the output when zaps remove all of it. With this option, the shape stays in the file, unzapped but flagged as hidden. This is useful when the shape order and count matter, like for retextures using texture sets.

## Cloth data
If cloth physics data (BSClothExtraData) was loaded at some point, saving asks which one to write to the output, as a NIF can only hold one. Every loaded block is listed, plus **None**. The latest HKX import is preselected, else the cloth data of the saved shapes, else cloth data that drives a bone the shapes are weighted to, such as the physics bones of the reference.