The mod has a number of configuration options, with which you can control its behaviour, mostly related to installation and debugging:

# Configuration options

| Name | Type | Default | Description |
| --- | ---| --- | --- |
| `enabled` | `bool` | `true` | Whether the mod is enabled or not. Uninstallation will set this to `false` automaticalle. Manually setting this to false will also trigger an uninstall. If the mod is disabled and your most recent run was a modded Hades run, your save file will not be able to be loaded by the game. Re-install the mod to finish the run and start a new one before uninstalling. |
| `firstTimeSetup` | `bool` | `true` | If set to true, the mod will copy required files from the `hadesGameFolder` and it's own data path to your Hades II installation when the game is started the next time. This process will set this variable to false afterwards. You normally do not need to change this yourself. Only set this to true when you want to manually re-install the mod. Remember to also have `enabled` set to true. |
| `uninstall` | `bool` | `false` | Set this to `true` and start the game once to run uninstall steps, which removes files copied from and associated to Hades. Do this before uninstalling the mod through r2modman to avoid loose files staying behind. To re-install, set both `uninstall` and `firstTimeSetup` to true. If `firstTimeSetup` is not also set to true, `enabled` will be set to false after uninstalling. |
| `hadesGameFolder` | `string` | `root`  | The path to the Hades game folder. When set to `root`, resolves to a `Hades` directory in the same parent directory as your Hades II installation. I.e., leave like this if you have both games installed through the same store and on the same drive. |
| `logLevel` | `integer` | 3 | What kinds of logs should be printed to the console. Set a higher level to see more detailed logs. Set to one of: 0 = Off/No logs, 1 = Errors, 2 = Warnings, 3 = Info, 4 = Debug |
