## What are reference templates?

Reference templates are reusable shortcuts for loading a known slider set as a reference in Outfit Studio. They are not project files by themselves. A template only tells Outfit Studio which slider-set file, set name, and optionally which shape to load.

Templates are used by:

* The first page of the **New Project** wizard, where a template is the reference of a new project or the base project of an add-on or variant
* The **File > Load Reference...** dialog in Outfit Studio
* The **File > Convert / Replace Reference...** (CTRL+Shift+R) wizard, for both the conversion reference and the new body reference
* The **Load Reference** step in the Automation dialog, where choosing a template auto-fills the source file, set, shape, and **Load all shapes** option

## Where templates are loaded from

Outfit Studio loads reference templates from both of these locations in the BodySlide project folder (the **Project Path** from the settings, or the BodySlide folder):

* `RefTemplates.xml`
* Every `.xml` file inside the `RefTemplates` folder, including its subfolders

This lets mod authors ship extra template packs without forcing users to merge everything into one file.

## XML format

Use the following structure:

```xml
<RefTemplates>
    <Template sourcefile="SliderSets/CBBE.osp" set="CBBE Body" shape="CBBE">CBBE Body</Template>
    <Template sourcefile="ConversionSets/VanillaToCBBE.osp" set="Vanilla To CBBE" loadAll="true">Vanilla To CBBE</Template>
</RefTemplates>
```

Each `<Template>` element supports these values:

* **Text content** is the display name shown in the template list.
* **sourcefile** points to the `.osp` file that contains the slider set. Relative paths are resolved from the BodySlide project folder. Absolute paths also work, but relative paths are usually better for distributable template packs.
* **set** is the slider-set name inside that `.osp` file.
* **shape** is the shape that should become the reference when loading a single reference shape.
* **loadAll** changes the behavior from “load one reference shape” to “add all shapes from this slider set”. When `loadAll="true"`, the `shape` attribute is ignored.

## Defining good templates

### Single-reference templates

Use these when you want a known base/reference shape.

```xml
<Template sourcefile="SliderSets/CBBE.osp" set="CBBE Body" shape="CBBE">CBBE Body</Template>
```

If `shape` is omitted, Outfit Studio falls back to the first shape found in the referenced NIF. That can work, but explicitly naming the intended shape is safer.

### Load-all templates

Use these when the template should import every shape from the selected slider set instead of choosing one base shape.

```xml
<Template sourcefile="ConversionSets/VanillaToCBBE.osp" set="Vanilla To CBBE" loadAll="true">Vanilla To CBBE</Template>
```

This is useful for conversion sets and other multi-shape references.

## Packaging and organization

* Templates can stay in the root `RefTemplates.xml` file, or you can split them across multiple XML files in the `RefTemplates` folder.
* Keeping mod-specific templates in separate files makes updates easier and avoids merge conflicts.
* The template name is just a display label, so use unique names to avoid confusing duplicate entries in the picker.

## Keeping templates hidden from BodySlide users

If you want a project to be available as a reference template in Outfit Studio but not show up as a normal BodySlide project, keep the referenced `.osp` outside the usual `SliderSets` lineup that end users browse directly. For example, conversion-only projects can live in a separate folder such as `ConversionSets` while still being referenced by template XML. Outfit Studio always saves projects to `SliderSets`, so move the .osp file there after saving.

## Loading a template as the reference

The **Load Reference** dialog has a few options that decide what happens to the sliders the project already has:

* **Merge: Zaps** (on by default) keeps the zaps of the project.
* **Merge: Sliders** keeps the other sliders of the project.
* **Append new sliders** (on by default) adds the sliders of the reference that the project doesn't have at the end of the slider list. Unticked, they aren't added.
* **Load sliders of installed add-ons of the reference** also loads the sliders that installed add-ons add to the reference project. See [[Base projects and add-ons]].

With neither merge option ticked, all sliders of the project are removed, and with **Append new sliders** ticked they are replaced by those of the reference. Sliders that aren't checked in the slider list are always kept when a merge option is ticked. The dialog remembers these choices.

For load-all templates, the shapes and sliders are added to the project and the merge options don't apply.

## Templates of bodies with add-ons

Bodies often come as more than one project: the BodySlide project in `SliderSets` and a reference project in `RefTemplates`. When the template points to an exact copy of the body's project (same set name, shapes and NIF file), add-ons of the body work with it as they are. A reference project with other shapes, such as a reference with extra parts, can be listed as a further base project in the add-on, see [[Base projects and add-ons]].

## Related pages

* [[Conversion references and using them]]
* [[Updating projects for new sliders]]
* [[Base projects and add-ons]]
* [[Automation Dialog]]