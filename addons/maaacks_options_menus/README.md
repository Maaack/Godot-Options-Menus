![Package Icon](/media/options-icon-black-transparent-256x256.png)  

# Godot Options Menus
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/Maaack/Godot-Options-Menus)
![GitHub Release Date](https://img.shields.io/github/release-date/Maaack/Godot-Options-Menus)
[![Discord members](https://img.shields.io/discord/772191827570720798.svg?label=&logo=discord&logoColor=ffffff)](https://discord.gg/AyZrJh5AMp)  

This plugin has options menus that aim to be easy to customize and persist settings in a user's config file.

For *Godot 4.8* (4.4+ compatible)

[Example on itch.io](https://maaack.itch.io/godot-game-template) of *[Maaack's Game Template](https://github.com/Maaack/Godot-Game-Template)*, which includes additional features.

This addon was originally made for Godot Wild Jam. To avoid ethical concerns and to be compatible with that jam, this repo has a no AI/LLM-generated output policy. Please open an [issue](https://github.com/Maaack/Godot-Options-Menus/issues) if there is a violation.  

## Objective

Setup options menus and accessibility features in about 15 minutes.

This addon plugs into an existing project. It is game agnostic (2D or 3D) and can work with multiple target resolutions, up to 4k and down to 640x360. It's meant to cover the needs for a typical game jam, while remaining scalable and extensible enough to support commercial games.

### Extras or Components

Users that want additional features can try [Maaack's Game Template](https://github.com/Maaack/Godot-Game-Template) or other options from the [plugin suite](/docs/PluginSuite.md).  

## Installation

*Maaack's Options Menus* is available in both the *Godot Asset Library* and the *Godot Asset Store*. It is available as a plugin, meaning it can be added to an existing project.

### Existing Project
While editing a project in *Godot*:

1.  Go to the **Asset Store** tab.
2.  Search for "Maaack's Options Menus".
3.  Click on the result to open the plugin details.
4.  Click to **Download**.
5.  Check that contents are getting installed to `addons/` and if there are any conflicts.  
Conflicts that are safe to ignore:
    1. `addons/plugin_updater/`
6.  Click to **Install**.
7.  Reload the project (you may see errors before you do this).
8.  Enable the plugin(s) from the **Project > Project Settings > Plugins** tab.  
    1.  Optionally, enable the following:
        -  *Plugin Updater*
    2.  Enable *Maaack's Options Menu*.
    3.  If it's enabled for the first time, the setup wizard will start.  
        Close the window behind it and complete the setup wizard.  
9.  Continue with the [Basic Setup](/docs/BasicSetup.md).

## Usage

[Basic Setup](/docs/BasicSetup.md) is done through the setup wizard at **Project > Tools > Run Maaack's Options Menus Setup...**.  

As part of setup, example scenes are copied out of `/addons/` into a desired folder (project root by default). These can be edited to fit requirements.

> [!NOTE]  
> Call `AppSettings.set_from_config()` in the game or opening scene to always load the player's saved settings.

### More Documentation

[Options Menu Setup](/docs/OptionsMenuSetup.md)  
[Input Remapping Menus](/docs/InputRemappingMenus.md)  
[Input Icon Mapping](/docs/InputIconMapping.md)  
[Joypad Inputs](/docs/JoypadInputs.md)  
[How Parts Work](/docs/HowPartsWork.md)  
[Automatic Updating](/docs/AutomaticUpdating.md)  

## Media

### Videos

[![Quick Intro Video](https://img.youtube.com/vi/U9CB3vKINVw/hqdefault.jpg)](https://youtu.be/U9CB3vKINVw)  
[More Videos](/docs/Videos.md)

### Screenshots

![Key Rebinding](/media/screenshot-6-input-list-3.png)  
![Key Rebinding Themed](/media/screenshot-6-input-list-8.png)  
![Audio Controls](/media/screenshot-6-audio-options-2.png)  
[More Screenshots](/docs/Screenshots.md)  

## Featured Games

| Crumbling Castle | Dungeon Bodega Simulator | Lucky Break |  
| :-------:| :-------: | :-------: |
| ![Crumbling Castle](/media/thumbnail-game-crumbling-castle.png) | ![Dungeon Bodega Simulator](/media/thumbnail-game-dungeon-bodega-simulator.png) | ![Lucky Break](/media/thumbnail-game-lucky-break.png) |
| [Play on itch.io](https://maaack.itch.io/crumbling-castle) |  [Play on Steam](https://store.steampowered.com/app/3458180/Dungeon_Bodega_Simulator/)  | [Play on Steam](https://store.steampowered.com/app/4155880/Lucky_Break/)  |

[All Shared Games](/docs/GamesMade.md)  

## Community

Join the [Discord server](https://discord.gg/AyZrJh5AMp) and share your work with others. It's also a space for getting or giving feedback, and asking for help. 

## Links
[Attribution](/addons/maaacks_options_menus/ATTRIBUTION.md)  
[License](/addons/maaacks_options_menus/LICENSE.txt)  
[Godot Asset Store](https://store.godotengine.org/asset/maaack/maaacks-options-menus/)  
[Godot Asset Library](https://godotengine.org/asset-library/asset/3058)  
