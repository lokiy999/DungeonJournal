# DungeonJournal

WoW 1.12.1 (Vanilla) addon, plain Lua 5.0 + Blizzard FrameXML, no build step.
See [AGENTS.md](AGENTS.md) for the full architecture reference (data model,
patterns, known issues) — this file is just quick orientation.

## Scope

Content is purely mechanics: what a boss/mob does (abilities, damage
school, resistances/stats, tauntability, timers) — not strategy, lore, or
raid-lead commentary. `lines` describe what an ability does, not how to
play around it beyond a short factual note (e.g. "move out of it" on a
ground-effect ability is mechanical; "assign your best healer to Blue"
is strategy and doesn't belong). Trash separators exist to group packs
that mechanically pull together, not to carry pull-order/CC-assignment
advice.

## Key files

- `DungeonJournal.lua` — config, `BOSS_FLAGS`, UI construction, rebuild functions.
  `RAIDS` is `DungeonJournal_Raids`, built up by the files in `Raids/`.
- `Raids/*.lua` — one file per raid (`MC.lua`, `BWL.lua`, `ZG.lua`, `SM.lua`,
  `LBRS.lua`, `UBRS.lua`, plus `Onyxia.lua`, `WorldBosses.lua`,
  `EmeraldDragons.lua`),
  each `table.insert`-ing its raid table into the shared `DungeonJournal_Raids`
  global. Loaded via the `.toc` before `DungeonJournal.lua`.
- `DungeonJournal.toc` — addon manifest (interface version, file/asset list).
- `Icons/*.blp` — portrait textures actually loaded in-game.
- `SPELL_DATA_WORKFLOW.md` + `tools/*.py` — how ability numbers are filled from the
  client's Spell.csv (external reader folder), with every file path and step.
- Docs: `HISTORY.md` (real changes + a short "Still open"), `MINOR.md` (minor changes), `docs/TODO.md`
  (open items in detail), `docs/TODO_DONE.md` (notes from every data pass up to 2026-12-09),
  `SPELLID_OPEN.md` (abilities without a spellId).
- `Spell.xlsx`, `mob_abilities_summary.txt`, `V+ Lists.xlsx`, `Tips_Tricks*.docx` — research-only
  reference files, not loaded by the addon. The raw `WoWCombatLog.txt` (4.2 GB) now lives in
  `C:\Users\Leon_\Documents\WoW Website Project\logs\WoWCombatLog 2026-08-09.txt`.
- This repo lives in `C:\Users\Leon_\Documents\WoW Website Project\projects\DungeonJournal` (moved 2026-10-22);
  that folder's `CLAUDE.md` / `MAP.md` explain how it ties into the website.

## Build / test

No build, lint, or test tooling. Validate by:

```bash
luac -p DungeonJournal.lua   # syntax check, if a Lua 5.1-ish binary is available
```

Otherwise: copy into a client's `Interface\AddOns\`, `/reload`, run `/clicky`,
and manually exercise the tree, both nav tabs, and scrolling.

**Always verify brace balance after editing a raid file** (each `Raids/*.lua`
is one big table literal, so a missing `}` breaks the addon silently at load):

```bash
grep -o '{' Raids/MC.lua | wc -l
grep -o '}' Raids/MC.lua | wc -l
```

Balanced braces aren't enough: a field added after a line with no trailing comma
(e.g. a separator's last `name = "..."`) also breaks loading. Run the field checker
on every raid file too (no Lua is installed on the PC or the server):

```bash
python tools/check_fields.py Raids/*.lua
```

## Conventions from this project

- Trash packs mirror the boss data shape exactly (icon/flags/stats/abilities)
  so the Trash view reuses the boss panel's rendering code.
- Trash separators group packs that always spawn/pull together; click to
  collapse/expand. Packs under a separator get `grouped = true` for extra
  tree indent. See AGENTS.md's "Data model" section for the full syntax.
- Ability `lines` use `X damage` / `X seconds` / `X%` placeholders where the
  real numbers aren't known yet — fill in from testing, don't guess numbers.
- New icon/flag types go in `BOSS_FLAGS` + `ICON_ExplainationS` (the legend);
  no other code changes needed.
- Always state at the end of a task which data is real (from the reference
  files) vs. guessed/placeholder.
- Never prepend `cd "<this repo>" &&` to git commands — the working directory
  is already this repo, and the prefix breaks the `Bash(git commit:*)` /
  `Bash(git add:*)` auto-allow rules in `.claude/settings.json` (they match
  on the start of the command string).
- **Don't commit UI/behavior changes until the user has manually tested them
  in-game.** Since there's no automated test suite (see Build/test above),
  a syntax check and brace-balance pass are not proof a feature actually
  works — several "fixes" have landed, been pushed, and then turned out
  broken or ineffective once tried in-game. After making a change, stop and
  let the user test with `/reload` before running `git commit`/`git push`,
  even if they haven't explicitly asked to hold off that time.
- **Never add a "Dazed" ability entry to any boss/trash mob, even if a
  combat log shows it.** It's the universal "hit while fleeing"
  movement-speed effect (spell 1604) applied by nearly every melee mob,
  not a real, distinguishing ability — it was already stripped out
  everywhere (2026-08-23) as pure noise. Only add it back if explicitly
  told to.
- **Never add a "Shield Toss Return" ability entry either.** It's a
  generic warrior-class visual/return-flight effect tied to Shield Toss,
  not a real mob-specific ability — also stripped out everywhere
  (2026-08-23). Only add it back if explicitly told to.
- **Scripted/internal effects can be removed, not just left as `X`.**
  Abilities whose only content is a scripted Dummy / Script Effect with no
  player-facing mechanic (e.g. "Hate to 50%", "Hate to Zero", "Sap Visual")
  have nothing to fill in from Spell.csv. When the workflow leaves one as
  an unresolvable `X`, delete the entry instead of keeping a "no ability
  description" placeholder. Keep it only if it has a real, describable
  effect (e.g. "Disturb Rookery Egg" activates an egg).
- **Always write "weapon damage", never "normal damage".** The client's
  tooltips say "normal damage plus N" for weapon-damage effects (the mob's
  regular swing plus a flat bonus). Write it as "weapon damage plus N" in
  every ability line, including new ones filled from Spell.csv tooltips.
- **The spell data file (Spell.csv) wins over everything else.** When an
  existing line disagrees with the data (hand-written numbers, older
  Spell.xlsx values, remembered or observed figures), change the line to
  match Spell.csv - don't leave it and flag it. Keep a `-- CHANGED` comment
  with the spell ID and the old value.

**Change log (Lokiy, 2026-10-28):** real changes (code) go in `HISTORY.md` (a numbered section); minor ones (hotfixes, data added /
removed, wording, settings, rebuilds: no code change) are one dated line in `MINOR.md`. After either, run
`python tools/changelog.py` in the hub (`C:\Users\Leon_\Documents\WoW Website Project`) and commit + push the hub: its `CHANGELOG.md` and
`CHANGELOG_MINOR.md` show every project's changes together.
