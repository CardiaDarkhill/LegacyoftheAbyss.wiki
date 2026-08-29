# Characters

**Pause menu → Shade settings → Characters** picks which character your companion is, and — for
characters that have them — which skin it wears. This screen was called "Skins" before the Knight
was added.

## The characters

| Character | Plays like | Skins |
| --- | --- | --- |
| **Shade** | Floats on a leash near Hornet, fights with nail and soul | Yes |
| **Knight** | Walks, jumps and pogos — Hollow Knight's own hero | No |

The Shade has no row of its own: it is represented by its skin list, so picking any skin selects
the Shade. That is also how you leave the Knight.

Focusing a row previews it: the character's name, the movement rules it plays by ("Shade Moveset"
or "Knight Moveset"), and whether it is equipped. The Knight's preview is a frame of its own idle
animation, read from the bundle the first time that row is focused.

The choice is saved per companion slot as `companionCharacters` in `config.json`, so when more
than one companion can be spawned they need not be the same character. Switching character
respawns the companion where it stood, because the two draw through different renderers.

### The Knight

The Knight is a platformer body rather than a floating one: it falls, jumps, clings to walls and
**pogos off Hornet** with a down slash, which is what keeps the game's verticality open to it. Its
abilities unlock from Hornet's own progression:

| Knight ability | Unlocks when Hornet has |
| --- | --- |
| Mothwing Cloak (dash) | Sprint |
| Mantis Claw (wall cling) | Wall climb |
| Double Jump | Double jump |
| Shade Cloak | Harpoon Dash |
| Vengeful Spirit → Shade Soul | Needle Throw → Silk Charge |
| Desolate Dive → Descending Dark | Parry → Silk Boss Needle |
| Howling Wraiths → Abyss Shriek | Thread Sphere → Silk Bomb |

Knight in Silksong also syncs Crystal Heart, nail arts and the Dream Nail. None of those are
implemented for a companion here, so they are deliberately absent from the mapping rather than
carried as flags nothing reads.

**The two characters do not share a control scheme**, and [[Controls and Bindings]] shows whichever
one is equipped. The Shade needs a button per slash direction because it flies — it is always
holding a movement direction, so it could never aim a slash with the stick. The Knight walks, aims
with the stick as it does in Hollow Knight, and spends the freed down-slash button on Jump. Its
up-slash button does nothing.

The Knight also takes out its own map on the quick map, and carries its Monarch Wings and Shade
Cloak animations from the bundle.

Its **sounds do not** come from the bundle: the Knight asset pack holds 468 animation clips and
zero audio clips, so Hollow Knight's dash and wings sounds are not in it. The dash, wings and Shade
Cloak play Silksong's own hero sounds instead, which also keeps them mixed with the rest of the
game. Using HK1's audio would mean shipping it as loose files alongside the bundle.

**Shade Cloak has a cooldown**, and the shadow wisps are its readout rather than a SOUL meter: they
gather at full strength while it recharges and are pulled back into the body the moment it is
ready. The Shade adopts the same tell once it reaches Shade Cloak, so the two read alike.

**Shade AI is unavailable while the Knight is equipped**, and the row on the Shade AI screen reads
`Unavailable` rather than On/Off. The AI drives a companion by synthesising the inputs a second
player would give, which works for the Shade because it flies to anywhere in a straight line; a
walking body needs jump planning the brain does not have. Your setting is kept rather than cleared,
so it comes back when the Shade does.

The Knight stands a little over half Hornet's height, matching their proportions in the games.
`knightScale` in `config.json` tunes that without a rebuild, and shrinks the companion's colliders
along with the art so the hurtbox keeps matching what you can see.

### Keeping both players on screen

Two things work together, because Silksong's camera cannot be split (see [[Roadmap]]).

**The camera leans toward the midpoint** between Hornet and whichever companion is out, so the pair
stay framed as they separate. It applies to the Shade too, which being leashed closer simply asks
for a smaller lean. It writes the delta the camera's destination is built from, so the game's own
damping, look offsets and scene bounds all still apply, and it never leans so far that either
character leaves the shot.

Inside a camera lock area the lean is clamped to the locked region rather than skipped. Lock areas
cover ordinary rooms and not just set pieces, so standing aside in one switched the feature off
almost everywhere — clamping keeps the framing legal while still helping.

The lean has a **dead zone**: while both are comfortably on screen it does nothing at all, so the
camera sits exactly where the game would have put it — including hard against a level boundary.
Past that it leans only as far as is needed to bring the companion in, and never more than a third
of the frame off Hornet.

**The view also widens** to cover whatever the lean could not, by up to a quarter
(`companionCameraMaxZoom`). It scales the camera's projection rather than its field of view: tk2d
assigns the projection matrix outright, which makes `fieldOfView` inert on this camera. The field
of view is still written alongside, because the darkness pass copies it onto its own camera — that
keeps the lit area the same size as the widened shot. Zoom helps most vertically, where the frame
is shortest.

**Co-op Camera** in the Shade settings turns both off for anyone who would rather the camera stayed
on Hornet exactly as it always has.

**The Knight cannot leave the screen.** Whatever the camera is doing, the Knight is held inside the
view, stopping just inside the edge rather than half off it. This is the backstop the lean cannot
cover — once Hornet is at the frame's limit, something has to give. `knightCameraLeashEnabled` turns
it off and `knightCameraLeashMargin` sets how far back it stops.

Scene transitions are unaffected by both and remain Hornet's alone — wherever the Knight is
standing, her leaving a room takes them both.

The Knight lights dark rooms as the Shade does, and brighter: `knightLightRadiusMultiplier` (2x) and
`knightLightIntensityMultiplier` (1.5x) scale the peaks, with the usual fade toward Hornet still
applied on top so its light still yields where hers reaches.

The Knight's art loads from an asset bundle shipped in `Assets/Knight/`, alongside a fallback still
used only when the bundle is missing. If that folder is absent the companion falls back to the
Shade and says so in the log, rather than spawning invisible.

> The Knight, its animations and the ten charms that came with it are used with the permission of
> the author of the Knight in Silksong mod.

## Shade skins

The Shade ships with a set of alternate appearances, listed beneath the character rows when the
Shade is the selected character. The chosen skin is saved as `shadeSkin` in `config.json`.

Bundled skins: **Default Shade**, Low Horn, High Horn, Three Horn, Four Horn, Cozy Shade,
Grimmchild II and Grimmchild III.

## Where the sheets live

```
BepInEx/plugins/Assets/Knight_Shade_Sprites/
├── Shade_Idle_Sheet.png          ← the built-in set
├── Shade_Float_Sheet.png
├── Shade_Death_Sheet.png
├── ...
└── Skins/
    ├── skins.json                ← optional manifest
    ├── Cozy Shade/
    │   ├── Shade_Idle_Sheet.png  ← only the sheets this skin overrides
    │   └── ...
    └── <Your Skin Name>/
```

> The `Assets/` folder that matters at runtime is the one **next to the loaded DLL**, not the one
> inside a source checkout. See [[Asset and Data Paths]].

## Adding your own skin

1. Create a folder under `Knight_Shade_Sprites/Skins/` named however you want the skin to be
   identified.
2. Drop in **only the sheets you are replacing**, using the same filenames as the built-in set.
   `ShadeSkinManager.ResolveSpritePath` falls back to the built-in sheet for anything a skin
   omits, so a skin that only changes the idle pose is a folder with one file in it.
3. Restart the game. The folder is picked up automatically and appended to the Characters menu
   beneath the Shade.

`Shade_Idle_Sheet.png` doubles as the skin's menu preview.

### The optional manifest

`Skins/skins.json` controls the order and display names of the skins listed after
"Default Shade". It is entirely optional — folders that are not listed are still picked up and
appended alphabetically.

```json
{
  "skins": [
    { "id": "Low Horn",           "displayName": "Low Horn" },
    { "id": "Grimmchild Phase 2", "displayName": "Grimmchild II" }
  ]
}
```

`id` is the folder name; `displayName` is what the menu shows.

## Preview quality

The preview is drawn at up to ~900 pixels tall from 180×180 source frames — roughly 5×
magnification. `shadeSkinPreviewSmoothing` (on by default) resamples it so the edges stay smooth
instead of turning into visible squares, but it cannot add detail that was never in the art.
Genuinely sharper previews need higher-resolution source sheets, not a better filter.

`shadeSpriteSmoothing` applies the same filtering to the Shade in-game. It is a separate setting
and ships **off**, because at gameplay scale the crisp pixel look is a reasonable preference.

## For contributors

All sheet loading must stay routed through `LoadShadeSprites` in
`LegacyHelper.ShadeController.Core.cs`. A sheet loaded some other way will silently stop
responding to skin switching.

Skins are the Shade's sprite-sheet renderer; the Knight is a second backend entirely
(`ShadeRenderBackend.AssetBundle`, driving a `tk2dSpriteAnimator` through
`Shade/Knight/KnightView.cs`). Anything that renders a companion has to branch on the backend
rather than assuming sheets.
