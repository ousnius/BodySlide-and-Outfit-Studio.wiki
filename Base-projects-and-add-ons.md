## What are base projects?
A project can be based on another project, its **base project**. It inherits the sliders and slider data of the base project and only saves what it adds or changes. When the base project gets updated, the projects based on it pick up the changes without being saved again.

There are two kinds of projects with a base project:

* A **slider add-on** adds sliders to a project, such as a body, without touching its files. It uses the shapes and NIF file of its base project and never writes them. Only its own slider data is saved, in an .osd file of its own. Use it to ship extra sliders for a body or outfit made by someone else.
* A **variant** is a copy of a project with a NIF file of its own, so its shapes can change. It inherits the sliders of its base project and saves only the slider data it adds or changes. Use it for a different version of an outfit, like a shorter skirt, that should keep the sliders of the original.

## Creating an add-on or variant
### With the New Project wizard
1. Open **File > New Project...** (CTRL+N).
2. Under **Project Type**, choose **Slider add-on to a project** or **Variant of a project**. The reference box turns into a **Base Project** box.
3. Pick the base project from the template list or a slider set file (.osp) and its slider set, then click next.
4. Enter a display name. It starts out as the base project's name plus "Add-on" or "Variant". There is no outfit or texture to choose, as the project starts out as a copy of its base project.

The project now has every slider of its base project, all of them inherited. Add new sliders, edit existing ones or change shapes (variants only), then save it as usual.

### From an existing project
In the **File > Save Project As...** dialog, use **Base Project > Choose...** to pick a base project. You then choose between a variant and an add-on. Add-on is only offered when the shapes of the project match the base project's. Sliders and slider data that equal the base project's are inherited from then on, and only the rest is saved. **Clear** makes the project one of its own again. See [[Saving a project]].

When other projects already use the same NIF file, the Save Project As dialog says so and suggests making the project an add-on of one of them.

## Working on add-ons and variants
* The project's base project is shown on the project's entry in Outfit Studio's shape list, e.g. "Add-on of CBBE Body", and next to the outfit list in BodySlide.
* An add-on can't change the shapes of its base project. If you edit them and save, Outfit Studio offers to save the project as a variant with a NIF file of its own instead. Renaming shapes of an add-on isn't possible either.
* Editing an inherited slider makes its data the project's own. Deleting or renaming an inherited slider leaves it out of the project, while the base project keeps it.
* **Slider > Slider Data...** lists the slider data of every slider and shape with its source:
  * **Inherited**: comes from the base project, which owns it. Editing it makes it the project's own.
  * **Overridden**: stored in the project's own data file, in place of the base project's data.
  * **Local**: stored in the project's own data file.
  * **Linked**: stored in the data file of another project in the same data folder.
  * **External**: stored in the shape's data folders, separate from the project.

  The dialog can filter by name, source and status (found or missing). Its buttons make data local or external, edit the data folders of external data and **Revert to Base**, which replaces overridden data with the base project's again. The **Slider Data** section of **Slider > Properties...** (TAB) has the same buttons for one slider.

## Add-ons in BodySlide
* Add-ons and variants are marked in BodySlide's outfit list, e.g. "CBBE Body Add-on (add-on)".
* An add-on that writes the same output file as its base project is built together with it. It doesn't show up as an outfit of its own then: selecting or building the base project includes the add-on's sliders. Building it by name from the command line builds the base project.
* An add-on with an output file of its own is a separate outfit that builds the shapes of its base project.
* Variants get the new sliders of their base project's add-ons too.
* If the base project isn't installed, the project is built as it was last saved, and BodySlide shows the base project as not found.
* BodySlide warns before deleting a project that others are based on.

### Add-on sliders on outfits
Outfits made for a body don't have the sliders that add-ons of the body add. BodySlide can conform those sliders onto outfits when building, with the **Conform Add-on Sliders** checkbox (default in the settings, `--conformaddons` on the command line). Auto-conformed sliders are shown in orange, add-on sliders in blue. See [[BodySlide main window]].

BodySlide knows which body an outfit was made with from its reference shape: the reference info saved with the project, or shape data folders that point to the body's data folder.

In Outfit Studio, an outfit can get those sliders properly with **Load sliders of installed add-ons of the reference**, an option of the New Project wizard and the Load Reference dialog. Sliders conformed from them are saved as needing their add-on, so BodySlide only shows them where the add-on is installed. In Outfit Studio's slider list, they are shown in blue, with a tooltip that names the add-on.

### No Auto-Conform
In an add-on's **Slider Properties**, **No Auto-Conform** keeps a slider off outfits: BodySlide's Conform Add-on Sliders leaves it out. It still works on the body and its variants. Outfits that contain the body's shape get the slider on that shape only, without conforming and also without Conform Add-on Sliders, while the other shapes of the outfit don't move. Outfit Studio still loads the slider onto an outfit's reference with the add-on sliders, so it can be conformed by hand. Variants and add-ons inherit the option, unless they change the slider's properties: then they keep the option the slider had at that point.

### Several base projects
Bodies often come as more than one project: the BodySlide project in `SliderSets` and a reference project in `RefTemplates`, either as a copy of it or with other shapes. Outfits made with any of them get the sliders of the body's add-ons.

An exact copy of the base project (same set name, shapes and NIF file) in another file counts without anything else. For a project with other shapes, the add-on lists it as a further `<BaseProject>` entry in its project file. The first entry gives the add-on its shapes and data and is the one BodySlide builds it with. The add-on's new sliders are conformed to the other projects from the first base project's shape. There is no dialog for these entries: add them to the .osp file by hand, or through the MCP server.

```xml
<SliderSetAddOn name="My Body Add-on">
    <BaseProject ProjectFile="SliderSets\MyBody.osp" ProjectName="My Body"/>
    <BaseProject ProjectFile="RefTemplates\MyBody Ref.osp" ProjectName="My Body Ref"/>
    ...
</SliderSetAddOn>
```

## Toggle sliders
A slider can be a **toggle**: BodySlide shows it as a check box that switches on a whole look at once. Set it up in **Slider > Properties...** (TAB):

* Tick **Toggle**. A slider is either a zap or a toggle, not both.
* **Value when ticked** is the percent that BodySlide applies the slider at while the toggle is ticked.
* The list below sets other sliders and zaps while the toggle is ticked. Tick **Set** for each one and enter its **Value**. Zaps are zapped at any value above 0.
* Under **Default Values**, **Ticked** makes the toggle ticked by default.

While a toggle is ticked, BodySlide greys out the sliders and zaps it holds. A toggle doesn't need slider data of its own, so it can also just set other sliders.

## Older versions
Project files with base projects stay readable by older versions:

* Before 6.1.0, variants build as they were saved, since they are saved with their inherited sliders. Add-ons are hidden and toggles show as normal sliders.
* 6.1.0 only reads the first `<BaseProject>` entry and ignores No Auto-Conform. Saving the project with it drops the other entries and the option.

## Packing
**File > Pack Projects...** leaves out the data that variants and add-ons inherit, though an add-on still packs its base project's NIF file, and lists the base projects that aren't in the pack, see [[Packing projects for sharing]].
