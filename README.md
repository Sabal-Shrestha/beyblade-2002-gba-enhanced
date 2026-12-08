Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen
English translation + quality-of-life patch, v3.7 (2026-12-08)
=================================================================================

An unofficial fan translation of the Japanese Game Boy Advance game (Hudson Soft /
Broccoli, 2002), "Tyson version", with English dub names and a set of quality-of-life
additions. Game rules are unchanged: everything new only shows information the game
already tracks.


REQUIRED ROM
------------
Apply the patch to the unmodified Japanese ROM:

  Bakuten Shoot Beyblade 2002 - Gekisen! Team Battle!! Seiryuu no Shou - Takao Hen (Japan).gba
  Game code  A3WJ
  Size       8,388,608 bytes (8 MB)
  CRC32      8778B36A
  MD5        a3add916e37dc978a45853703d67d48d
  SHA-1      30ad2535db0319af509812e67467924164ab640f

It does not work on the Daichi Hen (Kouryuu no Shou) version, on an already patched ROM,
or on a trimmed or headered dump.

Patched ROM (to check your result):
  Size       16,777,216 bytes (16 MB, expanded on purpose to hold the English text)
  CRC32      59FD3D55
  MD5        70e58164e1bfdfc45e567cb12346c938
  SHA-1      d6b689881fa40a5c6d522b52477da7afae281e0a


FILES
-----
  Beyblade2002_TakaoHen_EN_v3.7.bps   recommended: the patcher checks you picked the right ROM
  Beyblade2002_TakaoHen_EN_v3.7.ips   same result, for patchers without BPS support
  README.txt                          this file


HOW TO PATCH
------------
In a web browser (any computer):
  1. Open Rom Patcher JS: https://www.marcrobledo.com/RomPatcher.js/
  2. "ROM file": choose your Japanese .gba. Its CRC32 must be 8778B36A.
  3. "Patch file": choose the .bps file.
  4. Click "Apply patch" and save the new .gba file.

Desktop: Floating IPS (Flips, Windows/Linux) or MultiPatch (Mac). Pick the patch, then the
original ROM, and give the output a name ending in .gba.

Keep a backup of the original ROM. The patch creates a new file.

Saves: start a New Game, or keep using a save made with an earlier version of this patch
(put the .sav next to the new .gba with the same name). Saves from other translation
patches may not work. Don't load a mid-battle savestate made with another version.

Tested in mGBA and OpenEmu (mGBA core).


WHAT IS TRANSLATED
------------------
- All story dialogue, battle dialogue and commentary, and Mr. Dickenson's map tutorial.
- Menus, team names, ranks, part names and descriptions, launchers, battle commands,
  system messages and credits.
- Text drawn as pictures: title screen, map labels, banners, blader name plates, menu
  headers, help bars, results screen and more.
- English dub names (Tyson, Ray, Kenny, Hilary, Tala...). Small fixed-size boxes use a
  short form where a full name does not fit.
- A variable-width font, so lines and name boxes hold more text.
- The name keyboard opens on the Latin alphabet.


QUALITY-OF-LIFE ADDITIONS
-------------------------
Battle
- HP bars show "current (percent%)", MP bars the MP percent ("MX" when full). Yours at
  the left end of the bars, the opponent's at the right end.
- After a battle Kenny reports each team member's EXP progress, for example
  "Tyson (30/300)", or "Level up!".

Customize / Parts Setup
- Stats of the highlighted part compare with the fitted one: green better, white same,
  red worse. Launcher Select compares Shot / Pow / Sync the same way.
- NEW icon (red N) on parts and launchers you won in battle or got from events. It stays
  while you look at the item and clears once you back out. Kept in your save.
- Signature Beys: every Blader gets a hidden bonus (HP, Pow, Sync, Guts, special chance)
  when their Bey matches a favourite part combo. A star marks those parts (yellow), green
  when the whole combo is fitted.

Bey Guide (extra categories, Left/Right past the part categories)
- STATS, GIMMICKS, SKILLS: what every stat, gimmick and blader skill really does, worked
  out from the battle code.
- SIG BEYS: every Blader's signature combos and their bonus.
- RECRUIT: how recruiting works.

Recruiting
- Every one of the 37 Bladers can be recruited in this version through story battles
  (the 17 that needed passwords or Simulation battles now join like everyone else).
- Team selection (BBA HQ > Lineup) lists everyone. Hover a Blader you don't have to see
  what is still needed ("50%HP Wins a/b", "Crash a/b", "Final win: Name"); green = done.
  Bladers not reached in the story yet show as ???????. SELECT filters the list:
  All / Joined / Not yet.


KNOWN ISSUES
------------
- Link cable battles, part trading, 4-player Simulation Battle and GameCube link were
  not tested with real hardware or two devices.
- About 110 dialogue boxes need a third line in English; the third line goes on its own
  page, so a sentence can continue after a button press.
- The name keyboard still has its Katakana/Hiragana pages, as in the original.
- Internal debug text, password tables and copyright lines are left as they were.
- The team name "Borg" is kept in small boxes; dialogue says "Demolition Boys".
- The MARIAH and KEVIN name plates use a smaller font to fit their 4-tile plates.
- Only the Takao Hen (Tyson) version is supported.

Please report problems with a screenshot and what you were doing.


CREDITS
-------
- Sabal: project lead, testing and design decisions.
- manudv: the English v0.9 beta patch for this game (2026-11-14). This patch reuses its
  redrawn graphics (title screen, labels, banners, help bars), its tutorial text, its
  part, Bey and team names and its screen layouts. Many thanks.
- Claude (Anthropic): ROM analysis, tools, code, translation and graphics, under the
  direction of the project lead.
- Original game: Hudson Soft and Broccoli.

Transparency note: this translation was made with AI assistance. The patch was played and
checked in an emulator throughout development, but the script was not reviewed line by
line by a human translator. Mistranslation reports are welcome.


LEGAL
-----
Unofficial, non-profit fan project. The patch files contain no ROM and only the changes
needed to modify a ROM you legally own. No ROMs are provided or linked. Not affiliated with
Takara, Hudson Soft, Broccoli, Konami or Nintendo. Beyblade and all related names and
characters belong to their owners. Free to download; do not sell.


CHANGELOG
---------
v3.7 (2026-12-08) - first public release
- Blader name plates (Order Select, enemy team screens) show the dub names to match the
  rest of the game (they still read TAKAO, REI, GAOU, GIANCARLO...).
- Dub names fixed in a few lines that still had the Japanese ones: "Tyson Granger"
  (2 lines), Ray, "Tala of the Demolition Boys", and the part descriptions for Mariah,
  Bryan, Enrique, Oliver and Joseph, and the "Tyson model" part.

v3.0 - v3.6 (2026-12-07/08)
- Battle HUD HP / MP numbers, final version drawn inside the bars' own tiles (no flicker,
  not garbled by specials). Bars move in 4-pixel steps; HP and MP values are unchanged.
- Team selection: "50%HP Wins", ??????? for Bladers not reached yet, SELECT filter.
- Bey Guide RECRUIT category.

v2.3 - v2.9 (2026-12-04/07)
- Every Blader recruitable; Team selection shows conditions.
- Launcher Select colour comparison and ":4/4" count fix.
- Signature Bey markers and Bey Guide SIG BEYS; NEW / signature icons.
- First battle HUD numbers.

v1.9 - v2.2 (2026-12-04)
- Bey Guide STATS / GIMMICKS / SKILLS categories; EXP report reads "Name (a/b)".
- Results screen "WIN" letters no longer go missing.

v1.4 - v1.8 (2026-12-03/04)
- Layout matched to the v0.9 beta patch screen by screen; green/white/red stat compare;
  NEW badges; page counter and centring fixes.

v1.0 - v1.3 (2026-12-03)
- Full translation. Fixes for freezes on 4P/VS Battle, battle start and Parts Setup,
  and cut-off battle text. Tutorial and graphics from the v0.9 beta patch.
