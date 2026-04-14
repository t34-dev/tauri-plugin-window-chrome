# 02 — Architecture

> **Status:** Draft, partially reconciled against [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md).
>
> **Reconciled with conventions (2026-04-14):**
> - Native chrome application hook is `on_window_ready`, **not** `on_webview_ready` (fires earlier, before webview is attached).
> - Crate root must start with `#![cfg(not(any(target_os = "android", target_os = "ios")))]` — single-line desktop gate used by every official desktop-only plugin in `plugins-workspace`.
> - Dual API combines `pub fn init()` + `pub struct Builder` + `WindowChrome<R>` state struct + `WindowChromeExt<R>` trait (pattern from `tauri-plugin-positioner` / `tauri-plugin-shell`).
> - Config wraps `TauriPlugin<R, Option<Config>>` so the generic `C` parameter allows loading from `tauri.conf.json` via `api.config()`, merged with the Rust builder.
> - `build.rs` calls `tauri_plugin::Builder::new(COMMANDS).build()` even when `COMMANDS = &[]` (no commands in v0.1.0), so permissions infrastructure is in place.
> - `Cargo.toml` uses `license = "Apache-2.0 OR MIT"` (SPDX form), `links = "tauri-plugin-window-chrome"` (must match name exactly), and target-gated dependencies (`objc2*` on macOS, `windows-sys` on Windows, `gtk` on Linux).
>
> See [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md) § 15 for the full bootstrap checklist.

## Table of Contents

1. [Design Principles](#design-principles)
2. [Workspace Layout](#workspace-layout)
3. [Crate Module Hierarchy](#crate-module-hierarchy)
4. [Data Flow](#data-flow)
5. [Plugin vs Function API Duality](#plugin-vs-function-api-duality)
6. [Platform Abstraction Strategy](#platform-abstraction-strategy)
7. [Error Handling](#error-handling)
8. [Feature Flags](#feature-flags)
9. [Dependency Graph](#dependency-graph)
10. [Why Not Upstream](#why-not-upstream)

---

## Design Principles

The architecture is guided by six hard principles. Every design decision in this document should trace back to one of them.

### 1. Modularity

Each platform module is self-contained. `platform/macos.rs`, `platform/windows.rs`, and `platform/linux.rs` know nothing about each other. A bug fix on macOS cannot regress Linux. A change to Linux compositor detection cannot affect Windows DWM behavior.

Module interaction happens only through the public `apply()` function in `crate/src/apply.rs`, which dispatches to the correct platform module at compile time via `#[cfg(target_os = "...")]`.

### 2. Layered Configuration

Default values live in `impl Default for Config`. Users override at three layers, each optional:

- **Global** — `Config::builder().corner_radius(12.0)` applies to all platforms.
- **Per-platform** — `Config::builder().macos(|m| m.corner_radius(10.0))` overrides only macOS.
- **Per-field within platform** — any field in a platform struct can be individually overridden; everything else inherits from global.

The merge rule is: **platform-specific `Option<T>` with `Some` overrides the global; `None` inherits**. This is implemented inside platform modules via `config.macos.corner_radius.unwrap_or(config.corner_radius)`.

### 3. Public APIs Only

No private Apple APIs. No `_cornerMask` override. No undocumented GTK internals. No Microsoft-private DWM calls. Every `unsafe` block has a comment citing the public documentation that sanctions its usage.

The whole point of this plugin is that the winning recipes use public APIs. If a contributor proposes a private API path for a bug fix, it is rejected by policy.

### 4. Compile-Time Platform Selection

Runtime OS detection is forbidden. If the code is running on macOS, `platform::macos` is the only module compiled in; Windows and Linux modules are gated out via `#[cfg]`. This eliminates an entire class of bugs (calling the wrong platform module at runtime), shrinks binary size, and makes the intent of each file obvious at a glance.

The exception: Linux has multiple sub-environments (X11 vs Wayland, composited vs non-composited, GNOME vs KDE vs Sway). These differences are detected **at runtime inside `platform/linux.rs`** via `gdk_screen_is_composited()` and similar GTK/GDK functions. That is not OS detection; it is environment detection within a single OS.

### 5. Error Propagation, Never Panic

The `Error` enum lives in `error.rs` and derives `thiserror::Error`. Every fallible operation returns `Result<_, Error>`. No `.unwrap()`, no `.expect()`, no `panic!`, no `String` errors. Error variants carry context: which component failed, what the underlying error message was.

Where relevant, errors are also serializable to the frontend via `impl serde::Serialize` — although this plugin does not currently expose any Tauri commands that would return errors to JS.

### 6. Docs-First Development

No Rust code is written before its design is specified in `docs/`. When implementation reveals a design flaw, the fix goes into the doc first, then the code. When a new contributor wants to add a feature, they start by writing a doc section, not a PR.

This rule exists because the first two years of tauri/tauri#9287 were a case study in what happens when people jump to code before agreeing on design: five incompatible workarounds, no consensus, two years of no progress.

---

## Workspace Layout

The repository is a Cargo workspace. The top-level directory is **not** a crate itself; it contains `crates/` and `examples/` as workspace members.

```
tauri-plugin-window-chrome/                     ← git repository root + Cargo workspace root
├── Cargo.toml                                  ← [workspace] declaration
├── Cargo.lock                                  ← workspace-wide lockfile
├── crates/
│   └── tauri-plugin-window-chrome/             ← the main crate (publishable)
│       ├── Cargo.toml                          ← crate metadata for crates.io
│       ├── build.rs                            ← tauri-plugin build-time registration
│       ├── permissions/                        ← Tauri plugin permissions
│       │   ├── default.toml
│       │   └── autogenerated/
│       ├── src/
│       │   ├── lib.rs                          ← public API + plugin::init()
│       │   ├── config/
│       │   │   ├── mod.rs                      ← Config struct + builder
│       │   │   ├── defaults.rs                 ← Default impls for all structs
│       │   │   ├── presets.rs                  ← Config::main, overlay, dialog
│       │   │   ├── macos.rs                    ← MacosConfig struct
│       │   │   ├── windows.rs                  ← WindowsConfig struct
│       │   │   └── linux.rs                    ← LinuxConfig struct
│       │   ├── plugin.rs                       ← tauri::plugin::Builder wiring
│       │   ├── apply.rs                        ← function-style apply() API
│       │   ├── error.rs                        ← Error enum
│       │   └── platform/
│       │       ├── mod.rs                      ← cfg dispatch
│       │       ├── macos.rs                    ← #[cfg(target_os = "macos")]
│       │       ├── windows.rs                  ← #[cfg(target_os = "windows")]
│       │       └── linux.rs                    ← #[cfg(target_os = "linux")]
│       └── tests/
│           └── integration.rs                  ← end-to-end tests via mock_app
├── examples/
│   ├── minimal/                                ← smallest possible Tauri app
│   │   ├── Cargo.toml
│   │   ├── package.json
│   │   ├── tauri.conf.json
│   │   ├── src/                                ← frontend
│   │   │   ├── main.tsx
│   │   │   └── App.tsx
│   │   └── src-tauri/
│   │       ├── Cargo.toml
│   │       └── src/
│   │           └── main.rs
│   └── advanced/                               ← per-platform config, multiple windows
│       └── (similar structure)
├── docs/                                       ← design specification
│   ├── 00-PROJECT-VISION.md
│   ├── 01-TAURI-PLUGIN-CONVENTIONS.md
│   ├── 02-ARCHITECTURE.md                      ← you are here
│   ├── 03-CONFIG-SPEC.md
│   ├── 04-PUBLIC-API.md
│   ├── 05-TESTING-STRATEGY.md
│   ├── 06-ROADMAP.md
│   └── platform-notes/
│       ├── macos.md
│       ├── windows.md
│       └── linux.md
├── .research/                                  ← research artifacts
├── .github/
│   └── workflows/
│       ├── ci.yml                              ← multi-OS matrix: check, test, clippy, fmt, doc
│       └── release.yml                         ← crates.io publication on tag
├── .claude/
│   └── rules/                                  ← project-level Claude rules (optional)
├── CLAUDE.md                                   ← project Claude config
├── README.md
├── CHANGELOG.md
├── LICENSE-MIT
├── LICENSE-APACHE
├── rust-toolchain.toml
└── .gitignore
```

### Why a Cargo Workspace?

We could have a single top-level crate instead of nesting under `crates/`. Workspace is preferred because:

1. **Examples are first-class.** `examples/minimal/` is itself a full Tauri app with its own `src-tauri/Cargo.toml`. Workspace keeps example lockfiles in sync with the main crate automatically.
2. **Future sub-crates.** If we later add `tauri-plugin-window-chrome-macros` (proc macros for config derivation) or split platform implementations into separate crates for users who want lighter builds, the workspace is already structured for it.
3. **CI efficiency.** `cargo test --workspace` runs tests for all members in one command.
4. **Tauri plugins-workspace mirrors this pattern.** Every official plugin at `tauri-apps/plugins-workspace` follows the `crates/<name>/` layout.

---

## Crate Module Hierarchy

```
crates/tauri-plugin-window-chrome/src/
├── lib.rs                     ← re-exports public API, plugin::init()
├── config/
│   ├── mod.rs                 ← Config struct + ConfigBuilder
│   ├── defaults.rs            ← impl Default for Config, MacosConfig, WindowsConfig, LinuxConfig
│   ├── presets.rs             ← Config::main(), Config::overlay(), Config::dialog()
│   ├── macos.rs               ← pub struct MacosConfig { corner_radius, corner_curve, hide_titlebar_buttons, tahoe_safeguard, ... }
│   ├── windows.rs             ← pub struct WindowsConfig { corner_radius, corner_preference, win10_css_fallback_radius, ... }
│   └── linux.rs               ← pub struct LinuxConfig { corner_radius, shadow_margin, box_shadow, border, compositor_fallback, ... }
├── plugin.rs                  ← fn init(config: Config) -> TauriPlugin<R>
├── apply.rs                   ← fn apply(window: &WebviewWindow, config: &Config) -> Result<(), Error>
├── error.rs                   ← enum Error { ... } with thiserror
└── platform/
    ├── mod.rs                 ← pub(crate) fn apply_platform(window, config) — cfg-dispatched
    ├── macos.rs               ← M2+M7+Tahoe safeguard recipe, objc2 FFI
    ├── windows.rs             ← W1 DwmSetWindowAttribute recipe, windows crate FFI
    └── linux.rs               ← L1 invisible GtkHeaderBar + CssProvider recipe, gtk-rs
```

### Responsibility Matrix

| Module | Owns | Depends on | Public? |
|--------|------|------------|---------|
| `lib.rs` | Crate root, re-exports, crate-level rustdoc | all others | Yes |
| `config/mod.rs` | `Config` struct, `ConfigBuilder`, merge semantics | `config/macos`, `config/windows`, `config/linux`, `config/defaults`, `config/presets` | Yes |
| `config/defaults.rs` | Default values for every tunable | none | No (inlined into `config/mod.rs` publicly via `impl Default`) |
| `config/presets.rs` | `main()`, `overlay()`, `dialog()` convenience constructors | `config/mod.rs` | Yes |
| `config/macos.rs` | `MacosConfig` fields + builder methods | `serde` (optional), `schemars` (optional) | Yes |
| `config/windows.rs` | `WindowsConfig` fields + builder methods | same | Yes |
| `config/linux.rs` | `LinuxConfig` fields + builder methods | same | Yes |
| `plugin.rs` | `init()` returning `TauriPlugin<R>`, lifecycle hooks | `apply.rs`, `tauri::plugin::Builder` | Yes |
| `apply.rs` | `apply()` function dispatching to `platform::` | `platform::apply_platform`, `error.rs` | Yes |
| `error.rs` | `Error` enum, `From` conversions | `thiserror` | Yes |
| `platform/mod.rs` | cfg-dispatched `apply_platform()` entry point | `platform::{macos,windows,linux}` | No (crate-private) |
| `platform/macos.rs` | AppKit/objc2 implementation of M2+M7+Tahoe safeguard | `objc2`, `objc2-app-kit`, `objc2-quartz-core`, `config::MacosConfig` | No |
| `platform/windows.rs` | DWM implementation of W1 | `windows` crate, `config::WindowsConfig` | No |
| `platform/linux.rs` | GTK CSD + CssProvider implementation of L1 | `gtk`, `config::LinuxConfig` | No |

**Public API surface** (what consumers can name via `use tauri_plugin_window_chrome::...`):

- `Config`, `ConfigBuilder`
- `MacosConfig`, `MacosConfigBuilder`, `CornerCurve` enum
- `WindowsConfig`, `WindowsConfigBuilder`, `DwmCornerPreference` enum
- `LinuxConfig`, `LinuxConfigBuilder`, `CompositorFallback` enum
- `Error`
- `init(config: Config) -> TauriPlugin<R>` — plugin-style
- `apply(window: &WebviewWindow, config: &Config) -> Result<(), Error>` — function-style

Everything in `platform/` is `pub(crate)` or private. Consumers never import it directly.

---

## Data Flow

### Plugin-Style Registration

```
User code:
    tauri::Builder::default()
        .plugin(tauri_plugin_window_chrome::init())
        .run(...)

Inside plugin::init():
    tauri::plugin::Builder::<R, Option<Config>>::new("tauri-plugin-window-chrome")
        .setup(|app, api| {
            // Merge Rust builder config (if any) with tauri.conf.json config.
            let conf_from_json = api.config().clone().unwrap_or_default();
            app.manage(WindowChrome::new(conf_from_json));
            Ok(())
        })
        .on_window_ready(|window| {
            // on_window_ready fires BEFORE the webview is attached, while the
            // native Window<R> handle is already live. This is the correct
            // moment to manipulate NSWindow / HWND / GtkWindow.
            if let Some(state) = window.app_handle().try_state::<WindowChrome<R>>() {
                if let Err(e) = apply_native_chrome(&window, &state.inner().config) {
                    log::warn!("[window-chrome] apply failed for '{}': {e}", window.label());
                }
            }
        })
        .build()

When the user creates a WebviewWindow:
    Tauri fires `on_window_ready(window)`  ← NOTE: window_ready, not webview_ready
     └→ plugin dispatches to apply_native_chrome(window, &config)
         └→ platform::apply_platform(window, config)
             └→ #[cfg(target_os = "macos")]   platform::macos::apply(window, &config.merged_macos())
             └→ #[cfg(target_os = "windows")] platform::windows::apply(window, &config.merged_windows())
             └→ #[cfg(target_os = "linux")]   platform::linux::apply(window, &config.merged_linux())
```

### Function-Style Direct Call

```
User code (in setup() hook):
    let window = WebviewWindowBuilder::new(...).build()?;
    apply(&window, &Config::main())?;

Inside apply(window, config):
    platform::apply_platform(window, config)?;
    └→ same cfg-dispatched platform call as plugin-style
    Ok(())
```

Both paths ultimately call the same `platform/{macos,windows,linux}.rs` function with the same merged config. The difference is only whether the user wants Tauri to call `apply` automatically for every window (plugin) or explicitly for specific windows (function).

### Config Merge Semantics

```
Config::builder()
    .corner_radius(12.0)                             ← global default for all platforms
    .shadow(true)                                    ← global default for all platforms
    .macos(|m| m
        .corner_radius(10.0)                         ← MacosConfig override
        .corner_curve(CornerCurve::Continuous)       ← MacosConfig-only field
    )
    .build()

Produces:
    Config {
        corner_radius: 12.0,
        shadow: true,
        macos: Some(MacosConfig {
            corner_radius: Some(10.0),
            corner_curve: Some(CornerCurve::Continuous),
            hide_titlebar_buttons: None,              ← inherits MacosConfig::default()
            tahoe_safeguard: None,                    ← inherits MacosConfig::default()
        }),
        windows: None,                                ← inherits global + WindowsConfig::default()
        linux: None,                                  ← inherits global + LinuxConfig::default()
    }

When applying on macOS:
    let merged = config.merged_macos();
    merged.corner_radius == 10.0                     ← MacosConfig override took effect
    merged.shadow        == true                     ← inherited from global
    merged.corner_curve  == CornerCurve::Continuous  ← MacosConfig-only
    merged.hide_titlebar_buttons == true             ← MacosConfig default

When applying on Windows:
    let merged = config.merged_windows();
    merged.corner_radius == 12.0                     ← from global (WindowsConfig had no override)
    merged.shadow        == true                     ← from global
    merged.corner_preference == DwmCornerPreference::Round  ← WindowsConfig default

When applying on Linux:
    let merged = config.merged_linux();
    merged.corner_radius == 12.0                     ← from global
    merged.shadow        == true                     ← from global
    merged.shadow_margin == 16                       ← LinuxConfig default
    ...
```

Merge logic is implemented once in `config/mod.rs` as a method on `Config`:

```rust
impl Config {
    #[cfg(target_os = "macos")]
    pub(crate) fn merged_macos(&self) -> MergedMacosConfig { ... }

    #[cfg(target_os = "windows")]
    pub(crate) fn merged_windows(&self) -> MergedWindowsConfig { ... }

    #[cfg(target_os = "linux")]
    pub(crate) fn merged_linux(&self) -> MergedLinuxConfig { ... }
}
```

Each `Merged*Config` is a fully-resolved struct with no `Option<T>` fields — everything is concrete. Platform modules receive this concrete struct and never need to know about the layering logic. The test harness can unit-test merge semantics by comparing `Config` input to `Merged*Config` output without touching any platform code.

---

## Plugin vs Function API Duality

The crate exposes **both** a Tauri plugin API and a direct function API. Both paths call the same underlying implementation.

### When to Use Plugin Style

- Your app has one primary window style, or you want the same config everywhere.
- You want Tauri to automatically apply chrome to every window the app creates, including dynamically created ones.
- You register one plugin at Tauri builder time and never think about it again.

```rust
tauri::Builder::default()
    .plugin(tauri_plugin_window_chrome::init(Config::main()))
    .run(context)
    .expect("error");
```

### When to Use Function Style

- Your app creates different window types that need different chrome (main window with shadow, notification popups without, tray popovers without).
- You want to call `apply()` at specific moments in your setup flow, not automatically on every window.
- You have conditional logic that decides whether to apply chrome at all.

```rust
tauri::Builder::default()
    .setup(|app| {
        let main = WebviewWindowBuilder::new(app, "main", ...).build()?;
        tauri_plugin_window_chrome::apply(&main, &Config::main())?;

        let popup = WebviewWindowBuilder::new(app, "popup", ...).build()?;
        tauri_plugin_window_chrome::apply(&popup, &Config::overlay())?;

        Ok(())
    })
    .run(context)
    .expect("error");
```

### Can I Use Both?

Yes, though it is unusual. If you register the plugin with `Config::main()` and then explicitly call `apply(&popup, &Config::overlay())` later, the plugin will first apply `main()` config to the popup when it is created, and your explicit `apply()` call will overwrite with `overlay()` config.

This works because `apply()` is idempotent: calling it twice with different configs replaces the first config. For macOS, that means the window's corner radius and style mask get re-set. For Windows, `DwmSetWindowAttribute` is called again with the new preference. For Linux, the `CssProvider` is replaced.

**Caveat**: re-applying on Linux may cause a brief flicker because swapping `CssProvider` triggers a widget redraw. Prefer the function-style for apps that need different configs per window.

---

## Platform Abstraction Strategy

Each platform module exports a single function with the same signature:

```rust
// platform/macos.rs
#[cfg(target_os = "macos")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &crate::config::MergedMacosConfig,
) -> Result<(), crate::error::Error>;

// platform/windows.rs
#[cfg(target_os = "windows")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &crate::config::MergedWindowsConfig,
) -> Result<(), crate::error::Error>;

// platform/linux.rs
#[cfg(target_os = "linux")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &crate::config::MergedLinuxConfig,
) -> Result<(), crate::error::Error>;
```

`platform/mod.rs` contains:

```rust
pub(crate) fn apply_platform(
    window: &tauri::WebviewWindow,
    config: &crate::config::Config,
) -> Result<(), crate::error::Error> {
    #[cfg(target_os = "macos")]
    return macos::apply(window, &config.merged_macos());

    #[cfg(target_os = "windows")]
    return windows::apply(window, &config.merged_windows());

    #[cfg(target_os = "linux")]
    return linux::apply(window, &config.merged_linux());

    #[cfg(not(any(target_os = "macos", target_os = "windows", target_os = "linux")))]
    {
        log::warn!("[window-chrome] unsupported platform, skipping");
        Ok(())
    }
}
```

### Mobile Target Behavior

On Android and iOS, the `#[cfg(not(...))]` branch is selected, and the function becomes a no-op that logs a warning. The crate still compiles and links cleanly on mobile targets so consumers can ship the same codebase on desktop and mobile without target gating in their own Cargo.toml.

Alternatively, we may expose a feature flag `desktop-only` that gates the entire plugin behind `#[cfg(desktop)]` and has compile-time assertions that the consumer is building for a desktop target. This decision is deferred to the conventions research document.

---

## Error Handling

See [`~/claude-config/rules/rust-errors.md`](../../../../.claude/rules/rust-errors.md) for the pattern. In short:

```rust
// crates/tauri-plugin-window-chrome/src/error.rs
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("[window-chrome] failed to obtain native handle for window '{label}': {source}")]
    NativeHandle {
        label: String,
        source: tauri::Error,
    },

    #[error("[window-chrome/macos] objc2 call failed: {message}")]
    MacosObjc { message: String },

    #[error("[window-chrome/macos] content view not available on window '{label}'")]
    MacosContentViewMissing { label: String },

    #[error("[window-chrome/windows] Win32 API call failed: {message}")]
    WindowsWin32 { message: String },

    #[error("[window-chrome/linux] GTK window not available (not running on GTK backend?)")]
    LinuxGtkMissing,

    #[error("[window-chrome/linux] CssProvider load failed: {message}")]
    LinuxCssLoad { message: String },

    #[error("[window-chrome] invalid configuration: {message}")]
    InvalidConfig { message: String },
}
```

**Severity handling:** errors from platform modules are **logged and returned** to the caller. The caller (the plugin's `on_webview_ready` hook in plugin-style, or the user's explicit `apply()` call in function-style) decides what to do:

- Plugin-style: logs the error at `warn!` level and continues. The window is created without chrome. This prevents chrome failure from breaking the entire app.
- Function-style: the error is returned to the user, who decides whether to propagate it or fall back.

`error::Error` also implements `serde::Serialize` via a manual impl (tagged enum) so that if a future version of the plugin exposes commands that surface errors to the frontend, they can be matched by variant from TypeScript. This is future-proofing; the current version has no commands.

---

## Feature Flags

```toml
# crates/tauri-plugin-window-chrome/Cargo.toml
[features]
default = ["serde"]
serde = ["dep:serde"]
schema = ["serde", "dep:schemars"]
```

| Feature | Default? | What it does |
|---------|----------|--------------|
| `serde` | Yes | Adds `#[derive(Serialize, Deserialize)]` to all `Config` structs so users can load chrome config from `tauri.conf.json` or a separate JSON/TOML file. |
| `schema` | No | Adds `schemars::JsonSchema` derive for JSON Schema generation. Useful for IDE autocomplete in `tauri.conf.json`. Requires `serde`. |

No platform-specific feature flags. Platform selection is entirely through `#[cfg(target_os)]`.

---

## Dependency Graph

```
tauri-plugin-window-chrome
├── tauri (required, ^2)
├── log (required)
├── thiserror (required)
├── serde (optional, default feature)
├── schemars (optional, gated by `schema` feature)
│
├─ [target: macOS] ─────────────────────────────────
│  ├── objc2 (required on macOS)
│  ├── objc2-app-kit (required on macOS, feature-gated)
│  ├── objc2-quartz-core (required on macOS, feature-gated)
│  └── objc2-foundation (required on macOS)
│
├─ [target: Windows] ───────────────────────────────
│  └── windows (required on Windows, features ["Win32_Graphics_Dwm", "Win32_Foundation"])
│
└─ [target: Linux] ─────────────────────────────────
   ├── gtk (required on Linux, ^0.18)
   ├── gdk (implicit via gtk)
   └── glib (implicit via gtk)

[build-dependency]
└── tauri-plugin (required, ^2) — build.rs plugin registration
```

All dependencies are **crates.io public**. No git dependencies, no path dependencies in the shipped crate metadata (path dependencies only exist inside this workspace during development of the examples).

---

## Why Not Upstream

The Tauri team has not responded to [tauri/tauri#9287](https://github.com/tauri-apps/tauri/issues/9287) in 2+ years. There is no indication they plan to. We did not forget to ask them — we considered it and concluded it is the wrong path. Reasons:

1. **A generic `set_corner_radius` API would have to silently no-op on ~40% of real configurations.** Windows 10 has no native rounded-corner API. Non-composited X11 has no shadow API. Transparent borderless NSWindows have `invalidateShadow` broken since macOS 10.12. A generic API that works sometimes is worse than a plugin that explicitly documents what works where.

2. **Calendar time.** Historic precedent (tao issue #157 → PR #664): 18 months from request to merge for the much simpler `set_has_shadow` API. A corner+shadow API touching three OS implementations plus wry plus tauri-runtime-wry plus tauri-core plus documentation would take longer.

3. **Design debate.** The design space for this API is large. Is it `set_corner_radius(f64)`? Or `WindowCornerPreference` enum mirroring Win11? Or `ChromeConfig` with fields per OS? The Tauri team would have to pick one. A plugin sidesteps this by letting the author (us) make the call.

4. **App-level flexibility.** A plugin gives us per-window, per-config, per-platform tuning that a generic tao API cannot. We want that flexibility for whispro-desktop (main window vs notification popups vs tray popovers all need different chrome).

5. **Community contribution upside.** A plugin is visible, accessible, and community-maintained. An upstream fix becomes invisible under `Window::set_shadow(true)` and no one knows who wrote it. Visibility matters for credibility and future contributions.

The tradeoff is that users of this plugin have one extra dependency and one extra line in their `setup()`. That is an acceptable cost.

---

## Answers from Conventions Research

Resolved via [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md):

1. **Plugin registration style**: offer **both** `init()` (zero-arg) for plugin-only users and `Builder` struct (fluent config) for advanced users. Pattern from `tauri-plugin-shell`.
2. **Error serialization**: use `thiserror::Error` derive + **manual** `impl serde::Serialize` (tagged enum). Do not use `anyhow`.
3. **Config storage**: wrap in `WindowChrome<R>` struct, stored via `app.manage()`. Accessed in commands and hooks via `app.state::<WindowChrome<R>>()`.
4. **build.rs**: required for every plugin, even with zero commands: `tauri_plugin::Builder::new(&[]).build()`.
5. **awesome-tauri**: submit PR to `tauri-apps/awesome-tauri` adding the crate to the plugins section; no formal review process.
6. **Integration tests**: `tauri::test::mock_app()` exists but has limited `MockRuntime` support for platform-native handles. Use for plugin registration and command smoke tests; visual tests require real OS.
7. **Guest-js package**: **not** needed for v0.1.0 because the plugin has no frontend commands. Rust-only crate. Add later if runtime API is introduced.

Full bootstrap checklist in [`01-TAURI-PLUGIN-CONVENTIONS.md § 15`](01-TAURI-PLUGIN-CONVENTIONS.md#15-checklist-for-tauri-plugin-window-chrome).
