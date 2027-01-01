# Red Dead Redemption 2 | Troubleshooting & Fixes

A practical troubleshooting guide for common Red Dead Redemption 2 issues on PC, including crashes, graphics errors, launcher problems, performance issues, and mod-related conflicts.

This guide covers both the vanilla game and modded installations. Not every fix works on every system, so follow the instructions for the specific issue you are experiencing.

---

## Table of Contents

1. [Before You Start](#1-before-you-start)
2. [Graphics Errors](#2-graphics-errors)
   - [ERR_GFX_STATE](#err_gfx_state)
   - [ERR_GFX_INIT](#err_gfx_init)
   - [Unknown Error FFFFFFFF](#unknown-error-ffffffff)
   - [Graphics API Problems](#graphics-api-problems)
3. [Crashes and Launch Problems](#3-crashes-and-launch-problems)
   - [Exited Unexpectedly](#exited-unexpectedly)
   - [Game Crashes on Startup](#game-crashes-on-startup)
   - [Game Fails to Launch After Installing Mods](#game-fails-to-launch-after-installing-mods)
   - [Script Hook Errors](#script-hook-errors)
4. [Launcher and Account Errors](#4-launcher-and-account-errors)
   - [Error Code 18](#error-code-18)
   - [Error Code 1005](#error-code-1005)
   - [Activation or Entitlement Errors](#activation-or-entitlement-errors)
   - [Insufficient Permissions](#insufficient-permissions)
5. [Performance Problems](#5-performance-problems)
   - [Stuttering and Freezing](#stuttering-and-freezing)
   - [Intermittent Crashes and Virtual Memory](#intermittent-crashes-and-virtual-memory)
6. [Modded Game Troubleshooting](#6-modded-game-troubleshooting)
   - [LML Mods Not Loading](#lml-mods-not-loading)
   - [Conflicting ASI Loaders](#conflicting-asi-loaders)
   - [Finding a Problematic Mod](#finding-a-problematic-mod)
7. [General Recovery Steps](#7-general-recovery-steps)
8. [Useful Support Resources](#8-useful-support-resources)

---

## 1. Before You Start

Before changing files or reinstalling anything, try these basic checks:

- Restart your PC and try launching the game again.
- Make sure Windows and your graphics drivers are up to date.
- Check whether Rockstar Games Launcher has an update waiting.
- Verify that your game installation is intact through your launcher.
- If you recently installed a mod, temporarily remove it and test the game.
- Check whether your issue occurs in vanilla Story Mode or only with mods enabled.

**Important:** Back up your save files and important configuration files before making changes.

Your save files are normally located in:

`Documents\Rockstar Games\Red Dead Redemption 2\Profiles`

Your graphics settings are located in:

`Documents\Rockstar Games\Red Dead Redemption 2\Settings`

Do not delete your Profiles folder when troubleshooting graphics or launch problems.

---

## 2. Graphics Errors

### ERR_GFX_STATE

**What it means:**

The game has encountered a graphics-related error. It can be associated with graphics drivers, the selected graphics API, or corrupted shader and pipeline cache files.

**Fix 1: Switch the Graphics API**

Rockstar recommends trying DirectX 12 if the game is crashing while using Vulkan.

1. Launch RDR2.
2. Open Settings > Graphics.
3. Set Advanced Settings to Unlocked.
4. Change Graphics API from Vulkan to DirectX 12.
5. Save your settings without immediately restarting when prompted.
6. Return to the main menu and close the game.
7. Launch it again.

If DirectX 12 causes problems on your system, you can test Vulkan instead.

**Fix 2: Clear the Shader Pipeline Cache**

1. Close RDR2 and Rockstar Games Launcher.
2. Navigate to:

   `Documents\Rockstar Games\Red Dead Redemption 2\Settings`

3. Delete files beginning with `sga_`.
4. Leave `system.xml` and your Profiles folder untouched.
5. Launch the game again.

The game will regenerate its cache files.

**Fix 3: Try the `-ignorepipelinecache` Launch Argument**

Some players have reported that this argument helps with Vulkan pipeline cache-related crashes.

Add the following to your launch options:

`-ignorepipelinecache`

- Steam: Right-click RDR2 > Properties > General > Launch Options.
- Rockstar Games Launcher: Settings > Red Dead Redemption 2 > Launch Arguments.
- Epic Games: Settings > Red Dead Redemption 2 > Additional Command Line Arguments.

This is a workaround, not a guaranteed fix. Remove it if it makes no difference or causes other problems.

**Fix 4: Update Graphics Drivers**

Install the latest compatible driver for your GPU. If the issue began immediately after a driver update, testing a previous stable driver may also be worthwhile.

**Fix 5: Disable Fullscreen Optimizations**

1. Locate `RDR2.exe` in your game installation folder.
2. Right-click it and select Properties.
3. Open the Compatibility tab.
4. Enable Disable fullscreen optimizations.
5. Apply the changes and test the game.

Rockstar also recommends testing administrator privileges as part of this troubleshooting process.

**Intel Iris Xe Note:**

Intel integrated graphics systems may require additional troubleshooting.

A reported workaround for some Iris Xe systems is:

1. Open the RDR2 Settings folder.
2. Delete the `sga_*` cache files.
3. Add `-ignorepipelinecache` to the launch arguments.
4. Test Vulkan as the graphics API.

This is a system-specific workaround, not an official Intel Iris Xe fix. If it does not help, test DirectX 12 instead.

You can also check whether `asyncComputeEnabled` is set to `false` in `system.xml` if you are investigating an unstable graphics configuration. Treat this as an experimental setting rather than a guaranteed solution.

### ERR_GFX_INIT

**What it means:**

The game failed to initialize its graphics device.

**Possible fixes:**

1. Update your graphics drivers.
2. Try switching between Vulkan and DirectX 12.
3. Close the game and Rockstar Games Launcher.
4. Navigate to:

   `Documents\Rockstar Games\Red Dead Redemption 2\Settings`

5. Delete the files in the Settings folder except `system.xml`.
6. Restart Rockstar Games Launcher and try launching the game again.

**Warning:** Resetting the settings files can remove your custom graphics configuration. Back up the folder first.

If the issue continues, check your `system.xml` graphics settings.

### Unknown Error FFFFFFFF

**What it means:**

This error can have several causes, including external audio devices, outdated graphics drivers, and graphics API configuration problems.

**Possible fixes:**

1. Update your graphics drivers.
2. If you recently changed your headset, speakers, or audio device, try disconnecting them before launching the game.
3. Once the game has started, reconnect your audio device.
4. Try switching between Vulkan and DirectX 12.
5. If you changed the graphics API manually, delete the `sga_*` cache files in the Settings folder.
6. Launch the game again.

Do not assume that this error always points to a graphics card problem. Audio devices can also be involved.

### Graphics API Problems

RDR2 supports two graphics APIs:

- Vulkan
- DirectX 12

Neither is universally better. Stability and performance can vary depending on the GPU, driver version, and system configuration.

To change the API manually:

1. Close RDR2.
2. Open:

   `Documents\Rockstar Games\Red Dead Redemption 2\Settings\system.xml`

3. Find the graphics API setting.
4. Change the value between:

   `kSettingAPI_Vulkan`

   and

   `kSettingAPI_DX12`

5. Save the file.
6. Delete the `sga_*` cache files in the same folder.
7. Launch the game.

Always test one API at a time. Do not repeatedly change graphics settings while the game is running.

---

## 3. Crashes and Launch Problems

### Exited Unexpectedly

**What it means:**

The game has closed unexpectedly, often during startup.

Rockstar identifies outdated graphics drivers as one of the common causes.

**Possible fixes:**

1. Update your GPU drivers.
2. Run `RDR2.exe` as administrator.
3. Disable fullscreen optimizations.
4. Verify the integrity of your game files.
5. Temporarily remove mods and test the vanilla game.
6. Check whether your antivirus software has quarantined or blocked a required game file.

If the game works without mods, investigate your mod installation before reinstalling the entire game.

### Game Crashes on Startup

If RDR2 closes before reaching the main menu:

1. Restart your PC.
2. Make sure Rockstar Games Launcher is fully updated.
3. Verify your game files.
4. Check your graphics drivers.
5. Remove recently installed mods or plugins.
6. Test the game without mods.

If you recently changed `system.xml`, restore your backup or reset the graphics configuration.

Do not immediately delete the entire game installation. Most startup issues can be investigated without reinstalling everything.

### Game Fails to Launch After Installing Mods

A recently installed mod may have introduced a conflict, overwritten an important file, or installed an incompatible dependency.

Try the following:

1. Remove the most recently installed mod.
2. Check whether it requires Script Hook, LML, or another dependency.
3. Check whether it includes alternative files that should not be installed together.
4. Inspect your game directory for duplicate or outdated loader files.
5. Test the game again.

If you cannot identify the problem, temporarily remove all mods and test a clean installation.

If vanilla RDR2 launches successfully, reinstall your mods gradually and test between installations.

### Script Hook Errors

Script Hook allows compatible script mods to interact with the game.

Problems can occur when:

- The installed Script Hook version does not support the current game build.
- A mod requires ScriptHookRDR2 V2 but the original version is installed.
- A required dependency is missing.
- Two incompatible versions of a plugin are installed.
- A game update has made an older Script Hook version incompatible.

**Possible fixes:**

1. Check the mod's requirements.
2. Confirm which Script Hook version it requires.
3. Install the correct version.
4. Check whether the mod requires additional frameworks or libraries.
5. Check the Script Hook release page for compatibility with your current game build.

Do not assume that every mod works with both the original Script Hook and ScriptHookRDR2 V2.

---

## 4. Launcher and Account Errors

### Error Code 18

**What it means:**

Rockstar identifies this error as a graphics API initialization problem.

**Fix:**

1. Close RDR2.
2. Navigate to:

   `Documents\Rockstar Games\Red Dead Redemption 2\Settings`

3. Open `system.xml` using Notepad.
4. Find the graphics API value.
5. Change:

   `kSettingAPI_Vulkan`

   to:

   `kSettingAPI_DX12`

6. Save the file.
7. Launch the game again.

If the error continues, try clearing the `sga_*` cache files.

### Error Code 1005

**What it means:**

Rockstar identifies Error 1005 as a communication problem between your PC and Rockstar Games services.

**Possible fixes:**

1. Check your internet connection.
2. Make sure Rockstar Games Launcher is online.
3. Check whether your firewall or antivirus is blocking Rockstar Games services.
4. Add the Rockstar Games Launcher and Social Club to your firewall's allowed applications if they have been incorrectly blocked.
5. Run the launcher as administrator.
6. Verify your game files.

Do not permanently disable your firewall or antivirus. Use specific exceptions where necessary.

### Activation or Entitlement Errors

**What it means:**

The Rockstar Games Launcher cannot properly verify your ownership or account entitlement.

**Possible fixes:**

1. Close RDR2 and Rockstar Games Launcher.
2. Restart the launcher and sign in again.
3. Check that you are using the account that owns the game.
4. Verify the game files.
5. If the issue persists, use the launcher's Delete Local Profile option and sign in again.

**Important:** Deleting the local launcher profile does not delete your Rockstar account or saved games, but you will need to sign in again.

### Insufficient Permissions

If you receive an error stating that RDR2.exe cannot launch because of insufficient permissions:

1. Close the game and Rockstar Games Launcher.
2. Right-click Rockstar Games Launcher.
3. Open Properties > Compatibility.
4. Enable Run this program as an administrator.
5. Repeat the process for `RDR2.exe`.
6. Launch the game again.

If the issue persists, check whether your Windows account has permission to access the game installation directory.

---

## 5. Performance Problems

### Stuttering and Freezing

RDR2 can experience stuttering for several reasons, including graphics drivers, CPU limitations, background applications, and launch arguments.

**Possible fixes:**

1. Update your graphics drivers.
2. Close unnecessary background applications.
3. Check whether the game is using the intended GPU.
4. Remove unnecessary launch arguments and test again.
5. Lower demanding graphics settings if your hardware is struggling.
6. Check whether the issue occurs in both vanilla and modded gameplay.

Rockstar has also documented a stuttering issue involving certain NVIDIA drivers and systems with four-core or six-core CPUs. Its troubleshooting advice includes updating drivers and removing existing launch arguments.

### Intermittent Crashes and Virtual Memory

Windows virtual memory can affect game stability.

Rockstar specifically warns that manually configured page-file settings can contribute to intermittent RDR2 crashes.

If you have manually changed your page-file settings:

1. Open Windows System Properties.
2. Select Advanced.
3. Under Performance, select Settings.
4. Open the Advanced tab.
5. Under Virtual Memory, select Change.
6. Enable Automatically manage paging file size for all drives.
7. Apply the changes and restart Windows.

If Windows already manages virtual memory automatically, there is no need to change it.

---

## 6. Modded Game Troubleshooting

This section is particularly relevant to players using Lenny's Mod Loader, Script Hook, ASI plugins, and other modifications.

### LML Mods Not Loading

If an LML mod does not appear in-game:

1. Make sure Lenny's Mod Loader is installed correctly.
2. Check that the `lml` folder is in the RDR2 root directory.
3. Confirm that `vfs.asi` is present in the game root.
4. Check that the mod has been extracted into the correct folder.
5. Make sure multi-part mods retain their original folder structure.
6. Check the mod's requirements and installation instructions.
7. Inspect the LML log for loading errors.

Some LML packages require their original named folder and `install.xml` to remain intact. Do not extract every file into `lml\stream`.

### Conflicting ASI Loaders

ASI plugins require a compatible ASI loader.

Common loader files include:

- `version.dll`
- `dinput8.dll`

Some installations or mods provide alternative loader files. Installing incompatible or outdated versions can prevent the game from launching.

**Possible fixes:**

1. Check which ASI loader your installation requires.
2. Remove duplicate or outdated loader files.
3. Make sure the remaining loader is compatible with your Script Hook installation.
4. Check whether a recently installed mod replaced an existing loader file.
5. Test the game again.

Do not blindly delete both files. Some mod setups rely on a specific loader configuration.

### Finding a Problematic Mod

If the game crashes only when mods are enabled, use a controlled testing process.

1. Back up your current mod installation.
2. Temporarily disable all mods.
3. Launch the game and test vanilla Story Mode.
4. If vanilla works, enable a small group of mods.
5. Launch the game again.
6. Repeat until the problem returns.
7. Narrow down the problematic mod or combination.

Pay particular attention to:

- Mods that edit the same game files.
- Duplicate versions of the same mod.
- Mods with missing dependencies.
- Outdated Script Hook requirements.
- LML packages with conflicting files.
- Mods that have alternative installation options.

**Load Order Matters**

Some LML packages overwrite files from other packages. An incorrect load order can cause certain modifications to behave incorrectly or conflict with one another.

Use the recommended load order supplied with your mod collection. Correctly arranging LML packages can help reduce conflicts and improve stability, although it cannot guarantee that every crash will be prevented.

### Modpack-specific checks

For this collection, confirm these settings and interactions when diagnosing a modded-game issue:

- In `SirJosephsOnlineContentUnlocker.ini`, use `Animations=1`. It enables Gun Tricks animations while preserving vanilla Story Mode hogtie, grapple and melee behavior. Do not use `Animations=2`; it can cause the RDO self-hogtie target-swap bug.
- In `EngineFixAndImprovements.ini`, we recommend `CustomVramPoolMB = 0` for automatic VRAM calibration. On integrated GPUs and low-VRAM systems, try `PedMemoryBudgetMB = 320`.
- Test Immersive All-in-One Wagon alongside Engine Fix and Improvements. Hold `H` to call the wagon, then check whether the wagon wheel/minimap blip appears. If either does not work, temporarily disable Engine Fix and retest to isolate a compatibility issue. The wagon config is generated at `Documents\Rockstar Games\Red Dead Redemption 2\hunting_wagon.ini`; its menu opens with `Z`.
- If the game is still crashing on load or the modpack feels too heavy, you can safely remove Ultimate Hunting Camp Overhaul (`UHCO.asi`).

---

## 7. General Recovery Steps

If none of the specific fixes work, use this order of operations.

1. Restart your PC.
2. Update Windows, your GPU drivers, and Rockstar Games Launcher.
3. Verify the integrity of RDR2's game files.
4. Back up your saves and configuration files.
5. Test the game without mods.
6. If vanilla works, investigate the mod installation.
7. If vanilla also crashes, investigate drivers, graphics settings, launcher problems, and Windows configuration.
8. Contact Rockstar Support if the problem persists.

**Avoid doing all fixes at once.**

Change one thing at a time and test the game after each change. This makes it much easier to identify what actually resolved the issue.

---

## 8. Useful Support Resources

The following resources contain official troubleshooting instructions and additional information.

| Resource | Link |
| :--- | :--- |
| Rockstar PC General Troubleshooting | https://support.rockstargames.com/articles/7k3sHjFYuEoYtCld89usin/rdr2-on-pc-general-troubleshooting |
| ERR_GFX_STATE | https://support.rockstargames.com/articles/7n3mPnDq5ld6M6KIXboneC/red-dead-redemption-2-on-pc-crashing-with-err-gfx-state-error |
| ERR_GFX_INIT | https://support.rockstargames.com/articles/2MQafAtBWiOUJrPDLx5I2U/err-gfx-init-error-when-launching-red-dead-redemption-2-on-pc |
| Unknown Error FFFFFFFF | https://support.rockstargames.com/articles/7xzxylRbekL5tPKLaVhJbJ/red-dead-redemption-2-error-code-ffffffff |
| Exited Unexpectedly | https://support.rockstargames.com/articles/2qjn6j48MfhpmlfEuaLAZt/red-dead-redemption-2-on-pc-exited-unexpectedly |
| Error Code 18 | https://support.rockstargames.com/articles/6FcwRakW7gmXS7MS1jdeF9/rockstar-games-error-code-18 |
| Error Code 1005 | https://support.rockstargames.com/articles/mYBXIDmxRAvgk1rQwoGI2/rockstar-games-error-code-1005 |
| Virtual Memory Crashes | https://support.rockstargames.com/articles/3TKMgmvWSN1rB3xdBKgHRS/red-dead-redemption-2-on-pc-crashing-under-custom-virtual-memory-settings |
| Graphics Stuttering | https://support.rockstargames.com/articles/2v5wa21psSNMmxIWGyMGcW/graphics-stuttering-or-stalling-in-red-dead-redemption-2-on-pc |
| Rockstar Support | https://support.rockstargames.com/ |

---

**Final Note**

RDR2 can behave differently across hardware configurations, graphics drivers, game versions, and mod installations. A fix that works on one PC may not work on another.

Always check the requirements of your installed mods and use the troubleshooting steps that match your particular issue. Back up important files before making changes.
