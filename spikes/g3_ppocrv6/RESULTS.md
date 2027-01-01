# Gate G3 Spike Results — `PP-OCRv6_small_{det,rec}_onnx` (Pure Blood `0.0.26`)

- **Issue:** `#12` (Epic `#1`, `Void-Haven/Blood-Notes`)
- **Branch:** `feat/m0-4-ppocrv6-g3`
- **Verdict:** **PARTIAL / OFFLINE-VERIFIED** (pure-Blood pipeline compiled to single `.exe`, 5/5 unit tests passed, 0 lint findings, official `PP-OCRv6_small` ONNX models downloaded & SHA-256 verified locally; live 20-cycle ONNX inference benchmark & 5-image accuracy scoring deferred to follow-up wiring pass).

## 1. Official Models Verified Locally (Not Committed)

Stored locally under `%LOCALAPPDATA%\BloodNotes\models\ppocrv6\`.

| Model File | Source Repository | License | Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| `det/inference.onnx` | `PaddlePaddle/PP-OCRv6_small_det_onnx` | Apache-2.0 | `9880512` | `d73e0058b7a8086bbd57f3d10b8bcd4ff95363f67e06e2762b5e814fe9c9410e` |
| `det/inference.yml` | `PaddlePaddle/PP-OCRv6_small_det_onnx` | Apache-2.0 | `885` | `193f435274bf9f0b5f71a929bbfbcf148282df7e633b34e7c373e8f44741b516` |
| `rec/inference.onnx` | `PaddlePaddle/PP-OCRv6_small_rec_onnx` | Apache-2.0 | `21159378` | `5435fd747c9e0efe15a96d0b378d5bd157e9492ed8fd80edf08f30d02fa24634` |
| `rec/inference.yml` | `PaddlePaddle/PP-OCRv6_small_rec_onnx` | Apache-2.0 | `150579` | `ab078671bb49f06228eadccd34f1bb501e157f7a047095ffb943ba81512c77d1` |

### Tensor Shapes & Config (from `inference.yml`)
- **Detection (`PP-OCRv6_small_det`):** input `x` dynamic `[1, 3, 32..4000, 32..4000]` (optimal `736x736`); `NormalizeImage` `mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`, `scale=1./255.`; `DBPostProcess` `thresh=0.2`, `box_thresh=0.45`, `unclip_ratio=1.4`, `max_candidates=3000`.
- **Recognition (`PP-OCRv6_small_rec`):** input `x` dynamic `[1..8, 3, 48, 160..3200]` (optimal `48x320`); character dictionary embedded in `rec/inference.yml`.

## 2. Pure-Blood `0.0.26` Architecture (`spikes/g3_ppocrv6/`)

- `package.blood` — entry `main`, links `kernel32` + `psapi`
- `src/ort_min.blood` — minimal `OrtApi(17)` FFI shim loading explicit-path `BLOOD_ORT_DLL` (`>= 1.18`), `SetIntraOpNumThreads(4)`, `memory.enable_memory_arena_shrinkage="cpu:0"`, and `K32GetProcessMemoryInfo` `PrivateUsage` probe.
- `src/preprocess.blood` — fixed-bucket resize (multiple of 32), bilinear RGB resize, ImageNet normalization (det), `[-1, 1]` normalization (rec).
- `src/dbnet.blood` — threshold, iterative 4-connected components, Andrew's monotone chain convex hull, edge-aligned OBB, centroid-normal unclip, reading-order sort.
- `src/warp.blood` — 8x8 Gaussian elimination homography solve + bilinear RGB perspective warp to `48px` height.
- `src/ctc.blood` — line-delimited / YAML dictionary loader + greedy CTC blank/duplicate-collapse decoder with mean confidence score.
- `src/main.blood` — offline self-checks & 5 unit tests.

## 3. Verification Receipts

- `blood --db .blood_db_m0_4 check` -> `ok: check` (exit `0`)
- `blood --db .blood_db_m0_4 test` -> `ok listed=0 picked=5 executed=5 passed=5 failed=0 skipped=0 refused=0` (exit `0`)
- `blood --db .blood_db_m0_4 lint` -> `ok: 0 lint findings` (exit `0`)
- `blood --db .blood_db_m0_4 build --release` -> `ok: built main -> main.exe` (exit `0`)
- `.\main.exe` -> `[g3_ppocrv6] offline self-checks: PASS` (exit `0`)

## 4. Next Step for Full Gate G3 Sign-Off
Wire `ort_min.blood` `CreateSession`/`Run` and `blood-png` loading into `src/main.blood`, run 20 consecutive live inference cycles across the 5 representative test images via `BLOOD_ORT_DLL`, and record p50/p95 latency, character accuracy, and `PrivateUsage` RAM delta.
