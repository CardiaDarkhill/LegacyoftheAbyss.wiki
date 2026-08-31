# Playing the Shade

One player controls Hornet (controller by default), the other controls **the Shade** (mouse and
keyboard by default). The Shade is not a second Hornet — it behaves completely differently, and
is built around flight rather than platforming.

## Moveset

- **Flight.** The Shade flies freely. It has no gravity by default and does not need ground.
- **Dash and sprint.** Both unlock at the same time as Hornet's equivalents, so the Shade can
  keep up with her.
- **Nail.** The Shade attacks with its nail, and that damage scales with Hornet's needle
  upgrades. Sideslash, upslash and downslash have **their own separate hotkeys**, because a
  flying character cannot comfortably use the standard one-button directional-slash setup.
- **Spells.** The Shade casts the iconic spells from the first game. Each of Hornet's six silk
  spells grants or upgrades one: the first three unlock Vengeful Spirit, Howling Wraiths and
  Desolate Dive, and the remaining three upgrade them to their abyss variants (Shade Soul,
  Abyss Shriek, Descending Dark).
- **SOUL.** The Shade carries 99 SOUL, and up to three **Soul Vessels** behind that — one for
  every two increases to Hornet's silk maximum, 33 SOUL each. Nothing is spent out of a vessel:
  they refill the meter a second after it has room, so they read as three casts in a row rather
  than as one long bar. The nail fills them more slowly than it fills the meter.
- **Healing.** The Shade heals with Focus, and also heals when Hornet uses Bind nearby.
- **Revival.** The Shade has half as many masks as Hornet by default, rounded up — the
  **Shade Masks** setting on the Difficulty screen moves that share. When it dies, Hornet can
  revive it by using Bind close to where the inactive Shade is.
- **Teleport.** The Shade can teleport back to Hornet if it gets stuck. This matters because the
  Shade is pulled toward Hornet when it drifts too far from her (the "leash").
- **Assist mode.** A Mario-style assist mode makes the Shade immune to damage. It is a switch on
  the **Difficulty** screen; it still fights and still heals, it simply cannot be killed.

## Letting the Shade play itself

Turn on **Shade AI** on its own pause-menu screen and the Shade fights on its own. It picks
targets, closes on them, attacks, casts only where a spell would hit a boss or several enemies at
once, steps out of attacks and hazards, and stops to heal when it or Hornet is running low.

It is **not** invincible while it does this. It fights on the same terms you do and can be killed,
so you will need to revive it — turn assist mode on yourself if you would rather it could not die.

With nothing to fight it keeps station just behind and above Hornet, and drops ahead of and below
her the moment she leaves the ground, close enough to pogo off over a gap.

You can tell it where to stand with **middle mouse** or **left stick click**. See
[[Controls and Bindings]] for how the reticle works, and note that the Shade's own controls are
locked out while the AI drives — Hornet gets both input devices back instead.

Everything about how it behaves is on the **Shade AI** screen, with the finer settings on
**Advanced AI Options** under it.

## Pogo and progression

Hornet can pogo off the Shade. This makes a large number of sequence skips possible, and
**nothing in the mod balances for that or protects your story progression**. Using the Shade to
reach places the game does not expect you to reach is entirely allowed — at your own risk.

## Starting a new game

Starting a new game asks three questions first:

- **Reset Shade Progress** — whether to clear that save slot's charms and charm notches. Offered
  only when the slot has some; a slot with nothing on it is not asked about.
- **Difficulty** — one of the four presets below.
- **Character** — the Shade or the Knight. See [[Characters]]; the Knight may struggle with some
  platforming sections.

Backing out returns to the save slots and changes nothing. All three can still be changed later
from the pause menu, apart from the reset, which only makes sense at the start of a run.

## Difficulty

The **Difficulty** screen leads with four presets. Pick one and every other setting on the screen
follows; nudge any of them afterwards and the preset reads **Custom**.

| Preset | What it is |
| --- | --- |
| **Easy** | Silksong as it ships, with the Shade helping. Nothing is weakened to pay for it, so fights resolve faster than they were built to. |
| **Normal** | Hornet and the Shade both deal 20% less damage and Hornet's Bind heals one mask less on each of them, aiming to keep the vanilla difficulty curve with a second fighter on the field. |
| **Hard** | Needle and nail fall to 60%, the Shade carries fewer masks and its Focus no longer reaches Hornet. Demands sharper combat than vanilla Silksong, not just a longer fight. |
| **Abyss** | Entirely unfair, and meant to be. Half damage from needle and nail, a Shade on a single mask, and a Bind that returns Hornet one. The Shade can still heal you both and can still be revived — on one mask it has little healing of its own to do, so it becomes Hornet's healer rather than a liability. |

Underneath, everything is adjustable by hand:

- **Damage** — four multipliers, 20%–200% each: Hornet's needle and her silk skills, the Shade's
  nail and its spells. Melee and casts scale separately so a preset can weaken one without the other.
- **Healing** — how many masks each Bind and each Focus restores, on each character. Setting
  **Hornet Focus** to zero stops the Shade healing her at all. **Full Masks Focus** lets the Shade
  channel Focus while undamaged, so it can spend SOUL purely to heal her.
- **Shade Masks** — the Shade's mask count as a share of Hornet's, in tenths, rounded up. The
  lowest step is **Always 1** rather than 10%, because a tenth of Hornet is one mask for most of a
  run and stops being one exactly when the run is hardest.

Left and right adjust a slider; the shoulder buttons move between the Damage and Healing columns.
See [[Configuration Reference]] for the underlying values.

Difficulty belongs to the **save file**, not to the install, so two people sharing a copy can play
two files at two difficulties. A file saved before this keeps whatever difficulty it was being
played at until its Difficulty screen is next touched.

## Enemies and the Shade

Alerted enemies can chase, face and shoot at the Shade instead of Hornet when it is the nearer
and better target. This is on by default (`shadeEnemyTargetingEnabled`).

It is not yet universal — some enemies still ignore the Shade entirely, particularly those whose
AI is hand-written rather than FSM-driven. See the "Known bugs" section of [[Roadmap]] for what
is covered and what is not.

## Charms, skins and controls

- [[Shade Charms]] — the Shade has its own charm inventory, notches and overcharming.
- [[Characters]] — playing as the Knight instead, and alternate Shade appearances.
- [[Controls and Bindings]] — default bindings and the four control presets.

## Where the Shade's progress is saved

Separately from Hornet's, in `BepInEx/config/LegacyoftheAbyss/`, keyed per save slot. It survives
mod updates and reinstalls. See [[Asset and Data Paths]].
