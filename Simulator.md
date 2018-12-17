_Autodrome_ is built on top of map editor, physics engine and rendering pipeline of [Euro Truck Simulator 2 (ETS2)](https://eurotrucksimulator2.com) and [American Truck Simulator (ATS)](https://americantrucksimulator.com). Both games are developed by the same company [SCS Software](https://scssoft.com/) and are basically identical from the functionality perspective. The difference are the 3D models, textures and other assets.

In general a map developed for one game won't work run in the other because a lot of textures and prefabs will be missing. So the advice here is to pick one game, buy it and stick with it for your project. Both games work equally well with the framework and received about the same amount of development and testing.

[![ETS2 Logo](http://modding.scssoft.com/images/thumb/9/95/Ets2_logo.png/280px-Ets2_logo.png)](https://eurotrucksimulator2.com/)
[![ATS Logo](http://modding.scssoft.com/images/b/ba/Ats_logo.png)](https://americantrucksimulator.com/)



## Modifications

Both ATS and ETS2 are very open to modifications. Users all over the world have created and contributed new truck designs, liveries and even entire new countries built with the in-game map editor. The official documentation about building modifications can be found on the [SCS Modding Wiki](http://modding.scssoft.com/wiki/Main_Page) page.

From this perspective _Autodrome_ is a mod with a custom maps, in game telemetry plugin and a lot of surrounding infrastructure that parses files originally intended to be used by the game. Browsing through the following links might be helpful to better understand how this project and mods in general are built:

- [Console Commands](http://modding.scssoft.com/wiki/Documentation/Engine/Console/Commands)
- [Directory Structure](http://modding.scssoft.com/wiki/Documentation/Engine/Game_data)
- [Telemetry Plugin API](http://modding.scssoft.com/wiki/Documentation/Engine/SDK/Telemetry)
- [Map Editor - Preparation](http://modding.scssoft.com/wiki/Tutorials/Map_Editor/Map_Editor_Preparation)
- [Map Editor - Roads](http://modding.scssoft.com/wiki/Tutorials/Map_Editor/Map_Editor_Roads)
- [Tools](http://modding.scssoft.com/wiki/Documentation/Tools)



## Installation

Both games can be purchased on [Steam](https://store.steampowered.com/). There are various sales every now and then but they normally run for about $20. Installation on Steam is straightforward, but getting the map editor to work on macOS requires [wine](https://www.winehq.org/) and it's own separate [Steam client](https://store.steampowered.com/) and game installation. See the [Maps and Editor](https://github.com/vojtamolda/autodrome/wiki/Maps-and-Editor) page for detailed instructions.

Here are Steam store links: 
- [American Truck Simulator](https://store.steampowered.com/app/270880/American_Truck_Simulator/)
- [Euro Truck Simulator 2](https://store.steampowered.com/app/227300/Euro_Truck_Simulator_2/)

You can run ETS2 or ATS on Windows, Linux and macOS, but _Autodrome_ supports only macOS at the moment. Support for Linux and Docket is [planned](https://github.com/vojtamolda/autodrome/issues/1).



## First Run

ETS2/ATS need to be launched for the first time in the "normal" way in order for the automated runs to work. First run creates a directory with configuration and user profiles that _Autodrome_ needs to access and modify.

After starting the game create a user profile and setup controls properly by following these steps:

![Frist Run - Step 1](https://github.com/vojtamolda/autodrome/wiki/Simulator/First-Run-1.png)

![Frist Run - Step 2](https://github.com/vojtamolda/autodrome/wiki/Simulator/First-Run-2.png)

![Frist Run - Step 3](https://github.com/vojtamolda/autodrome/wiki/Simulator/First-Run-3.png)

Please, be patient since the first start thourgh _Autodrome_ takes much longer because the framework extracts, parses and caches definitions of roads, prefabs and other in-game objects.
