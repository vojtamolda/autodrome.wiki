This page helps you get started with the ATS/ETS2 map editor and briefly describes the file format of the maps used by the game engine. This information comes handy when one is reading the code that parses and displays map files.



## Overview

ETS2/ATS maps use a sparse representation of the in-game world. This is in contrast to the vast majority of other projects like [DeepDrive](https://deepdrive.io/) or [Carla](http://carla.org/) where the map is one big 3D model. The map is composed of a large number of much smaller 3D models (called _prefabs_) attached to positional nodes. These nodes together form the world map. A lot of the scenery like roads, railing or vegetation is generated on the fly by the rendering engine just from the metadata stored at each node.

Sparsity of the map and openness of the simulators allows one to build a very simple API that can query and access properties all objects in the world map. The implementation of the map file format parsing is available in the [`map.py`](https://github.com/vojtamolda/autodrome/blob/master/autodrome/policeman/map.py#L157).

Objects on the map can be categorized into two main types as is shown on the following picture. Road nodes are display as red rectangles and prefab nodes are blue rectangles. The picture also shows how the road nodes connect to an intersection prefab that together then form the lane network navigated by AI vehicles.

![Editor Demo](https://github.com/vojtamolda/autodrome/wiki/Maps-and-Editor/Editor-Demo.gif)

 - **Roads** are represented as smooth curves between nodes with attached metadata. The metadata contain information about adjacent nodes, number of lanes, type of lanes, surrounding vegetation, railing type, speed limit, adjacent land profile and so on.

 - **Prefabs** are prebuilt 3D models that represent companies, garages, but most importantly junctions, signs, bridges and other "road glue" for map editors to create a visually rich and realistic world.

All other objects in the map editor like cities, services (i.e. rest stops or gas stations), garages, companies, toll gates and docks are auxiliary and useful only for creating navigable maps for humans.



## Map Editing

Following chapters contain useful tips for map editing. The offical [SCS Modding Wiki Tutorials](http://modding.scssoft.com/wiki/Tutorials) has more information and details.


### Map Editing Workflow

Map editing process isn't as straight-forward as one would hope. There's a lot of manual clicking and folder manipulation. The reason why there's so much manual work is that  the map editor saves maps to a different place than where the game loads them from. The following diagram shows an overview of the process and subsequent paragraphs explain the details.

![Workflow](https://github.com/vojtamolda/autodrome/wiki/Maps-and-Editor/Workflow.png)


1. Create `$RootGameFolder/base/map/` folder in the game installation directory. Map editor will save your maps there and if the folder doesn't exist it silently fails.

2. Now you can open a map using the `edit` game console (`~`) command. Once you're done with editing, type the `edit_save my_map.txt` command into the console. This will save the map in the text form. Don't forget to save the map also in the binary format with `save my_map` command. Present version of _Autodrome_ can load and parse only text format maps. The binary format is required to open the map in the game itself.

3. Copy your new map from `$RootGameFolder/base/map/`[ᵃ][footnotes] into  `$UserGameFolder/mod/autodrome/map/`[ᵇ][footnotes].

4. Run the game and make sure the _Autodrome_ game mod is enabled in the Mod Manager. Otherwise the game won't be able to locate your new map. Type `preview my_map` into the game console (`~`) if you'd like to drive on your new cration or `edit my_map` if you'd like to make modifications.


### Game Archive Files

Following steps describe the process of getting the content out of  `*.scs` game archive files. The two most important ones are `base.scs` and `def.scs`. They are located in the  `$RootGameFolder/`[ᵃ][footnotes] installation directory.

The extracting steps are actually automated by the project and happen prior to the first lauch. It also makes the first launch much slower. The extracted files are stored for reuse when the project starts the next time. Storage cache is located in `$UserGameFolder/mod/autodrome/cache/`[ᵇ][footnotes].

1. Install [Wine](https://winehq.org/) emulator and `wineconsole` command prompt.
   ```bash
   brew install wineconsole wine
   ```

2. Download the  [`scs_extractor.exe`](http://modding.scssoft.com/wiki/Documentation/Tools/Game_Archive_Extractor) app, extract it and copy it into the `$RootGameFolder`[ᵃ][footnotes] directory. Extractor needs to be placed in this directory or otherwise it won't find the `*.scs` file passed as the first argument on the command line.
   ```bash
   curl http://modding.scssoft.com/download/scs_extractor.zip | tar -xf - -C $RootGameFolder/
   ```

3. Use the downloaded app to extract `base.scs` and `def.scs` archives into your `$HOME` folder.
   ```bash
   wineconsole scs_extractor.exe base.scs $HOME/base.scs/
   wineconsole scs_extractor.exe def.scs $HOME/def.scs/
   ```

4. Be nice and pick up after your dog :) Delete the files if you don't need the files anymore.
   ```bash
   rm -rf $HOME/base.scs/ $HOME/def.scs/ $RootGameFolder/scs_extractor.exe
   ```



## Installation

Even tough both ETS2 and ATS run on macOS and Linux, the map editor is for some reason only available on Windows. The `edit` command typed into the game console fails and doesn't even print an error message. Therefore to make the map editor work on the other two platforms one needs to create a duplicate installation of [Steam](https://steampowered.com) and ETS2/ATS via [Wine](https://winehq.org/) emulator. The following steps describe the process.

1. Install [Wine](https://winehq.org/) and [Winetricks](http://winetricks.org)
   ```bash
   brew install winetricks wine
   ```

2. Use [Winetricks](http://winetricks.org) to install [Steam](https://steampowered.com)
   This creates a default `$WINEPREFIX` `C:/` drive inside of the  `$HOME/.wine/c_drive` folder.
   ```bash
   winetricks steam
   ```

3. Use the freshly installed [Steam](https://steampowered.com) application to install [ATS](https://americantrucksimulator.com) or [ETS2](https://eurotrucksimulator2.com) 
   If you run into *"Content servers unreachable"* error when downloading the game [this trick](https://www.reddit.com/r/wine_gaming/comments/8r0gh6/steam_in_winedevel_content_servers_unreachable/) helped me to fix the issue.
   ```bash
   wine "$HOME/.wine/drive_c/Program Files (x86)/Steam/Steam.exe"
   ```

---
---


### Footnotes
[footnotes]: #Footnotes

ᵃ : `$RootGameFolder` is the installation directory of ETS2/ATS simulator. It's location varies for every operating system. See the OS specific code for [ATS](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/ats.py#L9) and [ETS2](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/ets2.py#L9) for the exact path.

ᵇ : `$UserGameFolder` is the directory where ETS2/ATS stores user profiles and mods. It's inside of the user home directory but it's precise location is different on each operating system. See the OS specific code for [ATS](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/ats.py#L9) and [ETS2](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/ets2.py#L9) for the exact path.
