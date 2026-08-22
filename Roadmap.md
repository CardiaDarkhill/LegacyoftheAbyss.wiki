# Roadmap

Treat this as a **living document** — update it as work gets done or priorities change. This is a
to-do list, not a changelog: finished work is removed rather than kept as a checked-off entry.
`CHANGELOG.md` and the git log are the record of what was done and when; [[Code Map]] is the
record of how the code ended up organised.

## Status

Shipped and confirmed: the file-splitting refactor, the skin selector, the save-data relocation,
the Key1–5 keybind fix, the updraft/aggro region-exclusion fix, the SlideSurface crash fix, the
sprite-texture leak fix, the Shade-device menu/pause input fixes, the sub-menu highlight fix, the
Shade charm-tab fixes, and the test-suite cleanup. See the git log for details on any of these.

Shade graphical layering, shadow particles and skin-preview anti-aliasing are written and
building but have **not had a live pass yet** — see below.

Test suite: 162 passing, 0 failing.

---

## Needs a live pass

Three visual features landed together (see the 1.2.0 `CHANGELOG.md` entries). All three are
config-gated in `config.json` — there is no pause-menu screen, the options are read at startup and
applied as the Shade spawns — so anything that reads badly can be turned off rather than reverted.

What to check, with `logShade` on:

- **Layering.** One `Shade rendering: layer '<name>' order <n> (Hornet: <renderer> on '<layer>'
  order <n>)` line per spawn. Hornet should resolve as a `MeshRenderer` on a character layer — if
  she comes back "unresolved", `ResolveHornetBodyRenderer` needs another lookup path. Then walk
  into fog, snowfall and a darkness region and confirm the Shade is occluded/tinted the way Hornet
  is rather than sitting flat on top.
- **Hornet's material.** The one change here that depends on a game shader we do not control: the
  Shade draws with a clone of Hornet's own material so the `IS_CHARACTER` keyword (which
  `CharacterTint.CanAdd` gates on) and the darkness/tint properties apply to it too. It is checked
  for a `_MainTex` property before use and falls back to `Sprites/Default` otherwise, so the
  failure mode to watch for is a Shade that renders *wrong*, not one that vanishes. **Match
  Hornet's Lighting** is the off switch.
- **Particle and smoothing tuning.** `ShadeVisualTuning` holds the emission/alpha/size curves and
  the spawn box lives in `LegacyHelper.ShadeController.ShadowParticles.cs`; `PreviewTargetSize` in
  `ShadeSpriteSmoothing` is the only preview-quality knob left. All single-constant edits. The
  in-game **Smooth Shade Sprites** option is the "does it read well next to Hornet's art" A/B this
  was scoped around, and ships off by default.
- **Preview sharpness has an asset ceiling.** The sheets are 180×180 frames shown at up to ~900px,
  so roughly 5× magnification. The resample removes the blockiness but cannot add detail that was
  never there; anything sharper than the current result needs higher-resolution source art, not a
  better filter.

If any of these turn out to be worth exposing in the pause menu after a full playthrough, a
Visuals screen is a straightforward addition — `BuildLoggingMenu` in `ShadeSettingsMenu.Screens.cs`
is the pattern, and `ShadeSettingsMenu.Lifecycle.cs` is where a new screen gets instantiated and
built. It was deliberately dropped as menu clutter for options that are set once and forgotten.

---

## Known bugs

### Enemies don't reliably redirect their attention to the Shade

*Both halves built; needs a live pass.*

The old note said fixing this meant rewriting target resolution in each of the 184 files
referencing `HeroController.instance`. That was the wrong read: almost none of those are enemies
locating the player — they are things done *to* the hero (damage, cState, invulnerability, input
blocking) — and not one of the 53 PlayMaker actions among them is a "find the hero" action. There
were two real gaps, and **alerting turned out to matter more than targeting**: redirecting an
enemy's target is meaningless while the enemy never leaves its idle state.

**Alerting.** `TrackTriggerObjects` only admits an object into `insideGameObjects` if it passes the
range's `ignoreLayers`/`tagIncludeList`/`tagExcludeList`, which the Shade's aggro proxy does not —
so `InsideCount` read 0, `IsInside` read false and `GetClosestInside` returned null however close
the Shade stood. `AlertRange_FixedUpdate_Patch` already covered the single question
`AlertRange.IsHeroInRange()` answers, which is why registration logged correctly while enemies
still walked straight past.

Three patches on the base class, scoped to `AlertRange` (the enemy-alerting subclass, which
inherits rather than overrides these members): `InsideCount`, `GetClosestInside`, and the
three-argument `GetClosestInsideLineOfSight` — the two-argument overload delegates to it, so
patching both would double-run. That covers four of the five FSM actions that consult a range:
`CheckTrackTriggerCount`, `CheckTrackTriggerCountV2` and `GetTrackTriggerCount` go through
`InsideCount`; `GetTrackTriggerClosestObject` goes through `IsInside` and `GetClosestInside`.

**Targeting.** Enemy AI is PlayMaker-driven, and the actions that move an enemy toward something
are one tagged set: `ActionCategory("Enemy AI")`, 63 types, of which 36 name their target in a
public `FsmGameObject` field alongside an `FsmOwnerDefault` for the enemy itself — `ChaseObject*`,
`FaceObject*`, `DistanceFly*`, `FireAtTarget`, `GetAngleToTarget2D`. `LegacyHelper.EnemyAiRetargeting`
borrows that field for the duration of each call when the target is Hornet and `ShadeAggroTargeting`
says the Shade is the better one (per-enemy latched decisions, re-examined every 0.75s, 20%
hysteresis, 30-unit cap).

The split is deliberate and worth keeping: **alerting answers facts** (is the Shade in this range,
what is nearest) with no preference applied; **targeting answers policy** (who should this enemy
chase). `ModConfig.shadeEnemyTargetingEnabled` turns both off. Tests: `ShadeAggroTargetingTests`
for the comparison, `EnemyAiActionSelectionTests` reflecting over the real game assembly so a game
update that renames the category or changes the field type fails loudly instead of silently
patching nothing.

**Live pass:** with `logShade` on, an enemy the Shade walks up to should leave idle, and
`Shade aggro: '<enemy>' now targeting the Shade` should appear.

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

### The Charms menu "sliding" animation is broken

When pressing a hotkey or controller button that navigates from one inventory screen to another,
the game plays a slide animation, moving the old menu out of focus and the new one in. Our charms
menu just snaps into view instead, which looks janky.

---

## Planned features

### Optional gravity — *Easy–Medium*

The Shade's `Rigidbody2D` already runs with `gravityScale = 0f` and fully custom float/knockback
code (in `LegacyHelper.ShadeController.Movement.cs`). Making gravity optional is close to flipping
`gravityScale` based on a config bool and adding a grounded/fall state to the existing movement
state machine — not building physics from scratch. The Shade's movement logic would need updating
to match the Knight's movement mechanics from the first Hollow Knight game.

### Shade fury attack, a 4th spell — *Moderate*

The spell system in `LegacyHelper.ShadeController.Spells.cs` already has a working pattern for
gated, soul-cost, milestone-unlocked abilities. Adding a fourth spell is mostly new sprite frames,
new attack logic modelled on the existing VFX pipeline (`PlayShriekFx`, `PlayDescendAura`, etc.), a
new unlock milestone, and settings/HUD wiring.

### Dynamic camera option — *Moderate–hard*

A config-gated camera-target blend (midpoint of Hornet and Shade positions) sitting alongside the
base game's existing camera-follow target. Should stay off by default outside boss and gauntlet
scenes per the original ask, and needs an explicit fallback to Hornet-only framing whenever a
boss/gauntlet flag is active.

Depends on how the Shade-follows-Hornet binding lands — including the Shade docking at Hornet's
side during locked-control states — since that is the same binding this option would need to
loosen.

### Multiple Shades, up to three — *Hard; the real architectural project*

Blocked on the multi-shade groundwork that was deliberately deferred during the refactor:
`ShadeRuntime`, `ShadePersistentState`, `ShadeCharmInventory` and the `LegacyHelper.helper` field
are all static/singleton — the whole process assumes exactly one Shade exists.

The plan stands as written:

1. Wrap the current single Shade in a list-of-one.
2. Migrate static call sites to route through it.
3. Get *that* fully working and tested.
4. Only then extend to 2–3.

Once that is in place, decide whether all Shades share one charm loadout/config or have
independent ones — a design question, not just engineering, and it affects the scope of
`ShadeSettingsMenu` and `ShadeInventoryPane` too. The Harmony patches in `LegacyHelper.Patches.cs`
that currently assume "the" Shade will need to iterate a collection instead.

> **Do not attempt the three-Shade case directly.** Get one-in-a-list solid first.

### Shade AI — *Hard and large, but stageable*

Stage 1 alone is a real win for solo testing.

- **Stage 1** *(Moderate)* — the Shade stays in its existing invincible assist mode, floats toward
  the nearest enemy and attacks; when a spell would hit a boss or multiple basic enemies, it casts.
  This is state-machine work layered on top of the existing movement/combat/spell code — no new
  physics or targeting infrastructure, just an AI driver reading the same state player input
  currently drives.
- **Stage 2** *(Hard)* — the Shade operates without assist mode, so it needs hit-avoidance based on
  live enemy hitbox data, plus a SOUL-conservation policy that holds spells back when either Hornet
  or the Shade is low on health and prioritises healing. This is the substantial jump — real combat
  AI, not just movement-toward-target — and should be scoped and tested as its own milestone rather
  than bundled with Stage 1.
- **Stage 3** *(Hard, exploratory)* — the Shade identifies large platform gaps and parkour hazards
  and positions itself to be pogo'd by Hornet for a safer crossing. The least-scoped of the three:
  it needs a way to read level geometry and gap data that does not exist in the mod today. Defer
  until Stages 1–2 have shipped and there is a feel for how much AI infrastructure is worth
  building.

### Radiance boss fight — *Very hard; correctly flagged as a stretch*

Confirmed via search of the decompiled Silksong reference assemblies: **zero** Radiance-related
classes, FSMs or assets exist in this game. This is a from-scratch boss build, not a port:

- a new arena/scene hooked into the Hornet-flower memory sequence;
- hand-rolled AI in C#. Silksong bosses are PlayMaker-FSM-driven, and this mod's Harmony-patch
  approach doesn't generate FSM data, so the boss AI would have to be built directly in C#;
- original attack patterns;
- animations and sprites either commissioned or adapted — which raises an asset-rights question
  separate from the engineering.

Prototype it standalone before wiring it into the actual cutscene.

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
