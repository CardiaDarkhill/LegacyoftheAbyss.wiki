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

### The Charms menu "sliding" animation is broken

When pressing a hotkey or controller button that navigates from one inventory screen to another,
the game plays a slide animation, moving the old menu out of focus and the new one in. Our charms
menu just snaps into view instead, which looks janky.


### The shade does not properly work as a light source

The intent is that the shade functions as a light source in the same way that Hornet does, though to a much lesser extent.
Currently, when the Shade is too far away from Hornet in most dark rooms, it's completely in the dark and unable to be seen.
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

### Enemy revamp - *Very Hard*

The current implementation of difficulty settings for the mod is very basic, just modifying healing
and damage dealt, a much better solution would be to modify each boss in the game to give them attacks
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
