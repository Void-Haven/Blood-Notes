# Blood Startup & Services Manager (`blood-startup-mgr`)

A standalone, 100% pure **Blood `0.0.26`** Win64 Startup & Services Manager (`tools/startup_mgr/**`). Compiles to a single dependency-free native `.exe` (`~473 KB`) with zero PowerShell, `schtasks`, or shell-out calls.

## Features

### 5-Vector Windows Startup & Services Enumeration (Pure Blood Win32 FFI)
1. **Registry `Run` / `RunOnce`**: Enumerates `HKCU` and `HKLM` (`KEY_WOW64_64KEY` and `KEY_WOW64_32KEY`) via `advapi32.dll` (`RegOpenKeyExW`, `RegEnumValueW`).
2. **Startup Folders**: Enumerates User (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`) and Common (`%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup`) via `FindFirstFileW` / `FindNextFileW`.
3. **`StartupApproved` State**: Cross-references `HKCU` and `HKLM` `Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\{Run,Run32,StartupFolder}` binary state (`0x02`/`0x06` enabled vs `0x03`/`0x07` disabled).
4. **Task Scheduler Logon/Boot Tasks**: Pure-Blood recursive inspection of `%SystemRoot%\System32\Tasks` parsing UTF-16LE and UTF-8 task XML for `<LogonTrigger>` and `<BootTrigger>` entries, with graceful degradation on access-denied subtrees.
5. **Windows Services**: Pure-Blood SCM enumeration via `OpenSCManagerW(NULL, NULL, SC_MANAGER_ENUMERATE_SERVICE)`, `EnumServicesStatusExW(SC_ENUM_PROCESS_INFO)`, and `QueryServiceConfigW`.

### Prior-State Restore Journal & 1-Click Restore
- Before **any** enable, disable, or start-type mutation, the tool atomically records the prior state to `%LOCALAPPDATA%\BloodNotes\tools\startup_journal.json` (overridable via `--journal-path <path>`).
- **Fail-closed**: If journaling fails, the mutation is refused.
- **1-Click Restore**: Available both in the GUI (`Restore Journal` tab) and via CLI (`--restore-entry <id>` / `--restore-last`).

### Hard Safety Rails
- **Critical-Service Deny-List**: Unconditionally blocks modifying 29 critical Windows services (case-insensitive: `RpcSs`, `DcomLaunch`, `LSM`, `WinDefend`, `BFE`, `MpsSvc`, `EventLog`, `PlugPlay`, `BrokerInfrastructure`, `Power`, `ProfSvc`, `SamSs`, `Schedule`, `SystemEventsBroker`, `UserManager`, `Winmgmt`, `Dhcp`, `Dnscache`, `nsi`, `CryptSvc`, `TrustedInstaller`, `W32Time`, `gpsvc`, `StateRepository`, `CoreMessagingRegistrar`, `SecurityHealthService`, `Wininit`, `RpcEptMapper`, `Appinfo`).
- **Explicit Confirmation Modal**: Always prompts via `MessageBoxW` before any disable, enable, start-type change, or restore action.
- **Per-Action Elevation Only**: Runs non-elevated by default; invokes `ShellExecuteW("runas", ...)` only when the user explicitly requests an admin-requiring mutation (`HKLM` or service config change).

### Owner-Drawn Dark Win32 UI & CLI
- Per-Monitor-V2 DPI aware, DWM dark titlebar, `UiPalette` dark theme, filterable tabs (`Startup Entries`, `Windows Services`, `Restore Journal`), live search filter, and `[PROTECTED]` badges for critical services.
- **CLI Modes**:
  - `blood-startup-mgr.exe --json` — Dump complete read-only JSON inventory (startup entries, services, journal summary) to stdout and exit `0`.
  - `blood-startup-mgr.exe --journal-path <path>` — Override journal file path.
  - `blood-startup-mgr.exe --restore-entry <id>` — Restore a specific journaled entry.
  - `blood-startup-mgr.exe --restore-last` — Restore the most recent unrestored journal entry.
  - `blood-startup-mgr.exe --version` / `--help`

## Build, Check, Test & Lint

Run from `tools/startup_mgr/` with an isolated `--db` store:

```powershell
blood --db .blood_db_e8_2 check
blood --db .blood_db_e8_2 test
blood --db .blood_db_e8_2 lint
blood --db .blood_db_e8_2 build --release blood_startup_mgr.main -o $env:TEMP\blood-startup-mgr.exe
```

## Live Benchmark vs Windows Built-In Tools

Measured on Windows x64 (`blood-startup-mgr.exe` release build):

| Metric | `blood-startup-mgr.exe` (Pure Blood) | Windows `mmc.exe services.msc` / Task Manager Startup (Typical) |
|---|---|---|
| **Binary Size** | **472.5 KB** (`483,840` bytes, single `.exe`) | Multi-DLL MMC / TaskMgr shell |
| **Cold CLI Startup (`--version`)** | **18.46 ms** | N/A (GUI-only) |
| **Full 5-Vector `--json` Scan** (24 startup + 296 services) | **66.19 ms** | ~800–2,000 ms UI load |
| **GUI Idle Private Memory** | **3.61 MB** | ~35–80 MB |
| **GUI Idle Working Set** | **11.64 MB** | ~50–110 MB |
| **GUI Idle Handle Count** | **165** | ~700–1,400+ |
