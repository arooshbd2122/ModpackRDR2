# Aroosh's RDR2 ModPack — Keybind Reference

**Scope:** all 59 main entries and all 3 optional overhauls in the current `mod-index.md` (62 entries total), including ScriptHookRDR2DotNet V2 and Cowboy Radio. The two mod-management utilities are listed separately at the end because they do not add in-game controls.

**Last reviewed:** 29 December 2026

**Research standard:** this is a documentation audit, not an in-game keylogger. A key is called a *documented default* only when the mod page, readme, or author documentation states it. “No dedicated bind documented” does **not** mean the mod has no interactions; it means I could not verify a separate mod-specific shortcut in the reviewed documentation. Such mods may use ordinary game prompts, interaction menus, or passive file changes. Always check the INI/config shipped with the exact downloaded version before changing controls.

**Controller note:** button labels are given as Xbox / PlayStation where the source identifies both. Keyboard controls are the primary reference.

---

## 00 | Core & Foundation

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Script Hook RDR2 | No gameplay hotkey. Base runtime dependency only. | N/A |
| ScriptHookRDR2DotNet V2 | No gameplay hotkey. Additional .NET scripting extension; it requires the Alexander Blade C++ Script Hook, .NET Framework 4.8+ and the Visual C++ 2019 x64 Redistributable. It does not replace the base hook. | N/A. [Project and requirements](https://github.com/Halen84/ScriptHookRDR2DotNet-V2) |
| Rampage Trainer | **F5** opens the trainer. Navigate with arrow keys or Numpad 8/2/4/6; Backspace or Numpad 0 goes back; Enter selects. | Xbox **RB + A** / PlayStation **R1 + X** opens it; D-pad navigates, B/Circle backs out, A/X selects. Opening key can be changed in `Settings.json` or the in-game settings. [Official Nexus docs](https://www.nexusmods.com/reddeadredemption2/mods/233?tab=docs) |
| Sir Joseph's Enhanced Online Content Unlocker | No gameplay hotkey. Features are toggled in `SirJosephsOnlineContentUnlocker.ini`; changes require a restart. | N/A. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/11649) |
| Red Dead Offline | No dedicated keybind documented; adds catalogue/content data. | N/A |
| WhyEm's DLC: Red Dead Offline Edition | No dedicated keybind documented; adds catalogue/content data. | N/A |
| Lenny's Mod Loader (LML) | No gameplay hotkey. Loader/tool. | N/A |
| Sir Joseph's LML Startup Crash Fix | No gameplay hotkey. Startup fix. | N/A |

## 01 | Player, Character & Animations

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| John Marston Restoration Project | No dedicated keybind documented; model/animation changes. | N/A |
| Catalogue Improvements | No dedicated keybind documented; catalogue/UI changes. | N/A |
| Extended Player Animations | No dedicated keybind documented; animation replacements and additions are passive. | N/A |
| A.E.M.: Authentic Euphoria Motions | No dedicated keybind documented; LML physics/animation file changes. | N/A |
| Gun Tricks | **Double-tap TAB** to start spinning; tap **TAB** again to stop/holster. Press **1–4** to select an equipped trick. **Ctrl + TAB** opens settings. The menu-open key is configurable in the mod INI; the spin key is changed through the game's key bindings. | Gamepad supported; the page describes the same feature but does not provide a separate universal button map. [Author documentation](https://www.nexusmods.com/reddeadredemption2/mods/818?tab=docs) |
| Kill Yourself 2.1 | With a one-handed gun equipped: tap **T** for the quick animation; hold **T** for the Billy Midnight animation; **K** triggers the manual animation. While targeting an NPC, **O** selects that NPC, then perform an animation. Keys/features are configurable in `KillYourself.ini`. | With a one-handed gun out, press **D-pad Right**. To select an NPC, target them and press D-pad Right, then stop targeting to see the prompt. [Author page](https://www.rdr2mods.com/downloads/rdr2/scripts/417-kill-yourself/) |

## 02 | Gameplay, Combat & Law

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Duels | **G** is reported as the challenge key after antagonising an NPC (hold G in the older Shtivi release). The linked Nexus page is the older Duels mod; verify the prompt and `Duels.ini` in the exact installed build before relying on this. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/500) · [community guide describing G](https://steamcommunity.com/sharedfiles/filedetails/?id=3407834137) | No reliable controller mapping confirmed in the reviewed page. |
| Rededrunk's Ultimate Combat Overhaul | No dedicated keybind documented for the selected overhaul package. Its gameplay changes are primarily configuration/file based. | N/A |
| Crime and Law Rebalance and Enhancement | No dedicated mod-specific hotkey documented; law changes are passive. | N/A |
| Masked (Bounty and Honor) | No dedicated hotkey documented; use the game's normal mask/identity controls. | Vanilla controls. |
| Kill Children | No dedicated keybind documented in the reviewed mod listing. | Not documented. |
| Drag NPCs | The scripted version includes `DragPeds_Scripted_Config.ini`, which allows the keyboard bindings for dragging/shoving to be changed. The current public page confirms configurability and controller support but does **not** clearly state the default keyboard key; do not assume it is the key from a similarly named “Drag NPCs Forcibly” mod. [Author's mod page and configuration discussion](https://www.rdr2mods.com/downloads/rdr2/scripts/278-drag-npcs/) | Controller support is included; exact default button not confirmed in the current page. |
| Take NPCs Hostage | **Double-tap T** near an NPC while a pistol/revolver is equipped. | **Double-tap Right Stick**. [Current v2.0 instructions](https://www.nexusmods.com/reddeadredemption2/mods/1506?BH=1) |
| Seats | Approach a usable seat and **hold the on-screen prompt key** to sit. Hold the same prompt again to stand, or use a movement key. This is a contextual game prompt, not a separate fixed global hotkey. | Follow the on-screen interaction prompt. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/474) |
| enRAGE: Living World and Nemesis System | **F11** opens the menu; **TAB** changes menu views (hold to search); **I** interrogates a targeted NPC; **T** at a telegraph clerk opens telegram interaction; **O** in the menu opens Settings; **C** in the menu cycles name cards; **Alt + F11** opens all settings; **F11**, then **G**, reopens the welcome guide. Menu key is configurable, including key combinations. [Current author controls](https://www.nexusmods.com/reddeadredemption2/mods/10967) | Double-tap **D-pad Right** opens the menu; D-pad Up interrogates; Start opens Settings; View changes views; other menu mappings are shown in the author's current control list. |
| Improved Wanted System | No dedicated keybind documented in the reviewed page; wanted-system changes are passive/configuration-driven. | N/A |

## 03 | Crime, Money, Business & Activities

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Banks of the West: Bank Robberies and Death Rebalance | No global menu hotkey found. The robbery clerk prompt defaults to `INPUT_INTERACT_OPTION1` (`RobberyPromptInput` in the INI); this is a contextual interaction binding and can be changed in the INI. | Uses the game's contextual prompt. [Author configuration](https://www.nexusmods.com/reddeadredemption2/mods/7289) |
| Buyable Properties | No dedicated global hotkey documented; property purchases/interactions use in-world prompts. | Contextual prompt. |
| Selling Guns | No dedicated global hotkey documented; use the gunsmith interaction added by the mod. | Contextual prompt. |
| Jobs Mod | No dedicated global hotkey confirmed in the reviewed documentation; job access is through in-world job interactions/prompts. | Contextual prompt. |
| RDR: Contracts | No dedicated global hotkey documented; contract access is through its in-world interaction/mission flow. | Contextual prompt. |
| Harlots | No dedicated global hotkey documented in the reviewed page; interaction is context-based. | Contextual prompt. |
| Casual Hookups | No dedicated global hotkey documented in the reviewed page; interaction is context-based. | Contextual prompt. |
| Love Story | No dedicated global hotkey documented in the reviewed page; interaction/dialogue is context-based. | Contextual prompt. |
| TieYourLasso: Hangman Edition | No separate global hotkey verified in the reviewed documentation; use the mod's contextual lasso/hanging prompts. | Contextual prompt. |
| Western Invest + Stew Pot | Current v3 changelog lists **E / D-pad Right** for Western Invest; **K** for bank withdrawal; **J** for stew recipes; **F8** to switch the Stew Pot renderer. Earlier builds may differ; check the installed version's INI. [Current author page/changelog](https://www.nexusmods.com/reddeadredemption2/mods/11044) | D-pad Right opens Western Invest. Other actions are primarily keyboard-configurable; confirm the current INI for controller equivalents. |
| Ranching | No dedicated global hotkey confirmed in the reviewed documentation; ranch interactions are prompt/menu based. | Contextual prompts. |
| Hunting Service | No global hotkey documented; request hunts through station clerks/postmasters and use the resulting contextual prompts. | Contextual prompts. |
| HeartLand Ranch | **E** at the deed post east of Valentine station to buy the homestead. **F6** opens the ranch menu; Left/Right changes section, Up/Down selects, Enter confirms, Backspace goes back. All keys can be changed in `HeartlandsRanch.ini`. [Current author page](https://www.nexusmods.com/reddeadredemption2/mods/11385) | No separate controller map listed in the reviewed instructions. |
| Ultimate Hunting Camp Overhaul | No global camp-menu hotkey: the mod activates automatically and most interactions use contextual prompts near vendors. Mouse/keyboard menus: left-click selects, right-click backs out, middle mouse changes a multi-option selection. Default menu keys: **Enter** accept, **Backspace** back, **W/A/S/D** navigate. These INPUT controls are configurable in `UHCO.ini`. [Author controls](https://www.nexusmods.com/reddeadredemption2/mods/10807) | **A / X** accept, **B / Circle** back, D-pad navigates. |

## 04 | Companions, Horses & Transportation

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Dog Companion | No separate global hotkey documented. Pet a dog and activate the **Bond** prompt to recruit it; use normal whistle and contextual prompts for dog commands. | Contextual prompts; normal whistle control calls the dog. [Author page](https://www.nexusmods.com/reddeadredemption2/mods/725) |
| Companion System | No dedicated global hotkey documented. Recruit gang members using the prompt; target a companion to access its command menu and other prompts. | Contextual prompts; controller is supported. [Author page](https://www.nexusmods.com/reddeadredemption2/mods/1065) |
| Ultimate Wagon: Balloon: Garages: Jobs Overhaul | **Version caveat:** v2.0+ moves most actions to contextual prompts. Hold **Right Mouse Button** on foot to reveal the Wagon Menu; **Space** activates the menu prompt. While seated in a vehicle, **R** claims it and **F** disowns it (both configurable in the INI). In menus: arrows navigate, Enter accepts, Backspace backs out. Some vehicle-specific actions have their own prompts; for example, **F** toggles high beams. Do not rely on older pre-v2 hotkeys if using a newer build. [Current author instructions](https://www.nexusmods.com/reddeadredemption2/mods/7264) | Hold **LT** to reveal prompts; **A** activates the menu; **X** claims and **B** disowns; D-pad navigates and B backs out. |
| Horse Overhaul Mod | No dedicated hotkey documented; horse changes are passive/handled through normal horse interactions. | Vanilla horse controls. |
| Horse Eye Draw Distance Fix | No gameplay keybind; visual fix. | N/A |
| Ridgewood Horse Fence | No dedicated global hotkey documented; use the fence's normal in-world interaction prompt. | Contextual prompt. |
| Instant Travel | No dedicated keybind confirmed in the reviewed documentation; check the installed version's menu/prompt instructions. | Not confirmed. |
| Trains Restored | No dedicated gameplay hotkey documented; restores railway/train functionality. | N/A |
| Unbridled | **F9** opens the horse menu when standing by your horse. **U** while focused on the horse, or holding the whistle while looking at it, opens horse commands. [Author page](https://www.nexusmods.com/reddeadredemption2/mods/12456) | Hold **LB** and press **D-pad Right** for the menu; **LB + D-pad Left** opens commands. |

## 05 | World, Maps & Immersion

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Custom Gang Mod | No dedicated global keybind documented; gang management/actions are handled through the mod's in-world features. | Not documented. |
| Cabin at the Lake | No gameplay hotkey; map/world placement mod. | N/A |
| Nuevo Paraíso: The Forgotten Frontier | No gameplay hotkey documented; map/world expansion. | N/A |
| Red Dead Presence | No gameplay hotkey; Discord Rich Presence runs passively. | N/A |
| Random Events Mod (REM) | **F12** opens the mod menu. | **RB + X** opens the menu. Controller menu key can be changed in the INI. [Current author page](https://www.nexusmods.com/reddeadredemption2/mods/9379) |
| Cowboy Radio | Hold **T** to open the radio wheel; **Enter** skips the current song; **LMB / RMB** adjusts volume. `open_key` and `skip_key` are configurable in `CowboyRadio.ini`. Set `media_player_mode = true` for on-foot radio use (off by default). [Current v1.1.1 author page](https://www.nexusmods.com/reddeadredemption2/mods/11288) | Hold **RB + X** (Xbox) / **R1 + Square** (PlayStation) to open; **L3** skips; D-pad Left/Right adjusts volume. |

## 06 | Navigation & Interface

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Useful Radar: Improved Waypoint System | Hold **ALT** (the game's Show Info / Change Radar Mode binding) to enter Radar Mode. While active: left-click a marker to set/remove a waypoint; **G** shows/hides options; **M** toggles Minimal Mode; **N** toggles Always Show. The radar activation key follows the game's Show Info / Change Radar Mode binding and can be changed in the game controls. [Current author page](https://www.nexusmods.com/reddeadredemption2/mods/12304) | Hold **D-pad Down** to enter Radar Mode; **R2** selects/deselects markers; **R3** opens options; **LB/L1** toggles Minimal Mode; **RB/R1** toggles Always Show. |

## 07 | Performance, Fixes & Utilities

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Graphical Issues Fixes | No gameplay hotkey; visual fix package. | N/A |
| Engine Fix and Improvements: Stutter Begone | No gameplay hotkey; performance/engine fix. | N/A |
| Graphics.ytd Crash Fix | No gameplay hotkey; crash-fix plugin. | N/A |
| Keyboard Input Lag Fix | No gameplay hotkey; input-lag workaround plugin. | N/A |
| Periodic 5-Second Stutter Fix | No gameplay hotkey; background performance fix. | N/A |

## Optional Overhauls

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| RDR2 Care Overhaul: Player and Horse Care | No dedicated global hotkey confirmed in the reviewed page; care/camp features use the mod's contextual prompts and normal game interactions. | Contextual prompts. |
| 1899 Economy Overhaul | No dedicated global hotkey documented; economy changes are passive/configuration-driven. | N/A |
| T.W.O.: True Wildlife Overhaul | **F4** opens the hunter's journal (press again to change page/close); **F6** enables/disables the mod; **Insert** reloads the script after editing settings. F4 and F6 can be changed in `TrueWildlifeOverhaul.cs`. F9 is intentionally left unused. [Current v2.3 author controls](https://www.nexusmods.com/reddeadredemption2/mods/8215) | Controller equivalents are not specified in the current control list. |

## Keybind conflicts and watch-list

These are the conflicts worth addressing before enabling the whole pack. A shared key is a *potential input collision*, not automatically a crash or a guaranteed failure; context and input handling matter.

| Key | Mods | Assessment / recommendation |
|---|---|---|
| **T** | Kill Yourself 2.1; Take NPCs Hostage; Cowboy Radio; enRAGE (contextual) | **Three shared defaults plus one contextual use.** Kill Yourself uses tap/hold T; Hostage uses double-tap T; Cowboy Radio opens its wheel while T is held. enRAGE uses T at a telegraph clerk. Rebind Cowboy Radio or another T action in its INI before using all three; test the clerk prompt separately. |
| **F6** | HeartLand Ranch; T.W.O. | **Confirmed shared default.** HeartLand Ranch opens its ranch menu; T.W.O. toggles wildlife overhaul on/off. Rebind one before enabling both. |
| **F11** | enRAGE | enRAGE uses F11 by default. Its menu key is configurable (including combinations such as Shift+F9 or Ctrl+End); check for any other installed script using F11. |
| **F12** | Random Events Mod | REM uses F12 by default. No second F12 binding is documented among this pack's confirmed controls. |
| **F9** | Unbridled; T.W.O. | Unbridled opens its menu with F9. T.W.O. explicitly leaves F9 unused to avoid a known conflict with Ped Damage Overhaul; no direct conflict between these two is documented. |
| **G** | Useful Radar; Duels | Useful Radar uses G for its options while Radar Mode is active. The older Duels mod is reported to use G to challenge an NPC. This is context-dependent; if both actions misfire, rebind one. |
| **E** | Western Invest; HeartLand Ranch | Western Invest uses E for its supported post-office interface; HeartLand Ranch uses E at its deed post. These are location/context-specific, so this is not a confirmed collision in normal use. |
| **TAB** | Gun Tricks; vanilla game | Gun Tricks double-taps TAB to spin and uses Ctrl+TAB for settings. Check the game's normal TAB action and any other script using TAB. |
| **ALT** | Useful Radar; vanilla game | Useful Radar inherits the game's Show Info / Change Radar Mode key (ALT by default). Changing that vanilla binding also changes the radar activation key. |

### Other contextual controls worth knowing

- **UHCO uses WASD** for its custom menus. These controls apply while its menu is active; they are not a permanent movement remap.
- **Ultimate Wagon uses R/F** for claim/disown while seated in a vehicle. These are configurable and context-bound.
- **Banks of the West** binds the robbery clerk interaction to `INPUT_INTERACT_OPTION1` by default; this is a contextual prompt, not a global shortcut.
- **Drag NPCs** has a configurable keyboard binding, but the current public documentation does not establish the default for the exact version in this pack. Inspect `DragPeds_Scripted_Config.ini` rather than borrowing a key from a different drag mod.

## Mod-management utilities (listed separately from the 62 main/optional entries)

| Utility | Keybind status |
|---|---|
| CLEAN: Mod Remover and Holster | Desktop/file-management utility; no in-game keybind. |
| Sir Joseph's Fancy RDR2 Mod Manager | Desktop/file-management utility; no in-game keybind. |

---

## Research notes and source links

The key mappings above were checked against the current author documentation where available. Cowboy Radio controls are from its v1.1.1 page. ScriptHookRDR2DotNet V2 is an additional .NET scripting extension, not a base-hook replacement, and has no gameplay hotkey. The most detailed control references are:

- [Rampage Trainer — Nexus documentation](https://www.nexusmods.com/reddeadredemption2/mods/233?tab=docs)
- [Gun Tricks — Nexus documentation](https://www.nexusmods.com/reddeadredemption2/mods/818?tab=docs)
- [Kill Yourself 2.1 — RDR2Mods](https://www.rdr2mods.com/downloads/rdr2/scripts/417-kill-yourself/)
- [Take NPCs Hostage — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/1506)
- [Drag NPC's — RDR2Mods](https://www.rdr2mods.com/downloads/rdr2/scripts/278-drag-npcs/)
- [Seats — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/474)
- [enRAGE — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/10967)
- [Banks of the West — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/7289)
- [Western Invest + Stew Pot — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/11044)
- [HeartLand Ranch — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/11385)
- [Ultimate Hunting Camp Overhaul — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/10807)
- [Ultimate Wagon — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/7264)
- [Dog Companion — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/725)
- [Companion System — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/1065)
- [Unbridled — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/12456)
- [Random Events Mod — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/9379)
- [Useful Radar — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/12304)
- [T.W.O. — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/8215)
- [Cowboy Radio — Nexus](https://www.nexusmods.com/reddeadredemption2/mods/11288)
- [ScriptHookRDR2DotNet V2 — GitHub](https://github.com/Halen84/ScriptHookRDR2DotNet-V2)

For entries marked “no dedicated keybind documented”, I reviewed the linked mod listing and available public description/documentation but did not find a reliable separate hotkey to record. That status should be upgraded if the installed archive's README/INI reveals a key not stated on the public page.
