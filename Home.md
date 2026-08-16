# Getting Started

A Fields of Mistria mod has, at minimum, two pieces to it.

1. A manifest file.
2. A file that defines what changes you want to make to Fields of Mistria.

## Manifest File
The manifest file is a file at the top-level of your mod called `manifest.toml` and defines information about your mod such as the mods Name, Author, Version and other details. Without a manifest file, MOMI will not recognise your mod and will not install it. An example of the simplest manifest file will look like this:

```toml
name = "Mod Name"
author = "Mod Author Name"
version = "1.0.0"
minInstallerVersion = "0.13.1"
```

The `minInstallerVersion` should be the minimum version that your mod can be installed with MOMI (as opposed to the version of FoM). If you're not sure which to say, just use the latest stable build version of MOMI. The earliest version of MOMI compatible with the `maybe` engine change is `0.12.0`.

As a small note, JSON format is also functional for the manifest file, and is common in mods originally made for the old engine that were then updated to the new one. It's perfectly fine to use a `manifest.json` instead, as long as it's formatted correctly; however, for new modders, it's suggested to use the TOML format as it is the most common file format you'll be working with in modding FoM.

## Making Your Changes
Once you have a manifest file, the next step is to add another file to define the changes you'll be making. Whether you want to [replace sprites](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/2.-Sprites#replacing-sprites), [add new outfits](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/3.-Player-Outfits-(Cosmetics)), translate the game's text or add new quests into the game you'll need to define more TOML files that define what you want to change in the game. What files, and their formats, will depend on what you're changing but they are largely all based around adding TOML files to specific folders. For example, if you want to replace or add sprites to Fields of Mistria you'll create TOML files in the `sprites/` folder.

Until the Wiki is more fleshed out with information on each of these types of modifications, the [Readme of MOMI](https://github.com/Garethp/Mods-of-Mistria-Installer) has the specifics of each format and MOMI includes a few [example mods](https://github.com/Garethp/Mods-of-Mistria-Installer/tree/main/mods) to look at.