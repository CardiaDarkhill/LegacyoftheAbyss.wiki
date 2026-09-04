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
| `ShadeInventoryPane.EquippedRow.cs` | Moving the cursor up out of the grid into the Equipped row and back — focus state, left/right along the row, re-seating after an equip or unequip. A second view onto the same selection: focusing a slot points `selectedIndex` at that charm's grid entry, so the detail panel, notch meter and Submit keep working unchanged |
| `ShadeInventoryPane.InputAndDetail.cs` | Shade and hero directional input polling, `Update`/`LateUpdate`, detail panel rendering, `InventoryPane` overrides |
| `ShadeInventoryPaneIntegration.cs` | `SimpleCanvasNestedFadeGroup` and `ShadeInventoryPaneIntegration` — the reflection-based hook registering the pane into the game's `InventoryPaneList`, plus input-binding capture/restore. **Separate types**, never part of `ShadeInventoryPane` — they just shared a file |

## `ShadeSettingsMenu` — the custom pause-menu screens

| File | Holds |
| --- | --- |
| `ShadeSettingsMenu.cs` | Class declaration, fields/constants, logging helpers, `CancelTarget` enum |
| `ShadeSettingsMenu.Drivers.cs` | Nested MonoBehaviour drivers — `CancelRouter`, slider/toggle/stepper/charm-button drivers, `CharmMenuController`, `DifficultyMenuController`, `PaneSwitchDriver`, `PanePromptGlyphDriver`, `PointerSelectDriver`, `BindingMenuDriver`, `ShadeToggleDriver`, `RowHighlightDriver`, `MenuFocusDriver` — and their notify/preset-apply helpers |
| `ShadeSettingsMenu.Widgets.cs` | Reusable widget construction: fallback sprites, `CreateGameSliderTemplate`/`StripToSliderParts` and the plain fallback, `SliderUnitScale`/`ScaleRectTree`, animator cloning, shadow/text style capture and apply, navigation wiring, `CreateSlider`/`CreateToggle` |
| `ShadeSettingsMenu.Screens.cs` | Screen scaffolding shared by every screen: `DestroyScreens`/`StripTemplateComponents`/`InitializeScreen`, content root and back button, `CreateMenuButton`, button rows and selection memory, the show/hide navigation and `HandlePauseToggle` |
| `ShadeSettingsMenu.Menus.cs` | The shorter screens: `BuildMainMenu`, `BuildCharmsMenu`, `BuildLoggingMenu`, `BuildShadeAiMenu`, `BuildShadeAiAdvancedMenu`, the description footer and `FinishOptionsScreen` |
| `ShadeSettingsMenu.Difficulty.cs` | `BuildDifficultyMenu` and the settings it steps through — mask fraction, assist mode, presets, the header line and that screen's navigation |
| `ShadeSettingsMenu.Controls.cs` | `BuildControlsMenu` — the binding rows and the navigation wiring between their columns |
| `ShadeSettingsMenu.NewGame.cs` | The screen shown when a new game starts, and the `UIManager.StartNewGame` intercept behind it. A sibling of these screens because it is the same toolkit, but it keeps its own screen and lifecycle and never touches `mainScreen`, `allScreens` or `built` — the pause build hides the pause menu behind itself, which is not something to be doing on the title screen |
| `ShadeSettingsMenu.Lifecycle.cs` | Top-level entry points: `Build`, `Inject`, `Show`, `HideImmediate`, `Hide`, `Clear`; plus the game-asset lookups the screens are built from — `FindGameSliderTemplate` and `ResolvePaneButtonSkin`. `Inject` places its pause-menu row directly above Quit, in the sibling order the layout draws *and* in the `MenuButtonList` entries the stick walks — they are separate lists and a row in one but not the other can be clicked without being selectable |

### Five rules this menu learned the hard way

**Clone the control, then cut it down through its own references.** Rebuilding a borrowed widget by
hand does not work — four rounds went on the slider that way, each a fresh guess about a rect that
could simply have been copied. Nor does picking an object and trusting what is on it: the row above
a slider holds the game's label, its value readout and sometimes a toggle, and `Slider`'s *own*
object turned out to hold a label, a value readout, a full-row cursor hotspot and a pair of
selection fleurs as well. Both produced the identical symptom — "Master Volume" and a stray "10"
across every row — seven rounds apart. `CreateGameSliderTemplate` clones the Slider's object and
`StripToSliderParts` then keeps only what the component itself points at: the chains up from
`fillRect` and `handleRect`, plus whatever else is drawn the same size as the fill's container.
Sizes are read off the original, where its parent still exists, and reconciled through
`SliderUnitScale`: these screens are drawn at about two thirds of the canvas, so a rect copied from
one that is not arrives two thirds of the size it is drawn at over there.

**Cloned `MenuButton`s must be `MenuButtonType.Activate`.** Every other type calls `ForceDeselect()`
in `OnSubmit`, which clears the EventSystem's selection — so pressing any toggle threw the highlight
back to the screen's default row, and `ShowScreen` had no selection left to remember when a row
opened a sub-menu.

**Anything that depends on the input device has to be re-asked.** These screens are built seconds
after launch, before a pad has necessarily been seen, and then kept for the session, so a button
glyph resolved at build time showed keyboard key caps to a controller player for the whole run.
`PanePromptGlyphDriver` subscribes to `InputHandler.RefreshActiveControllerEvent` and redraws on
`OnEnable` as well, for what changed while the screen was shut.

**A borrowed control keeps its old job until `EventTrigger` is cut out of it.** The game wires its
Options rows to navigate from a Submit entry on an `EventTrigger`, not from
`MenuButton.OnSubmitPressed` — and `EventTrigger` dispatches *alongside* the button rather than
through it, so clearing the button's listeners disconnects nothing. It also lives in a UnityEngine
namespace, which is exactly what `SanitizeSelectableHierarchy`'s "strip anything that is not Unity's"
test waves through. Every row of the new-game screen therefore opened the base game's Game Options
screen when pressed. The pause screens had been doing this the whole time and only escaped the
symptom because they hide `gameOptionsMenuScreen` and swallow `ShowMenu` for it while they are up.
`StripBorrowedEventTriggers` now runs over cloned rows, the back button (which the child sweep skips
so that it survives at all) and the screen root.

**Clone the screen whose shape you are building, not the one whose subject matches.** The new-game
screen was first cloned from the game's own Mode Select, because that is the screen it stands in for.
Mode Select's rows are composites — a title, a description and a glow — so every row came out reading
"Normal play mode." under a label that had gone into a different `Text`, and enough of the screen's
own furniture survived that "Mode Select", "Classic" and "Steel Soul" drew straight through ours. The
Options screen is a plain list of one-line buttons, which is what these rows actually are, and it is
the one every working screen here is built from. Subject matter is not shape.

> Adding a new settings screen follows `BuildLoggingMenu` in `Menus.cs`, and gets instantiated
> and built from `Lifecycle.cs`.

> `CreateContentRoot` strips a clone down to its back button. It snapshots the children before
> destroying any of them: `Transform`'s enumerator walks by index and `DestroyImmediate` removes the
> child there and then, so destroying inside the loop shifts every later child down one and skips it.

## `LegacyHelper.ShadeController` — the Shade itself

| File | Holds |
| --- | --- |
| `…ShadeController.Core.cs` | Aggro proxy fields, `Start`/`OnDestroy`, charm loadout application and recompute, persistence suppression, sprite loading (`LoadShadeSprites`), spawn entrance animation |
| `…ShadeController.Fields.cs` | State fields and animation data |
| `…ShadeController.Movement.cs` | `Update`/`FixedUpdate`, leash and movement maths (dynamic leash limits, axis clamping), `HandleMovementAndFacing`, sprint unlock/burst, fury-mode toggle |
| `…ShadeController.Combat.cs` | Physics setup, collision-ignore management, damage intake (`OnCollisionEnter2D`/`OnTriggerEnter2D`/`TryProcessDamageHero`), Sharp Shadow dash hitbox, teleport/scene-transition protection, knockback, damage resolution and death |
| `…ShadeController.Slash.cs` | Nail attacks and projectile combat. Both slash paths clone one of Hornet's own slashes and hand it to the shared `ConfigureSpawnedSlash`, which strips what makes it hers |
| `…ShadeController.Spells.cs` | Fury aura, dash SFX trigger, `HandleFire`/`HandleShriek`, Descending Dark cast, spell unlock/upgrade checks, AoE/shriek/quake/descend VFX |
| `…ShadeController.Focus.cs` | Focus heal, Baldur Shell renderer/animation, the focus aura's shared light resources, teleport channel handling |
| `…ShadeController.Audio.cs` | Every sound the Shade makes: WAV loading from the mod's Assets folder, name-matching against the game's loaded clips, and the focus/spell playback helpers |
| `…ShadeController.AggroProxy.cs` | `AggroProxyTracker` — the trigger proxy that makes enemies notice the Shade inside `AlertRange` and `TrackTriggerObjects` volumes |
| `…ShadeController.Charms.cs` | Charm-driven stat mutation |
| `…ShadeController.Persistence.cs` | Save/load hooks |
| `…ShadeController.ShadowParticles.cs` | The black-wisp emitter and its spawn box |
| `…ShadeController.Ai.cs` | The AI driver: builds the snapshot the brain reads, publishes its plan as synthesised input, threat scanning, attack-rate cap, SOUL reserve, and the `shade-ai` event lines |
| `…ShadeController.AiCommand.cs` | The **Command Shade** reticle and the order behind it — state machine, mouse/stick aiming, the generated reticle sprite |
| `…ShadeController.Diagnostics.cs` | Shade-side diagnostic helpers |
| `…ShadeController.SoulVessels.cs` | The SOUL reserve: vessel fill, and the idle drain that feeds it back into the meter after a delay |
| `…ShadeController.ShadeCloak.cs` | The Shade Cloak dash — invulnerability window and its trail |
| `…ShadeController.KnightMovement.cs` | The Knight's platformer body: gravity, the step, jump with coyote time and buffering, dash (Mothwing and Shade Cloak), wall slide and wall jump, freezes, the teleport leash, and its tk2d animation state |
| `…ShadeController.KnightTerrain.cs` | The Knight's ground and wall probes, terrain mask, swept collision and step-over |
| `…ShadeController.KnightPogo.cs` | The Knight's downstrike bounce — surface rules and balloon launch |
| `…ShadeController.KnightBench.cs` | The Knight sitting on a bench |
| `…ShadeController.CharmSummonEffects.cs` | Flukenest, Spore Shroom and Gathering Swarm's toggles, plus `SpawnCharmDamageBurst`, the damage volume Defender's Crest and Thorns of Agony also use |

## `LegacyHelper` — plugin and glue

| File | Holds |
| --- | --- |
| `LegacyHelper.Core.cs` | `BaseUnityPlugin` entry point, Harmony/HUD/spawn wiring, `Update` |
| `LegacyHelper.Patches.cs` | The Harmony patches that are not input-related — damage and hitbox interception, scene and pause lifecycle, the inventory pane, hero heal/bind, nail and spell hooks |
| `LegacyHelper.Patches.InputDevices.cs` | Keeping a device reserved for the Shade: `InputDeviceBlocker`, which `InputDevice`s and `HeroActions` the game may see, and the rebinding paths that would hand a reserved device back |
| `LegacyHelper.Patches.MenuInput.cs` | `MenuInputBridge` — letting the Shade's reserved device drive menus by adding its bindings to the game's menu actions and removing them again before anything saves to `GameSettings` |
| `LegacyHelper.ShadeRendering.cs` | Sorting layer, draw order, Hornet material clone, `ResolveHornetBodyRenderer` |
| `LegacyHelper.EnemyTargeting.cs` | `EnemyAiRetargeting` — borrowing PlayMaker target fields |
| `LegacyHelper.ShadeAggroTargeting.cs` | The should-this-enemy-prefer-the-Shade decision |
| `LegacyHelper.ShadeGrabRetargeting.cs` | Boss attacks landing on whoever is standing in them — attack occupancy, and refusing the game's hero-damage and grab gates |
| `LegacyHelper.ShadeAggroTracker.cs` | Per-enemy latched decisions and re-examination |
| `LegacyHelper.Projectile.cs` | Projectile behaviour |
| `LegacyHelper.ShadeController.SoulVessels.cs` | The Soul Vessel reserve: what fills it, and the clock that empties it back into the meter. The rules themselves are in `Shade/ShadeSoulVessels.cs`, which holds no Unity object and is where they are tested |
| `LegacyHelper.ShadePogoPuff.cs`, `…ShadePogoResponder.cs` | Hornet pogoing off the Shade |

## HUD

`HUD.Core.cs` (lifecycle and update), `HUD.UI.cs` (layout and drawing), `HUD.Assets.cs`,
`HUD.Audio.cs`, `HUD.Data.cs`, `HUD.Tuning.cs` (the live layout knobs, re-applied every frame),
`HUD.Buffs.cs` (the companion's buff bar — a row of status icons fed from a list, so adding one is
an entry in what `PushBuffsToHud` gathers rather than a change to the HUD), `HUD.Vessels.cs` (the
Soul Vessel column; the arithmetic it draws lives in `Shade/ShadeSoulVessels.cs`).

## Standalone

`ModConfig.cs` (config model + `ModPaths` + `DifficultyPreset`, the four difficulty presets and
the read-back that labels a hand-tuned set as Custom), `LoggingManager.cs`, `HornetInput.cs`,
`ShadeInputConfig.cs`, `MenuStateUtility.cs`, `ShadeUnlockPopup.cs`,
`SystemRuntimeIsExternalInit.cs`.

`Diagnostics/BugReportEventRing.cs` holds the discrete-event window that backs `events.csv`;
see [[Bug Report System]] for what it records and why it is separate from the flight recorder.

`Tests/GameApiContract.cs` is the assertion set for every reflective lookup the mod makes
against the game's assemblies — see [[Building and Testing]].

`Tools/SourceAudit.py` runs five offline checks over this source tree — `reflection`, `dead`,
`duplication`, `perframe`, `subscriptions`. `Tools/BundleInspect.py` and `Tools/HudPreview.py` open
the Knight bundle and render its art without launching the game.

## `Shade/Ai/` — the Shade AI

Split so the decision itself holds no Unity references and can be exercised without an engine;
everything that needs the scene lives on the driver side.

| File | Holds |
| --- | --- |
| `ShadeAiBrain.cs` | The whole decision: target selection and commitment, strike points, slash choice, the spell rule, repositioning to cast, escorting, healing, and holding a commanded spot. **No Unity object access** — covered by `Tests/ShadeAiBrainTests.cs` |
| `ShadeAiTypes.cs` | The data crossing that line: `ShadeAiSnapshot` in, `ShadeAiPlan` out, plus targets, threats, reasons and scan stats |
| `ShadeAiTuning.cs` | Every distance and threshold the brain reasons with, and the config subset players can change |
| `ShadeAiTargetScanner.cs` | Finding enemies: the periodic `HealthManager` sweep, per-frame placement, line of sight, and the "worth a spell on its own" test |
| `ShadeAiNavigator.cs` | Local steering around terrain and enemy hitboxes — heading commitment, the obstacle fan, and stuck detection |
| `ShadeAiTerrain.cs` | The single definition of "terrain" both line of sight and path sweeping use, so seeing and reaching cannot disagree |
| `ShadeAiInput.cs` | The virtual controller: publishes the plan as one frame of the same inputs a second player would give, and locks the Shade's own bindings out while the AI drives |

> The AI adds no new movement or combat code. It synthesises input, so every existing handler —
> `CaptureMovementInput`, `HandleNailAttack`, `HandleFire`, `HandleShriek`, `HandleDescendingDark`,
> `HandleFocus` — drives it without knowing.

## `Shade/Knight/` — the Knight character

| File | Holds |
| --- | --- |
| `KnightAssets.cs` | Loading the Knight asset bundle, and the shader repair without which every bundled material draws magenta. Lazy: the bundle is only read when a companion actually wears the Knight |
| `KnightView.cs` | The bundled rig instantiated under a companion body, stripped of everything that would try to *be* a hero, and played by clip name |
| `KnightEffects.cs` | Borrowing a single bundled prefab as art — stripped, woken and sorted. The one place that should instantiate one; see [[Shade Charms]] for why |
| `KnightAbilities.cs` | `HornetProgressSnapshot` in, `KnightAbilities` out — the Hornet→Knight unlock table. **No Unity object access**, covered by `Tests/KnightAbilityMapTests.cs` |

## Companions — the multi-shade model

| File | Holds |
| --- | --- |
| `Shade/ShadeCompanion.cs` | One companion's own state: character, skin, health/soul, charms, body and controller |
| `Shade/ShadeCompanionRegistry.cs` | Every companion, keyed by slot. `Primary` is slot 0, which always exists so `ShadeRuntime`'s static API has something to delegate to |
| `Shade/ShadeCharacter.cs` | `ShadeCharacterId`, the character catalogue, and the two axes a character varies on: `ShadeRenderBackend` (how it is drawn) and `ShadeMoveset` (which movement step it runs). Kept separate — a character could mix them |
| `Shade/ShadeCharacterManager.cs` | Reading and writing the per-slot character choice in `config.json` |
| `Shade/ShadeCharmSummons.cs` | Spawning and dismissal for the summoning charms, keyed per controller |
| `LegacyHelper.ShadeCharmMinion.cs` | The minion itself — orbit, chase and contact damage, and the ground walk the weaverlings use |
| `LegacyHelper.ShadeCharmGrimmchild.cs` | Grimmchild, which flies at its bearer's shoulder and shoots rather than orbiting |
| `LegacyHelper.CompanionCamera.cs` | The co-op camera lean. Postfixes `CameraTarget.Update` to shift the point the camera damps toward, so every rule `CameraController` applies keeps applying; stands aside in lock areas |

> `ShadeRuntime` is a facade over the **primary** companion, not a singleton store any more.
> Anything that broadcasts — a setting change, an enemy choosing a target, a heal — must walk
> `ShadeController.ActiveInstances` or `ShadeCompanionRegistry.All`; `PrimaryInstance` is only for
> questions that genuinely concern one companion.

`Shade/` and `Diagnostics/` are covered on [[Architecture Overview]] and
[[Bug Report System]] respectively.
