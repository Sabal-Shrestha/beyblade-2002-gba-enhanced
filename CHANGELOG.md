# Changelog

## v1.1 (2026-12-18)

v1.1 adds a post-game to Beyblade 2002 Team Battle: Ultimate Bladers. It brings a full set of Ultimate parts and the BBA Tournament, a final 8-round challenge after the Ultimate tournament. Everything from v1.0 is still here. Nothing in the main story changes, and the new content only opens after you win the Ultimate tournament.

Apply `Beyblade2002_TakaoHen_EN_v1.1.bps` (or `.ips`) to the original Japanese ROM (CRC32 `8778B36A`), not to a v1.0 patched ROM. The patched ROM's CRC32 is `349987E0`.

### BBA Tournament

A new tournament for players who have beaten the game.

- **Unlock.** Win the Ultimate tournament. After that the BBA building in Akebono stays lit on the map, and hovering over it reads "Challenge the BBA, or join the BBA Tournament!"
- **Entry.** Pressing A on the BBA building asks "Which battle will you enter?", with **Team Battle** (the normal BBA team battle) and **Tournament**. If the BBA team can't be formed because you have recruited its members, Team Battle buzzes and says so, and Tournament still works. B backs out of the menu.
- **Entry screen.** The BBA building with a "BBA TOURNEY / ENTERING!" title, in the style of the original Final Tournament screen. START enters, B goes back to the map.
- **8 rounds.** Rounds 1 to 7 are the seven other teams in a random order, shuffled every time you enter. Round 8, the FINAL, is always the BBA. New ROUND 4 to ROUND 6 banners were drawn for the extra rounds.
- **Opponents.** Every team uses its original lineup at Level 99. When one of its Bladers is on your team, the slot is filled by someone else: the Excite Four (Genta, Michiru, Seiichi), then Kennosuke, then any Blader you aren't using. For the BBA, Kennosuke comes first.
- **Ultimate enemy Beys.** Every enemy Blader brings two full Ultimate Beys, built in the style of their original signature Bey's gimmicks. Bey 1 and Bey 2 differ in disk (SM or NM) and spin direction. The Beys are named after the Blader's Bit-Beast plus U and S or N (for example DragnUS, DrigrUN, GaiaUS). Their colours match the Blader's element. The Excite Four, who have no element, use one gold Bey and one coloured Bey.
- **Battles.** The rounds are fought in the Ultimate tournament's elemental stadiums, in a random order, and the enemy MP is hidden behind the SECRET plate, as in the Ultimate tournament.
- **Losing** a round ends the run and takes you back to the map, like the story tournaments. You can enter again as often as you like.
- **Reward.** Winning the tournament gives **+1 of every part and every launcher** in the game, all marked NEW. Counts still stop at the game's maximum of 9. You get this reward on every win.
- **Ending.** Your first BBA Tournament win rolls the credits again, followed by a thank-you message from the hack's author. The last page stays up until you press A or B. Later wins skip the credits.

### Ultimate parts

171 new parts and one new launcher. Every Ultimate part comes in **gold** (no element) and **8 element colours**: red and pink (Fire), blue and light blue (Water), green and purple (Earth), white and yellow (Air).

| Type | Parts | Codes | Notes |
|---|---|---|---|
| Attack Ring | UltEdge × 9 colours | UA01–UA09 | Top attack ring. |
| Weight Disk | UltZau SM and UltZau NM × 9 colours | UW01–UW18 | SM weighs 70 and NM weighs 30. |
| Spin Gear | 10 kinds × 9 colours | UG01–UG90 | SP L/R, DF L/R, TC R, DC R, SM L/R, NM L/R. |
| Blade Base | 6 kinds × 9 colours | UB01–UB54 | Base, CHG, SP, DF, SM, NM. |
| Launcher | Ult. Shooter (short name Ultimate-S) | UL01 | Gold, Shot/Pow/Sync +99, 5/5/5 stars. |

- **Stats.** A Bey built entirely from Ultimate parts reaches exactly **999 Stamina, Attack, Defense, Speed and Search**. Weight comes from the disk (70 or 30).
- **Gimmick fits follow the original rules.** Ultimate gears fit only Ultimate bases, and each base takes the same gimmicks as the original base it is modelled on:
  - Base: SP, DF and SM gears
  - CHG: TC and DC gears
  - SP: SM and NM gears
  - DF: SP gears
  - SM: SP, SM and NM gears
  - NM: SM and NM gears
- **Gimmicks work as in the original game.** The Ultimate gears use the game's own SP, DF, TC, DC and SM/NM gimmick code, and each part's description says what its gimmick does.
- **Art.** Every part has its own picture and battle colours, recoloured from top parts of the original game.
- **Ult. Shooter** uses the launch power gauge of the Ult. Max launcher.

#### Getting Ultimate parts

- After you win the Ultimate tournament, every battle prize has a **30% chance** to be a random Ultimate part instead. This also applies to the extra prizes from the Settings menu's Rewards option.
- Your **first** Ultimate prize is always the Ult. Shooter. After that, about 1 in 10 Ultimate prizes is another Ult. Shooter.
- Winning the BBA Tournament gives +1 of every Ultimate part and the Ult. Shooter (along with every other part).
- Ultimate parts are never prizes before the Ultimate tournament is won.

#### Bey Guide and Customize

- Every Ultimate part has its **own Bey Guide entry** with picture, stats and a two-line description (for example "Ult gear, L spin:" plus what its gimmick does).
- Each part type has its own code: **UA** rings, **UW** disks, **UG** gears, **UB** bases and **UL** for the launcher, each followed by a running number.
- Ultimate parts are sorted with no-gimmick parts first, then SP, DF, TC, DC, SM, NM. Left-spin gears come before right-spin ones, and colours always run gold, red, pink, blue, light blue, green, purple, white, yellow.
- Ultimate parts you don't own yet stay hidden in the Bey Guide, like the original game's secret parts.
- NEW icons, the green/white/red stat comparison and the stat totals in Parts Setup and Launcher Select all work with the new parts. Part screens cap a shown stat at 999.

### Technical notes

- The parts list rows, the Launcher Select counts (now 25 launchers) and the tournament rounds table (now room for 8 rounds) were moved to free memory to make room for the new content. The story tournaments use the moved rounds table unchanged.
- The Ult. Shooter takes the place of an unused debug launcher record.

### Saves

- **v1.0 saves work in v1.1.** The Ultimate parts are stored in a new block of the save file, which starts empty on a v1.0 save. Keep the `.sav` next to the `.gba` with the same name.
- Saves from the v1.1 beta builds are converted when loaded. Parts from earlier beta layouts are mapped to their v1.1 equivalents.
- Don't load a mid-battle savestate made with a different version.

### Known issues (new in v1.1)

- After a BBA Tournament win, the reward also gives you the enemy-only attack rings the original game kept on its rival Beys (GMTiger and a few rank-100 rings). They show in the Bey Guide as entries with repeated names and the description "No data needed".
- The stats of the Ultimate parts may be rebalanced in a later version.

The known issues from v1.0 still apply (see the readme).

### Checks done for this release

- Clean rebuild from the sources gives the same ROM (CRC32 `349987E0`). Two independent patch appliers produce the same ROM from both the BPS and the IPS file.
- A write log of the whole build shows no new data overwriting other new data or code.
- Every fixed RAM and save area the patch uses was mapped and checked for overlaps.
- The BBA Tournament was played from entry to the FINAL win, the credits, the reward and back to the map in an emulator, with watchpoints on the free memory gaps. No unexpected writes were found.
- Eight random-input runs (about 270,000 frames) from the map, the BBA menu, round 1 and the final found no crashes or freezes. A v1.0 save and an older save were loaded and played.

## v1.0 (2026-12-15)

First public release. See the readme for the full feature list.
