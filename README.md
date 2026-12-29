# atlas-069-superduper-dsp

**Jaw spring** · Pluck a jaw harp through a moving mouth cavity.

![Atlas 069 Jaw spring CLAP editor with Twist, Pluck, Twang and Body controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [fortunto2/superduper-dsp](https://github.com/fortunto2/superduper-dsp) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 37 Rust plugins (incl. Kubyz jaw-harp synth, Wind, granular) with MCP control

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-069-superduper-dsp/releases) page:

- **Linux (`x86_64`)**: `atlas-069-superduper-dsp-linux-x86_64.clap.tar.gz` — extract `atlas-069-superduper-dsp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-069-superduper-dsp-macos-arm64.clap.tar.gz` — extract `atlas-069-superduper-dsp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=69 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_069_superduper_dsp.so` to `atlas-069-superduper-dsp.clap`.
On macOS, package `target/release/libatlas_069_superduper_dsp.dylib` into `atlas-069-superduper-dsp.clap/Contents/MacOS/atlas-069-superduper-dsp`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
