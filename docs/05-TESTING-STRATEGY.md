# 05 — Testing Strategy

> **Status:** Draft. Covers unit, integration, and manual testing for the plugin crate.

## Table of Contents

1. [Test Categories](#test-categories)
2. [Unit Tests](#unit-tests)
3. [Integration Tests](#integration-tests)
4. [Platform Tests](#platform-tests)
5. [Manual Visual Tests](#manual-visual-tests)
6. [CI Matrix](#ci-matrix)
7. [Coverage Targets](#coverage-targets)
8. [Test Infrastructure](#test-infrastructure)

---

## Test Categories

Five categories of tests, ordered from fastest to slowest and from cheapest to most expensive:

| Category | Where | When run | Covers |
|----------|-------|----------|--------|
| Unit | Inside `src/**/*.rs` via `#[cfg(test)]` modules | Every `cargo test` | Pure logic: config merge, validation, builder pattern, error construction |
| Integration | `tests/integration.rs` | Every `cargo test` | End-to-end via `tauri::test::mock_app`: plugin init, apply() success path, error propagation |
| Compile-check | CI only | Every push | `cargo check` on all three OS targets via GitHub Actions matrix |
| Platform smoke | CI only, per-OS | Every push | Actual `apply()` call against a mock window on the real OS (via GitHub Actions runners) |
| Manual visual | Developer + handoff agents | Before each release | Human-eye verification of corners, shadow, resize, maximize on each OS |

---

## Unit Tests

### Config Merge Logic

Every merge path has at least one positive test and one negative test.

```rust
// src/config/mod.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn default_config_has_sensible_values() {
        let c = Config::default();
        assert_eq!(c.corner_radius, 8.0);
        assert_eq!(c.shadow, true);
        assert!(c.macos.is_none());
        assert!(c.windows.is_none());
        assert!(c.linux.is_none());
    }

    #[test]
    fn builder_sets_global_values() {
        let c = Config::builder()
            .corner_radius(12.0)
            .shadow(false)
            .build();
        assert_eq!(c.corner_radius, 12.0);
        assert_eq!(c.shadow, false);
    }

    #[cfg(target_os = "macos")]
    #[test]
    fn merge_macos_inherits_global_when_absent() {
        let c = Config::builder()
            .corner_radius(12.0)
            .build();
        let m = c.merged_macos();
        assert_eq!(m.corner_radius, 12.0);
        assert_eq!(m.shadow, true);
        assert_eq!(m.corner_curve, CornerCurve::Continuous);
    }

    #[cfg(target_os = "macos")]
    #[test]
    fn merge_macos_override_wins_over_global() {
        let c = Config::builder()
            .corner_radius(12.0)
            .macos(|m| m.corner_radius(10.0))
            .build();
        let m = c.merged_macos();
        assert_eq!(m.corner_radius, 10.0);
    }

    #[cfg(target_os = "windows")]
    #[test]
    fn merge_windows_inherits_global() {
        let c = Config::builder()
            .corner_radius(12.0)
            .build();
        let w = c.merged_windows();
        assert_eq!(w.corner_radius, 12.0);
        assert_eq!(w.corner_preference, DwmCornerPreference::Round);
    }

    #[cfg(target_os = "linux")]
    #[test]
    fn merge_linux_uses_defaults() {
        let c = Config::default();
        let l = c.merged_linux();
        assert_eq!(l.corner_radius, 8.0);
        assert_eq!(l.shadow_margin, 16);
        assert_eq!(l.compositor_fallback, CompositorFallback::CssOnly);
    }
}
```

### Builder Pattern

Test that every builder method is reachable and returns the correct type.

```rust
#[test]
fn macos_builder_chaining_works() {
    let m = MacosConfig::builder()
        .corner_radius(10.0)
        .corner_curve(CornerCurve::Continuous)
        .hide_titlebar_buttons(false)
        .tahoe_safeguard(true)
        .build();
    assert_eq!(m.corner_radius, Some(10.0));
    assert_eq!(m.corner_curve, CornerCurve::Continuous);
    assert_eq!(m.hide_titlebar_buttons, false);
    assert_eq!(m.tahoe_safeguard, true);
}

#[test]
fn windows_builder_chaining_works() {
    let w = WindowsConfig::builder()
        .corner_preference(DwmCornerPreference::RoundSmall)
        .win10_css_fallback_radius(4.0)
        .explicit_corner_opt_in(false)
        .build();
    assert_eq!(w.corner_preference, DwmCornerPreference::RoundSmall);
    assert_eq!(w.win10_css_fallback_radius, 4.0);
    assert_eq!(w.explicit_corner_opt_in, false);
}

#[test]
fn linux_builder_accepts_custom_shadow() {
    let l = LinuxConfig::builder()
        .shadow_margin(20)
        .box_shadow("0 8px 24px rgba(0,0,0,0.25)")
        .border("1px solid #0002")
        .build();
    assert_eq!(l.shadow_margin, 20);
    assert_eq!(l.box_shadow, "0 8px 24px rgba(0,0,0,0.25)");
    assert_eq!(l.border.as_deref(), Some("1px solid #0002"));
}
```

### Validation and Clamping

```rust
#[test]
fn corner_radius_nan_is_clamped_to_zero() {
    let c = Config::builder()
        .corner_radius(f64::NAN)
        .build();
    assert_eq!(c.corner_radius, 0.0);
}

#[test]
fn corner_radius_negative_is_clamped_to_zero() {
    let c = Config::builder()
        .corner_radius(-5.0)
        .build();
    assert_eq!(c.corner_radius, 0.0);
}

#[test]
fn corner_radius_too_large_is_clamped_to_max() {
    let c = Config::builder()
        .corner_radius(100.0)
        .build();
    assert_eq!(c.corner_radius, 64.0);
}
```

### Preset Equivalence

```rust
#[test]
fn main_preset_equals_default() {
    assert_eq!(Config::main().corner_radius, Config::default().corner_radius);
    assert_eq!(Config::main().shadow, Config::default().shadow);
}

#[test]
fn overlay_preset_disables_shadow() {
    let o = Config::overlay();
    assert_eq!(o.shadow, false);
    assert_eq!(o.corner_radius, 8.0);
}

#[test]
fn dialog_preset_uses_smaller_radius() {
    let d = Config::dialog();
    assert_eq!(d.corner_radius, 6.0);
    assert_eq!(d.shadow, true);
}
```

### Error Construction

```rust
#[test]
fn error_display_contains_context() {
    let e = Error::MacosObjc {
        message: "setCornerRadius failed".to_string(),
    };
    let s = e.to_string();
    assert!(s.contains("window-chrome/macos"));
    assert!(s.contains("setCornerRadius failed"));
}

#[cfg(feature = "serde")]
#[test]
fn error_serializes_to_json() {
    let e = Error::InvalidConfig {
        message: "corner_radius too large".to_string(),
    };
    let json = serde_json::to_string(&e).unwrap();
    assert!(json.contains("invalidConfig") || json.contains("invalid_config"));
}
```

### Serde Roundtrip

```rust
#[cfg(feature = "serde")]
#[test]
fn config_serde_roundtrip() {
    let original = Config::builder()
        .corner_radius(12.0)
        .macos(|m| m.corner_radius(10.0))
        .build();
    let json = serde_json::to_string(&original).unwrap();
    let decoded: Config = serde_json::from_str(&json).unwrap();
    assert_eq!(original.corner_radius, decoded.corner_radius);
    assert_eq!(
        original.macos.as_ref().unwrap().corner_radius,
        decoded.macos.as_ref().unwrap().corner_radius
    );
}

#[cfg(feature = "serde")]
#[test]
fn config_deserialize_with_missing_fields_uses_defaults() {
    let json = r#"{"cornerRadius": 12}"#;
    let c: Config = serde_json::from_str(json).unwrap();
    assert_eq!(c.corner_radius, 12.0);
    assert_eq!(c.shadow, true);  // default
    assert!(c.macos.is_none());
}
```

---

## Integration Tests

Integration tests live in `tests/integration.rs` and use `tauri::test::mock_app()` to exercise the plugin in a simulated Tauri environment.

### Plugin Registration

```rust
#[test]
fn plugin_registers_cleanly() {
    let app = tauri::test::mock_builder()
        .plugin(tauri_plugin_window_chrome::init(Config::main()))
        .build(tauri::generate_context!("tests/fixtures/tauri.conf.json"))
        .expect("failed to build mock app");
    drop(app);
}
```

### Apply on Mock Window

```rust
#[test]
fn apply_returns_ok_on_mock_window() {
    let app = tauri::test::mock_builder()
        .build(tauri::generate_context!("tests/fixtures/tauri.conf.json"))
        .unwrap();
    let window = tauri::WebviewWindowBuilder::new(
        &app,
        "test",
        tauri::WebviewUrl::App("index.html".into()),
    )
    .decorations(false)
    .transparent(true)
    .shadow(true)
    .build()
    .unwrap();

    let result = tauri_plugin_window_chrome::apply(&window, &Config::main());
    assert!(result.is_ok(), "apply failed: {:?}", result.err());
}
```

### Apply with Overlay Preset

```rust
#[test]
fn apply_overlay_preset_works() {
    // similar setup
    let result = tauri_plugin_window_chrome::apply(&window, &Config::overlay());
    assert!(result.is_ok());
}
```

### Error Propagation

```rust
#[test]
fn apply_on_destroyed_window_returns_error() {
    let app = /* ... */;
    let window = /* build window */;
    window.destroy().unwrap();

    let result = tauri_plugin_window_chrome::apply(&window, &Config::main());
    assert!(matches!(result, Err(Error::NativeHandle { .. })));
}
```

### Known Limitations of `mock_app`

`tauri::test::mock_app()` does not create real OS windows. On Linux CI runners, it uses a headless WebKit backend. On macOS CI runners, it may not create an NSWindow at all depending on the Tauri version. Integration tests that touch real native handles (`apply()`) may:

- **Always pass** on the current OS (because `apply()` returns `Ok(())` for supported code paths).
- **Silently degrade** on the OS where the mock doesn't create a real handle (the function may early-return with a warning).
- **Return an error variant** that is not actually a bug.

For this reason, integration tests assert on **structural outcomes** (did the function return the expected `Result` variant?) rather than visual outcomes (was a shadow drawn?). Visual outcomes are the domain of manual testing.

---

## Platform Tests

Each platform module has its own `#[cfg(test)]` submodule with tests that are only compiled and run on that OS.

### macOS Platform Tests

```rust
// src/platform/macos.rs
#[cfg(test)]
#[cfg(target_os = "macos")]
mod tests {
    #[test]
    fn objc2_message_sends_compile() {
        // Compile-time check that objc2 message sends match NSWindow API.
        // Runs only on macOS; fails to compile if objc2 API shifts.
    }

    #[test]
    fn corner_curve_maps_to_kca_constant() {
        // Verify CornerCurve::Continuous maps to kCACornerCurveContinuous value.
    }
}
```

### Windows Platform Tests

```rust
// src/platform/windows.rs
#[cfg(test)]
#[cfg(target_os = "windows")]
mod tests {
    #[test]
    fn dwm_corner_preference_enum_values_match_spec() {
        // Verify DwmCornerPreference enum values map to Microsoft's constants.
        assert_eq!(dwm_corner_preference_to_raw(DwmCornerPreference::Default), 0);
        assert_eq!(dwm_corner_preference_to_raw(DwmCornerPreference::DoNotRound), 1);
        assert_eq!(dwm_corner_preference_to_raw(DwmCornerPreference::Round), 2);
        assert_eq!(dwm_corner_preference_to_raw(DwmCornerPreference::RoundSmall), 3);
    }
}
```

### Linux Platform Tests

```rust
// src/platform/linux.rs
#[cfg(test)]
#[cfg(target_os = "linux")]
mod tests {
    use super::*;

    #[test]
    fn css_template_substitutes_radius() {
        let css = build_css_for_test(12.0, "0 8px 24px rgba(0,0,0,0.3)", 16, None);
        assert!(css.contains("border-radius: 12px"));
        assert!(css.contains("0 8px 24px rgba(0,0,0,0.3)"));
        assert!(css.contains("margin: 16px"));
    }

    #[test]
    fn css_template_includes_border_when_set() {
        let css = build_css_for_test(8.0, "none", 0, Some("1px solid #0002"));
        assert!(css.contains("border: 1px solid #0002"));
    }

    #[test]
    fn css_template_omits_border_when_none() {
        let css = build_css_for_test(8.0, "none", 0, None);
        assert!(!css.contains("border:"));
    }
}
```

---

## Manual Visual Tests

Visual tests are performed by a human on each target OS before a release. They are documented via a **visual test checklist** that the tester fills out with screenshots.

### Visual Test Checklist

For each target OS, verify:

| # | Criterion | Pass? | Screenshot |
|---|-----------|-------|------------|
| 1 | Main window has rounded corners at the specified radius | ⬜ | screenshots/<os>/01-main-corners.png |
| 2 | Main window has a visible drop shadow | ⬜ | screenshots/<os>/02-main-shadow.png |
| 3 | Modals/dialogs inside main window stay within rounded wrapper | ⬜ | screenshots/<os>/03-modal-contained.png |
| 4 | Maximizing the window removes corners and shadow cleanly | ⬜ | screenshots/<os>/04-maximized.png |
| 5 | Resize from corner/edge works and shadow tracks the new size | ⬜ | screenshots/<os>/05-resize.png |
| 6 | Snap Layouts (Win11) or snap-to-edge (Linux/macOS) behaves normally | ⬜ | screenshots/<os>/06-snap.png |
| 7 | Window drag from title bar area works | ⬜ | screenshots/<os>/07-drag.png |
| 8 | Multi-monitor drag + DPI change renders shadow correctly | ⬜ | screenshots/<os>/08-dpi.png |
| 9 | Window gets focus / loses focus shadow difference (if any) matches OS convention | ⬜ | screenshots/<os>/09-focus.png |
| 10 | No visual regressions compared to baseline screenshots | ⬜ | screenshots/<os>/10-regression.png |

### OS Target Matrix

The following OS + environment combinations must pass visual tests before v0.1.0 release:

| OS | Version | Compositor | Status |
|----|---------|------------|--------|
| macOS | 14 Sonoma | native | ⬜ |
| macOS | 15 Sequoia | native | ⬜ |
| macOS | 26 Tahoe | native | Pending hardware |
| Windows | 11 22621+ | DWM | ⬜ |
| Windows | 10 19045 | DWM | ⬜ |
| Linux | Fedora 40 / GNOME Wayland | Mutter | ⬜ |
| Linux | Ubuntu 24.04 / GNOME X11 | Mutter | ⬜ |
| Linux | Fedora KDE / KDE Wayland | KWin | ⬜ |
| Linux | Arch / Sway | wlroots | ⬜ |
| Linux | Void / XFCE + xfwm4 compositing | xfwm4 | ⬜ |
| Linux | Void / XFCE without compositing | — | ⬜ (fallback mode) |

### Handoff to Remote OS Testers

For visual tests on macOS and Windows when the developer only has a Linux machine, a handoff document is prepared at `docs/platform-notes/<os>.md` with:

- A step-by-step procedure for an AI agent to run on the target OS
- Expected visual results with reference screenshots
- Bug report template for anything that looks wrong
- Coordinates for auto-capturing screenshots via OS-specific tooling (`screencapture` on macOS, `Snipping Tool` / `nircmd` on Windows)

The remote tester runs `cargo run --example minimal`, follows the checklist, and commits the screenshots and any fix PRs back to the repo.

---

## CI Matrix

GitHub Actions workflow at `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    name: Check (${{ matrix.os }})
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
        with:
          components: rustfmt, clippy
      - uses: Swatinem/rust-cache@v2
      - name: Install Linux deps
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
            libappindicator3-dev librsvg2-dev libssl-dev
      - name: cargo check (default features)
        run: cargo check --workspace
      - name: cargo check (all features)
        run: cargo check --workspace --all-features
      - name: cargo check (no default features)
        run: cargo check --workspace --no-default-features

  test:
    name: Test (${{ matrix.os }})
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
      - uses: Swatinem/rust-cache@v2
      - name: Install Linux deps
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
            libappindicator3-dev librsvg2-dev libssl-dev
      - name: cargo test
        run: cargo test --workspace --all-features

  clippy:
    name: Clippy
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
        with:
          components: clippy
      - name: Install Linux deps
        run: |
          sudo apt-get update
          sudo apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
            libappindicator3-dev librsvg2-dev libssl-dev
      - name: cargo clippy
        run: cargo clippy --workspace --all-features -- -D warnings

  fmt:
    name: Format
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
        with:
          components: rustfmt
      - run: cargo fmt --check

  docs:
    name: Documentation
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
      - name: Install Linux deps
        run: |
          sudo apt-get update
          sudo apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
            libappindicator3-dev librsvg2-dev libssl-dev
      - name: cargo doc
        run: RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --all-features

  minimum-rust:
    name: Minimum Rust Version
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@1.77
      - name: Install Linux deps
        run: |
          sudo apt-get update
          sudo apt-get install -y libgtk-3-dev libwebkit2gtk-4.1-dev \
            libappindicator3-dev librsvg2-dev libssl-dev
      - name: cargo check MSRV
        run: cargo check --workspace --all-features
```

### Why Multi-Job Matrix Instead of Single Job

Splitting jobs by purpose (check, test, clippy, fmt, docs, MSRV) provides faster feedback: if `cargo fmt --check` fails, the developer sees it in 30 seconds instead of waiting for the full 15-minute test suite. Jobs run in parallel, so total wall-clock time is roughly the max of any single job.

---

## Coverage Targets

| Area | Target Coverage |
|------|-----------------|
| `config/` merge logic | 100% (every merge branch tested) |
| `config/` builder methods | 100% (every method invoked in a test) |
| `error.rs` | 80% (every variant constructed and `Display`'d) |
| `platform/macos.rs` | Compile-check only (cannot unit-test FFI without real NSWindow) |
| `platform/windows.rs` | Compile-check only |
| `platform/linux.rs` | ~50% (CSS template generation is unit-testable; GTK FFI is not) |
| `plugin.rs` + `apply.rs` | 80% (integration tests via mock_app) |

Measured via `cargo tarpaulin` in CI, uploaded to codecov.io via the CI workflow. Coverage is not a hard gate (platform FFI cannot be fully covered), but significant regressions should be visible in PR reviews.

---

## Test Infrastructure

### Fixtures

`tests/fixtures/tauri.conf.json` — a minimal Tauri config file referenced by integration tests.

### Helper Functions

```rust
// tests/common/mod.rs
pub fn build_test_app() -> tauri::App {
    tauri::test::mock_builder()
        .build(tauri::generate_context!("tests/fixtures/tauri.conf.json"))
        .expect("failed to build test app")
}

pub fn build_test_window(app: &tauri::App, label: &str) -> tauri::WebviewWindow {
    tauri::WebviewWindowBuilder::new(
        app,
        label,
        tauri::WebviewUrl::App("index.html".into()),
    )
    .decorations(false)
    .transparent(true)
    .shadow(true)
    .build()
    .expect("failed to build test window")
}
```

### Snapshot Testing (Optional)

For the CSS template output on Linux, use `insta` for snapshot testing:

```rust
#[cfg(target_os = "linux")]
#[test]
fn css_snapshot_for_default_linux_config() {
    let css = build_css_for_test(
        /* radius */ 8.0,
        /* box_shadow */ "0 0 0 1px rgba(0,0,0,0.12), 0 12px 32px 2px rgba(0,0,0,0.30), 0 2px 8px 0 rgba(0,0,0,0.20)",
        /* margin */ 16,
        /* border */ None,
    );
    insta::assert_snapshot!(css);
}
```

This catches accidental CSS template changes. Snapshots live in `tests/snapshots/` and are version-controlled.

---

## Summary Table

| Test Type | Tool | Runtime | Environment | Runs on |
|-----------|------|---------|-------------|---------|
| Unit tests | `cargo test` | <10s total | Any | Every push |
| Integration tests | `cargo test --test integration` | <30s | Any (mock Tauri) | Every push |
| Platform tests | `cargo test` (cfg-gated) | <10s | Real OS (via CI) | Every push |
| Clippy | `cargo clippy` | <30s | Linux (fastest) | Every push |
| Fmt | `cargo fmt --check` | <5s | Linux | Every push |
| Docs | `cargo doc` | <60s | Linux | Every push |
| Visual manual | Human eyes | Minutes | Real OS hardware | Before each release |
| Snapshot | `insta` | <5s | Any | Every push |

Total CI time for a push: ~5-8 minutes (parallel jobs). Release-gate visual tests: ~1-2 hours per OS.
