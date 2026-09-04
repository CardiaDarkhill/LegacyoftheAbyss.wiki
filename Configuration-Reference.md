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
| `shadeEnabled` | `true` | Master switch for the Shade. Its pause-menu toggle lives under **Debug Options** — with the Shade AI in, removing the Shade outright is a testing tool rather than a setting. |
| `shadeEnemyTargetingEnabled` | `true` | Lets alerted enemies chase, face and shoot the Shade instead of Hornet when it is the nearer target. Turns off both alerting and targeting. |
| `shadeBossAttackSharingEnabled` | `true` | Makes a boss attack land on whoever is standing in it rather than always on Hornet. The Shade alone in the attack takes it and Hornet takes nothing; Hornet alone is affected exactly as in vanilla; both in it means both take it. Separate from the setting above because it reaches into hero damage, so it is the first thing to switch off if a boss behaves oddly — the Shade is still chased either way. |
| `hornetControllerEnabled` | `true` | Hornet reads controller input. |
| `hornetKeyboardEnabled` | `false` | Hornet reads keyboard input. |
| `hornetDamageMultiplier` | `1.0` | Scales Hornet's **needle** damage. The menu exposes 0.2–2.0. Was her whole damage before the split below. |
| `hornetSilkSkillDamageMultiplier` | `1.0` | Scales everything of Hornet's that is not a needle strike — silk skills, tools, thrown damage — over the same range. |
| `shadeDamageMultiplier` | `1.0` | Scales the Shade's **nail** damage. Was its whole damage, spells included. |
| `shadeSpellDamageMultiplier` | `1.0` | Scales all six of the Shade's spells. |
| `bindHornetHeal` | `3` | Masks Hornet restores per Bind. |
| `bindShadeHeal` | `2` | Masks the Shade restores when Hornet Binds nearby. |
| `focusHornetHeal` | `1` | Masks Hornet restores when the Shade Focuses near her. `0` stops the Shade healing her at all. |
| `focusShadeHeal` | `1` | Masks the Shade restores per Focus. |
| `shadeMaskFraction` | `0.5` | The Shade's mask count as a share of Hornet's, rounded up, recomputed whenever she gains a mask. Stepped in tenths by the menu. The lowest step is not 10% but a flat **one mask** — see the note under [Difficulty presets](#difficulty-presets). |
| `shadeFocusAtFullMasks` | `false` | Whether the Shade may channel Focus while on full masks. Off matches Hornet's own rule; on lets it spend SOUL purely to heal her. |
| `shadeSkin` | `"Default"` | Selected skin folder name. See [[Characters]]. |
| `companionCharacters` | `[]` | Character per companion slot, indexed by slot (0 is the original Shade). `"Shade"` or `"Knight"`; missing or unknown entries fall back to the Shade. See [[Characters]]. |

Melee and casts are separate multipliers on each character so the presets below can weaken one
without touching the other. Hornet's two are split at the point her damage is finally computed,
using the same test the game itself uses to decide whether a hit counts as a nail hit.

### Soul Vessels

The companion carries up to three Soul Vessels, earned one at a time for every two points Hornet's
silk maximum rises above the 9 she starts with. Each holds 33 SOUL *behind* the meter rather than
extending it: nothing is ever spent out of a vessel, and a vessel pours back into the meter a moment
after the meter has room. The vessel count is derived from Hornet's save rather than stored, so it
needs no migration and cannot drift out of step with her.

The nail pays a reduced rate into the vessels once the meter is full — 6 rather than 11, 8 with Soul
Catcher, 12 with Soul Eater, 14 with both — exactly as in Hollow Knight. Every other source of SOUL
fills them at its normal rate.

| Field | Default | What it does |
| --- | --- | --- |
| `shadeSoulVesselsEnabled` | `true` | Whether the vessels are earned at all. Off leaves the companion on its base 99 SOUL and takes the vessels off the HUD. |
| `shadeSoulVesselDrainDelay` | `1.0` | Seconds the meter must have room before a vessel starts pouring into it. The delay is what makes the vessels read as a reserve rather than as a longer bar. |
| `shadeSoulVesselDrainRate` | `33` | SOUL per second moved from the vessels into the meter — one vessel a second. |

### Starting a new game

Starting a new game asks three questions before the game begins: whether to erase that save slot's
shade progress (offered only when the slot has some), which difficulty to play at, and whether to
play as the Shade or the Knight. Backing out of the screen returns to the save slots and changes
nothing; the answers are only written when **Begin** is pressed.

| Field | Default | What it does |
| --- | --- | --- |
| `shadeNewGameOptionsEnabled` | `true` | Whether the screen is shown. Off starts the game the way it did before the screen existed, which also leaves the previous run's charms on the slot. |

Difficulty belongs to the **save profile**, not to the install: each file remembers its own, and
switching files switches difficulty with them. `config.json` still holds the live values — it is
what the Difficulty screen writes and what the game reads while playing — but the profile in play is
the authority, and its settings are pushed onto the config when it loads. A profile with nothing
stored adopts whatever is in `config.json` at the time, so a save from before this keeps being
played at the difficulty it was on and only diverges once its Difficulty screen is next touched.

### Difficulty presets

The **Difficulty** screen offers four presets, each of which writes *every* value in this section —
they are complete states, not deltas, so selecting one always lands somewhere known. Nothing is
stored to say which is selected: the menu reads the values back and shows the preset they match, or
**Custom** when they match none.

| Preset | What it sets |
| --- | --- |
| **Easy** | The shipped defaults. Vanilla Silksong with the Shade helping and nothing weakened to pay for it. |
| **Normal** | All four damage multipliers to `0.8`; `bindHornetHeal` `2` and `bindShadeHeal` `1`. Aims to keep the vanilla difficulty curve with a second fighter on the field. |
| **Hard** | Normal, plus needle and nail to `0.6`, `focusHornetHeal` `0` and `shadeMaskFraction` `0.4`. Asks for sharper combat than vanilla. This is what used to be called Abyss — a run already at these values keeps them and simply reads by the new name. |
| **Abyss** | Deliberately unfair. Needle and nail to `0.5`, silk skills and spells to `0.6`, `bindHornetHeal` `1`, and `shadeMaskFraction` at its floor of **Always 1**. What it does *not* take away is the companion's ability to keep playing: `bindShadeHeal` stays `1` so Hornet can still revive it, both Focus heals stay `1`, and `shadeFocusAtFullMasks` is **on** so it can act as Hornet's healer. On one mask at half damage the difficulty is already there; a preset that benches the second player for the evening is not a difficulty setting. |

`shadeMaskFraction`'s lowest step means "one mask, whatever Hornet has" rather than a literal tenth,
because 10% of Hornet is one mask for most of a run and stops being one exactly when the run is
hardest. The menu shows that step as **Always 1**.

Assist Mode is on this screen too, but it is not a config field — it is per-save-slot Shade state,
stored with the rest of the Shade's persistence. Changing it needs a Shade in the scene.

## Shade AI

Hands the Shade to an AI driver instead of a second player. Everything here has a pause-menu
equivalent — **Shade AI**, with the finer settings on **Advanced AI Options** under it — except the
four marked *config-only*.

The AI does **not** touch assist mode. It fights on the same terms a player does and can be killed;
turn assist mode on yourself if you want an invincible Shade.

| Field | Default | What it does |
| --- | --- | --- |
| `shadeAiEnabled` | `false` | Master switch. Also toggled in-game by the **Shade AI** binding. |
| `shadeAiAttackSpeedFraction` | `0.5` | Fraction of the Shade's theoretical maximum attack rate the AI may use. The nail cooldown is what the game permits, not what a person achieves while also dodging, and an AI swinging at the cap trivialises fights. Derived from the live cooldown, so Quick Slash still speeds it up. Clamped `0.05`–`1`. |
| `shadeAiAvoidAttacks` | `true` | Steps out of enemy attacks and hazards. Off makes the Shade stand and trade, which is mostly interesting with assist mode on. |
| `shadeAiHealWhenLow` | `true` | Holds SOUL back and channels Focus when the Shade or Hornet is low. |
| `shadeAiSelfHealBelow` | `0.5` | Health fraction below which it breaks off to heal itself. |
| `shadeAiHornetHealBelow` | `0.4` | Health fraction below which it comes to Hornet and heals. Focus refuses to channel at full Shade health, so healing Hornet is a side effect of the Shade healing itself near her, not something Focus can be aimed at her. |
| `shadeAiEngageRadius` | `14.0` | How far the Shade will travel to reach an enemy. Never further than its leash allows. Clamped `2`–`40`. |
| `shadeAiVanillaControls` | `true` | While the AI drives, ignores the two-player device split so Hornet answers to keyboard and controller at once, as she does unmodded. There is no second player to reserve a device for. |
| `shadeAiPathAroundTerrain` | `true` | Steers around terrain and enemy hitboxes instead of pressing into them. Local steering only — corners and pillars, not a dead end it has to back out of. |
| `shadeAiCommandEnabled` | `true` | Enables the **Command Shade** targeting reticle. See [[Controls and Bindings]]. |
| `shadeAiSpellClusterSize` | `2` | *Config-only.* How many enemies one cast must land on before it is worth the SOUL. Clamped `1`–`8`. |
| `shadeAiSpellMinTargetHealth` | `6` | How much health an enemy needs before a cast counts it at all. Below this it is attacked like anything else but never buys a spell — two harmless birds used to meet the cluster size on their own and cost a third of the meter. An enemy no spell can reach from any side is skipped the same way, which is what a boss is through its pre-fight dialogue. An armoured enemy is not skipped: its armour faces one way and a cast can come in from another. `0` counts everything, as it did before. |
| `shadeAiSpellWorthNailHits` | `20` | *Config-only.* How many of the Shade's own nail hits one enemy must survive before it is worth a spell by itself. Clamped `1`–`100`. |
| `shadeAiScanIntervalSeconds` | `0.35` | *Config-only.* How often the AI rebuilds its list of enemies. Positions of everything already on the list are re-read every frame regardless. Clamped `0.05`–`2`. |

`shadeAiSpellWorthNailHits` stands in for a boss flag, because the game does not expose one:
`HealthManager`'s enemy types are Regular/Shade/Armoured, the journal knows only Enemy/Other, and
`BossSceneController.bosses` is only filled in when a scene wants to end on those deaths. Counting
in *hits* rather than hit points keeps it honest as the Shade's damage changes with charms — a flat
HP threshold classified ordinary late-game enemies as bosses and emptied the meter on them.

## Shade rendering

**No pause-menu screen.** Read once at startup, applied whenever the Shade next spawns.

| Field | Default | What it does |
| --- | --- | --- |
| `shadeSortingLayer` | `"Player"` | Sorting layer the Shade's sprite draws on. Blank falls back to whatever layer Hornet's own renderer uses. |
| `shadeSortingOrderOffset` | `1` | Draw order within that layer. When the Shade shares Hornet's layer this is an offset from her order (`1` = just in front of her); on any other layer it is absolute. |
| `shadeUseHornetMaterial` | `true` | Draws the Shade with a copy of Hornet's own sprite material, so scene darkness, tinting and appearance regions treat it as a character rather than an unlit overlay. |
| `knightScale` | `0.57` | How tall the Knight stands, as a multiple of its bundled rig's own scale. About half Hornet's height, which is the proportion the two have in the games. Shrinks the companion's colliders with it, so the hurtbox matches the art. Read at startup. See [[Characters]]. |
| `knightCameraLeashEnabled` | `true` | Hold the Knight inside the camera's view so the second player can always see it. See [[Roadmap]] for why this is not a split screen. |
| `knightCameraLeashMargin` | `1.5` | World units held back from the screen edge by the leash above. |
| `companionCameraBiasEnabled` | `true` | Lean the camera toward the midpoint between Hornet and whichever companion is out — the Shade as well as the Knight. Toggled in-game by **Co-op Camera** on the Shade settings screen. |
| `companionCameraMaxZoom` | `0.25` | How far the view may widen once the pair no longer fit, as a share of the normal shot. `0` leaves only the lean. |
| `knightLightRadiusMultiplier` | `2` | Multiplies `shadeLightRadiusScale` while a companion wears the Knight. |
| `knightStepHeight` | `0.35` | How high a lip the Knight steps over rather than stopping at, as a share of its own height. Hornet is moved by Unity's physics, which rides her over small irregularities on its own; the Knight is moved by a swept cast, which stops at anything it touches — including seams between terrain colliders and ground a couple of centimetres uneven. `0` switches stepping off. |
| `knightLightIntensityMultiplier` | `1.5` | Multiplies `shadeLightIntensity` while a companion wears the Knight. |
| `shadeLightEnabled` | `true` | Gives the Shade a copy of Hornet's light, so it lights dark rooms and stays visible away from her. |
| `shadeLightGlowIntensityCap` | `1.0` | Ceiling on the *visible* halo only, leaving the full intensity to the darkness cutout that actually lifts darkness. `1` means the companion's halo is never brighter than Hornet's own. The halo is drawn behind the companion, so raising this brightens what is around it rather than washing it out. |
| `shadeLightIntensity` | `2.5` | Peak brightness multiplier, reached when the Shade is clear of Hornet's light. `1` matches her; above that saturates. |
| `shadeLightRadiusScale` | `0.5` | Peak radius multiplier, reached at the edge of Hornet's light. `1` matches her radius. |
| `shadeLightFalloffRadius` | `10.0` | World-unit distance from Hornet over which the two above fade in. `0` measures it from her own light instead. |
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

### The Shade's light

The Shade's light is a copy of Hornet's, so it matches the scene's own light colour without
being tuned per area. Both `shadeLightIntensity` and `shadeLightRadiusScale` are the values
reached when the Shade is *clear* of her light; both fade to nothing at her side. Two overlapping
lights wash the pair out, and the Shade only needs to light what she is not lighting.

`shadeLightFalloffRadius` sets the distance that fade happens over. Setting it to `0` measures
Hornet's light instead, which reads larger than the light looks — these sprites carry a wide soft
falloff whose outer reaches are nearly transparent — so the fade completes more slowly than
expected. Raise the falloff radius to make the Shade's light hold back for longer, lower it to
bring the light up sooner.

If the Shade produces no light at all, check the log for `Hornet's hero light could not be
resolved`, which means the copy was never made.

### The Shade's charm grid

| Field | Default | What it does |
| --- | --- | --- |
| `shadeCharmGridScale` | `1.0` | Multiplier on the charm grid in the Shade's Charms pane, applied after it has been fitted to its column. Clamped to `0.25`–`2`. |

`1` is as large as the grid can be without running into the notch row above it or the charm
description beside it — the pane fits it to the space left over, and that fit is what stops it
overlapping. Values above `1` are a deliberate request for something larger, so the overlap
correction stands down and the grid may start covering the description. Reread with **Ctrl+F5**.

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

## HUD layout

**No pause-menu screen.** Applied every frame, so a change takes effect the moment the file is
reread — press **Ctrl+F5** in game rather than restarting.

The Shade's HUD borrows Hollow Knight's own art out of the Knight asset bundle, and where a
borrowed piece belongs on screen cannot be worked out from its dimensions. These exist so it can be
positioned against the running game instead. The defaults are the shipped layout; they are only
worth touching to retune it.

| Field | Default | What it does |
| --- | --- | --- |
| `hudFrameEnabled` | `true` | Draw Hollow Knight's HUD plate behind the soul orb. The plate carries the orb's dark socket, so turning it off restores a plain disc in its place. |
| `hudFrameRotation` | `90` | Degrees. The plate is stored turned in its atlas and has to be turned back. |
| `hudFrameMirror` | `false` | Flip the plate horizontally. Off, because the rotation above already points its horn the way this HUD needs — mirroring as well puts it back to Hollow Knight's own orientation. |
| `hudFrameScale` | `1.0` | Multiplier on the plate. |
| `hudFrameOffsetX` | `-26` | Nudge, in reference pixels, before UI scaling. |
| `hudFrameOffsetY` | `0` | |
| `hudFrameSocketX` | `0.704` | Where the orb sits inside the plate, as a fraction of its drawn width. The plate is placed by this rather than by its middle, because the socket is off-centre in it. |
| `hudFrameSocketY` | `0.568` | The same vertically, measured downward. |
| `hudOrbScale` | `1.0` | Multiplier on the soul orb. `1` matches the plate's socket exactly. |
| `hudOrbOffsetX` | `120` | Nudge, in reference pixels. |
| `hudOrbOffsetY` | `0` | |
| `hudMaskScale` | `1.0` | Multiplier on the health masks. |
| `hudMaskSpacing` | `6` | Gap between masks, in reference pixels. |
| `hudMaskRowOffsetX` | `-120` | Where the mask row starts, relative to the orb. |
| `hudMaskRowOffsetY` | `12` | |

### The buff bar

A row of status icons under the mask row, showing what the companion's charms are currently doing —
at present Baldur Shell's remaining blows, drawn from Hollow Knight's own five shell states. The bar
sizes itself to whatever there is to show and is hidden when there is nothing, so these only matter
once a charm is putting something in it.

| Field | Default | What it does |
| --- | --- | --- |
| `hudBuffBarEnabled` | `true` | Draw the bar at all. |
| `hudBuffBarOffsetX` | `-150` | Where the row starts, relative to the orb. It runs leftward, as the mask row does, so the icons line up under the masks. |
| `hudBuffBarOffsetY` | `-14` | Height relative to the orb's centre. Negative is below it. |
| `hudBuffIconSize` | `34` | Icon box, in reference pixels. |
| `hudBuffIconScale` | `1.0` | Multiplier on that, for retuning without disturbing the spacing maths. |
| `hudBuffIconSpacing` | `6` | Gap between icons, in reference pixels. |

### The Soul Vessels

A column of orbs beside the soul meter, one per vessel earned, each drawn in one of Hollow Knight's
five fill states. Hollow Knight hangs them off the left of its orb; this HUD is that one mirrored
into the top-right corner, so they default to the right of the orb — the same side of the orb, not
the same side of the screen. The column is hidden until the first vessel is earned.

| Field | Default | What it does |
| --- | --- | --- |
| `hudVesselsEnabled` | `true` | Draw the column at all. |
| `hudVesselOffsetX` | `86` | Where the column sits, relative to the orb's centre. |
| `hudVesselOffsetY` | `0` | Height relative to the orb's centre. The column stays centred on this as vessels are earned. |
| `hudVesselSize` | `30` | The vessel body, in reference pixels. A full vessel draws larger than this because it carries its glow, which is deliberate. |
| `hudVesselScale` | `1.0` | Multiplier on that, for retuning without disturbing the spacing maths. |
| `hudVesselSpacing` | `4` | Gap between vessels, in reference pixels. |

**Ctrl+F5** rereads `config.json` wholesale, not only these — it is the general reload.

## Debug

| Field | Default | What it does |
| --- | --- | --- |
| `debugShowCollectedPickupsOnMap` | `false` | Makes Wayward Compass mark pickups that have already been collected as well as the ones that have not — a surveying tool for deciding where a new pickup should go, since a compass that hides the collected ones cannot show what is already nearby. Wayward Compass still has to be equipped. **Map Shows Collected Pickups** in Debug Options. |
| `debugKeysEnabled` | `false` | Enables the developer HP/SOUL cheat keys polled by `SimpleHUD.Update`. Off by default so shipped builds neither poll six keys every frame nor expose the cheats. |

The bindings themselves live under `shadeInput` — see [[Controls and Bindings]].

### Developer keys

Fixed keys, not rebindable. The HP/SOUL cheats among them need `debugKeysEnabled`; the rest are
always live.

| Key | What it does |
| --- | --- |
| `F8` | File a bug report. Rebindable via `bugReportHotkey`. |
| `F1` | Toggle damage logging, which now records what the companion *deals* as well as what hits it. |
| `Ctrl` + `` ` `` | Unlock every Shade charm for the session; press again to restore the real state. Keeps the slot's own notch capacity, so it grants the charms but not the notches to wear them. |
| `Shift` + `` ` `` | Log Hornet's scene and position. |
| `Ctrl` + `F5` | Reread `config.json`, for the live [[Configuration Reference#hud-layout\|HUD layout]] values. |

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

Assist Mode and the Shade AI switch used to be bindable here as `assistMode` and `toggleAi`. Both
bindings are gone — assist mode is a row on **Difficulty** and the AI has its own screen — so those
two keys are no longer read. An older `config.json` that still lists them is not a problem: the
extra properties are ignored on load.

## Constants and clamping

A few values are validated on load rather than trusted:

- `shadeSortingLayer` falls back to `"Player"` when blank.
- `bugReportHotkey` falls back to `"F8"` when blank or unparseable.
- `shadeShadowParticleIntensity` is clamped to a maximum of `2`.
- `controllerDeadzone` is clamped to `0.01`–`1.0`.
- `shadeMaskFraction` is clamped to `0.1`–`1.0` **and snapped to the nearest tenth**, so a
  hand-edited `0.55` cannot survive to be jumped by the first nudge of the menu's stepper.
