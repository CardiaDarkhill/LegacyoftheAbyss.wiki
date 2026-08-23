# Configuration reference

The config file lives at:

```
BepInEx/config/LegacyoftheAbyss/config.json
```

It is deliberately **outside** the installed mod folder, so it survives updates and reinstalls.
The location can be overridden with the `LEGACYOFTHEABYSS_DATA` environment variable, which
relocates the whole user-data folder (config *and* Shade save slots). See
[[Asset and Data Paths]].

Most of these have a pause-menu equivalent. The ones that do not are called out below — they are
read **once at startup** and applied as the Shade spawns, so edit the file with the game closed.

---

## Gameplay

| Field | Default | What it does |
| --- | --- | --- |
| `shadeEnabled` | `true` | Master switch for the Shade. |
| `shadeEnemyTargetingEnabled` | `true` | Lets alerted enemies chase, face and shoot the Shade instead of Hornet when it is the nearer target. Turns off both alerting and targeting. |
| `shadeBossAttackSharingEnabled` | `true` | Makes a boss attack land on whoever is standing in it rather than always on Hornet. The Shade alone in the attack takes it and Hornet takes nothing; Hornet alone is affected exactly as in vanilla; both in it means both take it. Separate from the setting above because it reaches into hero damage, so it is the first thing to switch off if a boss behaves oddly — the Shade is still chased either way. |
| `hornetControllerEnabled` | `true` | Hornet reads controller input. |
| `hornetKeyboardEnabled` | `false` | Hornet reads keyboard input. |
| `hornetDamageMultiplier` | `1.0` | Scales Hornet's damage. The menu exposes 0.2–2.0. |
| `shadeDamageMultiplier` | `1.0` | Scales the Shade's damage over the same range. |
| `bindHornetHeal` | `3` | Masks Hornet restores per Bind. |
| `bindShadeHeal` | `2` | Masks the Shade restores when Hornet Binds nearby. |
| `focusHornetHeal` | `1` | Masks Hornet restores per Focus. |
| `focusShadeHeal` | `1` | Masks the Shade restores per Focus. |
| `shadeSkin` | `"Default"` | Selected skin folder name. See [[Skins]]. |

## Shade rendering

**No pause-menu screen.** Read once at startup, applied whenever the Shade next spawns.

| Field | Default | What it does |
| --- | --- | --- |
| `shadeSortingLayer` | `"Player"` | Sorting layer the Shade's sprite draws on. Blank falls back to whatever layer Hornet's own renderer uses. |
| `shadeSortingOrderOffset` | `1` | Draw order within that layer. When the Shade shares Hornet's layer this is an offset from her order (`1` = just in front of her); on any other layer it is absolute. |
| `shadeUseHornetMaterial` | `true` | Draws the Shade with a copy of Hornet's own sprite material, so scene darkness, tinting and appearance regions treat it as a character rather than an unlit overlay. |
| `shadeShadowParticlesEnabled` | `true` | Black-wisp emitter around the Shade, scaled by its current SOUL. |
| `shadeShadowParticleIntensity` | `1.0` | Multiplier on that emitter, `0` (off) to `2` (twice the tuned density). |
| `shadeSkinPreviewSmoothing` | `true` | Anti-aliases the large skin-selector preview. |
| `shadeSpriteSmoothing` | `false` | The same filtering on the in-game Shade sheets. Opt-in — at gameplay scale the crisp pixel look is a legitimate preference. |

Silksong's sorting layers, in draw order:

```
Default · Far BG 2 · Far BG 1 · Mid BG · Immediate BG · Actors · Player · Tiles ·
MID Dressing · Immediate FG · Scene Border · Far FG · Vignette · Over · HUD · Inventory
```

Weather, fog and vignette all live *above* `Player`, which is why the Shade has to sit on a
character layer to be occluded by them.

`shadeUseHornetMaterial` is the one visual setting that depends on a game-side shader the mod
does not control. The material is checked for a `_MainTex` property before use and falls back to
`Sprites/Default` otherwise, so the failure mode to watch for is a Shade that renders *wrong*,
not one that vanishes.

## Notifications

| Field | Default | What it does |
| --- | --- | --- |
| `shadeUnlockPopupsMuted` | `false` | Suppresses the ability-unlock popups. |
| `shadeUnlockPopupDelaySeconds` | `0.75` | Delay before a popup appears. |
| `shadeUnlockPopupDurationSeconds` | `3.5` | How long it stays on screen. |

## Logging

| Field | Default | What it does |
| --- | --- | --- |
| `logGeneral` | `true` | General mod logging. |
| `logShade` | `true` | Shade spawn, movement, rendering and aggro logging. The one to turn on when diagnosing anything Shade-side. |
| `logDamage` | `true` | Damage resolution logging. |
| `logMenu` | `true` | Menu construction and navigation logging. |
| `logHud` | `true` | HUD logging. |

These have a pause-menu screen (**Logging**). Logs are written under the mod's `Assets/logs/`
folder — see [[Asset and Data Paths]].

## Debug

| Field | Default | What it does |
| --- | --- | --- |
| `debugKeysEnabled` | `false` | Enables the developer HP/SOUL cheat keys polled by `SimpleHUD.Update`. Off by default so shipped builds neither poll six keys every frame nor expose the cheats. |

The bindings themselves live under `shadeInput` — see [[Controls and Bindings]].

## Bug reporting

All of these are read once when the reporter installs, so a change needs a restart.

| Field | Default | What it does |
| --- | --- | --- |
| `bugReportsEnabled` | `true` | Master switch for the whole system. |
| `bugReportHotkey` | `"F8"` | Any `UnityEngine.KeyCode` name. Stored as a string rather than the enum so the file stays readable by eye. |
| `bugReportScreenshot` | `true` | Capture a screenshot with the report. |
| `bugReportScreenshotMaxWidth` | `1920` | Longest edge the screenshot is scaled to. A 4K frame is ~8 MB of PNG per report; 1920 lands nearer 1.5 MB. Set to `0` to keep native resolution — worth doing when chasing a rendering or aliasing bug that may not survive a resample. |
| `bugReportLogLines` | `800` | Log lines kept in memory for the report, from every BepInEx source, not just this mod. |
| `bugReportFlightRecorderEnabled` | `true` | Roll Hornet/Shade state samples so a report covers the seconds *before* you reacted. |
| `bugReportFlightRecorderSeconds` | `30` | Length of that rolling window. |
| `bugReportFlightRecorderIntervalSeconds` | `0.1` | Sampling interval. |
| `bugReportEventRecorderEnabled` | `true` | Record discrete events — hero repositions, what the Shade's aggro proxy entered, damage decisions — into `events.csv`. See [[Bug Report System]] for why this is separate from the flight recorder. |
| `bugReportEventRecorderCapacity` | `512` | How many events the rolling window holds. Identical consecutive events are collapsed into one entry, so this goes further than it looks. |
| `bugReportAutoCaptureExceptions` | `true` | File a report automatically when mod code throws. |
| `bugReportAutoCaptureLimit` | `5` | Cap per session. Combined with dedup on exception + first stack frame, this stops a throw inside `Update` writing one report per frame. |

See [[Reporting a Bug]] for the player flow and [[Bug Report System]] for the internals.

## Input

`shadeInput` is a nested object holding every Shade binding plus `controllerDeviceIndex` and
`controllerDeadzone`. It is normally edited from the pause menu rather than by hand — see
[[Controls and Bindings]].

## Constants and clamping

A few values are validated on load rather than trusted:

- `shadeSortingLayer` falls back to `"Player"` when blank.
- `bugReportHotkey` falls back to `"F8"` when blank or unparseable.
- `shadeShadowParticleIntensity` is clamped to a maximum of `2`.
- `controllerDeadzone` is clamped to `0.01`–`1.0`.
