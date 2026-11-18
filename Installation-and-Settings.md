## Installation
Simply download the program to your mod manager from one of its mod pages on Nexus Mods (see [[Releases]]).

Manual installation is possible, but making use of mod managers is recommended, as well as keeping the program in the default folder provided with the download for the specific game, as this will make installing addons easier.

Before trying to configure the program, make sure you have set up a proper installation.

* When using mod managers, please follow the following instructions for installing and running BodySlide.
* Generally, make sure to read the description of the mod page you downloaded BodySlide or a body mod from.

### Related Documentation
* For command-line startup and automation options, see [[Command‐line arguments]].
* For Outfit Studio automation scripts, see [[Automation Dialog]].
* For source builds and automated test setup, see [[Running Tests]].

***

#### Manual Installation
1. Simply download the file and extract into your game installation's "Data" folder using 7-zip. The Skyrim (LE) archive comes with a FOMod installer: extract the contents of its "00 BodySlide" folder instead.
2. Make sure the folder structure is correct: "_\<game folder\>/Data/CalienteTools/BodySlide"_ for Skyrim and "_\<game folder\>/Data/Tools/BodySlide"_ for Fallout 4, Starfield and others.
3. After you're done, the executables for you to launch can be found in aforementioned folder: **BodySlide.exe** and **OutfitStudio.exe**.

#### Vortex
1. Download and install the archive to Vortex like you would do with any other mod and enable it.
2. Make sure your Vortex deploys correctly by clicking the "Deploy Mods" toolbar button in the "Mods" section.
3. In the dashboard, go to "Add Tool".
4. In the "Target" field, choose the "BodySlide.exe" file from your game installation's real data folder, **NOT** the Vortex mods folder: _"\<game folder\>/Data/CalienteTools/BodySlide"_ for Skyrim and _"\<game folder\>/Data/Tools/BodySlide"_ for Fallout 4, Starfield and others. Add "OutfitStudio.exe" the same way if you use it.
5. Install any BodySlide addons such as body mods and outfits to Vortex as well.

[GIF of the Vortex installation process](https://staticdelivery.nexusmods.com/mods/1704/images/201/201-1537370120-1864925415.gif)

#### Mod Organizer
1. Download and install the archive to MO like you would do with any other mod and enable it.
2. Add a shortcut to the "BodySlide.exe" file from the "Data" tab and set it to run from your game's real data folder, **NOT** the MO mods folder: _"\<game folder\>/Data/CalienteTools/BodySlide"_ for Skyrim and _"\<game folder\>/Data/Tools/BodySlide"_ for Fallout 4, Starfield and others. Add "OutfitStudio.exe" the same way if you use it.
3. Install any BodySlide addons such as body mods and outfits to MO as well.

#### Troubleshooting
* Make sure you've installed the body mod for the matching game (download CBBE SE for Skyrim SE/AE, not CBBE LE).
* If using mod managers such as Vortex and MO, first confirm that other mods are generally working in-game.
* If using mod managers such as Vortex and MO, set up your BodySlide shortcut to point to the real game folder (Steam folder) instead of the Vortex/MO specific mods folders.
* For further help with mod managers, please ask for guidance in their respective communities.

***

## Target Game
When running the executable for the first time, the following dialog window will show.

[![Target Game](https://i.imgur.com/B2bocmem.png)](https://i.imgur.com/B2bocme.png)

Select the "Data" folder of the game you want to use both BodySlide and Outfit Studio for and continue.

Games that are found in the registry will automatically have their paths filled out, but you can only choose one target game at the same time. You can change this selection later on in the settings dialog.

The first-run dialog lists Oblivion, Fallout 3, Fallout New Vegas, Skyrim, Fallout 4, Skyrim Special Edition, Fallout 4 VR, Skyrim VR and Starfield. Fallout 76 can only be chosen in the settings dialog.

## Settings
The settings dialog can be opened with the **Settings** button of the main BodySlide window and with **File > Settings** in Outfit Studio. Both programs share most of the settings, but each one hides the fields that only apply to the other one:
* BodySlide hides **Single Instance** and **MCP Server**.
* Outfit Studio hides **Preview Always Detached**, **Preview On Left Side** and **Conform Add-on Sliders By Default**.

Changing the language or the appearance takes effect after a restart.

[![Settings](https://i.imgur.com/AaTBoawm.png)](https://i.imgur.com/AaTBoaw.png)

### Game
**Target Game**  
The game you intend to use both BodySlide and Outfit Studio for. Changing this option will adjust the game data path and reference skeleton as well, make sure they're correct.

**Game Data Path**  
This path is supposed to point to the "Data" folder of the active target game. It is used for telling the program where to load resources from and build the output files of projects to.

**Output Path**  
Optional override for the path to build output files to. When filled, the game data path is used to load resources from and the output path is used for building in BodySlide.

### Advanced
The **Advanced** section is collapsed by default.

**Project Path**  
Optional override for the path to load files related to BodySlide projects from (SliderSets, ShapeData, SliderGroups, SliderPresets and so on). If empty, or if the folder doesn't exist, the executable's folder is used when it has a SliderSets folder, else the BodySlide folder in the game data path (CalienteTools/BodySlide or Tools/BodySlide).

**Extra Data Folders**  
Folders laid out like the game's Data folder, for example a mod that isn't installed. Textures, materials and meshes are looked up in them after the game data path, and their archives are loaded too. Use **Add...** and **Remove** to edit the list. The list is kept separately for each target game.

**Preview Always Detached** (BodySlide)  
Keeps the preview as a separate window. Closing it hides the preview instead of docking it back into the main window.

**Preview On Left Side** (BodySlide)  
Docks the preview on the left side of the main window instead of the right side.

**Conform Add-on Sliders By Default** (BodySlide)  
Starts BodySlide with **Conform Add-on Sliders** turned on. See [[BodySlide main window]].

**Show 'Force Body Normals'**  
Shows the **Force Body Normals** checkbox in BodySlide for Skyrim Special Edition and Skyrim VR. Building with it adds normal and tangent data to the body meshes, including bodies within outfits. Only use it with a tangent space body mod.

### General
**BSA Textures**  
Enables or disables loading textures from the BSA/BA2 archives of the data folder and the extra data folders, for the preview windows. Materials and meshes in archives are still loaded.

**Left Mouse Pan**  
Enables or disables panning with the left mouse button in Outfit Studio. Bear in mind that the left mouse button is also used for brush actions.

**Brush Settings Near Cursor**  
Opens the brush settings of Outfit Studio next to the mouse cursor when pressing **Space**, instead of at the **Brush Settings** button of the toolbar.

**Mask History**  
Adds mask brush strokes and vertex selection to the undo history of Outfit Studio.

**Shape Hover Highlight**  
Highlights a shape in the Outfit Studio view while hovering over its name in the shape list.

**Single Instance** (Outfit Studio)  
What happens when files are opened while Outfit Studio is already running: **Ask (Message Box)**, **Open in Existing** or **Open in New**.

**MCP Server** (Outfit Studio)  
Starts the MCP server with Outfit Studio, so AI agents on this computer can control it. The number next to it is the port (47823 by default). See [[MCP Server for AI agents]].

**Language**  
This enables the selected language for the program, as long as the translation files for it exist and are translated.

**Appearance**  
**System**, **Light** or **Dark** look of the program windows. It only has an effect on Windows.

### Data Files
A selection of all BSA/BA2 archives that are scanned for resources as needed, such as material or texture files. Try to keep these to a minimum for performance reasons. You can disable archives that contain sound files only, for example. The unchecked archives are remembered separately for each target game.

### Rendering
**Perspective View**  
Enables or disables the perspective view in the render window.

**Complex Material**  
Enables or disables Complex Material shading for Skyrim, where the environment mask texture holds a glossiness map in its green channel and a metalness map in its blue one. Turn it off to render such textures the way vanilla does.

**True PBR**  
Enables or disables True PBR shading for Skyrim (Community Shaders), used by shapes with the "Unused 01" shader flag set. Turn it off to render such shapes the way vanilla does.

Perspective View, Complex Material and True PBR are saved separately for BodySlide and Outfit Studio.

**Background Color**  
The background color for the render window of both BodySlide and Outfit Studio.

**Wireframe Color**  
The color of the wireframe.

**Point Color (normal/masked)**  
The colors of the vertex points in Outfit Studio, for normal and for masked vertices.

### Reference Skeleton
**File**  
This is the reference skeleton file that Outfit Studio uses to create a list of bones and read bone transforms from.

**Root Node**  
The root node name can differ from game to game. It needs to be correctly set up in order for Outfit Studio to know where to start reading the list of bones from.

## Config.xml
A few options are currently only found in the Config.xml file itself. Config.xml is shared by both programs. BodySlide.xml and OutfitStudio.xml next to it keep the settings of each program, such as window sizes, the last selections and the favorites.

**GroupAliases**  
Group aliases provide a way for presets saved under older group names to still apply when a group has been renamed. You can also merge several groups into one by linking them to eachother. Each alias names the old group and the group it now belongs to:
```xml
<GroupAliases>
    <GroupAlias alias="Old Group Name" group="New Group Name"/>
</GroupAliases>
```

**DefaultGroups**  
Groups that are used for outfits that aren't a member of any group, to decide which presets appear for them:
```xml
<DefaultGroups>
    <GroupName>CBBE</GroupName>
</DefaultGroups>
```

**Input/SliderMinimum and Input/SliderMaximum**  
Sets the minimum and maximum slider values for the sliders of BodySlide and Outfit Studio. This allows you to experiment more easily with sliders. There might be clipping outside of the 0-100 range and it's not supported!

**WarnMissingGamePath**  
Set to `false` to stop the warning on startup when no game data path was found.

**LogLevel**  
How much is written to the log files, Log_BS.txt and Log_OS.txt next to the programs. 0 logs fatal errors only, 1 also errors, 2 also warnings and 3 (the default) also messages, which is the most detailed. -1 turns logging off.

**OptimizeForSSE**  
When Skyrim (LE) NIFs are loaded with Skyrim Special Edition or VR as the target game, Outfit Studio asks once per session whether to optimize them for SSE. Set this to `true` or `false` to always use that answer without asking.

**Rendering/TenBitColor**  
Rendering uses 10-bit color where the graphics driver offers it, so smooth gradients don't show bands. Set this to `false` if a driver has problems with it.

**Rendering/PointSizeMin, PointSizeMax and PointSizeScale**  
The size of the vertex points in Outfit Studio, in logical pixels, and a multiplier on the spacing between neighbor vertices. Lower values give smaller points on dense meshes.

**Rendering/HDRIBackground**  
The HDRi last picked in the Lights panel of Outfit Studio, as a file name in the "res/hdri" folder.

**Lights**  
The strength of the ambient, frontal and three directional lights. Outfit Studio's Lights panel changes them as well.

**Tools/TexconvPath**  
The path to texconv.exe, used by the texture tools of the [[MCP Server for AI agents]].

The access token of the MCP server is kept in OutfitStudio.xml as `MCP/Token`.