# Beyblade 2002 Team Battle: Tyson Version, English Translation + QoL (v1.0)

An unofficial English fan improvement hack of **Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen** (Game Boy Advance, Japan, Hudson Soft / Broccoli, 2002), also known as the "Tyson version".

The patch translates the whole game into English, uses the English dub names, and adds a set of quality-of-life features. Most of them show you information the game already tracks but never displays: real HP and MP numbers, recruit conditions, hidden signature-Bey and element bonuses, and what every stat actually does. Game rules are unchanged unless you turn something on in the new Settings menu.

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

It does not work on the Daichi Hen (Kouryuu no Shou) version, on an already patched ROM, or on a trimmed or headered dump.

The patched ROM is expanded on purpose to hold the English text and the new code:

| | |
|---|---|
| Size | 16,777,216 bytes (16 MB) |
| CRC32 | `57601078` |
| MD5 | `f7825f91bf8ac69f8a135e377dce52c5` |
| SHA-1 | `284c8c84df1c8c005edf9f7dfc7c1e399165fc9f` |

## How to patch

| File | Use |
|---|---|
| `Beyblade2002_TakaoHen_EN_v1.0.bps` | Recommended. The patcher checks that you picked the right ROM. |
| `Beyblade2002_TakaoHen_EN_v1.0.ips` | Same result, for patchers without BPS support. |

**In a web browser (any computer):**

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
2. For "ROM file", choose your Japanese `.gba` (CRC32 must be `8778B36A`).
3. For "Patch file", choose the `.bps` file.
4. Click "Apply patch" and save the new file. Make sure its name ends in `.gba`.

**Desktop:** Floating IPS (Flips) on Windows/Linux or MultiPatch on Mac. Pick the patch, then the original ROM, and give the output a name ending in `.gba`.

Keep a backup of the original ROM. Tested in mGBA and OpenEmu (mGBA core).

## Saves

Start a New Game. Saves from earlier test builds of this patch keep working (keep the `.sav` next to the `.gba`, with the same name). Saves from the Japanese ROM or from other translation patches may not work. Don't load a mid-battle savestate made with a different version.

## Translation

- All story dialogue, battle dialogue and commentary, and Mr. Dickenson's map tutorial.
- Menus, team names, ranks, part names and descriptions, launchers, battle commands, system messages and credits.
- Text drawn as pictures: title screen, map labels, banners, Blader name plates, menu headers, help bars, results screen and more. The TEAM NAME and SPECIAL headers are redrawn in the style of the Japanese lettering.
- English dub names everywhere: Tyson, Ray, Kenny, Hilary, Tala and the rest, including the big name banners on team intro screens. Small fixed-size boxes use a short form where a full name does not fit. You can switch back to the Japanese names in Settings.
- A new variable-width font engine with the Cozette pixel font, so lines and name boxes hold more text and read cleanly. Text is lined up to the pixel in name boxes and menus.
- The name-entry keyboard opens on the Latin alphabet.

## New Settings menu

The title screen's GAMECUBE LINK entry is replaced by **SETTINGS**. Your choices are saved with your game. In the menu, A saves and closes, and B closes without saving. The help lines at the bottom explain each option.

| Option | Choices | What it does |
|---|---|---|
| EXP Boost | Default, 2X, 3X, 4X | Multiplies the EXP won in battles. |
| Player HP | Default, 2X, 3X, 4X | Multiplies your Bladers' max HP in battle. |
| Enemy HP | Default, 2X, 3X, 4X | Multiplies rival Bladers' max HP in battle. |
| HP/MP Info | Default, HP% & MP%, HP + HP% & MP% | Default keeps the original smooth bars. The others show numbers in the bars (see [Battle](#battle)). |
| Launch Assist | Off, On | Every launcher's launch gauge moves at the slowest speed. |
| New Parts | Off, On | Battle prizes are parts you have never obtained, picked from the battle's normal rank range. Once you own all of them, prizes are random again. |
| Rewards | Default, 2X, 3X, 4X | Each battle win gives that many prize parts. The extra ones show as "Bonus:" pages after the first prize. Works together with New Parts. |
| Dub Names | On, Off | Off switches to the original Japanese names (Takao, Rei, Kyouju...) in dialogue, menus, the EXP report and the name banners. |
| Language | English, Japanese | Japanese shows the original Japanese story and battle text. Menus stay in English. |

## Battle

- With HP/MP Info turned on, the HP and MP bars show numbers: the HP and MP percentage, or the current HP plus its percentage. A full bar reads MX. Your numbers sit at the left end of the bars, the opponent's at the right end. The numbers are part of the bars themselves, so special moves, counters and cut-ins can't garble them. The bars then move in 2px or 4px steps to make room for the digits. This only changes the picture: HP, MP and the battle rules are unchanged.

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
