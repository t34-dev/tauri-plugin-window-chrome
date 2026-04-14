# tauri-plugin-window-chrome

Open-source Tauri v2 plugin for rounded corners and native drop shadows on borderless/transparent windows. Solves [tauri/tauri#9287](https://github.com/tauri-apps/tauri/issues/9287).

## Project Stack

| Layer | Technology |
|-------|------------|
| Language | Rust (edition 2021, MSRV 1.77) |
| Framework | Tauri v2 plugin API |
| Layout | Cargo workspace with `crates/` + `examples/` |
| Platforms | macOS (objc2), Windows (windows crate), Linux (gtk-rs) |
| License | Dual MIT / Apache-2.0 |
| CI | GitHub Actions (ubuntu-latest, windows-latest, macos-latest matrix) |
| Docs | rustdoc + markdown in `docs/` |
| Testing | Unit + integration via `tauri::test::mock_app`, manual visual testing per OS |

## Development Workflow

This project strictly follows **docs-first development**:

1. **Phase 0 — Planning.** All design decisions go into `docs/` as markdown before any Rust code is written. The directory tree is:
   ```
   docs/
   ├── 00-PROJECT-VISION.md       ← goals, non-goals, audience
   ├── 01-TAURI-PLUGIN-CONVENTIONS.md  ← researched best practices
   ├── 02-ARCHITECTURE.md         ← workspace layout, module hierarchy
   ├── 03-CONFIG-SPEC.md          ← layered config specification
   ├── 04-PUBLIC-API.md           ← full public API with signatures
   ├── 05-TESTING-STRATEGY.md     ← unit, integration, visual testing plan
   ├── 06-ROADMAP.md              ← versioned milestones
   └── platform-notes/
       ├── macos.md               ← M2+M7 recipe details
       ├── windows.md             ← W1 DWM path details
       └── linux.md               ← L1 GTK CSD recipe details
   ```

2. **Phase A — Implementation.** Rust code lives in `crates/tauri-plugin-window-chrome/src/`. Every source file references the doc section that specifies it via `// See docs/NN-NAME.md § section`.

3. **Phase B — Integration testing.** `examples/minimal/` and `examples/advanced/` validate the crate in real Tauri apps. The `whispro-workspace` project consumes this crate via path or git dependency as a production integration test.

4. **Phase C — Platform validation.** Visual testing on real macOS/Windows/Linux hardware, documented via screenshots in `.research/screenshots/`.

5. **Phase D — Publication.** After stable API, publish to crates.io and submit to Tauri plugins registry.

## Hard Rules

- **English only** in code, comments, docstrings, commit messages, README, docs, and CHANGELOG. No Russian, no other languages. The target audience is the global Tauri community.
- **Docs are source of truth.** If code and docs disagree, fix one of them before merging. Never ship code that contradicts its doc.
- **No code without docs.** Every public API item must have a rustdoc comment referencing its spec section.
- **Layered config, not constants.** All tunable values live in the `Config` struct hierarchy with explicit defaults. No `pub const` magic numbers in platform modules.
- **Per-platform overrides are optional, not required.** Sensible defaults work out of the box; advanced users override selectively via the builder pattern.
- **Compile-time platform detection via `#[cfg(target_os = "...")]`.** No runtime OS detection — that is an anti-pattern for this crate.
- **No `unwrap`, `expect`, `panic!`, or `String`-based errors.** All errors go through the `Error` enum with `thiserror` derivations. See `~/claude-config/rules/rust-errors.md` for the pattern.
- **No private APIs.** The whole point is that this plugin works without `macOSPrivateApi`, without overriding `_cornerMask`, without `SetWindowRgn`, without any deprecated or undocumented OS hooks. Public APIs only.
- **No `git commit` or `git push` without explicit user approval.** Follow the global rule from `~/.claude/CLAUDE.md`.

## Routing Rules for Agents

- Rust backend work → `rust-dev` agent (uses `~/claude-config/rules/rust-*` rules).
- Research tasks → `desearch-researcher` agent.
- Planning synthesis → write directly or use `desearch-synthesizer`.
- Tauri-specific questions → check `docs/01-TAURI-PLUGIN-CONVENTIONS.md` first before launching a new research task.

## Dependencies

Root `Cargo.toml` declares a Cargo workspace. The main crate lives in `crates/tauri-plugin-window-chrome/`. The crate dependencies will be:

| Dependency | Purpose | Target |
|------------|---------|--------|
| `tauri` | Plugin API, WebviewWindow handle | all |
| `tauri-plugin` | Build-time plugin registration | build-dep |
| `thiserror` | Error enum derivation | all |
| `serde` (optional, feature `serde`) | Config serialization | all |
| `schemars` (optional, feature `schema`) | JSON Schema for `tauri.conf.json` autocomplete | all |
| `log` | Structured logging | all |
| `objc2`, `objc2-app-kit`, `objc2-quartz-core`, `objc2-foundation` | AppKit FFI | macOS only |
| `windows` (`Win32_Graphics_Dwm`, `Win32_Foundation`) | DWM API | Windows only |
| `gtk` | GTK3 CSD manipulation | Linux only |

## Testing Commands

```bash
# Full crate check (all features, all targets)
cargo check --workspace --all-features

# Run unit + integration tests
cargo test --workspace --all-features

# Lint
cargo clippy --workspace --all-features -- -D warnings

# Format check
cargo fmt --check

# Build the minimal example
cargo build --example minimal

# Run the minimal example (requires Tauri dev dependencies)
cd examples/minimal && pnpm tauri dev
```

## Related Documents

- `README.md` — public-facing description, install, usage
- `docs/` — full design specification
- `.research/` — research artifacts, competitor analysis, source-code findings
- `~/claude-config/rules/rust-errors.md` — error handling conventions
- `~/claude-config/rules/rust-logging.md` — logging conventions
- `~/claude-config/rules/rust-testing.md` — testing conventions

## Links

- Upstream issue: https://github.com/tauri-apps/tauri/issues/9287
- Tauri plugins workspace (for conventions reference): https://github.com/tauri-apps/plugins-workspace
- crates.io target: `tauri-plugin-window-chrome`
