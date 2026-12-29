# atlas-106-hanaguitar

**Offset strings** · Change pickup and tone circuits on a guitar.

![Atlas 106 Offset strings CLAP editor with Pick, Pickup, Double and Tone controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Hanamauer/HanaGuitar](https://github.com/Hanamauer/HanaGuitar) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physically modeled offset electric guitar (P90 + humbucker topologies)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-106-hanaguitar/releases) page:

- **Linux (`x86_64`)**: `atlas-106-hanaguitar-linux-x86_64.clap.tar.gz` — extract `atlas-106-hanaguitar.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-106-hanaguitar-macos-arm64.clap.tar.gz` — extract `atlas-106-hanaguitar.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=106 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_106_hanaguitar.so` to `atlas-106-hanaguitar.clap`.
On macOS, package `target/release/libatlas_106_hanaguitar.dylib` into `atlas-106-hanaguitar.clap/Contents/MacOS/atlas-106-hanaguitar`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
