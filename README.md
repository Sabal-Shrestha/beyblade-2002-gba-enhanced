# Beyblade 2002 Team Battle: Ultimate Bladers (v1.1)

An unofficial English fan translation of **Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen** (Game Boy Advance, Japan, Hudson Soft / Broccoli, 2002), also known as the "Tyson version". The title screen now reads "TEAM BATTLE!! ULTIMATE BLADERS".

The patch translates the whole game into English, uses the English dub names, and adds a set of quality-of-life features. Most of them show you information the game already tracks but never displays: real HP and MP numbers, recruit conditions, hidden signature-Bey and element bonuses, and what every stat actually does. Game rules are unchanged unless you turn something on in the new Settings menu.

Version 1.1 adds a post-game: a set of 171 Ultimate parts plus the Ult. Shooter launcher, and the BBA Tournament, an 8-round challenge against Level 99 Bladers with Ultimate Beys. It opens after you win the Ultimate tournament. See `CHANGELOG.md` for what changed since v1.0.

## Contents

- [Required ROM](#required-rom)
- [How to patch](#how-to-patch)
- [Saves](#saves)
- [Translation](#translation)
- [New Settings menu](#new-settings-menu)
- [Battle](#battle)
- [After a battle](#after-a-battle)
- [Customize](#customize)
- [Bey Guide](#bey-guide)
- [Recruiting](#recruiting)
- [Ultimate parts (v1.1)](#ultimate-parts-v11)
- [BBA Tournament (v1.1)](#bba-tournament-v11)
- [Fixes](#fixes)
- [Known issues](#known-issues)
- [Credits](#credits)
- [Legal](#legal)

## Required ROM

Apply the patch to the unmodified Japanese ROM:

| | |
|---|---|
| File | `Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen (Japan).gba` |
| Game code | A3WJ |
| Size | 8,388,608 bytes (8 MB) |
| CRC32 | `8778B36A` |
| MD5 | `a3add916e37dc978a45853703d67d48d` |
| SHA-1 | `30ad2535db0319af509812e67467924164ab640f` |

It does not work on the Daichi Hen (Kouryuu no Shou) version, on an already patched ROM (including a v1.0 patched ROM), or on a trimmed or headered dump.

The patched ROM is expanded on purpose to hold the English text and the new code:

| | |
|---|---|
| Size | 16,777,216 bytes (16 MB) |
| CRC32 | `349987E0` |
| MD5 | `d3c2eb0018cfa43276212ff15dca108c` |
| SHA-1 | `12017b69c9e93d765c1d086f3e3a8aa50217967d` |

## How to patch

| File | Use |
|---|---|
| `Beyblade2002_TakaoHen_EN_v1.1.bps` | Recommended. The patcher checks that you picked the right ROM. |
| `Beyblade2002_TakaoHen_EN_v1.1.ips` | Same result, for patchers without BPS support. |

**In a web browser (any computer):**

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
2. For "ROM file", choose your Japanese `.gba` (CRC32 must be `8778B36A`).
3. For "Patch file", choose the `.bps` file.
4. Click "Apply patch" and save the new file. Make sure its name ends in `.gba`.

**Desktop:** Floating IPS (Flips) on Windows/Linux or MultiPatch on Mac. Pick the patch, then the original ROM, and give the output a name ending in `.gba`.

Keep a backup of the original ROM. Tested in mGBA and OpenEmu (mGBA core).

## Saves

Start a New Game, or keep playing your v1.0 save: v1.0 saves work in v1.1. Saves from earlier test builds of this patch keep working (keep the `.sav` next to the `.gba`, with the same name). Saves from the Japanese ROM or from other translation patches may not work. Don't load a mid-battle savestate made with a different version. Saves from your v1.1 may not work properly on v1.0, this is due to new parts on v1.1 that were not introduced on v1.0

## Translation

- All story dialogue, battle dialogue and commentary, and Mr. Dickenson's map tutorial.
- Menus, team names, ranks, part names and descriptions, launchers, battle commands, system messages and credits.
- Text drawn as pictures: title screen, map labels, banners, Blader name plates, menu headers, help bars, results screen and more. The TEAM NAME and SPECIAL headers are redrawn in the style of the Japanese lettering.
- English dub names everywhere: Tyson, Ray, Kenny, Hilary, Tala and the rest, including the big name banners on team intro screens. Small fixed-size boxes use a short form where a full name does not fit. You can switch back to the Japanese names in Settings.
- A new variable-width font engine with the Cozette pixel font, so lines and name boxes hold more text and read cleanly. Text is lined up to the pixel in name boxes and menus.
- The name-entry keyboard opens on the Latin alphabet.

## New Settings menu

The title screen's GAMECUBE LINK entry is replaced by **SETTINGS**. Every option starts at Default (normal game rules), except HP/MP Info, which starts at HP% & MP%. Your choices are saved with your game. In the menu, A saves and closes, and B closes without saving. The help lines at the bottom explain each option.

| Option | Choices | What it does |
|---|---|---|
| EXP Boost | Default, 2X, 3X, 4X | Multiplies the EXP won in battles. |
| Player HP | Default, 2X, 3X, 4X | Multiplies your Bladers' max HP in battle. |
| Enemy HP | Default, 2X, 3X, 4X | Multiplies rival Bladers' max HP in battle. |
| HP/MP Info | Off, **HP% & MP%** (default), HP + HP% & MP% | Numbers in the battle bars (see [Battle](#battle)). Off keeps the original smooth bars. |
| Launch Assist | Off, On | Every launcher's launch gauge moves at the slowest speed. |
| New Parts | Off, On | Battle prizes are parts you have never obtained, picked from the battle's normal rank range. Once you own all of them, prizes are random again. |
| Rewards | Default, 2X, 3X, 4X | Each battle win gives that many prize parts. The extra ones show as "Bonus:" pages after the first prize. Works together with New Parts. |
| Dub Names | On, Off | Off switches to the original Japanese names (Takao, Rei, Kyouju...) in dialogue, menus, the EXP report and the name banners. |
| Language | English, Japanese | Japanese shows the original Japanese story and battle text. Menus stay in English. |

## Battle

- The HP and MP bars show the HP and MP percentage (or, in Settings, the current HP plus its percentage, or Off for the original bars). A full bar reads MX. Your numbers sit at the left end of the bars, the opponent's at the right end. The numbers are part of the bars themselves, so special moves, counters and cut-ins can't garble them. The bars then move in 2px or 4px steps to make room for the digits. This only changes the picture: HP, MP and the battle rules are unchanged.

## After a battle

- **EXP report.** Kenny shows each team member's progress to the next level, for example "EXP: Tyson (194/600)".
- **Level-up pages.** Each Blader who levelled up gets a short page with the new level and the stats gained, for example "Tyson Lv49: Shot +8, Pow +10, Sync +9" (Guts too when it rises), plus "New move learned!" when a move unlocks.

## Customize

- **Stat comparison.** In Parts Setup, the highlighted part's stats are compared with the fitted part: green is better, white is the same, red is worse. Launcher Select compares the Shot / Pow / Sync totals with the equipped launcher the same way.
- **NEW icons.** A red "N" marks parts and launchers you won in battle or got from events, on the Bey / Launcher menu, in the Parts Setup lists and on each variant. It stays while you look at the item and clears once you back out. It is kept in your save.
- **Signature Beys.** The game secretly gives each Blader a bonus (HP, Pow, Sync, Guts and special-move chance) when their Bey matches one of their favourite part combos. Now you can see it:
  - A star on each signature part. Grey means one part of a combo is fitted, yellow means two or more, and green means the whole combo is on and the bonus applies. A red star marks a signature part from a different combo than the one being built.
  - Stars also show next to signature parts in the Parts Setup lists, so you can spot them while browsing.
  - On Select a Bey, press **SELECT** to open the **Signature Bonus** page (before and after values, with the gain in green) and then the **Element Bonus** page (hit, clash, damage dealt and damage taken when your part's element is the stronger one). Press SELECT again to go back.
  - The Launcher Select Pow and Sync totals include the signature bonus and turn green when it applies.

## Bey Guide

Press Left/Right past the part categories to reach five new categories. Each one is a numbered list with a picture and a short summary for every entry, plus full pages (Left/Right turns pages, B goes back). Everything in them was worked out from the game's own battle code:

- **STATS.** What Stamina, Attack, Defense, Speed, Weight, Search, Shot, Pow, Sync and Type really do, plus the hidden Blader Element, Part Element, Guts and Signature Bey bonuses. The pictures show the part or launcher with the most of each stat.
- **GIMMICKS.** SP1/SP2, DF1/DF2, DC, TC and the SM/NM magnets: when they trigger and by how much.
- **SKILLS.** WildGuts, Super Drive, Rush Attack, Hyper Snipe and Iron Shield, plus how skills work (they come from the reserve Blader, and the chance depends on level).
- **SIG BEYS.** Every Blader's signature combos and their bonuses, with a "How it works" entry.
- **RECRUIT.** How recruiting works.

## Recruiting

- **All 37 Bladers can be recruited** in the Tyson version through story battles. The 17 that used to need passwords or Simulation battles (Daichi, Kai, Max, the White Tigers, the All Starz, the Saint Shields, Kaoru and Haruka) now join like everyone else.
- **Team selection** (BBA HQ > Lineup) lists everyone. Hover a Blader you don't have to see what is still needed, for example "50%HP Wins 0/10", "Crash 0/1" or "Final win: Name". Green means done and red means not yet. A round only counts if your Bey still has at least 50% HP at the end.
- Bladers you haven't reached in the story yet show as **???????**, and their panel names the tournament to win first.
- Press **SELECT** on Team selection to filter the list: All, Joined or Not yet.
- **Enemy team screens.** In Enemy Status, press **SELECT** to see that Blader's recruit status (recruited, or what is still needed). **L/R** switches to the previous or next Blader of the team.

## Ultimate parts (v1.1)

171 new parts and one new launcher, for after the story. Every Ultimate part comes in gold (no element) and 8 element colours: red and pink (Fire), blue and light blue (Water), green and purple (Earth), white and yellow (Air).

| Type | Parts | Codes |
|---|---|---|
| Attack Ring | UltEdge, 9 colours | UA01–UA09 |
| Weight Disk | UltZau SM (weight 70) and UltZau NM (weight 30), 9 colours each | UW01–UW18 |
| Spin Gear | SP L/R, DF L/R, TC R, DC R, SM L/R, NM L/R, 9 colours each | UG01–UG90 |
| Blade Base | Base, CHG, SP, DF, SM, NM, 9 colours each | UB01–UB54 |
| Launcher | Ult. Shooter (gold, Shot/Pow/Sync +99, Ult. Max launch gauge) | UL01 |

- A Bey built entirely from Ultimate parts has exactly 999 Stamina, Attack, Defense, Speed and Search.
- Ultimate gears fit only Ultimate bases, with the original game's gimmick rules: Base takes SP/DF/SM gears, CHG takes TC/DC, SP takes SM/NM, DF takes SP, SM takes SP/SM/NM and NM takes SM/NM.
- After you win the Ultimate tournament, each battle prize (including Rewards bonus prizes) has a 30% chance to be a random Ultimate part. The first one is always the Ult. Shooter.
- Every Ultimate part has its own Bey Guide entry with picture and description. Lists put no-gimmick parts first, then SP, DF, TC, DC, SM, NM. Ultimate parts you don't own yet stay hidden in the Bey Guide.

## BBA Tournament (v1.1)

- After you win the Ultimate tournament, the BBA building in Akebono offers **Team Battle** (the normal BBA battle) or **Tournament**.
- 8 rounds: the seven other teams in a random order, then the BBA in the FINAL. Every opponent is Level 99 with two full Ultimate Beys in their element's colours, and their MP is hidden as in the Ultimate tournament. Bladers on your team are replaced by the Excite Four, Kennosuke or other free Bladers.
- Each win gives +1 of every part and launcher, all marked NEW (up to the game's maximum of 9). Your first win rolls the credits with a thank-you message at the end.

## Fixes

- Fixed several freezes and graphics glitches caused by the longer English text: overflowing text buffers, the graphics copy queue at the start of a battle, and Parts Setup part names.
- Big name banners on team intro and Order Select screens are placed by the English name's width, so names like JIM and JOSEPH are no longer cut off.
- Screen layouts were checked one by one: numbers keep their columns, centred text is centred to the pixel, and labels no longer overlap.
- Battle command prompts keep their first line short, so the countdown icons don't cover the text.

## Known issues

- Link cable battles, part trading and 4-player Simulation Battle were not tested with real hardware or two devices. The GameCube link mode can't be reached anymore, because its title menu entry is now Settings.
- About 70 dialogue boxes need a third line in English. The third line goes on its own page, so a sentence can continue after a button press.
- The name keyboard still has its Katakana/Hiragana pages, as in the original.
- The team name "Borg" stays in a few small boxes, while dialogue says "Demolition Boys".
- The MARIAH and KEVIN name plates use a smaller font to fit their 4-tile plates.
- With Dub Names off, a few Bey Guide picture captions and launcher names still use the dub names.
- After a BBA Tournament win, the reward also gives the enemy-only attack rings the original game kept on rival Beys. They show in the Bey Guide as entries with repeated names and the description "No data needed".
- Internal debug text, password tables and copyright lines are left as they were.
- Only the Takao Hen (Tyson) version is supported.

Please report problems with a screenshot and what you were doing.

## Credits

- **Sabal Shrestha (PrimeIsCrime):** project lead, design, testing and release.
- **manudv:** the English v0.9 beta patch for this game. This patch uses its redrawn graphics (title screen, labels, banners, help bars), its tutorial text, its part, Bey and team names and its screen layouts, with permission. Many thanks.
- **Cozette font** by Samhain and contributors (https://github.com/the-moonwitch/Cozette), MIT License. See `COZETTE-LICENSE.txt`.
- **Claude (Anthropic):** ROM analysis, tools, code, translation and graphics, under the direction of the project lead.
- **Original game:** Hudson Soft and Broccoli.

*Transparency note:* this translation was made with AI assistance. The patch was played and checked in an emulator throughout development, but the script was not reviewed line by line by a human translator. Reports of mistranslations are welcome.

## Legal

This is an unofficial, non-profit fan project. The patch files contain no ROM data beyond the changes needed to modify a ROM you legally own. No ROMs are provided or linked. It is not affiliated with Takara, Hudson Soft, Broccoli, Konami or Nintendo. Beyblade and all related names and characters belong to their owners. The patch is free to download; do not sell it.
