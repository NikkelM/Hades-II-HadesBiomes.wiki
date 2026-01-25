> [!NOTE]
> Just like the mod, this page is still in beta and under construction.
> Do you have a question not listed or that you think should be answered here?
> Please check if there might be an existing [Discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) for it, or create a new one!

# FAQ

### Do I need to own Hades to use this mod?

Yes. You need to own Hades on PC for either Steam, Epic Games or through the Xbox Game Pass or Windows Store.

### Can you update the mod so I don't need Hades to use it?

No.

<br>

> [!NOTE]
> Click on a question below to expand the answer.

<details>
<summary><h3>Can I install this mod on Steam Deck?</h3></summary>

Yes! Follow [the Hades II Mod Wiki Steam Deck Guide](https://sgg-modding.github.io/Hades2ModWiki/docs/installing-mods/steam-deck) to learn how to use mods on Steam Deck.

Make sure that <i>both</i> Hades and Hades II are installed on your internal drive, and not a microSD.
</details>

<details>
<summary><h3>Do Hades mods (like Olympus Extra) work with this mod?</h3></summary>

Mods for Hades will <i>not</i> work with this mod, as it only implements certain game elements from Hades into Hades II.
While using this mod please uninstall all Hades mods first to prevent any conflicts.

To do so, rename your `Mods` folder in your Hades installation to something else, then run `modimporter.exe`.
To reinstall your Hades mods, rename the folder back to `Mods` and run `modimporter.exe` again.
</details>

<details>
<summary><h3>When trying to install this mod, I get errors relating to mods I have for Hades!</h3></summary>
See the question above for the solution, you must uninstall Hades mods before you can properly use this mod. 
</details>

<details>
<summary><h3>Does mod *x* for Hades II work with this mod?</h3></summary>

Most mods should be compatible, but it is not guaranteed that their features will also work in Hades runs.

The following is a non-exhaustive list of mods that are known to not be compatible:

- None so far

For minor known incompatibilities, see this list:
- [MelSkin](https://thunderstore.io/c/hades-ii/p/zerp/MelSkin/): Custom skins will not show in dialogues that are driven by Zagreus.

</details>

<details>
<summary><h3>I own Hades and Hades II on different stores (Steam/Epic/Microsoft). Can I still play this mod?</h3></summary>

Yes. If you have Hades installed in a different folder from Hades II, such as when you own the games on different stores, you need to set the `hadesGameFolder` setting in the configuration file to the absolute path to your Hades installation, such as `C:\Program Files (x86)\Steam\steamapps\common\Hades` if installed through Steam, `C:\Program Files (x86)\Epic Games\Games\Hades` if installed through Epic Games, or `C:/Xbox/Hades` for Microsoft Store/Game Pass (the actual path for your installation may be different from these examples!).
</details>

<details>
<summary><h3>When first starting/installing the mod, my game stops responding/I see a black screen!</h3></summary>

When the game is first started with the mod installed, it needs to copy some files from your Hades game folder to the Hades II folder.
Depending on your hardware, this may take a little longer and cause the game to seemingly freeze.
Please don't close the game, instead, monitor the installation progress through the Hell2Modding console that is opened when you start the game modded.
</details>

<details>
<summary><h3>I also play on Switch/Switch 2, does this mod work with cross-saves?</h3></summary>

Yes, you can still use this mod, as long as you don't attempt to continue an ongoing Zagreus' Journey run on Switch - you need to be in the Crossroads or a vanilla Hades II run when cross-saving and continuing play on your Switch or Switch 2.
</details>

<details>
<summary><h3>Something broke and my save doesn't load/x doesn't work anymore!</h3></summary>

Not all mods will work with this mod, so if you recently installed a new mod or there was an update to a mod or the game, that might be the issue.
Try disabling other mods and [start a discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) in this repository if you think the mods should work at the same time.

Otherwise, try reinstalling the mod first by setting both `uninstall` and `firstTimeSetup` in the mod config to `true` and running the game.
If that doesn't work, set only `uninstall` to `true`, run the game and then remove the mod from r2modman.

If that doesn't work, [start a discussion](https://github.com/NikkelM/Hades-II-HadesBiomes/discussions) in this repository and upload your save files and `LogOutput.log` to it so I can investigate the issue.
</details>