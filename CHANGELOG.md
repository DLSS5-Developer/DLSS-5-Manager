# Changelog

All notable changes to **DLSS 5 Manager** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- Batch update mode to upgrade all detected games to the latest verified DLSS 5 DLLs in one click.
- Custom user preset profiles with JSON import/export support.
- Expanded localization (German, French, Spanish, Japanese, Korean).

---

## [1.0.0] - 2026-12-16

### Added
- **Multi-Launcher Game Discovery:** Automatic library scanning for Steam (`libraryfolders.vdf`), Epic Games Store, GOG Galaxy, Xbox / PC Game Pass, Ubisoft Connect, EA App, and custom user directories.
- **Full DLSS 5 Module Suite:** Independent inspection and version swapping for:
  - `nvngx_dlss.dll` (DLSS 5 Super Resolution)
  - `nvngx_dlssg.dll` (DLSS 5 Frame Generation)
  - `nvngx_dlssd.dll` (DLSS 5 Ray Reconstruction)
- **Rendering Preset & Scaling Controller:** Per-game override selector for DLSS 5 presets (Presets A–F, DLAA, Quality, Balanced, Performance, Ultra Performance) without external registry editors.
- **Atomic Backup & 1-Click Rollback:** Automatic SHA-256 verified archival of original game binaries in `%LOCALAPPDATA%\DLSS5Manager\Backups` prior to any modification.
- **PE Metadata & Signature Verification:** Direct extraction of internal DLL version numbers from `VS_FIXEDFILEINFO` headers and Authenticode signature validation via Windows `WinVerifyTrust` API.
- **Anti-Cheat Safeguard:** Automatic detection and warning indicators for multiplayer titles protected by kernel-level anti-cheat drivers (Easy Anti-Cheat, BattlEye, Vanguard, Ricochet).

### Security
- Enforced strict signature and hash validation before deploying any local or downloaded DLL binary.
- Zero background telemetry, startup hooks, or persistent system services.

---

[Unreleased]: https://github.com/YOUR_USERNAME/DLSS-5-Manager/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/YOUR_USERNAME/DLSS-5-Manager/releases/tag/v1.0.0
