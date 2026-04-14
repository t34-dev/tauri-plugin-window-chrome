# tauri-plugin-window-chrome

> Rounded corners and native drop shadows for borderless Tauri v2 windows, on macOS, Windows, and Linux.

<!-- badges:start -->
<!-- [![Crates.io](https://img.shields.io/crates/v/tauri-plugin-window-chrome.svg)](https://crates.io/crates/tauri-plugin-window-chrome) -->
<!-- [![Documentation](https://docs.rs/tauri-plugin-window-chrome/badge.svg)](https://docs.rs/tauri-plugin-window-chrome) -->
<!-- [![CI](https://github.com/<user>/tauri-plugin-window-chrome/actions/workflows/ci.yml/badge.svg)](https://github.com/<user>/tauri-plugin-window-chrome/actions/workflows/ci.yml) -->
<!-- [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license) -->
<!-- badges:end -->

## The Problem

Tauri v2 applications that use `decorations: false` + `transparent: true` for custom window chrome lose native rounded corners and drop shadows. [Issue tauri/tauri#9287](https://github.com/tauri-apps/tauri/issues/9287) has been open since March 2024 with no official fix. The community workarounds in that thread either rely on private macOS APIs (blocking the Mac App Store), use CSS tricks that can't render shadows outside the window, or break on newer OS versions like macOS Tahoe (26+).

## The Solution

This plugin wires up the correct native APIs on each platform using **only public, documented, App-Store-compliant** mechanisms:

- **macOS**: titled window with visually hidden titlebar + `CALayer.cornerRadius` with `continuous` curve for Apple squircles, plus a Tahoe-safe sublayer safeguard
- **Windows**: leverages tao's existing `MARKER_UNDECORATED_SHADOW` path with a belt-and-suspenders explicit `DwmSetWindowAttribute(DWMWA_WINDOW_CORNER_PREFERENCE)` opt-in
- **Linux**: forces GTK client-side decorations via an invisible titlebar, then injects a `CssProvider` that styles the `window.csd decoration` node with shadow + border-radius + margin

No private APIs. No `_cornerMask` override. No `macOSPrivateApi: true`. No `SetWindowRgn`. No forks of tao/wry/tauri.

## Platform Support

| Platform | Corners | Drop Shadow | Notes |
|----------|---------|-------------|-------|
| macOS 14 Sonoma | Squircle | Native AppKit | Full support |
| macOS 15 Sequoia | Squircle | Native AppKit | Full support |
| macOS 26 Tahoe | Squircle | Native AppKit | Sublayer safeguard enabled |
| Windows 11 | Native DWM | Native DWM | Auto-rounded via tao + explicit opt-in |
| Windows 10 (1803+) | CSS fallback | Native DWM | Win10 has no native rounded corners API |
| Linux GNOME / Mutter | GTK CSS | Native GTK | Works on X11 and Wayland |
| Linux KDE / KWin | GTK CSS | Native GTK | Works on X11 and Wayland |
| Linux Sway / Hyprland | GTK CSS | Client-drawn | Visible when floating, invisible when tiled |
| Linux XFCE (no compositor) | GTK CSS | Not available | Automatic CSS-only fallback |

## Installation

Add to your Tauri app's `src-tauri/Cargo.toml`:

```toml
[dependencies]
tauri-plugin-window-chrome = "0.1"
```

Or, during development, use a path or git dependency:

```toml
[dependencies]
tauri-plugin-window-chrome = { path = "../tauri-plugin-window-chrome/crates/tauri-plugin-window-chrome" }
# or
tauri-plugin-window-chrome = { git = "https://github.com/<user>/tauri-plugin-window-chrome", tag = "v0.1.0" }
```

## Quick Start

### Plugin Style (Recommended for Single-Chrome Apps)

Register the plugin once, and it applies to every window the app creates:

```rust
use tauri_plugin_window_chrome::{Config, CornerCurve};

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_window_chrome::init(
            Config::builder()
                .corner_radius(8.0)
                .shadow(true)
                .macos(|mac| mac.corner_curve(CornerCurve::Continuous))
                .build()
        ))
        .run(tauri::generate_context!())
        .expect("error running Tauri app");
}
```

### Function Style (Recommended for Multi-Chrome Apps)

Apply different configurations to different windows:

```rust
use tauri_plugin_window_chrome::{apply, Config};

tauri::Builder::default()
    .setup(|app| {
        let main_window = tauri::WebviewWindowBuilder::new(
            app, "main", tauri::WebviewUrl::App("index.html".into())
        )
        .decorations(false)
        .transparent(true)
        .shadow(true)
        .build()?;

        apply(&main_window, &Config::main())?;

        let popup = tauri::WebviewWindowBuilder::new(
            app, "popup", tauri::WebviewUrl::App("popup.html".into())
        )
        .decorations(false)
        .transparent(true)
        .shadow(false)
        .build()?;

        apply(&popup, &Config::overlay())?;

        Ok(())
    })
    .run(tauri::generate_context!())
    .expect("error running Tauri app");
```

## Configuration

The plugin exposes a layered configuration system: global defaults at the top level, optional per-platform overrides, and optional per-window profile presets. See [`docs/03-CONFIG-SPEC.md`](docs/03-CONFIG-SPEC.md) for the full specification.

### Preset Profiles

| Preset | Corner Radius | Shadow | Use Case |
|--------|---------------|--------|----------|
| `Config::main()` | 8.0 | On | Primary application window |
| `Config::overlay()` | 8.0 | Off | Notifications, tooltips, tray popovers |
| `Config::dialog()` | 6.0 | On | Modal dialogs, picker windows |
| `Config::default()` | 8.0 | On | Same as `main()` |

### Builder API

```rust
let config = Config::builder()
    .corner_radius(12.0)                    // global default
    .shadow(true)                           // global default
    .macos(|mac| mac
        .corner_radius(10.0)                // overrides global for macOS
        .corner_curve(CornerCurve::Continuous)
        .hide_titlebar_buttons(true)
        .tahoe_safeguard(true)
    )
    .windows(|win| win
        .corner_preference(DwmCornerPreference::Round)
        .win10_css_fallback_radius(6.0)
    )
    .linux(|lin| lin
        .shadow_margin(16)
        .box_shadow("0 12px 32px 2px rgba(0,0,0,0.30)")
        .border("1px solid rgba(0,0,0,0.12)")
        .compositor_fallback(CompositorFallback::CssOnly)
    )
    .build();
```

### Required Frontend CSS

The plugin must be paired with a small amount of CSS in your web UI. Without this, the Wayland GL subsurface and Chromium compositing edge cases will show square corners on top of the native rounded mask.

```css
html, body, #root {
    background: transparent !important;
    margin: 0;
    width: 100%;
    height: 100%;
}

body {
    overflow: hidden;
}

#app-shell {
    overflow: hidden;
    isolation: isolate;  /* Chromium overflow+transform clip fix */
    border-radius: 8px;  /* Match your Config::corner_radius */
    height: 100vh;
}
```

See [`docs/04-PUBLIC-API.md`](docs/04-PUBLIC-API.md) for the full CSS companion spec.

## Required Window Options

Your `WebviewWindowBuilder` (or `tauri.conf.json`) must set:

- `decorations(false)` — required on all platforms for custom chrome
- `transparent(true)` — required on Windows/Linux for the mask to reveal the desktop
- `shadow(true)` — leave this on; tao's MARKER_UNDECORATED_SHADOW path depends on it

For overlay windows (notifications, popovers), use `shadow(false)` and pair with `Config::overlay()`.

## Why Not an Upstream Fix?

The Tauri team has been silent on [#9287](https://github.com/tauri-apps/tauri/issues/9287) for over two years. This is because a generic `set_corner_radius` API in tao would have to silently no-op on approximately 40% of real-world configurations — Windows 10 has no native rounded-corners API, non-composited X11 has no shadows, and transparent borderless macOS windows have been broken for `invalidateShadow` since macOS 10.12 (rdar://27121204). A shared crate-level API that makes those tradeoffs explicit and applies the per-OS winning recipe is strictly better than a one-size-fits-all upstream function.

See [`docs/02-ARCHITECTURE.md`](docs/02-ARCHITECTURE.md) § Why Not Upstream for full reasoning.

## Documentation

- [`docs/00-PROJECT-VISION.md`](docs/00-PROJECT-VISION.md) — goals and non-goals
- [`docs/01-TAURI-PLUGIN-CONVENTIONS.md`](docs/01-TAURI-PLUGIN-CONVENTIONS.md) — researched Tauri v2 plugin best practices
- [`docs/02-ARCHITECTURE.md`](docs/02-ARCHITECTURE.md) — module hierarchy and data flow
- [`docs/03-CONFIG-SPEC.md`](docs/03-CONFIG-SPEC.md) — full layered config spec
- [`docs/04-PUBLIC-API.md`](docs/04-PUBLIC-API.md) — rustdoc-style API reference
- [`docs/05-TESTING-STRATEGY.md`](docs/05-TESTING-STRATEGY.md) — test plan
- [`docs/06-ROADMAP.md`](docs/06-ROADMAP.md) — versioned milestones
- [`docs/platform-notes/`](docs/platform-notes/) — per-OS implementation details

## Examples

- [`examples/minimal`](examples/minimal) — smallest possible Tauri app using the plugin
- [`examples/advanced`](examples/advanced) — per-platform config, multiple window types

## Status

**Pre-release.** API is not yet stable. This README describes the target design; see [`docs/06-ROADMAP.md`](docs/06-ROADMAP.md) for current implementation status.

## Contributing

Contributions welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) (to be added) for guidelines.

## License

Dual-licensed under either of

- Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual-licensed as above, without any additional terms or conditions.

## Acknowledgements

- [tauri-apps/tauri](https://github.com/tauri-apps/tauri), [tauri-apps/wry](https://github.com/tauri-apps/wry), [tauri-apps/tao](https://github.com/tauri-apps/tao) — the upstream stack this plugin augments
- [@gajendraxdev](https://github.com/gajendraxdev) — canonical CSS wrapper pattern from [#9287](https://github.com/tauri-apps/tauri/issues/9287)
- [cloudworxx/tauri-plugin-mac-rounded-corners](https://github.com/cloudworxx/tauri-plugin-mac-rounded-corners) — macOS prior art
- [CapSoftware/Cap](https://github.com/CapSoftware/Cap) — `apply_squircle_corners` reference pattern with `setCornerCurve: continuous`
- [@tw93/Kaku](https://github.com/tw93/Kaku) — macOS Tahoe `NSThemeFrame` sublayer fallback pattern
- [GNOME Adwaita](https://gitlab.gnome.org/GNOME/gtk/-/tree/gtk-3-24/gtk/theme/Adwaita) — GTK3 `decoration` CSS node styling reference
