# Bug report system

The player-facing side is on [[Reporting a Bug]]. This page is the implementation.

Everything lives in `Diagnostics/`. Everything except the MonoBehaviour is plain managed code and
is covered by `Tests/BugReportTests.cs`.

## The parts

| Type | Role |
| --- | --- |
| `BugReportLogRing` | Fixed-size ring buffer of captured log lines |
| `BugReportLogCollector` | Taps the **whole BepInEx listener chain**, so the ring holds every source, not just this mod — the line that explains a Shade bug is often the game's own |
| `BugReportFlightRecorder` | Samples Hornet/Shade state on an interval into a rolling window |
| `BugReportStateCollector` | Reads the point-in-time snapshot at capture |
| `BugReportState` | The snapshot model |
| `BugReportImage` | Screenshot capture and downscaling |
| `BugReportStore` | Renders and writes the report folder |
| `BugReportSystem` | The `DontDestroyOnLoad` MonoBehaviour that drives all of it and hosts the IMGUI overlay |

## Capture sequence

1. Hotkey pressed (`bugReportHotkey`, default `F8`).
2. **Screenshot is taken of the frame before the overlay drew** — this is the whole point of the
   ordering, so the bug is in the picture rather than the report panel.
3. Game freezes and the IMGUI overlay takes the keyboard: `Time.timeScale` to zero,
   `InputHandler.StopAcceptingInput`, InControl disabled and the `EventSystem` disabled. All four,
   because the first two are not enough on their own — `acceptingInput` only gates InputHandler's
   gameplay branch, so with just those a report typed while paused changed settings under the
   cursor, and one typed in play queued moves for Hornet to act out on submit. Every one of them is
   a plain on/off switch, restored to what it was on close.
4. State snapshot is collected.
5. On `Ctrl+Enter`, the typed message, the snapshot, the log ring, the flight window and the
   screenshot are written to a new folder.

## Report contents

```
BepInEx/config/LegacyoftheAbyss/bug_reports/<yyyyMMdd>-<HHmmss>-<slug>/
├── report.md       human summary — read this first
├── state.json      full snapshot: mod config + every loaded BepInEx plugin
├── log.txt         the whole captured ring, all sources
├── flight.csv      rolling samples; t_rel is seconds relative to the capture
├── events.csv      discrete events; what happened, and to what
└── screenshot.png
```

`flight.csv`'s `realtime` column lines up with the `t=` column in `log.txt` and with
`events.csv`, so all three can be read side by side.

### Snapshot rows that are not live state

`report.md`'s **Where** table also carries decisions the mod made long before the hotkey was
pressed. `Menu slider template` is the first: which of the game's rows the settings menu read its
slider look from, and which sprites it got.

That one is in the snapshot rather than the log for a specific reason. The menu is built within a
couple of seconds of launch and the log ring only keeps the last few hundred lines, so by the time
anyone presses F8 to report that the sliders look wrong, the line saying where they came from is
long gone. Two round trips were spent guessing at it before it moved here.

The general rule: **if a decision explains a class of bug and is made far from when the bug is
noticed, put it in the snapshot, not the log.**

### `flight.csv` versus `events.csv`

They answer different questions and neither substitutes for the other.

`flight.csv` samples **state** on a timer: where everything was, how much health it had, which
flags were set. It is what turns "it ended up here" into "it was doing this, then this".

`events.csv` records **things that happened**, at the frame they happened on. This exists
because state sampling cannot name a cause. A boss attack that dragged Hornet across an arena
was diagnosed twice from flight rows alone and twice wrongly: cause and effect landed inside a
single sampling interval, and the object responsible never appeared in any artefact. Sampling
faster would not have helped. Only recording the events themselves did.

Event recording is deliberately independent of the `log*` settings. Those govern console noise
during play; a filed report needs this history whether or not logging happened to be on, and in
practice it never is.

### Event categories

| Category | Meaning |
| --- | --- |
| `hero-moved` | Hornet moved further than she can travel under her own power. Names the before/after positions. |
| `hero-health` / `shade-health` | A mask gained or lost. The plain answer to "was anything actually damaged?". |
| `hero-damage` | Something asked to damage Hornet, via `HeroBox.CheckForDamage`. Includes zero-damage probes. |
| `shade-damage` | A damage decision about the Shade, with the source collider and its layer. |
| `shade-proxy-entered` | A trigger the Shade's aggro proxy walked into, with layer, tag, and whether the collider *itself* carries an FSM or a `DamageHero`. |
| `shade-contact-refused` | A collider carrying a `DamageHero` that the companion's body-contact test turned away. Names both layers and, measured separately with `Collider2D.Distance`, whether the two really overlapped — `IsTouching` consults the layer collision matrix and the body sits on **Default**, so `overlapped=True` here is the matrix refusing a hit that landed. |
| `hornet-spared` | A boss attack refused on Hornet's behalf because she was not standing in it. Names the gate, the occupancy reading, the hitbox that produced it, and what the Shade was given. |

Repeated identical events collapse into one row carrying a count and a duration, so a per-frame
emitter costs one slot rather than several hundred. Before that, a single boss attack flushed
twenty-four of a thirty-second window out of the ring.

### Adding an emitter

`BugReportSystem.RecordEvent(category, summary, detail)` from anywhere; it is a no-op when the
reporter is not running and never throws into its caller. Two rules, both learned the hard way:

- **Record the decision, not just the action.** Code that intercepts something must say so when
  it declines, and why. A category that never appears is ambiguous between "the code never ran",
  "it ran and chose not to act" and "the situation never arose" — and telling those apart has
  cost more round trips on this project than anything else.
- **Record the discriminator, not the verdict.** "Shade inside" is not enough;
  "Shade inside [shade:hero damager]" names the collider consulted and lets a wrong reading be
  recognised as wrong. An early version reported "has a DamageHero" using
  `GetComponentInParent`, which is true of every collider on a boss, and made an attack hitbox
  indistinguishable from a harmless detection range.

`index.md` in the reports folder is the open/fixed ledger — `- [ ]` open, `- [x]` fixed.

## `IsCapturingText` — the keyboard-ownership flag

`BugReportSystem.IsCapturingText` is the mod-wide "the overlay owns the keyboard" flag.

> **Anything that polls keys directly must respect it.** `LegacyHelper.Update` and
> `ShadeInput.ShouldSuppressOption` already do. A new key handler that ignores it will fire on
> every matching letter typed into a report.

It covers the mod's own handlers. The *game's* input is stopped separately, by the four switches in
the capture sequence above — this flag cannot help there, because nothing in Silksong reads it.

## Automatic exception reports

`bugReportAutoCaptureExceptions` files a report when mod code throws, with no typing involved.
Reports are deduplicated by exception message plus first stack frame and capped per session
(`bugReportAutoCaptureLimit`, default 5), so one throw inside `Update` cannot write a report per
frame.

Auto-filed reports carry `**Trigger:** auto-exception` and no human message — their `## Exception`
block is the whole story.

## Triage

The `/bug-triage` slash command (`.claude/commands/bug-triage.md`) lists open reports, works one,
or closes it out. Closing a report edits only two things: the checkbox in `index.md` and the
`- **Status:**` line in `report.md`. The folder stays in place — a closed report is the record of
why a change was made.

## Configuration

Every knob is listed under "Bug reporting" in [[Configuration Reference]]. All of them are read
once when the reporter installs, so a change needs a restart.
