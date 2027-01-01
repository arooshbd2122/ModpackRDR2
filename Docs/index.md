# Aroosh’s RDR2 ModPack - Complete Mod Index

**THE WESTERN SANDBOX**

**Document status:** Final catalogue | **Last reviewed:** 30 December 2026

This is the ordered inventory for the collection. It is an index, not a substitute for each author’s installation instructions. The README contains the detailed compatibility notes, runtime matrix, known overlaps, save-data cautions and installation guidance.

## Collection totals

- **44 main entries** across seven categories. This total includes base runtimes, loaders, unlockers, fixes and gameplay/content mods.
- **1 optional entry** in Section 05: Custom Gang Mod.
- **3 optional overhauls** kept separate from the main installation.
- **2 mod-management utilities**, excluded from the main and optional counts.
- **48 main + optional entries** in the gameplay/loadout documentation (44 main + 1 optional mod + 3 optional overhauls).

> [!IMPORTANT]
> The list contains both gameplay mods and supporting infrastructure. ScriptHookRDR2 V2 is the base runtime; the compatibility-fixed ScriptHookRDR2DotNet-V2 is an additional .NET extension. They are not interchangeable. See [README note 1](README.md#note-1) and [note 14](README.md#note-14).

## 00 | Core & Foundation

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **ScriptHookRDR2 V2** | Base runtime for ASI plugins in this pack; alternative to Alexander Blade's ScriptHookRDR2 with a mod manager UI; Story Mode only. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1472) |
| 02 | **Rampage Trainer** | Trainer and in-game utility menu; earlier user testing was on the original AB runtime, so re-verify on ScriptHookRDR2 V2. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/233) |
| 03 | **Sir Joseph's Enhanced Online Content Unlocker** | Selected online-content unlocker; use one unlocker only. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/11649) |
| 04 | **Red Dead Offline** | Unlocks online-origin catalogue content for Story Mode; install before WhyEm RDO Edition. | [Author / download page](https://www.rdr2mods.com/downloads/rdr2/weapons/103-red-dead-offline/) |
| 05 | **WhyEm's DLC: Red Dead Offline Edition** | Content expansion variant built for Red Dead Offline; do not combine with other WhyEm variants. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/671) |
| 06 | **Lenny's Mod Loader (LML)** | Loader for LML data and replacement files. | [Author / download page](https://www.rdr2mods.com/downloads/rdr2/tools/76-lennys-mod-loader-rdr/) |
| 07 | **Sir Joseph's LML Startup Crash Fix** | Startup compatibility fix for LML-heavy setups. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/8928) |
| 08 | **ScriptHookRDR2DotNet-V2 (compatibility fix)** | Patched build of ScriptHookRDR2DotNet-V2 that fixes a boolean-return bug with ScriptHookRDR2 V2; requires ScriptHookRDR2 V2 as the base runtime. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/8977) |

## 01 | Player, Character & Animations

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Catalogue Improvements** | Catalogue and item presentation improvements. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/5440) |
| 02 | **Extended Player Animations** | Adds/reworks player animation options. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1420) |
| 03 | **A.E.M.: Authentic Euphoria Motions** | Euphoria/physics behaviour package; watch shared `physicstasks.ymt` replacements. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1675) |
| 04 | **Gun Tricks** | Adds weapon flourish/spinning features; requires online-content unlocker support. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/818) |
| 05 | **Kill Yourself 2.1** | Player animation/exit feature; T key overlaps with Take NPCs Hostage; enRAGE also uses T for a contextual telegraph-clerk interaction. | [Author / download page](https://www.rdr2mods.com/downloads/rdr2/scripts/417-kill-yourself/) |

## 02 | Gameplay, Combat & Law

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Duels** | Adds duel/challenge interactions. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/500) |
| 02 | **Rededrunk's Ultimate Combat Overhaul (AI Base only)** | Install the separate AI Base optional file instead of the main package; never mix both. AI Base focuses on enemy AI behaviour. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/5731) |
| 03 | **Crime and Law Rebalance and Enhancement** | Rebalances law, crime and witness behaviour. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/569) |
| 04 | **Masked (Bounty and Honor)** | Changes bounty/honor handling for masked crimes. This pack disables only the optional numeric honor readout in `Masked.ini` under `[HonorDisplay]`. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/8287) |
| 05 | **Kill Children** | Changes NPC interaction rules involving child NPCs; read the source page carefully. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/199) |
| 06 | **Drag NPCs** | Adds NPC dragging; inspect the exact installed INI for its configurable key. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1386) |
| 07 | **Take NPCs Hostage** | Hostage interaction; double-tap T overlaps with Kill Yourself, while enRAGE has a separate contextual T interaction. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1506) |
| 08 | **Seats** | Adds usable seating/interactions. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/474) |
| 09 | **enRAGE: Living World and Nemesis System** | Living-world and nemesis/event framework; early-access caveat and runtime alternatives apply. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/10967) |
| 10 | **Improved Wanted System** | Adds dynamic wanted-system behaviour/posters; V2 and LML are listed requirements. Known to throw errors for some users, so if your game is crashing, try disabling or removing this mod first. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/11343) |

## 03 | Crime, Money, Business & Activities

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Banks of the West: Bank Robberies and Death Rebalance** | Adds bank robberies and changes law/death consequences; check the installed INI for configurable behavior. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/7289) |
| 02 | **Buyable Properties** | Adds purchasable properties; listed dependency for Ranching. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/820) |
| 03 | **Jobs Mod** | Adds in-world jobs and clerk interactions. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1183) |
| 04 | **RDR: Contracts** | Adds contract missions; optional TieYourLasso integration requires v3.2.0+. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/421) |
| 05 | **Harlots** | Adds adult-themed NPC interactions; review source page and content preferences. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/3822) |
| 06 | **Casual Hookups** | Adds adult-themed relationship/encounter interactions; review source page and content preferences. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/7608) |
| 07 | **Love Story** | Adds a story/romance-oriented gameplay experience. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/3908) |
| 08 | **TieYourLasso: Hangman Edition** | Adds lasso/hanging interactions; optional integration with RDR: Contracts. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/197) |
| 09 | **Ranching** | Adds ranch ownership/management; depends on Buyable Properties and has runtime wording caveat. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/10268) |
| 10 | **Ultimate Hunting Camp Overhaul (UHCO)** | Adds upgradable hunting camp, vendors, processing, deliveries and legendary hunts. If the game is still crashing on load or the pack feels too heavy, you can safely remove `UHCO.asi`. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/10807) |

## 04 | Companions, Horses & Transportation

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Dog Companion** | Adds a companion dog; test alongside other follower systems. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/725) |
| 02 | **Immersive All-in-One Wagon** | Replaces the previous wagon setup as the mobile hunting/utility vehicle. Hold `H` to call it and press `Z` to open its menu; its config is generated at `Documents\Rockstar Games\Red Dead Redemption 2\hunting_wagon.ini`. Test it alongside Engine Fix and Improvements. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/11610) |
| 03 | **Horse Overhaul Mod** | Adds ambient horse coats and horse-system improvements; overlap with optional Care Overhaul needs testing. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/2607) |
| 04 | **Horse Eye Draw Distance Fix** | Visual/distance fix for horse eyes. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/5607) |
| 05 | **Ridgewood Horse Fence** | Adds a horse-fence location/interaction. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/7815) |
| 06 | **Instant Travel** | Adds fast-travel functionality; confirm exact installed version prompts. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/331) |

## 05 | World, Maps & Immersion

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Nuevo Paraíso: The Forgotten Frontier** | Archived project link, not an active creator-hosted page; original Nexus listing was removed after a rights-holder notice. Keep the included `=MexicoTrains=.asi` and `lml\RidingTheRails` files installed. Verify source/permissions before downloading. | [Archived project files](https://archive.org/details/nuevo-paraiso-the-forgotten-frontier) |

**Optional:** Custom Gang Mod adds gang creation/customisation and gang NPC features; test alongside Dog Companion. [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/1240)

## 06 | Performance, Fixes & Utilities

| # | Entry | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **Graphical Issues Fixes** | Collection of graphics/rendering fixes. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/3728) |
| 02 | **Engine Fix and Improvements: Stutter Begone** | Engine, memory and stability fixes; choose one periodic-stutter workaround. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/12140) |
| 03 | **Graphics.ytd Crash Fix** | Crash workaround for `graphics.ytd`-related issues. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/5250) |
| 04 | **Keyboard Input Lag Fix** | Targeted workaround for a specific Social Club keyboard-input issue; not a general keyboard repair. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/4490) |

## Optional Overhauls

These are intentionally optional because they make larger changes to survival, economy or wildlife simulation. Add them separately and test them after the core collection is stable.

| # | Optional overhaul | Purpose / important note | Source |
|---:|---|---|---|
| 01 | **RDR2 Care Overhaul: Player and Horse Care** | Adds player/horse needs and care systems. Its requirements list ScriptHookRDR2 V2 and LML; horse-lantern add-on has separate LITE requirement. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/10576) |
| 02 | **1899 Economy Overhaul** | Broadly adjusts purchase/sale values and payouts; balance-test against all business, banking and job systems. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/9116) |
| 03 | **T.W.O.: True Wildlife Overhaul** | Major wildlife behaviour/spawn overhaul. Current v2.3 is a `.cs` script; F4 journal, F6 toggle, Insert reload; avoid other animal-spawn overhauls and review runtime discrepancy. | [Author / download page](https://www.nexusmods.com/reddeadredemption2/mods/8215) |

## Mod-management utilities

These are desktop/file-management tools, not in-game mods. They are listed for convenience and are excluded from the counts above.

| # | Utility | Purpose | Source |
|---:|---|---|---|
| 01 | **CLEAN: Mod Remover and Holster** | Mod cleanup/removal utility. Use carefully and keep a backup before removing files. | [Nexus page](https://www.nexusmods.com/reddeadredemption2/mods/8084) |
| 02 | **Sir Joseph’s Fancy RDR2 Mod Manager** | Mod-management utility for enabling/disabling ASI and LML mods. | [Nexus page](https://www.nexusmods.com/reddeadredemption2/mods/10762) |

## Installation and compatibility cross-references

- [README](../README.md): overview, ordered install plan, optional pre-optimised `system.xml` preset note, detailed compatibility notes and before-you-install checklist.
- [Keybind reference](keybinds.md): documented keyboard/controller controls, configurable bindings and collision watch-list.
- [Legal, credits and permissions](legal.md): attribution, ownership, redistribution and disclaimer.

### Important integration points

- **Base runtime vs .NET extension:** ScriptHookRDR2 V2 is the base runtime for this pack. ScriptHookRDR2DotNet-V2 (8977 build) is an additional .NET scripting extension and requires it. Do not keep the original Alexander Blade hook in the same game folder.
- **Online-content unlocker:** use only one unlocker. Set `Animations=1` in `SirJosephsOnlineContentUnlocker.ini` for Gun Tricks while keeping vanilla Story Mode hogtie/grapple/melee mechanics intact; `Animations=2` can cause the RDO self-hogtie target-swap bug.
- **Red Dead Offline + WhyEm:** install Red Dead Offline before the matching WhyEm RDO Edition; do not mix WhyEm variants.
- **Periodic stutter fixes:** this collection uses Engine Fix’s built-in `CacheNetworkStateQueries` workaround. The standalone Periodic 5-Second Stutter Fix is excluded.
- **Unlocker configuration:** set `Animations=1` in `SirJosephsOnlineContentUnlocker.ini` to enable Gun Tricks while preserving vanilla Story Mode combat mechanics.
- **Keybinds:** T is used by Kill Yourself and Take NPCs Hostage, with an additional contextual T interaction in enRAGE. Optional T.W.O. uses F6, which is also the vanilla Photo Mode key.
- **Engine Fix and wagon:** use `CustomVramPoolMB = 0` for auto-calibration and recommend `PedMemoryBudgetMB = 320` for integrated GPUs/low-VRAM systems. Check the wagon call key (`H`) and wheel/minimap blip when testing compatibility.
- **Known error-prone mod:** Improved Wanted System has reported error and crash issues for some users. If your game is unstable, try disabling or removing it first before you dig into anything else.
- **Shared systems are not automatically file conflicts:** banking, law, horses, companions, animals, jobs and cargo have documented overlaps to test, but only confirmed incompatibilities are labelled as such in the README.

## Count and scope convention

The main total counts every entry in the seven main category tables, including runtime components and support utilities. Custom Gang Mod and the three optional overhauls (4 total) and the two mod-management utilities are counted separately; neither is folded into the 44-entry main total. The list records the selected collection, not every optional file or dependency offered by each author. Exact archive versions can change; check the linked page and the installed archive before updating.
