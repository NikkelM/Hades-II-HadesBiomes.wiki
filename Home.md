> [!NOTE]
> This page is still under construction.
> Do you have a question not listed or that you think should be answered here?
> Please check if there might be an existing [Discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) for it, or create a new one!

# FAQ

### Do I need to own Hades to play with this mod?

Yes.

### Can you update the mod so I don't need Hades to use it?

No.

<br>

> [!NOTE]
> Click on a question below to expand the answer.

<details>
<summary><h3>Do Hades mods (like Olympus Extra) work with this mod?</h3></summary>
Mods for Hades will *not* work with this mod, as it only implements certain game elements from Hades into Hades II.
While using this mod please uninstall all Hades mods first to prevent any conflicts.

To do so, rename your `Mods` folder in your Hades installation to something else, then run `modimporter.exe`.
To reinstall your Hades mods, rename the folder back to `Mods` and run `modimporter.exe` again.
</details>

<details>
<summary><h3>Does mod *x* for Hades II work with this mod?</h3></summary>

Most mods should be compatible, but it is not guaranteed that their features will also work in Hades runs.

The following is a non-exhaustive list of mods that are known to not be compatible:

- None so far
</details>

<details>
<summary><h3>I own Hades and Hades II on different PC platforms (Steam/Epic). Can I still play this mod?</h3></summary>

Yes. If you have Hades installed in a different folder from Hades II, such as when you own the games on different stores, you need to set the `hadesGameFolder` setting in the configuration file to the absolute path to your Hades installation, such as `C:\Program Files (x86)\Steam\steamapps\common\Hades` if installed through Steam or `C:\Program Files (x86)\Epic Games\Games\Hades` if installed through Epic Games (the actual path for your installation may be different from these examples!).
</details>

<details>
<summary><h3>When first starting/installing the mod, my game stops responding/I see a black screen!</h3></summary>

When the game is first started with the mod installed, it needs to copy some files from your Hades game folder to the Hades II folder.
Depending on your hardware, this may take a little longer and cause the game to seemingly freeze.
Please don't close the game, instead, monitor the installation progress through the Hell2Modding console that is opened when you start the game modded.
</details>

<details>
<summary><h3>Something broke and my save is corrupted/x doesn't work anymore!</h3></summary>

Not all mods will work with this mod, so if you recently installed a new mod or there was an update to a mod or the game, that might be the issue.
Try disabling other mods and [start a discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) in this repository if you think the mods should work at the same time.

Try reinstalling the mod first by setting both `uninstall` and `firstTimeSetup` in the mod config to `true` and running the game.
If that doesn't work, set only `uninstall` to `true`, run the game and then remove the mod from r2modman.

If you see an error in the console window that the mod cannot be uninstalled because there is an active modded run in your save file, start a new normal run.
If you can't do that, set `uninstall` to the value the error message tells you. 
This might break things in your save file, so don't do it if you don't have to.

If that doesn't work, [start a discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) in this repository and upload your save files to it so I can investigate the issue.
</details>

<details>
<summary><h3>After uninstalling this mod, the game says my save is corrupted!</h3></summary>

This can happen if your last run was a modded Hades run, even if you already completed it.
The game tries to always load some data from the last run when you enter the Crossroads.

To fix the issue, re-install the mod and start a normal Hades II run in the Underworld or on the Surface, but do not give up by using "Undo Night".
Then, try uninstalling the mod again.
</details>