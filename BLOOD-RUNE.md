# Blood, Rune and a Linux Minecraft launcher

**Recommendation** — Prototype an instance picker in Blood’s `ui` and delegate launching to Prism. I found no official Blood binding for Rune in the two upstream revisions below. If Rune itself is required, use Rust for the UI. Sharing logic with Blood would require a separate process protocol or a custom FFI bridge.

## What actually runs

- [Blood](https://github.com/anomalyco/blood/tree/0b96acc233c41168fe9c81167ac85a6a164d8a07) compiles to native code and WebAssembly. Its [checklist](https://github.com/anomalyco/blood/blob/0b96acc233c41168fe9c81167ac85a6a164d8a07/pkg/ui/examples/checklist.blood) draws state with `ui.View` and handles messages in `on`. The [UI manifest](https://github.com/anomalyco/blood/blob/0b96acc233c41168fe9c81167ac85a6a164d8a07/pkg/ui/package.blood) compiles C hosts for Wayland/X11, wgpu/Vulkan and text. It declares no Rune dependency.
- [Rune](https://github.com/anomalyco/rune/tree/fe9b5cfd5409a32d66958d3ecad4645197ae2c75) is a separate pre-release Rust framework supporting Linux. Its [hello example](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/examples/hello/Cargo.toml) depends directly on the Rust crate. Pin a commit for development.

## Reproduce the upstream examples

Run in a fresh directory with Blood and Rust/Cargo available. These are source-based instructions, not local test results.

```sh
git clone https://github.com/anomalyco/blood.git
git -C blood checkout --detach 0b96acc233c41168fe9c81167ac85a6a164d8a07
(cd blood && blood build ui.smoke.main -o smoke && ./smoke --headless-render out.png --frames 2)
(cd blood && blood run ui.checklist.main)

git clone https://github.com/anomalyco/rune.git
git -C rune checkout --detach fe9b5cfd5409a32d66958d3ecad4645197ae2c75
(cd rune && cargo run -p hello)
```

[Blood’s Linux UI guide](https://github.com/anomalyco/blood/blob/0b96acc233c41168fe9c81167ac85a6a164d8a07/pkg/ui/README.md) requires Clang 19+, Vulkan, wgpu-native v29 and development files for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig. See its `BLOOD_CC` wrapper for a user-local wgpu installation. Fake-shell tests can pass without a renderer. Both PNG output and windows require one, and `ui.run` returns 2 if opening fails. External projects need `blood pkg add ui --allow-ffi --allow-callback blood_ui_live_relayout_cb`.

## Launcher scope

For a configured Prism install, use `prismlauncher --launch "INSTANCE_ID"` with an existing ID. Pass the ID as a separate process argument. The [Prism CLI](https://github.com/PrismLauncher/PrismLauncher/blob/40dc36e340238f6966c5f343d2ecd05712079fbc/launcher/Application.cpp#L317-L327) also accepts `--profile`, `--server` or `--world`. Leave Microsoft login, token storage, downloads, Java selection and game startup to Prism.

Blood warns of pre-alpha breaking changes, ownership-checker gaps and unaudited TLS and cryptography. Its Linux UI lacks screen-reader support, Wayland input methods and horizontal scrolling. The `ui.desktop` helpers for file dialogs and credential storage return `Unsupported` on Linux. These limit a standalone launcher, particularly one handling account credentials.

## Local verification on December 26, 2026

Blood 0.0.23 compiled the checklist example from Blood commit 3f31b982. The default build lacked a renderer and exited with code 2 on PNG export. Using the documented BLOOD_CC wrapper with [wgpu-native v29.0.1.1](https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1) unpacked in a temporary directory, the same example rendered two frames to an 800 × 700 PNG via Vulkan. This verified headless rendering only. No system libraries were installed.
