# Platform Notes — Linux

> Implementation recipe, rationale, and testing procedure for the Linux platform module (`crates/tauri-plugin-window-chrome/src/platform/linux.rs`).

## Summary

Linux is the only platform where tao has **no shadow API at all** — `set_shadow` is not merely a no-op on Linux; the function does not exist in tao's Linux platform trait. The winning recipe is to use GTK's own client-side decoration (CSD) machinery by installing an invisible `GtkHeaderBar` as the window's titlebar widget. This causes GTK to switch the window into `.csd` mode, which enables:

1. GTK's `gdk_window_set_shadow_width` machinery, which reserves invisible margin around the window for the shadow.
2. GTK's `_GTK_FRAME_EXTENTS` X11 atom (X11) or `xdg_surface.set_window_geometry` offset (Wayland) to tell the compositor about the invisible margin.
3. The `window.csd decoration` CSS node, which can be styled via a `GtkCssProvider` with `border-radius`, `box-shadow`, and `margin` to produce visible rounded corners and a drop shadow.

This works on GNOME (Mutter) and KDE (KWin) out of the box, both X11 and Wayland. On wlroots-based compositors (Sway, Hyprland, river, Niri), the shadow margin is rendered but the compositor may not clip it — the shadow is visible when the window is floating and invisible when tiled. On non-composited displays (XFCE without xfwm4 compositing, i3 without picom), the plugin falls back to CSS-only rounded corners without a shadow.

## Why Tao Has No Shadow Support on Linux

Confirmed by reading `/tmp/tao/src/platform_impl/linux/window.rs`: the file has 1082 lines and zero occurrences of `shadow`, `corner`, `rounded`, or `border_radius`. There is no `set_shadow` method on the Linux window struct. The platform trait in `src/platform/macos.rs` and `src/platform/windows.rs` define shadow-related extension traits, but `src/platform/linux.rs` does not.

This is because shadows on Linux are **compositor-owned**, not application-owned. There is no standard Linux API for "give this window a drop shadow" because each compositor implements shadows differently (or not at all). The standard pattern is for the application to reserve an invisible margin inside its own surface and draw the shadow into it, and then inform the compositor of the margin size so snapping, positioning, and click-through all work correctly.

GTK provides this mechanism out of the box via client-side decorations, but only when the window is in `.csd` mode. A window created with `gtk_window_set_decorated(FALSE)` alone does **not** enter `.csd` mode — the early return in `get_shadow_width()` (confirmed at `gtkwindow.c:6837-6865` in gtk-3-24 branch) skips the entire shadow reservation machinery.

## The `gtk_window_set_titlebar` Trick

From `gtkwindow.c` in the GTK 3.24 source tree: `gtk_window_set_titlebar(window, custom_widget)` unconditionally calls `gtk_window_enable_csd(window)` at line 4261, which sets `priv->client_decorated = TRUE`, adds the `.csd` style class to the window node, and activates the entire CSD machinery.

The trick is that the custom widget can be an **invisible, zero-size `GtkBox`**. GTK does not care what the titlebar looks like; it only cares that one was explicitly set. Once CSD is active, our CSS targeting `window.csd decoration` takes effect.

```rust
use gtk::prelude::*;

let fake_titlebar = gtk::Box::new(gtk::Orientation::Horizontal, 0);
fake_titlebar.set_size_request(0, 0);
fake_titlebar.set_no_show_all(true);
fake_titlebar.hide();
gtk_window.set_titlebar(Some(&fake_titlebar));
gtk_window.set_decorated(true);  // required for get_shadow_width to proceed
```

Crucially, `set_decorated(true)` is called **after** `set_titlebar` with a custom widget. This combination tells GTK: "yes, I want decorations, but I'm providing my own titlebar (which happens to be invisible)." GTK does not re-add the native title bar because `client_decorated` is already `TRUE`.

## Styling the `decoration` Node

GTK's CSS tree for a `.csd` window looks like:

```
window.background.csd
├── decoration        ← we style this
├── titlebar          ← our invisible GtkBox
└── <content>         ← wry's GtkBox containing WebKitWebView
```

The `decoration` node is an internal GTK subnode that is not a real widget — it exists only in the CSS/styling pipeline. GTK renders background, border, box-shadow, and padding onto this node before rendering any child widgets. This is what we want: a layer to paint the shadow and border-radius behind the content.

Adwaita's own SCSS (from `gtkwindow.c` `gtk-3-24` branch) styles the decoration node like:

```scss
window.csd decoration {
    border-radius: 8px 8px 0 0;                /* top corners only, header rounds them */
    box-shadow: 0 3px 9px 1px rgba(0,0,0,0.5),  /* ambient */
                0 0 0 1px rgba(0,0,0,0.25);     /* border */
    margin: 10px;                               /* reserved shadow margin */
}
```

Our plugin uses a similar pattern but rounds all four corners (not just the top):

```css
window.csd {
    background-color: transparent;
}

window.csd decoration {
    border-radius: 8px;
    box-shadow:
        0 0 0 1px rgba(0, 0, 0, 0.12),         /* 1px hairline border */
        0 12px 32px 2px rgba(0, 0, 0, 0.30),   /* strong ambient */
        0 2px 8px 0 rgba(0, 0, 0, 0.20);       /* tight contact */
    margin: 16px;                               /* shadow blur room */
}

window.csd.maximized decoration,
window.csd.fullscreen decoration,
window.csd.tiled decoration {
    border-radius: 0;
    box-shadow: none;
    margin: 0;
}

window.csd > .titlebar {
    min-height: 0;
    padding: 0;
    margin: 0;
    background: none;
    border: none;
    box-shadow: none;
}
```

The `window.csd.maximized`, `window.csd.fullscreen`, and `window.csd.tiled` selectors remove the rounding and shadow when the window is in those states — standard GTK practice.

The `window.csd > .titlebar` rule zeros out the invisible titlebar's contribution to the layout so it does not take up any space.

## Loading the CSS

```rust
use gtk::{CssProvider, StyleContext, STYLE_PROVIDER_PRIORITY_APPLICATION};

let css = build_css(&config);  // template fill from config values

let provider = CssProvider::new();
provider.load_from_data(css.as_bytes()).map_err(|e| Error::LinuxCssLoad {
    message: e.to_string(),
})?;

let screen = gtk_window.screen().ok_or(Error::LinuxGtkMissing)?;
StyleContext::add_provider_for_screen(
    &screen,
    &provider,
    STYLE_PROVIDER_PRIORITY_APPLICATION,
);
```

`STYLE_PROVIDER_PRIORITY_APPLICATION` is higher than the default user theme but lower than explicit overrides. This means our CSS wins over Adwaita's `decoration` rules but can still be overridden by users who want to customize further.

### CSS Template Generation

```rust
fn build_css(config: &MergedLinuxConfig) -> String {
    let radius = config.corner_radius;
    let margin = config.shadow_margin;
    let shadow = if config.shadow { &config.box_shadow } else { "none" };
    let border_rule = match &config.border {
        Some(b) => format!("border: {};", b),
        None => String::new(),
    };

    format!(
        r#"
window.csd {{
    background-color: transparent;
}}

window.csd decoration {{
    border-radius: {radius}px;
    box-shadow: {shadow};
    margin: {margin}px;
    {border_rule}
}}

window.csd.maximized decoration,
window.csd.fullscreen decoration,
window.csd.tiled decoration {{
    border-radius: 0;
    box-shadow: none;
    margin: 0;
    border: none;
}}

window.csd > .titlebar {{
    min-height: 0;
    padding: 0;
    margin: 0;
    background: none;
    border: none;
    box-shadow: none;
}}
"#
    )
}
```

The template is a pure string transformation — no dynamic values beyond the config fields. Unit-testable by comparing input `MergedLinuxConfig` to expected CSS output.

## Compositor Detection and Fallback

Not all Linux desktops have a running compositor. On non-composited displays, the reserved shadow margin becomes opaque (rendered as the theme background color) instead of transparent, which looks broken. The plugin detects this via `GdkScreen.is_composited()` and branches:

```rust
let is_composited = gtk_window
    .screen()
    .map(|s| s.is_composited())
    .unwrap_or(false);

if !is_composited {
    match config.compositor_fallback {
        CompositorFallback::CssOnly => {
            // Don't install invisible titlebar — would reserve opaque margin.
            // Rely entirely on web-side CSS border-radius + overflow hidden.
            log::debug!("[window-chrome/linux] no compositor, falling back to CSS-only");
            return Ok(());
        }
        CompositorFallback::Disabled => {
            log::debug!("[window-chrome/linux] no compositor, chrome disabled");
            return Ok(());
        }
        CompositorFallback::Strict => {
            log::warn!(
                "[window-chrome/linux] no compositor but config.fallback is Strict; \
                 proceeding anyway, shadow margin may appear opaque"
            );
            // Fall through to the composited path below.
        }
    }
}

// Composited path: install invisible titlebar + CSS.
install_invisible_titlebar(&gtk_window)?;
load_css(&gtk_window, &config)?;
```

## Required Frontend CSS

Even with the GTK-side recipe working perfectly, the web content inside wry's WebKit subsurface must also be masked. Without this, on Wayland, the GL child surface paints its square corners over the rounded parent — a bug documented in Firefox bug 1509931, and confirmed to affect WebKitGTK.

```css
/* index.css */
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
    isolation: isolate;
    border-radius: 8px;  /* should match Config::corner_radius */
    height: 100vh;
}
```

The `overflow: hidden` on `body` is what triggers WebKit to create a clipping stacking context, which on Wayland maps to a compositor layer with a rounded-rectangle texture mask. Without it, GL content on Wayland will bleed outside the rounded GTK parent.

## Compositor Support Matrix

| Compositor | Rounded corners | Drop shadow | Notes |
|------------|-----------------|-------------|-------|
| GNOME Mutter (X11) | Yes | Yes | Full support via `_GTK_FRAME_EXTENTS` |
| GNOME Mutter (Wayland) | Yes | Yes | Full support via `xdg_surface.set_window_geometry` |
| KDE KWin (X11) | Yes | Yes | KWin added `_GTK_FRAME_EXTENTS` support in phabricator D24660 |
| KDE KWin (Wayland) | Yes | Yes | Same `set_window_geometry` mechanism |
| Sway / wlroots (Wayland) | Yes | Yes, floating | Shadow visible when floating, invisible when tiled |
| Hyprland / wlroots (Wayland) | Yes | Yes, floating | Same as Sway |
| river / wlroots (Wayland) | Yes | Varies | Shadow visible when floating |
| Niri (Wayland) | Yes | Varies | Shadow visible when floating |
| XFCE + xfwm4 compositing | Yes | Yes | xfwm4's compositor handles the transparent margin |
| XFCE without compositor | Yes (fallback) | No | CompositorFallback::CssOnly activates |
| i3 + picom | Yes | Varies | Depends on picom config; may double up shadow |
| i3 without picom | Yes (fallback) | No | CompositorFallback::CssOnly activates |
| Enlightenment | Broken | Broken | Known to misinterpret `_GTK_FRAME_EXTENTS` |
| tiling-only WMs (dwm, bspwm) | Yes (fallback) | No | CompositorFallback::CssOnly activates |

"Yes" for rounded corners means the GTK CSS is honored and the corners are visible. "Yes" for drop shadow means the compositor renders the reserved margin transparently, letting the CSS-drawn shadow bleed through.

## What NOT to Do

1. **Do not call `gtk_window_set_titlebar(None)`.** This is what the current whispro-desktop code does — it explicitly removes the titlebar, which disables CSD mode and breaks the entire recipe. Our plugin replaces this with `set_titlebar(Some(invisible_widget))`.

2. **Do not set `window.csd decoration { border: ... }` without also clearing `margin` in the maximized state.** An opaque border on the outer shadow margin will show a thick rectangle around the window when maximized.

3. **Do not use Cairo to draw the shadow manually in `connect_draw`.** GTK already draws the shadow via the `decoration` CSS node. Reimplementing it in Cairo is slower (no GPU acceleration) and duplicates what GTK already does.

4. **Do not try to use libadwaita `AdwWindow`.** libadwaita is GTK4-only. Tao and wry use GTK3 via webkit2gtk 4.x. Switching to GTK4 would require rewriting wry's Linux backend.

5. **Do not use `_KDE_NET_WM_SHADOW`.** It is KDE-only, X11-only, requires manual X11 pixmap lifetime management, and is orthogonal to the plugin's portable approach.

6. **Do not rely on user theme colors.** Our CSS should set explicit colors (`rgba(0,0,0,0.30)` etc.), not inherit from Adwaita or user themes. This way the shadow looks consistent regardless of GTK theme.

## Full Implementation Pseudocode

```rust
#[cfg(target_os = "linux")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &MergedLinuxConfig,
) -> Result<(), Error> {
    use gtk::prelude::*;
    use gtk::{Box as GtkBox, Orientation, CssProvider, StyleContext, STYLE_PROVIDER_PRIORITY_APPLICATION};

    let label = window.label().to_string();

    // 1. Get GTK window.
    let gtk_window = window.gtk_window().map_err(|_| Error::LinuxGtkMissing)?;

    // 2. Detect compositor.
    let is_composited = gtk_window
        .screen()
        .map(|s| s.is_composited())
        .unwrap_or(false);

    if !is_composited {
        match config.compositor_fallback {
            CompositorFallback::CssOnly | CompositorFallback::Disabled => {
                log::debug!("[window-chrome/linux] non-composited, skipping GTK chrome");
                return Ok(());
            }
            CompositorFallback::Strict => {
                log::warn!("[window-chrome/linux] non-composited with Strict fallback, proceeding anyway");
            }
        }
    }

    // 3. Install invisible titlebar to force CSD.
    if config.force_csd_mode {
        let fake_titlebar = GtkBox::new(Orientation::Horizontal, 0);
        fake_titlebar.set_size_request(0, 0);
        fake_titlebar.set_no_show_all(true);
        fake_titlebar.hide();
        gtk_window.set_titlebar(Some(&fake_titlebar));
        gtk_window.set_decorated(true);
    }

    // 4. Build and load CSS.
    let css = build_css(config);
    let provider = CssProvider::new();
    provider.load_from_data(css.as_bytes()).map_err(|e| Error::LinuxCssLoad {
        message: e.to_string(),
    })?;

    let screen = gtk_window.screen().ok_or_else(|| Error::LinuxCssLoad {
        message: "no GDK screen available".into(),
    })?;
    StyleContext::add_provider_for_screen(
        &screen,
        &provider,
        STYLE_PROVIDER_PRIORITY_APPLICATION,
    );

    log::debug!(
        "[window-chrome/linux] applied to '{label}': radius={} margin={} composited={}",
        config.corner_radius, config.shadow_margin, is_composited
    );

    Ok(())
}

fn build_css(config: &MergedLinuxConfig) -> String {
    /* template fill, see section above */
}
```

## Testing on Linux

### Prerequisites

- A Linux distribution with GTK3 and WebKitGTK 4.1 (Fedora 40+, Ubuntu 24.04+, Debian 13+, Arch)
- `libgtk-3-dev`, `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, `librsvg2-dev`
- Rust 1.77+ toolchain
- Node.js + pnpm for frontend

### Build Example

```bash
cd crates/tauri-plugin-window-chrome
cargo build --all-features
cd ../../examples/minimal
pnpm install
pnpm tauri dev
```

### Visual Checklist — GNOME Wayland

1. **Rounded corners** at 8px (default config). Should be visible even when the window is not focused.
2. **Drop shadow** present, soft, extends beyond window bounds. The shadow should extend into the 16px margin around the window.
3. **Snap to edge** (drag window to left/right edge to tile half-screen) should work. The snap animation should not reveal the shadow margin as an opaque rectangle.
4. **Maximize** removes corners and shadow (`.maximized decoration` CSS rule).
5. **Resize from shadow margin** — dragging in the 16px shadow area around the window should grab the resize handle (GTK automatically treats the `decoration` node margin as a resize zone).
6. **Modals stay inside rounded wrapper** — if the app has HTML modals (e.g., via `ModalRoot`), they should render inside the rounded area, not leak outside.

### Visual Checklist — KDE Wayland

Same as GNOME Wayland. KWin's handling of `xdg_surface.set_window_geometry` is equivalent for our use case.

### Visual Checklist — Sway / Hyprland

1. **Floating mode**: corners + shadow visible.
2. **Tiling mode**: corners visible (compositor respects geometry), shadow clipped by adjacent tiles.
3. **Workspace switch** should not reveal shadow artifacts.

### Visual Checklist — XFCE without compositing

1. **Rounded corners** visible via CSS fallback (plugin's `apply_platform` early-returns, no GTK titlebar is installed; web-side CSS draws corners).
2. **No drop shadow** (expected — compositor cannot render transparent margin).
3. **Window behaves like a normal XFCE window** — no phantom margin, no opaque corners.

### Bug Report Template

```
Distribution: <name + version>
Desktop: <GNOME / KDE / Sway / XFCE / ...>
Display server: <X11 / Wayland>
Compositor: <Mutter / KWin / sway / xfwm4 / picom / none>
GTK version: <gtk3 or gtk4, from `apt show libgtk-3-0` or equivalent>
WebKitGTK version: <from `apt show libwebkit2gtk-4.1-0`>
Plugin version: <semver>
Tauri version: <semver>

Expected: <rounded corners / shadow / both>
Observed: <description>

Screenshot: <path>

Repro steps:
1.
2.
3.

Console output:
<paste log::debug lines>

GTK inspector output (if relevant):
<GTK_DEBUG=interactive or gtk-inspector dump>
```

## References

- [/tmp/tao/src/platform_impl/linux/window.rs](https://github.com/tauri-apps/tao/blob/dev/src/platform_impl/linux/window.rs) — confirms zero shadow code on Linux
- [GTK Adwaita `_common.scss` (gtk-3-24)](https://gitlab.gnome.org/GNOME/gtk/-/raw/gtk-3-24/gtk/theme/Adwaita/_common.scss) — reference for `decoration` node styling
- [GTK `gtkwindow.c` (gtk-3-24)](https://gitlab.gnome.org/GNOME/gtk/-/raw/gtk-3-24/gtk/gtkwindow.c) — source of `gtk_window_enable_csd`, `get_shadow_width`, CSD lifecycle
- [GTK3 GtkWindow CSS nodes documentation](https://docs.gtk.org/gtk3/class.Window.html) — `window.background.csd > decoration` node tree
- [GTK3 `Gdk.Window.set_shadow_width`](https://docs.gtk.org/gdk3/method.Window.set_shadow_width.html) — GDK API for margin reservation
- [Firefox bug 1509931](https://bugzilla.mozilla.org/show_bug.cgi?id=1509931) — Wayland GL subsurface rounded corners; reference for `overflow: hidden` fix
- [Alex Adunaev (Igalia) — Drop shadows on Linux](https://blogs.igalia.com/adunaev/2021/11/23/drop-shadows-on-linux-or-why-standards-are-good/) — `_GTK_FRAME_EXTENTS` history, compositor support matrix
- [erwin.co — What are `_GTK_FRAME_EXTENTS`](https://erwin.co/what-are-_gtk_frame_extents-and-how-does-gnome-window-sizing-work/)
- [KDE Community Wiki — KWin/Shadow](https://community.kde.org/KWin/Shadow) — KDE-specific `_KDE_NET_WM_SHADOW` (rejected approach)
- [xeechou.net — libdecor overview](https://xeechou.net/posts/libdecor/) — Wayland CSD library, subsurface pattern
- [Alice Mikhaylenko — On windows and titlebars](https://blogs.gnome.org/alicem/2020/04/12/on-windows-and-titlebars/) — HdyWindow/AdwWindow masking strategy for GTK4 future
- [gtk crate on docs.rs](https://docs.rs/gtk/)
