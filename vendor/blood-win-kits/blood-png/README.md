# blood_png

Standalone Blood `0.0.26` PNG encoding, verification, and Windows DIB conversion kit.

## Highlights

- **Core (`src/png.blood`)**: 100% pure Blood with **zero FFI**, **zero `std.Unsafe`**, and **zero external dependencies**. Built directly on `std.compress.deflate.deflate_zlib_level` and `std.hash.crc32`.
- **Optional Windows WIC (`src/wic.blood`)**: Clean Windows Imaging Component (WIC) COM PNG encoder using verified Windows SDK `10.0.26100.0` `wincodec.h` GUIDs and vtable slots.
- **No UI coupling**: Zero Vault, Clip, or Pick dependencies.

## API Overview

### Pure Blood (`src/png.blood`)

- Constants: `PNG_SIGNATURE`, `MAX_PIXEL_BYTES`, `COLOR_TYPE_RGB`, `COLOR_TYPE_RGBA`, `DEFAULT_COMPRESSION_LEVEL`
- Types: `PngHeader`, `PngError`
- Encoding:
  - `encode_rgba(rgba, w, h) -> Result<Vec<u8>, PngError>`
  - `encode_rgba_stride(rgba, w, h, stride, level) -> Result<Vec<u8>, PngError>`
  - `encode_bgra(bgra, w, h) -> Result<Vec<u8>, PngError>`
  - `encode_bgra_stride(bgra, w, h, stride, level) -> Result<Vec<u8>, PngError>`
  - `encode_rgb(rgb, w, h) -> Result<Vec<u8>, PngError>`
  - `encode_rgb_stride(rgb, w, h, stride, level) -> Result<Vec<u8>, PngError>`
  - `save_bgra_png(path, bgra, w, h) -> Result<(), PngError>`
  - `save_rgba_png(path, rgba, w, h) -> Result<(), PngError>`
- Verification:
  - `verify_signature(png) -> bool`
  - `parse_ihdr(png) -> Result<PngHeader, PngError>`
  - `verify_png(png) -> Result<PngHeader, PngError>`
  - `is_valid_png(png) -> bool`
- DIB helpers:
  - `dib_stride(width, bit_count) -> u64`
  - `dib_pixels_to_topdown_bgra(src, w, h, bit_count, top_down) -> Result<Vec<u8>, PngError>`
  - `bgra_topdown_to_bottomup(src, w, h) -> Result<Vec<u8>, PngError>`
- Probe: `png_encoder_probe() -> bool`

### Optional Windows WIC (`src/wic.blood`)

- `WicGuid`, `WicOleApi`, `WicComVtbl`
- `wic_is_available() -> bool`
- `wic_encode_bgra_to_file(path, bgra, w, h) -> bool`

## Verification

```powershell
blood --db "$env:TEMP\blood_png_verify_db" check
blood --db "$env:TEMP\blood_png_verify_db" test
Remove-Item -Recurse -Force "$env:TEMP\blood_png_verify_db"
```
