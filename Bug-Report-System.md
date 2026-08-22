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
3. Game freezes; the IMGUI overlay takes the keyboard.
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
└── screenshot.png
```

`flight.csv`'s `realtime` column lines up with the `t=` column in `log.txt`, so the two can be
read side by side.

`index.md` in the reports folder is the open/fixed ledger — `- [ ]` open, `- [x]` fixed.

## `IsCapturingText` — the keyboard-ownership flag

`BugReportSystem.IsCapturingText` is the mod-wide "the overlay owns the keyboard" flag.

> **Anything that polls keys directly must respect it.** `LegacyHelper.Update` and
> `ShadeInput.ShouldSuppressOption` already do. A new key handler that ignores it will fire on
> every matching letter typed into a report.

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
