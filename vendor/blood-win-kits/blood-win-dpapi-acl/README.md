# `blood-win-dpapi-acl`

Standalone, 100% pure Blood (`0.0.26`) Windows security kit for:

- **DPAPI user-scoped encryption** (`CryptProtectData` / `CryptUnprotectData` with `CRYPTPROTECT_UI_FORBIDDEN = 0x1`), both without entropy and with optional caller-supplied entropy, guaranteed `LocalFree` cleanup, and zeroing of decrypted native buffers prior to release.
- **Memory wiping** (`wipe_bytes`, `wipe_u8_vec`, `wipe_u16_vec`, `secure_zero_raw`, `secure_zero_slice`, `secure_zero_u16_slice`).
- **FNV-1a 64-bit integrity envelopes** (`fnv1a_64`, `encode_envelope`, `decode_envelope` with magic, version, length, and 64-bit FNV-1a checksum).
- **Owner-only SDDL ACLs & atomic file persistence** (`OWNER_ONLY_SDDL = "D:P(A;;FA;;;OW)"`, `create_owner_only_sd`, `free_sd`, `write_file_atomic_owner_only` using `CreateFileW` -> `WriteFile` -> `FlushFileBuffers` -> `CloseHandle` -> `MoveFileExW(MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)`, plus `read_file_bytes`, `write_encrypted_file_atomic`, `read_encrypted_file`).
- **Window capture exclusion** (`set_window_display_affinity`, `exclude_window_from_capture` with `WDA_EXCLUDEFROMCAPTURE = 0x11`, `restore_window_capture` with `WDA_NONE = 0x0`).
- **Password-manager clipboard exclusion & `CF_UNICODETEXT` helpers** (`register_exclusion_formats` for `ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory`, `Clipboard Viewer Ignore`; `should_exclude_clipboard`, `is_clipboard_excluded`, `read_clipboard_text`, `write_clipboard_text`, `write_sensitive_clipboard_text`, `clear_clipboard`).

## Requirements

- Windows x86-64 with Windows SDK libraries (`crypt32`, `advapi32`, `kernel32`, `user32`).
- Blood `0.0.26` compiler.
- Zero external package dependencies and zero C/C++/PowerShell helper files.

## Verification

Run typechecking and the live Windows test suite using an isolated `--db` path:

```powershell
blood --db "$env:TEMP\blood_win_dpapi_acl_check.db" check
blood --db "$env:TEMP\blood_win_dpapi_acl_test.db" test
Remove-Item -Force "$env:TEMP\blood_win_dpapi_acl_*.db"
```

## Module Layout

- `src/lib.blood` — Package metadata (`PACKAGE_NAME`, `PACKAGE_VERSION`).
- `src/ffi.blood` — Isolated Win32 FFI bindings (`DpapiWin`, `DpapiCMem`), `@repr(C)` structs (`DataBlob`, `SECURITY_ATTRIBUTES`), Win32 constants, UTF-8/UTF-16 converters, and raw-pointer / secure-zero primitives.
- `src/dpapi.blood` — `CryptProtectData` / `CryptUnprotectData` wrappers with and without entropy.
- `src/store.blood` — FNV-1a envelope framing, owner-only SDDL descriptors, atomic owner-only file persistence, encrypted file helpers, and memory wiping.
- `src/capture_clip.blood` — `SetWindowDisplayAffinity` helpers, password-manager clipboard exclusion format registration/detection, and `CF_UNICODETEXT` clipboard helpers.
- `src/dpapi_acl_tests.blood` — Live DPAPI, tamper-rejection, wrong-entropy, wipe, FNV-1a envelope, SDDL, atomic temp-file, and clipboard exclusion tests.
