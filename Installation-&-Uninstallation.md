# Installing & Uninstalling the mod

## Prerequisites

In order to use this mod you _must_ have Hades installed on your system when playing Hades II.
You cannot uninstall Hades after installing the mod, as the mod will not work without it.

It is recommended to have both Hades and Hades II installed through the same platform (e.g. both through Steam or both through Epic), and in the same parent directory.

> [!CAUTION]
> To be able to use the mod, Hades must be installed at **ALL TIMES**.

## Installation

Add the mod to your r2modman profile as you would any other mod.
r2modman will automatically install any other mods this mod needs to work correctly.

If you have both Hades and Hades II installed in the same folder (i.e. the default `steamapps/common` folder for Steam games), you don't need to do anything else.
Otherwise, change the `hadesGameFolder` config option in the mod config to point to your Hades installation folder, as an absolute path.
You may want to start the game once with the mod enabled to have r2modman generate the config file.

That's it - when first starting the game, the mod will copy any required files from your Hades installation into your Hades II installation.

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

## (Not recommended) Manual installation

> [!WARNING]
> This approach is not recommended.
> Use it only if you want to contribute to the mod and need to manually build a local copy.

Use `tcli build` in the root of the repository to build the package.
In r2modman, use `Import local mod` to add the package to your profile.
