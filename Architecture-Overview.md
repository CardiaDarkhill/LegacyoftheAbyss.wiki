# Architecture overview

Legacy of the Abyss is a BepInEx plugin built almost entirely out of Harmony patches over
Silksong's own code. There is no FSM authoring here — where the base game drives enemies and
scenes with PlayMaker, the mod hooks the C# those FSMs ultimately call.

For which specific file holds which method, see [[Code Map]].

## Entry point

`LegacyHelper` is the `BaseUnityPlugin`. Its entry point lives in **`LegacyHelper.Core.cs`**,
which wires up:

- Harmony patches (`LegacyHelper.Patches.cs` — by far the largest file in the project)
- HUD injection
- Shade spawning

Nearly all runtime behaviour hangs off the `LegacyHelper` partial class, spread across the
`LegacyHelper.*.cs` files.

## The Shade

The Shade itself is `LegacyHelper.ShadeController`, a nested partial class split across
`LegacyHelper.ShadeController.*.cs`:

| Slice | Responsibility |
| --- | --- |
| `Core` | Start/OnDestroy, charm loadout application, sprite loading, spawn entrance |
| `Fields` | State fields and animation data |
| `Movement` | Update/FixedUpdate loop, leash maths, facing, sprint, fury toggle |
| `Combat` | Physics setup, damage intake, Sharp Shadow hitbox, knockback, death |
| `Slash` | Nail attacks and projectiles |
| `Spells` | Fury aura, spell casts, unlock/upgrade gating, VFX |
| `Focus` | Focus heal, Baldur Shell, the focus aura's light resources, teleport channel |
| `Audio` | WAV loading, clip name-matching, focus and spell playback |
| `AggroProxy` | The trigger proxy that makes enemies notice the Shade |
| `Charms` | Charm-driven stat mutation |
| `SoulVessels` | The SOUL reserve and its idle drain |
| `ShadeCloak` | The Shade Cloak dash |
| `Knight*` | The Knight's platformer body — `KnightMovement`, `KnightTerrain`, `KnightPogo`, `KnightBench`. See [[Characters]] |
| `Persistence` | Save/load hooks |
| `ShadowParticles` | The black-wisp emitter |
| `Diagnostics` | Shade-side logging helpers |

### Lifetime: the companion is rebuilt at every door

Two things happen on **every scene change**, and together they set the rule that most charm bugs
in this project have broken:

1. `HandleFinishedEnteringScene` → `SpawnShadeAtPosition` **destroys and respawns the companion**,
   so the `ShadeController` is a new object in every room.
2. `BeginScene` → `ShadeRuntime.SyncActiveSlot` → `SetActiveSlot` flushes the slot and requests a
   charm-loadout recompute, even when the slot has not changed.

So `ApplyCharmLoadout` rebuilds every charm-derived stat from baseline — and runs every charm's
`OnApplied` hook — at every door, on a controller that has never seen those charms before.
**Nothing held on the controller can tell a genuine equip from a rebuild**; a "was this just
equipped?" diff answers *yes* in every room.

A hook whose effect is a one-off — a heal, a timer reset, a spawn — must therefore decide from
state that outlives the respawn: `ShadeCharmInventory` and `ShadePersistentState` both hang off
`ShadeCompanion`, which does. Stat modifiers and idempotent flag sets are safe, because
`ResetStatsToBaseline` zeroes them immediately beforehand.

The hook dispatch order inside `ApplyCharmLoadout` is load-bearing: `OnRemoved` for departed charms
runs **first**, while the arithmetic it is undoing still stands; then the reset; then `OnApplied`
for what is still worn.

Rendering lives one level up, in `LegacyHelper.ShadeRendering.cs` — sorting layer, draw order and
the Hornet-material clone. See the rendering section of [[Configuration Reference]] for why the
Shade has to sit on a character sorting layer.

## Enemy attention

Two deliberately separate concerns, split because they answer different kinds of question:

- **Alerting** answers *facts* — is the Shade inside this range, what is the nearest object —
  with no preference applied. Implemented as three patches on the range base class scoped to
  `AlertRange`: `InsideCount`, `GetClosestInside` and the three-argument
  `GetClosestInsideLineOfSight`.
- **Targeting** answers *policy* — who should this enemy chase. `LegacyHelper.EnemyAiRetargeting`
  temporarily substitutes the Shade for Hornet in the target field of the 36 "Enemy AI" PlayMaker
  actions that name one, when `ShadeAggroTargeting` says the Shade is the better target
  (per-enemy latched decisions, re-examined every 0.75s, 20% hysteresis, 30-unit cap).

Redirecting an enemy's target is meaningless while the enemy never leaves idle, which is why
alerting turned out to matter more than targeting. `ModConfig.shadeEnemyTargetingEnabled` turns
both off. Supporting state lives in `LegacyHelper.ShadeAggroTargeting.cs` and
`LegacyHelper.ShadeAggroTracker.cs`; see [[Roadmap]] for the known gaps.

## The Shade AI

`Shade/Ai/` holds an optional driver that plays the Shade when no second player is doing it. It is
deliberately split down one line: `ShadeAiBrain` decides *what to do* and touches no Unity object,
while `LegacyHelper.ShadeController.Ai.cs` gathers what it sees and applies what it decides. That
split is why the interesting half is unit-tested rather than only play-tested.

It also adds no movement or combat code of its own. `ShadeAiInput` publishes each decision as one
frame of the same inputs a second player would give, so every existing handler drives it unchanged.
See [[Code Map]] for the per-file breakdown.

## The data layer

Everything persistent lives under `Shade/`:

| Type | Role |
| --- | --- |
| `ShadeCompanionRegistry` | Every companion, keyed by slot; owns the per-companion state below |
| `ShadeCompanion` | One companion's character, skin, health/soul, charms, body and controller |
| `ShadeRuntime` | Cross-scene state, notifications and charm loadouts **for the primary companion** |
| `ShadePersistentState` | Health, soul, charm unlocks, notches, notch capacity |
| `ShadeSaveSlotRepository` | Save-slot separation and on-disk storage |
| `ShadeCharmInventory` + `ShadeCharmDefinition` | Charm effects and derived stats |
| `ShadeCharmPlacementDatabase` / `…Service` / `…Placer` + `Placements/` | Where charms appear in the world |
| `ShadeSkinManager` / `ShadeSkinDefinition` | Skin discovery and sheet resolution |
| `ShadeCharacter` / `ShadeCharacterManager` | The Shade/Knight catalogue and the per-slot choice |
| `ShadeSpriteSmoothing`, `ShadeVisualTuning` | Resampling and particle/curve constants |

> **There is no single-Shade assumption any more.** Health, soul, charms, character and body are
> per-`ShadeCompanion`; `ShadeRuntime` keeps its static API but delegates to the primary companion,
> and `LegacyHelper.helper` is gone. Spawning more than one companion is not wired up yet, but the
> model beneath it holds many.
>
> The trap this leaves is subtler than the one it replaced: **`ShadeRuntime.Charms` and
> `ShadeController.PrimaryInstance` are the primary's, not "the" companion's.** Anything that
> scales a companion's own stats must read `ShadeCompanion.Charms` (the controller exposes
> `OwnCharms`), and anything that broadcasts must walk `ShadeController.ActiveInstances`. Reading
> the primary where you meant "each" is silent and looks exactly like the feature not working.

## The camera is perspective

Silksong looks like a 2D orthographic game and is not one: the main camera is **perspective**.
`DarknessCameraEffect` copies its `fieldOfView`, `CameraController` converts through
`WorldToViewportPoint(p).z`, and tk2d ships `CalculateScaleForPerspectiveCamera`.

So `orthographicSize` means nothing here, and `if (!camera.orthographic) return;` reads as a
harmless guard while disabling everything behind it on every frame. That shipped twice at once.
Use `LegacyHelper.TryGetCameraViewBounds`, which projects the viewport corners at the depth of the
point you care about and is correct under either projection.

**`fieldOfView` is also inert on that camera.** tk2d assigns `projectionMatrix` outright in
`UpdateCameraMatrix`, and an explicit projection overrides the field of view — so writing it
changes nothing you can see. Anything that needs to widen or narrow the shot has to scale the
projection, late enough that tk2d has already written it (`Camera.onPreCull`), and re-base off
whatever it last wrote so the scale replaces rather than compounds.

## Characters

A companion is a Shade or a Knight, chosen per slot. The two share one `ShadeController` — so
charms, damage, persistence and the HUD are common — and diverge in two places:

- **Movement.** The Shade flies on a leash with gravity off; the Knight is a platformer body with
  its own step in `…ShadeController.KnightMovement.cs`, branched from `HandleMovementAndFacing`.
- **Rendering.** `ShadeRenderBackend.SpriteSheets` is the Shade's flat sheets; the Knight drives a
  `tk2dSpriteAnimator` out of an asset bundle. Anything drawing a companion has to branch on the
  backend rather than assume sheets.

The Knight's abilities are gated on Hornet's progression through `KnightAbilityMap`, following the
Knight in Silksong mod's own sync table. See [[Characters]].

**The bundled rig arrives inert.** Its `tk2dSpriteAnimator` ships disabled — the prefab expects
Hollow Knight's own `HeroController` to switch it on — so `Play` is accepted and simply never
ticks, and the Knight holds one frame while looking otherwise correct. `KnightView.Build` enables
it explicitly. The same prefab also carries `SetParticleScale` components holding a `Rigidbody2D`,
which must be destroyed *before* the bodies they reference or they throw once per frame forever.

## UI

- `HUD.*.cs` — the Shade's HUD, split into `Core`, `UI`, `Assets`, `Audio`, `Data`.
- `ShadeSettingsMenu.*.cs` — the custom pause-menu screens (main, charms, difficulty, controls,
  logging), built from cloned game templates.
- `ShadeInventoryPane.*.cs` + `ShadeInventoryPaneIntegration.cs` — the Shade's charm pane and the
  reflection-based hook that registers it into the game's own `InventoryPaneList`.
- `ShadeUnlockPopup.cs` / `ShadeUnlockPickup.cs` — new-ability notifications.
- `MenuStateUtility.cs` — shared menu-state helpers.

## Input

- `HornetInput.cs` — Hornet's input mode, keyboard/controller presets, and the inventory-pane
  key bindings the game's own layout restore fails to reapply.
- `ShadeInputConfig.cs` — the Shade's bindings, presets, controller device index and deadzone.

## Diagnostics

`Diagnostics/` is the in-game bug capture system, and `LoggingManager.cs` is the category-gated
logger. Both are covered on [[Bug Report System]].

## Configuration

`ModConfig.cs` holds both the config model and `ModPaths`, which resolves every path the mod
touches relative to the *loaded* DLL. That resolution is subtle enough to have its own page:
[[Asset and Data Paths]].

## How damage reaches the Shade

Hornet and the Shade are hurt by completely different machinery, and nearly every damage bug in this
mod has come from assuming otherwise.

**Hornet** is damaged when something physically touches her `HeroBox`. The physics layer matrix has
already decided what can touch her, and `HeroBox.CheckForDamage` reads the damage off the object it
actually touched — `GetComponent`, never a walk up the hierarchy.

**The Shade** has no hero box. It scans for colliders overlapping its own body every frame, with no
layer mask, and works out what each one means. Two rules keep that honest, both in
`LegacyHelper.ShadeController.Combat.cs`:

- `ResolveDamager` reads the damage off the collider's own object, matching `HeroBox`. Walking up the
  hierarchy instead charged the Shade a boss's body-contact damage for touching any of its child
  triggers, so attack telegraphs and marker volumes were hurting it.
- `CouldReachHornet` drops colliders on layers that cannot touch a hero box at all, which the
  layer-blind scan would otherwise happily find.

The consequence of matching `HeroBox` exactly is that a hitbox carrying no damage component deals the
Shade nothing — which is correct, and is also a trap. Some attacks have no damage component at all:
they damage the hero by having an FSM call `HeroController` directly, and their hitbox is a bare
trigger. Lace's cross slash is one. Those are handed to the Shade explicitly by
`LegacyHelper.ShadeGrabRetargeting.cs`, which is also what decides that Hornet should not be hit by
an attack she is not standing in. See [[Configuration Reference]] for
`shadeBossAttackSharingEnabled`.

### Attack occupancy

That file's whole job is one question, asked separately for each of them: **is this character
standing in this attack?** It is measured geometrically — `Collider2D.Distance`, not `IsTouching`,
because `IsTouching` consults the layer matrix and the Shade's body is on a layer boss hitboxes do not
interact with — against the attack's own colliders, excluding anything carrying a
`TrackTriggerObjects`, which is what marks a volume as a detection range rather than a hitbox.

Answering it per character is the point. An earlier design asked which of the two the boss was
*fighting* and swapped one for the other, which cannot express both of them standing in the same
circle, and expressed "the Shade was hit" as a stretch of time during which Hornet could not be
damaged. Occupancy has no such coupling: the Shade's share never changes what happens to Hornet.
