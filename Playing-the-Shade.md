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
- **Healing.** The Shade heals with Focus, and also heals when Hornet uses Bind nearby.
- **Revival.** The Shade has half as many masks as Hornet (rounded up). When it dies, Hornet can
  revive it by using Bind close to where the inactive Shade is.
- **Teleport.** The Shade can teleport back to Hornet if it gets stuck. This matters because the
  Shade is pulled toward Hornet when it drifts too far from her (the "leash").
- **Assist mode.** A toggleable Mario-style assist mode makes the Shade immune to damage.

## Letting the Shade play itself

Press **9** — or use the **Shade AI** pause-menu screen — and the Shade fights on its own. It picks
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

## Difficulty scaling

The pause-menu options can scale Hornet's and the Shade's damage anywhere between 20% and 200%,
and separately scale how much each of them heals themselves and each other. See the
`hornetDamageMultiplier`, `shadeDamageMultiplier`, `bindHornetHeal`, `bindShadeHeal`,
`focusHornetHeal` and `focusShadeHeal` entries in [[Configuration Reference]] for the underlying
values.

## Enemies and the Shade

Alerted enemies can chase, face and shoot at the Shade instead of Hornet when it is the nearer
and better target. This is on by default (`shadeEnemyTargetingEnabled`).

It is not yet universal — some enemies still ignore the Shade entirely, particularly those whose
AI is hand-written rather than FSM-driven. See the "Known bugs" section of [[Roadmap]] for what
is covered and what is not.

## Charms, skins and controls

- [[Shade Charms]] — the Shade has its own charm inventory, notches and overcharming.
- [[Skins]] — alternate Shade appearances, including your own.
- [[Controls and Bindings]] — default bindings and the four control presets.

## Where the Shade's progress is saved

Separately from Hornet's, in `BepInEx/config/LegacyoftheAbyss/`, keyed per save slot. It survives
mod updates and reinstalls. See [[Asset and Data Paths]].
