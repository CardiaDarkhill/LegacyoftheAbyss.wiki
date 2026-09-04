# Legacy of the Abyss

**Legacy of the Abyss** is a full co-op experience for *Hollow Knight: Silksong*. One player
controls Hornet (controller by default) while the other controls **the Shade** (mouse and
keyboard by default) — a second playable character with its own flight-based moveset, spells,
charms, HUD and save data.

Playing alone? The Shade can drive itself instead — it fights, dodges, heals and takes orders on
where to stand. See [[Playing the Shade]].

- **Thunderstore:** <https://thunderstore.io/c/hollow-knight-silksong/p/CardiaDarkhill/LegacyoftheAbyss/>
- **Nexus Mods:** https://www.nexusmods.com/hollowknightsilksong/mods/166?tab=description
- **Source:** <https://github.com/CardiaDarkhill/LegacyoftheAbyss>

Requires [BepInExPack for Silksong](https://thunderstore.io/c/hollow-knight-silksong/p/silksong_modding/BepInExPack_Silksong/).

---

## For players

| Page | What's on it |
| --- | --- |
| [[Installation]] | Mod manager and manual installs, requirements, and why the two packages differ |
| [[Playing the Shade]] | The full moveset — flight, nail, spells, healing, revives, pogo, assist mode, and letting it play itself |
| [[Controls and Bindings]] | Default bindings, the four control presets, controller device selection |
| [[Shade Charms]] | The charm roster, notches, and how charms are found in the world |
| [[Characters]] | Choosing the Shade or the Knight, switching skins, and adding your own |
| [[Configuration Reference]] | Every field in `config.json`, what it does and when it is read |
| [[Reporting a Bug]] | The F8 in-game reporter and what it captures |
| [[FAQ]] | Difficulty, progression skips, art, redistribution, AI use |

## For contributors

| Page | What's on it |
| --- | --- |
| [[Developer Setup]] | Toolchain, the repo-inside-`BepInEx/plugins` layout, and the build-output redirection |
| [[Building and Testing]] | Build commands, every MSBuild deploy target, and the test suite |
| [[Architecture Overview]] | How the mod is put together — plugin entry point, Shade controller, data layer, UI |
| [[Code Map]] | Which partial-class file holds which behaviour |
| [[Asset and Data Paths]] | `ModPaths`, repo `Assets/` vs. live `Assets/`, logs, and save-slot data |
| [[Bug Report System]] | Internals of `Diagnostics/` — the log ring, flight recorder, state collector, store |
| [[Publishing a Release]] | The one-click publish workflow, secrets setup, and the packaging traps it avoids |
| [[Roadmap]] | Planned features, known bugs, and feasibility notes |
| [[Contributing]] | Conventions and the pre-submit checklist |

---

## Where things live

Two files remain in the repository and are the intended entry points from the code side:

- **`README.md`** — the short project introduction and links here.
- **`CLAUDE.md`** — the working brief for coding agents: repository layout, build/deploy rules,
  and the constraints that must not be broken. It links into this wiki for anything longer.

`REFACTOR_NOTES.md`, `ROADMAP.md` and `PUBLISHING.md` have been retired; their content lives on
[[Code Map]], [[Roadmap]] and [[Publishing a Release]] respectively. `CHANGELOG.md` stays in the
repo — it is the per-release record and ships with the package.

Player-facing release notes are the `CHANGELOG.md` in the repo; the text shipped on the
Thunderstore listing is `BuildTemplates/Thunderstore/README.md`.
