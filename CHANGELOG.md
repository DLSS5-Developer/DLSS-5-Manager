# Changelog

All notable changes to **DLSS 5 Manager** will be documented in this file.

## [v1.0.0] - 2026-12-16

### Added
- **Multi-Launcher Auto-Discovery:** Automatic detection for Steam, Epic Games Store, GOG Galaxy, Xbox/Game Pass, Ubisoft Connect, and custom game folders.
- **Full DLSS 5 Suite Support:** Independent version swapping for `nvngx_dlss.dll` (Super Resolution), `nvngx_dlssg.dll` (Frame Generation), and `nvngx_dlssd.dll` (Ray Reconstruction).
- **Preset Selector:** Built-in per-game override selector for DLSS 5 presets (Presets A–F, DLAA, Quality, Balanced, Performance, Ultra Performance).
- **Safe Backup System:** Automatic SHA-256 verified backups in `%LOCALAPPDATA%\DLSS5Manager\Backups` with one-click restore.
- **NVIDIA Signature Verification:** Native Authenticode certificate and PE version inspection before applying DLL updates.
- **Anti-Cheat Safeguard:** Automatic detection and warning flags for titles using kernel-level anti-cheat systems.
