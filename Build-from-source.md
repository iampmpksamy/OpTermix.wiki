# Build from source

## Windows

Prerequisites: Rust 1.95.0, Visual Studio Build Tools (MSVC), Zig 0.16.0 and libclang (in `.tools/`), .NET SDK (WiX for the installer).

```powershell
. .\scripts\rea-env.ps1
cargo build --locked --release                                       # target\release\herdr-app.exe (packaged as optermix-desktop.exe)
cargo build --locked --release --manifest-path connector/Cargo.toml  # optermix-connector.exe
pwsh -NoProfile -File packaging\windows\build-msi.ps1                # dist\OpTermix-<v>-x64.msi and .zip
```

## Linux (Ubuntu 24.04 x86-64)

Rust 1.95.0, Zig 0.16.0, clang 18 / libclang-18 and the X11, xkbcommon, Wayland, Vulkan, fontconfig and freetype dev packages ([LINUX-BUILD-REQUIREMENTS.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-BUILD-REQUIREMENTS.md)).

```sh
git submodule update --init --recursive
bash scripts/build-linux.sh
cargo build --locked --release --manifest-path connector/Cargo.toml
python3 scripts/package-linux.py --core-dir .tools/vendor-core-linux/0.1.22 \
  --core-sha256 b8a6ed378e1c8be04452aa23cf12ddec87f1479627d6b4f9ed7ab65abe8f619f --output dist/linux
```

## Android

A Gradle project in `android/` (Kotlin, Jetpack Compose); it needs an Android SDK and NDK, and Zig 0.16.0 for the terminal engine:

```sh
cd android && ./gradlew assembleDebug testDebugUnitTest lintDebug
```

Details: [ANDROID-APP.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/ANDROID-APP.md#building-it-developers)

## Hub

`deployment/self-host/install.sh` builds the Hub image from the checkout: [[Self-hosted Hub|Self-hosted-Hub]].

## Docs for contributors

[ARCHITECTURE.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/ARCHITECTURE.md) · [HUB-ARCHITECTURE.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/HUB-ARCHITECTURE.md) · [RELEASE.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/RELEASE.md) · [CI-CD-PIPELINE.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/CI-CD-PIPELINE.md) · [SECURITY.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SECURITY.md) · [mods](https://github.com/iampmpksamy/OpTermix/blob/main/docs/mods.md)
