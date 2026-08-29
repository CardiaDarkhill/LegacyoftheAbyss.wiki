# Roadmap

Treat this as a **living document** — update it as work gets done or priorities change. This is a
to-do list, not a changelog: finished work is removed rather than kept as a checked-off entry.
`CHANGELOG.md` and the git log are the record of what was done and when; [[Code Map]] is the
record of how the code ended up organised.

## Known bugs

### Enemies don't reliably redirect their attention to the Shade

Known gaps if it needs to go further, in rough priority order:

- `StoreTrackTriggerListAsArray` is the fifth FSM action and the one not covered — it enumerates
  `InsideGameObjects` directly. That property is the single chokepoint all five ultimately share,
  so patching it instead of the three members above would cover everything. It was not done that
  way because it changes more at once and the three-member version was verifiable against known
  callers. Note the two **cannot both** be applied — `InsideCount` enumerates `InsideGameObjects`,
  so patching both would double-count.
- Enemies whose AI is hand-written C# rather than FSM-driven (`Walker`, `Chaser` and similar).
- Attacks that resolve `HeroController.instance` at the moment of firing rather than reading a
  target field.
- No aggro stickiness beyond distance, so an enemy will not stay on the Shade because the Shade
  hit it.

Some enemies do appear to still ignore the Shade while others attack it. This will likely need a
fine-tooth testing run over a full playthrough to work out what is ignoring it and fix those case
by case.

### Legacy of the Abyss options appear below the quit option

In the pause when the Legacy of the Abyss options menu is simply appended to the end of the list, placing it below
the quit option. This looks strange, quit should always be the final option, Legacy of the Abyss options should be
moved up exactly 1 position to be just above the exit button.

---

## Planned features

### Shade AI — *what is left is reading the level*

Stages 1 and 2 have shipped: the Shade picks targets, closes, attacks, spends SOUL only where a
spell earns it, steps out of what would hurt it, heals both of you, and takes position orders. See
[[Playing the Shade]] for what it does and [[Configuration Reference]] for the `shadeAi*` settings.

- **Shade AI "cheatiness" slider** *(Easy for simple implementation, Medium for a better one) - 
Currently the Shade AI's solution to enemies producing very fast, large hitboxes for an attack (Lace
Swinging her sword, Dock Workers attack with their spear, etc) is to simply... just get hit. I want to
implement an option that allows the shade to ignore hits like this for the first few frames, to simulate
a human player recognizing the telegraphs of these attacks and dodging away slightly earlier.
At default settings, the shade will still get hit by many of these attacks, otherwise you may as well
just make the shade invincible, but when they just barely get clipped by attacks like this, it's given a
few frames to dodge away in a way that looks believable.

What remains is the part that needs level data the mod does not have:

- **Gap and hazard detection** *(Hard, exploratory)* — the Shade already drops into a pogo-friendly
  position ahead of and below Hornet whenever she leaves the ground, which covers the useful half of
  the original Stage 3 by geometry alone. The unbuilt half is *recognising* a gap: knowing that a
  particular jump needs help rather than offering a platform on every jump. That needs a way to read
  level geometry and gap data that does not exist in the mod today.
- **Routing past what it cannot see** — `ShadeAiNavigator` is local steering. It sweeps ahead and
  fans around what it hits, which handles corners, pillars and enemy hitboxes, but a concave dead
  end still holds it until the stuck detector turns it round. A real path search needs the same
  level data as the point above, which is why the two are one item rather than two.


### Shade Soul Vessels — (Easy-medium?)

Currently there's no way to gain Soul Vessels like those from the first Hollow Knight game.
These allow the Shade/Knights maximum soul to scale beyond the normal maximum of 100.
We should implement a system that allows the Shade/Knight to gain an extra soul vessel for each 2 increased to Hornets silk meter.


### Knight sitting animation — (Easy)

When Hornet sits at a bench currently the Knight just... does nothing.
The Knight should walk to the bench (For a couple of seconds, if the pathing fails after a couple of seconds just teleport) and sit
beside Hornet on the bench. There's enough space for the Knight to sit either side of her, and the existing Knight sit animation
should be in the prefabs we already have.


### New Save File Options — (???)

Currently when starting a new game we don't really do anything at all for the user.
Not only do we just set all settings to their defaults, we don't even seem to reset the shades progress on that save file.
When starting a new game we should bring up a screen with several options:
- Reset Shade Progress? Yes/No (Default Yes, hide this option is no file is detected)
-- Helper text: Would you like to reset the charm and charm notch progress for this save slot?
- Difficulty? Easy/Normal/Hard/Abyss (Default Normal, current Abyss becomes hard, create a new, much harder preset for Abyss)
-- Helper text: Easy is vanilla Silksong, Normal should be about as hard as the base game, Hard will significantly test you. Abyss is entirely unfair.
- Character? Knight/Shade (Default Shade)
-- Helper text: Would you like to play as the Shade or the Knight? (Special thanks to Shownyoung for their work on the Knight in Silksong mod and their help with this feature!) WARNING: The Knight may struggle with some platforming sections.


## Out of project scope

Below are some ideas that were considered or scoped out during development, some of which would likely result
in a better mod. However, many of these ideas would either require a colossal amount of design/art/code work
or are simply not a good fit for a hobby project like this.
Whilst some of these may be revisited some day (Thus their remaining presence on the roadmap), the current intent
is that these features will not be developed.


### Shade fury attack, a 4th spell — *Moderate*

The spell system in `LegacyHelper.ShadeController.Spells.cs` already has a working pattern for
gated, soul-cost, milestone-unlocked abilities. Adding a fourth spell is mostly new sprite frames,
new attack logic modelled on the existing VFX pipeline (`PlayShriekFx`, `PlayDescendAura`, etc.), a
new unlock milestone, and settings/HUD wiring.

### Multiple Shades, up to three — *Medium; the groundwork has landed*

Steps 1–3 of the old plan are done. State is per-`ShadeCompanion` behind
`ShadeCompanionRegistry`, `ShadeRuntime` delegates to the primary rather than owning a singleton,
`LegacyHelper.helper` is gone, and the Harmony patches and settings screens that assumed "the"
Shade now iterate. Each companion carries its own health, soul, charms and character, and the
design question of shared-versus-independent loadouts is settled: **independent**.

What is left is actually spawning them:

1. A UI for how many companions to run, and a companion picker on the Characters and Charms
   screens — both currently configure the primary.
2. Per-companion persistence. `ShadeSaveSlotRepository` still stores one companion's record per
   save slot; secondaries keep their loadout in memory only.
3. A HUD for companions past the first. `ShadeController.OwnsHud` currently lets only the primary
   drive the readouts, because a second one would overwrite them every frame.
4. Input routing, so each companion answers to its own device.

> The trap while doing this: `ShadeRuntime.Charms` and `ShadeController.PrimaryInstance` are the
> *primary's*. Reading either where you meant "each companion" is silent — see
> [[Architecture Overview]].

### Split screen for the second player — *blocked on the camera stack*

Wanted: when Hornet and the Knight separate, split into two viewports — portrait side by side when
they are apart horizontally, landscape stacked when vertically, holding whichever orientation was
chosen until both fit one screen again.

Silksong's camera will not support it as it stands. Four things would each have to be solved:

- **`tk2dCamera` has no viewport.** It writes `projectionMatrix` directly in `UpdateCameraMatrix`,
  derived from full-screen pixel dimensions. Setting `Camera.rect` is overwritten every frame, and
  a half-width viewport would misscale every tk2d sprite in the game.
- **The darkness pass is global.** `DarknessCameraEffect` publishes `_DarknessCutout` and a view
  matrix through `Shader.SetGlobal*`, into a render texture sized to `mainCamera.pixelWidth`. Two
  views need two of those, correctly ordered against each camera's render.
- **Post-processing is per camera.** `BloomOptimized`, `ColorCorrectionCurves` and
  `BrightnessEffect` all live on the main camera and would have to be cloned.
- **`CameraController` is not clonable.** It owns fades, lock areas and scene-bounds clamping, and
  drives scene logic; a second view needs its clamping without its behaviour.

Two cheaper things stand in for it (see [[Characters]]): the camera leans toward the midpoint of the
two players, and the Knight is confined to the view as a backstop. Between them the split is only
missed when the pair are further apart than one screen can hold.

Anyone revisiting this should start by deciding whether to replace `tk2dCamera`'s projection maths
for both views, because nothing else is worth attempting until that is settled.

### AI for the Knight — *out of scope for now*

The AI drives a companion by synthesising input, which works because the Shade flies. The Knight
has to platform to where it is going, and the brain has no jump planning, so the AI is switched off
outright whenever the Knight is equipped rather than left to walk into walls. Giving it real
pathfinding — jump arcs, ledge reachability, wall-cling routes — is its own project and is not
currently planned.

### Enemy revamp - *Very Hard*

The difficulty settings scale numbers - damage, healing, the Shade's mask count - and the presets
built on them do the same. That is as far as tuning values can go: none of it changes what a boss
*does*. A much better solution would be to modify each boss in the game to give them attacks
that can meaningfully threaten 2 characters at once. For some enemies this wouldn't require changing much,
as their attacks are already mostly targeting areas of the screen rather than your character themselves.
However, other bosses, such as Lace, feel much less equipped to deal with the shade.

### Radiance boss fight — *Very hard*

Confirmed via search of the decompiled Silksong reference assemblies: **zero** Radiance-related
classes, FSMs or assets exist in this game. This is a from-scratch boss build, not a port:

- a new arena/scene hooked into the Hornet-flower memory sequence;
- hand-rolled AI in C#. Silksong bosses are PlayMaker-FSM-driven, and this mod's Harmony-patch
  approach doesn't generate FSM data, so the boss AI would have to be built directly in C#;
- original attack patterns;
- animations and sprites either commissioned or adapted — which raises an asset-rights question
  separate from the engineering.

Prototype it standalone before wiring it into the actual cutscene.


### Shade Lord boss fight — *Very hard*

If we're going to the effort of fabricating a whole new boss fight from scratch just to include radiance,
we may as well go the full distance and create our own fight from scratch. Many of the assets already exist
in the first Hollow Knight game, and those that don't we could commission if we're going this far.
We were already provided with music for use in this fight under the creative commons license: https://www.youtube.com/watch?v=163H6YikO3I

The Shade Lord would be a completely new boss fight that relies on the mechanics unique to our mod, including:

- Attacks with no platforms, where Hornet is in freefall where the only viable way to dodge an attack is pogo'ing off the shade.
- Attacks that split the arena in two, teleporting a player to each side, forcing each player to complete a task to succeed in the mechanic.
- Some mechanics requiring the use of Hornet specific mechanics (Like Clawline) while others require shade mechanics (Descending Dark/Shade Cloak)


---

## Working notes for whoever picks this up

- **Toolchain.** BepInEx 5.x is still current for Silksong — checked against the maintained
  Thunderstore pack, `silksong_modding-BepInExPack_Silksong`, at 5.4.23.4 vs. this project's
  referenced `BepInEx.Core 5.4.21`. No framework migration needed, just code organisation.
- **Build and test.** See [[Building and Testing]]. `SilksongPath.props` (gitignored) or the
  auto-detected relative path points the build at the game install for reference assemblies — this
  mod lives directly inside the live game's `BepInEx/plugins/` folder, so the four-levels-up
  fallback in `Tests/LegacyoftheAbyss.Tests.csproj` resolves correctly.
- **Orientation.** [[Architecture Overview]] for how the pieces fit together, [[Code Map]] for
  which file holds what, and `AGENTS.md` in the repository root for the constraints that must not
  be broken.
