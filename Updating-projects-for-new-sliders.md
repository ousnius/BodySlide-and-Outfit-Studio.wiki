## Introduction
This guide will show you the steps required to update a project to a new version of the reference or body that was used, so that **new sliders will work** and become available in BodySlide.

The reference with its sliders has to be **swapped out** for the updated one without breaking the already existing slider data for the project.

## Step-by-step example
1. ![Load Project](http://i.imgur.com/viWOwuL.png) Load the project that you want to update using **File > Load Project...** (CTRL+O).

2. Open **File > Load Reference...** and choose the updated reference. Before clicking OK, check the **Merge** options:

    * **Zaps** (on by default) keeps the zaps of the project.
    * **Sliders** keeps the other sliders of the project and their slider data. Tick it, so that sliders you already fixed stay as they are.
    * **Append new sliders** (on by default) adds the new sliders of the reference at the end of the slider list. Unticked, they aren't added.

    If the new sliders come from an add-on of the body rather than the body itself, also tick **Load sliders of installed add-ons of the reference**. See [[Base projects and add-ons]].

    With neither Zaps nor Sliders ticked, all sliders of the project are removed, and zaps or extra sliders that only the project had are gone. Only with **Append new sliders** ticked does the project get the sliders of the reference then.

3. Next, **uncheck all slider checkboxes** in the list to the right and then **check only those of the newly added or changed sliders**. Shift+click a checkbox to check or uncheck a range of sliders. That way, the previous slider data of the other sliders that weren't changed stays the same and you don't have to fix clipping for those again.

4. Use the **Slider > Conform All** (CTRL+Shift+C) menu item. This conforms all outfit shapes in the project to the sliders that are currently checked.

5. Check the new sliders for clipping and fix it in their edit mode, as described in [[Creating a BodySlide project]].

6. Finally, **[[save the project|Saving a project]]** and it should now make use of the updated reference and include the latest sliders.

## Sliders that were lost
If the project's zaps or extra sliders were removed by loading the reference without the merge options, don't save. Load the project again with **File > Load Project...**, discarding the changes, and repeat step 2 with **Zaps** and **Sliders** ticked.
