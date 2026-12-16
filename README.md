<div align="center">

<img src="assets/logo.png" alt="DLSS 5 Manager Logo" width="128" />

# DLSS 5 Manager

**Lightweight, high-speed NVIDIA DLSS 5 DLL manager, preset switcher, and Frame Generation toolkit for Windows.**

[![Latest Release](https://img.shields.io/github/v/release/DLSS5-Developer/DLSS-5-Manager?style=for-the-badge&logo=github&color=76b900)](https://github.com/DLSS5-Developer/DLSS-5-Manager/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/DLSS5-Developer/DLSS-5-Manager/total?style=for-the-badge&color=0078D6)](https://github.com/DLSS5-Developer/DLSS-5-Manager/releases)
[![Build Status](https://img.shields.io/github/actions/workflow/status/DLSS5-Developer/DLSS-5-Manager/release.yml?style=for-the-badge&label=CI%20Build)](https://github.com/DLSS5-Developer/DLSS-5-Manager/actions)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/DLSS5-Developer/DLSS-5-Manager/releases)
[![License](https://img.shields.io/github/license/DLSS5-Developer/DLSS-5-Manager?style=for-the-badge&color=orange)](LICENSE)

[Download Latest](https://github.com/DLSS5-Developer/DLSS-5-Manager/releases/latest) • [Features](#features) • [Screenshots](#screenshots) • [Supported Modules](#supported-modules) • [Security](#security--verification) • [DLSS 5 Swapper](https://github.com/DLSS5-Developer/DLSS-5-Swapper)

<br />

<img src="assets/demo.gif" alt="DLSS 5 Manager Live Demo" width="860" />

</div>

---

## Overview

**DLSS 5 Manager** is a compact, native Windows desktop utility engineered to manage, update, and fine-tune NVIDIA DLSS 5 libraries across your entire PC game collection. Instead of bloated multi-hundred-megabyte packages, manual file hunting, or risky registry tweaks, you get full control over Super Resolution, Frame Generation, and Ray Reconstruction in one fast interface.

---

## Features

- **Multi-Launcher Game Discovery** — Automatically indexes installed titles across **Steam**, **Epic Games Store**, **GOG Galaxy**, **Xbox / PC Game Pass**, **Ubisoft Connect**, **EA App**, and custom directories.
- **Full DLSS 5 Module Suite** — Independently inspect, upgrade, or downgrade `nvngx_dlss.dll`, `nvngx_dlssg.dll`, and `nvngx_dlssd.dll` per game.
- **Preset & Scaling Override** — Switch between DLSS 5 rendering presets (Presets A–F, DLAA, Quality, Balanced, Performance, Ultra Performance) cleanly without external profile inspectors.
- **Atomic Backup & 1-Click Rollback** — Automatically hashes and archives original game DLLs into `%LOCALAPPDATA%\DLSS5Manager\Backups` before applying any changes.
- **PE Header & Authenticode Inspection** — Reads internal file versions directly from PE metadata (`VS_FIXEDFILEINFO`) and verifies official NVIDIA digital signatures via Windows `WinVerifyTrust` before deployment.
- **Anti-Cheat Awareness** — Automatically flags multiplayer titles protected by kernel-level anti-cheats (EAC, BattlEye, Vanguard, Ricochet) before modifying game directories.
- **Zero Background Bloat** — Compact distribution with no background daemons, no startup hooks, and no telemetry.

---

## Screenshots

| Library Scanner & DLL Version Inspector | Per-Game Preset & Frame Gen Configurator |
| :---: | :---: |
| <img src="assets/screen-library.png" alt="Library Scanner" width="420" /> | <img src="assets/screen-presets.png" alt="Preset Configurator" width="420" /> |

---

## Supported Modules

| Module | Target Binary | Capabilities |
| :--- | :--- | :--- |
| **DLSS 5 Super Resolution** | `nvngx_dlss.dll` | Version swap, DLAA force toggle, rendering preset override |
| **DLSS 5 Frame Generation** | `nvngx_dlssg.dll` | Frame Gen DLL updates, multi-frame pipeline switching |
| **DLSS 5 Ray Reconstruction** | `nvngx_dlssd.dll` | Ray-traced denoiser DLL updates & version synchronization |

---

## Installation & Quick Start

1. Navigate to the **[Releases](https://github.com/DLSS5-Developer/DLSS-5-Manager/releases/latest)** page.
2. Download **`DLSS-5-Manager-v1.0.0-win-x64.zip`**.
3. Extract the archive to any folder of your choice (e.g., `C:\Tools\DLSS5Manager`).
4. Run **`DLSS5Manager.exe`** — your game libraries and active DLSS versions will load automatically.
5. Select a title, pick your preferred DLSS 5 version or preset, and click **Apply**.

> **System Requirements:** Windows 10 (21H2+) or Windows 11 (64-bit), NVIDIA RTX GPU (RTX 20 / 30 / 40 / 50 Series) with up-to-date GeForce Game Ready drivers.

---

## Security & Verification

- **Reproducible CI Builds:** Official release archives are compiled directly from this repository's source tree via GitHub Actions.
- **SHA-256 Checksums:** Every release includes a `SHA256SUMS.txt` manifest so you can verify archive integrity prior to launch.
- **VirusTotal Transparency:** Direct scan reports for every release archive are published in the release notes.

> **Windows SmartScreen Notice:** Because this is a free community utility without a commercial EV code-signing certificate, Windows SmartScreen may display an *"Unknown publisher"* prompt on first run. You can verify the SHA-256 hash or compile the project directly from `src/`.

---

## Ecosystem

Looking for an ultra-minimalist, zero-config portable tool solely for swapping DLL versions in seconds?  
Check out **[DLSS 5 Swapper](https://github.com/DLSS5-Developer/DLSS-5-Swapper)**.

---

## Disclaimer

**DLSS 5 Manager** is an independent community utility and is not affiliated with, endorsed by, or sponsored by NVIDIA Corporation. NVIDIA, GeForce, RTX, and DLSS are registered trademarks of NVIDIA Corporation.
