# 04 — Public API Reference

> **Status:** Draft, partially reconciled against [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md).
>
> **Reconciled with conventions (2026-04-14):**
> - `init<R>()` takes **no arguments** and returns `TauriPlugin<R, Option<Config>>`. Config is loaded from `tauri.conf.json` via `api.config()`.
> - A separate `Builder<R>` struct provides the Rust-side fluent API. Users choose `init()` (config from JSON) OR `Builder::new().corner_radius(…).build()` (config from Rust).
> - A `WindowChrome<R>` struct is the state holder, stored via `app.manage()` inside the plugin's `setup` hook.
> - A `WindowChromeExt<R>` trait is implemented for `Manager<R>` so consumers can call `app.window_chrome().apply(&window, opts)` from anywhere with access to an `AppHandle` (pattern from `tauri-plugin-positioner`).
> - The `apply` function is kept as a convenience standalone function, but the canonical path is via the `WindowChromeExt` trait.
> - Hook: `on_window_ready` (not `on_webview_ready`).

## Table of Contents

1. [Crate Root](#crate-root)
2. [Top-Level Functions](#top-level-functions)
3. [The `Config` Type](#the-config-type)
4. [Platform Config Types](#platform-config-types)
5. [Enum Types](#enum-types)
6. [Error Type](#error-type)
7. [Re-exports](#re-exports)
8. [Feature Flags](#feature-flags)
9. [What Is Not Public](#what-is-not-public)

---

## Crate Root

```rust
// lib.rs
#![cfg(not(any(target_os = "android", target_os = "ios")))]
//! # tauri-plugin-window-chrome
//!
//! Rounded corners and native drop shadows for borderless Tauri v2 windows.
//!
//! See the [README](https://github.com/<user>/tauri-plugin-window-chrome/blob/main/README.md)
//! for installation and the [docs/](https://github.com/<user>/tauri-plugin-window-chrome/tree/main/docs)
//! directory for the full design specification.
//!
//! ## Quick Start
//!
//! Plugin style — zero-arg `init()`, config from `tauri.conf.json`:
//!
//! ```no_run
//! tauri::Builder::default()
//!     .plugin(tauri_plugin_window_chrome::init())
//!     .run(tauri::generate_context!())
//!     .expect("error running app");
//! ```
//!
//! Plugin style — `Builder` with Rust config:
//!
//! ```no_run
//! use tauri_plugin_window_chrome::{Builder, CornerCurve};
//!
//! tauri::Builder::default()
//!     .plugin(
//!         Builder::new()
//!             .corner_radius(8.0)
//!             .macos(|m| m.corner_curve(CornerCurve::Continuous))
//!             .build()
//!     )
//!     .run(tauri::generate_context!())
//!     .expect("error running app");
//! ```
//!
//! Function style — apply per window:
//!
//! ```no_run
//! use tauri_plugin_window_chrome::{apply, Config};
//!
//! tauri::Builder::default()
//!     .setup(|app| {
//!         let window = tauri::WebviewWindowBuilder::new(
//!             app, "main", tauri::WebviewUrl::App("index.html".into())
//!         )
//!         .decorations(false)
//!         .transparent(true)
//!         .shadow(true)
//!         .build()?;
//!
//!         apply(&window, &Config::main())?;
//!         Ok(())
//!     })
//!     .run(tauri::generate_context!())
//!     .expect("error running app");
//! ```

pub use config::{Config, ConfigBuilder};
pub use config::{MacosConfig, MacosConfigBuilder};
pub use config::{WindowsConfig, WindowsConfigBuilder};
pub use config::{LinuxConfig, LinuxConfigBuilder};
pub use config::{CornerCurve, DwmCornerPreference, CompositorFallback};
pub use error::Error;

pub use apply::apply;
pub use plugin::init;

#[cfg(feature = "schema")]
pub use config::config_json_schema;

mod config;
mod plugin;
mod apply;
mod error;
mod platform;
```

---

## Top-Level Functions

### `init`

```rust
/// Create a Tauri plugin that applies `tauri-plugin-window-chrome` configuration
/// to every window when it becomes ready.
///
/// This zero-argument `init()` loads configuration from `tauri.conf.json`
/// under the `plugins.windowChrome` key. If no configuration is present,
/// [`Config::default`] is used.
///
/// For Rust-side configuration, use [`Builder`] instead.
///
/// # Example (config from tauri.conf.json)
///
/// ```no_run
/// tauri::Builder::default()
///     .plugin(tauri_plugin_window_chrome::init())
///     .run(tauri::generate_context!())
///     .expect("error running app");
/// ```
///
/// ```json
/// {
///   "plugins": {
///     "windowChrome": { "cornerRadius": 12, "shadow": true }
///   }
/// }
/// ```
///
/// # Error behavior
///
/// Errors from chrome application are logged via [`log::warn!`] but do not
/// prevent window creation. If chrome cannot be applied, the window is still
/// created and shown without chrome.
///
/// # Thread safety
///
/// Safe to call from any thread. Plugin hooks execute on the Tauri main thread.
pub fn init<R: tauri::Runtime>() -> tauri::plugin::TauriPlugin<R, Option<Config>>;
```

### `Builder`

```rust
/// Fluent builder for constructing a Tauri plugin with Rust-side configuration.
///
/// Use [`Builder`] when you want to specify config in Rust code (more flexible,
/// type-safe, supports per-platform overrides via closures). Use [`init`] when
/// you want to load config from `tauri.conf.json`.
///
/// # Example
///
/// ```no_run
/// use tauri_plugin_window_chrome::{Builder, CornerCurve};
///
/// let plugin = Builder::new()
///     .corner_radius(12.0)
///     .shadow(true)
///     .macos(|m| m.corner_curve(CornerCurve::Continuous))
///     .build();
///
/// tauri::Builder::default()
///     .plugin(plugin)
///     .run(tauri::generate_context!())
///     .expect("error running app");
/// ```
pub struct Builder<R: tauri::Runtime> { /* private */ }

impl<R: tauri::Runtime> Builder<R> {
    pub fn new() -> Self;
    pub fn corner_radius(self, value: f64) -> Self;
    pub fn shadow(self, value: bool) -> Self;
    pub fn macos<F>(self, f: F) -> Self
    where
        F: FnOnce(MacosConfigBuilder) -> MacosConfigBuilder;
    pub fn windows<F>(self, f: F) -> Self
    where
        F: FnOnce(WindowsConfigBuilder) -> WindowsConfigBuilder;
    pub fn linux<F>(self, f: F) -> Self
    where
        F: FnOnce(LinuxConfigBuilder) -> LinuxConfigBuilder;
    pub fn build(self) -> tauri::plugin::TauriPlugin<R, Option<Config>>;
}
```

### `WindowChromeExt` Trait

```rust
/// Extension trait on [`tauri::Manager`] for accessing the plugin's state
/// and applying chrome from any context that has access to an `AppHandle`.
///
/// This follows the pattern established by `tauri-plugin-positioner` and
/// `tauri-plugin-shell`.
///
/// # Example
///
/// ```no_run
/// use tauri_plugin_window_chrome::{WindowChromeExt, Config};
///
/// tauri::Builder::default()
///     .plugin(tauri_plugin_window_chrome::init())
///     .setup(|app| {
///         let window = app.get_webview_window("main").unwrap();
///         app.window_chrome().apply(&window, &Config::main())?;
///         Ok(())
///     })
///     .run(tauri::generate_context!())
///     .expect("error running app");
/// ```
pub trait WindowChromeExt<R: tauri::Runtime> {
    /// Get a reference to the plugin's state holder.
    fn window_chrome(&self) -> &WindowChrome<R>;
}

impl<R: tauri::Runtime, T: tauri::Manager<R>> WindowChromeExt<R> for T {
    fn window_chrome(&self) -> &WindowChrome<R>;
}
```

### `WindowChrome<R>` State Holder

```rust
/// Plugin state holder. Provides the `apply` method and tracks per-window
/// configuration.
///
/// Obtained via the [`WindowChromeExt`] trait; not constructed by users
/// directly.
pub struct WindowChrome<R: tauri::Runtime> { /* private */ }

impl<R: tauri::Runtime> WindowChrome<R> {
    /// Apply the given chrome config to the specified window. Idempotent.
    pub fn apply(&self, window: &tauri::WebviewWindow<R>, config: &Config) -> Result<(), Error>;

    /// Get the config that was last applied to a window by label.
    pub fn get_config(&self, label: &str) -> Option<Config>;
}
```

### `apply` (standalone convenience)

```rust
/// Apply chrome configuration to a specific [`WebviewWindow`](tauri::WebviewWindow)
/// without requiring the plugin to be registered.
///
/// This is a standalone convenience wrapper; the canonical path is to register
/// the plugin via [`init`] or [`Builder`] and rely on automatic `on_window_ready`
/// hooks, or to use [`WindowChromeExt::window_chrome()`] for explicit calls from
/// app code.
///
/// Call this from your Tauri `setup()` hook after building the window, or any
/// time after the window is ready.
///
/// This function is **idempotent**: calling it multiple times with the same
/// configuration has no additional effect; calling it with a different
/// configuration replaces the previous chrome.
///
/// # Example
///
/// ```no_run
/// use tauri_plugin_window_chrome::{apply, Config};
///
/// tauri::Builder::default()
///     .setup(|app| {
///         let main = tauri::WebviewWindowBuilder::new(
///             app, "main", tauri::WebviewUrl::App("index.html".into())
///         )
///         .decorations(false)
///         .transparent(true)
///         .shadow(true)
///         .build()?;
///         apply(&main, &Config::main())?;
///
///         let popup = tauri::WebviewWindowBuilder::new(
///             app, "popup", tauri::WebviewUrl::App("popup.html".into())
///         )
///         .decorations(false)
///         .transparent(true)
///         .shadow(false)
///         .build()?;
///         apply(&popup, &Config::overlay())?;
///
///         Ok(())
///     })
///     .run(tauri::generate_context!())
///     .expect("error running app");
/// ```
///
/// # Errors
///
/// Returns [`Error::NativeHandle`] if the platform's native window handle
/// cannot be obtained. Returns a platform-specific error variant if the
/// underlying OS API call fails.
///
/// # Platform behavior
///
/// - **macOS**: adjusts `NSWindowStyleMask`, hides the native title bar and
///   its standard buttons, sets `CALayer.cornerRadius` and `cornerCurve` on
///   the content view layer.
/// - **Windows**: relies on tao's existing `MARKER_UNDECORATED_SHADOW` path
///   for native drop shadow, and calls `DwmSetWindowAttribute` with
///   `DWMWA_WINDOW_CORNER_PREFERENCE` on Windows 11 for explicit opt-in.
/// - **Linux**: installs an invisible `GtkHeaderBar` to force GTK into
///   client-side decoration mode, then loads a `CssProvider` targeting the
///   `window.csd decoration` node with `border-radius`, `box-shadow`, and
///   `margin`. Falls back to CSS-only on non-composited displays.
///
/// - **Other platforms** (Android, iOS, unknown Unix): returns `Ok(())`
///   after logging a warning. No chrome is applied.
pub fn apply(
    window: &tauri::WebviewWindow,
    config: &Config,
) -> Result<(), Error>;
```

---

## The `Config` Type

Full specification in [`03-CONFIG-SPEC.md`](03-CONFIG-SPEC.md). Summary here.

```rust
/// Root configuration for the plugin.
#[derive(Debug, Clone)]
pub struct Config {
    pub corner_radius: f64,
    pub shadow: bool,
    pub macos: Option<MacosConfig>,
    pub windows: Option<WindowsConfig>,
    pub linux: Option<LinuxConfig>,
}

impl Config {
    /// Main application window preset (shadow on, 8px radius).
    pub fn main() -> Self;

    /// Overlay window preset (shadow off, 8px radius). For notifications,
    /// popovers, tooltips, floating utility windows.
    pub fn overlay() -> Self;

    /// Dialog window preset (shadow on, 6px radius). For modals and pickers.
    pub fn dialog() -> Self;

    /// Create a builder with default values.
    pub fn builder() -> ConfigBuilder;
}

impl Default for Config {
    fn default() -> Self;  // Equivalent to Config::main()
}
```

```rust
/// Builder for [`Config`].
pub struct ConfigBuilder { /* private */ }

impl ConfigBuilder {
    pub fn new() -> Self;
    pub fn corner_radius(self, value: f64) -> Self;
    pub fn shadow(self, value: bool) -> Self;

    /// Configure macOS-specific overrides. The closure receives a
    /// [`MacosConfigBuilder`] and should return it (potentially after
    /// calling builder methods on it).
    pub fn macos<F>(self, f: F) -> Self
    where
        F: FnOnce(MacosConfigBuilder) -> MacosConfigBuilder;

    pub fn windows<F>(self, f: F) -> Self
    where
        F: FnOnce(WindowsConfigBuilder) -> WindowsConfigBuilder;

    pub fn linux<F>(self, f: F) -> Self
    where
        F: FnOnce(LinuxConfigBuilder) -> LinuxConfigBuilder;

    pub fn build(self) -> Config;
}

impl Default for ConfigBuilder {
    fn default() -> Self;
}
```

---

## Platform Config Types

### `MacosConfig`

```rust
#[derive(Debug, Clone)]
pub struct MacosConfig {
    pub corner_radius: Option<f64>,
    pub shadow: Option<bool>,
    pub corner_curve: CornerCurve,
    pub hide_titlebar_buttons: bool,
    pub tahoe_safeguard: bool,
    pub movable_by_window_background: bool,
}

impl MacosConfig {
    pub fn builder() -> MacosConfigBuilder;
}

impl Default for MacosConfig {
    fn default() -> Self;
}
```

```rust
pub struct MacosConfigBuilder { /* private */ }

impl MacosConfigBuilder {
    pub fn new() -> Self;
    pub fn corner_radius(self, value: f64) -> Self;
    pub fn shadow(self, value: bool) -> Self;
    pub fn corner_curve(self, value: CornerCurve) -> Self;
    pub fn hide_titlebar_buttons(self, value: bool) -> Self;
    pub fn tahoe_safeguard(self, value: bool) -> Self;
    pub fn movable_by_window_background(self, value: bool) -> Self;
    pub fn build(self) -> MacosConfig;
}
```

### `WindowsConfig`

```rust
#[derive(Debug, Clone)]
pub struct WindowsConfig {
    pub corner_radius: Option<f64>,
    pub shadow: Option<bool>,
    pub corner_preference: DwmCornerPreference,
    pub win10_css_fallback_radius: f64,
    pub explicit_corner_opt_in: bool,
}

impl WindowsConfig {
    pub fn builder() -> WindowsConfigBuilder;
}

impl Default for WindowsConfig {
    fn default() -> Self;
}
```

```rust
pub struct WindowsConfigBuilder { /* private */ }

impl WindowsConfigBuilder {
    pub fn new() -> Self;
    pub fn corner_radius(self, value: f64) -> Self;
    pub fn shadow(self, value: bool) -> Self;
    pub fn corner_preference(self, value: DwmCornerPreference) -> Self;
    pub fn win10_css_fallback_radius(self, value: f64) -> Self;
    pub fn explicit_corner_opt_in(self, value: bool) -> Self;
    pub fn build(self) -> WindowsConfig;
}
```

### `LinuxConfig`

```rust
#[derive(Debug, Clone)]
pub struct LinuxConfig {
    pub corner_radius: Option<f64>,
    pub shadow: Option<bool>,
    pub shadow_margin: i32,
    pub box_shadow: String,
    pub border: Option<String>,
    pub compositor_fallback: CompositorFallback,
    pub force_csd_mode: bool,
}

impl LinuxConfig {
    pub fn builder() -> LinuxConfigBuilder;
}

impl Default for LinuxConfig {
    fn default() -> Self;
}
```

```rust
pub struct LinuxConfigBuilder { /* private */ }

impl LinuxConfigBuilder {
    pub fn new() -> Self;
    pub fn corner_radius(self, value: f64) -> Self;
    pub fn shadow(self, value: bool) -> Self;
    pub fn shadow_margin(self, value: i32) -> Self;
    pub fn box_shadow(self, value: impl Into<String>) -> Self;
    pub fn border(self, value: impl Into<String>) -> Self;
    pub fn compositor_fallback(self, value: CompositorFallback) -> Self;
    pub fn force_csd_mode(self, value: bool) -> Self;
    pub fn build(self) -> LinuxConfig;
}
```

---

## Enum Types

### `CornerCurve`

```rust
/// macOS corner curve style.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CornerCurve {
    /// Circular arc corners (default CALayer behavior).
    Circular,

    /// Apple-style continuous "squircle" corners. Matches system windows and iOS icons.
    /// Maps to `kCACornerCurveContinuous`.
    Continuous,
}
```

### `DwmCornerPreference`

```rust
/// Windows 11 DWM corner preference, corresponding to `DWM_WINDOW_CORNER_PREFERENCE`.
/// Silent no-op on Windows 10.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum DwmCornerPreference {
    /// Let DWM decide (`DWMWCP_DEFAULT`).
    Default,

    /// Never round (`DWMWCP_DONOTROUND`).
    DoNotRound,

    /// Round with the system radius (`DWMWCP_ROUND`, ~8px).
    Round,

    /// Round with a smaller radius (`DWMWCP_ROUNDSMALL`, ~4px).
    RoundSmall,
}
```

### `CompositorFallback`

```rust
/// Linux behavior when the display is not composited.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CompositorFallback {
    /// Apply CSS `border-radius` only; skip shadow. Recommended default.
    CssOnly,

    /// Disable chrome entirely.
    Disabled,

    /// Proceed as if composited (not recommended, produces visual artifacts).
    Strict,
}
```

---

## Error Type

```rust
/// Errors produced by `tauri-plugin-window-chrome`.
#[derive(Debug, thiserror::Error)]
pub enum Error {
    /// The native window handle could not be obtained from the Tauri window.
    /// Usually indicates the window was destroyed or is in an invalid state.
    #[error("[window-chrome] failed to obtain native handle for window '{label}': {source}")]
    NativeHandle {
        label: String,
        source: tauri::Error,
    },

    /// A macOS objc2 call failed.
    #[error("[window-chrome/macos] objc2 call failed: {message}")]
    MacosObjc { message: String },

    /// The macOS content view could not be retrieved from the NSWindow.
    #[error("[window-chrome/macos] content view not available on window '{label}'")]
    MacosContentViewMissing { label: String },

    /// A Win32 API call failed.
    #[error("[window-chrome/windows] Win32 API call failed: {message}")]
    WindowsWin32 { message: String },

    /// The GTK window could not be obtained from the Tauri window.
    /// Usually indicates a non-GTK backend (unexpected on Linux).
    #[error("[window-chrome/linux] GTK window not available")]
    LinuxGtkMissing,

    /// Loading a GTK `CssProvider` failed.
    #[error("[window-chrome/linux] CssProvider load failed: {message}")]
    LinuxCssLoad { message: String },

    /// The supplied configuration contained an invalid value that could not
    /// be corrected by clamping.
    #[error("[window-chrome] invalid configuration: {message}")]
    InvalidConfig { message: String },
}

impl serde::Serialize for Error {
    // Manual impl serializes as tagged enum for frontend IPC compatibility.
    fn serialize<S: serde::Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error>;
}
```

---

## Re-exports

```rust
// Everything the user needs, re-exported at the crate root.
pub use crate::config::{
    Config, ConfigBuilder,
    MacosConfig, MacosConfigBuilder,
    WindowsConfig, WindowsConfigBuilder,
    LinuxConfig, LinuxConfigBuilder,
    CornerCurve, DwmCornerPreference, CompositorFallback,
};
pub use crate::error::Error;
pub use crate::apply::apply;
pub use crate::plugin::init;

#[cfg(feature = "schema")]
pub use crate::config::config_json_schema;
```

Users should be able to write `use tauri_plugin_window_chrome::*;` and get access to the common set: `Config`, `init`, `apply`, and the enum types.

---

## Feature Flags

```toml
[features]
default = ["serde"]
serde = ["dep:serde"]
schema = ["serde", "dep:schemars"]
```

| Feature | Default | Description |
|---------|---------|-------------|
| `serde` | Yes | Derives `Serialize + Deserialize` on all config types |
| `schema` | No | Adds `schemars::JsonSchema` derives and exposes `config_json_schema()` |

The `default` feature list includes `serde` because most consumers will want config loaded from `tauri.conf.json`. Users who want minimal dependencies can disable defaults:

```toml
tauri-plugin-window-chrome = { version = "0.1", default-features = false }
```

---

## What Is Not Public

The following are **crate-private** or private and should never be imported by consumers:

- `platform::macos::apply` — platform-specific implementation
- `platform::windows::apply` — platform-specific implementation
- `platform::linux::apply` — platform-specific implementation
- `config::MergedMacosConfig` — intermediate merge result
- `config::MergedWindowsConfig` — intermediate merge result
- `config::MergedLinuxConfig` — intermediate merge result
- `Config::merged_macos` — merge logic (pub(crate))
- `Config::merged_windows` — merge logic (pub(crate))
- `Config::merged_linux` — merge logic (pub(crate))

Users who need platform-specific behavior should configure it via `Config::macos()`, `Config::windows()`, or `Config::linux()` builder methods — not by reaching into platform modules directly.

---

## API Stability Promise

For `0.x` versions (pre-1.0), breaking changes are allowed at minor version bumps per semver. The API documented here is the v0.1.0 target; it may change based on research findings from [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md).

For `1.0.0` and later, the public API in this document is frozen and follows strict semver:

- **Additive changes** (new fields with defaults, new enum variants with `#[non_exhaustive]`, new functions) are **minor** bumps (`1.x.0`).
- **Breaking changes** (removed items, signature changes, semantics changes) require **major** bumps (`2.0.0`).
- **Bug fixes** that do not change behavior for valid inputs are **patch** bumps (`1.0.x`).

The `Error` enum has `#[non_exhaustive]` from v1.0.0 so new variants can be added without breaking consumers.
