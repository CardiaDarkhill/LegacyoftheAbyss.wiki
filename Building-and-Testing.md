# Building and testing

Read [[Developer Setup]] first — the build-output redirection it describes is the reason several
of these flags exist.

## The short version

```bash
# Compile only. Deploys nothing, anywhere.
dotnet build -c Release

# Compile AND make the change actually show up in-game.
dotnet build -c Release -p:DeployLocalDevBuild=true

# Run the tests.
dotnet test -c Release
```

The main artefact lands at:

```
<game root>/LegacyoftheAbyss-DevBuild/bin/LegacyoftheAbyss/Release/netstandard2.1/LegacyoftheAbyss.dll
```

— **not** under the project's own `bin/`.

## Deploy targets

Every deploy-adjacent target is **opt-in via an explicit property**. A plain `dotnet build` never
touches anything outside `LegacyoftheAbyss-DevBuild/`.

| Target | Enabled by | What it does |
| --- | --- | --- |
| `DeployLocalDevBuild` | `-p:DeployLocalDevBuild=true` | Copies the built DLL & PDB flat into `BepInEx/plugins/`, one level above this project — what a direct/Steam launch loads. **Also implies `DeployDevProfile`** whenever `DevProfile.props` supplies a profile path, so one command covers both launch paths. |
| `DeployDevProfile` | `-p:DeployDevProfile=true` (needs `DevProfile.props`) | Copies the same DLL & PDB into `<profile>/BepInEx/plugins/LegacyoftheAbyss-Dev/` — what a mod-manager launch loads. Pass `false` to opt out when `DeployLocalDevBuild` is on. |
| `CopyMod` | needs `SilksongPath.props` | Deploys into a self-contained `BepInEx/plugins/LegacyoftheAbyss/` subfolder — the portable layout a real end user gets — and exports a zip. |
| `PrepareReleasePackages` | `-p:CreateDistributionPackages=true`, Release only | Stages the Nexus and Thunderstore packages under `LegacyoftheAbyss-DevBuild/obj/Release/`. |

> `PrepareReleasePackages` previously had no gate beyond `Configuration == Release`, and silently
> created loadable duplicate copies of the plugin on every Release build. If stray plugin DLLs
> ever reappear under `BepInEx/plugins`, check that this target hasn't regressed back to firing
> unconditionally.

## Versioned builds

`Version` is passed in rather than committed:

```bash
dotnet build LegacyoftheAbyss.csproj -c Release -p:Version=1.2.0
```

Naming the project explicitly (rather than letting `dotnet build` pick up the `.sln`) skips the
xUnit test project, which needs a real game install to be useful. This is what CI does — see
[[Publishing a Release]].

## Staging distribution packages locally

```bash
dotnet build LegacyoftheAbyss.csproj -c Release -p:Version=x.y.z -p:CreateDistributionPackages=true
```

Produces:

- `obj/Release/Nexus/LegacyoftheAbyss-x.y.z/` — a complete package; zip it and upload.
- `obj/Release/Thunderstore/LegacyoftheAbyss/` — the **payload only** (DLL, deps,
  `plugins/Assets/`). Deliberately not a standalone package: `manifest.json`, `README.md` and
  `icon.png` come from `tcli`.

Details, including why the Thunderstore folder is not version-stamped, are on
[[Publishing a Release]].

## Tests

```bash
dotnet test -c Release
# or, directly:
dotnet test Tests/LegacyoftheAbyss.Tests.csproj
```

The xUnit suite in `Tests/` runs entirely in managed code — no Unity runtime required. It covers
`ModConfig` serialisation, `ShadeRuntime` notification queues, charm stat calculations and
loadouts, charm placement data, persistence, region exclusion, sprite smoothing, visual tuning,
input-device blocking, Hornet control locks, enemy-AI action selection, and the bug-report
system.

Where a Silksong installation is available, the test project copies real game assemblies beside
the test binaries for richer coverage — `EnemyAiActionSelectionTests` in particular reflects over
the real game assembly, so a game update that renames the PlayMaker action category or changes a
field type fails loudly instead of silently patching nothing.

Test output (and any `Assets/config.json` the tests write) lands under
`LegacyoftheAbyss-DevBuild/bin/LegacyoftheAbyss.Tests/...`, not in the repository's own `Assets/`
folder — so there is nothing to restore with `git checkout` afterwards.

## Before submitting

Always run both:

```bash
dotnet build -c Release
```

```bash
dotnet test -c Release
```

Both must come back with **zero warnings**.

`python Tools/SourceAudit.py` adds five offline checks over the source, none of which needs the
game:

| Check | Finds |
| --- | --- |
| `reflection` | Reflective lookups with no case in `Tests/GameApiContract.cs` |
| `dead` | Declarations whose name appears nowhere else (interface members and Unity messages are the expected false positives) |
| `duplication` | Repeated runs of normalised statements — two hand-written lists of the same thing |
| `perframe` | Allocation-shaped lines inside `Update`/`LateUpdate`/`FixedUpdate`/`OnGUI` |
| `subscriptions` | `+=` on an event with no matching `-=` anywhere |

For unused private members the compiler is exact where `dead` is heuristic:
`dotnet build -c Release -p:EnforceCodeStyleInBuild=true --no-incremental` turns on IDE0051 and
IDE0052. Every Unity message handler is a false positive there, which is why it is off in the
normal build.

**Prove a new regression test fails without its fix**, then put the fix back. A test written
against a setter that already declines to persist an unchanged value will pass without ever
reaching the code it is meant to cover, and a pinning test can assert something the code never had
to compute.

See [[Contributing]] for the rest of the checklist.

## The game API contract

`Tests/GameApiContract.cs` asserts every reflective lookup the mod makes against the game and
PlayMaker assemblies: types resolved by name, members read or written through reflection, and
methods patched by Harmony.

**Adding a reflective lookup to shipped code means adding a case here.** This is not a style
preference. Reflection that comes back empty does not throw and does not log — the feature built on
it returns early forever, and in a bug report that is indistinguishable from "the situation never
arose". Two subsystems on this project were dead through multiple rounds of play testing that way:
one looked for public *fields* on `FsmOwnerDefault`, whose members are properties over non-public
fields, and one named an overloaded `HeroController` method in a `[HarmonyPatch]` attribute, which
threw `AmbiguousMatchException` out of `PatchAll` and took the entire mod down with it.

Two things make these tests worth writing rather than merely present:

- **They run against the real assemblies.** The test project copies the game's DLLs beside its own
  binaries when a Silksong install is available, so a mismatch fails at `dotnet test` rather than on
  the next launch. The decompiled sources under `Decompiles/` are a reading aid and are *not*
  authoritative — the shipped assembly carries overloads they do not show.
- **They fail with what was actually found.** `GameApiContract.DescribeMembers` lists a type's real
  fields and properties in the failure message, which is the difference between a two-minute fix and
  another play session.

Use the helpers rather than hand-rolling assertions: `RequireType`, `RequireReadableMember`,
`RequireWritableMember` and `RequireMethod`. `RequireMethod` checks parameter *names* as well as
types, because Harmony binds prefix parameters by name and a rename turns a patch into a load error.

Note the limit: these assert that an API exists and has the shape the mod expects. They cannot check
that it behaves as expected — anything involving live physics, FSM execution or scene state has to be
verified in game, through a bug report. See [[Bug Report System]].
