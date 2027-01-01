# blood_win_sysutils

Self-contained pure Blood (`0.0.26`) Windows system utilities kit with **zero external dependencies**, zero C/C++ shims, and zero UI coupling. Can be dropped directly into any Windows Blood project or lifted standalone into its own repository.

## Submodules

| Submodule | Namespace | Capabilities |
|---|---|---|
| [`src/cpu_prio.blood`](src/cpu_prio.blood) | `blood_win_sysutils.cpu_prio` | CPU topology detection (`GetLogicalProcessorInformationEx`), hybrid P/E-core affinity mask builders, process priority, EcoQoS, and NT I/O priority helpers. |
| [`src/gpu_proc.blood`](src/gpu_proc.blood) | `blood_win_sysutils.gpu_proc` | Dynamic NVML GPU telemetry (graceful `NvmlUnavailable` fallback on non-NVIDIA hosts), VRAM aggregation helpers, `ntdll` process suspend/resume loader with strict PID safety guards. |
| [`src/recycle_bin.blood`](src/recycle_bin.blood) | `blood_win_sysutils.recycle_bin` | Safe Windows Recycle Bin deletion (`SHFileOperationW` with `FOF_ALLOWUNDO`), double-NUL UTF-16LE encoder, reparse-point TOCTOU guard, and strict path safety validator. |
| [`src/qr_lan.blood`](src/qr_lan.blood) | `blood_win_sysutils.qr_lan` | Pure-Blood ISO/IEC 18004 QR Code encoder (V1–V10, ECC M) + ASCII renderer, LAN HTTP request parser & response builders, traversal-safe path normalization, and WinSock2 helpers. |
| [`src/archive_args.blood`](src/archive_args.blood) | `blood_win_sysutils.archive_args` | `CommandLineToArgvW`-compatible argument quoting, `tar.exe` command builders, reserved DOS device name detection, and adversarial Zip/Tar-Slip path/listing validators. |

## Safety Guarantees

- **No silent destructive operations:** `recycle_bin.is_safe_recycle_path` rejects drive roots (`C:\`, `C:`), empty/relative/UNC paths, `..` traversal, wildcards (`*`, `?`), and control/NUL bytes; `move_to_recycle_bin` also checks `GetFileAttributesW` to refuse reparse points.
- **Process protection:** `gpu_proc.validate_target_pid` and `is_safe_target_pid` refuse PID `0`, PID `4`, and the calling process PID.
- **Path traversal & Slip protection:** `qr_lan.normalize_lan_request_path` rejects `../`, `%2e%2e`, `%5c`, drive paths, and NUL bytes; `archive_args.validate_archive_path` blocks `..`, absolute/drive paths, DOS reserved names (`CON`, `NUL`, `COM1`..`COM9`, `LPT1`..`LPT9`, with or without extensions), ADS (`:`), and NUL bytes.
- **Graceful hardware degradation:** `gpu_proc.nvml_init` returns `Result.Err(GpuProcError.NvmlUnavailable)` when `nvml.dll` is unavailable instead of crashing.
- **Pure Blood FFI:** Uses only Windows system libraries (`kernel32`, `ntdll`, `shell32`, `advapi32`, `ws2_32`, `user32`, `psapi`).

## Usage (Blood 0.0.26)

```blood
// CPU topology
let topo = blood_win_sysutils.cpu_prio.query_topology()

// Safe Recycle Bin validation
let ok = blood_win_sysutils.recycle_bin.is_safe_recycle_path("D:\\temp\\artifact.log")

// QR Code V2 encoding + ASCII render
let qr = blood_win_sysutils.qr_lan.qr_encode("https://example.com")
let ascii = blood_win_sysutils.qr_lan.qr_render_ascii(qr, 2i32)

// Archive Zip-Slip validation
let res = blood_win_sysutils.archive_args.validate_archive_listing("dir/a.txt\ndir/b.txt\n")
```

## Verification

Run from the package directory using an isolated `--db` store:

```powershell
$db = Join-Path $env:TEMP "blood_win_sysutils_check_db"
blood --db $db check
blood --db $db test
Remove-Item -Recurse -Force $db
```
