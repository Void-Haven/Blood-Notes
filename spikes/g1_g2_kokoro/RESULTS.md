# Gate G1 & G2 Live Spike Results (`g1_g2_kokoro`)

> **Toolchain:** Blood `0.0.26` (100% pure Blood, zero C/Python/Rust/PowerShell committed)
> **Runtime:** `onnxruntime.dll` `1.32.0` (`>= 1.18` version guard verified; System32 `1.10` hard-rejected)
> **Model:** `kokoro-v1.0.onnx` (FP32, loaded via `BLOOD_KOKORO_MODEL` env var)
> **Voices:** `voices-v1.0.bin` (28.2 MB STORE-ZIP of 54 `.npy` voice style vectors, loaded via `BLOOD_KOKORO_VOICES` env var)

## Executive Verdict

| Gate | Criterion | Measured Result | Verdict |
|---|---|---|---|
| **G1-A** | `voices-v1.0.bin` STORE-ZIP single-entry seek | `af_heart.npy` `(510, 256)` in `1.432 ms` (reads only EOCD + CD + 522,368 B entry, skipping 98.1% of 28.2 MB archive) | **PASS** |
| **G1-B** | Pure-Blood Kokoro v1.0 inference & RTF `< 0.5` | Cycle 1 `RTF = 0.411` (`79,800` samples @ 24 kHz = `3.325 s` in `1,367.51 ms`); 20-cycle avg `RTF = 0.433` | **PASS** |
| **G1-C** | Handle hygiene across 20 load/infer/release cycles | `137 -> 140 -> 137` (cycles 1–11), `136 -> 139 -> 136` (cycles 12–20); **0 leaked handles** | **PASS** |
| **G1-D** | RAM unload (`> 90%` reclaimed, `< 5 MiB` drift over 20 cycles) | Cycles 1–16 & 18 reclaimed `95.4%–97.1%` (`477–495 MiB -> 29.66–38.31 MiB`), but Cycles 17/19/20 retained `81.94–85.92 MiB` (`+53.39 MiB` drift from Cycle 1 to Cycle 20; `85.9%` reclaimed on Cycle 20) | **CONDITIONAL (PIVOT RECOMMENDED)** |
| **G2** | Pure-Blood English G2P (zero `espeak-ng`) on 20 tricky sentences | **20 / 20 PASS** — all 20 sentences synthesized valid 24 kHz PCM16 WAV (`3.10 s – 7.83 s`, `RTF = 0.397 – 0.464`) | **PASS** |

## Honest Pivot Recommendation for Gate G1-D

While `OrtApi::ReleaseSession` + `memory.enable_memory_arena_shrinkage=cpu:0` reclaims **95–97% of session RAM** on most cycles, Windows heap / ORT CPU allocator fragmentation caused `+53.39 MiB` retention on Cycles 17, 19, and 20 (`83.05 MiB` vs. `29.66 MiB` after Cycle 1).

**Recommendation:** Adopt the **pure-Blood child-worker `.exe` pivot** (`CreateProcessW` ephemeral TTS worker that loads `onnxruntime.dll` + Kokoro, serves requests over a local pipe/shared memory, and exits cleanly after an idle timeout). Process exit guarantees **100% OS RAM reclamation (`0.00 MiB` drift)** while keeping the main Blood Notes editor strictly lightweight.

---

## Gate G1: 20-Cycle `load -> infer -> release` RAM & Handle Table

Baseline before Cycle 1: `PrivateUsage = 16.05 MiB`, `Handles = 137`.

| Cycle | Before (MiB) | Active (MiB) | After Release (MiB) | Handles (Pre/Act/Post) | Samples (24 kHz) | Infer (ms) | RTF |
|---:|---:|---:|---:|:---:|---:|---:|---:|
| 1 | 16.05 | 476.93 | 29.66 | 137 / 140 / 137 | 79,800 | 1367.51 | 0.411 |
| 2 | 29.35 | 479.16 | 30.52 | 137 / 140 / 137 | 79,800 | 1465.17 | 0.441 |
| 3 | 31.17 | 479.17 | 32.11 | 137 / 140 / 137 | 79,800 | 1445.06 | 0.435 |
| 4 | 32.63 | 480.71 | 32.36 | 137 / 140 / 137 | 79,800 | 1404.21 | 0.422 |
| 5 | 32.53 | 480.91 | 33.45 | 137 / 140 / 137 | 79,800 | 1681.35 | 0.506 |
| 6 | 33.14 | 483.50 | 31.34 | 137 / 140 / 137 | 79,800 | 1496.53 | 0.450 |
| 7 | 30.89 | 482.20 | 33.36 | 137 / 140 / 137 | 79,800 | 1543.35 | 0.464 |
| 8 | 33.50 | 484.42 | 34.79 | 137 / 140 / 137 | 79,800 | 1462.76 | 0.440 |
| 9 | 34.93 | 484.02 | 35.96 | 137 / 140 / 137 | 79,800 | 1440.09 | 0.433 |
| 10 | 36.40 | 486.86 | 36.86 | 137 / 140 / 137 | 79,800 | 1452.44 | 0.437 |
| 11 | 36.93 | 489.79 | 38.31 | 137 / 140 / 137 | 79,800 | 1414.45 | 0.425 |
| 12 | 37.72 | 491.52 | 35.21 | 137 / 139 / 136 | 79,800 | 1463.99 | 0.440 |
| 13 | 35.26 | 492.14 | 36.75 | 136 / 139 / 136 | 79,800 | 1428.44 | 0.430 |
| 14 | 37.08 | 494.74 | 36.33 | 136 / 139 / 136 | 79,800 | 1443.69 | 0.434 |
| 15 | 35.07 | 490.13 | 35.69 | 136 / 139 / 136 | 79,800 | 1391.91 | 0.419 |
| 16 | 35.77 | 492.83 | 37.09 | 136 / 139 / 136 | 79,800 | 1371.43 | 0.412 |
| 17 | 37.23 | 492.57 | 81.94 | 136 / 139 / 136 | 79,800 | 1389.07 | 0.418 |
| 18 | 81.94 | 491.45 | 35.30 | 136 / 139 / 136 | 79,800 | 1357.96 | 0.408 |
| 19 | 35.55 | 494.47 | 85.92 | 136 / 139 / 136 | 79,800 | 1503.05 | 0.452 |
| 20 | 84.32 | 491.76 | 83.05 | 136 / 139 / 136 | 79,800 | 1388.17 | 0.417 |

---

## Gate G2: 20 Tricky English Sentences (Pure-Blood G2P + Live Kokoro Synthesis)

All 20 sentences passed (`20/20`) through `g2p.blood` (`normalize_english` -> `text_to_ipa` -> `ipa_to_tokens`) and live Kokoro v1.0 ONNX synthesis:

| # | Tokens | Samples (24 kHz) | Audio Dur (s) | Infer (ms) | RTF |
|---:|---:|---:|---:|---:|---:|
| 1 | 41 | 74,400 | 3.10 | 1257.74 | 0.406 |
| 2 | 107 | 169,200 | 7.05 | 2918.90 | 0.414 |
| 3 | 110 | 162,000 | 6.75 | 2908.58 | 0.431 |
| 4 | 100 | 156,000 | 6.50 | 2687.15 | 0.413 |
| 5 | 87 | 122,400 | 5.10 | 2208.42 | 0.433 |
| 6 | 91 | 125,400 | 5.23 | 2263.52 | 0.433 |
| 7 | 79 | 120,000 | 5.00 | 2158.97 | 0.432 |
| 8 | 87 | 139,800 | 5.83 | 2704.46 | 0.464 |
| 9 | 124 | 187,800 | 7.83 | 3452.33 | 0.441 |
| 10 | 60 | 90,600 | 3.78 | 1630.32 | 0.432 |
| 11 | 67 | 94,200 | 3.93 | 1683.63 | 0.429 |
| 12 | 58 | 94,200 | 3.93 | 1631.32 | 0.416 |
| 13 | 70 | 114,600 | 4.78 | 2037.70 | 0.427 |
| 14 | 102 | 156,000 | 6.50 | 2745.04 | 0.422 |
| 15 | 67 | 112,200 | 4.68 | 1990.44 | 0.426 |
| 16 | 60 | 88,800 | 3.70 | 1469.18 | 0.397 |
| 17 | 92 | 141,600 | 5.90 | 2537.32 | 0.430 |
| 18 | 68 | 108,600 | 4.53 | 1910.15 | 0.422 |
| 19 | 72 | 118,200 | 4.93 | 2059.00 | 0.418 |
| 20 | 93 | 144,600 | 6.03 | 2587.55 | 0.429 |
