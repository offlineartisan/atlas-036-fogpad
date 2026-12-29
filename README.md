# atlas-036-fogpad

**Frost chamber** · Feed pitch-shifted grains into a diffuse room.

![Atlas 036 Frost chamber CLAP editor with Hold, Pitch, Erode and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/fogpad](https://github.com/igorski/fogpad) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Freezing, filtering, pitch-shifting disintegrating reverb

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-036-fogpad/releases) page:

- **Linux (`x86_64`)**: `atlas-036-fogpad-linux-x86_64.clap.tar.gz` — extract `atlas-036-fogpad.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-036-fogpad-macos-arm64.clap.tar.gz` — extract `atlas-036-fogpad.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=36 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_036_fogpad.so` to `atlas-036-fogpad.clap`.
On macOS, package `target/release/libatlas_036_fogpad.dylib` into `atlas-036-fogpad.clap/Contents/MacOS/atlas-036-fogpad`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
