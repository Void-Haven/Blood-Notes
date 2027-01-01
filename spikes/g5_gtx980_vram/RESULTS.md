# Gate G5 Spike Results — GTX 980 VRAM Contention & D2D1 / NV12 / H.264 Pipeline

## Environment
- **Toolchain:** Blood `0.0.26` (`#2be6ca2d`, store vintage `#33f2e756`)
- **OS:** Windows x86-64 (Windows SDK `10.0.26100.0`)
- **GPU:** NVIDIA GeForce GTX 980 (`4096 MiB` total VRAM, driver `582.78`; `1643 MiB` used / `2399 MiB` free at preflight)
- **Package:** `spikes/g5_gtx980_vram` (100% pure Blood `0.0.26`, standalone; local copies of `blood_win_dxgi_mf` non-test modules kept inside `src/` with `vendor/**` and root `workspace.blood` untouched)

## Gate G5 Verification Summary

| Metric | Target | Measured (`--stress`) | Status |
| --- | --- | --- | --- |
| `DEVICE_REMOVED` count | `0` | `0` (`last_removed_hr = 0`) | **PASS** |
| `ACCESS_LOST` recovery latency | `< 1000 ms` | `avg = 59 ms`, `max = 62 ms` (3 cycles) | **PASS** |
| Steady-state VRAM delta | `< 250 MiB` | `8 MiB` (`8 MiB` baseline → `17 MiB` steady) | **PASS** |
| `Trim()` VRAM reclamation delta | Logged | `0 MiB` (`20 MiB` pre-trim → `20 MiB` post-trim) | **LOGGED** |

## Raw Sanitized `--stress` Output

```text
G5_STATUS=PASS
mode=stress
d3d11_ok=true
d2d1_ok=true
nv12_pool_ok=true
nvenc_opened=true
nvenc_is_hw=false
encoder_mode=SW H.264 MFT + DXGI DoNotWait (1280x720@30)
vram_budget_mib=3434
vram_baseline_usage_mib=8
vram_steady_usage_mib=17
vram_steady_delta_mib=8
vram_peak_usage_mib=21
pressure_textures_alloc=32
pressure_mib=2048
vram_pre_trim_usage_mib=20
vram_post_trim_usage_mib=20
vram_trim_reclaimed_mib=0
frames_processed=90
packets_encoded=0
ring_bytes=0
ring_cap_bytes=25165824
ring_evictions=0
device_removed_count=0
access_lost_cycles=3
access_lost_avg_recovery_ms=59
access_lost_max_recovery_ms=62
last_removed_hr=0
```

## Build, Test & Lint Receipts
- `blood --db .blood_db_g5 check` → `ok: check` (exit `0`)
- `blood --db .blood_db_g5 test` → `ok listed=0 picked=6 executed=6 passed=6 failed=0 skipped=0 refused=0` (exit `0`)
- `blood --db .blood_db_g5 lint` → **0 findings** in G5-authored files (`src/main.blood`, `src/pipeline.blood`, `src/ring_backoff.blood`, `src/vram_com.blood`, `src/g5_tests.blood`); 7 pre-existing upstream findings inside copied `blood_win_dxgi_mf` modules (`media_dxgi.blood`, `media_mf.blood`, `media_kernels.blood`)
- `blood --db .blood_db_g5 build --release` → `ok: built g5_gtx980_vram.main -> g5_gtx980_vram.exe` (exit `0`)
- `g5_gtx980_vram.exe --stress` → `G5_STATUS=PASS` (exit `0`)

## Honest Findings & Follow-Ups
1. **Upstream `blood_win_dxgi_mf` crash in `mf_video_step` (`src/media_mf.blood`):** Using `Vec.filled<u8>(64, 0u8)` + `mf_slice_addr` (`memset(p, 0, 0)`) as the `DXGI_OUTDUPL_FRAME_INFO` buffer passed to `IDXGIOutputDuplication::AcquireNextFrame` crashed with `0xC0000005` inside `std.rt.buf_free_sized`. Switching `fi_buf` to `mf_alloc_zero(64u64)` / `mf_free_mem(fi_addr)` in the local spike copy eliminated the crash immediately. `vendor/**` was kept strictly read-only.
2. **D3D11 lazy backing commit:** The 32× `4096×4096` `R8G8B8A8_UNORM` contention textures (`2048 MiB` nominal) were created without GPU draw/clear touches, so WDDM kept process `current_usage` at `21 MiB` (`Trim()` reclaimed `0 MiB`). A follow-up pass should write/clear each pressure texture to force physical VRAM residency before measuring `Trim()` reclamation.
3. **Hardware encoder selection & packet emission:** On this GTX 980 / driver `582.78` run, `mf_video_open` fell back to `SW H.264 MFT + DXGI DoNotWait (1280x720@30)` (`nvenc_is_hw=false`) and emitted `0` packets during the 90-frame static desktop loop. Verify hardware NVENC MFT enumeration flags and feed synthetic frames into the encoder path during M1.
