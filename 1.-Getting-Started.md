# Getting Started

A Fields of Mistria mod has, at minimum, two pieces to it.

1. A manifest file.
2. A file that defines what changes you want to make to Fields of Mistria.

## Manifest File
The manifest file is a file at the top-level of your mod called `manifest.json` and defines information about your mod such as the mods Name, Author, Version and other details. Without a manifest file, MOMI will not recognise your mod and will not install it. An example of the simplest manifest file will look like this:

```json
{
  "author": "Mod Author Name",
  "name": "Mod Name",
  "version": "1.0.0",
}
```

## Making Your Changes
Once you have a manifest file, the next step is to add another file to define the changes you'll be making. Whether you want to [replace sprites](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/2.-Sprites), [add new outfits](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/3.-Creating-Outfits), translate the games text or add new quests into the game you'll need to define more JSON files that define what you want to change in the game. What files, and their formats, will depend on what you're changing but they are largely all based around adding JSON files to specific folders. For example, if you want to add items into stores, you'll create JSON files in the `stores/` folder of your mod for MOMI to discover while if you want to replace or add sprites to Fields of Mistria you'll create JSON files in the `sprites/` folder.

Until the Wiki is more fleshed out with information on each of these types of modifications, the [Readme of MOMI](https://github.com/Garethp/Mods-of-Mistria-Installer) has the specifics of each JSON format and MOMI includes a few [example mods](https://github.com/Garethp/Mods-of-Mistria-Installer/tree/main/mods) to look at.