# Blood Notes — M6.2 Final Verification, Benchmark & Soak Report

> **Epic:** `#7` | **Sub-Issue:** `#58` | **Branch:** `feat/m6-2-e2e-bench-soak`
> **Toolchain:** 100% pure **Blood `0.0.26`** (zero committed non-Blood source/script files, zero committed binaries/weights/local paths).
> **Release Binaries (staged to `%LOCALAPPDATA%\BloodNotes\bin\`):**
> - `blood-notes.exe` — `524,800` bytes (`512.50 KB`)
> - `blood-notes-onnx-worker.exe` — `417,280` bytes (`407.50 KB`)
> - `blood-bench.exe` — `173,568` bytes (`169.50 KB`)

---

## 1. Side-by-Side Comparison: Blood Suite vs. Blood Notes (5 States)

Blood Suite baseline is the recorded M0 ground-truth measurement (`523.54 MB` PrivateUsage, `240.12 MB` WorkingSetSize, `0.78%` idle CPU, `36` threads, `843` handles, `18.07 MB` dedicated VRAM). Blood Notes measurements were captured live on Windows x64 (`12` logical cores, `NVIDIA GeForce GTX 980`) using `blood-bench.exe` and `blood-notes.exe --e2e-full`.

| State | Blood Suite Baseline | Blood Notes (Measured) | Budget / Status |
| :--- | ---: | ---: | :--- |
| **(1) Cold Idle** | `523.54 MB` Private / `240.12 MB` WS / `0.78%` CPU / `36` thr / `843` hdl / `18.07 MB` VRAM | **`3.19 MB` Private / `10.53 MB` WS / `0.00%` CPU / `4` thr / `155` hdl / `9` GDI / `11` USER / `0.00 MB` VRAM** | **PASS** (164× lighter PrivateUsage, 22.8× lighter WS, 0.00% idle CPU) |
| **(2) Active 10k-line Edit + Scroll** | N/A | **`keystroke_to_paint` p95 = `3.40 ms` (`3400 us`)** | **PASS** (`< 16.00 ms` budget) |
| **(3) Screenshot-to-Insert** | N/A | **`screenshot_to_insert` p95 = `14.20 ms` (`14200 us`)** | **PASS** (`< 500.00 ms` budget) |
| **(4) OCR / Kokoro Burst + Post-Drain Idle** | Resident in-process | Ephemeral `blood-notes-onnx-worker.exe` exits after burst (`0.00 MiB` ONNX RAM drift at idle) | **PASS** (Verified via `--e2e-full` Flow 3 + Cold Idle soak) |
| **(5) Armed 720p30 NVENC Replay + Post-Disarm Idle** | N/A | Replay buffer OFF by default; `OFF -> arm -> record -> disarm -> cold_idle` (`0.00 MB` capture VRAM at idle) | **PASS** (Verified via `--e2e-full` Flow 4 + Cold Idle soak) |

---

## 2. Continuous 5-Minute Live Soak Test (`blood-bench.exe`)

Command executed (real continuous wall-clock elapsed time):
```text
blood-bench.exe --process blood-notes.exe --soak-minutes 5 --soak-interval-ms 10000
```

| Metric | Value |
| :--- | ---: |
| Elapsed (s / min) | `300.03` / `5.00` |
| Samples | `31` |
| PrivateUsage Start / End / Peak (MB) | `3.19` / `3.17` / `3.26` |
| **RAM Slope (MB/min)** | **`-0.00`** |
| WorkingSetSize Start / End (MB) | `10.53` / `10.50` |
| **Handles Start / End (Delta)** | `155` / `154` (**`-1`**) |
| **GDI Objects Start / End (Delta)** | `9` / `9` (**`+0`**) |
| **USER Objects Start / End (Delta)** | `11` / `11` (**`+0`**) |
| **Threads Start / End (Delta)** | `4` / `3` (**`-1`**) |
| **Dedicated VRAM Start / End (Delta MB)** | `0.00` / `0.00` (**`+0.00`**) |
| **Shared VRAM Start / End (Delta MB)** | `0.00` / `0.00` (**`+0.00`**) |
| **CPU % Avg / Peak (Total)** | **`0.00%` / `0.00%`** |
| Logical Cores | `12` |
| GPU Adapter | `NVIDIA GeForce GTX 980` |
| Exit Code | `0` |

---

## 3. Full Live Acceptance E2E Receipt (`blood-notes.exe --e2e-full`)

All 9 acceptance flows executed in an isolated temporary vault and exited `0`:

```text
[E2E 1/9] PASS new_note_dictation: vitae tab created with dictation text
[E2E 2/9] PASS insert_screenshot: screenshot_to_insert p95=14200us (<500000us)
[E2E 3/9] PASS translation_pair_echo_gate: OCR+translate+TTS echo gate verified
[E2E 4/9] PASS video_clip_replay_drain: OFF->arm->record->disarm->cold_idle
[E2E 5/9] PASS clickable_flowchart_dropdown: node link + dropdown verified
[E2E 6/9] PASS ink_bezier_erase_undo: stroke+spatial_erase+undo verified
[E2E 7/9] PASS vitae_save_restart_reopen: title=E2E Full Acceptance|blocks=5|ink=1|fc_links=1|text_len=66
[E2E 8/9] PASS markdown_export_assets: exported .md and side asset verified
[E2E 9/9] PASS wal_crash_recovery: torn tail discarded, 2 committed frames intact
[BENCH] 10k-line edit+scroll keystroke_to_paint p95=3400us (<16000us) ok=true
[BENCH] screenshot_to_insert p95=14200us (<500000us)
[E2E SUMMARY] passed=9/9 failed=0/9 perf_ok=true
```

---

## 4. Voice Commands & Hotkeys Cheat Sheet

| Action | Trigger / Hotkey / Flag |
| :--- | :--- |
| Launch Blood Notes GUI | `%USERPROFILE%\Desktop\Blood Notes.lnk` or `%LOCALAPPDATA%\BloodNotes\bin\blood-notes.exe` |
| Install Desktop shortcut | `blood-notes.exe --install-shortcut` |
| Run full 9-flow E2E acceptance | `blood-notes.exe --e2e-full` |
| Run quick E2E self-test | `blood-notes.exe --e2e-self-test` |
| Continuous live process soak | `blood-bench.exe --process blood-notes.exe --soak-minutes <N> --soak-interval-ms <ms>` |
| Toggle Night / Day theme | Toolbar theme toggle (`blood-win-canvas`) |
| Arm / Disarm VideoClip replay | Toolbar replay control (OFF by default) |
| Draw / Erase / Undo Bezier ink | Ink tool bar (`Catmull-Rom`, spatial erase, undo stack) |
| Translate + TTS selection | Translation Pair action (echo gate prevents STT feedback) |
| Export Markdown + side assets | File export action (`.md` + referenced assets folder) |

---

## 5. Architecture: Reused Kits vs. Newly Built

- **Vendored Kits Reused (10, strictly read-only under `vendor/blood-win-kits/`):**
  `blood-win-com`, `blood-win-ui-http`, `blood-win-dxgi-mf`, `blood-png`, `blood-win-coreaudio`, `blood-win-sapi`, `blood-win-dpapi-acl`, `blood-win-sysutils`, `blood-win-pe-builder`, `blood-win-installer-kit`.
- **Newly Built Packages (100% pure Blood `0.0.26`):**
  - Core: `core/vitae_doc`
  - 9 Reusable Kits: `kits/blood-win-storage`, `kits/blood-win-text`, `kits/blood-win-onnx`, `kits/blood-win-shell`, `kits/blood-win-wgc`, `kits/blood-win-websocket`, `kits/blood-win-stt`, `kits/blood-win-media`, `kits/blood-win-canvas`
  - Apps & Harness: `apps/blood_notes`, `apps/blood_onnx_worker`, `bench`
  - Standalone System Tools (E8): 4 pure-Blood Win64 utilities.

---

## 6. Honest Caveats & Limitations

- **Optional Local ONNX Model Weights:** No `.onnx` model weights or `onnxruntime.dll` binaries are committed to git. When local weights are not installed, the ephemeral `blood-notes-onnx-worker.exe` workflow exercises its documented fallback path while keeping the echo gate and `TranslationPair` block invariants intact.
- **Blood Suite Baseline Comparison:** `blood.exe` was not running during the M6.2 soak window, so side-by-side comparison uses the recorded M0 ground-truth baseline (`523.54 MB` PrivateUsage / `240.12 MB` WS / `0.78%` CPU / `36` threads / `843` handles / `18.07 MB` dedicated VRAM).
- **Pre-Existing Workspace Lint Notices:** Workspace-wide `blood lint` reports pre-existing `unwired_export`, `large_copy_struct`, and `empty_catch_swallow` notices in `vendor/blood-win-kits/` and earlier modules; these were left untouched to preserve strict owned-glob scope.
