## Overview
The BodySlide window is where you choose an outfit or body, set its sliders or pick a preset, and build the result into the game's data folder.

[![BodySlide](http://i.imgur.com/pbn0xGAb.png)](http://i.imgur.com/pbn0xGA.png)

For keyboard shortcuts, see [[Keyboard Shortcuts]]. For presets and groups, see [[Body Presets]] and [[Group Manager]].

## Outfit/Body and Preset
**Outfit/Body** lists the installed projects, except add-ons that build into their base project's output, since those are built with the base project. **Preset** lists the presets that share a group with the selected outfit or body.

* The star button next to each list makes the selected entry a favorite. Favorites are listed first and are kept separately for each target game.
* Type the start of a name to jump to it, whether the list is open or closed. While the list is open, typing only moves the highlight, and **Enter** or a click selects it.
* Add-ons and variants of other projects are marked with **(add-on)** or **(variant)** after their name. Below the lists, a label names the base project ("Add-on of ..." or "Variant of ..."), in red when the base project isn't installed. Another label shows how many add-ons give the outfit sliders, with their names in its tooltip. See [[Base projects and add-ons]].
* The buttons next to the outfit list delete the project from its project file and open it in Outfit Studio. Deleting a project asks for confirmation, and when other projects are based on it, the prompt names them; those keep the sliders they were last saved with.
* The buttons next to the preset list delete the preset and edit its groups. **Save** writes the current slider values to the selected preset, **Save As...** saves them as a new preset.

## Filters
* **Filter groups...** shows only the outfits of the groups typed into it. The magnifying glass menu has **Choose groups...** and **Refresh Groups**. See [[Group Manager]].
* **Filter outfits...** filters the outfit list by name. Its magnifying glass menu has:
  * **Refresh Outfits**, to reload the projects from disk.
  * **Regular Expressions**, to use the filter text as a regular expression.
  * **Has Zap Options**, to show only outfits with zaps.
  * **Hide Conflict Losers**, to hide the outfits that won't be built because another outfit is chosen for the same output (see [Outputs and conflicts](#outputs-and-conflicts)).
  * **Browse outfit folder...**
  * **Save Outfit list as group...**, to make a group from the outfits that are listed.
* **Filter presets...** and **Filter sliders...** filter the preset list and the sliders.

The batch build list shows the outfits that the group and outfit filters let through. The text of the group, outfit and preset filters is kept for the next start, and **CTRL+Shift+A** clears all filter boxes.

## Sliders
Sliders are grouped into categories, which can be shown or hidden. Projects with weight output (Skyrim) have a **Low Weight** and a **High Weight** column, and the buttons at the bottom copy the values of one to the other.

* **Zaps** are check boxes that remove parts of the outfit when building. The choices are remembered for each outfit.
* **Toggles** are check boxes as well. Ticking one applies its slider and holds other sliders and zaps at values of its own.
* Slider names in **blue** come from an add-on of the project. Slider names in **orange** were conformed automatically from an add-on of the body (see below). Their tooltip tells where they come from.

## Building
**Build** builds the selected outfit or body, **Batch Build...** builds several at once. **Show Preview** / **Hide Preview** shows or hides a preview of the current slider values next to the sliders. The preview is a separate window instead when it was popped out or is set to always be detached.

* Hold **CTRL** while clicking **Build** to build to the working directory (normally the BodySlide folder), or while clicking **Batch Build...** to choose a target folder.
* Hold **ALT** to delete the output files instead of building them.

Options next to the buttons:

**Build Morphs**  
Builds a morphs (.tri) file alongside the meshes, so the sliders can be used in-game. This needs other mods that make use of the morph data.

**Force Body Normals**  
Adds normal and tangent data to the body meshes, including bodies within outfits, for Skyrim Special Edition and VR. It's only shown when **Show 'Force Body Normals'** is turned on in the settings. Only use it with a tangent space body mod.

**Conform Add-on Sliders**  
Gives outfits the sliders of their body's add-ons that they don't have yet. They are conformed when building, like Conform in Outfit Studio does, and marked in orange. The result can be rough for big changes. Add-ons of the outfit itself, with handcrafted sliders, take their place. **Conform Add-on Sliders By Default** in the settings turns it on at startup, and command-line builds use `--conformaddons` instead (see [[Command‐line arguments]]).

Sliders that an add-on keeps off outfits ("No Auto-Conform" in Outfit Studio's Slider Properties) are never conformed. Outfits get them on their body shape only, the shape made from the body, while their other shapes don't move. This doesn't need the checkbox.

**Fix Clipping**  
Pushes outfit shapes out of the body where they go into it when building and previewing. The body is the skin shape in the outfit's own file. In the preview, an outfit without one uses the project's reference body instead. The slider sets the strength, 0 turns it off. A batch build with it asks for confirmation first, since the fix can distort some meshes. Check the results one by one in the preview.

## Outputs and conflicts
The path below the sliders is the output file the game uses for the selected outfit. Several outfits can write the same output, for example a body and the outfits of another body that replace it.

* The checkbox in front of the path makes the selected outfit the **default outfit choice in Batch Build** for that output.
* When other outfits write the same output, the path is shown in cyan if the selected outfit is the chosen one and in yellow if another one is. Right-click the path to switch to one of the other outfits.
* When a batch build contains several outfits for the same output, BodySlide asks which one to build. The choice is saved to `BuildSelection.xml` in the BodySlide folder and used for later builds. Where no choice was saved, the outfit last built to that output is the default.
* The checkbox and the path colour only reflect a saved choice. Without one, every outfit of that output shows yellow with the checkbox cleared, even though a batch build picks the last-built outfit.

## Build records
BodySlide remembers what was last built to each output of the output folder: the outfit, the preset, the time, and the slider and zap values that differed from the preset. The records are kept in `BuildSelection.xml`. Builds to the working directory or another folder (CTRL) aren't recorded, and deleting the output files (ALT) removes the record.

The label next to the output path shows the record of the selected outfit:

| Label | Meaning |
|-------|---------|
| Not built | No build of this output was recorded. |
| Built with this preset | The outfit was last built with the selected preset. |
| Built with 'Preset' | The outfit was last built with another preset. |
| (modified) | The slider values were changed from the preset for that build. |
| Built from 'Outfit' | Another outfit was last built to this output. |

Its tooltip shows the details and the changed values.

### Batch build list
The batch build dialog lists the outfits with these columns:

| Column | Meaning |
|--------|---------|
| Outfit | The outfit. Checked outfits are built. |
| Built | The outfit was last built to its output. |
| Modified | That build had slider values that differed from its preset. |
| Preset | The preset of that build. |
| Built Instead | Another outfit that was last built to the same output. |

Several rows can be selected at once, and **Space** checks or unchecks the selected rows. Right-click the list for **Select None**, **Select All**, **Invert Selection**, **Select Built** (the outfits last built to the output folder) and **Select Not Built With This Preset** (the default choices, except the ones last built with the current preset).

Outfits that write the same output as the saved or last built choice start unchecked.
