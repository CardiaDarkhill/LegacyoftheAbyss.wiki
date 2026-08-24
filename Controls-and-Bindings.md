# Controls and bindings

Everything here is rebindable from **Pause menu → Legacy of the Abyss → Controls**. Each Shade action
has a **primary** and a **secondary** binding, and either can be a keyboard key or a controller
control.

## Default bindings (Shade)

The default assumes Hornet is on a controller and the Shade is on mouse and keyboard.

| Action | Primary | Secondary |
| --- | --- | --- |
| Move left | `A` | — |
| Move right | `D` | — |
| Move up | `W` | — |
| Move down | `S` | — |
| Cast spell | `Space` | — |
| Nail (sideslash) | `J` | Left mouse button |
| Nail up | `E` | — |
| Nail down | `Q` | — |
| Teleport to Hornet | `K` | — |
| Focus (heal) | `H` | — |
| Sprint | `Left Shift` | — |
| Toggle assist mode | `0` | — |
| Shade AI | `9` | — |
| Command Shade | Middle mouse | Left stick click (first pad) |

Up, down and side slashes each get their own key rather than being derived from a movement
direction — a flying character cannot reliably express "slash downward" by holding down.

## Presets

The Controls screen offers four one-click presets. Each sets both the Shade's bindings **and**
Hornet's input mode.

| Preset | Shade | Hornet |
| --- | --- | --- |
| **Default** | The keyboard layout above | Controller; Hornet's keyboard hotkeys stay disabled |
| **Two Controllers** | Second controller, dedicated buttons | First controller |
| **Keyboard Only** | Numeric keypad | Left side of the keyboard; controllers disabled |
| **Shade Controller** | First controller | Left side of the keyboard; controller disabled |

### Keyboard Only — Shade layout

| Action | Primary | Secondary |
| --- | --- | --- |
| Move | Arrow keys | — |
| Cast spell | `Keypad 1` | — |
| Nail | `Keypad 2` | `Right Shift` |
| Nail up | `Keypad 8` | — |
| Nail down | `Keypad 5` | — |
| Teleport | `Keypad 3` | — |
| Focus | `Keypad Enter` | — |
| Sprint | `Keypad 0` | — |
| Assist mode | `Keypad 9` | — |
| Shade AI | `Keypad 7` | — |
| Command Shade | Middle mouse | — |

### Two Controllers — Shade layout

Left stick to move, right bumper to cast, face buttons for the three nail directions and focus,
left stick click to teleport, right trigger to sprint, right stick click for assist mode.

## Commanding an AI Shade

Two of the bindings above control the *AI* rather than the Shade, so they keep working when
everything else is locked out.

**Shade AI** toggles the driver on and off.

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

The Shade's own gameplay bindings — movement, nail, spells, focus, teleport, sprint and assist mode
— **do nothing** while the AI drives it. There is no second player to take over from, and since
`shadeAiVanillaControls` gives Hornet both devices back, those bindings would otherwise share a pad
with hers and move them both at once.

Still live: **Shade AI**, **Command Shade**, the debug bindings, and the Shade's charm-menu
navigation (the lockout stands down whenever a Shade menu is open).

To drive the Shade by hand again, switch the AI off.

## Controller device selection

`shadeInput.controllerDeviceIndex` picks which physical pad the Shade reads:

| Value | Meaning |
| --- | --- |
| `-1` | No controller — the Shade is keyboard/mouse only |
| `0` | First controller (used by the **Shade Controller** preset) |
| `1` | Second controller (used by the **Two Controllers** preset) |

`shadeInput.controllerDeadzone` (default `0.25`, clamped to `0.01`–`1.0`) is the stick deadzone
applied to the Shade's analogue inputs.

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
