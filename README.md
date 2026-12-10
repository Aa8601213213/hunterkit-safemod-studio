# HunterKit SafeMod Studio — Zero-Residue MHWilds/World Mod Switcher & Crash Doctor

[![Get HunterKit on itch.io](https://img.shields.io/badge/Get_HunterKit_on_itch.io-%248.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/hunterkit-safemod-studio)
[![Platform Windows 10/11](https://img.shields.io/badge/Platform-Windows_10%2F11_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://yjynkiaw.itch.io/hunterkit-safemod-studio)
[![Pure NTFS Hardlinks](https://img.shields.io/badge/Architecture-Pure_NTFS_Hardlinks_(0_Hooks)-2EA44F?style=for-the-badge)](https://yjynkiaw.itch.io/hunterkit-safemod-studio)
[![GitHub Issues](https://img.shields.io/badge/Feedback_%26_Support-GitHub_Issues-24292F?style=for-the-badge&logo=github)](https://github.com/Aa8601213213/hunterkit-safemod-studio/issues)

> **100% pure filesystem NTFS hardlink mod switcher for *Monster Hunter Wilds* & *Monster Hunter: World*.**  
> **1-Click Pure Vanilla (`<0.2s`, `0` residue) • Capcom Patch Black-Screen Crash Doctor • 40+ Skill Encyclopedia & Talisman Max-Roll Evaluator.**

![HunterKit SafeMod Studio Banner](./itch_banner_en_1280x720.png)

---

## Keep Your Monster Hunter Root 100% Clean for Online Co-op & Title Updates

Dropping mods straight into your Monster Hunter folder leads to **leftover `.pak` / `dinput8.dll` residue**, broken online co-op sessions, and **instant black-screen crashes every time Capcom ships a Title Update**.

**HunterKit SafeMod Studio** solves this using **pure Win32 NTFS hardlinks (`CreateHardLinkW`)**—keeping every mod isolated in `ModsVault/<ModName>/` so you can flip between a full modded profile and **100% Pure Vanilla** in under **0.2 seconds** with **zero extra disk space**.

👉 **[Download HunterKit SafeMod Studio on itch.io ($8.99 One-Time)](https://yjynkiaw.itch.io/hunterkit-safemod-studio)**

---

## Key Features

### 1. Zero-Residue NTFS Hardlink Mounting (`CreateHardLinkW`)
- Stores mods cleanly inside `ModsVault/<ModName>/` on the same NTFS drive and hardlinks them into the game directory—**0 extra disk space** and **no Administrator privileges required**.
- **Automatic `.pak` Patch Renumbering:** Sequentially assigns `re_chunk_000.pak.sub_000.pak.patch_001.pak` (and `patch_002.pak`, etc.) without ever modifying or overwriting Capcom's base game archives.

### 2. 1-Click Pure Vanilla Mode (`<0.2s`, Verified 0 Residue)
- Heading into online co-op or prepping for a new Capcom Title Update? Click **Pure Vanilla** to unmount every mod link in `<0.2s` and run an automated **0-residue verification** across your game folder.
- Restore your complete hunting mod stack in one click afterward.

### 3. Capcom Patch Black-Screen & Conflict Doctor
- Scans `natives/` and `reframework/` across all enabled mods to catch silent file collisions before launch.
- Audits **`Game.exe` vs `dinput8.dll` timestamps** to detect outdated **REFramework** DLLs that cause instant post-patch crashes, safely quarantines stale DLLs, and creates local save backup snapshots.

### 4. 40+ Skill Encyclopedia & Talisman Max-Roll Evaluator (`F11` EN/中文)
- Built-in bilingual (**English ↔ 简体中文**, `F11` instant toggle) reference covering **40+ core combat & utility skills**.
- Evaluates talisman rolls against max caps and **equivalent Lv2 / Lv3 Decoration slot value**, grading drops with clear **`S / A / B / C`** ratings.

---

## 100% Safe & Compliant — Pure Filesystem Only

<img src="./itch_cover_630x500.png" alt="HunterKit SafeMod Studio Cover" width="380" align="right" />

- **Pure NTFS filesystem operations only** (`CreateHardLinkW` / file hashing / timestamp checks)
- **0 memory injection**, **0 game `.exe` binary patching**, **0 internet telemetry**
- Standalone Windows 10 / 11 (64-bit) portable utility — no bloat, no ads, no subscriptions.

<br clear="all" />

---

## Quick FAQ

**Q: Does NTFS hardlinking duplicate gigabytes of `.pak` mod files?**  
No. An NTFS hardlink points directly to the same file data on disk—mounting a 10 GB texture pack uses **0 bytes** of extra SSD space.

**Q: Why does a Capcom patch cause a black screen on launch?**  
Usually an outdated `dinput8.dll` (REFramework) or stale `re_chunk_000.pak...patch_XXX.pak` conflict from before the Title Update. HunterKit's **Crash Doctor** compares `Game.exe` vs `dinput8.dll` build timestamps, flags mismatches, and quarantines stale DLLs automatically.

**Q: Need help or want to request support for new skills/talisman formulas?**  
Open a ticket in **[GitHub Issues](https://github.com/Aa8601213213/hunterkit-safemod-studio/issues)**.

---

<div align="center">

[![Download HunterKit on itch.io](https://img.shields.io/badge/Download_HunterKit_on_itch.io-%248.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/hunterkit-safemod-studio)

</div>
