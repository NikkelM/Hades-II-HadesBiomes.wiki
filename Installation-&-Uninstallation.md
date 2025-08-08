> [!NOTE]
> This page is still under construction.

## Prerequisites

In order to use this mod you _must_ have Hades installed on your system when playing Hades II.
You cannot uninstall Hades after installing the mod, as the mod will not work without it.

It is recommended to have both Hades and Hades II installed through the same platform (e.g. both through Steam or both through Epic), and in the same parent directory.

> [!CAUTION]
> To be able to use the mod, Hades must be installed at **ALL TIMES**.

## Installation

> [!CAUTION]
> You should always make backups of your save files before installing mods, and regularly create new backups when using mods.
> If something changes in the game, mods might break and corrupt your save files.
> There is no guarantee that a mod cannot corrupt your save files, so make sure you have backups ready.

> [!WARNING]
> If you have modded Hades, please remove any mods before installing and when playing Hades II with this mod enabled, as mods for Hades directly modify game files and very likely will interfere with this mod's ability to read required data.
> You can uninstall mods by renaming the `Mods` folder in your Hades installation to something else, and running `modimporter.exe`.
> To re-enable mods when playing Hades, rename the folder to `Mods` and run `modimporter.exe` again.
> Do not play Hades II with this mod while Hades mods are enabled!

Add the mod to your r2modman profile as you would any other mod.
r2modman will automatically install any other mods this mod needs to work correctly.

If you have both Hades and Hades II installed in the same folder (i.e. the default `steamapps/common` folder for Steam games), you don't need to do anything else.
Otherwise, change the `hadesGameFolder` config option in the mod config to point to your Hades installation folder, as an absolute path.
You will need to start the game once with the mod enabled to have r2modman generate the config file.

That's it - when first starting the game, the mod will copy any required files from your Hades installation into your Hades II installation.
This installation may take a while depending on your hardware, and you will see a black screen during the process.
Windows may tell you the application is unresponsive - select waiting for it to respond and give it some time.

Please also review the [FAQ page](https://github.com/NikkelM/Hades-II-HadesBiomes/wiki) for any questions around the mod and installation.

> [!NOTE]
> With the current approach, these files will stay in your game folder and be read by the game even if you switch r2modman profiles or play vanilla.
> This is not expected to cause any issues, as the data within these files should just not have any effect in these cases.
> If you want to make a clean switch, use the `uninstall` option in the mod config to remove the files from your game folder.

> [!IMPORTANT]
> Using this mod will copy files from the Hades installation folder to the Hades II folder.
> This requires additional disk space.
<!-- This requires at least an additional **XX** GB of disk space. -->

## Uninstallation

Before removing the mod from r2modman, you should set the `uninstall` option in the mod config to `true` and start the game once.
This will remove any files that were copied from the Hades game folder from your Hades II installation.
If you remove the mod before uninstalling, these loose files will remain in the Hades II folder indefinitely, and may cause issues further down the line.

If you ever have any issues with the mod, set both the `uninstall` and `firstTimeSetup` options to `true` and start the game once.
This will first uninstall, and then install the mod again.

### Error when uninstalling

If you see an error like the following in the console when trying to uninstall the mod:

`For at least one of your save files, the most recent run is/was a modded Hades run.`

it means that for one of your save files, you are currently, or were most recently, in a modded run.
The game remembers the most recent run and tries to load data from it when a save file is loaded.
If you uninstall the mod, this will likely corrupt the current save file as logic the mod added is no longer available and you will need to load a backup save file, which may or may not exist.

You should start a non-modded run in all of your save files before trying to uninstall the mod.
If you think the error message is incorrect, you can set the `uninstall` config option to the value indicated by the error message to force an uninstallation.
This is highly likely to corrupt your current save file, so make sure you have a good reason to do this, and have a backup save file ready.

## (Not recommended) Manual installation

> [!WARNING]
> This approach is not recommended.
> Use it only if you want to contribute to the mod and need to manually build a local copy.

Use `tcli build` in the root of the repository to build the package.
In r2modman, use `Import local mod` to add the package to your profile.
