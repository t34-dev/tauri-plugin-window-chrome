# Platform Notes — Windows

> Implementation recipe, rationale, and testing procedure for the Windows platform module (`crates/tauri-plugin-window-chrome/src/platform/windows.rs`).

## Summary

**Tauri's tao crate already produces correct DWM drop shadows and Windows 11 auto-rounded corners** for borderless windows, as long as `shadow: true` is set in the window config. Tao's `set_undecorated_shadow(true)` path (introduced in tao PR #1052) maintains `WS_CAPTION | WS_THICKFRAME` styles and uses a `WM_NCCALCSIZE` inset trick that satisfies Microsoft's documented auto-rounding heuristic.

The plugin's Windows module is therefore **small**: it verifies `shadow: true` is set and provides a belt-and-suspenders explicit opt-in via `DwmSetWindowAttribute(DWMWA_WINDOW_CORNER_PREFERENCE, DWMWCP_ROUND)` on Windows 11. On Windows 10, there is no native rounded-corners API — the plugin falls back to a CSS-based border-radius applied in the frontend.

## Why Tao Is Already Correct on Windows 11

From reading `/tmp/tao/src/platform_impl/windows/window.rs` (verified during research):

1. Tao keeps `WS_CAPTION | WS_THICKFRAME` in the real window styles regardless of `decorations: false`. Decorations are stripped via the `AdjustWindowRectEx` computation in `to_adjusted_window_styles`, not via the actual window styles passed to `CreateWindowExW`.

2. Tao's `MARKER_UNDECORATED_SHADOW` path handles `WM_NCCALCSIZE` and shrinks the non-client area via a `calculate_window_insets` helper (derived from Zed's GPUI implementation). The shrinking preserves a 1-pixel top inset on Windows 11 and a frame-thickness L/R/B inset on both Windows 10 and 11.

3. Microsoft's ["Apply rounded corners in desktop apps"](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-rounded-corners) documentation specifies that apps with `WS_CAPTION | WS_THICKFRAME` **or** a 1-pixel non-client-area border are automatically rounded on Windows 11. Tao satisfies **both** conditions when `shadow: true` is set.

4. The DWM draws its native drop shadow for any window with a non-zero non-client area. Tao's inset trick leaves a non-zero non-client area, so DWM paints a shadow for free.

**Implication:** on Windows 11 with default Tauri + `shadow: true`, the window already has rounded corners and a drop shadow. The plugin does not need to do anything to make them appear. The plugin only adds an explicit `DwmSetWindowAttribute` call as a safety net for edge cases (custom window classes, unusual style flags) where the auto-rounding heuristic might not trigger.

## The `DwmSetWindowAttribute` Opt-In

```rust
use std::ffi::c_void;
use windows::Win32::Foundation::HWND;
use windows::Win32::Graphics::Dwm::{
    DwmSetWindowAttribute, DWMWA_WINDOW_CORNER_PREFERENCE,
    DWMWCP_DEFAULT, DWMWCP_DONOTROUND, DWMWCP_ROUND, DWMWCP_ROUNDSMALL,
    DWM_WINDOW_CORNER_PREFERENCE,
};

fn dwm_preference(p: DwmCornerPreference) -> DWM_WINDOW_CORNER_PREFERENCE {
    match p {
        DwmCornerPreference::Default    => DWMWCP_DEFAULT,
        DwmCornerPreference::DoNotRound => DWMWCP_DONOTROUND,
        DwmCornerPreference::Round      => DWMWCP_ROUND,
        DwmCornerPreference::RoundSmall => DWMWCP_ROUNDSMALL,
    }
}

unsafe fn apply_corner_preference(hwnd: HWND, pref: DwmCornerPreference) -> Result<(), Error> {
    let value = dwm_preference(pref);
    let hr = DwmSetWindowAttribute(
        hwnd,
        DWMWA_WINDOW_CORNER_PREFERENCE,
        &value as *const _ as *const c_void,
        std::mem::size_of::<DWM_WINDOW_CORNER_PREFERENCE>() as u32,
    );

    // Silent no-op on Windows 10 (HRESULT is nonzero but we ignore it).
    // On Windows 11, successful call returns S_OK.
    if let Err(e) = hr {
        log::debug!(
            "[window-chrome/windows] DwmSetWindowAttribute returned {e} (likely Win10, safe to ignore)"
        );
    }
    Ok(())
}
```

### Enum Mapping (Source of Truth)

| `DwmCornerPreference` | Win32 Constant | Value | Meaning |
|-----------------------|----------------|-------|---------|
| `Default`             | `DWMWCP_DEFAULT`    | 0 | Let DWM decide based on system policy |
| `DoNotRound`          | `DWMWCP_DONOTROUND` | 1 | Never round corners |
| `Round`               | `DWMWCP_ROUND`      | 2 | Round with the system default radius (~8px) |
| `RoundSmall`          | `DWMWCP_ROUNDSMALL` | 3 | Round with a smaller radius (~4px) |

## Windows 10 Fallback

Windows 10 has **no native rounded-corner API** for any application. The DWM does not round windows at all on Windows 10. The options for producing rounded corners are:

1. **`SetWindowRgn + CreateRoundRectRgn`** — gives aliased (non-anti-aliased) corners, breaks DWM shadow, and **disqualifies the window from Windows 11 auto-rounding** per Microsoft's documentation (window regions are in the "never rounded, even with opt-in" category). This is a dead end.

2. **Layered windows (`WS_EX_LAYERED + UpdateLayeredWindow`)** — incompatible with child HWND hosting, which is how wry embeds WebView2. The child HWND bypasses the layered compositing and renders as a rectangle. Dead end.

3. **DirectComposition via `CreateCoreWebView2CompositionController`** — requires rewriting wry's entire Windows backend from Windowed hosting to Visual hosting. Multi-month work. Out of scope.

4. **CSS `border-radius` in the frontend with `transparent: true` window** — the browser's antialiased rounded corner clips the webview content, and because the window is transparent, the area outside the CSS rounded corner reveals the desktop behind. This is the only viable path on Windows 10.

The plugin takes **option 4** on Windows 10:

- The plugin exposes `win10_css_fallback_radius` (default 6.0) in `WindowsConfig`.
- The plugin can optionally emit a CSS variable `--chrome-radius` via a Tauri command the frontend reads at boot.
- The frontend applies `border-radius: var(--chrome-radius)` on the outer wrapper div.
- The drop shadow is provided by DWM at the OS level (works on Windows 10 because tao's `MARKER_UNDECORATED_SHADOW` path calls `DwmExtendFrameIntoClientArea`-equivalent via the inset trick).

On Windows 11, the `win10_css_fallback_radius` is ignored because DWM provides native rounded corners.

## Detecting Windows Version

```rust
use windows::Win32::System::SystemInformation::OSVERSIONINFOW;

fn is_windows_11() -> bool {
    // Windows 11 is marketed as "Windows 10" by OSVERSIONINFOW for backward
    // compatibility. The distinguishing factor is build number >= 22000.
    let mut info: OSVERSIONINFOW = unsafe { std::mem::zeroed() };
    info.dwOSVersionInfoSize = std::mem::size_of::<OSVERSIONINFOW>() as u32;

    // RtlGetVersion is the recommended API (GetVersionExW is deprecated and lies
    // without a manifest). Loaded dynamically from ntdll.dll.
    // ... (see full implementation in crate)
    // Returns true if dwBuildNumber >= 22000.
    false  // stub
}
```

Alternatively, rely on `DwmSetWindowAttribute` returning an error on Windows 10 and ignore it. That is simpler and less error-prone. The plugin uses the latter approach.

## What NOT to Do

1. **Do not use `SetWindowRgn`.** Aliased corners, breaks DWM shadow, disqualifies Windows 11 auto-rounding. Stated explicitly in Microsoft's docs.

2. **Do not call `DwmExtendFrameIntoClientArea` yourself.** Tao already does the equivalent via `WM_NCCALCSIZE` insets. Calling `DwmExtendFrameIntoClientArea` from the plugin would conflict with tao's path and produce unpredictable results.

3. **Do not set `shadow: false` in `WebviewWindowBuilder`.** That disables tao's `MARKER_UNDECORATED_SHADOW` path, which is what makes Windows 11 auto-rounding work. Use `shadow: false` only for overlay-style windows that should not have any shadow (and accept that they also won't have corners on Windows 10 without the CSS fallback).

4. **Do not try to opt into `DWMWCP_ROUND` via tao.** Tao does not expose `DwmSetWindowAttribute`, and contributing a change upstream would take months. The plugin calls it directly via the `windows` crate — same effect, no upstream dependency.

5. **Do not call `DwmSetWindowAttribute` for `DWMWA_USE_IMMERSIVE_DARK_MODE`.** That is a separate concern (dark mode title bar), handled by Tauri via `webview_window.set_theme()`, not by this plugin.

## Full Implementation Pseudocode

```rust
#[cfg(target_os = "windows")]
pub(crate) fn apply(
    window: &tauri::WebviewWindow,
    config: &MergedWindowsConfig,
) -> Result<(), Error> {
    use std::ffi::c_void;
    use windows::Win32::Foundation::HWND;
    use windows::Win32::Graphics::Dwm::{
        DwmSetWindowAttribute, DWMWA_WINDOW_CORNER_PREFERENCE,
        DWM_WINDOW_CORNER_PREFERENCE,
    };

    let label = window.label().to_string();

    // 1. Obtain HWND.
    let hwnd = window.hwnd().map_err(|e| Error::NativeHandle {
        label: label.clone(),
        source: e,
    })?;
    let hwnd = HWND(hwnd.0 as *mut c_void);

    // 2. Explicit corner preference opt-in, if enabled.
    if config.explicit_corner_opt_in {
        let pref = dwm_preference(config.corner_preference);
        unsafe {
            let result = DwmSetWindowAttribute(
                hwnd,
                DWMWA_WINDOW_CORNER_PREFERENCE,
                &pref as *const _ as *const c_void,
                std::mem::size_of::<DWM_WINDOW_CORNER_PREFERENCE>() as u32,
            );
            if result.is_err() {
                // Silent no-op on Windows 10; not an error for our purposes.
                log::debug!(
                    "[window-chrome/windows] DwmSetWindowAttribute not supported (likely Windows 10)"
                );
            }
        }
    }

    // 3. CSS fallback radius is exposed via a Tauri command or manage()'d state
    // so the frontend can read it and apply via a CSS variable. See docs/04-PUBLIC-API.md
    // for the exact mechanism.

    log::debug!(
        "[window-chrome/windows] applied to '{label}': preference={:?}, win10_fallback_radius={}",
        config.corner_preference, config.win10_css_fallback_radius
    );

    Ok(())
}
```

## Testing on Windows

### Prerequisites

- Windows 10 (build 17134+) or Windows 11
- Rust 1.77+ toolchain (msvc or gnu target)
- WebView2 Runtime installed (ships with Windows 11; Windows 10 requires separate install, though Tauri typically bundles it)
- Node.js + pnpm for frontend

### Build Example

```powershell
cd crates/tauri-plugin-window-chrome
cargo build --all-features
cd ../../examples/minimal
pnpm install
pnpm tauri dev
```

### Visual Checklist — Windows 11

1. **Rounded corners** at the system default radius (~8px on Windows 11).
2. **Drop shadow** present, soft and native-looking.
3. **Snap Layouts** (hovering over the invisible maximize button area) should reveal Windows 11's snap layout flyout. Note: `decorations: false` loses this feature per [tauri#4531](https://github.com/tauri-apps/tauri/issues/4531). If snap layouts are missing, that is a known Tauri limitation, not a plugin bug.
4. **Aero Snap** (dragging to screen edge) should work and the snap preview should match the window outline.
5. **Maximize** behavior: corners should disappear on maximize (DWM convention — maximized windows are not rounded).
6. **Dark mode vs light mode** — tauri#13859 reports an edge case where rounded corners appear only in light theme. If this reproduces, file a bug; it may need a color blend fix.

### Visual Checklist — Windows 10

1. **No native rounded corners** (expected). The CSS fallback applies `border-radius` at `win10_css_fallback_radius` (default 6.0) on the wrapper div. Corners should be visible via the transparent window revealing the desktop behind.
2. **Drop shadow** present (tao's `MARKER_UNDECORATED_SHADOW` path works on Windows 10).
3. **Resize** works without a visible white border flash (known tauri#11654 was cosmetic; may still reproduce).
4. **Multi-monitor DPI** — moving between 100% and 150% scaling monitors should update both corner radius and shadow without artifacts.

### Bug Report Template

```
OS: Windows <version> build <number>
WebView2 version: <from `Get-AppxPackage Microsoft.WebView2.Runtime`>
Plugin version: <semver>
Tauri version: <semver>

Expected: <native corners + shadow / CSS corners + shadow>
Observed: <description>

Screenshot: <path>

Repro steps:
1.
2.
3.

Console output:
<paste log::debug lines from the app>
```

## References

- [Microsoft: Apply rounded corners in desktop apps for Windows 11](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-rounded-corners) — auto-rounding heuristic + "never rounded" exclusions
- [Microsoft: DWM_WINDOW_CORNER_PREFERENCE](https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwm_window_corner_preference)
- [Microsoft: DwmSetWindowAttribute](https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/nf-dwmapi-dwmsetwindowattribute)
- [Microsoft: Custom Window Frame Using DWM](https://learn.microsoft.com/en-us/windows/win32/dwm/customframe)
- [Microsoft: Windowed vs. Visual hosting of WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/windowed-vs-visual-hosting)
- [tao PR #1052](https://github.com/tauri-apps/tao/pull/1052) — `calculate_window_insets` helper added by @amrbashir
- [tauri PR #12817](https://github.com/tauri-apps/tauri/pull/12817) — hit-testing changes for undecorated shadow windows
- [tauri#11321](https://github.com/tauri-apps/tauri/issues/11321) — Windows 10 transparency + rounded corners discussion
- [tauri#11654](https://github.com/tauri-apps/tauri/issues/11654) — Windows 10 cosmetic border glitch
- [tauri#13859](https://github.com/tauri-apps/tauri/issues/13859) — Windows 11 dark-mode rounded-corner bug
- [tauri#4531](https://github.com/tauri-apps/tauri/issues/4531) — Snap Layouts lost with `decorations: false`
- [MicrosoftEdge/WebView2Feedback #2935](https://github.com/MicrosoftEdge/WebView2Feedback/issues/2935) — open request for native CornerRadius on Windowed hosting
- [windows crate on docs.rs](https://docs.rs/windows/)
