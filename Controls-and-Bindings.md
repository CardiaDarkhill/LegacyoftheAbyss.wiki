# Controls and bindings

Everything here is rebindable from **Pause menu → Legacy of the Abyss → Controls**. Each Shade action
has a **primary** and a **secondary** binding, and either can be a keyboard key or a controller
control.

## Default bindings (companion)

**Hollow Knight's own keyboard layout**, action for action, so a player arriving from that game
already knows the controls. It assumes Hornet is on a controller and the companion has the keyboard
to itself — which is what Assign Devices arranges: putting Hornet on a pad clears her keyboard
bindings, so nothing is left on these keys to collide with.

| Action | Hollow Knight's row | Primary | Secondary |
| --- | --- | --- | --- |
| Move | Up / Down / Left / Right | Arrow keys | — |
| Nail (sideslash) | Attack | `X` | — |
| Nail down — **and Jump, for the Knight** | Jump | `Z` | — |
| Nail up | *(Super Dash)* | `S` | — |
| Focus (heal) | Focus / Cast | `A` | — |
| Cast spell | Quick Cast | `F` | — |
| Sprint / Dash | Dash | `C` | — |
| Teleport to Hornet | *(Dream Nail)* | `D` | — |
| Swap character | — | `V` | Right stick click |
| Command Shade | — | Middle mouse | Left stick click (first pad) |

Up, down and side slashes each get their own key rather than being derived from a movement
direction — a flying character cannot reliably express "slash downward" by holding down.

The three actions Hollow Knight has no row for take the keys its unimplemented rows leave free under
the same resting hand: teleport on Dream Nail's `D`, nail up on Super Dash's `S`, and character swap
on `V` beside the dash key.

**Jump and nail down are one binding**, not two. The Knight has no down slash of its own — it aims
with the movement keys — so the slot does double duty, and the Shade has nothing to jump with.
**Sprint** likewise doubles as the Knight's dash, which is why it is labelled "Sprint / Dash".

Assist mode and the Shade AI switch used to be bindable here as well. Neither is any more: assist
mode is a row on the **Difficulty** screen and the AI has its own screen, so there is nothing left
to mis-hit mid-fight. An older `config.json` listing those two bindings still loads; they are simply
ignored.

## Assign Devices

The one-click presets are gone. They wrote a whole layout for both players at once — which pad,
which buttons, and whether Hornet kept her keyboard — from a time when there was no way to say who
was holding what. **Assign Devices** asks that directly instead: each player presses a button on the
device they are holding, and a preset could only ever disagree with the answer.

What it does with the answer depends on whether a player changed *kind* of device:

- **Staying on the same kind** — every button already chosen is kept, and only the pad each binding
  names is moved. Moving between two controllers does not cost you your remapping.
- **Crossing between keyboard and controller** — that device's whole layout is applied instead. The
  two share no controls, so there is no button on a pad a rebound key could be carried across to.

Putting the companion on the keyboard gives it the default layout above; putting Hornet on a pad
clears her keyboard bindings so the board is the companion's alone.

### Controller — companion layout

Left stick to move, right bumper to cast, face buttons for the three nail directions and focus,
left stick click to teleport, right trigger to sprint, right stick click to swap character. Jump is
the nail-down face button, the same double duty the keyboard layout gives `Z`.

## Commanding an AI Shade

One of the bindings above controls the *AI* rather than the Shade, so it keeps working when
everything else is locked out.

**Command Shade** tells an AI-driven Shade where to stand. One button does all of it:

| You do | The Shade does |
| --- | --- |
| Tap it twice | Holds the spot it is already standing on |
| Tap, aim, tap | Goes to where you pointed and holds there |
| Tap again while it holds | Drops the order and goes back to fighting |

The reticle opens on the Shade itself, which is why confirming without aiming means "stay here".
Aim it with the **mouse** or the **right stick** — right rather than left, because the left stick is
Hornet's movement and aiming should not cost you the ability to walk. Left stick *click* opens it
because right stick click is already Hornet's taunt.

An order also ends on its own when the leash pulls the Shade off the spot. While Hornet is in the
air the leash is widened and the order held, so a Shade moved out of the way for a jump is not
recalled halfway across a platforming section.

## When the AI is driving

The Shade's own gameplay bindings — movement, nail, spells, focus, teleport and sprint — **do
nothing** while the AI drives it. There is no second player to take over from, and since
`shadeAiVanillaControls` gives Hornet both devices back, those bindings would otherwise share a pad
with hers and move them both at once.

Still live: **Command Shade**, the debug bindings, and the Shade's charm-menu navigation (the
lockout stands down whenever a Shade menu is open).

To drive the Shade by hand again, switch the AI off on the **Shade AI** screen.

## Who owns a pad, and when

The Shade player's controller is kept away from Hornet during ordinary play, and deliberately handed
back during menus and scene loads — that is how the Shade player pauses, opens the inventory and
works the charm pane.

That hand-back is why the active device has to be managed rather than left alone. InControl gives a
`PlayerActionSet` exactly one device, chosen as whichever was most recently used, and it stays there
while a button is held. A Shade player holding anything across a room transition or the quick map
would therefore leave their pad as the active device once ordinary play resumed — and since that
pad is then blocked from driving Hornet, she had no input at all until they let go. The active
device is now put back to the last one that was Hornet's rather than to whatever it happened to be a
frame earlier.

> It is put back to a device of *hers*, never to nothing. Forcing the active device to null on a
> gameplay frame takes Hornet's own controller with it — an earlier attempt at this did exactly
> that, and it is why the restore stands down rather than clearing when there is nothing to restore.

## How a binding is named on screen

Mouse buttons are shown as **LMB**, **RMB** and **MMB** rather than by Unity's zero-based enum
names, which called the left button "Mouse 0".

The charm menu's equip prompt is a special case: it names *every* way the charm under the cursor can
be equipped right now — the Shade's own binding and Hornet's confirm button, e.g. `J / LMB / (A)` —
with controller entries listed only while a controller is attached. It cannot follow the
last-used device the way a single-player prompt would, because both players can work that pane and
the device that moved the cursor is not necessarily the one about to press equip. The same reasoning
governs the shoulder-button glyphs on the Difficulty screen: they show the pad's art whenever a pad
is plugged in, rather than whichever device was touched last.

## Controller device selection

`shadeInput.controllerDeviceIndex` picks which physical pad the Shade reads:

| Value | Meaning |
| --- | --- |
| `-1` | No controller — the Shade is keyboard/mouse only |
| `0` | First controller (used by the **Shade Controller** preset) |
| `1` | Second controller (used by the **Two Controllers** preset) |

`shadeInput.controllerDeadzone` (default `0.25`, clamped to `0.01`–`1.0`) is the stick deadzone
applied to the Shade's analogue inputs.

A Shade control bound to a controller answers to **that pad and no other**. A binding may name its
own device (rebinding records the pad it was pressed on) or leave it unset and follow
`controllerDeviceIndex`; either way, if that controller is not attached the control simply does
nothing. It deliberately does not fall back to whichever pad was last used — that would put the
Shade in the other player's hands.

The one deliberate exception is **Command Shade**, which is pinned to the first controller: ordering
the Shade about is Hornet's player's control rather than the Shade player's. Pause, the
inventory-open binds and quick map are also answerable from either pad, for the same reason — they
belong to whoever is sitting there, not to a character.

> **Rebinding on a pad.** Press the button on the controller that should own it. Unity also exposes
> pad buttons as device-agnostic `JoystickButton` keycodes, which fire on *every* attached
> controller; bindings are no longer captured or read that way, and any saved before this are
> cleared on load with a warning so they can be rebound.

## Hornet's input mode

Two config flags decide what Hornet responds to, and the presets set them for you:

- `hornetControllerEnabled` (default `true`)
- `hornetKeyboardEnabled` (default `false`)

**While the Shade AI is driving, both are treated as on** (`shadeAiVanillaControls`, default
`true`) and Hornet answers to keyboard and controller at once, as she does unmodded. The stored
preference is never overwritten — the split comes back exactly as it was the moment the AI is
switched off.

When a keyboard preset moves Hornet onto the keyboard, keys `1`–`5` are bound to the five
inventory panes (inventory, tools, quests, journal, map). The mod binds these itself rather than
relying on the game's own keyboard-layout restore, which does not reliably pick them up.

## Debug bindings

Five extra actions exist for development and are unbound by default, except one:

| Action | Default |
| --- | --- |
| Damage Shade | unbound |
| Heal Shade | unbound |
| Increase soul | unbound |
| Decrease soul | unbound |
| Reset soul | `\` (backslash) |

These only do anything when `debugKeysEnabled` is `true` in `config.json` — see
[[Configuration Reference]].

## When the keyboard belongs to something else

While the bug-report overlay is open (default `F8`), it owns the keyboard entirely and no
gameplay binding fires. See [[Reporting a Bug]].
