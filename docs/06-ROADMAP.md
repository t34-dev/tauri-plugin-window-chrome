# 06 — Roadmap

> **Status:** Draft. Versioned milestones for the plugin.

## Table of Contents

1. [Phase Overview](#phase-overview)
2. [Phase 0 — Planning](#phase-0--planning)
3. [Phase A — Implementation](#phase-a--implementation)
4. [Phase B — WhisPro Integration](#phase-b--whispro-integration)
5. [Phase C — Cross-Platform Validation](#phase-c--cross-platform-validation)
6. [Phase D — Public Release](#phase-d--public-release)
7. [Post-1.0 Roadmap](#post-10-roadmap)
8. [Version Target Matrix](#version-target-matrix)

---

## Phase Overview

| Phase | Outcome | Duration estimate | Blocks next phase? |
|-------|---------|-------------------|--------------------|
| 0 | Complete planning docs, workspace skeleton | 0.5 day | Yes |
| A | v0.1.0-alpha crate ready, builds on all three OS via CI | 2 days | Yes |
| B | Plugin integrated into `whispro-desktop`, visible rounded corners + shadow on Linux | 0.5 day | No — B and C run in parallel |
| C | Visual validation on macOS and Windows hardware | 2-3 hours per OS | Yes for v0.1.0 release |
| D | v0.1.0 published to crates.io, comment on tauri#9287, awesome-tauri submission | 1 hour | No |

Total calendar time from Phase 0 start to v0.1.0 release: approximately **4-5 working days**, assuming macOS and Windows hardware (or remote agent access) is available for Phase C.

---

## Phase 0 — Planning

**Goal:** Produce a complete specification in `docs/` before any Rust code is written.

### Deliverables

- [x] `CLAUDE.md` — project Claude config
- [x] `README.md` — public-facing description
- [x] `CHANGELOG.md` — changelog stub
- [x] `LICENSE-MIT`, `LICENSE-APACHE` — dual license files
- [x] `.gitignore`, `rust-toolchain.toml` — infrastructure
- [x] `docs/00-PROJECT-VISION.md`
- [x] `docs/02-ARCHITECTURE.md`
- [x] `docs/03-CONFIG-SPEC.md`
- [x] `docs/04-PUBLIC-API.md`
- [x] `docs/05-TESTING-STRATEGY.md`
- [x] `docs/06-ROADMAP.md` — this document
- [ ] `docs/01-TAURI-PLUGIN-CONVENTIONS.md` — researched in background by agent
- [ ] `docs/platform-notes/macos.md`
- [ ] `docs/platform-notes/windows.md`
- [ ] `docs/platform-notes/linux.md`

### Exit Criteria

- Every planning document is written and self-consistent.
- User has reviewed and approved the plan.
- No code has been written yet — the only `.rs` files on disk should be in `tests/fixtures/` or nonexistent.

---

## Phase A — Implementation

**Goal:** Produce a working v0.1.0-alpha.1 crate that compiles on all three desktop OSes and passes unit and integration tests.

### A.1 — Workspace and crate skeleton (1 hour)

- [ ] Root `Cargo.toml` with `[workspace]` declaration and member list
- [ ] `crates/tauri-plugin-window-chrome/Cargo.toml` with full crate metadata (name, version 0.1.0-alpha.1, description, keywords, categories, repository, license, authors)
- [ ] `crates/tauri-plugin-window-chrome/src/lib.rs` with module declarations and re-exports
- [ ] Empty module files: `config/mod.rs`, `error.rs`, `plugin.rs`, `apply.rs`, `platform/mod.rs`, `platform/macos.rs`, `platform/windows.rs`, `platform/linux.rs`
- [ ] `crates/tauri-plugin-window-chrome/build.rs` with `tauri_plugin::Builder::new(COMMANDS).build()`
- [ ] `crates/tauri-plugin-window-chrome/permissions/default.toml`

### A.2 — Config module (2 hours)

- [ ] `config/mod.rs` — `Config`, `ConfigBuilder`, merge helpers
- [ ] `config/defaults.rs` — `impl Default` for all config structs
- [ ] `config/presets.rs` — `Config::main`, `overlay`, `dialog`
- [ ] `config/macos.rs` — `MacosConfig`, `MacosConfigBuilder`
- [ ] `config/windows.rs` — `WindowsConfig`, `WindowsConfigBuilder`
- [ ] `config/linux.rs` — `LinuxConfig`, `LinuxConfigBuilder`
- [ ] Merged config types and conversion methods
- [ ] Unit tests for all merge branches, all builder methods, all defaults
- [ ] Serde roundtrip tests (gated by `feature = "serde"`)

### A.3 — Error and apply (1 hour)

- [ ] `error.rs` — `Error` enum with all variants, `thiserror` derive, manual `serde::Serialize` impl
- [ ] `apply.rs` — `fn apply(window, config)` dispatching to `platform::apply_platform`
- [ ] Unit tests for error construction and display

### A.4 — Plugin module (1 hour)

- [ ] `plugin.rs` — `fn init(config) -> TauriPlugin<R>` using `tauri::plugin::Builder`
- [ ] Lifecycle hooks: `setup` to store config, `on_webview_ready` to call `apply`
- [ ] Error handling inside the hook (log-and-continue)

### A.5 — Linux platform module (3 hours)

- [ ] `platform/linux.rs` — L1 recipe: invisible `GtkHeaderBar` + `CssProvider` + compositor detection
- [ ] CSS template generation with variable substitution
- [ ] Compositor fallback branches (`CssOnly`, `Disabled`, `Strict`)
- [ ] Unit tests for CSS template generation
- [ ] Integration test via `mock_app`

### A.6 — macOS platform module (3 hours)

- [ ] `platform/macos.rs` — M2+M7+Tahoe safeguard recipe via objc2
- [ ] Style mask manipulation
- [ ] Title bar hide (`titleVisibility`, `titlebarAppearsTransparent`, hide standard buttons)
- [ ] `contentView.layer.cornerRadius` + `masksToBounds` + `cornerCurve`
- [ ] Tahoe sublayer safeguard iteration
- [ ] Unit tests for corner curve mapping
- [ ] `cargo check --target x86_64-apple-darwin` passes (or defer to CI if local SDK unavailable)

### A.7 — Windows platform module (1 hour)

- [ ] `platform/windows.rs` — W1 belt-and-suspenders: `DwmSetWindowAttribute(DWMWA_WINDOW_CORNER_PREFERENCE)` with build number guard
- [ ] DWM preference enum mapping
- [ ] Unit tests for preference-to-raw mapping
- [ ] `cargo check --target x86_64-pc-windows-gnu` passes

### A.8 — Example apps (2 hours)

- [ ] `examples/minimal/` — smallest possible Tauri app using the plugin
  - `Cargo.toml`, `package.json`, `tauri.conf.json`, `src/main.tsx`, `src-tauri/src/main.rs`
  - Uses plugin-style `init()`
- [ ] `examples/advanced/` — per-platform config, multiple windows (main + overlay)
  - Uses function-style `apply()` for different configs per window

### A.9 — CI workflow (1 hour)

- [ ] `.github/workflows/ci.yml` — matrix build, test, clippy, fmt, doc, MSRV
- [ ] First push, validate that all CI jobs pass on ubuntu-latest, windows-latest, macos-latest

### A.10 — Documentation polish (1 hour)

- [ ] Add rustdoc comments to every public item per the signatures in `docs/04-PUBLIC-API.md`
- [ ] Add crate-level module docs
- [ ] Ensure `cargo doc --no-deps --all-features` produces clean output with no warnings
- [ ] Update `README.md` if any API has drifted from initial spec

### A.11 — First tag (15 minutes)

- [ ] `git tag v0.1.0-alpha.1`, CHANGELOG updated
- [ ] (Optional) `cargo publish --dry-run` to validate crates.io readiness

### Exit Criteria

- `cargo build --workspace --all-features` passes on all three OSes via CI.
- `cargo test --workspace --all-features` passes on all three OSes via CI.
- `cargo clippy --workspace --all-features -- -D warnings` passes.
- `cargo fmt --check` passes.
- `cargo doc` passes with no warnings.
- Example `minimal` runs on Linux and produces rounded corners + shadow (visual check).

---

## Phase B — WhisPro Integration

**Goal:** Consume the new plugin from `whispro-desktop` as a production consumer.

Phase B and Phase C run in parallel. Phase B validates the plugin in a real application; Phase C validates on multiple OSes.

### B.1 — Add dependency (10 minutes)

- [ ] In `apps/whispro-desktop/src-tauri/Cargo.toml`, add:
  ```toml
  tauri-plugin-window-chrome = { path = "../../../../tauri-plugin-window-chrome/crates/tauri-plugin-window-chrome" }
  ```

### B.2 — Replace custom chrome code (20 minutes)

- [ ] In `apps/whispro-desktop/src-tauri/src/lib.rs`:
  - Remove the current `gtk_win.set_titlebar(Option::<&gtk::Widget>::None)` line in Linux block
  - Add `use tauri_plugin_window_chrome::{apply, Config};` at top
  - After `main.build()?`, add `apply(&main, &Config::main())?;`
  - After notification popup `WebviewWindowBuilder::new(...).build()?`, add `apply(&win, &Config::overlay())?;`
  - After tray popover `WebviewWindowBuilder::new(...).build()?`, add `apply(&win, &Config::overlay())?;`

### B.3 — Frontend CSS (30 minutes)

- [ ] In `apps/whispro-desktop/src/index.css` or theme files:
  - Ensure `html, body { background: transparent; margin: 0; }`
  - Ensure `body { overflow: hidden; }`
  - Add `:root { --chrome-radius: 8px; }` as CSS variable
- [ ] In `AppLayout.tsx`, add `overflow-hidden isolate` Tailwind classes and `style={{ borderRadius: 'var(--chrome-radius)' }}` to the wrapper div

### B.4 — Linux dev test (1 hour)

- [ ] `pnpm tauri dev` in `apps/whispro-desktop/`
- [ ] Visual checks per the `docs/05-TESTING-STRATEGY.md` Visual Test Checklist
- [ ] Screenshot capture to `whispro-workspace/.research/tauri-rounded-corners-shadow/screenshots/linux-*.png`
- [ ] File bugs against the plugin repo if anything is broken

### B.5 — Commit (15 minutes)

- [ ] Stage whispro changes in whispro-desktop submodule
- [ ] Commit with message describing plugin integration
- [ ] Push (after user approval)

### Exit Criteria

- `apps/whispro-desktop` builds and runs on Linux with visible rounded corners and drop shadow.
- No regressions in notification popups or tray popover.
- Screenshots captured.

---

## Phase C — Cross-Platform Validation

**Goal:** Visually verify the plugin on real macOS and Windows hardware.

### C.1 — macOS handoff

- [ ] Prepare `docs/platform-notes/macos.md` handoff section with:
  - Setup instructions
  - Visual checklist
  - Expected screenshots
  - Bug report template
- [ ] On macOS hardware (Sonoma minimum, ideally Tahoe): clone both repos, run `cargo run --example minimal`, capture screenshots
- [ ] Run `pnpm tauri dev` in `examples/minimal/` (React frontend)
- [ ] Commit screenshots and any fix PRs

### C.2 — Windows handoff

- [ ] Same structure for `docs/platform-notes/windows.md`
- [ ] Test on Windows 11
- [ ] Test on Windows 10 (CSS fallback path)
- [ ] Commit screenshots and any fix PRs

### C.3 — Linux compositor matrix

- [ ] Test on GNOME Wayland (developer's current machine)
- [ ] Test on KDE Wayland if available
- [ ] Test on Sway if available
- [ ] Test on XFCE without compositing to verify `CompositorFallback::CssOnly` path
- [ ] Commit screenshots per environment

### Exit Criteria

- All visual tests in `docs/05-TESTING-STRATEGY.md` § Visual Test Checklist pass on each target OS/compositor.
- No critical bugs open.
- Screenshots archived.

---

## Phase D — Public Release

**Goal:** v0.1.0 published to crates.io, announced to the Tauri community.

### D.1 — Cut v0.1.0 (30 minutes)

- [ ] Bump version to `0.1.0` in `Cargo.toml`
- [ ] Update `CHANGELOG.md` with release notes
- [ ] `cargo publish --dry-run` to verify
- [ ] `git tag v0.1.0`, push tag
- [ ] GitHub Actions release workflow auto-publishes to crates.io

### D.2 — Community announcement (1 hour)

- [ ] Post a comment on [tauri/tauri#9287](https://github.com/tauri-apps/tauri/issues/9287) with:
  - Link to crate
  - Usage example
  - Platform compatibility matrix
  - Thanks to prior art contributors
- [ ] Submit PR to [tauri-apps/awesome-tauri](https://github.com/tauri-apps/awesome-tauri) adding this plugin to the plugins section
- [ ] (Optional) Post in Tauri Discord #showcase channel
- [ ] (Optional) Write a short blog post or gist explaining the approach

### D.3 — Update whispro to use published version (15 minutes)

- [ ] In `apps/whispro-desktop/src-tauri/Cargo.toml`, switch from `path =` to `version = "0.1"`
- [ ] Commit and push

### Exit Criteria

- Crate visible on crates.io at `https://crates.io/crates/tauri-plugin-window-chrome`
- Documentation visible on docs.rs
- Comment posted on tauri/tauri#9287
- whispro-desktop using published version

---

## Post-1.0 Roadmap

Post-v0.1.0 improvements, in priority order:

### v0.2.0 (nice to have, non-breaking)

- Per-window config via `Vec<(LabelPattern, Config)>` mapping in plugin init
- `NSVisualEffectView` support for vibrant backgrounds on macOS (integration with `window-vibrancy`)
- Windows 11 Mica backdrop integration
- Linux libadwaita migration path (if tao migrates to GTK4 in future)
- Runtime config updates via a Tauri command (for dynamic theme changes)

### v0.3.0 (possible breaking)

- Separate `tauri-plugin-window-chrome-macros` sub-crate for compile-time config validation
- More granular error variants in `Error` enum
- Deprecated API cleanup

### v1.0.0 (stable API)

- Freeze public API
- Full doc coverage (`cargo doc` produces complete reference)
- Real production usage in ≥3 different Tauri apps
- Zero critical bugs open for 2+ months
- Semver discipline enforced from this point

### Beyond v1.0.0

- Track OS changes: macOS yearly, Windows feature releases, Linux ecosystem (GTK4, libadwaita, Wayland protocol updates)
- Community contribution reviews
- Potential incorporation into `tauri-apps/plugins-workspace` as an official plugin (would require transferring maintenance to the Tauri team)

---

## Version Target Matrix

| Version | Target Date | Key Features | Blocker |
|---------|-------------|--------------|---------|
| 0.1.0-alpha.1 | Phase A complete | First build passing CI on all 3 OS | None |
| 0.1.0-beta.1 | Phase B complete | Integrated in whispro-desktop | whispro Linux visual tests pass |
| 0.1.0-rc.1 | Phase C complete | Visual tests pass on macOS and Windows | Hardware or remote agent access |
| 0.1.0 | Phase D | Published to crates.io | rc.1 accepted |
| 0.2.0 | v0.1.0 + 2 months | Per-window config, vibrancy integration | Community feedback |
| 1.0.0 | v0.1.0 + 6 months | Stable API, full coverage, ≥3 production users | Time + adoption |

The v0.1.0-alpha → v0.1.0 path can compress if there is a hard deadline. The key gates are:

1. **Alpha to beta:** plugin consumed by whispro on at least one OS with no crashes.
2. **Beta to rc:** visual tests pass on all three OSes.
3. **RC to release:** no new critical bugs for ≥1 week after rc.1.

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| macOS Tahoe regresses the M2 recipe | Medium | High | Sublayer safeguard built-in from v0.1.0; test on real Tahoe hardware in Phase C |
| GitHub Actions macOS runner OS drift (e.g., switches to Tahoe) | Medium | Medium | Pin runner image version in ci.yml (`macos-14` instead of `macos-latest`) if needed |
| Tauri 2.x minor release changes plugin API | Low | High | Track Tauri changelog, pin dependency to `tauri = "^2.0"` |
| `objc2` 0.x API churn | Medium | Medium | Pin `objc2` to a specific minor version; update carefully |
| Linux compositor variance causes visual inconsistencies | High | Medium | Document per-compositor behavior honestly; rely on compositor fallback for edge cases |
| Upstream Tauri ships its own corner/shadow API making this plugin obsolete | Low | Medium | Stay in sync with upstream; offer to merge the plugin into plugins-workspace if Tauri team wants it |
| Crate name conflict on crates.io | Very low | Low | Pre-check name availability during Phase 0 |
| Insufficient Windows 10 testing | Medium | Medium | Prioritize getting a Win10 VM or real machine for Phase C |

---

## Definition of Done per Phase

| Phase | Done when... |
|-------|--------------|
| 0 | User has reviewed all planning docs and said "approved, start Phase A". |
| A | Crate v0.1.0-alpha.1 is tagged in git, all CI jobs green, examples build. |
| B | `pnpm tauri dev` in whispro-desktop on Linux shows rounded corners and shadow with no regressions. |
| C | All visual tests in the checklist pass on all target OS/compositor combinations in the matrix. |
| D | v0.1.0 is published on crates.io, tauri/tauri#9287 has a comment linking to the plugin, awesome-tauri PR is submitted. |
