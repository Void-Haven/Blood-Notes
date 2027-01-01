# Blood Task Manager (`blood-task-mgr`)

Standalone 100% pure **Blood `0.0.26`** Win64 single-EXE Task Manager with owner-drawn dark Win32 UI, optional PDH CPU & NVML GPU telemetry, hard critical-process safety rails, and `--json` scripting mode.

## Architecture
- `package.blood`: Standalone package manifest (`entry: "blood_task_mgr.main.main"`), zero external workspace dependencies.
- `src/safety.blood`: Hard critical-process deny-list (PID `0`, PID `4`, self PID, and 15 critical Windows process names case-insensitive with path stripping), mandatory confirmation-gate validation, bounded graceful `WM_CLOSE` via `@export` + `@c_symbol` + `CFn.raw()` callback, guarded `TerminateProcess`, and per-action `ShellExecuteW("runas", ...)` elevation helper.
- `src/metrics.blood`: Process/system structs, overflow-safe CPU delta calculation, formatting helpers, ASCII case-insensitive filtering, multi-column sorting (Name, PID, CPU %, Private MB, Working Set MB, Threads, Status), and JSON snapshot serialization (`json_escape` + `snapshot_to_json`).
- `src/win32_proc.blood`: Toolhelp32 process enumeration (`CreateToolhelp32Snapshot`, `Process32FirstW`/`Process32NextW`), `GetProcessTimes`, `K32GetProcessMemoryInfo` (`PROCESS_MEMORY_COUNTERS_EX`), `GetProcessHandleCount`, `QueryFullProcessImageNameW`, `GlobalMemoryStatusEx`, optional PDH (`\Processor(_Total)\% Processor Time`), and optional NVML GPU telemetry.
- `src/main.blood`: CLI modes (`--help`, `--version`, `--json`) and owner-drawn dark Win32 GUI with Per-Monitor-V2 DPI scaling, DWM dark titlebar, live search filter, bounded 1500 ms `SetTimer` refresh (zero busy-spin), and mandatory `MessageBoxW` confirmation modal before any close/terminate action.
- `src/task_mgr_tests.blood`: 10 unit and behavioral tests (including live graceful-close and terminate flow strictly on a throwaway dummy `cmd.exe` subprocess).
- `src/ui_win32.blood`, `src/ui_theme.blood`, `src/gpu_proc.blood`: Vendored pure-Blood subsets under `blood_task_mgr.*` namespaces so the package builds completely standalone without modifying the root `workspace.blood`.

## Safety Rails
- **Critical-process deny-list (unconditional):** PID `0`, PID `4`, self PID, `System`, `Registry`, `Memory Compression`, `Idle`, `smss.exe`, `csrss.exe`, `wininit.exe`, `services.exe`, `lsass.exe`, `winlogon.exe`, `dwm.exe`, `fontdrvhost.exe`, `sihost.exe`, `lsaiso.exe`, `svchost.exe`.
- **Graceful close first:** Attempts `WM_CLOSE` via `EnumWindows` + `SendMessageTimeoutW` with bounded timeout before optional force termination.
- **Explicit confirmation:** Every close or terminate action requires user confirmation via `MessageBoxW` showing process name, PID, and graceful vs. force warning.
- **Non-elevated by default:** Runs standard user privileges; elevation is offered only on explicit user action.

## Build, Check, Test & Run
From `tools/task_mgr` (using an isolated `--db` store outside the package):

```bash
blood --db ..\.blood_db_e8_1 check
blood --db ..\.blood_db_e8_1 test
blood --db ..\.blood_db_e8_1 lint
blood --db ..\.blood_db_e8_1 build --release blood_task_mgr.main.main -o %TEMP%\blood-task-mgr.exe
```

### Usage
```bash
blood-task-mgr.exe           # Launch owner-drawn dark Win32 GUI
blood-task-mgr.exe --json    # Print structured JSON snapshot and exit 0
blood-task-mgr.exe --version # Print version and exit 0
blood-task-mgr.exe --help    # Print usage and exit 0
```

## Live Benchmark (`blood-task-mgr.exe` vs Windows `Taskmgr.exe`)

| Metric | `blood-task-mgr.exe` | Windows `Taskmgr.exe` | Notes |
| --- | ---: | ---: | --- |
| Binary size | **254.5 KB (0.249 MB)** | 5,364.1 KB (5.238 MB) | **21.1x smaller** single `.exe` |
| Cold startup latency (to `MainWindowHandle`) | **1,246 ms** | UAC-gated | `Taskmgr.exe` requires elevation/UAC when launched headlessly |
| Steady-state Private RAM | **20.28 MB** | UAC-gated | Measured 1.0 s after window creation |
| Steady-state Working Set | **30.88 MB** | UAC-gated | Measured 1.0 s after window creation |
| Handle count | **264** | UAC-gated | Measured 1.0 s after window creation |
| `--json` snapshot latency | **778 ms** | N/A | Valid JSON, 245 live processes (includes 150 ms CPU delta sleep) |
| NVML GPU detection | **NVIDIA GeForce GTX 980** | — | Graceful fallback on non-NVIDIA systems |
