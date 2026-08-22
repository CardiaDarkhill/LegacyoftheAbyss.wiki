# Installation

## Requirements

- *Hollow Knight: Silksong* (PC).
- [BepInExPack for Silksong](https://thunderstore.io/c/hollow-knight-silksong/p/silksong_modding/BepInExPack_Silksong/).
  This is the only dependency, and the Thunderstore package declares it, so a mod manager
  installs it for you.

## With a mod manager (recommended)

Thunderstore Mod Manager, r2modman and Gale all work. Install
[Legacy of the Abyss](https://thunderstore.io/c/hollow-knight-silksong/p/CardiaDarkhill/LegacyoftheAbyss/)
from the Thunderstore listing and launch the game through the manager.

> **Use the Thunderstore package only through a mod manager.** See
> [Why the two packages differ](#why-the-two-packages-differ) below — hand-extracting the
> Thunderstore zip puts the assets one folder off and sprites and audio silently fail to load.

## Manual install

Download the **Nexus Mods** archive, which is a portable drop-in over a BepInEx install. Extract
it over the game folder so that you end up with:

```
Hollow Knight Silksong/
└── BepInEx/
    └── plugins/
        ├── LegacyoftheAbyss.dll
        └── Assets/
```

Launch the game normally. On first run the mod creates its own data folder at
`BepInEx/config/LegacyoftheAbyss/` — see [[Asset and Data Paths]].

## Why the two packages differ

The two platforms ship different folder layouts, and this is deliberate:

| | Nexus package | Thunderstore package |
| --- | --- | --- |
| DLL | `BepInEx/plugins/LegacyoftheAbyss.dll` | `LegacyoftheAbyss.dll` (package root) |
| Assets | `BepInEx/plugins/Assets/` | `plugins/Assets/` |

The Nexus layout is a portable drop-in over a BepInEx install. The Thunderstore layout relies on
mod managers' handling of a top-level `plugins/` folder, which lands its contents next to the DLL
inside the installed package folder — which is what `ModPaths.Assets` (resolved relative to the
DLL) expects.

**Consequence:** the Thunderstore zip is only correct when installed through a mod manager.
Extracted by hand into `BepInEx/plugins/`, the assets land at `plugins/Assets/` relative to the
DLL and none of the search roots in `ModPaths.GetAssetSearchRoots()` find them. Manual installers
should use the Nexus archive.

## Updating

Mod managers handle updates in place. Your config and Shade save data live under
`BepInEx/config/LegacyoftheAbyss/`, outside the installed package, so an update or a clean
reinstall does not touch them.

## Uninstalling

Remove the plugin through your mod manager, or delete `BepInEx/plugins/LegacyoftheAbyss.dll` and
`BepInEx/plugins/Assets/`. Hornet's own save files are untouched by the mod; the Shade's
progression is stored separately and can be deleted with
`BepInEx/config/LegacyoftheAbyss/` if you want it gone too.

## Building from source instead

See [[Developer Setup]] and [[Building and Testing]].
