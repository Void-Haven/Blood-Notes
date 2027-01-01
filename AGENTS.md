# Blood Notes — Project Cartridge (`AGENTS.md`)

<!-- FRACTALPUS:MANAGED:START -->
> **Layer 1 Org OS:** Powered by **Fractalpus** (`fractalpus.config.json` + `.ops/fractalpus.json`).
> **Live State:** Read `.ops/CURRENT.md` and `.ops/MISSION.json` at session start before editing or dispatching work.

### Model Tiers & Org Routing
Model tiers and banned models are configured in **one place**: `.ops/fractalpus.json` (overriding the plugin default `fractalpus.config.json`).
Update tiers in one command:
```bash
fractalpus models set --l0 <model> --l1 <model> --l2 <model> --worker <model>
```
- **L0 (`gemini-4-neon-xhigh`):** Portfolio strategy, ground-truth checks, and cross-shift coordination.
- **L1 (`gemini-helium-medium`):** Domain lead owning a coherent workstream and dispatching L2 -> Mode A L3 -> worker lanes.
- **L2 (`gemini-helium-low`):** Feature coordinator driving scoped branches via Mode A L3 -> atomic workers.
- **Workers (`gemini-helium-medium`):** Disjoint leaf authors, investigators, and verifiers (under L3).
- **Banned (universal):** `flash_lite, flash-lite, claude, anthropic, opus, sonnet, haiku, hydrogen`
- **Topology Caps (`#unlimited` default):** `topology.max_parallel_l1=unlimited` (`null`), `topology.max_parallel_l2_per_l1=unlimited` (`null`), `topology.max_parallel_l3_per_l2=unlimited` (`null`), `topology.max_subagents_per_l3=unlimited` (`null`), `topology.max_workers_per_l2=unlimited` (`null`), `planning.default_max_l2_per_l1=unlimited` (`null`). Unbounded `#unlimited` effective parallelism—bounded *only* by strict disjoint file ownership and real task coupling—is Fractalpus's core superpower; arbitrary slot caps are anti-patterns that throttle throughput for no safety gain. (Users may still opt into custom numeric caps during onboarding for strict API/hardware budgets, though `unlimited` is extremely highly recommended.)
- **Adaptive Topology:** Strict 4-tier (`L0 -> L1 -> L2 -> Mode A L3 -> atomic /swarm workers & subagents`) for multi-subsystem waves; 1-hop sniper fast path (`fractalpus bus launch-sniper`) for focused fixes.
- **Living Organism CLI:** `fractalpus status` · `fractalpus doctor` · `fractalpus capabilities --verify-live` · `fractalpus rsi`
- **GitHub Board:** `Void-Haven/Blood-Notes`

### Core Engineering Laws
- **Honesty Ladder:** Never conflate *Intended*, *Implemented*, *Tested*, *Merged*, and *Verified Live*. Attach command receipts to every claim.
- **Small Real PRs:** Land changes on feature branches -> open PR -> independent review -> merge -> fast-forward `main`. Never force-push or bypass hooks.
- **Disjoint Ownership:** One writer per file. Parallel workers share a workspace only on strictly disjoint file sets.
- **Zero Secrets:** Never commit API keys, tokens, private credentials, or machine-local usernames/paths.
- **Ghost Hands (Disabled, `ghost_hands.enabled: false`):** Tier A autonomous hyper-parallel real-browser and native desktop automation is disabled; Tier B still auto-pauses per-tab/action for explicit human confirmation on payments, external posts/messages, destructive mutations, or login/MFA/CAPTCHA walls.
- **Hard Privacy Rail:** Real desktop/browser captures stay strictly private/local outside git (`.ops/`, `.ops/captures/`, `*.cul-capture.png`, `*.cul-capture.mp4` excluded via `.gitignore`); never commit real PC screenshots/video or post them externally.
- **Hosted-Jev Honesty:** Jev Vision and System-1 triage invoke the hosted `jev-1.16.0` API with verifiable receipts (never claim local-only or zero-cost Jev execution).
<!-- FRACTALPUS:MANAGED:END -->

## 3. Project-Specific Rules

### Supreme Law: 100% Pure Blood `0.0.30`
- All committed source code in this repository MUST be 100% pure **Blood `0.0.30`** (`.blood` sources and `package.blood`/`workspace.blood` manifests).
- **Zero non-Blood source files or helper scripts** (no `.c`, `.cpp`, `.rs`, `.py`, `.ps1`, `.sh`, `.bat`, `.js`, `.ts`) may be committed to the repository.

### Build, Check, Test, and Lint Commands (Isolated `--db`)
Always pass an isolated `--db .blood_db_<slot>` store per worktree/lane to prevent SQLite/cache lock contention across parallel workers:

```bash
blood --version
blood --db .blood_db_<slot> check
blood --db .blood_db_<slot> test
blood --db .blood_db_<slot> lint
blood --db .blood_db_<slot> build --release
```

- Run `blood cache prune` (and remove `.blood_db_<slot>`) before removing any worktree.
- **BANNED on Windows:** NEVER run `blood doctor` on Windows (it exits with status code `2`).

### Blood `0.0.30` Win64 / Single-EXE Hazard Guards (All 12 Mandatory)
1. **COM/Win32 Callbacks (`@export` + `@c_symbol` + `CFn.raw()`):** NEVER call `com_callback_alloc_from_exports` in single-`.exe` builds (`GetProcAddress` returns `0` -> `0xC0000005` on first dispatch). Always export callbacks with `@export("<name>")`, bind them via `extern service { @c_symbol("<name>") fn sym() -> std.ffi.CFn<...> }`, and pass `.raw()` to `com_callback_alloc`.
2. **Separate `@indirect` from `@c_fn`:** Keep `@indirect` `extern service` vtable/function-pointer declarations strictly separate from `@c_fn` callback definitions.
3. **Guard Against `#7593` (Trapped `@export` Returns `0` == `S_OK`):** A trap inside an `@export` function returns `0`, which COM interprets as `S_OK`. Validate all inputs/pointers defensively and never rely on traps to signal COM failure.
4. **Single `.exe` Only (Zero Blood `cdylib` Unloading, `#2472`):** Ship and test as a single `.exe`. Never build or unload Blood `cdylib` plugins (`#2472`).
5. **Windows `bcrypt.dll` for SHA-256:** Use Windows CNG (`bcrypt.dll`) for cryptographic hashing (SHA-256). NEVER use unaudited pre-alpha `std.crypto`.
6. **`std.SecureMap` for Untrusted Payloads:** Always use `std.SecureMap` (not unseeded hash maps) when indexing untrusted external/network/file payload keys.
7. **Explicit-Path `onnxruntime.dll >= 1.18`:** Load `onnxruntime.dll` by explicit verified path and hard-reject older system DLLs (e.g., `System32` `1.10`).
8. **Isolated `--db` + `blood cache prune`:** Every worktree/lane must use its own `--db .blood_db_<slot>` and run `blood cache prune` before worktree teardown.
9. **Zero Committed Binaries, Weights, Local Paths, or Secrets:** Never commit `.exe`/`.dll`/`.onnx`/`.bin` binaries, model weights, machine-local absolute drive or user-profile paths, local usernames, or secrets. Use relative paths or generic placeholders (`<blood-win-kits>`, `%LOCALAPPDATA%`).
10. **Vendored Kits Are Strictly Read-Only:** `vendor/blood-win-kits/**` is strictly read-only. Never edit vendored kit files; wrap or extend them in workspace packages.
11. **Explicit `tls.Tls` and `crypto.Crypto` Capabilities:** Declare explicit `tls.Tls` and `crypto.Crypto` capabilities in `needs` and provide AWS-LC `tls.awslc.Live` / `crypto.awslc.Live` cleanly at root `main()` and background `@export` threads — never inside helper functions.
12. **Zero Blanket `caps` & Zero Wildcard `ffi.symbols`:** Every `package.blood` MUST declare explicit minimal `caps: [...]` and `test_caps: [...]` (never omitted/blanket `caps`), and `ffi: Ffi { symbols: [...] }` MUST list exact imported Win32/C symbols (never `"*"`).
