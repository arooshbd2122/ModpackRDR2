# Aroosh's RDR2 ModPack - Keybind Reference

**Scope:** all 44 main entries and 4 optional entries in the current mod index (48 entries total), including ScriptHookRDR2 V2 and the ScriptHookRDR2DotNet-V2 compatibility build. The two mod-management utilities are listed separately at the end because they do not add in-game controls.

**Last reviewed:** 30 December 2026

**Research standard:** this is a documentation audit, not an in-game keylogger. A key is called a *documented default* only when the mod page, readme, or author documentation states it. "No dedicated bind documented" does **not** mean the mod has no interactions; it means I could not verify a separate mod-specific shortcut in the reviewed documentation. Such mods may use ordinary game prompts, interaction menus, or passive file changes. Always check the INI/config shipped with the exact downloaded version before changing controls.

**Controller note:** button labels are given as Xbox / PlayStation where the source identifies both. Keyboard controls are the primary reference.

---

## 00 | Core & Foundation

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| ScriptHookRDR2 V2 | **Shift + F12** opens and closes the V2 mod-manager interface, but only if its interface is enabled in `ScriptHookConfig.ini`. The 8977 compatibility page says to set interface and other specific features to `false`, so the default pack setup should not rely on this key. **Ctrl + R** unloads all V2 mods and reloads them (per the V2 troubleshooting article). **F3** is used in the Bandit Hideouts docs as a mod-specific disable toggle, not a V2 key. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/1472) · [Troubleshooting article](https://www.nexusmods.com/reddeadredemption2/articles/555) | N/A |
| ScriptHookRDR2DotNet-V2 (compatibility fix, nexusmods 8977) | No gameplay hotkey. Additional .NET scripting extension; it requires ScriptHookRDR2 V2 as the base runtime, .NET Framework 4.8+ and the Visual C++ 2019 x64 Redistributable. Patched build; replaces the older DotNet V2 files. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/8977) · [Upstream project](https://github.com/Halen84/ScriptHookRDR2DotNet-V2) | N/A |
| Rampage Trainer | **F5** opens the trainer. Navigate with arrow keys or Numpad 8/2/4/6; Backspace or Numpad 0 goes back; Enter selects. | Xbox **RB + A** / PlayStation **R1 + X** opens it; D-pad navigates, B/Circle backs out, A/X selects. Opening key can be changed in `Settings.json` or the in-game settings. [Official Nexus docs](https://www.nexusmods.com/reddeadredemption2/mods/233?tab=docs) |
| Sir Joseph's Enhanced Online Content Unlocker | No gameplay hotkey. Set `Animations=1` in `SirJosephsOnlineContentUnlocker.ini` to enable Gun Tricks while keeping vanilla Story Mode hogtie/grapple/melee mechanics; do not use `Animations=2`, which can trigger the RDO self-hogtie target-swap bug. Restart after changing the file. | N/A. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/11649) |
| Red Dead Offline | No dedicated keybind documented; adds catalogue/content data. | N/A |
| WhyEm's DLC: Red Dead Offline Edition | No dedicated keybind documented; adds catalogue/content data. | N/A |
| Lenny's Mod Loader (LML) | No gameplay hotkey. Loader/tool. | N/A |
| Sir Joseph's LML Startup Crash Fix | No gameplay hotkey. Startup fix. | N/A |

## 01 | Player, Character & Animations

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Catalogue Improvements | No dedicated keybind documented; catalogue/UI changes. | N/A |
| Extended Player Animations | No dedicated keybind documented; animation replacements and additions are passive. | N/A |
| A.E.M.: Authentic Euphoria Motions | No dedicated keybind documented; LML physics/animation file changes. | N/A |
| Gun Tricks | **Double-tap TAB** to start spinning; tap **TAB** again to stop/holster. Press **1-4** to select an equipped trick. **Ctrl + TAB** opens settings. The menu-open key is configurable in the mod INI; the spin key is changed through the game's key bindings. | Gamepad supported; the page describes the same feature but does not provide a separate universal button map. [Author documentation](https://www.nexusmods.com/reddeadredemption2/mods/818?tab=docs) |
| Kill Yourself 2.1 | **Recommended pack configuration:** keep the default `MANUAL_MODE=K`, set `MULTI_MODE=-` (maps to **Insert**), and set `MAKE_NPCS_KILL_THEMSELVES_ENABLED=0` in `KillYourself.ini` (defaults: **K**, **T**, and `1`). Use one ASCII character for `MULTI_MODE`; the INI parser reads only its first character (`-` = ASCII `45` / **Insert**). With a one-handed gun equipped, **K** triggers the manual animation, while **Insert** triggers the quick/Billy Midnight animations (and NPC target mode on **O** remains disabled unless `MAKE_NPCS_KILL_THEMSELVES_ENABLED=1` is enabled). | With a one-handed gun out, press **D-pad Right**. To select an NPC, target them and press D-pad Right, then stop targeting to see the prompt. [Author page](https://www.rdr2mods.com/downloads/rdr2/scripts/417-kill-yourself/) |

## 02 | Gameplay, Combat & Law

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Duels | **G** is reported as the challenge key after antagonising an NPC (hold G in the older Shtivi release). The linked Nexus page is the older Duels mod; verify the prompt and `Duels.ini` in the exact installed build before relying on this. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/500) · [community guide describing G](https://steamcommunity.com/sharedfiles/filedetails/?id=3407834137) | No reliable controller mapping confirmed in the reviewed page. |
| Rededrunk's Ultimate Combat Overhaul (AI Base only) | No dedicated keybind documented for the selected AI Base package. Its gameplay changes are primarily configuration/file based. | N/A |
| Crime and Law Rebalance and Enhancement | No dedicated mod-specific hotkey documented; law changes are passive. | N/A |
| Masked (Bounty and Honor) | The optional honor-value readout can be triggered with **Left Alt**; this pack disables it through `[HonorDisplay] Enabled=0` in `Masked.ini`. | The readout can also be triggered with **D-pad Down**; its display is disabled in this pack while masked bounty/honor protection remains enabled. |
| Kill Children | No dedicated keybind documented in the reviewed mod listing. | Not documented. |
| Drag NPCs | The scripted version includes `DragPeds_Scripted_Config.ini`, which allows the keyboard bindings for dragging/shoving to be changed. The current public page confirms configurability and controller support but does **not** clearly state the default keyboard key; do not assume it is the key from a similarly named "Drag NPCs Forcibly" mod. [Author's mod page and configuration discussion](https://www.rdr2mods.com/downloads/rdr2/scripts/278-drag-npcs/) | Controller support is included; exact default button not confirmed in the current page. |
| Take NPCs Hostage | **Double-tap T** near an NPC while a pistol/revolver is equipped. | **Double-tap Right Stick**. [Current v2.0 instructions](https://www.nexusmods.com/reddeadredemption2/mods/1506?BH=1) |
| Seats | Approach a usable seat and **hold the on-screen prompt key** to sit. Hold the same prompt again to stand, or use a movement key. This is a contextual game prompt, not a separate fixed global hotkey. | Follow the on-screen interaction prompt. [Mod page](https://www.nexusmods.com/reddeadredemption2/mods/474) |
| enRAGE: Living World and Nemesis System | **F11** opens the menu; **TAB** changes menu views (hold to search); **I** interrogates a targeted NPC; **T** at a telegraph clerk opens telegram interaction; **O** in the menu opens Settings; **C** in the menu cycles name cards; **Alt + F11** opens all settings; **F11**, then **G**, reopens the welcome guide. Menu key is configurable, including key combinations. [Current author controls](https://www.nexusmods.com/reddeadredemption2/mods/10967) | Double-tap **D-pad Right** opens the menu; D-pad Up interrogates; Start opens Settings; View changes views; other menu mappings are shown in the author's current control list. |
| Improved Wanted System | No dedicated keybind documented in the reviewed page; wanted-system changes are passive/configuration-driven. | N/A |

## 03 | Crime, Money, Business & Activities

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Banks of the West: Bank Robberies and Death Rebalance | No global menu hotkey found. The robbery clerk prompt defaults to `INPUT_INTERACT_OPTION1` (`RobberyPromptInput` in the INI); this is a contextual interaction binding and can be changed in the INI. | Uses the game's contextual prompt. [Author configuration](https://www.nexusmods.com/reddeadredemption2/mods/7289) |
| Buyable Properties | No dedicated global hotkey documented; property purchases/interactions use in-world prompts. | Contextual prompt. |
| Jobs Mod | No dedicated global hotkey confirmed in the reviewed documentation; job access is through in-world job interactions/prompts. | Contextual prompt. |
| RDR: Contracts | No dedicated global hotkey documented; contract access is through its in-world interaction/mission flow. | Contextual prompt. |
| Harlots | No dedicated global hotkey documented in the reviewed page; interaction is context-based. | Contextual prompt. |
| Casual Hookups | No dedicated global hotkey documented in the reviewed page; interaction is context-based. | Contextual prompt. |
| Love Story | No dedicated global hotkey documented in the reviewed page; interaction/dialogue is context-based. | Contextual prompt. |
| TieYourLasso: Hangman Edition | No separate global hotkey verified in the reviewed documentation; use the mod's contextual lasso/hanging prompts. | Contextual prompt. |
| Ranching | No dedicated global hotkey confirmed in the reviewed documentation; ranch interactions are prompt/menu based. | Contextual prompts. |
| Ultimate Hunting Camp Overhaul | No global camp-menu hotkey: the mod activates automatically and most interactions use contextual prompts near vendors. Mouse/keyboard menus: left-click selects, right-click backs out, middle mouse changes a multi-option selection. Default menu keys: **Enter** accept, **Backspace** back, **W/A/S/D** navigate. These INPUT controls are configurable in `UHCO.ini`. [Author controls](https://www.nexusmods.com/reddeadredemption2/mods/10807) | **A / X** accept, **B / Circle** back, D-pad navigates. |

## 04 | Companions, Horses & Transportation

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Dog Companion | No separate global hotkey documented. Pet a dog and activate the **Bond** prompt to recruit it; use normal whistle and contextual prompts for dog commands. | Contextual prompts; normal whistle control calls the dog. [Author page](https://www.nexusmods.com/reddeadredemption2/mods/725) |
| Immersive All-in-One Wagon | Hold **H** to call the wagon; press **Z** to open its menu. Its configuration file is generated at `Documents\Rockstar Games\Red Dead Redemption 2\hunting_wagon.ini`. Test the call key and wheel/minimap blip alongside Engine Fix and Improvements. | Check the installed version's prompts and configuration. [Author page](https://www.nexusmods.com/reddeadredemption2/mods/11610) |
| Horse Overhaul Mod | No dedicated hotkey documented; horse changes are passive/handled through normal horse interactions. | Vanilla horse controls. |
| Horse Eye Draw Distance Fix | No gameplay keybind; visual fix. | N/A |
| Ridgewood Horse Fence | No dedicated global hotkey documented; use the fence's normal in-world interaction prompt. | Contextual prompt. |
| Instant Travel | No dedicated keybind confirmed in the reviewed documentation; check the installed version's menu/prompt instructions. | Not confirmed. |

## 05 | World, Maps & Immersion

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Nuevo Paraíso: The Forgotten Frontier | No gameplay hotkey documented; map/world expansion. Keep its own train plugin and `lml\RidingTheRails` files installed. | N/A |
| Custom Gang Mod (optional) | No dedicated global keybind documented; gang management/actions are handled through the mod's in-world features. | Not documented. |

## 06 | Performance, Fixes & Utilities

| Mod | Keyboard controls / status | Controller / configuration |
|---|---|---|
| Graphical Issues Fixes | No gameplay hotkey; visual fix package. | N/A |
| Engine Fix and Improvements: Stutter Begone | No gameplay hotkey; performance/engine fix. | N/A |
| Graphics.ytd Crash Fix | No gameplay hotkey; crash-fix plugin. | N/A |
| Keyboard Input Lag Fix | No gameplay hotkey; input-lag workaround plugin. | N/A |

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
| **T** | Take NPCs Hostage; enRAGE (contextual) | Take NPCs Hostage uses double-tap T; enRAGE uses T at a telegraph clerk. Kill Yourself 2.1 is moved off T by setting `MULTI_MODE=-` (ASCII 45, **Insert**) in `KillYourself.ini`. |
| **F6** | T.W.O.; vanilla Photo Mode | T.W.O. uses F6 to toggle the wildlife overhaul, which is also the vanilla Photo Mode key on the documented keyboard layout. If this causes accidental toggles, change T.W.O.'s key in `TrueWildlifeOverhaul.cs`. |
| **F11** | enRAGE | enRAGE uses F11 by default. Its menu key is configurable (including combinations such as Shift+F9 or Ctrl+End); check for any other installed script using F11. |
| **Shift + F12** | ScriptHookRDR2 V2 (interface, if enabled) | V2's mod-manager interface opens with Shift + F12 only when its interface is enabled. The 8977 compatibility page says to disable interface features, so this key should be inactive in the recommended setup. If you enable the interface, check that it does not collide with anything else. |
| **Ctrl + R** | ScriptHookRDR2 V2 | Unloads all V2 mods and reloads them. Useful for debugging. Make sure nothing else you use relies on Ctrl + R. |
| **TAB** | Gun Tricks; vanilla game | Gun Tricks double-taps TAB to spin and uses Ctrl+TAB for settings. Check the game's normal TAB action and any other script using TAB. |

### Other contextual controls worth knowing

- **UHCO uses WASD** for its custom menus. These controls apply while its menu is active; they are not a permanent movement remap.
- **Immersive All-in-One Wagon** uses **H** to call the wagon and **Z** to open its menu. Check the wheel/minimap blip if the call key does not appear to work.
- **Banks of the West** binds the robbery clerk interaction to `INPUT_INTERACT_OPTION1` by default; this is a contextual prompt, not a global shortcut.
- **Drag NPCs** has a configurable keyboard binding, but the current public documentation does not establish the default for the exact version in this pack. Inspect `DragPeds_Scripted_Config.ini` rather than borrowing a key from a different drag mod.

## Mod-management utilities (listed separately from the 48 main/optional entries)

| Utility | Keybind status |
|---|---|
| CLEAN: Mod Remover and Holster | Desktop/file-management utility; no in-game keybind. |
| Sir Joseph's Fancy RDR2 Mod Manager | Desktop/file-management utility; no in-game keybind. |

---

## Research notes and source links

The key mappings above were checked against current author documentation where available. ScriptHookRDR2DotNet-V2 (8977 build) is an additional .NET scripting extension, not a base-hook replacement, and has no gameplay hotkey. Masked's optional honor readout is disabled in this pack, so its Left Alt / D-pad Down display trigger is listed for reference only. The most detailed control references are:

- [ScriptHookRDR2 V2 - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/1472)
- [ScriptHookRDR2DotNet-V2 compatibility fix - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/8977)
- [Rampage Trainer - Nexus documentation](https://www.nexusmods.com/reddeadredemption2/mods/233?tab=docs)
- [Gun Tricks - Nexus documentation](https://www.nexusmods.com/reddeadredemption2/mods/818?tab=docs)
- [Kill Yourself 2.1 - RDR2Mods](https://www.rdr2mods.com/downloads/rdr2/scripts/417-kill-yourself/)
- [Take NPCs Hostage - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/1506)
- [Drag NPC's - RDR2Mods](https://www.rdr2mods.com/downloads/rdr2/scripts/278-drag-npcs/)
- [Seats - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/474)
- [enRAGE - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/10967)
- [Banks of the West - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/7289)
- [Ultimate Hunting Camp Overhaul - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/10807)
- [Immersive All-in-One Wagon - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/11610)
- [Dog Companion - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/725)
- [Masked (Bounty and Honor) - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/8287)
- [T.W.O. - Nexus](https://www.nexusmods.com/reddeadredemption2/mods/8215)

For entries marked "no dedicated keybind documented", I reviewed the linked mod listing and available public description/documentation but did not find a reliable separate hotkey to record. That status should be upgraded if the installed archive's README/INI reveals a key not stated on the public page.
