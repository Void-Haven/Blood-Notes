# `blood_win_dxgi_mf`

Pure Blood 0.0.26 Windows media kit for DXGI Desktop Duplication, D3D11 Video Processor GPU color conversion, Media Foundation H.264/NVENC encoding, and MP4 muxing — **zero external dependencies, zero C/C++ shims**.

## Overview

`blood_win_dxgi_mf` exposes direct Win32/D3D11/DXGI/Media Foundation bindings and COM vtable dispatch entirely in Blood (`namespace blood_win_dxgi_mf`), paired with pure-Blood pixel/audio compute kernels that have zero FFI and zero `std.Unsafe`.

## Architecture

| Module | Purpose |
|---|---|
| `src/media_com.blood` | Win64 `@repr(C)` ABI structs (`MediaGuid`, `MediaVariant`, `MediaMftRegisterTypeInfo`), COM vtable slot constants, verified SDK GUIDs, isolated `@indirect` `MediaComVtbl` service, direct `MediaWinApi` service, `vtbl_slot` / `com_release` / `com_query_interface`. |
| `src/media_dxgi.blood` | DXGI Desktop Duplication (`dxgi_dup_*`), D3D11 Video Processor GPU BGRA→NV12 pipeline (`dxgi_vp_*`), staging-texture CPU fallback (`dxgi_staging_*`), GDI fallback capture, and overflow-safe dimension/size validators (`dxgi_validate_dims`, `dxgi_validate_even_dims`, `dxgi_nv12_size`, `dxgi_bgra_size`). |
| `src/media_mf.blood` | Media Foundation H.264 encoder (`mf_video_open`, `mf_video_get_seq_hdr`, `mf_video_step`, `mf_video_drain_pkt`, `mf_video_close`) and `IMFSinkWriter` MP4 muxer (`mf_mux_open`, `mf_mux_write_h264`, `mf_mux_write_pcm`, `mf_mux_finalize`, `mf_mux_close`). |
| `src/media_kernels.blood` | Pure-Blood compute kernels (no FFI, no `std.Unsafe`): `normalize_video_params`, `bgra_to_nv12_scale`, `float32_to_i16_stereo`, `format_video_mode`. |
| `src/dxgi_mf_tests.blood` | Unit tests, Win64 ABI layout assertions, DXGI pure helper tests, and safe read-only COM/DXGI/MF runtime probes. |

## DXGI Desktop Duplication & D3D11 Video Processor

- Acquires desktop frames via `IDXGIOutput1::DuplicateOutput` and `IDXGIOutputDuplication::AcquireNextFrame`, handling `DXGI_HR_ACCESS_LOST` and `DXGI_HR_WAS_STILL_DRAWING` cleanly.
- Converts and scales BGRA8 frames to NV12 on the GPU using a 3-slot `NV12` texture pool (`DXGI_NV12_POOL_SIZE = 3`) and `ID3D11VideoProcessorBlt`.
- Reallocates the `NV12` pool whenever output dimensions change, preventing stale texture reuse.
- Falls back to staging-texture readback and GDI `StretchBlt` when GPU-direct paths are unavailable.

## Media Foundation H.264/NVENC & MP4 Muxing

- Discovers hardware (NVENC preferred) and software H.264 encoders via `MFTEnumEx` with by-value `move category: MediaGuid` (16-byte Win64 ABI).
- Configures `ICodecAPI` rate control, bitrate, low-latency, real-time mode, B-frame count, and GOP size using the exact 24-byte Win64 `MediaVariant` layout (`vt: u16`, 6 bytes reserved, 8 bytes payload, 8 bytes pad).
- Polls asynchronous encoder events using `MF_EVENT_FLAG_NO_WAIT` (`1u32`) in a bounded loop, treating `MF_E_NO_EVENTS_AVAILABLE` as non-fatal.
- Validates every `IMFMediaBuffer::Lock` result and returns explicit error codes (`MF_ERR_BUFFER_TOO_SMALL`, `MF_ERR_LOCK_FAILED`) instead of dropping packets or writing uninitialized memory.
- Muxes H.264 access units and 16-bit PCM audio into MP4 containers via `IMFSinkWriter`.

## Pure-Blood Kernels

- **`bgra_to_nv12_scale`**: Nearest-neighbor scaling and BT.601 integer Q16.16 BGRA8→NV12 conversion with overflow-safe `i64` bounds checks for pitch, source, and destination buffers.
- **`float32_to_i16_stereo`**: Converts interleaved IEEE-754 float32 PCM (mono, stereo, or multi-channel such as 5.1 front L/R) to stereo `i16`, clamping to `[-1.0, 1.0]` and mapping `NaN` to silence and `±Inf` to `±32767`.
- **`normalize_video_params`**: Clamps dimensions to even `[2, 16384]` and fills default FPS (`60`) and bitrate (`8_000_000` bps) when non-positive.
- **`format_video_mode`**: Produces human-readable encoder + capture pipeline mode strings.

## `/DELAYLOAD` Zero-Idle Footprint

`package.blood` configures Windows linker delay-loading for the heavy multimedia DLLs:

```text
-Wl,/DELAYLOAD:d3d11.dll
-Wl,/DELAYLOAD:dxgi.dll
-Wl,/DELAYLOAD:mfplat.dll
-Wl,/DELAYLOAD:mfreadwrite.dll
```

Applications linking `blood_win_dxgi_mf` pay zero startup DLL load or VRAM cost until a DXGI, D3D11, or Media Foundation entry point is actually called.

## Quickstart

```sh
blood --db <store-dir> check
blood --db <store-dir> test
```
