# Reporting a bug

**Press `F8` the moment you see something wrong.** The game freezes and a small panel asks what
happened.

- The **first line you type becomes the title**, everything after it is detail.
- `Ctrl+Enter` saves the report.
- `Esc` throws it away.

## What gets saved

Your description is the least of it. Each report is a folder containing:

| File | What it is |
| --- | --- |
| `report.md` | The human summary — your message, the scene, Hornet's and the Shade's state, and the tail of the log |
| `screenshot.png` | The frame as it looked **before** the panel appeared, so the bug is actually in the picture |
| `state.json` | Full snapshot: mod config, every loaded BepInEx plugin, all captured fields |
| `log.txt` | The whole captured log ring — every BepInEx source, not just this mod |
| `flight.csv` | Roughly thirty seconds of rolling samples leading up to the keypress |

The flight recorder is the part that matters most: by the time anyone reacts to a bug, the
interesting part has already happened.

## Where reports go

```
BepInEx/config/LegacyoftheAbyss/bug_reports/<yyyyMMdd>-<HHmmss>-<slug>/
```

Deliberately outside the installed mod, so reports survive a reinstall. **Nothing is uploaded
anywhere on its own** — the files sit on your disk until you choose to send them.

## Sending one in

Zip the report folder and attach it to a post in the mod's discussion section, or to a
[GitHub issue](https://github.com/CardiaDarkhill/LegacyoftheAbyss/issues). With the folder
attached there is generally nothing left to ask you about.

## Automatic reports

If mod code throws an exception, a report is filed automatically with the stack trace attached,
even when nothing visibly went wrong on screen. These are capped per session and deduplicated, so
a repeating error cannot fill your disk.

## Turning it off or moving the key

In `config.json`:

- `bugReportsEnabled` — turns the whole system off.
- `bugReportHotkey` — any Unity key name, e.g. `"F9"`.

Screenshot size, log length and the sampling window are configurable too — see
[[Configuration Reference]]. All of them are read at startup, so restart after editing.

---

*Maintainers: [[Bug Report System]] covers the internals, and the `/bug-triage` slash command
walks the report ledger.*
