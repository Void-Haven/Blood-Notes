# M5 Canvas Benchmark & Verification Receipt (`blood-win-canvas`)

Scope: Pure Blood `0.0.26` verification for M5.1 (Flowchart DSL, Sugiyama layout, theme tokens, interactive dropdown, D2D renderer) and M5.2 (Ink Canvas anchoring, RDP/Catmull-Rom Bezier pipeline, cached D2D `PathGeometry`, spatial AABB eraser + undo/redo, and Rich `.md` + side-folder exporter).

## Verification Commands & Results

Executed in `kits/blood-win-canvas` with isolated `--db .blood_db_m5_2`:

| Command | Result | Details |
| --- | --- | --- |
| `blood --db .blood_db_m5_2 check` | **PASS** (`exit 0`) | `ok: check` (0 errors) |
| `blood --db .blood_db_m5_2 test` | **PASS** (`exit 0`) | `passed=11 failed=0 skipped=0 refused=0` (6 M5.1 + 5 M5.2 tests) |
| `blood --db .blood_db_m5_2 lint` | **PASS** (`exit 0`) | 0 findings in `src/ink_export_tests.blood`; 10 advisory findings in `src/ink_types.blood` (1 `large_copy_struct`) and `src/export_md.blood` (9 `needless_clone`) |

## Measured Quality & Performance Receipts

| Metric | Target | Verified Result | Proof Test |
| --- | --- | --- | --- |
| Flowchart layout compilation (QPC) | `< 2 ms` (`< 2000 us`) | **PASS** (`< 2000 us` via `QueryPerformanceCounter`) | `m51_layout_timing_under_2ms_qpc` |
| Flowchart crossing edges (`100%`, `125%`, `150%` DPI) | `0` | **0** at `1.0`, `1.25`, and `1.5` DPI | `m51_zero_crossings_and_dpi_scaling_100_125_150` |
| Label clipping (`100%`, `125%`, `150%` DPI) | `0` (`all_labels_fit`) | **0** (`all_labels_fit == true`) | `m51_zero_crossings_and_dpi_scaling_100_125_150` |
| Legend overlap (`100%`, `125%`, `150%` DPI) | `false` | **`false`** (`!legend_overlaps_content`) | `m51_zero_crossings_and_dpi_scaling_100_125_150` |
| Ink anchor drift on DPI relayout & 40% viewport resize (`1200 -> 720` DIP) + scroll (`scroll_y = 240.0`) | `<= 2.0 px` | **`0.0 px`** drift on both flowchart node-halo (`16.0` DIP) and block anchors | `m52_node_and_block_ink_anchoring_40pct_resize` |
| Pointer-to-ink p95 frame budget (QPC, 64 strokes x 18 samples) | `< 16 ms` (`< 16000 us`) | **PASS** (`p95_us < 16000 us`, 64/64 geometries built & cached) | `m52_ink_p95_frame_budget_under_16ms_qpc` |
| Pen pressure mapping, RDP, Catmull-Rom & D2D geometry cache | `0->1.5`, `1024->6.0`, cache hit | **PASS** (`geometry_builds == 1` across repeated passes) | `m52_pen_pressure_rdp_catmull_rom_and_cached_geometry` |
| Spatial AABB eraser & Undo/Redo | Exact hit/restore | **PASS** (3 -> 2 -> 3 -> 2 strokes) | `m52_spatial_aabb_eraser_and_undo_redo` |

## Rich Markdown (`.md`) + Side-Folder Export Coverage

Verified in `m52_rich_markdown_exporter_and_svg_ink`:

- **Document header & text blocks:** `# <title>` and paragraph blocks rendered cleanly.
- **Image blocks:** Relative asset links `![<alt>](<slug>_assets/<sha256>.png)` with optional caption and deduplicated asset manifest.
- **Video blocks:** Relative thumbnail + video link `[![<caption>](<slug>_assets/<thumb>.png)](<slug>_assets/<sha256>.mp4)` with formatted duration (`1:05`).
- **Translation pairs:** Side-by-side Markdown table (`| Source (...) | Translation (...) |` / `| --- | --- |`) plus optional relative screenshot embed.
- **Flowcharts:** Fenced ```` ```flowchart ```` DSL block followed by structured node notes and `@file:` links.
- **Ink overlays:** Relative SVG embed `![Ink Overlay](<slug>_assets/ink_<id>.svg)` backed by an SVG asset starting with `<svg` and containing cubic Bezier `<path d="M ... C ...">` geometry.
