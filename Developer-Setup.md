# Developer setup

## Toolchain

- **.NET 7 SDK.** The plugin targets `netstandard2.1`; the test project targets `net7.0`.
- **BepInEx 5.x**, which is still current for Silksong — the maintained Thunderstore pack
  (`silksong_modding-BepInExPack_Silksong`) is on 5.4.23.4 against this project's referenced
  `BepInEx.Core 5.4.21`. No framework migration is needed.
- A real Silksong install, for reference assemblies and for actually running the thing.
- `dotnet restore` once. The project already points at the BepInEx NuGet feed for the Unity and
  Silksong libraries.

## The repository lives inside the game

This repo is checked out **directly inside the live `BepInEx/plugins/` folder** of a Silksong
install:

```
Hollow Knight Silksong/
├── BepInEx/
│   ├── config/
│   │   └── LegacyoftheAbyss/        ← config.json, save slots, bug_reports/  (user data)
│   └── plugins/
│       ├── Assets/                  ← the Assets the running game actually reads
│       ├── LegacyoftheAbyss.dll     ← what a direct/Steam launch loads
│       └── LegacyoftheAbyss/        ← THIS REPOSITORY
└── LegacyoftheAbyss-DevBuild/       ← all bin/obj output lands here
```

That layout is what makes the edit-build-restart loop fast, and it is also the source of every
sharp edge below.

## Why `bin`/`obj` are relocated

**BepInEx recursively scans every `.dll` under `BepInEx/plugins`.** Build output left in its
default location becomes a *second, independently loadable copy* of the plugin sitting next to
the real one. Two copies with no way to tell which is newer is exactly how a stale build silently
keeps running after you've rebuilt.

`Directory.Build.props` therefore redirects `BaseOutputPath` and `BaseIntermediateOutputPath` for
**both** projects to `../../../LegacyoftheAbyss-DevBuild/{bin,obj}/<ProjectName>/` — a sibling of
`BepInEx/` at the game root, outside anything BepInEx scans. It is picked up automatically by any
project in this folder or below.

> **Do not remove or bypass this redirection**, and do not add a competing `BaseOutputPath`
> override in either csproj.
>
> If stray plugin DLLs ever reappear under `BepInEx/plugins`, the first thing to check is the
> `PrepareReleasePackages` target — see [[Building and Testing]].

`LegacyoftheAbyss-DevBuild/` is safe to delete entirely at any time; it is recreated on the next
build.

## Optional local files (all gitignored)

| File | What it's for |
| --- | --- |
| `DevProfile.props` | Path to a Thunderstore Mod Manager / r2modman profile, enabling `DeployDevProfile` |
| `SilksongPath.props` | Defines `SilksongFolder`, needed by `CopyMod` and by the release packaging. `dotnet new silksongpath --SilksongFolder="C:\Games\Silksong"` |

The test project has a 4-levels-up fallback that resolves correctly given the layout above, so
`SilksongPath.props` is usually only needed for packaging.

## Two ways the game gets launched, and why both matter

- **Direct / Steam launch** loads `BepInEx/plugins/LegacyoftheAbyss.dll`.
- **Thunderstore Mod Manager / r2modman launch** points doorstop at the *profile's* BepInEx, so
  the game folder's `BepInEx/plugins/` — where this repo lives — is never scanned at all.

A build that deploys to only one of these will look like it did nothing when you launch the other
way. `-p:DeployLocalDevBuild=true` covers both. See [[Building and Testing]].

> Keep the published Thunderstore package **disabled** in your dev profile. Two copies share one
> `BepInPlugin` GUID and only one loads, with no guarantee which.

## Reference material

- `Decompiles/Assembly-CSharp` — decompiled Silksong assemblies. This is the API reference for
  game types with no public documentation; mirror in-game behaviour from here when writing
  Harmony patches.
- `Decompiles/localization` — every in-game internal name, as XML.
- `Decompiles/fsms_part_1.txt`, `fsms_part_2.txt` — an export of every FSM in the game. **Over
  75 MB combined**; search them carefully rather than reading them.

## Next

- [[Building and Testing]] — commands and MSBuild targets
- [[Architecture Overview]] — how the mod is put together
- [[Asset and Data Paths]] — which `Assets/` the game actually reads
