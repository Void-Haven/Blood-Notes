# `blood-win-sapi` (`blood_win_sapi`)

100% pure-Blood (`0.0.26`) Windows SAPI5 Text-to-Speech (`ISpVoice`) library.

- **Zero C/C++/header shims** — direct `ole32` COM instantiation (`CoInitializeEx` / `CoCreateInstance` / `CoUninitialize`) and `@indirect` `ISpVoice` COM vtable dispatch.
- **Zero external dependencies** — completely standalone; can be dropped into any Blood workspace or standalone repository.
- **Windows SDK verified** — `ISpVoiceVtbl` slot indices (`Release=2`, `Pause=16`, `Resume=17`, `Speak=20`, `SetRate=28`, `GetRate=29`, `SetVolume=30`, `GetVolume=31`, `WaitUntilDone=32`) and `SPF_*` constants verified against Windows SDK `sapi.h`.

## API Overview

```blood
use blood_win_sapi.{SpVoice, SPF_ASYNC, SPF_PURGEBEFORESPEAK, SPF_IS_NOT_XML}

let voice = SpVoice.create()?
voice.set_rate(0i32)?      // clamped to -10..=10
voice.set_volume(80u16)?   // clamped to 0..=100
voice.speak_async("Hello from pure Blood!")?
let done = voice.wait_until_done(5000u32)?
voice.stop()?
voice.close()
```

### Key Types & Functions

| Symbol | Description |
| --- | --- |
| `SpVoice.create()` | Initializes COM (`COINIT_APARTMENTTHREADED`, `RPC_E_CHANGED_MODE`-safe) and instantiates `CLSID_SpVoice` / `IID_ISpVoice`. |
| `SpVoice.speak(text, flags)` | Converts UTF-8 to NUL-terminated UTF-16LE (stripping embedded NULs, preserving BMP + surrogate pairs) and calls `ISpVoice::Speak`. |
| `SpVoice.speak_sync(text)` | Synchronous plain-text speech (`SPF_DEFAULT \| SPF_IS_NOT_XML`). |
| `SpVoice.speak_async(text)` | Asynchronous plain-text speech with queue purge (`SPF_ASYNC \| SPF_PURGEBEFORESPEAK \| SPF_IS_NOT_XML`). |
| `SpVoice.stop()` | Immediately cancels speech and purges queue (`Speak(NULL, SPF_ASYNC \| SPF_PURGEBEFORESPEAK, NULL)`). |
| `SpVoice.set_rate(rate)` / `get_rate()` | Sets/gets speaking rate, clamped to `-10..=10`. |
| `SpVoice.set_volume(vol)` / `get_volume()` | Sets/gets output volume, clamped to `0..=100`. |
| `SpVoice.pause()` / `resume()` | Pauses or resumes speech playback. |
| `SpVoice.wait_until_done(timeout_ms)` | Waits for asynchronous speech (`true` on `S_OK`, `false` on `S_FALSE` timeout). |
| `SpVoice.close()` | Releases `ISpVoice` and calls `CoUninitialize()` if owned; safe to call multiple times. |
| `probe()` | One-shot check that `ISpVoice` can be instantiated and cleanly released. |
| `utf8_to_utf16_z(text)` | Pure UTF-8 to NUL-terminated UTF-16LE converter with surrogate-pair support and embedded-NUL stripping. |
| `clamp_rate(rate)` / `clamp_volume(vol)` | Pure range-clamping helpers (`-10..=10` and `0..=100`). |

### `SPF_*` Flag Constants

| Constant | Value | Meaning |
| --- | --- | --- |
| `SPF_DEFAULT` | `0` | Synchronous speech with XML auto-detection |
| `SPF_ASYNC` | `1 << 0` | Asynchronous (non-blocking) speech |
| `SPF_PURGEBEFORESPEAK` | `1 << 1` | Purge all pending queued utterances before speaking |
| `SPF_IS_FILENAME` | `1 << 2` | Treat input string as a file path |
| `SPF_IS_XML` | `1 << 3` | Parse input as XML/SSML markup |
| `SPF_IS_NOT_XML` | `1 << 4` | Treat input as plain text (do not parse `<...>` tags) |
| `SPF_PERSIST_XML` | `1 << 5` | Persist XML state changes across `Speak` calls |
| `SPF_NLP_SPEAK_PUNC` | `1 << 6` | Speak punctuation characters |
| `SPF_PARSE_SAPI` | `1 << 7` | Force SAPI XML parser |
| `SPF_PARSE_SSML` | `1 << 8` | Force W3C SSML parser |
| `SPF_PARSE_AUTODETECT` | `0` | Auto-detect SAPI vs SSML |
| `SPF_NLP_MASK` | `0x40` | NLP flag bitmask |
| `SPF_PARSE_MASK` | `0x180` | Parser selection bitmask |
| `SPF_VOICE_MASK` | `0x1FF` | All valid `SPEAKFLAGS` bits |
| `SPF_UNUSED_FLAGS` | `0xFFFFFE00` | Bitwise complement of `SPF_VOICE_MASK` |

## COM Apartment Safety

`SpVoice.create()` calls `CoInitializeEx(NULL, COINIT_APARTMENTTHREADED)`:
- On `S_OK` (`0`) or `S_FALSE` (`1`), ownership is recorded (`did_co = true`) and `SpVoice.close()` calls `CoUninitialize()`.
- On `RPC_E_CHANGED_MODE` (`0x80010106`), the thread is already initialized in another apartment (e.g., MTA); `SpVoice.create()` succeeds with `did_co = false` and `SpVoice.close()` does **not** call `CoUninitialize()`.

## Verification

Run isolated check & tests from inside `blood-win-sapi`:

```powershell
blood --db .tmp_db check
blood --db .tmp_db test
Remove-Item -Recurse -Force .tmp_db
```

All live COM tests mute volume to `0` and only invoke silent purge/empty operations so no audible speech is emitted during `blood test`.
