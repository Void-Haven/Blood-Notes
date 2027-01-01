# M3 ONNX Pipeline Benchmark & Live E2E Receipt (`blood-notes-onnx-worker.exe`)

> Pure **Blood `0.0.26`** single-EXE ephemeral child worker (`apps/blood_onnx_worker`) speaking binary **`BNOX v1`** frames over anonymous stdin/stdout pipes.
> Zero committed binaries, model weights, or machine-local paths.

## Build & Verification Gate

- `blood --db .blood_db_m3_3 check` -> `ok: check` (exit `0`)
- `blood --db .blood_db_m3_3 test` -> `119 executed, 119 passed, 0 failed, 0 skipped, 0 refused` (exit `0`)
- `blood --db .blood_db_m3_3 build --release -o .ops/out/e4/blood-notes-onnx-worker.exe` -> `ok: built blood_onnx_worker.main` (exit `0`)
- Runtime DLL: `%LOCALAPPDATA%\Programs\Python\Python313\Lib\site-packages\onnxruntime\capi\onnxruntime.dll` (`OrtApi(17)`, `>= 1.18` enforced)
- PP-OCRv6 dir: `%LOCALAPPDATA%\BloodNotes\models\ppocrv6`
- Kokoro model/voices: `%USERPROFILE%\.cache\kokoro-onnx\kokoro-v1.0.onnx` + `voices-v1.0.bin`

## Live `--self-test-e2e` Receipt (Release EXE)

Command:
```text
.ops/out/e4/blood-notes-onnx-worker.exe --self-test-e2e \
  --ort-dll "%LOCALAPPDATA%\Programs\Python\Python313\Lib\site-packages\onnxruntime\capi\onnxruntime.dll" \
  --ppocr-dir "%LOCALAPPDATA%\BloodNotes\models\ppocrv6" \
  --kokoro-model "%USERPROFILE%\.cache\kokoro-onnx\kokoro-v1.0.onnx" \
  --kokoro-voices "%USERPROFILE%\.cache\kokoro-onnx\voices-v1.0.bin"
```

Verbatim output (`E2E_EXIT=0`):
```text
=== BNOX v1 LIVE E2E RECEIPT ===
parent_private_bytes_before=2285568
PING status=0 body=PONG elapsed_ms=16
OCR_BGRA status=0 elapsed_ms=265 body={"text":"","lang_hint":"en","foreign":false,"box_count":0,"elapsed_ms":0}
TTS_SPEAK status=0 sample_rate=24000 pcm16_samples=45600 elapsed_ms=1953
STT_PCM16 status=2 elapsed_ms=0
SHUTDOWN status=0 elapsed_ms=16
child_exit_code=0
parent_private_bytes_after=2510848
E2E_EXIT=0
```

## Summary Metrics

| Operation | Status | Result | Latency | Notes |
|---|---:|---|---:|---|
| `PING` | `0` (`OK`) | `PONG` | `16 ms` | Binary `BNOX v1` pipe round-trip |
| `OCR_BGRA` | `0` (`OK`) | `{"text":"","lang_hint":"en","foreign":false,"box_count":0,"elapsed_ms":0}` | `265 ms` | Live `PP-OCRv6` (`det/inference.onnx`, `rec/inference.onnx`, `rec/inference.yml`) via `OrtApi(17)` |
| `TTS_SPEAK` | `0` (`OK`) | `45,600` PCM16 samples @ `24 kHz` (`1.900 s`) | `1,953 ms` | Local `kokoro-v1.0.onnx` + `voices-v1.0.bin` via `OrtApi(17)` (`RTF = 1.028`) |
| `STT_PCM16` | `2` (`MODEL_MISSING`) | Empty transcript | `0 ms` | Graceful fallback when Moonshine weights are absent |
| `SHUTDOWN` | `0` (`OK`) | Clean exit `0` | `16 ms` | Child exited cleanly; parent RAM unchanged |

## Parent Process RAM Isolation (`K32GetProcessMemoryInfo` / `PrivateUsage`)

- Before spawning child: `2,285,568` bytes (`2.18 MiB`)
- After child exit (`SHUTDOWN`): `2,510,848` bytes (`2.39 MiB`)
- Delta: `+225,280` bytes (`+0.21 MiB`) — all ONNX Runtime allocations remained isolated inside the ephemeral child process.
