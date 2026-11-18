## What are groups for?
Groups in BodySlide are multiple project entries bundled together under one name. They can be used to **filter the outfit list** and/or choose which ones to use for a **batch build**.

Slider presets are saved to specific groups as well, so that they will appear only for those. For that reason, all bodies and outfits of a specific set of sliders need to be added to a **master group** that can be used for all presets. In the image below, this would be the **CBBE** group.

The group filter can be adjusted at the top of the BodySlide frame by clicking the magnifying glass icon and then **Choose Groups**. The result of the filter will show in the outfit and batch build list.

![Group Filter](http://i.imgur.com/3bmCcrP.png)

You can also type group names into the **Filter groups...** box, separated by `,` or `;`. The names have to match exactly, there is no partial matching. The group name **Unassigned** shows the outfits that aren't in any group. An empty box shows all outfits.

The magnifying glass menu also has **Refresh Groups**, which reloads the group files from disk.

To make a group from the outfits that are currently listed, use **Save Outfit list as group...** from the menu of the **Filter outfits...** box.

## Creating and editing groups
To **create new groups or edit existing ones**, open the group manager dialog with the **Group Manager** button in the BodySlide frame. If you want to edit an existing group file, click the **browse** button and select the XML file it's stored in. To create a new group file, simply start adding groups and members in the manager window, then click **Save As...** to choose where to save it. **Save** only becomes available once a file was loaded or saved and there are unsaved changes. If you close the manager with unsaved changes, it asks whether to save them.

The panel in the top-left corner has a **list of all groups**. You can add new ones below by typing a group name into the text box and clicking the **Add Group** button. **Remove Group** deletes the selected group, and double-clicking a group renames it. If you are adding an outfit to its own group for easier batch building, make sure to add it to the matching **master group for the body** as well, if one exists.

To add a new member to a group, **select the group first** and the members you want to add to it afterwards from the **Outfits** list on the right side of the group manager. Then click the **<< Add** button below. The current members of the selected group are listed in the bottom-left corner, and **Remove >>** removes the selected ones from the group.

* Both lists allow selecting several entries at once.
* Double-clicking an outfit adds it to the group, double-clicking a member removes it.
* The **Outfits** list only shows outfits that aren't members of the selected group yet. Its **Outfit Filter** box narrows it down by name.
* The member and outfit lists are only available while a group is selected.

BodySlide loads the group files from the **SliderGroups** folder, so that's where they should be saved to once you're done editing. The groups are reloaded when the manager is closed.

![Group Manager](http://i.imgur.com/Ot89mhI.png)