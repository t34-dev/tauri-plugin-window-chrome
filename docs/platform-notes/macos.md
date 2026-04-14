# Platform Notes — macOS

> Implementation recipe, rationale, and testing procedure for the macOS platform module (`crates/tauri-plugin-window-chrome/src/platform/macos.rs`).

## Summary

The winning recipe for macOS is **not** to use a borderless (`NSWindow.StyleMask::Borderless`) window. Tauri's `decorations: false` config creates a borderless window, which loses native shadow tracking and rounded corners permanently. Instead, the plugin **keeps the titled window style mask**, visually hides the title bar and its buttons, and applies a `CALayer.cornerRadius` + `masksToBounds` + `cornerCurve` mask to the content view's backing layer.

This approach:

- Uses 100% public, documented Apple APIs (no `_setCornerMask:`, no `invalidateShadow()` tricks).
- Works on macOS 14 (Sonoma), 15 (Sequoia), and 26 (Tahoe).
- Is App Store compliant.
- Matches what Cap and `cloudworxx/tauri-plugin-mac-rounded-corners` do in production.

## Why Not Borderless

`decorations: false` in Tauri maps to `NSWindowStyleMask::Borderless` in tao. A borderless NSWindow has several broken behaviors for our use case:

1. **No native shadow.** AppKit's drop shadow is tied to the titled window frame. A borderless window has no frame, so AppKit does not draw a shadow around it.
2. **`invalidateShadow()` broken since macOS 10.12.** For layer-backed transparent borderless windows, `NSWindow.invalidateShadow()` has been silently broken since 2016 (rdar://27121204, rdar://34184270). The classic "alpha-based auto-shadow" pattern cannot work for wry's WKWebView content because every wry window is layer-backed.
3. **`contentView.layer.cornerRadius` on a borderless window clips but does not contribute to the window's shadow geometry.** The shadow stays rectangular (if any) even though the visible content is rounded.

The solution is to trick AppKit into thinking the window is still a normal titled window — so it draws its native shadow around the rectangular window frame — while visually hiding the title bar so the user sees custom chrome. The content view's layer is then rounded, and the visible rectangular shadow peeking out from behind the rounded content corners is imperceptible because it extends beyond the rounded mask anyway.

## Style Mask Configuration

```rust
use objc2_app_kit::{NSWindow, NSWindowStyleMask, NSWindowTitleVisibility};

// Build the mask we want.
let mask = NSWindowStyleMask::Titled
    | NSWindowStyleMask::Closable
    | NSWindowStyleMask::Miniaturizable
    | NSWindowStyleMask::Resizable
    | NSWindowStyleMask::FullSizeContentView;  // <-- critical
```

`FullSizeContentView` tells AppKit that the content view should extend up into where the title bar would normally be. This lets us hide the title bar without leaving a gap at the top of the window.

Then apply the mask via `setStyleMask`:

```rust
unsafe { ns_window.setStyleMask(mask); }
```

This call **overrides** Tauri's `decorations: false` setting. That is intentional — we want a titled window frame for AppKit's shadow tracking.

## Hiding the Title Bar and Buttons

```rust
// Visually hide the title text.
unsafe { ns_window.setTitleVisibility(NSWindowTitleVisibility::Hidden); }

// Make the title bar area transparent so the content view paints it.
unsafe { ns_window.setTitlebarAppearsTransparent(true); }

// Hide the three standard buttons (close, minimize, zoom).
// Button tags: 0=close, 1=miniaturize, 2=zoom
unsafe {
    if let Some(btn) = ns_window.standardWindowButton(0) {
        btn.setHidden(true);
    }
    if let Some(btn) = ns_window.standardWindowButton(1) {
        btn.setHidden(true);
    }
    if let Some(btn) = ns_window.standardWindowButton(2) {
        btn.setHidden(true);
    }
}
```

The buttons are hidden, not removed — they still exist in the view hierarchy and respond to their normal keyboard shortcuts (`Cmd+W` for close, etc.). Users who want to show their own custom buttons can do so in their HTML; this plugin makes room for them by hiding the native ones.

If `MacosConfig::hide_titlebar_buttons` is `false` (advanced use case), skip the `setHidden(true)` calls. The native buttons will overlay the top-left of the content view, and the HTML must leave space for them.

## Rounded Content View

```rust
use objc2::runtime::Bool;
use objc2::msg_send;
use objc2_app_kit::NSView;
use objc2_foundation::NSString;

let content_view: &NSView = ns_window.contentView().ok_or_else(|| {
    Error::MacosContentViewMissing { label: label.clone() }
})?;

// Ensure the content view is layer-backed.
unsafe { content_view.setWantsLayer(true); }

// Get the backing layer.
let layer = content_view.layer().ok_or_else(|| Error::MacosObjc {
    message: "content view has no layer after setWantsLayer(true)".into(),
})?;

// Set corner radius.
unsafe {
    let _: () = msg_send![&layer, setCornerRadius: config.corner_radius];
    let _: () = msg_send![&layer, setMasksToBounds: Bool::YES];
}

// Set corner curve based on config.
let curve_name = match config.corner_curve {
    CornerCurve::Continuous => NSString::from_str("continuous"),
    CornerCurve::Circular   => NSString::from_str("circular"),
};
unsafe {
    let _: () = msg_send![&layer, setCornerCurve: &*curve_name];
}
```

### Why `cornerCurve`

`CALayer.cornerCurve` has two documented values:

- `kCACornerCurveCircular` (default) — produces a circular arc. Visually matches most non-Apple operating systems.
- `kCACornerCurveContinuous` — produces a "squircle" continuous curve that matches macOS system windows and iOS icons. More organic appearance.

Tauri apps targeting macOS users should default to `Continuous` to look native. Apps targeting cross-platform visual uniformity may prefer `Circular`.

`cornerCurve` was public API since macOS 13 (Ventura). Safe to call on all our target versions.

## Tahoe Safeguard

macOS 26 (Tahoe) introduced a regression where the `NSThemeFrame` layer's sublayers can have transparent corner arcs if only the root content view layer has `cornerRadius` set — the sublayers show the rectangular window shape peeking through the rounded mask at the corners. This was discovered in:

- Electron 38.2.0 release notes (reverted a `_cornerMask` override that caused a WindowServer GPU regression)
- [@tw93/Kaku](https://github.com/tw93/Kaku) — a Tauri-based note-taking app that reads `NSThemeFrame.layer.cornerRadius` via `contentView.superview` on Tahoe and falls back to 10pt if the OS reports 0

The plugin applies a safeguard that mirrors `cornerRadius` + `masksToBounds` + `cornerCurve` onto all direct sublayers of the content view's layer. This is:

- A no-op on pre-Tahoe (there are no sublayers with opaque arcs).
- A fix on Tahoe (transparent arcs are masked away).
- Safe to leave always on (no performance impact, no visual regression).

```rust
if config.tahoe_safeguard {
    unsafe {
        if let Some(sublayers) = layer.sublayers() {
            for sub in sublayers.iter() {
                let _: () = msg_send![sub, setCornerRadius: config.corner_radius];
                let _: () = msg_send![sub, setMasksToBounds: Bool::YES];
                let _: () = msg_send![sub, setCornerCurve: &*curve_name];
            }
        }
    }
}
```

## What NOT to Do

1. **Do not override `_cornerMask`.** AppKit memoizes shadow computation based on the method-IMP identity of `_cornerMask`. Overriding it (even with a pass-through `return [super _cornerMask]`) defeats the cache and causes the WindowServer GPU regression Electron documented. Tauri is immune because tao's NSWindow subclass does not define `_cornerMask`; keep it that way.

2. **Do not call `invalidateShadow()` manually.** It is a silent no-op for layer-backed transparent windows. Wasting a call on it is harmless but misleading — do not write code that suggests it is needed.

3. **Do not set `macOSPrivateApi: true` in tauri.conf.json.** This flag only gates `setOpaque(false) + drawsBackground` KVC for transparency. It does not affect corners or shadows. Enabling it blocks Mac App Store distribution without providing any benefit to this plugin. The plugin's recipe explicitly does not need it.

4. **Do not use `NSVisualEffectView` as a content view replacement just for corners.** That crate is `window-vibrancy`, which is a separate crate with a separate purpose. If users want vibrancy, they can use both plugins together — this plugin handles corners/shadow, `window-vibrancy` handles backdrop material.

5. **Do not override `NSWindow.contentView` with a custom view class.** Keep tao's content view. Only manipulate its `layer` property.

## Full Implementation Pseudocode

```rust
#[cfg(target_os = "macos")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &MergedMacosConfig,
) -> Result<(), Error> {
    use objc2::runtime::Bool;
    use objc2::msg_send;
    use objc2_app_kit::{
        NSWindow, NSWindowStyleMask, NSWindowTitleVisibility, NSView,
    };
    use objc2_foundation::NSString;

    let label = window.label().to_string();
    let ns_window_ptr = window.ns_window().map_err(|e| Error::NativeHandle {
        label: label.clone(),
        source: e,
    })?;

    let ns_window: &NSWindow = unsafe { &*(ns_window_ptr as *mut NSWindow) };

    // 1. Adjust style mask.
    let mask = NSWindowStyleMask::Titled
        | NSWindowStyleMask::Closable
        | NSWindowStyleMask::Miniaturizable
        | NSWindowStyleMask::Resizable
        | NSWindowStyleMask::FullSizeContentView;
    unsafe { ns_window.setStyleMask(mask); }

    // 2. Hide title bar.
    unsafe {
        ns_window.setTitleVisibility(NSWindowTitleVisibility::Hidden);
        ns_window.setTitlebarAppearsTransparent(true);
        ns_window.setMovableByWindowBackground(config.movable_by_window_background);
    }

    // 3. Hide standard buttons if requested.
    if config.hide_titlebar_buttons {
        unsafe {
            for tag in 0..3 {
                if let Some(btn) = ns_window.standardWindowButton(tag) {
                    btn.setHidden(true);
                }
            }
        }
    }

    // 4. Get content view and ensure layer-backed.
    let content_view = ns_window.contentView().ok_or_else(|| {
        Error::MacosContentViewMissing { label: label.clone() }
    })?;
    unsafe { content_view.setWantsLayer(true); }

    let layer = content_view.layer().ok_or_else(|| Error::MacosObjc {
        message: format!("content view of '{label}' has no layer"),
    })?;

    // 5. Apply rounded corners.
    let curve_name = match config.corner_curve {
        CornerCurve::Continuous => NSString::from_str("continuous"),
        CornerCurve::Circular   => NSString::from_str("circular"),
    };
    unsafe {
        let _: () = msg_send![&layer, setCornerRadius: config.corner_radius];
        let _: () = msg_send![&layer, setMasksToBounds: Bool::YES];
        let _: () = msg_send![&layer, setCornerCurve: &*curve_name];
    }

    // 6. Tahoe sublayer safeguard.
    if config.tahoe_safeguard {
        unsafe {
            if let Some(sublayers) = layer.sublayers() {
                for sub in sublayers.iter() {
                    let _: () = msg_send![sub, setCornerRadius: config.corner_radius];
                    let _: () = msg_send![sub, setMasksToBounds: Bool::YES];
                    let _: () = msg_send![sub, setCornerCurve: &*curve_name];
                }
            }
        }
    }

    // 7. Invalidate shadow so AppKit redraws with new content bounds.
    // Note: this is known to be a no-op on layer-backed transparent windows,
    // but we keep it as a defensive call — it cannot hurt.
    unsafe { let _: () = msg_send![ns_window, invalidateShadow]; }

    log::debug!(
        "[window-chrome/macos] applied to '{label}': radius={} curve={:?}",
        config.corner_radius, config.corner_curve
    );

    Ok(())
}
```

This is pseudocode; the actual implementation will use proper `objc2` message signatures and may differ slightly. The doc is authoritative for logic, not syntax.

## Testing on macOS

### Prerequisites

- macOS 14 Sonoma or newer (ideally also macOS 26 Tahoe for safeguard validation)
- Xcode command line tools installed (`xcode-select --install`)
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

### Visual Checklist

1. **Rounded corners visible** at 8px (default config). Top-left, top-right, bottom-left, bottom-right all rounded.
2. **Continuous curve** — the corners should look like Apple squircles, not perfect circles. Compare side-by-side with a native macOS Finder window.
3. **Drop shadow present** — soft, spreads outward, responds to focus (brighter when focused, dimmer when unfocused, matching system behavior).
4. **Title bar hidden** — no visible title text, no traffic lights (close/minimize/zoom buttons).
5. **Window is still draggable** from empty areas if the HTML has `data-tauri-drag-region` on a top element. The plugin does not handle dragging; it only makes room for it.
6. **Window resizes** correctly from corners and edges. Corners track the new size.
7. **Maximize** works via `Cmd+Ctrl+F` (full-screen) and via double-click on the invisible title bar area (if `movable_by_window_background` is `false`, which is default).
8. **No WindowServer GPU artifacts** on Tahoe. If you see transparent corner arcs showing the desktop through the sublayer areas, the Tahoe safeguard is not working — file a bug.

### Bug Report Template for Visual Regressions

```
OS: macOS <version>
Hardware: <model, year>
Plugin version: <semver>
Tauri version: <semver>

Expected: rounded corners at <radius>px with continuous curve and drop shadow
Observed: <description>

Screenshot: <path to screenshot>

Repro steps:
1.
2.
3.

Console output:
<paste log::debug lines>
```

## References

- [Apple `NSWindow` documentation](https://developer.apple.com/documentation/appkit/nswindow)
- [Apple `CALayer.cornerRadius`](https://developer.apple.com/documentation/quartzcore/calayer/1410818-cornerradius)
- [Apple `CALayer.cornerCurve`](https://developer.apple.com/documentation/quartzcore/calayer/3152596-cornercurve)
- [Apple Radar 27121204](https://openradar.appspot.com/27121204) — `invalidateShadow` broken for layer-backed transparent NSWindows since macOS 10.12
- [Apple Radar 34184270](https://openradar.appspot.com/34184270) — related shadow bug confirmation
- [Electron 38.2.0 release notes](https://github.com/electron/electron) — `_cornerMask` regression fix
- [Cap `apply_squircle_corners`](https://github.com/CapSoftware/Cap) — reference implementation
- [cloudworxx/tauri-plugin-mac-rounded-corners](https://github.com/cloudworxx/tauri-plugin-mac-rounded-corners) — prior art
- [tw93/Kaku](https://github.com/tw93/Kaku) — Tahoe fallback pattern
- [objc2 crate documentation](https://docs.rs/objc2/)
- [objc2-app-kit crate documentation](https://docs.rs/objc2-app-kit/)
