> [!NOTE]
> This page is still under construction.

# FAQ

### Do I need to own Hades to play with this mod?

Yes.

### Can you update the mod so I don't need Hades to use it?

No.

### Do Hades mods (like Olympus Extra) work with this mod?

Mods for Hades will *not* work with this mod, as it only implements certain game elements from Hades into Hades II. While using this mod please uninstall all Hades mods first to prevent any conflicts.

### Does mod \*x\* for Hades II work with this mod?

Most mods should be compatible.
The following is a non-exhaustive list of mods that are known to not be compatible:

- None so far

### When first starting/installing the mod, my game stops responding/I see a black screen!

When the game is first started with the mod installed, it needs to copy some files from your Hades game folder to the Hades II folder. Depending on your hardware, this may take a little longer and cause the game to seemingly freeze.
Please don't close the game, instead, monitor the installation progress through the Hell2Modding console that is opened when you start the game modded.

### Something broke and my save is corrupted/\*x\* doesn't work anymore!

Not all mods will work with this mod, so if you recently installed a new mod or there was an update to a mod or the game, that might be the issue.
Try disabling other mods and open an issue in this repository if you think the mods should work at the same time.

Try reinstalling the mod first by setting both `uninstall` and `firstTimeSetup` in the mod config to `true` and running the game.
If that doesn't work, set only `uninstall` to `true`, run the game and then remove the mod from r2modman.

If you see an error in the console window that the game cannot be installed because there is an active modded run in your save file, start a new normal run.
If you can't do that, set `uninstall` to the value the error message tells you. 
This might break things in your save file, so don't do it if you don't have to.

If that doesn't work, open an issue in this repository and upload your save files to it so I can investigate the issue.
Use one of the backed up save files you should have created when you installed the mod.

