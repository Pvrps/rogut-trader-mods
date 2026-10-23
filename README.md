# rogue-trader-mods

A [Unity Mod Manager](https://www.nexusmods.com/site/mods/21) mod for
*Warhammer 40,000: Rogue Trader*.

> [!WARNING]
> **Unmaintained.** This hasn't been updated in a long time and is likely
> broken on current versions of the game. Use at your own risk.

## What it does

All features can be toggled from the mod's settings in Unity Mod Manager:

- **Allow Achievements During Modded Game**: keeps achievements unlockable
  while mods are installed.
- **Combat overlay**: shows helpful information on screen during combat.
- **Debug overlay**: a tabbed overlay listing the selected unit's features,
  bonuses and game UI state, for mod development.

## Requirements

- *Warhammer 40,000: Rogue Trader* with Unity Mod Manager installed
- To build: the .NET SDK (targets .NET Framework 4.8.1) and the game's DLLs

## Usage

1. Copy the following from the game's `WH40KRT_Data/Managed` folder (and from
   Unity Mod Manager) into a `lib/` folder in this repo. They aren't included
   here:
   `0Harmony`, `Code`, `RogueTrader.GameCore`, `Kingmaker.EntitySystem.Stats.Base`,
   `Kingmaker.Enums`, `StateHasher`, `Owlcat.Runtime.UI`, `Newtonsoft.Json`,
   `Unity.TextMeshPro`, `UnityEngine`, `UnityEngine.CoreModule`,
   `UnityEngine.IMGUIModule`, `UnityEngine.InputLegacyModule`, `UnityEngine.UI`,
   `UnityModManager` (all `.dll`).
2. Build:
   ```sh
   dotnet build -c Release
   ```
3. Put `RogueTraderMods.dll` in a mod folder under the game's UnityModManager
   directory, along with a Unity Mod Manager `Info.json` (not included).

The post-build step copies the DLL to a hardcoded path on the original author's
Windows machine. Edit or remove the `PostBuild` target in
`RogueTraderMods.csproj` before building.

## License

[MIT](LICENSE)
