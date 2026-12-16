# System Architecture — DLSS 5 Manager

**DLSS 5 Manager** is designed around non-destructive file operations, deterministic PE metadata inspection, and isolated per-game backup storage.

---

## Core Pipeline

1. **Launcher Discovery Engine**
   - **Steam:** Parses `libraryfolders.vdf` and `appmanifest_*.acf` manifests across all mounted drives.
   - **Epic Games Store:** Reads `.item` JSON manifests from `%PROGRAMDATA%\Epic\EpicGamesLauncher\Data\Manifests`.
   - **GOG Galaxy & Ubisoft Connect:** Queries standard installation registry paths and local configuration databases.
   - **Custom Directories:** Supports recursive directory scanning with configurable depth limits.

2. **PE Header & Signature Analyzer**
   - Reads the `VS_FIXEDFILEINFO` resource block directly from `nvngx_dlss.dll`, `nvngx_dlssg.dll`, and `nvngx_dlssd.dll` without loading the library into memory (`LoadLibrary` is avoided to prevent executing untrusted `DllMain` routines).
   - Validates Authenticode digital signatures via Windows `WinVerifyTrust` API to confirm official NVIDIA signing certificates.

3. **Atomic Backup & Rollback Manager**
   - Before replacing any binary, computes the SHA-256 digest of the original file and stores a compressed snapshot in:
     `%LOCALAPPDATA%\DLSS5Manager\Backups\<AppID>\<OriginalHash>\`
   - Maintains a `manifest.json` index tracking original file timestamps, version numbers, and active overrides.

4. **Preset & Override Controller**
   - Applies per-game DLSS 5 rendering preset overrides cleanly without modifying global system driver files.
