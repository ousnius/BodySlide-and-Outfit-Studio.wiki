To share projects with friends or make them ready for release, several files have to be collected. This is made easier using a functionality in Outfit Studio that allows packaging up all of the required files into a folder or ZIP archive automatically.

Go to **File > Pack Projects...** in the menu bar of Outfit Studio and you will see the following dialog.

![Pack Projects](https://i.imgur.com/gewm0s1.png)

Select the projects you want to share in the list. The **Project Filter** box above it narrows the list down by name, and a right-click on the list offers **Select None**, **Select All** and **Invert Selection**.

The selected projects are merged into a single project file (.osp) with the name from the **Merged file name** box. Choose **Pack Folder...** or **Pack Archive...** to create a folder or ZIP archive with all the necessary files the project(s) need to work. The files are placed in the folder structure of the game, `CalienteTools\BodySlide` for Skyrim, Skyrim SE and Skyrim VR and `Tools\BodySlide` for the other games, with the project file in `SliderSets` and the meshes and slider data in `ShapeData`.

Optionally, you can select a **group file** (XML) that will be copied to the `SliderGroups` folder of the pack as well.
You can also access the **Group Manager** from within Outfit Studio here to create the groups beforehand.

## Variants and add-ons
Variants and add-ons only get the slider data that they own. The data they inherit from their base project isn't packed with them, since it comes from the base project. An add-on still packs its base project's NIF file, as it builds from it. When their base project is packed too, the variants and add-ons point to it in the merged file. If a base project isn't part of the pack, Outfit Studio lists it after packing, because users need to have it installed. See [[Base projects and add-ons]].
