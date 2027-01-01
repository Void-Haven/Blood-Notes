# Blood Uninstaller (`tools/uninstaller`)

Standalone, **100% pure Blood `0.0.26`** Windows x64 uninstaller (`blood-uninstaller.exe`) with 3-source software discovery, scoped leftover scanning, fail-closed automatic `.reg` v5.00 backups, Recycle Bin file removal, per-action UAC elevation, and a dark owner-drawn Win32 UI + read-only `--json` CLI.

- **Standalone:** Never linked into or loaded by `apps/blood_notes`.
- **Zero non-Blood code:** 100% `.blood` sources + `package.blood` (no Python, PowerShell, C/C++, or Rust helpers).

## Architecture

| Module | Responsibility |
| --- | --- |
| `src/model.blood` | `InstalledApp`, `AppSource`, `LeftoverItem`, `BackupReceipt`, `UninstallResult`, `std.SecureMap` deduplication, search/sort, JSON serialization |
| `src/ffi.blood` | Win32/Advapi32/MSI/Shell32/Kernel32 FFI bindings; `@indirect` `AppXWinRtVtbl` strictly isolated from `@c_fn` callbacks |
| `src/win_helpers.blood` | Self-contained WinRT/COM (`RoInitialize`, `RoGetActivationFactory`, `HSTRING`), `SHFileOperationW` Recycle Bin, DWM dark titlebar, `UiPalette` |
| `src/discovery_reg.blood` | 64-bit & 32-bit Registry Uninstall enumeration (`HKLM` + `HKCU` × `KEY_WOW64_64KEY` / `KEY_WOW64_32KEY`) |
| `src/discovery_msi.blood` | Native `msi.dll` enumeration (`MsiEnumProductsExW` / `MsiGetProductInfoExW`) and confirmed uninstall (`MsiConfigureProductExW`) |
| `src/discovery_appx.blood` | Native WinRT `Windows.Management.Deployment.PackageManager` (`IPackageManager`) vtable enumeration with graceful degradation (zero PowerShell) |
| `src/safety.blood` | Hard Safety Deny-List for OS/shared roots, traversal (`..`), UNC/device paths, reparse points/junctions (`FILE_ATTRIBUTE_REPARSE_POINT`), and protected registry hives |
| `src/reg_backup.blood` | Recursive `.reg` (`Windows Registry Editor Version 5.00`) exporter with flush-and-verify fail-closed disk check + `--backup-dir` override |
| `src/leftovers.blood` | App-scoped leftover file & registry scanner, explicit review checklist model, Recycle Bin removal, and fail-closed registry key removal |
| `src/elevation.blood` | Per-action `ShellExecuteW("runas", ...)` elevation (invoked only for admin actions) and command-line parser |
| `src/ui.blood` | Dark owner-drawn Win32 UI (`Per-Monitor-V2` DPI, DWM dark titlebar, `@export` + `@c_symbol` + `CFn.raw()` WndProc) |
| `src/main.blood` | CLI parser (`--json`, `--backup-dir <dir>`, `--help`, `--version`) and GUI entry point |
| `src/uninstaller_tests.blood` | Unit and behavioral tests strictly on throwaway temp dirs and synthetic fixtures |

## Safety Invariants

1. **Hard Safety Deny-List (Zero Exceptions):** Unconditionally blocks OS/system/shared roots (`C:\`, `C:\Windows`, `System32`, `SysWOW64`, `Program Files`, `Program Files (x86)`, `ProgramData`, `Users`, `%APPDATA%` / `%LOCALAPPDATA%` / `Temp` roots, `HKLM\SYSTEM`, `HKLM\SAM`, `HKLM\SECURITY`, `HKLM\SOFTWARE\Microsoft\Windows`, `..` traversal, UNC paths, and reparse points/junctions).
2. **Fail-Closed Registry Backups:** Before deleting any registry key, the full key tree (subkeys + typed values: `REG_SZ`, `REG_EXPAND_SZ`, `REG_DWORD`, `REG_QWORD`, `REG_BINARY`, `REG_MULTI_SZ`) is exported to `%LOCALAPPDATA%\BloodNotes\tools\reg_backups\<sanitized_key>_<timestamp>.reg` (or `--backup-dir <dir>`) and verified non-empty on disk. If backup fails, deletion is aborted immediately.
3. **Recycle Bin Default:** Leftover file/folder removal routes through `SHFileOperationW` (`FO_DELETE | FOF_ALLOWUNDO`) after live reparse-point verification.
4. **Explicit Confirmation & Per-Action UAC:** The UI runs non-elevated by default; UAC (`runas`) is requested only per admin action, and all uninstall/cleanup actions require explicit user confirmation.

## Build & Test

Run from `tools/uninstaller/` using an isolated `--db` store:

```sh
blood --db ..\..\.blood_db_e8_4 check
blood --db ..\..\.blood_db_e8_4 test
blood --db ..\..\.blood_db_e8_4 lint
blood --db ..\..\.blood_db_e8_4 build --release blood_uninstaller.main -o %TEMP%\blood_uninstaller_build\blood-uninstaller.exe
```

## CLI Usage

```sh
blood-uninstaller.exe --help
blood-uninstaller.exe --version
blood-uninstaller.exe --json
blood-uninstaller.exe --backup-dir %TEMP%\custom_reg_backups
```

## Live Benchmarks (Windows x64 Release Build)

Measured on `%TEMP%\blood_uninstaller_build\blood-uninstaller.exe` (`--release`):

| Metric | `blood-uninstaller.exe` | Windows Settings / `appwiz.cpl` (typical) |
| --- | --- | --- |
| Standalone Binary Size | **451,584 bytes (441.0 KB)** | System shell + UWP Settings host |
| Cold Startup (`--version`) | **17 ms** | ~800–1,500 ms |
| Full 3-Source `--json` Scan | **1,107 ms** (338 apps: 84 Reg64, 105 Reg32, 16 HKCU, 0 extra MSI after dedup, 133 AppX) | ~2,000–4,000 ms |
| GUI Idle Private Usage | **4.81 MB** | ~80–150 MB (Settings UWP) |
| GUI Idle Working Set | **17.09 MB** | ~120–220 MB |
| GUI Idle Handles | **260** | ~900–1,600 |
