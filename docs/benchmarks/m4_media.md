# M4 Media Kit (`kits/blood-win-media`) — Benchmark & Honesty-Ladder Receipt

- **Compiler:** `blood 0.0.26 (#2be6ca2d, store vintage #33f2e756)`
- **Target Hardware:** NVIDIA GeForce GTX 980 (4 GB VRAM, Win64)
- **Paths:** Generic relative paths only (`kits/blood-win-media/`)

## Honesty Ladder Status

| Check | Status | Notes |
| --- | --- | --- |
| `blood --db .blood_db_m4_2 check` | `unit_verified` | `ok: check` (exit 0) |
| `blood --db .blood_db_m4_2 test` | `unit_verified` | `executed=14 passed=14 failed=0 skipped=0 refused=0` (M4.1 + M4.2) |
| `blood --db .blood_db_m4_2 lint` | `unit_verified` | `0` warnings/findings (exit 0) |
| Live GTX 980 `IDXGIAdapter3::QueryVideoMemoryInfo` | `contract_verified` | Offline state-machine/budget invariants verified; live driver run requires interactive GPU session |

## Key Invariants Covered

1. **Idle state:** `0` MB VRAM delta, `0` live COM refs (`CAPTURE_UNLOADED`, `PLAYER_STOPPED`).
2. **Armed budget:** `vram_bytes <= 33554432` (32 MB) enforced by `ARMED_VRAM_BUDGET_BYTES`.
3. **WASAPI event-driven render:** `AUDCLNT_STREAMFLAGS_EVENTCALLBACK` (`0x00040000`) enforced with zero `Sleep(1)` busy-poll loops.
4. **Crash-truncated fMP4 playability:** `ftyp` + `moov` + 3 `moof`/`mdat` fragments truncated mid-fragment 3 validates `valid_fragments == 2`, `truncated_tail == true`, and plays the valid prefix to `PLAYER_EOF`.
5. **First-keyframe PNG thumbnail:** NV12 / BGRA -> RGBA -> downscale -> pure-Blood PNG encoder emitting valid `89 50 4E 47 0D 0A 1A 0A` signature, `IHDR`, `IDAT`, and `IEND`.
6. **Teardown:** `0` leaked COM handles and VRAM delta returned to baseline `0`.
