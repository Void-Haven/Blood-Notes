# Gate G4 Results — Pure Blood `0.0.26` Win32 + D3D11 + DXGI Flip-Model + Direct2D + DirectWrite

Sanitized live benchmark receipts for `spikes/g4_d2d_text` (standalone single-EXE, 100% pure Blood `0.0.26`).

## Build & Verification Receipts

- Toolchain: `blood 0.0.26 (#2be6ca2d, store vintage #33f2e756)`
- Isolated DB: `--db .blood_db_g4`
- `blood --db .blood_db_g4 check` -> `ok: check`
- `blood --db .blood_db_g4 test` -> `ok listed=0 picked=5 executed=0 passed=5 failed=0 skipped=0 refused=0 cached=5`
- `blood --db .blood_db_g4 lint` -> `ok: 0 lint findings`
- `blood --db .blood_db_g4 build --release` -> `ok: built g4_d2d_text.main -> g4_d2d_text.exe`
- Live run: `g4_d2d_text.exe --bench` -> `EXIT=0`

## Architecture Verified

- **Single-EXE `WndProc` (Zero `com_callback_alloc_from_exports`):** Exported via `@export("g4_wnd_proc")`, bound via `extern service WndProcSym { @c_symbol("g4_wnd_proc") fn get_wnd_proc() -> std.ffi.CFn<...> }`, passed as `.raw()` into `WNDCLASSEXA.lpfnWndProc`. Defensive null/pointer guards added against `#7593`.
- **Separated `@indirect` service:** `GfxComVtbl` (`@indirect` COM vtable calls only) is strictly separated from `GfxWinApi` (direct Win32/D3D11/D2D1/DWrite/IMM32/PSAPI imports).
- **Zero `IDWriteInlineObject`:** Virtualized block list renders 100,000 UTF-8 lines + 100 inline card placeholders (drawn directly with D2D rounded rects).
- **Fixed 128-slot `IDWriteTextLayout` ring cache:** Bounded strictly at 128 slots with explicit `IUnknown::Release` on eviction and explicit `ring_invalidate_line` on Piece Table edit.
- **UTF-8 Piece Table + CJK IME caret tracking:** Includes periodic Japanese/Chinese UTF-8 lines and `ImmGetContext` / `ImmSetCompositionWindow` / `ImmReleaseContext` anchored from `IDWriteTextLayout::HitTestTextPosition`.
- **Trimming:** Calls `ID2D1Device::SetMaximumTextureMemory(4 MB)`, `ID2D1Device::ClearResources(0)`, and `IDXGIDevice3::Trim()` on idle and on `WM_SIZE` (`SIZE_MINIMIZED`).

## Live Hardware Benchmark Metrics (`--bench`, 1280x720)

| Metric | Measured Value | Target | Status |
| --- | ---: | --- | --- |
| Adapter mode | `HARDWARE` | Hardware D3D11 | PASS |
| Lines loaded | `100,000` | `100,000` | PASS |
| Inline card placeholders | `100` (no `IDWriteInlineObject`) | `100` | PASS |
| Measured frames | `200` | `200` | PASS |
| `Present1` failures | `0` | `0` | PASS |
| Layout ring occupancy | `128 / 128` (`6,175` misses, `6,047` evictions) | `<= 128` | PASS |
| Latency min | `3.830 ms` (`3,830 us`) | — | — |
| Latency p50 | `4.495 ms` (`4,495 us`) | — | — |
| Latency p95 | `7.789 ms` (`7,789 us`) | `< 16.0 ms` | **PASS** |
| Latency p99 | `8.186 ms` (`8,186 us`) | — | — |
| Latency max | `8.645 ms` (`8,645 us`) | — | — |
| CJK IME caret updates | `200 / 200` | Verified | **PASS** |
| Base Win32 window `PrivateUsage` (pre-GPU) | `3.22 MB` (`3,379,200 bytes`) | — | INFO |
| After GPU init `PrivateUsage` | `55.68 MB` (`58,392,576 bytes`) | `< 25 MB` | **FAIL (target)** |
| Idle `PrivateUsage` (after warm-up + trim) | `62.77 MB` (`65,826,816 bytes`) | `< 25 MB` | **FAIL (target)** |
| Post-bench `PrivateUsage` (after trim) | `65.86 MB` (`69,066,752 bytes`) | `< 25 MB` | **FAIL (target)** |
| After GPU init Dedicated VRAM | `8.54 MB` (`8,962,048 bytes`) | `<= 10 MB` | PASS (init) |
| Idle Dedicated VRAM (after warm-up + trim) | `12.52 MB` (`13,135,872 bytes`) | `<= 10 MB` | **FAIL (target)** |
| Post-bench Dedicated VRAM (after trim) | `16.27 MB` (`17,068,032 bytes`) | `<= 10 MB` | **FAIL (target)** |

## Honest Engineering Notes

- **Latency passes decisively:** Even under a worst-case 0% ring-hit workload (jumping 37 lines or directly to inline card regions every frame while mutating the Piece Table with ASCII and CJK UTF-8), p95 keystroke-to-`Present1` is `7.789 ms` (max `8.645 ms`, under half the `16 ms` frame budget).
- **Memory & VRAM gap analysis:** The pure Blood Win32 process + window starts at just `3.22 MB` `PrivateUsage`. Initializing the hardware `D3D11` GPU driver user-mode runtime + `Direct2D` + `DirectWrite` adds `~52.5 MB` `PrivateUsage` (`55.68 MB` total) and `8.54 MB` dedicated VRAM (primarily the `1280x720x4` double-buffered flip-model swap chain at `~7.03 MB` plus driver overhead). CJK shaping over 200 frames grows DirectWrite/Direct2D glyph caches to `16.27 MB` VRAM despite `SetMaximumTextureMemory(4 MB)` and `IDXGIDevice3::Trim()`. Meeting strict `< 25 MB` `PrivateUsage` and `<= 10 MB` dedicated VRAM on a hardware GPU would require either a smaller/deferred swap chain, single-atlas/custom GDI/CPU rasterizer, or WARP/unloaded-surface idle architecture.
- **Note on cleanup:** All temporary build/store artifacts (`.blood_db_g4`, `target/`, `g4_d2d_text.exe`, `.pdb`/`.obj` files) were pruned and deleted after recording these measurements.
