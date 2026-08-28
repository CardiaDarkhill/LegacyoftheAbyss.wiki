# Asset and data paths

Every path the mod touches is resolved by `ModPaths` in `ModConfig.cs`, **relative to wherever
the loaded DLL physically sits** — not relative to a source checkout. That one sentence explains
most of the confusion this page exists to prevent.

## The two roots

| Root | Resolves to | Holds |
| --- | --- | --- |
| `ModPaths.Assets` | `<folder containing the loaded DLL>/Assets` | Sprites, audio, charm placements, the default `config.json`, and `logs/` |
| `ModPaths.UserData` | `BepInEx/config/LegacyoftheAbyss/` | The live `config.json`, Shade save slots, `bug_reports/` |

`ModPaths.UserData` can be relocated wholesale with the `LEGACYOFTHEABYSS_DATA` environment
variable. It deliberately sits outside the installed mod so that updating or reinstalling never
destroys a player's config or Shade progression.

## The trap: two different `Assets/` folders

In a dev checkout there are two, and they are not the same folder:

```
BepInEx/plugins/
├── Assets/                     ← ① the one the running game reads
├── LegacyoftheAbyss.dll        ← the loaded DLL, deployed by DeployLocalDevBuild
└── LegacyoftheAbyss/
    └── Assets/                 ← ② checked-in template/reference content
```

**①** is live: it holds this install's actual sprites and audio. **②** is source — sprites,
default `config.json`, `charm_placements.json` — a place for new assets to be *added to*, not the
directory the running game reads from.

> Editing a file under the repository's `Assets/` will **not** be visible in-game until it is
> also copied to `BepInEx/plugins/Assets/`.

This is exactly what the `bin`/`obj` relocation in [[Developer Setup]] is protecting: if build
output landed in the default location, there would be a *third* copy of the plugin loading from
somewhere else entirely, resolving its assets against yet another folder.

## Asset search roots

`ModPaths.GetAssetSearchRoots()` tries several candidate roots so that both shipped package
layouts work — see [Installation → why the two packages differ](Installation#why-the-two-packages-differ).
`GetAssetPath` and `GetAssetDirectory` walk those roots and fall back to `ModPaths.Assets` if
nothing matches. A missing asset therefore fails as "sprite didn't load", not as a crash, which
is why a mis-extracted Thunderstore zip produces a silently texture-less Shade.

## Sprite sheets and skins

Shade sheets live in `Assets/Knight_Shade_Sprites/`; alternate skins in
`Assets/Knight_Shade_Sprites/Skins/<Skin Name>/` and only need the sheets they override. See
[[Characters]].

All sheet loading must stay routed through `LoadShadeSprites` in
`LegacyHelper.ShadeController.Core.cs`, or skin switching silently stops working for the new
sheet.

## The Knight bundle

The Knight does not use sheets. Its art is a Unity asset bundle at `Assets/Knight/knight.bundle`
(~54 MB), beside `shader.bundle` and `MaterialShaderMap.json`, loaded lazily by `KnightAssets` the
first time a companion actually wears the Knight. If the folder is absent the companion falls back
to the Shade and logs why.

`MaterialShaderMap.json` maps each bundled material to a shader **by name**, and the repair it
drives is not optional: a bundled material keeps only its shader's name, and without re-pointing
it at one of the game's live shaders the whole Knight renders magenta. Shaders are collected
across scene loads, because a shader cannot be found until a scene using it has loaded.

## Logs

`LoggingManager` writes under `Assets/logs/`, gated by the five `log*` flags in
[[Configuration Reference]].

> **Clean this folder out before committing** if you have been running the mod locally against a
> source checkout.

## Bug reports

`ModPaths.UserData/bug_reports/`, i.e. `BepInEx/config/LegacyoftheAbyss/bug_reports/` — outside
the repository, for the same update-safety reason save data lives there. They can never be
committed by accident and there is nothing to clean up before committing. See
[[Bug Report System]].

## Build output

`LegacyoftheAbyss-DevBuild/` at the game root, a sibling of `BepInEx/`. Test output and any
`Assets/config.json` the tests write land under
`LegacyoftheAbyss-DevBuild/bin/LegacyoftheAbyss.Tests/`, so the repository's own `Assets/` folder
is never dirtied by a test run.
