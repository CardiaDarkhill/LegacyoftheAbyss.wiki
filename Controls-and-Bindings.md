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

### Two Controllers — Shade layout

Left stick to move, right bumper to cast, face buttons for the three nail directions and focus,
left stick click to teleport, right trigger to sprint, right stick click for assist mode.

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
