# Minor changes — DungeonJournal

Hotfixes, data added / removed, wording, settings and rebuilds: anything that doesn't change code. Real changes go
in `HISTORY.md`. Collected with every other project's into the hub's `CHANGELOG_MINOR.md` (`tools/changelog.py`).

One line per change under its date (`## YYYY-MM-DD`), newest date at the bottom.

## 2026-10-28

- Nameless Hermit (ZG) gets npcId 25030, found by the Database chat in the ZG combat-log CSVs and the client's
  creature cache (sim MINOR 2026-10-28); off "Still open". Re-exported `dungeonjournal.json` to the server.

## 2026-12-09

- Docs: `TODO_Raid_Data.md` (log and open items mixed) split into `docs/TODO.md` (what's still open, rebuilt from
  the raid files: 99 abilities without a solid spellId, `X` in 10 ability lines, 119 trash `stats` blocks, untested
  data, portraits) and `docs/TODO_DONE.md` (the old notes, kept as written). HISTORY.md "Still open" rewritten to
  match: Lady Hederine (has data), the BWL wording pass (done) and MC's Double Attack / Fire Nova (filled) are off
  the list. References updated in CLAUDE.md, AGENTS.md, SPELL_DATA_WORKFLOW.md and raid-file comments;
  `raids/` -> `Raids/` in the docs (the folder's real name).
- docs/TODO.md: Brigitte's missing melee adds, the phase 2 horses and her charge interval (found while writing her
  tactics with Lokiy).
- SM Herod (Lokiy, in game): Bladestorm gets its yell, the pull-in of players further than ~10 yd on the cast
  (range unconfirmed) and its growing radius; Blades of Light does leave a bleed.
- SM Herod: Bladestorm 50% weapon damage confirmed and 2.7 sec cast added; Echo Clap radius 50 yards (was 30?). From Lokiy in game.
- SM Brother Michael (Lokiy, in game): Grip Break hits everyone within 5 yards; Thorned Roots notes the explosion is currently bugged.
- SM Vishas (Lokiy, in game): added his aura (near: -50% damage, can be healed; far: full damage, no healing); spellId and name open in docs/TODO.md.
- SM Doan (Lokiy, in game): Blink - he loses his threat after it.
- Three `X` lines settled from lokiy.dev/spells: Recklessness 13847 (LBRS Bloodaxe Veteran, MC Sulfuron) reduces
  armor by 35% (not resistances) and gives fear immunity; LBRS Flamecrack 15743 has no stun (0 sec), only the
  knockback, 20 yd. Spectral Assassin's pulse and True Fulfillment's third effect stay open (not in the data).
