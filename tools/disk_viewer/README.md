# Blood Disk Viewer (`blood-disk-viewer`)

A **100% pure Blood `0.0.26`** standalone Windows x64 disk space analyzer with a squarified treemap, sorted folder tree, dual logical/allocated size accounting, hard-link deduplication, reparse-point loop safety, and guarded Recycle Bin deletion.

## Features
- **High-Speed Win32 Directory Walker (`src/scanner.blood`):**
  - Uses `FindFirstFileExW` (`FindExInfoBasic`, `FIND_FIRST_EX_LARGE_FETCH`) with `\\?\` long-path normalization.
  - Queries logical CPU topology dynamically (`query_topology()`) with zero invented thread caps.
  - **Dual Size Accounting:** Tracks both **logical size** and **allocated size on disk** (`GetCompressedFileSizeW` with `GetDiskFreeSpaceW` cluster-size rounding fallback).
  - **Hard-Link Deduplication:** Detects multi-link files (`GetFileInformationByHandle` -> `nNumberOfLinks > 1`) keyed by `(dwVolumeSerialNumber, nFileIndexHigh, nFileIndexLow)` in `std.SecureMap` so physical allocated bytes are counted once.
  - **Reparse-Point / Junction Loop Safety:** Checks `FILE_ATTRIBUTE_REPARSE_POINT` (`0x0400`) on every entry and never descends into symlinks, NTFS junctions, or volume mount points.
- **Squarified Treemap Engine (`src/treemap.blood`):**
  - Bruls–Huizing–van Wijk squarified layout producing non-overlapping, low-aspect-ratio rectangles strictly inside the viewport, color-coded by file category/extension, with hit-testing for hover tooltips and click-to-drill-down.
- **Owner-Drawn Dark Win32 UI (`src/ui.blood`):**
  - Per-Monitor-V2 DPI awareness, DWM dark titlebar, double-buffered split view (sorted folder/file tree + interactive squarified treemap), path bar, breadcrumb/summary bar, and Allocated/Logical toggle.
- **Safe Recycle Bin Deletion (`src/safety.blood`):**
  - Rejects drive roots, UNC paths, `..` traversal, wildcards, reparse points, and critical Windows OS directories (`Windows`, `System32`, `SysWOW64`, `Program Files`, `ProgramData`, `$Recycle.Bin`, `System Volume Information`, `Recovery`, `Boot`, `PerfLogs`, root `Users`).
  - Requires an explicit `MessageBoxW` confirmation modal displaying the exact path and sizes before invoking `SHFileOperationW` (`FOF_ALLOWUNDO`).

## CLI Usage
```text
blood-disk-viewer [dir]        Launch Win32 GUI disk viewer (default: C:\)
blood-disk-viewer --json <dir> Scan <dir> and print JSON summary to stdout
blood-disk-viewer --version    Print version and exit
blood-disk-viewer --help       Print this help message and exit
```

## Build, Check, Test, and Lint
Run from `tools/disk_viewer/` with an isolated `--db` store:
```bash
blood --db .blood_db_e8_3 check
blood --db .blood_db_e8_3 test
blood --db .blood_db_e8_3 lint
blood --db .blood_db_e8_3 build --release blood_disk_viewer.main.main -o %TEMP%\blood-disk-viewer.exe
```

## Live Benchmark (`vendor/` — 75 files, 21 dirs)
Measured on Windows x64 (`blood-disk-viewer.exe` release build):

| Metric | `blood-disk-viewer.exe` | PowerShell `Get-ChildItem -Recurse` |
| --- | --- | --- |
| Binary Size | `260,096` bytes (`254.0 KB`) | N/A (host runtime) |
| Cold Startup (`--version`) | `15 ms` | — |
| Scan Elapsed (`vendor/`) | `15 ms` (`5,000 files/sec`) | `15 ms` (no hard-link/allocated accounting) |
| Peak Working Set | `5.52 MB` | — |
| Peak Private Usage | `1.78 MB` | — |
| Peak Handles | `94` | — |
| Logical CPUs Detected | `12` | — |
