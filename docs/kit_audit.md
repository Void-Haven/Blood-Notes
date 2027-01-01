# Vendored `blood-win-kits` Audit

Code-grounded audit of all 10 Windows foundation kits vendored read-only under `vendor/blood-win-kits/` for **Blood Notes** (Blood `0.0.26`, Win64 single-EXE target).

> **Immutability Rule:** `vendor/blood-win-kits/**` is strictly read-only. Never modify vendored kit files in place; wrap or extend them in workspace packages instead.

---

## 1. Summary Table

| Directory (`vendor/blood-win-kits/...`) | Package Name | `src/` Files | `src/` LOC | Total `.blood` Files | Total LOC | Windows Link Libs |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `blood-win-com` | `blood_win_com` | 8 | 1,262 | 9 | 1,281 | `ole32`, `oleaut32`, `kernel32`, `runtimeobject`, `uuid` |
| `blood-win-ui-http` | `blood_win_ui_http` | 6 | 2,372 | 7 | 2,392 | `user32`, `gdi32`, `kernel32`, `shell32`, `advapi32`, `winhttp`, `dwmapi`, `ole32`, `uuid` |
| `blood-win-dxgi-mf` | `blood_win_dxgi_mf` | 5 | 4,624 | 6 | 4,652 | `d3d11`, `dxgi`, `mfplat`, `mfuuid`, `mfreadwrite`, `ole32`, `oleaut32`, `uuid`, `kernel32`, `gdi32`, `user32` (delay-loaded: `d3d11.dll`, `dxgi.dll`, `mfplat.dll`, `mfreadwrite.dll`) |
| `blood-png` | `blood_png` | 3 | 1,155 | 4 | 1,169 | `ole32`, `windowscodecs`, `kernel32` |
| `blood-win-coreaudio` | `blood_win_coreaudio` | 4 | 1,940 | 5 | 1,956 | `ole32`, `oleaut32`, `uuid`, `kernel32`, `advapi32` |
| `blood-win-sapi` | `blood_win_sapi` | 2 | 652 | 3 | 668 | `ole32`, `kernel32` |
| `blood-win-dpapi-acl` | `blood_win_dpapi_acl` | 6 | 1,123 | 7 | 1,138 | `crypt32`, `advapi32`, `kernel32`, `user32` |
| `blood-win-sysutils` | `blood_win_sysutils` | 6 | 4,107 | 7 | 4,125 | `kernel32`, `ntdll`, `shell32`, `advapi32`, `ws2_32`, `user32`, `psapi` |
| `blood-win-pe-builder` | `blood_win_pe_builder` | 6 | 2,578 | 7 | 2,604 | `kernel32`, `imagehlp` |
| `blood-win-installer-kit` | `blood_win_installer_kit` | 8 | 2,132 | 9 | 2,149 | `kernel32`, `user32`, `shell32`, `advapi32`, `ole32`, `uuid` |
| **Total (10 kits)** | — | **54** | **21,945** | **64** | **22,134** | Pure Win32/COM/WinRT system libraries |

*Note: `Total .blood Files` includes each kit's root `package.blood` manifest in addition to `src/*.blood`. All 10 kits are at version `0.1.0` and have zero external third-party package dependencies.*

---

## 2. CRITICAL Single-EXE Hazard: `blood-win-com` Callback Vtable Allocation

**Location:** `vendor/blood-win-kits/blood-win-com/src/callback.blood:109-121` (`com_callback_alloc_from_exports`)

```blood
pub fn com_callback_alloc_from_exports(user_data: u64) -> u64 needs { std.Unsafe, CallbackApi } {
    ...
    let qi_fp = CallbackApi.GetProcAddress(hmod, c"bwc_cb_qi")
    let addref_fp = CallbackApi.GetProcAddress(hmod, c"bwc_cb_addref")
    let release_fp = CallbackApi.GetProcAddress(hmod, c"bwc_cb_release")
    let invoke_fp = CallbackApi.GetProcAddress(hmod, c"bwc_cb_invoke")
    com_callback_alloc(qi_fp, addref_fp, release_fp, invoke_fp, user_data)
}
```

### Why This Crashes in Single-`.exe` Builds
`com_callback_alloc_from_exports` resolves `bwc_cb_qi`, `bwc_cb_addref`, `bwc_cb_release`, and `bwc_cb_invoke` via `GetProcAddress` on the current module. In a single-`.exe` build (without a DLL export table exposing those symbols), `GetProcAddress` returns `0` (`NULL`). Those zero pointers are written directly into the COM vtable, causing an immediate **`0xC0000005` (Access Violation)** on the first COM vtable dispatch.

### Required Safe Pattern (Blood `0.0.26`)
NEVER call `com_callback_alloc_from_exports` in a single-`.exe` binary. Instead, resolve `@export` symbol addresses at link time via `extern service` + `@c_symbol` + `std.ffi.CFn<...>.raw()` and pass them directly to `com_callback_alloc(qi_fp, addref_fp, release_fp, invoke_fp, user_data)`:

```blood
@export("bn_cb_qi")
pub fn bn_cb_qi(this: u64, riid_ptr: u64, ppv_ptr: u64) -> i32 { ... }

extern service CbSymbols {
    @c_symbol("bn_cb_qi")
    fn qi_sym() -> std.ffi.CFn<fn(u64, u64, u64) -> i32>
}

// Obtain raw function pointer address safely in single-EXE builds:
let qi_fp: u64 = CbSymbols.qi_sym().raw()
```

---

## 3. Pure-Blood ZIP, Deflate, PE, and Installer Modules

Critical for Blood Notes `.vitae` archive packaging/extraction and `voices-v1.0.bin` (NPZ/ZIP voice pack) loading without any external archive binaries or C libraries:

### `blood-win-installer-kit` (`blood_win_installer_kit`) — ZIP Reader & Installer Runtime
- **`src/zip.blood` (502 LOC):** Pure-Blood ZIP parser/extractor built on `std.compress.deflate.inflate_raw` and `std.hash.crc32`.
  - Supports **STORE (`method == 0`)** and **DEFLATE (`method == 8`)** entries with LFH/CDH method and CRC-32 verification.
  - Built-in zip-bomb and path-traversal defenses: `DEFAULT_MAX_ZIP_ENTRIES = 4096`, `DEFAULT_MAX_ZIP_TOTAL_BYTES = 536_870_912` (512 MiB), `ZipLimits`, `validate_zip_path_safe`, `sanitize_zip_rel_path`.
  - Key APIs: `parse_and_unpack_zip`, `parse_and_unpack_zip_with_limits`, `extract_zip_to_dir`, `extract_zip_to_dir_with_limits`, `extract_zip_to_dir_with_bytes`, `read_raw_payload_bytes`, `crc32_ieee`.
- **`src/registry.blood` (154 LOC):** HKCU Uninstall registry registration/removal (`register_uninstall_entry`, `remove_uninstall_entry`, `UninstallEntry`).
- **`src/shortcut.blood` (147 LOC):** Shell `.lnk` shortcut creation via COM (`create_shortcut`, `create_shortcut_w`, `ShortcutOptions`).
- **`src/process.blood` (185 LOC):** Graceful window close + process enumeration/termination under an install directory (`close_processes_in_dir`, `is_path_strictly_under_dir`).
- **`src/self_delete.blood` (310 LOC):** Safe temp-copy self-deleting uninstaller worker (`trigger_self_delete`, `run_self_delete_worker`, `delete_tree_w`).

### `blood-win-pe-builder` (`blood_win_pe_builder`) — ZIP Writer & PE Resource/Header Tooling
- **`src/zip.blood` (502 LOC):** Pure-Blood ZIP archive builder and single-entry extractor using `std.compress.deflate.deflate` and `std.hash.crc32`.
  - Automatically chooses DEFLATE (`method == 8`) when smaller than raw payload, otherwise STORE (`method == 0`).
  - Key APIs: `ZipInputEntry`, `build_zip_bytes`, `write_zip_file`, `extract_zip_entry`, `verify_zip_entry_pe_gui`, `cmd_zip`.
- **`src/pe.blood` (407 LOC):** PE32/PE32+ header parser, GUI subsystem patcher, `CheckSumMappedFile` checksum patcher, and `RT_RCDATA` resource embedder/verifier (`parse_pe_bytes`, `set_gui_subsystem`, `patch_pe_checksum`, `verify_pe_file`, `embed_rcdata_and_verify`, `read_rcdata_resource`).
- **`src/guard.blood` (170 LOC) & `src/loc.blood` (480 LOC):** Repository pure-Blood guard (`check_no_c_dir`) and package LOC scanner (`scan_loc`).

*Note: `blood-win-installer-kit/src/zip.blood` (reader/unpacker) and `blood-win-pe-builder/src/zip.blood` (writer + targeted extractor) are distinct, complementary modules.*

---

## 4. Confirmed Capability Gaps

### `blood-win-sapi` (`blood_win_sapi`)
- **Present:** SAPI 5.4 **TTS (`ISpVoice`) only** (`src/sapi.blood`, 415 LOC; 72 `ISpVoice`/`Speak` references; `SPF_*` flags, rate/volume bounds, async/sync speech).
- **Missing (0 occurrences in kit):** Speech recognition (`ISpRecognizer`, `ISpRecoContext`, `ISpRecoGrammar`, dictation/SRGS grammar APIs). Blood Notes STT must use its own ONNX Runtime / Whisper / Sherpa pipeline rather than `blood-win-sapi`.

### `blood-win-ui-http` (`blood_win_ui_http`)
- **Present:** Win32 windowing/GDI (`src/win32.blood`, 764 LOC), dark titlebar & DWM glass backdrop (`src/theme.blood`, 367 LOC), single-instance mutex & system tray (`src/instance_tray.blood`, 220 LOC), WinHTTP HTTPS client + JSON helpers (`src/http.blood`, 405 LOC), and API key resolution/wiping (`src/keys.blood`, 228 LOC).
- **Missing (0 occurrences in kit):**
  - **Direct2D (`ID2D1*`)**: 0 references.
  - **DirectWrite (`IDWrite*`)**: 0 references.
  - **WebSocket (`WinHttpWebSocket*`)**: 0 references.
  Any GPU-accelerated 2D canvas, rich DirectWrite typography, or WebSocket transport must be implemented in Blood Notes' own workspace packages.

---

## 5. Per-Kit Module & API Inventory

1. **`blood-win-com` (`blood_win_com`)** — 8 `src/` files, 1,262 LOC
   - `com.blood`: `HRESULT` constants (`S_OK`, `E_*`, `RPC_E_CHANGED_MODE`), `COINIT_*`, `CLSCTX_*`, `IUnknown` vtable slots, COM init/uninit/release helpers.
   - `guid.blood`: `Guid`, byte/string conversions, `iid_iunknown`, `iid_iagile_object`, `iid_iasync_info`, `iid_iclosable`.
   - `bstr.blood`: UTF-8/UTF-16 conversion, `bstr_alloc`, `bstr_to_str`, `bstr_free`.
   - `variant.blood`: `Variant`, `PropVariant`, `VT_*` constants.
   - `winrt.blood`: `ro_init_mta`/`sta`, `hstring_create`/`delete`/`to_str`, `ro_get_activation_factory`.
   - `callback.blood`: `ComCallbackBase`, `com_callback_alloc` (safe with explicit pointers), `com_callback_alloc_from_exports` (**UNSAFE in single-EXE**), SRWLock refcounting & event signaling.
   - `lib.blood`, `com_tests.blood`.
2. **`blood-win-ui-http` (`blood_win_ui_http`)** — 6 `src/` files, 2,372 LOC
   - `win32.blood`: Win32 message/window/GDI constants and `Win32` `extern service`.
   - `http.blood`: `https_request`, `HttpResponse`, `json_escape`, `json_extract_string`, header CRLF/NUL validation.
   - `instance_tray.blood`: `acquire_single_instance`, `activate_existing_window`, `add_tray_icon`, `update_tray_icon`, `remove_tray_icon`, `create_rounded_icon`.
   - `theme.blood`: `UiPalette`, `default_dark_palette`, `enable_dark_titlebar`, `enable_glass_backdrop`.
   - `keys.blood`: `resolve_key_bytes`, `read_key_file`, `build_bearer_header_w`, `wipe_bytes`.
   - `ui_http_tests.blood`.
3. **`blood-win-dxgi-mf` (`blood_win_dxgi_mf`)** — 5 `src/` files, 4,624 LOC
   - `media_com.blood`: DXGI/D3D11/MF GUIDs, vtable slot constants, `MediaVariant`.
   - `media_dxgi.blood`: Desktop Duplication (`DxgiDupState`), GPU Video Processor NV12 pipeline (`DxgiGpuVpPipeline`), staging fallback (`DxgiStagingFallback`).
   - `media_mf.blood`: Media Foundation H.264 encoder & MP4 muxer (`mf_video_open`/`step`/`drain_pkt`/`close`, `mf_mux_open`/`write_h264`/`write_pcm`/`finalize`/`close`).
   - `media_kernels.blood`: `bgra_to_nv12_scale`, `float32_to_i16_stereo`, `normalize_video_params`.
   - `dxgi_mf_tests.blood`.
4. **`blood-png` (`blood_png`)** — 3 `src/` files, 1,155 LOC
   - `png.blood`: Pure-Blood PNG encoder/verifier (`encode_rgba`, `encode_bgra`, `encode_rgb`, `save_bgra_png`, `verify_png`, `parse_ihdr`, DIB helpers).
   - `wic.blood`: Windows Imaging Component fallback (`wic_is_available`, `wic_encode_bgra_to_file`).
   - `png_tests.blood`.
5. **`blood-win-coreaudio` (`blood_win_coreaudio`)** — 4 `src/` files, 1,940 LOC
   - `coreaudio_com.blood`: MMDevice enumerator, `PROPERTYKEY`, `PROPVARIANT`, `IPolicyConfig` default device switching.
   - `wasapi_capture.blood`: `WasapiCtx`, `WAVEFORMATEX`, shared-mode & loopback WASAPI capture, PCM-to-f32 stereo conversion (`wasapi_classify_wfx`, `wasapi_convert_pcm_to_f32_stereo`).
   - `mixer_math.blood`: `AudioDeviceInfo`, `AudioSessionInfo`, volume/peak smoothing, session sorting/matching.
   - `coreaudio_tests.blood`.
6. **`blood-win-sapi` (`blood_win_sapi`)** — 2 `src/` files, 652 LOC
   - `sapi.blood`: `ISpVoice` COM wrapper for local TTS only.
   - `sapi_tests.blood`.
7. **`blood-win-dpapi-acl` (`blood_win_dpapi_acl`)** — 6 `src/` files, 1,123 LOC
   - `dpapi.blood`: `dpapi_protect`, `dpapi_unprotect`, entropy variants (`CryptProtectData`/`CryptUnprotectData`).
   - `store.blood`: Owner-only SDDL (`D:P(A;;FA;;;OW)`), atomic encrypted file store (`write_encrypted_file_atomic`, `read_encrypted_file`), `DACL` envelope, secure memory wiping (`wipe_bytes`).
   - `capture_clip.blood`: `exclude_window_from_capture` (`WDA_EXCLUDEFROMCAPTURE`), sensitive clipboard read/write/exclusion formats.
   - `ffi.blood`, `lib.blood`, `dpapi_acl_tests.blood`.
8. **`blood-win-sysutils` (`blood_win_sysutils`)** — 6 `src/` files, 4,107 LOC
   - `archive_args.blood`: Safe `tar.exe` argument escaping/quoting and archive path validation.
   - `cpu_prio.blood`: CPU topology, process priority classes, power throttling, NT I/O priority.
   - `gpu_proc.blood`: Dynamic `nvml.dll` loader (`NvmlApi`), GPU telemetry, process suspend/resume.
   - `qr_lan.blood`: Pure-Blood QR code generator (`qr_encode`, `qr_render_ascii`), binary endian helpers, minimal HTTP request parser.
   - `recycle_bin.blood`: Safe `SHFileOperationW` recycle bin deletion with reparse-point guard (`move_to_recycle_bin`).
   - `sysutils_tests.blood`.
9. **`blood-win-pe-builder` (`blood_win_pe_builder`)** — 6 `src/` files, 2,578 LOC (CLI entry `blood_win_pe_builder.main`)
   - `pe.blood`, `zip.blood`, `guard.blood`, `loc.blood`, `main.blood`, `builder_tests.blood`.
10. **`blood-win-installer-kit` (`blood_win_installer_kit`)** — 8 `src/` files, 2,132 LOC
    - `zip.blood`, `registry.blood`, `shortcut.blood`, `process.blood`, `self_delete.blood`, `ffi.blood`, `lib.blood`, `installer_kit_tests.blood`.

---

## 6. `workspace.blood` Explicit Member List Behavior (Blood `0.0.26`)

On Blood `0.0.26`, workspace discovery requires **explicit member paths** in `workspace.blood` rather than wildcard globs. All 10 vendored kits must be listed explicitly alongside workspace packages:

```blood
Workspace {
    members: [
        "vendor/blood-win-kits/blood-win-com",
        "vendor/blood-win-kits/blood-win-ui-http",
        "vendor/blood-win-kits/blood-win-dxgi-mf",
        "vendor/blood-win-kits/blood-png",
        "vendor/blood-win-kits/blood-win-coreaudio",
        "vendor/blood-win-kits/blood-win-sapi",
        "vendor/blood-win-kits/blood-win-dpapi-acl",
        "vendor/blood-win-kits/blood-win-sysutils",
        "vendor/blood-win-kits/blood-win-pe-builder",
        "vendor/blood-win-kits/blood-win-installer-kit",
        // ... Blood Notes workspace packages
    ],
}
```
