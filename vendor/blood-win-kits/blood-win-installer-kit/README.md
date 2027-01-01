# `blood-win-installer-kit`

Self-contained, pure Blood (`0.0.26`) Windows installer & uninstaller toolkit with zero external dependencies, zero C/PowerShell/VBScript shims, and zero `cmd.exe` invocations.

## Components

1. **Wide-Unicode `.lnk` Shortcuts (`src/shortcut.blood`)**
   - Pure-Blood COM vtable calls to `IShellLinkW` and `IPersistFile` (`ShortcutOptions`, `create_shortcut`, `create_shortcut_w`).
2. **Hardened ZIP / Deflate Extractor (`src/zip.blood`)**
   - Rejects Zip-Slip (`..`, `.`, leading `/` or `\`, drive letters / `:` anywhere, UNC `\\`), embedded NUL & control characters (`< 0x20`), reserved Windows DOS device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, case-insensitive, with or without extensions), and trailing `.` or ` ` on any path segment.
   - Configurable `ZipLimits` (default 4,096 entries, 512 MiB total uncompressed bytes) returning `ZipError.LimitExceeded`.
   - Atomic `.staging` directory extraction with `.bak` backup and automatic rollback on failure (`extract_zip_to_dir_with_limits`, `extract_zip_to_dir_with_bytes`, `extract_zip_to_dir`).
3. **Path-Scoped Graceful Process Closer (`src/process.blood`)**
   - Enumerates running processes, enforces trailing `\` prefix-collision prevention (`is_path_strictly_under_dir` guarantees `C:\Apps\MyApp` never matches `C:\Apps\MyApp2\app.exe`), sends `WM_CLOSE` via `SendMessageTimeoutW`, and falls back to `TerminateProcess` after the configured timeout (`close_processes_in_dir`).
4. **Zero-`cmd.exe` Per-User Self-Delete (`src/self_delete.blood`)**
   - Copies the running executable to `%TEMP%` and spawns it with `CREATE_NO_WINDOW` to wait for the parent PID and recursively delete the target install directory (`SelfDeleteConfig`, `validate_self_delete_target`, `build_self_delete_temp_path`, `build_self_delete_cmdline`, `parse_self_delete_args`, `delete_tree_w`, `trigger_self_delete`, `run_self_delete_worker`).
5. **HKCU Uninstall Registry Helper (`src/registry.blood`)**
   - Registers and removes per-user `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<key>` entries with segment validation and `EstimatedSize` KB calculation (`UninstallEntry`, `is_valid_registry_key_segment`, `uninstall_subkey_path`, `compute_estimated_size_kb`, `register_uninstall_entry`, `remove_uninstall_entry`).

## Usage Examples

```blood
import blood_win_installer_kit

// 1. Extract an archive atomically with custom limits
let limits = blood_win_installer_kit.ZipLimits {
    max_entries: 512u64,
    max_total_bytes: 67108864u64,
}
let (count, bytes) = blood_win_installer_kit.extract_zip_to_dir_with_limits(
    zip_bytes.view_of(),
    "C:\\Apps\\MyApp",
    limits,
)?

// 2. Create a Wide-Unicode .lnk shortcut
let _ = blood_win_installer_kit.create_shortcut(blood_win_installer_kit.ShortcutOptions {
    lnk_path: "C:\\Apps\\MyApp\\MyApp.lnk",
    target_path: "C:\\Apps\\MyApp\\myapp.exe",
    arguments: "",
    working_dir: "C:\\Apps\\MyApp",
    icon_path: "C:\\Apps\\MyApp\\myapp.exe",
    icon_index: 0i32,
    description: "My Application",
})

// 3. Register per-user HKCU Uninstall entry
let est_kb = blood_win_installer_kit.compute_estimated_size_kb(bytes)
let warnings = blood_win_installer_kit.register_uninstall_entry(blood_win_installer_kit.UninstallEntry {
    key_name: "MyApp",
    display_name: "My App",
    display_version: "1.0.0",
    publisher: "Acme Corp",
    install_location: "C:\\Apps\\MyApp",
    display_icon: "C:\\Apps\\MyApp\\myapp.exe",
    uninstall_string: "\"C:\\Apps\\MyApp\\uninstall.exe\" --uninstall",
    estimated_size_kb: est_kb,
    no_modify: true,
    no_repair: true,
})
```
