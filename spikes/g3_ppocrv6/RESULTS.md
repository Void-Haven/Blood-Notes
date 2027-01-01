# Gate G3 Spike Results — `PP-OCRv6_small_{det,rec}_onnx` (Pure Blood `0.0.26`)

- **Issue:** `#12` (Epic `#1`, `Void-Haven/Blood-Notes`)
- **Branch:** `feat/m0-4-ppocrv6-g3`
- **Verdict:** **PASS (Latency & Model Viability) / PARTIAL (Pure-Blood `OrtVtbl` Slot Offset Pending)**
  - Model + ONNX Runtime `1.32.0` AVX2 CPU (4 intra-op threads, `memory.enable_memory_arena_shrinkage="cpu:0"`) **20-cycle live benchmark PASSED** with `p50 = 94.46 ms`, `p95 = 106.85 ms` (**7.5× faster than the `< 800 ms` target**).
  - Pure-Blood `0.0.26` pipeline (`preprocess`, `dbnet`, `warp`, `ctc`, `ort_min`) compiles cleanly to single `.exe`, passes `5/5` tests, and passes `blood lint` with `0` findings.
  - Pure-Blood live `main.exe` loaded `onnxruntime.dll` (`1.32.0`) and exited with `0xC0000005` at `onnxruntime.dll+0x75a433` (unverified `OrtApi` v17 vtable slot offset without the official `onnxruntime_c_api.h` header). Pinning the exact header offsets is required in M3 before shipping the pure-Blood `OrtVtbl` caller.

## 1. Official Models Verified Locally (Not Committed)

Stored locally under `%LOCALAPPDATA%\BloodNotes\models\ppocrv6\`.

| Model File | Source Repository | License | Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| `det/inference.onnx` | `PaddlePaddle/PP-OCRv6_small_det_onnx` | Apache-2.0 | `9880512` | `d73e0058b7a8086bbd57f3d10b8bcd4ff95363f67e06e2762b5e814fe9c9410e` |
| `det/inference.yml` | `PaddlePaddle/PP-OCRv6_small_det_onnx` | Apache-2.0 | `885` | `193f435274bf9f0b5f71a929bbfbcf148282df7e633b34e7c373e8f44741b516` |
| `rec/inference.onnx` | `PaddlePaddle/PP-OCRv6_small_rec_onnx` | Apache-2.0 | `21159378` | `5435fd747c9e0efe15a96d0b378d5bd157e9492ed8fd80edf08f30d02fa24634` |
| `rec/inference.yml` | `PaddlePaddle/PP-OCRv6_small_rec_onnx` | Apache-2.0 | `150579` | `ab078671bb49f06228eadccd34f1bb501e157f7a047095ffb943ba81512c77d1` |

### Verified Tensor Shapes (from live ONNX Runtime `1.32.0`)
- **Detection (`PP-OCRv6_small_det`):** input `x` `[N, 3, H, W]` (`float32`), output `fetch_name_0` `[N, 1, H, W]` (`float32`).
- **Recognition (`PP-OCRv6_small_rec`):** input `x` `[N, 3, 48, W]` (`float32`), output `fetch_name_0` `[N, T, 18710]` (`float32`, 50-language vocabulary + blank).

## 2. Live 20-Cycle Benchmark (`ORT 1.32.0`, CPU AVX2, 4 Intra-Op Threads)

Workload: `det` `[1, 3, 640, 640]` + `rec` `[1, 3, 48, 320]` with `memory.enable_memory_arena_shrinkage="cpu:0"`, 1 warmup + 20 timed consecutive cycles.

| Metric | Measured | Gate Target | Status |
|---|---:|---:|---|
| p50 latency (det+rec) | `94.46 ms` | — | OK |
| p95 latency (det+rec) | `106.85 ms` | `< 800 ms` | **PASS** |
| min / max latency | `89.49 ms` / `106.85 ms` | — | OK |

## 3. Pure-Blood `0.0.26` Verification Receipts

- `blood --db .blood_db_m0_4 check` -> `ok: check` (exit `0`)
- `blood --db .blood_db_m0_4 test` -> `ok listed=0 picked=5 executed=5 passed=5 failed=0 skipped=0 refused=0` (exit `0`)
- `blood --db .blood_db_m0_4 lint` -> `ok: 0 lint findings` (exit `0`)
- `blood --db .blood_db_m0_4 build --release` -> `ok: built main -> main.exe` (exit `0`)
- Live `main.exe` with `BLOOD_ORT_DLL` -> offline self-checks `PASS`, loaded `onnxruntime.dll` `1.32.0`, crashed at `onnxruntime.dll+0x75a433` (`0xC0000005`, unverified `OrtApi` vtable slot offset).

## 4. Pivot / Follow-Up Note for M3
- **Model decision:** Keep `PP-OCRv6_small_{det,rec}_onnx` — AVX2 CPU latency (`106.85 ms` p95) has ~7.5× headroom below the `800 ms` budget.
- **FFI follow-up:** Verify exact `OrtApi` v17/v32 struct byte offsets from the official `onnxruntime_c_api.h` header matching the bundled `onnxruntime.dll` version before enabling live `ort_min.blood` calls in M3.
