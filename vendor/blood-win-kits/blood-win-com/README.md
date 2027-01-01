# blood-win-com (`blood_win_com` v0.1.0)

Standalone, zero-dependency Win64 COM / WinRT foundation kit written in pure Blood 0.0.26.

## Modules

| File | Purpose |
| --- | --- |
| `src/lib.blood` | Namespace root (`blood_win_com`) and `VERSION` constant. |
| `src/guid.blood` | 16-byte `@repr(C)` `Guid`, bytes/string conversions, raw pointer read/write, and standard IIDs (`IUnknown`, `IAgileObject`, `IAsyncInfo`, `IClosable`). |
| `src/com.blood` | `HRESULT` constants/helpers, `COINIT_*`, `CLSCTX_*`, `ComApi`, isolated `@indirect` `ComVtbl`, and `IUnknown` dispatch (`safe_release`, `com_init_*`, `com_create_instance`). |
| `src/variant.blood` | Win64 24-byte `Variant` and `PropVariant`, `VT_*` tags, `VARIANT_TRUE` (`-1i16`) / `VARIANT_FALSE` (`0i16`), typed constructors/accessors, and live `VariantClear` / `PropVariantClear`. |
| `src/bstr.blood` | Self-contained surrogate-safe UTF-8 <-> UTF-16LE codec and oleaut32 `BSTR` lifecycle helpers (`bstr_alloc`, `bstr_len`, `bstr_to_str`, `bstr_free`). |
| `src/winrt.blood` | `RO_INIT_*`, `WinRtApi`, `HSTRING` lifecycle (`hstring_create`, `hstring_to_str`, `hstring_delete`), and `ro_get_activation_factory`. |
| `src/callback.blood` | Reusable 48-byte `@repr(C)` `ComCallbackBase` + 32-byte 4-slot vtable (80-byte single `HeapAlloc`), SRWLOCK refcounting, owned event `HANDLE`, and `@c_fn` entrypoints (`bwc_cb_qi`, `bwc_cb_addref`, `bwc_cb_release`, `bwc_cb_invoke`). |
| `src/com_tests.blood` | Unit and live Win64 behavioral tests covering layouts, codecs, `BSTR`, `HSTRING`, `CoInitializeEx`, and callback refcounting/signaling. |

## Win64 ABI Notes

- **`@indirect` service isolation:** In Blood 0.0.26, `@c_fn` callbacks cannot depend on an `extern service` that declares any `@indirect` method. `ComVtbl` is isolated strictly to `src/com.blood` so `ComApi`, `VariantApi`, `BstrApi`, `WinRtApi`, and `CallbackApi` remain safe alongside callbacks.
- **`REFIID` vs by-value `Guid`:** `Guid` is a flat 16-byte `@repr(C) @derive(Copy)` struct. In Blood FFI imports, borrowing `iid: Guid` passes `const GUID *` (`REFIID`), matching `CoCreateInstance` and `RoGetActivationFactory`. Passing `move iid: Guid` passes by value and is intentionally not used for `REFIID` parameters.
- **24-byte `Variant` / `PropVariant`:** On Win64 both structs are 24 bytes (8-byte header + 16-byte payload), verified with `std.mem.size_of<T>()`. `VARIANT_BOOL` is a signed 16-bit integer (`VARIANT_TRUE = -1`, `VARIANT_FALSE = 0`).
- **Callback lifetime (`Release() == 0`):** `com_callback_alloc` places the 48-byte `ComCallbackBase` and its 32-byte 4-slot vtable in one zero-initialized 80-byte `HeapAlloc` block. `com_callback_release` decrements `refcount` under `SRWLOCK` and closes `h_event` + calls `HeapFree` strictly when `refcount` reaches `0`.

## Standalone Verification

Run from `D:\github\blood-win-kits\blood-win-com` in PowerShell with an isolated temporary store DB:

```powershell
$db = "$env:TEMP\blood_win_com_verify_$PID.db"
blood --db $db check
blood --db $db test
Remove-Item "$db*" -Force -ErrorAction SilentlyContinue
```

Required Windows link libraries are declared in `package.blood` (`ole32`, `oleaut32`, `kernel32`, `runtimeobject`, `uuid`) with `"@indirect"` listed in `ffi.symbols`.
