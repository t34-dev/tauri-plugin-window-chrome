# 00 — Project Vision

## Goal

Build a **production-quality, publicly released, community-maintained** Tauri v2 plugin that provides rounded corners and native drop shadows on borderless/transparent windows across macOS, Windows, and Linux, using **only public APIs** and **without forking or patching** the tao/wry/tauri upstream stack.

## The Problem

[tauri/tauri#9287](https://github.com/tauri-apps/tauri/issues/9287) has been open since March 2024. As of April 2026 it has 21 comments, 19 reactions, and zero official responses from Tauri maintainers. The community is stuck between five equally bad workarounds:

1. Rely on `macOSPrivateApi: true` — blocks Mac App Store distribution, breaks on macOS Tahoe (26+), and does not actually solve the corner or shadow problem; it only enables transparency.
2. Override NSWindow `_cornerMask` — caused a documented WindowServer GPU regression on macOS 26 that forced Electron to patch-release 38.2.0 to remove the override.
3. Use CSS `border-radius` + `overflow: hidden` without any native shadow — visually incomplete, shadows cannot extend beyond the window bounds.
4. Use CSS margin hack with fake `box-shadow` into a transparent border — breaks `maximize`, breaks Windows 11 Snap Layouts, breaks click-through on the transparent region.
5. Use `SetWindowRgn` on Windows — aliased corners, no anti-aliasing, disqualifies the window from Windows 11 auto-rounding, and eliminates native DWM shadow.

None of these scale to a real production app that targets all three desktop operating systems with consistent visual quality.

## Why a Plugin Instead of an Upstream Fix

The reason Tauri maintainers have been silent for two years is not lack of awareness — it is that a generic `set_corner_radius(f64)` API in tao would have to silently no-op on approximately 40% of real-world configurations:

- Windows 10 has no native rounded-corners API. Implementing it with `SetWindowRgn` would disqualify Windows 11 from auto-rounding and produce aliased edges.
- Non-composited X11 (XFCE without compositing, i3 without picom) has no compositor to draw shadows, and client-drawn shadows into a transparent margin become opaque black.
- Transparent borderless NSWindows on macOS have had `invalidateShadow` silently broken since macOS 10.12 beta (rdar://27121204, rdar://34184270).

A crate-level plugin sidesteps the generic-API design problem by applying the **winning recipe for each OS** in platform-specific modules, accepting that each recipe has different mechanics, and exposing a clean layered configuration to the caller. This is strictly better than a one-size-fits-all upstream function.

## Target Audience

- **Primary**: Tauri v2 application authors who want custom window chrome (no native title bar) with rounded corners and a drop shadow that looks native on each OS.
- **Secondary**: Tauri plugin authors and Rust developers looking for a reference implementation of cross-platform native window manipulation via `objc2`, the `windows` crate, and `gtk-rs`.
- **Tertiary**: The Tauri maintainer team, should they decide to incorporate this plugin into the official plugins-workspace registry in the future.

## Non-Goals

The following are explicitly out of scope and will not be implemented:

- **Mobile platforms.** Tauri v2 supports Android and iOS as plugin targets. This plugin is desktop-only. Builds on mobile targets compile to no-op stubs so the crate does not break the consumer's Android/iOS targets.
- **Custom caption buttons.** Drawing the minimize/maximize/close buttons is the application's responsibility. This plugin makes room for them by hiding the native buttons; it does not draw replacements. Consumers who want caption buttons should use a React component library or `tauri-controls`.
- **Window dragging.** `data-tauri-drag-region` is the Tauri-native solution and is orthogonal to this plugin.
- **Title bar content.** This plugin hides the title bar visually; it does not replace it.
- **Vibrancy / blur / glass effects.** That is what `tauri-apps/window-vibrancy` does, and it complements this plugin. The two can be used together.
- **Custom window shapes.** Non-rectangular, non-rounded shapes (e.g., a window with a notch cutout) are out of scope. `SetWindowRgn` on Windows and custom `CALayer` masks on macOS could in principle support this, but the complexity is not justified by the use case.
- **Upstream fix to tao/wry/tauri.** Not a goal. We specifically choose the plugin path to ship without waiting for upstream review cycles.
- **Windows 7 / 8 / 8.1 support.** Tauri v2 requires WebView2, which requires Windows 10 build 17134 (April 2018) or newer. Out of our control.
- **X11 compositors without a running compositor.** The plugin degrades to a CSS-only fallback on non-composited displays; no shadow is drawn but rounded corners are still visible.
- **Runtime OS detection and fallback.** Compile-time `#[cfg(target_os = "...")]` only. Runtime OS detection is an anti-pattern for this crate.
- **Built-in theme system, dark-mode detection, or color management.** The plugin accepts shadow colors and border colors as configuration strings; it does not derive them from the system theme. Consumers who need dark-mode-aware chrome should read their own theme and pass the appropriate config.
- **Frontend JavaScript API.** The plugin applies chrome at window creation time and is fully controllable from Rust. There is no need for runtime JS commands, no companion npm package, and no guest-js bindings. The only frontend responsibility is the paired CSS snippet documented in the README.

## Success Criteria

The project is successful if and only if:

1. **All three desktop operating systems work out of the box** with default configuration, producing visually indistinguishable-to-the-naked-eye rounded corners and drop shadows on:
   - macOS 14, 15, and 26
   - Windows 11 (and Windows 10 with CSS fallback for corners)
   - GNOME/Mutter, KDE/KWin (both X11 and Wayland)
2. **Zero private APIs.** Verified by an explicit audit in `docs/platform-notes/*.md`.
3. **Zero tao/wry/tauri source patches.** The plugin consumes them as standard crates.io dependencies.
4. **Mac App Store compliant.** A reference Tauri app using this plugin can be notarized and submitted to the Mac App Store without rejection on private-API grounds.
5. **Continuous integration passes on all three OSes.** GitHub Actions matrix builds, tests, and runs clippy on ubuntu-latest, windows-latest, and macos-latest without errors or warnings.
6. **Documentation complete.** Every public API item has a rustdoc comment. Every non-trivial design decision has a corresponding section in `docs/`.
7. **Publishable to crates.io.** `cargo publish --dry-run` succeeds. Package metadata is complete, readme renders correctly on crates.io and docs.rs.
8. **Demonstrable in whispro-desktop.** The plugin replaces the current custom chrome implementation in WhisPro, producing visible rounded corners and drop shadows on all three operating systems in that real-world application.

## Constraints

- **Minimum Supported Rust Version (MSRV): 1.77.** Matches Tauri v2 MSRV as of April 2026.
- **Tauri version: 2.x.** Not backported to Tauri 1.x.
- **License: dual MIT OR Apache-2.0.** Standard Rust ecosystem practice, matches Tauri itself.
- **No `unsafe` outside platform FFI boundaries.** `unsafe` blocks are permitted inside `platform/macos.rs` (objc2 message sends), `platform/windows.rs` (Win32 DWM calls), and `platform/linux.rs` (only if absolutely necessary, GTK binding should be safe). Every `unsafe` block has a comment justifying why it is sound.
- **No `panic!`, `unwrap`, `expect`, or `String` errors.** See `CLAUDE.md` hard rules.
- **English only.** All code, comments, docs, commit messages, and user-facing content.

## Roadmap Overview

See [`06-ROADMAP.md`](06-ROADMAP.md) for the full phased plan. High-level:

- **Phase 0** (current) — Planning. Create docs, research Tauri plugin conventions, set up workspace.
- **Phase A** — Implement the crate: skeleton → Linux → macOS → Windows → tests.
- **Phase B** — Integrate into whispro-desktop as a production consumer.
- **Phase C** — Visual validation on real macOS and Windows hardware via handoff agents.
- **Phase D** — Publish v0.1.0 to crates.io, comment on tauri/tauri#9287, submit to awesome-tauri.

## Success Measurement After Launch

Post-launch metrics that indicate the project is succeeding:

- Issue tauri/tauri#9287 references this plugin as a viable solution.
- At least one third-party Tauri app other than whispro adopts the plugin.
- Zero critical bugs filed in the first month after the v0.1.0 release.
- Inclusion in `tauri-apps/awesome-tauri` plugins list.
- Positive reception in Tauri Discord or community forums.

These are nice-to-haves, not requirements. The primary success criterion is that whispro works correctly on all three platforms.

## What This Document Does Not Cover

- Implementation details (see [`02-ARCHITECTURE.md`](02-ARCHITECTURE.md) and [`03-CONFIG-SPEC.md`](03-CONFIG-SPEC.md))
- Specific API signatures (see [`04-PUBLIC-API.md`](04-PUBLIC-API.md))
- Test plans (see [`05-TESTING-STRATEGY.md`](05-TESTING-STRATEGY.md))
- Platform-specific mechanics (see [`platform-notes/*.md`](platform-notes/))
