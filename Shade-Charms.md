# Shade charms

The Shade has its own charm inventory, its own notches, and its own overcharm rules — entirely
separate from Hornet's tools and crests. Open it from the inventory (the Shade gets its own pane
alongside the game's) or from **Pause menu → Shade settings → Charms**.

Charms belong to the companion, not to the Shade specifically: a companion set to the Knight
(see [[Characters]]) wears the same roster with the same effects.

Charms are found in the world rather than granted. The Shade starts with **3 notches** and gains
more by collecting notch pickups; capacity is capped at 11 (The UI can support up to 20, however).

## The roster

Forty-two charms, all drawn from the first game.

| Charm | Notches |
| --- | --- |
| Wayward Compass | 1 |
| Sprintmaster | 1 |
| Grubsong | 1 |
| Steady Body | 1 |
| Nailmaster's Glory | 1 |
| Dashmaster | 2 |
| Spell Twister | 2 |
| Longnail | 2 |
| Soul Catcher | 2 |
| Shape of Unn | 2 |
| Stalwart Shell | 2 |
| Fury of the Fallen | 2 |
| Fragile Heart | 2 |
| Fragile Greed | 2 |
| Sharp Shadow | 2 |
| Heavy Blow | 2 |
| Baldur Shell | 2 |
| Lifeblood Heart | 2 |
| Shaman Stone | 3 |
| Quick Slash | 3 |
| Mark of Pride | 3 |
| Quick Focus | 3 |
| Carefree Melody | 3 |
| Fragile Strength | 3 |
| Grubberfly's Elegy | 3 |
| Lifeblood Core | 3 |
| Soul Eater | 4 |
| Deep Focus | 4 |
| Joni's Blessing | 4 |
| Hiveblood | 4 |
| Kingsoul | 5 |
| Void Heart | 0 |
| Gathering Swarm | 1 |
| Defender's Crest | 1 |
| Spore Shroom | 1 |
| Thorns of Agony | 1 |
| Dream Wielder | 1 |
| Weaversong | 2 |
| Glowing Womb | 2 |
| Grimmchild | 2 |
| Flukenest | 3 |
| Dreamshield | 3 |

**Two are not implemented yet** and say so in their own in-game description: Nailmaster's Glory
(nail arts) and Dream Wielder (the Dream Nail). They can be found and equipped, and cost their
notch, but have no effect until the mechanics they hang off exist.
`Tests/ShadeCharmInventoryTests.cs` refuses any *other* charm that wires no modifier, no toggle and
no hook — a charm that was added and never connected is indistinguishable, in play, from one whose
effect is subtle.

The last ten were brought across from the Knight in Silksong mod, with its author's permission.
Like the rest, each of them rests somewhere in the world; they were briefly sold by the Bonebottom
shopkeeper and Grindle while their permanent homes were being chosen.

## Breaking and mending

Two charms wear out in use, and both mend at a bench.

**The fragile charms** — Fragile Heart, Fragile Greed and Fragile Strength — break when the
companion dies, and announce it. Unlike the first game they stay in the loadout when they break,
keeping their notches and doing nothing, and mending them at a bench restores them in place. This
is deliberate: mending happens at a bench, which is also the only place the loadout can be edited,
so unequipping a broken charm only meant rebuilding the set you already had.

**Baldur Shell** takes four blows during a focus and then stops working until a bench. A blow it
absorbs still lands and still breaks the channel — only the damage is prevented. It breaks quietly,
with no notification, so the shell's remaining blows are shown on the companion's buff bar under
the mask row instead; see [[Configuration Reference]] for placing it.

## Overcharming

Equipping past your notch capacity works the same way it does in the first game — the attempt
plays out with the familiar shake, and an overcharmed Shade takes more damage. The inventory pane
draws the overcharm backdrop and the notch meter accordingly.

## Where charms are found

Placements are data, not code: `Assets/charm_placements.json` lists every charm's scene, world
position and placement kind. Four kinds are supported, each with its own handler under
`Shade/Placements/`:

| Kind | How it appears |
| --- | --- |
| `Ground` | A pickup resting at a world position in a scene |
| `GroundAnchor` | A pickup positioned relative to an existing object in the scene |
| `Container` | Inside a breakable or openable container |
| `BossDrop` | Dropped on a boss's defeat |
| `ShopListing` | Purchasable from a vendor |

Because it is a JSON file next to the sprites, moving a charm somewhere else is an edit rather
than a rebuild — see [[Asset and Data Paths]] for which copy of `Assets/` the game actually
reads.

**Wayward Compass** reads the same file. While it is equipped, every charm and notch you have not
collected yet marks the room that holds it, on the quick map and the full map, from this same
placement data. Pins are room-level rather than exact, and only appear in areas whose map you own
— the game only draws map rooms for zones you have bought the map for, and a pin is a child of the
room it marks. Shop and boss-drop placements have no fixed room, so they are not pinned.

## Saved data

Charm unlocks, the equipped loadout, collected notches and notch capacity are stored per save
slot under `BepInEx/config/LegacyoftheAbyss/`, separately from Hornet's save file, by
`ShadePersistentState` and `ShadeSaveSlotRepository`.

**`ShadeCharmId` is the wire format, and it is append-only.** `Collected`, `DiscoveredCharmIds`
and `EquippedCharmLoadouts` all store the enum as a plain integer — there is no
`StringEnumConverter` — so on disk Quick Slash is the number `5`. Inserting a member anywhere but
the end renumbers every charm below it and hands existing saves the wrong charms, and nothing about
that shows up in the diff of a reorder. `ShadeCharmInventoryTests` pins the whole name-to-ordinal
map: adding a charm costs one line there, and moving one that has already shipped fails the build.

`SetActiveSlot` flushes the slot on every scene entry, so this file is on a per-room write path.
`ShadeSaveSlotRepository` keeps the JSON it last wrote per slot and skips a write that would change
nothing.

## For contributors

Charm effects are declared once, in `Shade/ShadeCharmInventory.Definitions.cs`, as a
`ShadeCharmDefinition` carrying:

- **stat modifiers** — folded into the derived-stat calculation against `ShadeCharmStatBaseline`;
- **ability toggles** — flags such as Sharp Shadow's dash hitbox or Baldur Shell;
- **hooks** — callbacks for charms whose behaviour is conditional (Fury of the Fallen sets a
  conditional nail-damage multiplier as health changes, for instance).

**`OnApplied` runs at every door, not once per equip.** The loadout is rebuilt from baseline on
every charm change *and* every scene change, and the companion is respawned on every scene change
too — see the lifetime section of [[Architecture Overview]]. Stat modifiers and idempotent flag
sets are safe because the reset zeroes them first. Anything one-off is not, and this has cost three
bugs: Fragile Heart healed the companion in full at every door, and Hiveblood and Kingsoul each
restarted their timer there — Hiveblood's `OnApplied` also cleared its "a mask is owed" flag, so
taking damage and leaving the room *cancelled* the regeneration instead of delaying it. State that
must survive belongs on `ShadeCharmInventory` (as Hiveblood's timer does) or must be derived from a
value that already accounts for the charm, as `ResolveMaxHpFill` reads the restored maximum.

The summoning charms go through `Shade/ShadeCharmSummons.cs`, which keys what it spawns per
controller so two companions wearing the same charm each keep their own. Weaversong, Glowing Womb
and Dreamshield share `LegacyHelper.ShadeCharmMinion.cs` — orbit, chase and contact damage, with
flags for the differences. Grimmchild has its own file, `LegacyHelper.ShadeCharmGrimmchild.cs`,
because it flies, aims and shoots rather than orbiting. Defender's Crest, Thorns of Agony and Spore
Shroom share `SpawnCharmDamageBurst`, differing only in radius, damage and trigger.

Charm art is borrowed from the Knight asset bundle through `Shade/Knight/KnightEffects.cs`, which
is the only place that should be instantiating a bundled prefab: it strips what would act rather
than draw, and switches the art back on — bundled effect objects ship with their renderers *and*
their animators disabled, so one spawned by hand parents and positions perfectly and draws nothing.
`Tools/BundleInspect.py` answers what is actually in a prefab before its name is written into code;
several of them are not what they sound like.

Adding a modifier means extending these classes rather than special-casing it at the point of
use, so stat calculations stay consistent. `Tests/ShadeCharmInventoryTests.cs`,
`ShadeCharmLoadoutTests.cs` and `ShadeCharmPlacementDatabaseTests.cs` cover the maths, the
loadout and the placement data.
