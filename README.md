<div align="center">

# Blood Notes

**100% Pure Blood native Windows 11 infinite-canvas notes, live media, dictation, OCR translate & ink — in ~3.5 MB RAM**

[![Pure Blood](https://img.shields.io/badge/100%25_Pure_Blood-0.0.26-8B0000?style=flat-square)](https://github.com/Void-Haven/Blood-Notes)
[![Windows 11 x64](https://img.shields.io/badge/Windows_11-x64-0078D4?style=flat-square&logo=windows11&logoColor=white)](https://github.com/Void-Haven/Blood-Notes/releases/latest)
[![Version](https://img.shields.io/badge/version-v26.00.2-2ea44f?style=flat-square)](https://github.com/Void-Haven/Blood-Notes/releases/latest)
[![Zero Telemetry](https://img.shields.io/badge/telemetry-zero-555555?style=flat-square)](https://github.com/Void-Haven/Blood-Notes)

</div>

---

## 1-Click Install

### Option 1 — 1-Click Windows Installer (Recommended)

Download **`blood-notes-setup.exe`** from the [**Latest Release**](https://github.com/Void-Haven/Blood-Notes/releases/latest) and double-click it.

- Installs cleanly to `%LOCALAPPDATA%\BloodNotes\bin\`
- Creates **Desktop** (`%USERPROFILE%\Desktop\Blood Notes.lnk`) and **Start Menu** (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Blood Notes.lnk`) shortcuts via native COM `IShellLinkW`
- Registers a clean per-user **Windows Apps & Features** uninstaller (`HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\BloodNotes`)
- Launches Blood Notes automatically when finished
- **No admin elevation, no runtime dependencies, no Electron/WebView**

> **Uninstalling** removes shortcuts, the registry entry, and `%LOCALAPPDATA%\BloodNotes\bin\` while **preserving your `.vitae` notes**.

### Option 2 — Portable Single-EXE

Download **`blood-notes.exe`** directly from the [Latest Release](https://github.com/Void-Haven/Blood-Notes/releases/latest) and run it anywhere.

### Option 3 — Build from Source (2 Commands)

```bash
git clone https://github.com/Void-Haven/Blood-Notes.git
cd Blood-Notes && blood build --release
```

---

## Highlights

| Area | What you get |
| :--- | :--- |
| **One Infinite Canvas** | Zoom `25%–300%` (`Ctrl+Wheel`), pan infinitely (`Space+Drag` or middle-drag), click anywhere to type or dictate, `Auto-Organize`, portable `.vitae` archives, and Markdown export. |
| **Live In-Place Video & Images** | Record screen clips (`rec_*.mp4`) or drop MP4s and play them right inside movable, resizable canvas cards (Play/Pause, Seek, Volume, Mute, Loop, double-click fullscreen, `Esc` to return). WIC + EXIF orientation images with per-card wheel zoom & drag pan. |
| **Word-Style Flowchart Ribbon & 8-Color Ink Engine** | Click-to-place Start / Step / Decision / Service / End shapes and labeled arrows, direct select/delete (`×`, `Delete`, `Ctrl+Z`), plus **8 colors × 4 sizes × 7 ink tools** (Pen, Highlighter, Line, Arrow, Box, Circle, Eraser). |
| **Live Offline SAPI5 Dictation & Global `"translate this"`** | Zero-CPU idle when OFF, 9 instant voice commands (`screenshot`, `translate this`, `clip that`, `new note`, `stop reading`, `start/stop dictation`, `start/stop recording`), and an ephemeral PP-OCRv6 + free translate + Kokoro TTS worker (`0 MB` idle RAM). |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Wheel` | Zoom infinite canvas (`25%–300%`) |
| `Space+Drag` / Middle-drag | Pan across the canvas |
| `Double-click` video or image card | Open fullscreen lightbox |
| `Esc` | Exit fullscreen lightbox / cancel active tool |
| `Delete` / `×` | Delete selected flowchart shape or card |
| `Ctrl+Z` | Undo last canvas / flowchart / ink action |
| `Ctrl+S` | Save current `.vitae` archive |

---

## Lightweight Benchmarks

| Metric | Measured Result |
| :--- | :--- |
| **Cold Idle RAM** | `~3.55 MB` |
| **Idle CPU Usage** | `0.00%` |
| **Screenshot UI Capture Path** | `< 1 ms` |
| **Source Composition** | `100%` Pure Blood `0.0.26` |

---

## Repository Structure

<details>
<summary>Expand directory overview</summary>

- `apps/` — Single-EXE native Windows applications:
  - `apps/blood_notes/` — Infinite-canvas notes app (`blood-notes.exe`)
  - `apps/blood_onnx_worker/` — Ephemeral PP-OCRv6 / translate / Kokoro TTS worker (`blood-notes-onnx-worker.exe`)
  - `apps/blood_installer/` — Pure-Blood 1-click Windows installer & uninstaller (`blood-notes-setup.exe`)
- `core/vitae_doc/` — Portable `.vitae` document format, canvas model, and Markdown export
- `kits/` — Domain kits (`blood-win-storage`, `blood-win-text`, `blood-win-onnx`, `blood-win-shell`, `blood-win-wgc`, `blood-win-websocket`, `blood-win-stt`, `blood-win-media`, `blood-win-canvas`)
- `vendor/blood-win-kits/` — Vendored pure-Blood Windows kits (read-only)
- `tools/` — Pure-Blood developer utilities and verification helpers
- `docs/benchmarks/` — Recorded performance receipts and benchmark notes

</details>
