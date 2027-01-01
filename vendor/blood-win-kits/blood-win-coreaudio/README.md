# blood_win_coreaudio

Standalone pure Blood `0.0.26` library kit for Windows CoreAudio COM device/session mixing, default-device switching, and WASAPI loopback/microphone audio capture.

- **Version:** `0.1.0`
- **External `deps`:** None (zero sibling path dependencies)
- **Native shims:** None (zero `.c`/`.cpp`/`.h`/`.ps1`/`.vbs`/`.rc` files)
- **Linked Windows libraries:** `ole32`, `oleaut32`, `uuid`, `kernel32`, `advapi32`
- **FFI symbols:** `["*", "@indirect"]`

## Layout

- `package.blood` — Standalone library manifest
- `src/coreaudio_com.blood` — CoreAudio COM interfaces, `IPolicyConfig` / `IPolicyConfigVista`, 24-byte `PROPVARIANT`, surrogate-safe UTF-16 <-> UTF-8, dynamic `QueryFullProcessImageNameW`
- `src/wasapi_capture.blood` — WASAPI loopback (`wasapi_open_loopback`) and microphone (`wasapi_open_mic`) capture with safe PCM/float32-to-stereo conversion
- `src/mixer_math.blood` — Pure volume clamping, percentage conversion, delta auto-unmute, peak smoothing, session name resolution, deterministic sorting, and case-insensitive device lookup
- `src/coreaudio_tests.blood` — Unit tests and strictly **read-only** live CoreAudio enumeration tests

## COM VTable Slots

| Interface | Slot | Method |
| --- | ---: | --- |
| `IUnknown` | 0 | `QueryInterface` |
| `IUnknown` | 1 | `AddRef` |
| `IUnknown` | 2 | `Release` |
| `IMMDeviceEnumerator` | 3 | `EnumAudioEndpoints` |
| `IMMDeviceEnumerator` | 4 | `GetDefaultAudioEndpoint` |
| `IMMDeviceCollection` | 3 | `GetCount` |
| `IMMDeviceCollection` | 4 | `Item` |
| `IMMDevice` | 3 | `Activate` |
| `IMMDevice` | 4 | `OpenPropertyStore` |
| `IMMDevice` | 5 | `GetId` |
| `IPropertyStore` | 5 | `GetValue` |
| `IAudioEndpointVolume` | 7 | `SetMasterVolumeLevelScalar` |
| `IAudioEndpointVolume` | 9 | `GetMasterVolumeLevelScalar` |
| `IAudioEndpointVolume` | 14 | `SetMute` |
| `IAudioEndpointVolume` | 15 | `GetMute` |
| `IAudioMeterInformation` | 3 | `GetPeakValue` |
| `IAudioSessionManager2` | 5 | `GetSessionEnumerator` |
| `IAudioSessionEnumerator` | 3 | `GetCount` |
| `IAudioSessionEnumerator` | 4 | `GetSession` |
| `IAudioSessionControl` | 3 | `GetState` |
| `IAudioSessionControl` | 4 | `GetDisplayName` |
| `IAudioSessionControl2` | 12 | `GetSessionIdentifier` |
| `IAudioSessionControl2` | 13 | `GetSessionInstanceIdentifier` |
| `IAudioSessionControl2` | 14 | `GetProcessId` |
| `IAudioSessionControl2` | 15 | `IsSystemSoundsSession` |
| `ISimpleAudioVolume` | 3 | `SetMasterVolume` |
| `ISimpleAudioVolume` | 4 | `GetMasterVolume` |
| `ISimpleAudioVolume` | 5 | `SetMute` |
| `ISimpleAudioVolume` | 6 | `GetMute` |
| `IAudioClient` | 3 | `Initialize` |
| `IAudioClient` | 8 | `GetMixFormat` |
| `IAudioClient` | 10 | `Start` |
| `IAudioClient` | 11 | `Stop` |
| `IAudioClient` | 14 | `GetService` |
| `IAudioCaptureClient` | 3 | `GetBuffer` |
| `IAudioCaptureClient` | 4 | `ReleaseBuffer` |
| `IAudioCaptureClient` | 5 | `GetNextPacketSize` |

### `IPolicyConfig` (slot 13) vs `IPolicyConfigVista` (slot 12)

Windows exposes undocumented COM interfaces for switching the default audio endpoint across all three roles (`E_CONSOLE = 0`, `E_MULTIMEDIA = 1`, `E_COMMUNICATIONS = 2`):

| Interface | `SetDefaultEndpoint` Slot | CLSID | IID |
| --- | ---: | --- | --- |
| `IPolicyConfig` (Win7+) | **13** | `{870af99c-171d-4f9e-af0d-e63df40c2bc9}` | `{f8679f50-850a-41cf-9c72-430f290290c8}` |
| `IPolicyConfigVista` (fallback) | **12** | `{294935ce-f637-4e7c-a41b-ab255460b862}` | `{568b9108-44bf-40b4-9006-86afe5b5a620}` |

`policy_set_default_endpoint(dev_id)` attempts `IPolicyConfig` first, falls back to `IPolicyConfigVista`, and returns `true` only when all three roles succeed.

## Win64 `PROPVARIANT` Layout (24 Bytes)

`dev_get_friendly_name` reads `PKEY_Device_FriendlyName` using the exact 24-byte Win64 `PROPVARIANT` layout and always calls `ole32!PropVariantClear` afterward to release `VT_LPWSTR` allocations:

| Offset | Size | Field | Type |
| ---: | ---: | --- | --- |
| 0 | 2 | `vt` | `u16` |
| 2 | 6 | `r1`, `r2`, `r3` | `u16` x 3 |
| 8 | 8 | `ptr_or_val` | `u64` |
| 16 | 8 | `pad` | `u64` |

## WASAPI Capture

- `wasapi_open_loopback()` opens the default render device with `AUDCLNT_STREAMFLAGS_LOOPBACK` (`0x00020000`) in shared mode.
- `wasapi_open_mic()` opens the default capture device in shared mode.
- `wasapi_classify_wfx(tag, bits, valid_bits, has_subformat, subformat)` classifies:
  - `WAVE_FORMAT_IEEE_FLOAT` (32-bit)
  - `WAVE_FORMAT_PCM` (16-bit, 24-bit packed, 24-in-32, 32-bit)
  - `WAVE_FORMAT_EXTENSIBLE` matching `KSDATAFORMAT_SUBTYPE_IEEE_FLOAT` or `KSDATAFORMAT_SUBTYPE_PCM`
- `wasapi_convert_pcm_to_f32_stereo(src, frames, channels, block_align, format_kind, mut out_samples)` converts mono/stereo/multi-channel packets into clamped stereo `f32` samples and rejects invalid geometry (`-1`), oversized packets (`-2`), and unsupported formats (`-3`).
- `wasapi_read_f32(handle, mut out_samples, max_samples)` reads the next packet (zero-filling `AUDCLNT_BUFFERFLAGS_SILENT`), rejecting packets exceeding `max_samples / 2` without silent truncation.
- `wasapi_close(handle)` stops `IAudioClient`, releases all COM interfaces, frees the mix format via `CoTaskMemFree`, uninitializes COM if initialized by the open call, and frees the context.

## API Reference

### `src/coreaudio_com.blood`
- Types: `GUID`, `PROPERTYKEY`, `PROPVARIANT`
- Services: `CoreAudioVtbl`, `OleAudio`, `KernelAudio`
- UTF-16/UTF-8: `utf16_to_utf8`, `utf16_ptr_to_utf8`, `utf8_to_utf16_z`
- COM lifecycle: `com_begin`, `com_end`, `com_release`, `vtbl_slot`
- Enumeration: `enum_create`, `enum_audio_endpoints`, `enum_active_render_devices`, `enum_active_capture_devices`, `coll_get_count`, `coll_item`, `get_default_audio_endpoint`, `enum_get_default_render`, `enum_get_default_capture`
- Device & properties: `dev_activate`, `dev_activate_endpoint_vol`, `dev_activate_meter`, `dev_activate_session_mgr2`, `dev_open_property_store`, `dev_get_friendly_name`, `dev_get_id`
- Endpoint volume & meter: `epvol_get_scalar`, `epvol_set_scalar`, `epvol_get_mute`, `epvol_set_mute`, `meter_get_peak`
- Sessions: `mgr_get_session_enum`, `senum_get_count`, `senum_get_session`, `sctrl_get_state`, `sctrl_get_display_name`, `sctrl_qi_ctrl2`, `sctrl_qi_simple_vol`, `sctrl_qi_meter`, `sctrl2_get_session_id`, `sctrl2_get_instance_id`, `sctrl2_get_pid`, `sctrl2_is_system_sounds`, `svol_set_vol`, `svol_get_vol`, `svol_set_mute`, `svol_get_mute`
- Default switching & process path: `policy_set_default_endpoint`, `pid_get_exe_path_utf8`, `current_pid`

### `src/wasapi_capture.blood`
- Types: `WAVEFORMATEX`, `WasapiCtx`
- Services: `WasapiWinApi`, `WasapiVtbl`
- Functions: `wasapi_classify_wfx`, `wasapi_convert_pcm_to_f32_stereo`, `wasapi_open_loopback`, `wasapi_open_mic`, `wasapi_read_f32`, `wasapi_close`

### `src/mixer_math.blood`
- Types: `AudioDeviceInfo`, `AudioSessionInfo`
- Helpers: `clone_device`, `clone_session`, `eq_ignore_ascii_case`, `contains_ignore_ascii_case`
- Volume/peak: `clamp_scalar`, `clamp_unit`, `volume_to_pct`, `pct_to_volume`, `apply_volume_delta`, `smooth_peak_value`
- Sessions/devices: `path_basename`, `extract_exe_from_session_id`, `resolve_session_name`, `ascii_lower_cmp_lt`, `session_sort_lt`, `sorted_sessions`, `find_default_device_idx`, `parse_i32_ascii`, `match_device_idx`

## Standalone Verification

```powershell
Set-Location blood-win-coreaudio
blood --db .tmp_blood_db check
blood --db .tmp_blood_db test
Remove-Item -Recurse -Force .tmp_blood_db*
```

The live test suite is strictly read-only: it enumerates devices, reads volume/mute/peak levels, and inspects session counts without modifying system audio state.
