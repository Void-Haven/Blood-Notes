<div align="center">

<h1>Blood Notes</h1>

<p><em>Native Windows 11 infinite-canvas notes, live in-place media, offline dictation, OCR translate, and freehand ink — written in 100% pure Blood.</em></p>

<p>
  <a href="https://github.com/Void-Haven/Blood-Notes/releases/latest"><img alt="Release v27.01.1" src="https://img.shields.io/badge/release-v27.01.1-2ea44f?style=flat-square" /></a>
  <a href="https://github.com/Void-Haven/Blood-Notes"><img alt="100% Pure Blood 0.0.30" src="https://img.shields.io/badge/100%25_pure_Blood-0.0.30-8B0000?style=flat-square" /></a>
  <a href="https://github.com/Void-Haven/Blood-Notes/releases/latest"><img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows_11-x64-0078D4?style=flat-square" /></a>
  <a href="#benchmarks"><img alt="Idle RAM ~3.55 MB" src="https://img.shields.io/badge/idle_RAM-~3.55_MB-1f6feb?style=flat-square" /></a>
  <a href="#benchmarks"><img alt="Binary 1.28 MB" src="https://img.shields.io/badge/binary-1.28_MB-1f6feb?style=flat-square" /></a>
  <a href="#privacy--security"><img alt="Telemetry Zero" src="https://img.shields.io/badge/telemetry-zero-444d56?style=flat-square" /></a>
</p>

<p>
  <a href="#installation">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#keyboard--voice-shortcuts">Shortcuts</a> ·
  <a href="#build-from-source">Build from Source</a> ·
  <a href="#privacy--security">Privacy</a>
</p>

</div>

> [!NOTE]
> **Zero Electron. Zero runtime dependencies.** Blood Notes ships as a single native Win64 `.exe` built from 100% pure Blood `0.0.30`, with live in-place YouTube canvas embeds powered by pure-Blood Edge WebView2 COM (0 MB WebView2 RAM at rest), native AWS-LC `tls.Tls` & `crypto.Crypto` capability security, explicit minimal per-package capabilities, and exact FFI symbol allowlists.

---

## Installation

### 1-Click Windows Installer (Recommended)

Download [`blood-notes-setup.exe`](https://github.com/Void-Haven/Blood-Notes/releases/latest) and double-click.

- Installs per-user to `%LOCALAPPDATA%\BloodNotes\bin\` — no admin elevation or UAC prompt.
- Creates **Desktop** and **Start Menu** shortcuts via native COM `IShellLinkW`.
- Registers a clean per-user uninstaller in **Windows Apps & Features**.
- Launches Blood Notes automatically when setup finishes.

> [!TIP]
> Uninstalling removes app binaries, shortcuts, and the registry entry while keeping all of your `.vitae` notes untouched.

### Portable Single-EXE

Download `blood-notes.exe` from the [latest release](https://github.com/Void-Haven/Blood-Notes/releases/latest) and run it from any folder.

### Build from Source

```bash
git clone https://github.com/Void-Haven/Blood-Notes.git
cd Blood-Notes
blood build --release
```

---

## Benchmarks

| Metric | Blood Notes | Typical Electron / WebView Note App |
| :--- | :--- | :--- |
| **Cold Idle Private RAM** | **`~3.55 MB`** | `200–550 MB` |
| **Idle CPU** | **`0.00%`** (blocking `GetMessageW`, event-driven `WaitForMultipleObjects`, zero busy-polling) | `0.5%–3%+` |
| **Screenshot Capture UI Path** | **`< 1 ms`** (`~0.45–0.59 ms` via `RtlCopyMemory` + async background PNG save) | `15–100+ ms` |
| **Single-EXE Size** | **`1.28 MB`** (`blood-notes.exe`, native Win64 x64, delay-loaded DirectX/MF) | `120–300+ MB` |
| **Idle AI / GPU Footprint** | **`0 MB`** (ephemeral `blood-notes-onnx-worker.exe` exits back to OS after OCR/TTS) | `100–600+ MB` resident |
| **Source Composition** | **`100%` Pure Blood `0.0.30`** (`293` `.blood` files, `0` C/C++/Python/JS/Rust files) | Mixed JS/TS/C++/Rust |

See [docs/benchmarks/m6_final.md](docs/benchmarks/m6_final.md) for full methodology, 5-minute soak test results, and E2E receipts.

---

## Features

### One Infinite Canvas
A single unified workspace with `25%–300%` cursor-anchored zoom (`Ctrl+Wheel`) and infinite pan (`Space+Drag` or middle-drag). Click anywhere to type or dictate into in-place text cards with live caret, selection, IMM32 IME support, and `Ctrl+Z` undo. Manage your vault from the collapsible **Notes / Open Tabs / Vault** sidebar, tidy layouts with `Auto-Organize`, and open legacy notes seamlessly via `.vitae` schema v2 automatic vertical-stack migration.

### Live In-Place Video & Images
- **Video cards (`kits/blood-win-media`):** Record real multi-frame H.264 MP4 clips (`rec_*.mp4` via `IMFSinkWriter`) or drag-and-drop MP4 files and play them **right on the canvas** via `IMFSourceReader` + A/V clock + WASAPI audio. Includes Play/Pause, Seek bar with `mm:ss` timestamp, Volume, Mute, Loop, single-active-audio focus, off-screen and minimize auto-pause, and double-click full-window mode (`Esc` to return).
- **Image cards (`kits/blood-win-text`):** Interactive multi-monitor drag-to-select screenshot snipping (`Ctrl+Shift+S`, toolbar button, or voice `"screenshot"` -> `cap_*.png`) and dropped photos decode at full resolution via Windows Imaging Component (WIC) with full EXIF orientation (`1–8`), per-card LRU caching, per-card wheel zoom (`1x–8x`), drag pan, aspect-locked corner resize handles (`Shift` for free resize), and double-click full-window lightbox (`Esc` to return).

### Word-Style Flowchart Ribbon & 8-Color Ink Engine
- **Flowchart Ribbon:** Click-to-place Start Pill, Step Box, Decision Diamond, Service Box, End Pill, and labeled `YES`/`NO` arrows. Switch between `Free | Spine | Grid` layout modes, select nodes directly, and delete with the top-right `×` button or `Delete` key with full `Ctrl+Z` undo.
- **Ink Ribbon:** **8 color swatches**, **4 brush thicknesses** (`2 / 4 / 8 / 16 px`), and **7 tools** (`Pen`, `Highlighter`, `Line`, `Arrow`, `Box`, `Circle`, `Eraser`). Strokes are stored in world coordinates so they scale cleanly with canvas zoom, paired with zoom-invariant spatial erasing.

### Offline Voice Dictation & Ephemeral Local OCR/Translate
Event-driven Windows SAPI5 in-proc microphone dictation consumes `0%` idle CPU when off, supports 9 instant voice commands, and includes a global mic kill-switch (`Ctrl+Shift+M`). Trigger `"translate this"` (`Ctrl+Shift+O`) to spawn the ephemeral `blood-notes-onnx-worker.exe` (PP-OCRv6 + free translate + pure-Blood Kokoro TTS with echo gate and `ISpVoice` fallback), which exits immediately after finishing to keep idle RAM flat.

### Portable `.vitae` Format & Markdown Export
Every note is stored as a single portable `.vitae` ZIP container (`METHOD_STORED` media, compressed `note.json`, plus `canvas.json` and `ink.json` sidecars). An append-only CRC32 `.vitae.wal` protects against torn-tail crashes, compaction uses atomic `ReplaceFileW`, and one-click `.md` export bundles all referenced assets alongside your Markdown.

---

## Architecture

```mermaid
flowchart TB
    setup["blood-notes-setup.exe (Pure-Blood 1-Click Installer)"]
    app["blood-notes.exe (Single-EXE Win32/GDI + Infinite Canvas)"]
    core["core/vitae_doc (Layer-0 Document, Canvas Model, ZIP/WAL Codec)"]
    kits["kits/ (Storage, Text/WIC/IME, Media/MF/WASAPI, Canvas/Ink, STT/SAPI5, WGC, Shell, ONNX, WebSocket)"]
    worker["blood-notes-onnx-worker.exe (Ephemeral PP-OCRv6 + Kokoro TTS)"]

    setup -->|"Installs per-user"| app
    setup -->|"Stages optional worker"| worker
    app --> core
    app --> kits
    kits --> core
    app -.->|"Spawns on demand, exits after burst"| worker
```

---

## Keyboard & Voice Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Wheel` | Zoom infinite canvas (`25%–300%`) |
| `Space+Drag` / Middle-drag | Pan infinite canvas |
| `Double-click` video or image card | Toggle full-window mode |
| `Esc` | Exit full-window mode or cancel active tool |
| `Delete` / `×` | Delete selected flowchart node or card |
| `Ctrl+Z` | Undo last canvas, flowchart, or ink action |
| `Ctrl+S` | Save current `.vitae` archive |
| `Ctrl+Shift+S` | Interactive multi-monitor drag-to-select screenshot snip |
| `Ctrl+Shift+M` | Global microphone kill-switch |
| `Ctrl+Shift+O` | Capture and translate (`"translate this"`) |

<details>
<summary>9 Offline Voice Commands (SAPI5 in-proc)</summary>

| Command | Action |
| :--- | :--- |
| `screenshot` | Capture screenshot card onto the canvas |
| `translate this` | Run ephemeral OCR + translate + TTS on region |
| `clip that` | Record / save video clip card |
| `new note` | Create a new `.vitae` note |
| `stop reading` | Stop active TTS playback immediately |
| `start dictation` | Enable offline SAPI5 dictation |
| `stop dictation` | Disable offline SAPI5 dictation |
| `start recording` | Start H.264 MP4 recording (`rec_*.mp4`) |
| `stop recording` | Stop recording and place clip card on canvas |

</details>

---

## Optional Local OCR / Translation Setup

Core notes, the infinite canvas, live media playback/recording, ink, flowcharts, and offline SAPI5 dictation work out of the box with zero extra files.

To enable local PP-OCRv6 and Kokoro TTS (`"translate this"`), place `onnxruntime.dll >= 1.18` (System32 `v1.10` is intentionally rejected) in `%LOCALAPPDATA%\BloodNotes\bin\` and stage your local model files under `%LOCALAPPDATA%\BloodNotes\models\`.

---

## Privacy & Security

- **Zero telemetry or analytics:** No background beacons, crash uploads, or tracking.
- **100% local files:** Your `.vitae` archives, media clips, and ink strokes stay on disk.
- **Hardware mic kill-switch:** Press `Ctrl+Shift+M` at any time to cut microphone capture immediately.
- **Hardened primitives:** Native AWS-LC `tls.Tls` & `crypto.Crypto` capability security (plus Windows CNG `bcrypt.dll` for SHA-256 hashing) and `std.SecureMap` for untrusted payloads.
- **Explicit minimal capabilities & exact FFI allowlists:** Every `package.blood` declares explicit minimal `caps` and `test_caps` with zero wildcard `"*"` entries in `ffi.symbols`.
- **No unsigned plugin unloading:** Ships as a self-contained single-EXE with no dynamic Blood plugin DLL loading.

---

## Build from Source

Use an isolated `--db` store when running checks or builds in parallel worktrees:

```bash
blood --db .blood_db_local check
blood --db .blood_db_local test
blood --db .blood_db_local build --release
```

Built-in self-verification probes on the compiled `blood-notes.exe`:

```bash
blood-notes.exe --e2e-full
blood-notes.exe --probe-sapi-live
blood-notes.exe --bench-screenshot
```

---

## Repository Layout & Standalone Tools

<details>
<summary>Expand repository structure</summary>

| Path | Description |
| :--- | :--- |
| [apps/blood_notes/](apps/blood_notes/) | Single-EXE infinite-canvas notes app (`blood-notes.exe`) |
| [apps/blood_onnx_worker/](apps/blood_onnx_worker/) | Ephemeral PP-OCRv6, translate, and Kokoro TTS worker (`blood-notes-onnx-worker.exe`) |
| [apps/blood_installer/](apps/blood_installer/) | Pure-Blood 1-click Windows installer and uninstaller (`blood-notes-setup.exe`) |
| [core/vitae_doc/](core/vitae_doc/) | Layer-0 `.vitae` document format, canvas model, ZIP/WAL codec, and Markdown export |
| [kits/](kits/) | Domain kits (`blood-win-storage`, `blood-win-text`, `blood-win-media`, `blood-win-canvas`, `blood-win-stt`, `blood-win-wgc`, `blood-win-shell`, `blood-win-onnx`, `blood-win-websocket`) |
| [tools/task_mgr/](tools/task_mgr/) | Standalone pure-Blood task manager utility |
| [tools/startup_mgr/](tools/startup_mgr/) | Standalone pure-Blood startup manager utility |
| [tools/disk_viewer/](tools/disk_viewer/) | Standalone pure-Blood disk viewer utility |
| [tools/uninstaller/](tools/uninstaller/) | Standalone pure-Blood uninstaller utility |
| [docs/benchmarks/](docs/benchmarks/) | Recorded performance receipts, soak tests, and benchmark reports |

</details>
