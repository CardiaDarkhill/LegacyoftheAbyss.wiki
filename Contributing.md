# Contributing

## Before you start

Read [[Developer Setup]]. The repository is checked out **inside a live `BepInEx/plugins/`
folder**, and several build rules exist to stop that arrangement producing a second, silently
loaded copy of the plugin. Breaking them costs hours of debugging a build that was never running.

## The rules that must not be broken

1. **Don't undo the `bin`/`obj` redirection** in `Directory.Build.props`, and don't add a
   competing `BaseOutputPath` to either csproj. BepInEx recursively scans every `.dll` under
   `BepInEx/plugins`.
2. **Keep deploy targets opt-in.** A plain `dotnet build` must never write outside
   `LegacyoftheAbyss-DevBuild/`.
3. **Route all Shade sheet loading through `LoadShadeSprites`** in
   `LegacyHelper.ShadeController.Core.cs`, or skin switching silently stops working for that
   sheet.
4. **Respect `BugReportSystem.IsCapturingText`** in anything that polls keys directly, or your new
   handler fires on every matching letter someone types into a bug report.
5. **Extend `ShadeCharmDefinition` / `ShadeCharmStatBaseline`** when adding a charm modifier,
   rather than special-casing at the point of use, so stat calculations stay consistent.

## Where new code goes

The large classes are split by responsibility, not chronology. [[Code Map]] says which file holds
what — put new code in the file whose responsibility it matches rather than at the end of whatever
file you opened first.

New settings screens follow `BuildLoggingMenu` in `ShadeSettingsMenu.Screens.cs` and get
instantiated from `ShadeSettingsMenu.Lifecycle.cs`.

## Using the decompiled reference

`Decompiles/Assembly-CSharp` is the API reference for Silksong types with no public
documentation — mirror in-game behaviour from there when writing Harmony patches rather than
guessing. `Decompiles/localization` has every internal name as XML.

`Decompiles/fsms_part_1.txt` and `fsms_part_2.txt` are an export of every FSM in the game, **over
75 MB combined**. Search them with a targeted pattern; do not read them.

## Before submitting

```bash
dotnet build -c Release
```

```bash
dotnet test -c Release
```

Both must pass. Then:

- If you ran the mod locally against a source checkout, clear out `Assets/logs/` — it is not
  meant to be committed. (Bug reports live outside the repository and need no cleanup.)
- Add a `CHANGELOG.md` entry if the change is player-visible.
- Update the relevant wiki page if you changed behaviour it documents — especially
  [[Configuration Reference]] for any new config field.
- Update [[Roadmap]] if you finished something on it. The roadmap is a to-do list, so completed
  work is **removed**, not checked off; the git log and changelog are the record.

## Testing in-game

Compiling is not deploying:

```bash
dotnet build -c Release -p:DeployLocalDevBuild=true
```

That covers both a direct/Steam launch and a mod-manager launch. Details in
[[Building and Testing]].

## Documentation

This wiki is the home for prose documentation. Two files stay in the repository:

- `README.md` — short project introduction and links here.
- `AGENTS.md` — the working brief for coding agents.

Prefer adding a wiki page over adding a new `.md` to the repository root.

## Releasing

See [[Publishing a Release]]. Releases are a manual workflow run; nothing publishes from a push.

## Redistribution

Please ask before redistributing modified copies — see the redistribution entry in the [[FAQ]].
