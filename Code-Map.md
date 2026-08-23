# Code map

Most of this project is a handful of very large classes declared `partial` and spread across
several files. This page says which file holds what, so you can go straight to the right one.

Put new code in the file whose responsibility it matches rather than at the
end of whichever file you happened to open.

---

## `ShadeInventoryPane` — the Shade's charm pane

| File | Holds |
| --- | --- |
| `ShadeInventoryPane.cs` | Class declaration, fields/constants, nested structs and enums, text/style utility statics |
| `ShadeInventoryPane.Templates.cs` | Template-root resolution, rect logging, MonoBehaviour lifecycle (`Awake`/`OnEnable`/`OnDisable`/`OnDestroy`), pane submit and inventory-changed handlers |
| `ShadeInventoryPane.RootSizing.cs` | `ConfigureFromTemplate`, standalone root-size fallback, Trajan font resolution, overlay canvas setup, inventory binding, pane list attach/detach |
| `ShadeInventoryPane.CharmGrid.cs` | Charm grid layout metrics and columns, highlight rect, `RebuildUI`/`BuildUI`, icon pool, notch sprites, equipped-overcharm backdrop and bounds |
| `ShadeInventoryPane.Animation.cs` | Overcharm-attempt and charm-flight animations, shake, overlay animation bookkeeping, notch meter rendering, equipped row, selection/refresh state |
| `ShadeInventoryPane.InputAndDetail.cs` | Shade and hero directional input polling, `Update`/`LateUpdate`, detail panel rendering, `InventoryPane` overrides |
| `ShadeInventoryPaneIntegration.cs` | `SimpleCanvasNestedFadeGroup` and `ShadeInventoryPaneIntegration` — the reflection-based hook registering the pane into the game's `InventoryPaneList`, plus input-binding capture/restore. **Separate types**, never part of `ShadeInventoryPane` — they just shared a file |

## `ShadeSettingsMenu` — the custom pause-menu screens

| File | Holds |
| --- | --- |
| `ShadeSettingsMenu.cs` | Class declaration, fields/constants, logging helpers, `CancelTarget` enum |
| `ShadeSettingsMenu.Drivers.cs` | Nested MonoBehaviour drivers — `CancelRouter`, slider/toggle/charm-button drivers, `CharmMenuController`, `BindingMenuDriver`, `ShadeToggleDriver`, `RowHighlightDriver`, `MenuFocusDriver` — and their notify/preset-apply helpers |
| `ShadeSettingsMenu.Widgets.cs` | Reusable widget construction: fallback sprites, slider/toggle templates, animator cloning, shadow/text style capture and apply, navigation wiring, `CreateSlider`/`CreateToggle` |
| `ShadeSettingsMenu.Screens.cs` | Screen construction: `DestroyScreens`/`StripTemplateComponents`/`InitializeScreen`, content root and back button, `CreateMenuButton`, `BuildMainMenu`/`BuildCharmsMenu`/`BuildDifficultyMenu`/`BuildControlsMenu`/`BuildLoggingMenu`, show/hide helpers, `HandlePauseToggle` |
| `ShadeSettingsMenu.Lifecycle.cs` | Top-level entry points: `Build`, `Inject`, `Show`, `HideImmediate`, `Hide`, `Clear` |

> Adding a new settings screen follows `BuildLoggingMenu` in `Screens.cs`, and gets instantiated
> and built from `Lifecycle.cs`.

## `LegacyHelper.ShadeController` — the Shade itself

| File | Holds |
| --- | --- |
| `…ShadeController.Core.cs` | Aggro proxy fields, `Start`/`OnDestroy`, charm loadout application and recompute, persistence suppression, sprite loading (`LoadShadeSprites`), spawn entrance animation |
| `…ShadeController.Fields.cs` | State fields and animation data |
| `…ShadeController.Movement.cs` | `Update`/`FixedUpdate`, leash and movement maths (dynamic leash limits, axis clamping), `HandleMovementAndFacing`, sprint unlock/burst, fury-mode toggle |
| `…ShadeController.Combat.cs` | Physics setup, collision-ignore management, damage intake (`OnCollisionEnter2D`/`OnTriggerEnter2D`/`TryProcessDamageHero`), Sharp Shadow dash hitbox, teleport/scene-transition protection, knockback, damage resolution and death |
| `…ShadeController.Slash.cs` | Nail attacks and projectile combat |
| `…ShadeController.Spells.cs` | Fury aura, dash SFX trigger, `HandleFire`/`HandleShriek`, Descending Dark cast, spell unlock/upgrade checks, AoE/shriek/quake/descend VFX |
| `…ShadeController.FocusAndAudio.cs` | Focus heal, Baldur Shell renderer/animation, SFX loading and playback, shade point-light setup/sync, teleport channel handling, `AggroProxyTracker`, hornet nail damage lookup |
| `…ShadeController.Charms.cs` | Charm-driven stat mutation |
| `…ShadeController.Persistence.cs` | Save/load hooks |
| `…ShadeController.ShadowParticles.cs` | The black-wisp emitter and its spawn box |
| `…ShadeController.Diagnostics.cs` | Shade-side diagnostic helpers |

## `LegacyHelper` — plugin and glue

| File | Holds |
| --- | --- |
| `LegacyHelper.Core.cs` | `BaseUnityPlugin` entry point, Harmony/HUD/spawn wiring, `Update` |
| `LegacyHelper.Patches.cs` | The Harmony patches — the largest file in the project |
| `LegacyHelper.ShadeRendering.cs` | Sorting layer, draw order, Hornet material clone, `ResolveHornetBodyRenderer` |
| `LegacyHelper.EnemyTargeting.cs` | `EnemyAiRetargeting` — borrowing PlayMaker target fields |
| `LegacyHelper.ShadeAggroTargeting.cs` | The should-this-enemy-prefer-the-Shade decision |
| `LegacyHelper.ShadeGrabRetargeting.cs` | Boss attacks landing on whoever is standing in them — occupancy testing, grab and damage gate refusal, reposition redirecting |
| `LegacyHelper.ShadeAggroTracker.cs` | Per-enemy latched decisions and re-examination |
| `LegacyHelper.Projectile.cs` | Projectile behaviour |
| `LegacyHelper.ShadePogoPuff.cs`, `…ShadePogoResponder.cs` | Hornet pogoing off the Shade |

## HUD

`HUD.Core.cs` (lifecycle and update), `HUD.UI.cs` (layout and drawing), `HUD.Assets.cs`,
`HUD.Audio.cs`, `HUD.Data.cs`.

## Standalone

`ModConfig.cs` (config model + `ModPaths`), `LoggingManager.cs`, `HornetInput.cs`,
`ShadeInputConfig.cs`, `MenuStateUtility.cs`, `ShadeUnlockPopup.cs`, `ShadeUnlockPickup.cs`,
`SystemRuntimeIsExternalInit.cs`.

`Diagnostics/BugReportEventRing.cs` holds the discrete-event window that backs `events.csv`;
see [[Bug Report System]] for what it records and why it is separate from the flight recorder.

`Tests/GameApiContract.cs` is the assertion set for every reflective lookup the mod makes
against the game's assemblies — see [[Building and Testing]].

`Shade/` and `Diagnostics/` are covered on [[Architecture Overview]] and
[[Bug Report System]] respectively.
