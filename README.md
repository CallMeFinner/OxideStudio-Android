<p align="center">
  <img src="assets/icons/rustudio-256.png" width="128" alt="Oxide Studio icon">
</p>

<h1 align="center">Oxide Studio</h1>

<p align="center">
  <b>A native Android editor for Roblox places, written in Rust.</b>
</p>

> Oxide Studio is an independent fork. It builds on the work of
> [rippelz](https://github.com/rippelz) and the
> [rustudio-org/rustudio](https://github.com/rustudio-org/rustudio) project
> (the PC version), and on the
> [Rustudio-Android](https://github.com/GoyDevv/Rustudio-Android) port.
> Please check out and support the upstream projects too.

Open, edit and save Roblox places, press Play and run them with real Luau,
physics, characters, touch controls and GUIs, directly on your Android device.

Oxide Studio is a beta/prototype on Android, but it gives you a portable
editor for your Roblox places in your pocket.

![Editing a place in Oxide Studio on Android](docs/images/android-editor.jpg)

![Playing a test place in Oxide Studio](docs/images/play.png)

> Contributions are welcome. **Please read [CONTRIBUTING.md](CONTRIBUTING.md)
> before contributing** so your PR follows the architecture, mobile rules and
> test checklist.

## Features

- **Android mobile UI:** Native Vulkan/GLES3 mobile build with touch-friendly floating, collapsible panels for Explorer, Properties, Output and Toolbox.
- **Touch controls:** Edit-mode virtual joystick, touch-look camera controls and pinch-to-zoom, with multi-touch isolation so UI panels never leak into 3D navigation.
- **Graphics and performance:** User-controlled graphics settings with native Vulkan 1.1+ and OpenGL ES 3.0+ backends, tile-memory optimized render passes, SSAO, shadows and a live performance overlay (see [docs/ANDROID.md](docs/ANDROID.md)).
- **Editor:** Explorer, Properties, Output, script tabs, move/scale/rotate tools with drag duplication and selection rotation, pop-out panels, terrain brushes, threaded generation, and undo/redo.
- **Files:** `.rbxl` / `.rbxlx` places and `.rbxm` / `.rbxmx` models, plus project folders (`*.project.json` with Rojo/Argon sync rules, `sourcemap.json`).
- **Roblox destinations:** Save to Roblox As and Publish As using your signed-in account. Browse personal, shared and group experiences in a searchable grid.
- **Toolbox and plugins:** Search the Creator Store, your Inventory, Recent and Creations; insert models, meshes, images and audio, and run Roblox Studio plugins.
- **Play / Run:** Run places with separate server and client, remotes, a physics solver, R15/R6 characters with climbing and held jump, sounds, tweens, and 2D/3D GUIs.
- **Luau:** Real Luau VM with extensive engine API coverage (see [docs/ENGINE-GAPS.md](docs/ENGINE-GAPS.md)).
- **Roblox account:** Open your cloud places, load assets and avatars, use DataStores, and join Team Create sessions.

## Download and install

Prebuilt APKs are available on the
[Releases page](https://github.com/CallMeFinner/OxideStudio-Android/releases).
The universal APK carries `arm64-v8a` (64-bit phones and tablets),
`armeabi-v7a` (32-bit ARM devices), `x86_64` (emulators and Chromebooks) and
`x86` (32-bit x86 emulators and devices); Android installs the best match for
the device.

### Installing the APK

- **On device:** Download `rustudio-android-arm64-v8a.apk` to your phone or tablet and open it to install.
- **Via ADB:**
  ```bash
  adb install rustudio-android-arm64-v8a.apk
  ```
- For Android emulators on PC, install `rustudio-android-x86_64.apk` (or the universal APK, which also covers 32-bit `x86` images).

### Building from source

To build the Android APK from source, you need a stable Rust toolchain (1.95+) and an Android NDK/SDK setup:

```bash
# Add Android target
rustup target add aarch64-linux-android

# Install xbuild
cargo install xbuild

# Build release APK
CARGO_PROFILE_RELEASE_LTO=thin x build -p rustudio-android --platform android --arch arm64 --format apk --release
```

xbuild builds `arm64` and `x64` only. The 32-bit libraries (`armeabi-v7a`, `x86`) are built with the NDK directly and added to that APK:

```bash
export ANDROID_NDK_HOME=/path/to/android-ndk
APK=target/x/release/android/rustudio-android.apk tools/android/build-32bit.sh armeabi-v7a x86
```

The script writes `librustudio_android.so` for each ABI under `target/android-32bit/<abi>/` and, with `APK` set, a `*-multiabi-unsigned.apk` that still has to be zip-aligned and signed ([docs/ANDROID.md](docs/ANDROID.md)).

Detailed instructions for Android NDK/SDK setup, touch input architecture and device debugging are in [docs/ANDROID.md](docs/ANDROID.md).

> The crate and build target names still say `rustudio-android`. That is the
> upstream code name, and it does not affect how the app is named for users.

## Platforms

| Platform | Target architecture | Graphics API | Status |
|---|---|---|---|
| Android physical devices | `arm64-v8a` | Vulkan 1.1+ / OpenGL ES 3.0+ | Supported |
| Android physical devices (32-bit) | `armeabi-v7a` | Vulkan 1.1+ / OpenGL ES 3.0+ | Supported (no Turnip/PanVK driver swap, no Luau native code) |
| Android emulator | `x86_64` | Vulkan / OpenGL ES 3.0+ | Supported |
| Android emulator / devices (32-bit) | `x86` | Vulkan / OpenGL ES 3.0+ | Supported (no Luau native code) |

## Signing in

Everything works signed out. To open your cloud places or load private assets,
sign in with your Roblox session: tap the account button at the top right and
choose **Sign in with your browser** (Oxide Studio displays a code that you
confirm on roblox.com in your mobile browser), or supply a `.ROBLOSECURITY`
cookie. Details are in [docs/AUTH.md](docs/AUTH.md).

> **Warning:** A `.ROBLOSECURITY` cookie gives full access to your Roblox
> account. Never share it, never paste it into anything you don't trust, and
> prefer the browser sign-in. Use of your account is subject to Roblox's Terms
> of Use.

## Credits and acknowledgements

- Original PC project: [rippelz](https://github.com/rippelz) and [rustudio-org/rustudio](https://github.com/rustudio-org/rustudio).
- Android port this fork is based on: [GoyDevv/Rustudio-Android](https://github.com/GoyDevv/Rustudio-Android).
- See [CREDITS.md](CREDITS.md) for full asset attributions, licenses and vendored crate references.

## Contributing

Interested in contributing? **Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.** It covers Android build setup, mobile engineering rules, required test checklists and pull request guidelines.

## Docs

- [docs/ANDROID.md](docs/ANDROID.md): Android build, touch controls and mobile architecture.
- [CONTRIBUTING.md](CONTRIBUTING.md): How to contribute, mobile/graphics rules and the PR checklist.
- [docs/DEVELOPING.md](docs/DEVELOPING.md): Workspace layout, command-line options and tests.
- [docs/MECHANICS.md](docs/MECHANICS.md): Every tuning number and where it comes from.
- [docs/ENGINE-GAPS.md](docs/ENGINE-GAPS.md): Missing Luau engine API tracker.
- [docs/TEAMCREATE.md](docs/TEAMCREATE.md): Team Create protocol and networking.

## Roblox Terms of Use and compliance policy

We respect Roblox's Terms of Use and **do not tolerate** rule-breaking,
unauthorized live-server Roblox clients, game ripping (`saveinstance`), or
anti-cheat/DRM circumvention. This repository is for legitimate local editing,
local Play testing and authorized Roblox Cloud / Team Create workflows. We do
not support or associate with forks or contributors that violate Roblox's
Terms of Use.

## Not affiliated

Oxide Studio is an independent project. It is not made, endorsed or supported
by Roblox Corporation. "Roblox" and "Roblox Studio" are trademarks of Roblox
Corporation. Oxide Studio is also not affiliated with Oxide Computer Company or
Oxide Games, and the name is unrelated to their products.

This repository does not redistribute Roblox Studio or its content. Studio's
built-in content (fonts, textures, avatar parts, `ReflectionMetadata.xml`) is
downloaded from Roblox's CDN on first launch and is never redistributed here.

## License

GNU General Public License v3.0 (`GPL-3.0-only`, see [LICENSE](LICENSE)),
matching upstream [rustudio-org/rustudio](https://github.com/rustudio-org/rustudio).
**Oxide Studio is not dual-licensed under MIT**: all Oxide Studio
modifications, the Android port code and distributed builds are governed by
`GPL-3.0-only`. [LICENSE-MIT](LICENSE-MIT) is retained solely to satisfy the
original upstream MIT copyright and permission notice requirement for the
pre-fork baseline; vendored crates in `vendor/` keep their own licenses.

If you distribute APKs, the GPL requires you to make the matching source code
available to the people who receive them.
