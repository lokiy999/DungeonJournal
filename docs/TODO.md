# Open items — DungeonJournal

Everything still missing or unconfirmed, with the detail needed to pick it up. Checked against the raid files on
2026-12-09. The short version is HISTORY.md's "Still open" (that's what lokiy.dev/admin/todo shows); the notes from
every earlier data pass (how each raid was sourced, what was filled, merge decisions) are in
[TODO_DONE.md](TODO_DONE.md). Done items are removed here and logged in `HISTORY.md` / `MINOR.md`.

Rules for filling anything below: spell data wins, no guessed numbers (keep `X`), "weapon damage", no Dazed /
Shield Toss Return (see [CLAUDE.md](../CLAUDE.md)).

## Waiting on Lokiy (in game)

- **Merge `raid-data-todo` into `main`** once the Sep 30 / Oct 22 data passes look right in game (48 commits
  ahead on 2026-12-09). Then delete the old `Tactics` branch on GitHub (fully merged).
- **Trash tab:** confirm it shows no header for World Bosses / Emerald Dragons and shows Onyxia's one trash mob
  (Onyxian Warder). The fix is from August; no in-game confirmation is recorded.
- **Scarlet Diviner:** what Prophecy: Doppelganger (36199, seems to summon a copy) and Prophecy: Instability
  (36201) actually do. Both are server-scripted; the spell data only has the tooltip.
- **Firelord → Lava Spawn → Fireball** (MC): the spell data says 192-258 Fire, Chronicle showed ~980-1300, and
  the spellId is a tie. The line currently states both.
- **Firelord → Incinerate** (MC): the line reads "increased by 25(%)?" on purpose; Lokiy is still unsure of the
  wording. Don't clean it up until confirmed.
- **Krixix → Death Ray** (BWL): the data gives a 30 sec stun, unusually long. Worth a look in game.

## spellIds (100 abilities)

The addon doesn't read `spellId`; it's the key for db.lokiy.dev.

- **76 in [SPELLID_OPEN.md](../SPELLID_OPEN.md)** (BWL, Emerald Dragons, MC, SM, World Bosses, ZG): several
  same-named spells and no log line from the mob itself. Ties (Burning Adrenaline 18173 / 23620, Magnetize,
  Rend, Wing Buffet, Shadow Nova, Twisted Reflection, Mortal Wound, Lava Spawn Fireball, Tail Sweep 15847 /
  34416), Doan's Chilled to the Bone (35984 or 35985), and generic abilities with no numbers to compare.
- **23 marked `-- spellId: uncertain`** in the raid files (two or three IDs in the mob's own log):
  - BWL (6): Razorgore, Elementium Decapitator's Sawblade (only the stun 35162 is known), Firemaw, Krixix,
    Chromaggus, Death Talon Hatcher.
  - MC (3): Baron Geddon, Golemagg, Firewalker.
  - SM (9): Scarlet Defender, Scarlet Champion's Vengeance (36127 / 36129), Scarlet Beastmaster, Scarlet
    Sorcerer, Loksey, Brigitte (3), Herod.
  - UBRS (1): Blackhand Iron Guard's Defensive Stance (only the passive 7376 is known).
  - ZG (4): Razzashi Raptor's Infected Bite (24339 / 16128), Mandokir, Jin'do, Azus.
- **Vishas' aura** (added 2026-12-09 from Lokiy): no spellId and no real name yet; listed as "Aura" with
  the temp icon.

## `X` left in ability lines (10)

None of these are in the spell data (already checked); they need a log or in-game testing.

- BWL: Grethok the Controller (Razorgore add) → **Dominate Mind**: max level and duration. Firemaw → **Flame
  Rifts**: what the orbs do.
- LBRS: Bloodaxe Evoker → **Flamecrack**: stun duration. Bloodaxe Veteran → **Recklessness**: which immunity
  (aura 38).
- MC: Sulfuron → **Recklessness**: which immunity (aura 38).
- SM: Doan (Frost) → Chilled to the Bone → **Frozen Solid**: Frost damage per tick and tick interval.
- UBRS: Spectral Assassin → stun with a 1 sec pulse: what each pulse does. Drakkisath → **True Fulfillment**:
  its third effect (a 100000 casting-speed modifier, looks like a sentinel).
- ZG: Sacrificed Troll → 2 min stacking aura: what each pulse does. Hakkar → **Blood Siphon**: the scripted part.

## Trash `stats` (119 mobs, all `"X"`)

No combat log has armor or resistances; they need testing (or a "Resistances Data" row in V+ Lists):
ZG 38, LBRS 35, UBRS 25, SM 20, Onyxia 1 (Onyxian Warder). MC and BWL trash have values.

## Unconfirmed / guessed data (not `X`, but not tested)

- **Emerald Dragons' stats:** only Ysondre's row (armor 4691, 126 all) is from V+ Lists; Lethon, Emeriss and
  Taerar copy it. A few DoT tick intervals come from the wiki text.
- **BWL trash:** the file's own header says flags / roles / stats are general knowledge, never tested. Worth a
  full pass.
- **Trash `flags` / `roles`** for ZG, UBRS and LBRS are inferred from the abilities; trash icons are picked by name.
- **Trash pull order** is unknown for SM, ZG, UBRS and LBRS: flat lists with no separators (the logs have no pull
  boundaries). Needs a walkthrough to group packs.
- **Placeholder bosses:** Jed Runewatcher (UBRS) and Urok Doomhowl (LBRS) have one "Placeholder" ability each; no
  combat log has them.
- **Level-scaled spells:** lines give the per-level formula or "about N at level 60" (mob levels unknown). Only
  spell IDs cited in comments were swept. Per-level values read from split-decimal rows need checking: Infected
  Bite 16128, Thunderclap 15588, Slowing Poison 7992.
- **13 creature IDs from pfQuest only** (classic IDs): the Emerald Dragons, the world bosses, Urok Doomhowl,
  Renataki, Wushoolay (list in HISTORY.md section 6). Confirm from a log of those fights.
- **Brigitte (SM) is missing her melee adds:** 2 packs of 4 come from behind the wooden wall in phase 1 (every
  ~45 sec, Lokiy unchecked; each pack goes for one player, possibly her target). SM.lua only has the
  Scarlet Sharpshooters. Needs the adds' name and abilities. Also unknown: the horses that charge 2 of the 3
  lanes in phase 2, and her charge interval (Lokiy: probably Trampling Charge + Crash).
- A handful of lines still say "needs testing" / "unconfirmed" (MC 2, SM 2, LBRS 1, UBRS 1).

## Portraits and icons

- 52 entries use the `Interface\Icons\temp` placeholder: ZG 12, LBRS 10, UBRS 10, World Bosses 6, MC 5,
  Emerald Dragons 4, SM 3, BWL 1, Onyxia 1.
- The eight BWL boss portraits point at `Icons/*.blp` files that don't exist (AGENTS.md "Known Issues").

## Code / UI ideas (test in game before they land)

- **Adds tab for trash packs**, like the boss panel's: Scarlet Tracking Hound is summoned by Scarlet
  Beastmaster but is listed as its own pull.

## Repo

- Big research files in the repo folder on the PC (`Spell.xlsx`, combat-log CSVs, `.docx`) could move to the
  hub's `data\` / `logs\`.
