# M1.4 Benchmark — Blood Notes Single-EXE Editor vs. Blood Suite Baseline

> **Toolchain:** Blood `0.0.26` (`--release`, single `.exe`, 100% pure Blood)
> **Measurement Tool:** `blood-bench.exe --process blood-notes.exe --samples 5 --interval-ms 250`
> **Verification:** `blood check apps/blood_notes` (`ok`), `blood test apps/blood_notes` (`5/5 passed`), `blood lint apps/blood_notes` (`0 lint findings`), `blood-notes.exe --e2e-self-test` (`EXIT=0`)

## Side-by-Side Live Idle Footprint

| Metric | Blood Suite Baseline | Blood Notes (`blood-notes.exe`) | Delta |
| :--- | ---: | ---: | ---: |
| **PrivateUsage (MB)** | `520.23 MB` | **`3.08 MB`** | **-99.41% (168.9x smaller)** |
| **WorkingSetSize (MB)** | `245.07 MB` | **`9.95 MB`** | **-95.94% (24.6x smaller)** |
| **Idle CPU % (Total / 1-Core)** | — | **`0.00% / 0.00%`** | Zero-idle-polling `GetMessageW` |
| **Threads** | `37` | **`4`** | **-89.2% (9.25x fewer)** |
| **Handles** | `846` | **`145`** | **-82.9% (5.83x fewer)** |
| **GDI Objects** | — | `9` | — |
| **USER Objects** | — | `11` | — |
| **Dedicated VRAM (MB)** | — | **`0.00 MB`** | Idle GPU zero-cost |
| **Shared VRAM (MB)** | — | **`0.00 MB`** | Idle GPU zero-cost |
| **Release Binary Size** | — | **`362 KB` (`370,688 B`)** | Single `.exe` |

## Live E2E Self-Test Receipt (`blood-notes.exe --e2e-self-test`)

- **Exit Code:** `0`
- **Verified Flows:**
  1. Multi-tab `.vitae` + plain-text lifecycle, dirty tracking, tab cycling, and tab close.
  2. Find & Replace (`case_sensitive`, `whole_word`, `replace_all`).
  3. Night / Day theme toggle (`Ctrl+Shift+T`) and live status bar formatting.
  4. Session serialization & deserialization roundtrip.
  5. Atomic `.vitae` ZIP archive creation and `ReplaceFileW` overwrite.
  6. WAL frame append + simulated torn-tail crash recovery with 100% payload integrity.
  7. Markdown (`.md`) export via `vitae_doc`.
