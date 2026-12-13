# Yakuza‑Kiwami‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0369a1?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0891b2?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-2563eb?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

> **DISCLAIMER**
> The tools and scripts in this repository are intended solely for educational purposes, personal use, or to enhance the gaming experience within the confines of the game’s terms of service. Modifying game files or using cheat codes may result in unintended behavior, corrupt saves, or loss of progress. The authors accept no responsibility for any damage or loss that may occur from using these utilities.

---

## Table of Contents

- [Introduction](#introduction)
- [Feature Set](#feature-set)
- [Hotkeys Table](#hotkeys-table)
- [Installation Guide](#installation-guide)
- [Supported Versions](#supported-versions)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)

---

## Introduction

Yakuza Kiwami is a celebrated action‑adventure title that offers a rich narrative and fast‑paced combat. Many players seek a way to experiment with the game’s mechanics or simply to enjoy the experience from a fresh angle. The Yakuza‑Kiwami‑Cheats repository delivers a lightweight, user‑friendly utility that injects a variety of in‑game modifications at runtime, all activated with convenient keyboard shortcuts.

The utility is built on top of the official game engine, leverages the existing memory layout, and respects the integrity of the original assets. It is a pure client‑side enhancement – no server‑side changes, no network traffic manipulation, and no violation of the game’s licensing terms beyond the scope of personal enjoyment.

---

## Feature Set

| Category | Description |
|----------|-------------|
| **Gameplay Tweaks** | Adjust health, stamina, or experience points on the fly. |
| **Combat Enhancements** | Unlimited combo chains, auto‑aim, or invincibility frames. |
| **Economic Adjustments** | Instant cash bonuses, shop price discounts, or free item acquisition. |
| **Environmental Controls** | Toggle day/night cycle, weather conditions, or NPC density. |
| **Camera & Movement** | Free camera rotation, speed modifiers, or teleportation to key locations. |
| **Debug & Developer Tools** | Display memory addresses, log runtime events, or monitor frame rates. |
| **Customizable Hotkeys** | Assign any key or key combination to any action via a simple configuration file. |

Each feature is implemented as a small, isolated patch that the utility applies to the game process. The patches are non‑destructive; they revert automatically when the game closes, ensuring that the original binaries remain untouched.

---

## Hotkeys Table

Below is a reference table for the default key assignments. Users may edit the `config.yaml` file to remap these keys to better suit their workflow.

| Action | Default Key | Notes |
|--------|-------------|-------|
| **Toggle Health Regen** | `F1` | Restores full health instantly. |
| **Toggle Stamina Regen** | `F2` | Replenishes stamina bar. |
| **Enable Unlimited Combos** | `F3` | Allows continuous combo execution. |
| **Grant Invincibility** | `F4` | Player becomes immune to damage. |
| **Instant Cash Bonus** | `F5` | Adds 1,000,000 yen to the player’s wallet. |
| **Activate Auto‑Aim** | `F6` | Locks the crosshair on the nearest enemy. |
| **Toggle Day/Night** | `F7` | Switches between day and night cycles. |
| **Show Frame Rate** | `F8` | Displays FPS counter on screen. |
| **Teleport to Gokoku‑Yashiki** | `F9` | Instantly moves the player to the main house. |
| **Open Debug Console** | `F10` | Launches a command line interface for advanced queries. |
| **Exit Utility** | `Esc` | Safely stops the utility and restores original memory. |

*The default configuration is designed to avoid conflicts with in‑game controls. However, if you encounter a key conflict, simply change the binding in `config.yaml`.*

---

## Installation Guide

1. **Prerequisites**
 - Windows 10 or later (64‑bit).
 - The official Yakuza Kiwami executable (`YakuzaKiwami.exe`) installed via Steam, GOG, or a legitimate retail copy.
 - .NET Runtime 6.0 or newer (included in the installer).

2. **Download the Repository**
 - Clone the repository or download the ZIP archive and extract it to a convenient location, e.g., `C:\YakuzaKiwamiCheats`.

3. **Launch the Utility**
 - Double‑click `YakuzaKiwamiCheats.exe`.
 - The program will search for a running instance of Yakuza Kiwami. If none is detected, it will prompt you to start the game first.

4. **Attach to Game Process**
 - Once the game is running, the utility will automatically attach to the process and inject the patch modules.
 - A status bar at the bottom of the utility window will indicate success (green) or failure (red).

5. **Configure Hotkeys (Optional)**
 - Open `config.yaml` in a text editor.
 - Modify the `keybindings` section to suit your preferences.
 - Save the file and press `R` in the utility to reload the configuration.

6. **Enjoy**
 - While the game is active, press any of the default hotkeys to toggle features.
 - The utility will display a brief toast notification for each action to confirm activation.

7. **Uninstall**
 - Simply delete the `YakuzaKiwamiCheats` folder. The utility does not leave residual files or registry entries.

---

## Supported Versions

The utility is compatible with the following editions of Yakuza Kiwami:

| Edition | Platform | Compatibility Notes |
|---------|----------|---------------------|
| **Steam** | Windows | Full support. |
| **GOG** | Windows | Full support. |
| **Retail (Blu‑ray)** | Windows | Supported if the game is installed via the official launcher. |
| **Yakuza Kiwami 2** | Windows | **Not supported**. The memory layout differs significantly. |
| **Yakuza Kiwami 3** | Windows | **Not supported**. Use the dedicated Kiwami 3 cheat tool. |

*If you are using a custom build or a modded version of the game, compatibility cannot be guaranteed.*

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Utility fails to attach to the game process | Game not running or running under a different user account | Start Yakuza Kiwami before launching the utility. Ensure you are using the same Windows account. |
| Hotkeys do not trigger | Key conflict with in‑game controls | Remap the key in `config.yaml` to a non‑conflicting key. |
| Game freezes or crashes after activating a feature | Incompatible patch or corrupted memory | Disable the offending feature by toggling it off or removing its hotkey. Re‑install the utility. |
| No toast notifications appear | Notifications disabled | Verify that the `show_notifications` flag in `config.yaml` is set to `true`. |
| Utility displays “Memory patch failed” | Game uses anti‑tamper protection | The current version of Yakuza Kiwami does not support this feature. Wait for an update or use a different cheat. |
| FPS counter does not appear | Graphics driver issue | Update your GPU drivers. Ensure the game is not running in full‑screen exclusive mode. |
| Teleportation to Gokoku‑Yashiki fails | Wrong memory address due to a different build | Confirm that your game version matches the supported build listed above. |

If the problem persists, consult the **Issues** tab or open a new issue with the following details:

- Operating system and version
- Yakuza Kiwami version (Steam build number, GOG version, etc.)
- Utility version (visible in the status bar)
- Exact steps to reproduce the issue
- Any relevant log entries (found in `YakuzaKiwamiCheats.log`)

---
