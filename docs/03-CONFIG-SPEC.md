# 03 — Configuration Specification

> **Status:** Draft. This document specifies the full layered configuration system. It is the source of truth for `crates/tauri-plugin-window-chrome/src/config/`. Any discrepancy between this doc and the implementation is a bug.

## Table of Contents

1. [Design Summary](#design-summary)
2. [Core Types](#core-types)
3. [The `Config` Struct](#the-config-struct)
4. [Platform Config Structs](#platform-config-structs)
5. [Enum Types](#enum-types)
6. [Default Values Reference](#default-values-reference)
7. [Preset Constructors](#preset-constructors)
8. [Builder Pattern](#builder-pattern)
9. [Merge Semantics](#merge-semantics)
10. [Serde Integration](#serde-integration)
11. [JSON Schema](#json-schema)
12. [Validation Rules](#validation-rules)
13. [Examples](#examples)

---

## Design Summary

The configuration system is **layered**:

```
                 ┌─────────────────────┐
Layer 3 (top)    │   Preset            │   Config::main(), Config::overlay(), Config::dialog()
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
Layer 2          │   Builder           │   Config::builder().corner_radius(12.0)...build()
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
Layer 1          │   Direct Struct     │   Config { corner_radius: 12.0, ..Default::default() }
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
Layer 0 (base)   │   Defaults          │   Config::default()
                 └─────────────────────┘
```

Each layer wraps the one below and adds ergonomics. A user can pick **any** layer — presets are most convenient, defaults are most minimal. They all produce the same shape of `Config` at runtime.

At application time, `Config` is **merged** with platform-specific overrides into a concrete `Merged{Macos,Windows,Linux}Config` struct that has no `Option<T>` fields. Platform modules receive only the merged struct and never need to implement merge logic themselves.

---

## Core Types

### `Config` (global)

```rust
/// Root configuration for `tauri-plugin-window-chrome`.
///
/// Contains global defaults and optional per-platform overrides.
/// Obtain via [`Config::default`], [`Config::main`], [`Config::overlay`],
/// [`Config::dialog`], or [`Config::builder`].
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub struct Config {
    /// Global corner radius in logical pixels. Applied to all platforms
    /// unless overridden in a per-platform config.
    ///
    /// Default: `8.0`
    pub corner_radius: f64,

    /// Whether to render a native OS drop shadow around the window.
    /// Applied to all platforms unless overridden in a per-platform config.
    ///
    /// Default: `true`
    pub shadow: bool,

    /// macOS-specific configuration. If `None`, macOS uses the global defaults
    /// with [`MacosConfig::default`] values for macOS-only fields.
    pub macos: Option<MacosConfig>,

    /// Windows-specific configuration. If `None`, Windows uses the global defaults
    /// with [`WindowsConfig::default`] values for Windows-only fields.
    pub windows: Option<WindowsConfig>,

    /// Linux-specific configuration. If `None`, Linux uses the global defaults
    /// with [`LinuxConfig::default`] values for Linux-only fields.
    pub linux: Option<LinuxConfig>,
}
```

---

## Platform Config Structs

Each platform struct has two categories of fields:

- **Overrideable fields** that have a corresponding global field in `Config`. Type is `Option<T>`. If `None`, inherit the global value.
- **Platform-only fields** that have no global equivalent. Type is `T` directly with a sensible default.

### `MacosConfig`

```rust
/// macOS-specific configuration for `tauri-plugin-window-chrome`.
///
/// All fields are optional. Unset fields inherit from [`Config`] global defaults
/// or from [`MacosConfig::default`] for macOS-only fields.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub struct MacosConfig {
    /// Override the global corner radius for macOS only.
    /// If `None`, uses [`Config::corner_radius`].
    pub corner_radius: Option<f64>,

    /// Override the global shadow flag for macOS only.
    /// If `None`, uses [`Config::shadow`].
    pub shadow: Option<bool>,

    /// Corner curve style. `Continuous` produces Apple-style squircles,
    /// `Circular` produces mathematically circular corners.
    ///
    /// Default: [`CornerCurve::Continuous`]
    pub corner_curve: CornerCurve,

    /// Whether to hide the native traffic-light buttons (close, minimize, zoom).
    ///
    /// Default: `true`
    ///
    /// Set to `false` if you want to keep native buttons visible while still
    /// getting custom corners and shadow. Most apps that use this plugin will
    /// want `true` (fully custom chrome).
    pub hide_titlebar_buttons: bool,

    /// Whether to apply the macOS Tahoe (macOS 26+) sublayer safeguard.
    ///
    /// On macOS Tahoe, the NSThemeFrame layer can have transparent corner arcs
    /// if only the root content view layer has `cornerRadius` set. The safeguard
    /// mirrors `cornerRadius` onto all sublayers of the content view layer.
    ///
    /// This is safe to leave enabled on all macOS versions. It is a no-op on
    /// macOS 14-15 because there are no sublayers with opaque arcs.
    ///
    /// Default: `true`
    pub tahoe_safeguard: bool,

    /// Whether the window should be made movable by dragging the background.
    /// When `false`, the consumer must provide explicit drag regions using
    /// `data-tauri-drag-region` in their HTML.
    ///
    /// Default: `false`
    pub movable_by_window_background: bool,
}
```

### `WindowsConfig`

```rust
/// Windows-specific configuration for `tauri-plugin-window-chrome`.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub struct WindowsConfig {
    /// Override the global corner radius for Windows only.
    /// If `None`, uses [`Config::corner_radius`].
    ///
    /// Note: this field is only meaningful for the CSS fallback on Windows 10.
    /// On Windows 11, the actual corner shape is chosen by DWM based on
    /// `corner_preference` and the system's rounded-corner policy — DWM does
    /// not accept a pixel radius value.
    pub corner_radius: Option<f64>,

    /// Override the global shadow flag for Windows only.
    /// If `None`, uses [`Config::shadow`].
    pub shadow: Option<bool>,

    /// DWM window corner preference. Windows 11 only; silent no-op on Windows 10.
    ///
    /// Default: [`DwmCornerPreference::Round`]
    pub corner_preference: DwmCornerPreference,

    /// Corner radius used by the CSS fallback on Windows 10 (which has no
    /// native rounded-corner API). This value is exposed to the frontend via
    /// the `--chrome-radius` CSS variable and applied via `border-radius` on
    /// the outer wrapper.
    ///
    /// Default: `6.0`
    ///
    /// On Windows 11, this value is ignored and DWM draws the corners natively.
    pub win10_css_fallback_radius: f64,

    /// Whether to call `DwmSetWindowAttribute(DWMWA_WINDOW_CORNER_PREFERENCE)`
    /// explicitly. This is a belt-and-suspenders opt-in: tao's current
    /// `MARKER_UNDECORATED_SHADOW` path already satisfies DWM's auto-rounding
    /// heuristic on Windows 11, so this explicit call is often redundant.
    /// However, it is safe to set on edge cases where the heuristic may not
    /// trigger (custom window classes, unusual style flags).
    ///
    /// Default: `true`
    pub explicit_corner_opt_in: bool,
}
```

### `LinuxConfig`

```rust
/// Linux-specific configuration for `tauri-plugin-window-chrome`.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub struct LinuxConfig {
    /// Override the global corner radius for Linux only.
    /// If `None`, uses [`Config::corner_radius`].
    pub corner_radius: Option<f64>,

    /// Override the global shadow flag for Linux only.
    /// If `None`, uses [`Config::shadow`].
    pub shadow: Option<bool>,

    /// Shadow margin in logical pixels around the window. Reserved inside the
    /// GTK window surface for the compositor-drawn or client-drawn shadow.
    /// Larger values give more room for the shadow blur to fade out.
    ///
    /// Default: `16`
    pub shadow_margin: i32,

    /// Raw CSS `box-shadow` value applied to the `window.csd decoration` node.
    /// Must be a valid GTK CSS box-shadow specifier.
    ///
    /// Default: `"0 0 0 1px rgba(0,0,0,0.12), 0 12px 32px 2px rgba(0,0,0,0.30), 0 2px 8px 0 rgba(0,0,0,0.20)"`
    pub box_shadow: String,

    /// Optional raw CSS `border` value applied to the `window.csd decoration` node.
    /// Use this to draw a 1px hairline around the window for extra definition.
    ///
    /// Default: `None`
    pub border: Option<String>,

    /// Behavior on non-composited displays (e.g., XFCE without xfwm4 compositing).
    ///
    /// Default: [`CompositorFallback::CssOnly`]
    pub compositor_fallback: CompositorFallback,

    /// Whether to install an invisible GTK header bar to force GTK into `.csd` mode.
    /// This is the mechanism that enables the whole Linux recipe. Should always be
    /// `true` in production; the only reason to set `false` is for debugging.
    ///
    /// Default: `true`
    pub force_csd_mode: bool,
}
```

---

## Enum Types

### `CornerCurve`

```rust
/// macOS corner curve style. Controls the shape of rounded corners.
///
/// Maps to `CALayer.cornerCurve` property (public API since macOS 13).
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "serde", serde(rename_all = "snake_case"))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub enum CornerCurve {
    /// Circular arc corners. The default in pre-macOS-13 CALayer behavior.
    /// Visually matches most non-Apple operating systems.
    Circular,

    /// Apple-style "squircle" continuous corners. Matches macOS system windows,
    /// iOS icons, and SwiftUI `RoundedRectangle(cornerRadius:style:.continuous)`.
    /// Softer, more organic appearance.
    Continuous,
}
```

### `DwmCornerPreference`

```rust
/// Windows 11 DWM corner preference. Maps to
/// [`DWM_WINDOW_CORNER_PREFERENCE`](https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwm_window_corner_preference)
/// from `dwmapi.h`.
///
/// Silent no-op on Windows 10 (build < 22000).
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "serde", serde(rename_all = "snake_case"))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub enum DwmCornerPreference {
    /// Let DWM decide (uses system policy).
    /// Maps to `DWMWCP_DEFAULT = 0`.
    Default,

    /// Never round corners.
    /// Maps to `DWMWCP_DONOTROUND = 1`.
    DoNotRound,

    /// Round corners with the system radius (typically ~8px).
    /// Maps to `DWMWCP_ROUND = 2`.
    Round,

    /// Round corners with a smaller radius (typically ~4px).
    /// Maps to `DWMWCP_ROUNDSMALL = 3`.
    RoundSmall,
}
```

### `CompositorFallback`

```rust
/// Linux behavior when the display is not composited (e.g., XFCE without xfwm4
/// compositing, or i3 without picom).
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "serde", serde(rename_all = "snake_case"))]
#[cfg_attr(feature = "schema", derive(schemars::JsonSchema))]
pub enum CompositorFallback {
    /// Apply CSS `border-radius` only. No shadow. No invisible margin reserved.
    /// The rounded corners are visible because `transparent: true` reveals the
    /// desktop underneath. The drop shadow is silently skipped.
    CssOnly,

    /// Disable the plugin entirely. The window has square corners and no shadow.
    /// Use this if you prefer uniform visual behavior when compositing is
    /// unavailable rather than mixed chrome.
    Disabled,

    /// Proceed as if the display is composited. Not recommended because the
    /// reserved margin will be opaque black on non-composited displays, which
    /// looks broken. Use only for debugging.
    Strict,
}
```

---

## Default Values Reference

Single source of truth table. All platform modules read values matching this table.

### `Config::default()`

| Field | Default | Rationale |
|-------|---------|-----------|
| `corner_radius` | `8.0` | Matches Windows 11 system radius; visually neutral on macOS and Linux. |
| `shadow` | `true` | Drop shadow is the expected default for a main app window. |
| `macos` | `None` | Use `MacosConfig::default()` when applied. |
| `windows` | `None` | Use `WindowsConfig::default()` when applied. |
| `linux` | `None` | Use `LinuxConfig::default()` when applied. |

### `MacosConfig::default()`

| Field | Default | Rationale |
|-------|---------|-----------|
| `corner_radius` | `None` | Inherit from `Config::corner_radius`. |
| `shadow` | `None` | Inherit from `Config::shadow`. |
| `corner_curve` | `CornerCurve::Continuous` | Apple squircle; matches system window appearance. |
| `hide_titlebar_buttons` | `true` | Plugin assumes fully custom chrome. |
| `tahoe_safeguard` | `true` | Safe on all macOS versions; no-op on pre-Tahoe. |
| `movable_by_window_background` | `false` | Consumer provides explicit drag regions. |

### `WindowsConfig::default()`

| Field | Default | Rationale |
|-------|---------|-----------|
| `corner_radius` | `None` | Inherit from `Config::corner_radius`. |
| `shadow` | `None` | Inherit from `Config::shadow`. |
| `corner_preference` | `DwmCornerPreference::Round` | Best look on Win11; no-op on Win10. |
| `win10_css_fallback_radius` | `6.0` | Slightly smaller than Win11 native radius; compensates for grayscale AA. |
| `explicit_corner_opt_in` | `true` | Belt-and-suspenders, no downside. |

### `LinuxConfig::default()`

| Field | Default | Rationale |
|-------|---------|-----------|
| `corner_radius` | `None` | Inherit from `Config::corner_radius`. |
| `shadow` | `None` | Inherit from `Config::shadow`. |
| `shadow_margin` | `16` | Enough room for a 32px blur radius to fade out cleanly. |
| `box_shadow` | `"0 0 0 1px rgba(0,0,0,0.12), 0 12px 32px 2px rgba(0,0,0,0.30), 0 2px 8px 0 rgba(0,0,0,0.20)"` | Three-layer shadow: 1px hairline + strong ambient + tight contact. Matches GNOME Adwaita aesthetic. |
| `border` | `None` | Most themes look fine without an extra border. Consumers can set `Some("1px solid rgba(0,0,0,0.12)")` if they want. |
| `compositor_fallback` | `CompositorFallback::CssOnly` | Best visual fallback on non-composited displays. |
| `force_csd_mode` | `true` | Required for the recipe to work. |

---

## Preset Constructors

Convenience constructors for common use cases.

```rust
impl Config {
    /// Main application window preset: shadow enabled, 8px radius, Apple squircle on macOS.
    ///
    /// Equivalent to `Config::default()`.
    pub fn main() -> Self {
        Self::default()
    }

    /// Overlay window preset: no shadow, 8px radius. Suitable for notification
    /// popups, tray popovers, tooltips, and floating utility windows where a
    /// drop shadow would look out of place (e.g., stacked notifications).
    pub fn overlay() -> Self {
        Self {
            shadow: false,
            ..Self::default()
        }
    }

    /// Dialog window preset: shadow enabled, 6px radius. Slightly smaller radius
    /// than main window for visual hierarchy (dialogs look "tighter").
    pub fn dialog() -> Self {
        Self {
            corner_radius: 6.0,
            ..Self::default()
        }
    }
}
```

---

## Builder Pattern

### Top-Level Builder

```rust
impl Config {
    pub fn builder() -> ConfigBuilder {
        ConfigBuilder::new()
    }
}

pub struct ConfigBuilder {
    config: Config,
}

impl ConfigBuilder {
    pub fn new() -> Self {
        Self { config: Config::default() }
    }

    pub fn corner_radius(mut self, value: f64) -> Self {
        self.config.corner_radius = value;
        self
    }

    pub fn shadow(mut self, value: bool) -> Self {
        self.config.shadow = value;
        self
    }

    pub fn macos<F>(mut self, f: F) -> Self
    where
        F: FnOnce(MacosConfigBuilder) -> MacosConfigBuilder,
    {
        let builder = MacosConfigBuilder::new();
        let built = f(builder).build();
        self.config.macos = Some(built);
        self
    }

    pub fn windows<F>(mut self, f: F) -> Self
    where
        F: FnOnce(WindowsConfigBuilder) -> WindowsConfigBuilder,
    {
        let builder = WindowsConfigBuilder::new();
        let built = f(builder).build();
        self.config.windows = Some(built);
        self
    }

    pub fn linux<F>(mut self, f: F) -> Self
    where
        F: FnOnce(LinuxConfigBuilder) -> LinuxConfigBuilder,
    {
        let builder = LinuxConfigBuilder::new();
        let built = f(builder).build();
        self.config.linux = Some(built);
        self
    }

    pub fn build(self) -> Config {
        self.config
    }
}

impl Default for ConfigBuilder {
    fn default() -> Self {
        Self::new()
    }
}
```

### Platform Sub-Builders

Each platform config has a matching builder. Skeleton for `MacosConfigBuilder`:

```rust
pub struct MacosConfigBuilder {
    config: MacosConfig,
}

impl MacosConfigBuilder {
    pub fn new() -> Self {
        Self { config: MacosConfig::default() }
    }

    pub fn corner_radius(mut self, value: f64) -> Self {
        self.config.corner_radius = Some(value);
        self
    }

    pub fn shadow(mut self, value: bool) -> Self {
        self.config.shadow = Some(value);
        self
    }

    pub fn corner_curve(mut self, value: CornerCurve) -> Self {
        self.config.corner_curve = value;
        self
    }

    pub fn hide_titlebar_buttons(mut self, value: bool) -> Self {
        self.config.hide_titlebar_buttons = value;
        self
    }

    pub fn tahoe_safeguard(mut self, value: bool) -> Self {
        self.config.tahoe_safeguard = value;
        self
    }

    pub fn movable_by_window_background(mut self, value: bool) -> Self {
        self.config.movable_by_window_background = value;
        self
    }

    pub fn build(self) -> MacosConfig {
        self.config
    }
}
```

`WindowsConfigBuilder` and `LinuxConfigBuilder` follow the same pattern — one `pub fn <field>()` method per field, `build()` returns the struct.

### Why Closures Instead of Nested Builder Chains?

We use `fn macos<F>(self, f: F)` accepting a closure that takes and returns a builder, rather than exposing `fn macos(self) -> MacosConfigBuilder` and requiring the user to return to the top-level builder via `.end()`. The closure pattern:

- Reads more naturally: `.macos(|m| m.corner_radius(10.0))` vs `.macos().corner_radius(10.0).end()`.
- Eliminates the `.end()` boilerplate that is easy to forget.
- Makes it impossible to "leak" a platform builder into scope where it does not belong.
- Matches the Rust ecosystem idiom (used by `serde_json`, `clap`, `tracing`, etc.).

---

## Merge Semantics

Before passing to a platform module, `Config` is merged into a concrete `Merged{Macos,Windows,Linux}Config` with no `Option<T>` fields.

```rust
/// Merged macOS config — every field is concrete.
#[derive(Debug, Clone)]
pub(crate) struct MergedMacosConfig {
    pub corner_radius: f64,
    pub shadow: bool,
    pub corner_curve: CornerCurve,
    pub hide_titlebar_buttons: bool,
    pub tahoe_safeguard: bool,
    pub movable_by_window_background: bool,
}

impl Config {
    #[cfg(target_os = "macos")]
    pub(crate) fn merged_macos(&self) -> MergedMacosConfig {
        let mac = self.macos.clone().unwrap_or_default();
        MergedMacosConfig {
            corner_radius: mac.corner_radius.unwrap_or(self.corner_radius),
            shadow:        mac.shadow.unwrap_or(self.shadow),
            corner_curve:  mac.corner_curve,
            hide_titlebar_buttons: mac.hide_titlebar_buttons,
            tahoe_safeguard: mac.tahoe_safeguard,
            movable_by_window_background: mac.movable_by_window_background,
        }
    }
}
```

Merge rule:

1. **Start with `MacosConfig::default()` if `self.macos` is `None`.**
2. **For each overrideable field** (types `Option<T>`), use `Some(value)` from the platform config if present, otherwise fall back to the global `Config` field.
3. **For each platform-only field** (types `T`), use the value from the platform config struct (which is already populated from `MacosConfig::default()` if not overridden).

Identical pattern for `merged_windows()` and `merged_linux()`.

The merge function is `#[cfg(target_os = "...")]`-gated because only the current OS's merge is compiled. This prevents Windows code from ever being able to produce a `MergedMacosConfig`, which is desirable.

### Unit Testing Merge Logic

Merge is pure and stateless, so it is trivially unit-testable:

```rust
#[test]
fn merge_macos_uses_global_when_override_absent() {
    let config = Config {
        corner_radius: 12.0,
        shadow: true,
        macos: None,
        windows: None,
        linux: None,
    };
    let merged = config.merged_macos();
    assert_eq!(merged.corner_radius, 12.0);
    assert_eq!(merged.shadow, true);
    assert_eq!(merged.corner_curve, CornerCurve::Continuous);
}

#[test]
fn merge_macos_override_wins_over_global() {
    let config = Config::builder()
        .corner_radius(12.0)
        .macos(|m| m.corner_radius(10.0))
        .build();
    let merged = config.merged_macos();
    assert_eq!(merged.corner_radius, 10.0);
}
```

---

## Serde Integration

Gated by the `serde` feature (enabled by default). When enabled, all config structs derive `Serialize` and `Deserialize`. This allows consumers to:

1. **Load config from `tauri.conf.json`** under a custom `plugins.windowChrome` section.
2. **Round-trip config** to a file and back without data loss.
3. **Serialize for IPC** if a future version exposes commands that accept config updates.

### Field Naming

All serde derives use `rename_all = "camelCase"` to match the Tauri ecosystem convention (Tauri itself uses camelCase in `tauri.conf.json`):

```rust
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "serde", serde(rename_all = "camelCase"))]
pub struct Config {
    pub corner_radius: f64,     // serialized as "cornerRadius"
    pub shadow: bool,
    pub macos: Option<MacosConfig>,
    pub windows: Option<WindowsConfig>,
    pub linux: Option<LinuxConfig>,
}
```

### Deserialization Example (`tauri.conf.json`)

```json
{
  "plugins": {
    "windowChrome": {
      "cornerRadius": 12,
      "shadow": true,
      "macos": {
        "cornerRadius": 10,
        "cornerCurve": "continuous",
        "tahoeSafeguard": true
      },
      "windows": {
        "cornerPreference": "round",
        "win10CssFallbackRadius": 6
      },
      "linux": {
        "shadowMargin": 16,
        "boxShadow": "0 12px 32px rgba(0,0,0,0.3)"
      }
    }
  }
}
```

### Field Omission Behavior

`Option<T>` fields are skipped on serialization if `None`:

```rust
#[cfg_attr(feature = "serde", serde(skip_serializing_if = "Option::is_none"))]
pub macos: Option<MacosConfig>,
```

On deserialization, missing fields use `#[serde(default)]` to fall back to defaults:

```rust
#[cfg_attr(feature = "serde", serde(default))]
pub corner_radius: f64,
```

This means a user can ship a minimal config like `{ "cornerRadius": 12 }` and everything else uses defaults.

---

## JSON Schema

Gated by the `schema` feature (not in default features; opt-in). When enabled, the plugin derives `schemars::JsonSchema` on all config types, and exposes a function:

```rust
#[cfg(feature = "schema")]
pub fn config_json_schema() -> schemars::schema::RootSchema {
    schemars::schema_for!(Config)
}
```

Consumers can call this at build time to generate a schema file for IDE autocomplete in `tauri.conf.json`. This matches the pattern used by `tauri-plugin-updater` and several other official plugins.

Example use in a consumer's `build.rs`:

```rust
fn main() {
    #[cfg(feature = "schema")]
    {
        let schema = tauri_plugin_window_chrome::config_json_schema();
        let json = serde_json::to_string_pretty(&schema).unwrap();
        std::fs::write("chrome-config.schema.json", json).unwrap();
    }
}
```

---

## Validation Rules

At `Config::build()` time, the builder should validate:

- `corner_radius` is in the range `[0.0, 64.0]`. Values outside this range are clamped with a `log::warn!`.
- `box_shadow` on Linux is a non-empty string (we cannot validate CSS syntax without a parser; we trust the caller).
- `shadow_margin` on Linux is in `[0, 64]`. Negative or very large values are clamped.

Validation is non-fatal. Invalid values are corrected with a warning log rather than an error return — the plugin should never fail to apply chrome just because the user supplied a silly number.

```rust
fn clamp_corner_radius(value: f64) -> f64 {
    if value.is_nan() || value < 0.0 {
        log::warn!("[window-chrome] corner_radius {value} is invalid, using 0.0");
        0.0
    } else if value > 64.0 {
        log::warn!("[window-chrome] corner_radius {value} is too large, clamping to 64.0");
        64.0
    } else {
        value
    }
}
```

---

## Examples

### Example 1: Zero-config

```rust
use tauri_plugin_window_chrome::Config;

let config = Config::default();
// corner_radius: 8.0
// shadow: true
// macos: None (defaults applied when merged)
// windows: None
// linux: None
```

### Example 2: Single global override

```rust
use tauri_plugin_window_chrome::Config;

let config = Config::builder()
    .corner_radius(12.0)
    .build();
// All platforms use 12.0 corner radius; everything else is default.
```

### Example 3: Per-platform override

```rust
use tauri_plugin_window_chrome::{Config, CornerCurve, DwmCornerPreference};

let config = Config::builder()
    .corner_radius(12.0)
    .shadow(true)
    .macos(|m| m
        .corner_radius(10.0)
        .corner_curve(CornerCurve::Continuous)
    )
    .windows(|w| w
        .corner_preference(DwmCornerPreference::Round)
    )
    .linux(|l| l
        .shadow_margin(20)
        .box_shadow("0 16px 40px rgba(0,0,0,0.35)")
    )
    .build();
// macOS: 10.0 radius, continuous curve, all other macOS defaults
// Windows: 12.0 radius (from global), Round corner preference
// Linux: 12.0 radius (from global), 20px shadow margin, custom box-shadow
```

### Example 4: Preset + adjustment

```rust
use tauri_plugin_window_chrome::Config;

let mut config = Config::overlay();     // shadow disabled, 8.0 radius
config.corner_radius = 6.0;              // tighten radius for overlay
// Or via builder chain:
let config = Config::builder()
    .corner_radius(6.0)
    .shadow(false)
    .build();
```

### Example 5: Load from `tauri.conf.json`

With the `serde` feature enabled and a `tauri.conf.json` containing:

```json
{
  "plugins": {
    "windowChrome": { "cornerRadius": 12, "shadow": true }
  }
}
```

The plugin automatically deserializes this section in `init()` if passed. The exact mechanism depends on the Tauri plugin conventions, to be resolved in [`01-TAURI-PLUGIN-CONVENTIONS.md`](01-TAURI-PLUGIN-CONVENTIONS.md).

### Example 6: Maximum customization

```rust
use tauri_plugin_window_chrome::{
    Config, CornerCurve, DwmCornerPreference, CompositorFallback,
};

let config = Config::builder()
    .corner_radius(12.0)
    .shadow(true)
    .macos(|m| m
        .corner_radius(10.0)
        .shadow(true)
        .corner_curve(CornerCurve::Continuous)
        .hide_titlebar_buttons(true)
        .tahoe_safeguard(true)
        .movable_by_window_background(false)
    )
    .windows(|w| w
        .corner_radius(12.0)
        .shadow(true)
        .corner_preference(DwmCornerPreference::Round)
        .win10_css_fallback_radius(6.0)
        .explicit_corner_opt_in(true)
    )
    .linux(|l| l
        .corner_radius(14.0)
        .shadow(true)
        .shadow_margin(20)
        .box_shadow("0 0 0 1px rgba(0,0,0,0.12), 0 16px 40px rgba(0,0,0,0.35)")
        .border("1px solid rgba(255,255,255,0.08)")
        .compositor_fallback(CompositorFallback::CssOnly)
        .force_csd_mode(true)
    )
    .build();
```

---

## Appendix: Open Questions

1. Should `LinuxConfig::box_shadow` accept a typed struct (multi-layer shadow builder) instead of a raw CSS string? Raw string is more flexible but less type-safe. Decision deferred to first implementation.
2. Should `Config` have a top-level `border_radius` alias for `corner_radius`? (Some ecosystems prefer `border_radius`.) Decision: no; stick with `corner_radius` for consistency with `CALayer.cornerRadius` and `DWMWA_WINDOW_CORNER_PREFERENCE` naming.
3. Should we add `app_bundle_hint` or similar for macOS app bundle metadata? Decision: no; out of scope.
4. Future extension point: per-window config. Currently, config is global (plugin-style) or passed directly (function-style). If users need "per-window-label config" (e.g., "always apply overlay config to windows with label starting with `popup-`"), we can add a `Vec<(LabelPattern, Config)>` mapping in a future minor version without breaking the default path.
