# blood_win_pe_builder

Self-contained Pure-Blood (`0.0.26`) library and CLI utility for Windows PE header manipulation, `RT_RCDATA` resource embedding with readback verification, pure-Blood ZIP archive creation and extraction, forbidden-extension guards, and LOC reporting.

Zero external Blood dependencies. Uses only Blood `std` plus explicit Windows FFI links to `kernel32` and `imagehlp`.

## Modules (Library API)

- `blood_win_pe_builder.pe`
  - `parse_pe_bytes(data)` -> `Result<PeInfo, str>`
  - `patch_gui_subsystem_in_place(mut data)` -> `Result<PeInfo, str>`
  - `compute_pe_checksum(data)` -> `Result<(u32, u32), str>` (via `imagehlp!CheckSumMappedFile`)
  - `verify_pe_file(path, expect_gui, verify_checksum)` -> `Result<PeInfo, str>`
  - `set_gui_subsystem(exe_path)` -> `Result<PeInfo, str>` (patches `Subsystem=2`, recomputes checksum, verifies)
  - `patch_pe_checksum(exe_path)` -> `Result<u32, str>`
  - `read_rcdata_resource(exe_path, res_id)` -> `Result<Vec<u8>, str>`
  - `embed_rcdata_and_verify(exe_path, res_id, payload_bytes)` -> `Result<str, str>` (embeds via `BeginUpdateResourceW`/`UpdateResourceW`/`EndUpdateResourceW`, recomputes checksum, reads back via `LoadLibraryExW(LOAD_LIBRARY_AS_DATAFILE)`, verifies exact bytes and SHA-256)
- `blood_win_pe_builder.zip`
  - `build_zip_bytes(entries)` -> `Result<Vec<u8>, str>` (stored and deflated, IEEE CRC32, path-traversal rejection)
  - `write_zip_file(out_path, entries)` -> `Result<u64, str>`
  - `extract_zip_entry(zip_bytes, target_name)` -> `Result<Vec<u8>, str>`
  - `verify_zip_entry_pe_gui(zip_bytes, entry_name)` -> `Result<PeInfo, str>`
  - `cmd_zip(out_path, entry_specs)` -> `u8`
- `blood_win_pe_builder.guard`
  - `check_no_c_dir(root, strict_scripts)` -> `Result<GuardReport, str>` (rejects `.c`, `.cpp`, `.cc`, `.cxx`, `.h`, `.hpp`, `.vbs`, `.rc`, plus `.ps1`, `.bat`, `.cmd` when `strict_scripts` is `true`; skips `.git`, `.ops`, `.blood`, `.blood-build`, `.blood-cache`, `target`, `release`)
  - `cmd_check_no_c(root, strict_scripts)` -> `u8`
- `blood_win_pe_builder.loc`
  - `scan_loc(root)` -> `Result<Vec<PkgLoc>, str>` (groups root and `src/` files under `"root"` and top-level directories under their directory name)
  - `cmd_loc_report(root)` -> `u8`

## CLI Usage

```text
blood_win_pe_builder verify-pe <exe> [--expect-gui]
blood_win_pe_builder set-gui-subsystem <exe>
blood_win_pe_builder patch-checksum <exe>
blood_win_pe_builder embed-rcdata <exe> <res_id> <payload>
blood_win_pe_builder zip <out.zip> <entry>...
blood_win_pe_builder loc [dir]
blood_win_pe_builder check-no-c [dir] [--strict-scripts]
blood_win_pe_builder --help | -h
```

- `zip` entries accept either `<path>` (stored under its basename) or `<archive_name>=<disk_path>`.
- `loc` and `check-no-c` accept either a positional `[dir]` or `--root <dir>` / `--root=<dir>` (default: `.`).
- Unknown subcommands, unknown flags, missing values, and invalid arguments exit with status code `1`.

## Verification

```text
blood --db <tmp_db> check
blood --db <tmp_db> test
blood --db <tmp_db> build -o <tmp_exe>
```
