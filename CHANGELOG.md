# Changelog

## v0.3.7 (2026-12-05)

- **120 & 125 (Hold Person & Hold Animal EE Fixpack repair):**
  - **Root cause fixed:** EE Fixpack Beta 2's `paralyzation_fixes.tph` cloned `opcode 175` (`parameter1 = 0, parameter2 = 2` on IWD:EE) into a save-gated `opcode 324` (`parameter2 = 113` `GENERAL != 0`) guard on `SPPR208` (Priest *Hold Person*), `SPWI306` (Wizard *Hold Person*), `SPPR989`, and `SPPR305` (*Hold Animal*), causing every creature that failed its saving throw to immediately become immune to the spell (`0%` success rate) and adding a redundant saved `p2 = 113` guard to `SPWM122`.
  - **Clean repair (`cie_fix_hold_spells`):** Strips `parameter2 = 113` and prior creature-type `opcode 324` guards, writes a clean unconditional `GENERAL != HUMANOID` (`SPPR208`/`SPWI306`/`SPPR989`/`SPWM122`) or `GENERAL != ANIMAL` (`SPPR305`) `opcode 324` guard after any `SPLSTATE` `HOLD_IMMUNITY` guard, and normalizes `opcode 175` to `(0, 2)` (`Anyone`) while keeping all level headers and `cdtweaks` save penalties intact.
  - **Standalone hotfix (`125`, `chriz-iwd-encounters-hold-spells-hotfix`):** Idempotent additive repair component for existing `Chriz Easy IWD` (`0.1.1`–`0.1.27`) and standalone installations.

## v0.3.6 (2026-11-30)

- **420 & 426 (Full-campaign 3-layer caster-cluster rebalance, `AR6002` Drow First-Bridge remix & Ch. 1–6 XP parity):**
  - **Upper Dorn's Deep (`AR6002`) First-Bridge Remix (`GNTEAM1` / `GNTEAM2M`):** Replaces the `16` generic Drow clone casters across the cavern with a focused, lore-accurate 3-commander ambush on the bottom-right first bridge (`CIE418` *Drow Rift-Sorcerer* Lv 11 with **1×** *Remove Magic* & *Spider Spawn*, `CIE419` *Priestess of Lolth* Lv 11 pure divine curses/buffs/*Unholy Blight*/*Slay Living* with **0** *Stoneskin*/*Dispel*, and `CIE424` *Drow House Blademaster* Lv 10/11 F/M `108 HP, AC -2, THAC0 5, 5/2 APR` + *Oil of Speed* & **0** *Remove Magic*) backed by re-enabled cross-chasm `ORCEWBOW` archers, `NEOOROGE`/`NEOOROGG` flankers, and `AR6002`'s scripted Phase Spiders / Draegloth (`16 -> 5` total cavern casters, keeping 1 exit Spellsword North and 1 exit Sorcerer West).
  - **3-Layer Caster-Cluster Trims (`AR4002`, `AR4004`, `AR4005`, `AR5104`, `AR8007`):** Trims `AR4004.BCS` (`dwyumag1..4` `4 -> 1` + `DWYUAN0` disabled), `AR4005` `GNTEAM3M` priest pileup (`6 -> 2`), `AR4002` redundant `DWTALONM` (`SPRITE_IS_DEADTalonite` updated `>5/<6 -> >4/<5` for 6 active `Talonite` DVs), `AR5104` Labelas Tower top floor (`8 -> 4` casters: disables the 4 generic SCS casters so only the 4-member Bladesinger Circle `CIE410`–`412` fights, with `CIE411` tuned to `1×` *Remove Magic* and *Monster Summoning III*), and `AR8007.BCS` Marketh Kraken Quarters (`dwkrmag1..4` `4 -> 1` alongside `CIE425`–`427` + Fleezum/Flozem). Rebuilds `CIE411.BCS` from `UDBANDOF` so `CIE407` & `CIE411` actively cast their full Lv 3–5 wizard loadouts.
  - **Chapter 1–6 Full XP Parity Restoration:** Restores unintentional XP deficits from earlier mob thinning across Chapter 1 (`+10.7 %` via Vale/Temple undead XP), Chapter 2 (`+30.5 %` via `WIGHTCLD`, `ZOMBIEP`, `TROLL`/`TROLLT`, `DWLSHA*`, `DWYUAP*`, `PRESIO`, and `CIE401`–`407` apex/coven XP), and Chapter 5 (`+10.1 %` via Wyrm's Tooth regulars), plus exact XP compensation on `CIE410`–`412`, `CIE418`/`419`/`424`, and `CIE425`–`427` so every chapter sits at `100–108 %` of base-game placed XP.
  - **Additive Live Hotpatch (`426`, `chriz-iwd-encounters-caster-clusters-hotfix`):** Applies all `v0.3.6` main-campaign and (if `500` is installed) HoW caster-cluster trims, `AR6002` bridge placements/re-enables, quest thresholds, and XP updates cleanly at the tail of an existing installation.
- **500 (Heart of Winter caster-cluster trim):**
  - Trims Burial Isle `AR9300` Skaldar's shaman circle (`6 -> 3` shamans) and Jackal Caverns `AR9800` `GNTEAM3E` (`5 -> 3` casters) with full `+19,500` XP compensation on `SKALDAR`, `SHAMGN`/`DWSHAM4`, and `CIE530`.

## v0.3.5 (2026-11-30)

- **310 & 315 (Yxunomei's temple & Dragon's Eye boss hotfix):**
  - **Replaces SCS 35.21's infinite ToB Marilith cooldown loops with a Chapter-2 boss fight (`TANARRI`, `D5YXUN`):** SCS component `6510` gave Yxunomei infinitely self-renewing *Protection from Magical Weapons* (`24 s` duration on a `30 s` cooldown alongside `+1`/normal weapon immunity = 80 % invulnerability), 18 s infinite *Stoneskin*, and 30 s infinite *Animate Dead* at Lv 18–20 against a ~135k XP Chapter-2 party without *Breach*. Yxunomei now has **`235` final HP** (`DW#FIEHP` percentage boost removed) and **caster level `12/12/12`** so party *Dispel/Remove Magic* has a real chance against her buffs.
  - **Phased combat & temple flavor:** Opens once with *Stoneskin* + **1× *Protection from Magical Weapons* (`CIEYXPFW`, `24 s` on Core Rules+, never repeats)**; pulses the **Heartstone Gem** for *True Sight* (`CIEYXTRU`, `@3101`); pressures chokepoints on staggered ~40 s timers with *Cloudkill* (`CIEYXCLK`, `40 s`), **caster-level-11 Abjuration *Remove Magic*** (`CIEYXUDI`, `42 s`), and **Defiled Temple Histachii** rising from the sanctum pentagram (`2× CIEYXBR1`, `42 HP, 0 XP`, `38 s`, `@3103`); and below **50 % HP** unleashes a **one-time six-armed Blood War frenzy** (`@3102`: backline teleport + 2nd *Stoneskin* + `18 s` *Blade Barrier* `CIEYXBLB` + `12 s` *Improved Haste* `CIEYXIHS` at `8 APR`).
  - **Reduced external mage spam & additive hotpatch (`315`):** Trims Yxunomei's spawned Yuan-ti Mages from `3` to `2` (`CIEYXM1`–`2`) and ships standalone idempotent hotfix component **`315`** (`chriz-iwd-encounters-yxunomei-hotfix`) for existing `Chriz Easy IWD` installations.

## v0.3.4 (2026-11-27)

- **Shared core (`cie_set_core`):** Fixes triple-stacked AC/THAC0/APR inflation across all bespoke `CIE4xx` and `CIE5xx` elites by stripping inherited donor `opcode 233` weapon High/Grandmastery bonuses and parameterizing explicit `STR`/`DEX` ability scores instead of forcing `STR 19` (`+3/+7`) and `DEX 17` (`-3 AC`) on every creature.
- **420 & 425 (Main campaign overhaul & quest counter alignment, Chapters 1–6):**
  - **Economy, Talonite Plague Coven (`AR4002`), & game-wide quest counter alignment (`420` & `425`):** Marks all bespoke `CIE4xx` armor, shields, helmets, weapons, quivers, and AI buff potions `IDENTIFIED&UNDROPPABLE` (leaving at most 1 healing potion drop). Rebalances the `AR4002` Talonite Coven for a Ch. 2 Lv 6–7 party (`1x CIE401` Mother + `1x CIE402` Champion at `effAC -1, effTHAC0 7, 2 APR` + `1x CIE403` Venom-Troll at `88 HP, AC 3, 2 APR`, 2 fewer generic priests). Aligns every thinned-area multi-kill quest counter across both `420` and `425`: `SPRITE_IS_DEADTalonite` `>5/<6` (`AR4002`, 7 active), `SPRITE_IS_DEADELVEN_SOLDIER` `>11` (`DKAYLESS.DLG`), `SPRITE_IS_DEAD8001_Salamanders` `>8` (`LDGNMR1`–`3`, `LDGNMW`, `LDGNDEL2`, 10 active in `AR8001`), and `SPRITE_IS_DEAD8008_Salamanders` `>4` (`AR8001`, `AR8005`, `AR8011`, `LDDGNOM2`, `DGUELLO.DLG`, plus `L#DUSKYJ.DLG` if installed; 6 active in Guello's mines `AR8008`).
  - **Kresselack's Antechamber (`AR3503`):** Stretches wave timers to `48 s` and `+54 s` (with early advance after a 12 s guard if active hostiles are wiped early), prevents one spotted sentry from waking its entire wave early, adds crypt cries/dread horn and callout messages (`@4230`, `@4231`), and upgrades Wave 3 `SPKNIGHT` Spectral Knights (`68 HP, AC 2, THAC0 10, 2 APR`).
  - **100 % Bombardier Beetle eradication, deeper horde cuts, & lone apex encounters:** Removes every remaining `BEETBOMB` (`SPIN191` no-save stun/deafness) in `AR4001` and `AR4002`, thins `AR3601`–`AR3602`, `AR4001`–`AR4003`, `AR4005` (`-40` Yuan-ti/Histachii), `AR6001.INI` (`14` myconids + `6` ettins), `AR6002`, `AR7005` (`-34` trolls/yetis), and `AR8008`–`AR8009` (`-18` minotaurs/umber hulks) plus `AR4001`–`AR4003`/`AR4005` `.INI` spawns (`6 -> 2`). Upgrades `AR4004`/`AR4005` Yuan-ti Elites (`THAC0 9`) and `AR4005`'s High Torturer + Yuan-ti Champions (`HIGHTORT` Lv 10 Cleric, `YUCHAMP`/`CDYUCHAM` `94 HP, AC -1, THAC0 7, 3 APR`), and places compact "oh-shit" apex encounters in cleared spaces: `Broodmother Sword-Spider` (`CIE404`, `AR4001`), `Ancient Phase Matriarch` (`CIE405`, `AR4002`), `Barrow Wight-Lord` + `Risen Tomb-Necromancer` (`CIE406`–`407`, `AR4003`), `Ancient Glacier-Troll` (`CIE422`, `AR7005`), and `Labyrinth Minotaur-Lord` (`CIE423`, `AR8009`).
- **500 (Heart of Winter & Trials of the Luremaster):**
  - Recalibrates `CIE501`–`CIE533` effective AC (`-4..-6`), THAC0 (`-1..-4`), APR (`2.5–3`), and potion drops (1 max), removes the last `BEETBOMB` in `AR9801`, and thins 30 more repetitive undead across Watchknight Crypts (`AR9714`).

## v0.3.3 (2026-11-27)

- **420 (Dragon's Eye & Severed Hand quest kill counters):** Clears `ARE` actor flag bit `0x8` (*Override script name*) in `cie_place_actor` (and `actors_420/ar4002/*`, `actors_420/ar5403/*`) whenever the placed creature carries its own quest Death Variable (`Talonite` on `CIE401`–`CIE403` in `AR4002`, `ELVEN_SOLDIER` on `CIE413`–`CIE414` in `AR5403`) so kills increment `SPRITE_IS_DEAD*` reliably. Lowers quest kill thresholds to `> 6` / `< 7` (`Talonite` in `DEGENIA`, `DCALLIAN`, `DCAPVIL2`, `DCAPKID2`, `AR4001.BCS`, `AR4003.BCS`) and `> 11` (`ELVEN_SOLDIER` in `DKAYLESS.DLG`).
- **425 (Quest kill-counter hotfix component):** New standalone, idempotent repair component for existing `v0.3.0`–`v0.3.2` installations (replaces thresholds to `> 6` / `< 7` and `> 11`, clears `0x8` on any `CIE401`–`CIE403` in `AR4002` and `CIE413`–`CIE414` in `AR5403`, and ensures their CRE death variables are set).

## v0.3.2 (2026-11-22)

- **300 (Belhifet's final fight):** Restores Poquelin's base-game transformation shockwave dispel (`SPIN183` / `EEPOQCNG`) so parties cannot trivialize the finale by pre-buffing outside the church, while keeping Belhifet's Lv-26 Abjuration Dispel Magic (`CIEBELDI`), `0xE256` `BELHIFET` sprite, Lv 1–3 spell immunity (`CIEBELPR`), HP scaling, wave pacing, and teleport fix.
- **420 (Main campaign overhaul, Chapters 2–6):**
  - Replaces cookie-cutter 5-man squads with 6 asymmetric, lore-grounded encounters (`CIE401`–`CIE427`) using real multiclasses and SCS caster/combat AI: Talonite Plague Coven (`AR4002`: Cleric + 2x F/C + Venom-Troll with `Talonite` DV), Labelas Tower Shadowed Arcane Circle (`AR5104`: 2x F/M Bladesingers + Archmage + C/M Lorekeeper), Solonor Tower Martial Garrison (`AR5403`: 3x bow/sword Rangers + F/C War-Priest w/ *Dispel Magic*, `ELVEN_SOLDIER` DV), Pure Orog Shock-Guard (`AR6003`: 1x Warlord + 3x Berserkers), Kontik's Frostmaiden Sisterhood (`AR7004`: C/M + Druid starting `NEUTRAL` on `GNTEAM2`), and Kraken Society Operatives (`AR8007`: Illusionist-Envoy + F/M Spellsword + 2x F/T Nightblades).
  - Overhauls Kaylessa (`AR5401`) into a Lv 15 Elven Weapons Master (`175` HP, `AC -6`, `THAC0 2`, `4 APR`, bow+sword switching, `MINHPN9`), lowers quest kill thresholds (`DKAYLESS.DLG` >14, `DEGENIA`/`DCALLIAN`/`DCAPVIL2`/`DCAPKID2`/`AR4001`/`AR4003` >7/<8), and fixes `AR3301.INI` infinite staircase respawn (`CIE_AR3301_SPAWN`).
- **500 (Heart of Winter & Trials of the Luremaster):**
  - Repairs `Polar Bear Spirit` (`SPIN119`/`SPIN119A`/`IDPBSPRT`): makes `op324` unconditional (never gated behind `-5` save) including `RESIST_FEAR`, lowers save penalty `-5 -> -2` and Strength drain `-5 -> -3`, and adds full roar/Strength-drain feedback in the combat log (`@540`/`@541`).
  - Burial Isle (`AR9300`–`AR9400`): thins ~40% of repetitive `WIGHTBA`/`DROWNED` (sparing `Hjollder`, `Skaldar`, `Polar Bear Spirit`, `Young Ned`, `SHAMGHO`, `SHAMGN`, `Mebdinga`, `Vexing Thoughts`, and Mebdinga's honour guard), upgrades `SHAMGHO`, lowers rest interruption rates (`2/3`), and eliminates `AR9400.INI` infinite staircase respawns (`CIE_AR9400_SPAWN`) while preserving component `380` difficulty gates.
  - Gloomfrost & Sea of Moving Ice (`AR9500`–`AR9603`): deeper filler thinning and lower rest rates; rebuilds `CIE501` into a `Frost Giant War-Shaman` (`Fighter/Cleric` L15/15 in `GIANT_FROST` `0xE24F` look) casting AoE War-Chant Haste (`CIE5GHST`) alongside two `Frost Giant Jarls` (`CIE502`) on `AR9500`'s wide glacier plaza; replaces out-of-place humans in `AR9501`/`AR9601`/`AR9602`/`AR9603` with `Broodmother Remorhaz`, `Hoarfrost Elder Yeti` (`CIE510`), and a `Sahuagin` Royal Command (`CIE512`–`CIE514`) before `AR9604`.

## v0.3.1 (2026-11-22)

- **300 (Belhifet's final fight):** Restores Belhifet's base-game / IWD:EE / Siege of Dragonspear `BELHIFET` sprite (`0xE256`, `E256.INI`) and `belhif*` voice lines on `BELHIF.CRE`, overriding SCS 35.21 component `6510`'s Pit Fiend (`0x7F2E`) sprite swap.

## v0.3.0 (2026-11-21)

- **120 (Baldur's Gate spell rules and fixes):**
  - Dispel Magic (`SPWI323`, `SPPR303`), Remove Magic (`SPWI302`), Inquisitor Dispel (`SPCL231`), and Fiend Dispel Magic (`SPIN214`) use BG's caster-level check (`50%` base, `+5%` per level above / `-10%` below, `1%–99%`), including against summoned/created magical weapons, instead of IWD's unconditional 100% wipe. Collapses `SPPR303`'s self-cast wrapper to a level-1 real dispel, tags `NISHRUSU`/`HAKSU` as `SPECIFIC = 25`, leaves floor traps (`SPWI010`) untouched, and updates spell & scroll descriptions.
  - Minor Spell Deflection (`SPWI318`): deflects spell levels 1–4 only so *Breach* (5) and *Pierce Magic* (6) bypass it cleanly.
  - Non-stacking Spirit Armor (`SPWI414`), Reflected Image (`SPWI120`), and Mirror Image (`SPWI212` / `SPWI298`, mutually exclusive with Reflected Image via matching duration).
  - Area-of-effect `.PRO` type-3 damage bypasses Mirror Image (`save_type` bit 24).
  - Logical creature & True Seeing immunities on Web, Grease, Stinking Cloud, Spook (`STAT 118 TRUE_SIGHT > 0`, Golem, Undead), and Horror (Golem, Undead).
  - Universal school & full school/scroll usability for Find Familiar, Minor Sequencer, Contingency, Spell Sequencer, Spell Trigger, Chain Contingency, and Wish.
- **300 & 310 (Boss dispel updates):**
  - Belhifet (`300`): casts caster-level 26 Abjuration Dispel Magic (`CIEBELDI`, `BELHIF` levels 26/26/26), dangerous even to 3M+ XP HoW/TotLM parties yet blocked by *Spell Immunity: Abjuration*.
  - Yxunomei (`310`): casts caster-level 18 Abjuration Dispel Magic (`CIEYXUDI`, `TANARRI` levels 18/18/18), dangerous on Hard/Insane yet blocked by *Spell Immunity: Abjuration*.
- **360 (Poquelin in the Ascension Cave):** cave hit points lowered from `420` to `310` (escape at half = `155` damage).
- **420 (Main campaign overhaul, Chapters 2–6):**
  - Curated ~40–50% trash thinning across Chapters 2–6 (`AR3101`–`AR8007`, half of `AR5002` worg/goblin spawns, `AR6001.INI` myconids `63 -> 33`, 24/29 Marketh Palace thieves) while leaving every quest NPC, dialog actor, and quest death-variable (`#5104_DV`, `#PRST_DV`, `WTVERBET`, `NEOOROGC`, `Genek`) intact.
  - Five *Drasus* / *Iron Throne*-style named specialist squads (`CIE401`–`CIE429`): Talonite Inner Circle (`AR4002`), Fallen Elven War Council (`AR5104`), Orog Warlord Command (`AR6003`), Kontik's Aurilite Specialists (`AR7004`, starting `NEUTRAL` on `GNTEAM2`), and Kraken Society Elite (`AR8007`), plus Severed Hand tower/caster upgrades (`THAC0 6–8`, Lv 10–11 wizards/clerics) and `GIANTFN` (`2 APR`) / `WYRM` / `BIKNIGHT` upgrades maintaining `±2%` XP parity per chapter.
  - Fixes & encounter pacing: Kresselack's Antechamber (`AR3503`) 3-wave crypt awakening (0s / 27s / 54s); Terikan (`AR6005`–`AR6006`) `115` HP, innate Lv 1–3 spell immunity `CIELICIM` (allowing *Secret Word* Lv4 / *Breach* Lv5 while keeping vanilla `60s`/`120s` respawn timers), immediate `MYAREA` rally in `UDLICH1` + explicit tomb minion rally (excluding `Genek`); `TARNSEN` (`AR8001`) melee weapon/AI fix; `DGINA2.DLG` `SPRITE_IS_DEADMarketh` trigger repair.

## v0.2.2 (2026-11-08)

- Every component writes its decided encounter, whatever the game files hold: edited
  values, missing placements and occupied script slots no longer stop it, warn or skip
  it. The Idol always gets its three spells.
- Tests: data-only WeiDU fixtures for changed values, missing behaviour and embedded
  creatures, including a second install. A full Chriz Easy IWD lab install (139 of 139
  components) and a start test passed on 2026-11-08; the changed fights were not
  played.

## v0.2.1 (2026-11-07)

- 110: party banter starts only between living party members in one area. Stops a crash
  with the IWD Crossmod Banter Pack: its banter could pick a dead partner, and starting a
  dialogue with one crashes the game. Each pair now checks both partners; the chances of
  the banter, its weights and its timers stay. Needs no other mod and does nothing
  without that banter; install it after the pack.

## v0.2.0 (2026-11-04)

- 300: Belhifet's final fight. Immune to spell levels 1–3 instead of all levels,
  immune to fire again as in the base game (SCS lowers it to 50 %), protected from
  hold and paralysis (as the game's golems are) and from what would end the fight
  without taking his hit points, +2 weapons hit him, more hit
  points from Core Rules up (base game 350: 500, 625, 750; final values, SCS's
  staying power does not add to them), Improved Invisibility
  when he appears and Haste for 30 seconds out of every 42 from Core Rules up, his
  cornugons as a second wave below two
  thirds of his hit points (a third on Insane below one third) and fire immune
  again, no dispel at
  Poquelin's transformation, SCS 35.21's teleport pause repaired (as shipped he
  teleports every 6 seconds on average). The ending plays as in the base game.
  Works with and without SCS.
- 310: Yxunomei and her temple. Her three yuan-ti mages come when the fight with her
  starts (not when her archers first see the party) and walk to the party; as in the
  base game they stay only on Hard and Insane. Her two champions, if they still
  live, leave the torture chamber for her side when she appears. One round later
  two yuan-ti elites come into her room on Hard, three on Insane. The pentagram's
  traps in front of her go off only for the party. SCS 35.21's balor telekinesis,
  which IWD:EE lacks, no longer costs her a round of spells. Works with and without
  SCS.
- 320: the orog raid on Kuldahar. Once one raider or defender wakes, every Avenger
  wakes and the orogs come for the party. The three Marauders, the leaders, charge
  three rounds later after a war horn, with 70 hit points, two attacks per round and
  THAC0 10; the Avengers have 45 hit points. The orogs fight back against the town's
  defenders, raiders who never woke leave after four days like the others, and the
  town alarm no longer brings out a second, living Arundel. Works with and without
  SCS.
- 330: Joril's throne room. Joril has 185 hit points; he, his bodyguards and his guards
  use the Berserker rage of SCS's kit, the bodyguards cast their memorised Hold
  Person. When Gorg turns hostile, his eight winter wolves turn with him and come to
  him. The peaceful handover of Joril's badge no longer pays its experience twice.
  Works with and without SCS.
- 340: Maiden Ilmadia's forge. Ilmadia has 135 hit points and uses the abilities of
  the level-12 Blackguard SCS makes her (Aura of Despair, Poison Weapon three times,
  Absorb Health). Once she turns hostile, her fire giants and drow turn with her and
  the giants gather at her side; the drow bless the giants (component 200, or this
  one without it). Meeting the elementals and salamanders of an SCS team no longer
  turns the forge hostile before her dialogue, and SCS's giants check her death under
  her real name. Works with and without SCS.
- 350: the Idol. One spell per round instead of a random lethal spell every three
  seconds, each on its own cooldown and only at targets it can affect, no Power Word:
  Kill; Flame Strike only where its caster-level ability works. 225 hit points, it
  stays on its plinth. When it is attacked, the greater mummies and zombie lords
  around it come to it. The zombie lords' aura runs again, and each badge door counts
  once, so the counter can no longer lock the way to Poquelin. Works with and without
  SCS.
- 360: Poquelin in the Ascension Cave. 420 hit points (he escapes at half, so his
  waves now matter); below three quarters he jumps away, calls Fire Storm around
  himself, and the next wave comes at once. Nothing kills or removes him outright any
  more (that skipped his escape and the move to Easthaven), and his escape cutscenes
  find him by his placement's name. The finale's Poquelin is unchanged. Works with and
  without SCS.
- 370: Cryshal-Tirith. Pomab's five images carry his name. Each time the real Pomab is
  hit, he and every image left jump to other points and the images hide again what a
  revealing spell showed; between shots they keep their distance. His Cryshal Sentries
  go for whoever last attacked him and for enemies close to him, have 240 hit points and
  play dead for 10 seconds instead of 20 from Core Rules up. Every hit on him now removes
  an image (his own full heal could come first), his script reads the image counter, a
  sentry healed while it plays dead still stands up, and the sentries' caster targeting
  works. Works with and without SCS.
- 380: Mebdinga's barrow. Her wails come on time (her floating lines no longer push her
  cast timer back, and stop once she is hostile), and she runs from an attacker at most
  once every three rounds. When her team turns hostile, the barrow wight and drowned
  dead nearest to her join her team and come to her (two of each on Hard and Insane);
  she sends her War Cry to one of them, and the wailing virgins send theirs only to male
  allies that are not hasted yet. On Hard and Insane, once below half her hit points,
  she shows it and lets out an Undying Lament a round later. Hostile before the talk,
  she no longer stays immortal and the party learns of the soul. The barrow's spawn file
  runs again the ten difficulty gates SCS replaced with its team scripts. Works with and
  without SCS.
- 390: Icasaracht's lair. Icasaracht has 650 hit points (400), her soul gem 250 (150).
  The fallback for an Icasaracht who dies without her last-hit-point cutscene no longer
  creates a second gem and fills the gem's ring slot as the normal path does. SCS's
  second underpriestess gets the random items of the first; both lose their five
  attacks per round (a typo). Works with and without SCS.
- 400: Lord Maluradek. A party member he banishes to room 1 or 2 now wakes that room's
  four animated plates (only the plates themselves raised the alarm, and they appeared
  only once it was raised); the plates fight. 350 hit points (250). Below half his hit
  points all three rooms wake and he fights in melee between his spells. The first
  beholder holds still during the dance again, and he wears his immunity gloves (they sat in a
  quick slot, where they did nothing). Works with and without SCS.
- 410: the Luremaster. He opens the fight with his Improved Invisibility and, while he has
  spells, hops away by Dimension Door when an enemy reaches him (SCS had taken his hop
  script off; without SCS this replaces his hop after every spell). His Dispel Magic entry checks the spell he memorises, so his three Dispel
  Magic come. A fallen spectral hero brings its replacement again (up to six). Works with
  and without SCS.

## v0.1.0 (2026-10-28)

- 100: repairs SCS 35.21 caster AI on IWD:EE (Shadowed Elven Clerics without AI;
  a melee AI that runs before a caster AI).
- 200: enemy priests prepare when they first see the party: one self-protection on
  Core Rules (SCS precasts its own from Hard), one group blessing on Hard (priest
  level 7 and up) and Insane.
