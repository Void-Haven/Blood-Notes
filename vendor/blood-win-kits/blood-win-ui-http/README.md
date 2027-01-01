# `blood_win_ui_http` (`v0.1.0`)

A 100% self-contained pure Blood `0.0.26` kit for Windows desktop UI, Per-Monitor-V2 DPI scaling, single-instance tray management, hardened WinHTTP TLS requests, and secure API key loading.

- **Zero external dependencies**
- **Zero C/C++/PS1/RC files** — pure Blood FFI against standard Windows system libraries

## Overview & Standalone Usage

Add `blood_win_ui_http` as a package or copy `src/` into your Blood `0.0.26` Windows project. Link against the standard Windows system libraries declared in `package.blood`:

- `kernel32` — synchronization (`CreateMutexW`), memory wiping (`RtlZeroMemory`), process/file helpers
- `user32` — windows, messages, DPI queries, `BS_OWNERDRAW` drawing context
- `gdi32` — solid fills, borders, text rendering for custom buttons
- `dwmapi` — DWM dark titlebar and glass backdrop attributes
- `shell32` — `NOTIFYICONDATAW` system tray icon management
- `winhttp` — hardened HTTPS/TLS client requests

All modules are standalone and compiled directly with `blood`:

```powershell
blood --db <tmp_db> check
blood --db <tmp_db> test
```

## Module Breakdown

### `src/win32.blood`
Core Win32 FFI primitives and DPI utilities:
- Sign-extended x64 `HKEY_*` root key constants.
- Safe UTF-8 ↔ UTF-16LE conversion helpers with explicit NUL termination.
- Per-Monitor-V2 DPI scaling helpers and `WM_DPICHANGED` handling utilities.

### `src/theme.blood`
Dark-mode UI theming and custom control rendering:
- Customizable dark `UiPalette` color tokens.
- Opaque `BS_OWNERDRAW` button renderer (`draw_solid_button`) supporting hover, pressed, disabled, and focus states.
- DWM dark titlebar and glass backdrop attribute helpers.

### `src/instance_tray.blood`
Process lifecycle and system tray integration:
- Fail-closed `CreateMutexW` single-instance guard.
- Reusable `NOTIFYICONDATAW` tray icon add, update, and remove helpers.

### `src/http.blood`
Hardened WinHTTP TLS client and minimal JSON helper:
- Timeout clamping to `[0, i32::MAX]` to prevent negative or overflowing values.
- CRLF and NUL header injection rejection.
- 32 MiB response body size cap.
- Guaranteed handle teardown across success and error paths.
- Structured `json_extract_string` helper for extracting string fields from JSON responses.

### `src/keys.blood`
Secure API key loading and sanitization:
- UTF-8 BOM-safe file loader and whitespace sanitizer.
- Handles `export ` prefixes while preserving base64 `=` padding characters.
- Strips surrounding quotes before stripping `Bearer ` prefixes.
- Zeroizes sensitive key buffers in place with `RtlZeroMemory`.

### `src/ui_http_tests.blood`
Unit and behavioral test suite covering UTF conversion, DPI math, header/timeout validation, JSON extraction, and key sanitization. Runs completely offline with **zero external network calls**.

## Verification

Run type-checking and the offline test suite using a temporary database path:

```powershell
blood --db <tmp_db> check
blood --db <tmp_db> test
```
