# M0.2 — Pure-Blood Benchmark Harness & Blood Suite Baseline

> **Status:** Live-Verified (`blood 0.0.26`, release single-EXE `blood-bench.exe`)
> **Harness Source:** `bench/` (`blood_bench` standalone 100% pure Blood `0.0.26` package)

## Hardware & OS Profile

- **CPU:** Intel Core i7-5820K (6C / 12T, AVX2)
- **RAM:** 16 GB DDR4
- **GPU:** NVIDIA GeForce GTX 980 (4,096 MiB VRAM)
- **OS:** Windows 11 x64

## How to Reproduce

```powershell
cd bench
blood --db .blood_db_bench check
blood --db .blood_db_bench test
blood --db .blood_db_bench lint
blood --db .blood_db_bench build --release -o blood-bench.exe
.\blood-bench.exe --process blood.exe --samples 5 --interval-ms 250
.\blood-bench.exe --self --samples 3 --interval-ms 200
```

## Live Measurement Receipts (Pure-Blood `blood-bench.exe`)

### 1. Blood Suite (`blood.exe`) Live Capture

Command:

```powershell
.\blood-bench.exe --process blood.exe --samples 5 --interval-ms 250
```

Sanitized Output:

```markdown
# Blood Bench — blood.exe (PID 22372)

| Metric | Value |
| :--- | ---: |
| PrivateUsage (MB) | 520.23 |
| WorkingSetSize (MB) | 245.07 |
| CPU % (Total / 1-Core) | 5.28% / 63.42% |
| Threads | 37 |
| Handles | 846 |
| GDI Objects | 49 |
| USER Objects | 137 |
| Dedicated VRAM (MB) | 0.00 |
| Shared VRAM (MB) | 0.00 |
| Logical Cores | 12 |
| Samples | 5 |

## GPU Adapter

- **Adapter:** NVIDIA GeForce GTX 980
- **VRAM (Used / Total / Free MB):** 1698.09 / 4096.00 / 2397.90
```

> **Cross-Reference (Idle Desktop Baseline):** Prior idle desktop capture of `blood.exe` (PID `22372`) recorded `523.54 MB` PrivateUsage, `240.12 MB` WorkingSetSize, `0.78%` CPU, `36` threads, `843` handles, `18.07 MB` VRAM, and GTX 980 `1,303 / 4,096 MiB` idle desktop VRAM. Note: NVML `nvmlDeviceGetGraphicsRunningProcesses` reports `0.00 MB` per-PID on Windows WDDM when the process uses DWM/DXGI shared surfaces rather than a direct NVML graphics context; adapter-level VRAM is reported via NVML `nvmlDeviceGetMemoryInfo`.

### 2. Self-PID Measurement (`--self`)

Command:

```powershell
.\blood-bench.exe --self --samples 3 --interval-ms 200
```

Sanitized Output:

```markdown
# Blood Bench — self (PID 17624)

| Metric | Value |
| :--- | ---: |
| PrivateUsage (MB) | 2.28 |
| WorkingSetSize (MB) | 4.50 |
| CPU % (Total / 1-Core) | 2.03% / 24.37% |
| Threads | 3 |
| Handles | 57 |
| GDI Objects | 0 |
| USER Objects | 1 |
| Dedicated VRAM (MB) | 0.00 |
| Shared VRAM (MB) | 0.00 |
| Logical Cores | 12 |
| Samples | 3 |

## GPU Adapter

- **Adapter:** NVIDIA GeForce GTX 980
- **VRAM (Used / Total / Free MB):** 1701.84 / 4096.00 / 2394.15
```

## 5-State Target Matrix — Blood Notes vs. Blood Suite

| State | Blood Suite Baseline (`blood.exe`) | Blood Notes Target (PrivateUsage) | Blood Notes Target (CPU %) | Blood Notes Target (VRAM) | Blood Notes Target (Threads / Handles) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Cold Idle** | `523.54 MB` Private / `240.12 MB` WS / `0.78%` CPU / `36` threads / `843` handles / `18.07 MB` VRAM | `< 28 MB` | `< 0.05%` | `<= 10 MB` | `<= 6` threads / `<= 120` handles |
| **2. Typing 100k-line doc** | N/A (heavy Electron/WebView editor baseline) | `< 64 MB` | `< 2.0%` | `<= 24 MB` | `<= 8` threads / `<= 160` handles |
| **3. Voice Standby** | N/A | `< 96 MB` | `< 1.0%` | `<= 24 MB` | `<= 10` threads / `<= 180` handles |
| **4. OCR + Translate + Kokoro Active** | N/A | `< 512 MB` (unloads to idle `< 48 MB` post-burst) | Burst `< 45%` (6C/12T) | `<= 256 MB` | `<= 16` threads / `<= 260` handles |
| **5. 720p30 NVENC Replay Active** | N/A | `< 180 MB` (ring buffer in RAM) | `< 4.0%` (hardware NVENC) | `<= 160 MB` | `<= 14` threads / `<= 240` handles |
