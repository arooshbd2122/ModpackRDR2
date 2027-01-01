# Gun Tricks: Online Content Unlocker Compatibility Setup

A pre-configured setup for **RampageDev's Gun Tricks** tuned to run cleanly alongside **Sir Joseph's Enhanced Online Content Unlocker** (`Animations=1`). No broken trick animations, no stuck holsters, and no keybind collisions out of the box.

---

## What's Inside

1. **`GunTricks.asi`** - Pre-patched binary with adjusted default startup trick slots.
2. **`GunTricks.ini`** - Pre-configured hotkey settings (`Right Shift + Tab`) to keep the menu out of the way during gameplay.
3. **`info.md`** - Setup guide, exact changes, controls, and credits.

---

## What Was Changed

No new features, no injected scripts, and no altered gameplay logic. Only static startup defaults were adjusted so the mod works right away in a modded Story Mode loadout:

### 1. `GunTricks.asi` Defaults
* **Enabled on startup:** *Reverse Spin*, *Spin Up*, *Reverse Spin Up*, and *Alternating Flips* (all 4 work natively with Online Content Unlocker).
* **Disabled on startup:** *Shoulder Toss* and *Figure Eight Toss* (these two tend to glitch or fail to trigger when Online Content Unlocker is active).
* **Startup notification counter:** Adjusted from `0` to `5` to match the pre-configured trick state on first boot.

### 2. `GunTricks.ini` Keybinds
* **Menu hotkey set to `Right Shift + Tab`:** Keeps the customization menu from accidentally popping up mid-gunfight or clashing with other mod menus.

---

## How to Install

1. Make sure **ScriptHookRDR2 V2** and an ASI loader (`dinput8.dll`) are already in your Red Dead Redemption 2 root folder.
2. Drop both `GunTricks.asi` and `GunTricks.ini` straight into your Red Dead Redemption 2 root directory (next to `RDR2.exe`):
   ```text
   Red Dead Redemption 2\
   ├── GunTricks.asi
   └── GunTricks.ini
   ```
3. **Recommended setting:** If you use **Sir Joseph's Enhanced Online Content Unlocker**, set `Animations=1` in `SirJosephsOnlineContentUnlocker.ini`. That keeps all 4 gun tricks working while leaving vanilla Story Mode hogties, grapples, and melee untouched.

---

## Quick Controls

* **Start spinning:** Double-tap **Tab** (or your configured spin key) while holding a revolver or sawed-off shotgun.
* **Switch tricks:** Hold **Right-Click (Aim)** while spinning and press **`1`**, **`2`**, **`3`**, or **`4`** (or use **Mouse Scroll / Left & Right Click**).
* **Flourish holster:** Double-tap **Tab** while spinning to holster smoothly.
* **Open config menu:** Press **`Right Shift + Tab`** in-game to toggle tricks on/off or tweak controls.

---

## Credits & Note

* **Original Mod:** All credit goes strictly to **RampageDev**, creator of the original [Gun Tricks](https://nexusmods.com) mod for Red Dead Redemption 2.
* **Note:** This is not a fork or standalone mod, just a pre-configured distribution with safe startup defaults for modpack compatibility. You can always grab the unmodified original files directly from RampageDev's official mod page.