# Skins

The Shade ships with a set of alternate appearances, selectable from **Pause menu → Shade
settings → Skins**. The chosen skin is saved as `shadeSkin` in `config.json`.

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
3. Restart the game. The folder is picked up automatically and appended to the Skins menu.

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
