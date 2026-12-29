# atlas-069-superduper-dsp

**Jaw spring** · Pluck a jaw harp through a moving mouth cavity.

![Atlas 069 Jaw spring Kiln Ceramic CLAP editor with Twist, Pluck, Twang and Body controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [fortunto2/superduper-dsp](https://github.com/fortunto2/superduper-dsp) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Kiln Ceramic UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 37 Rust plugins (incl. Kubyz jaw-harp synth, Wind, granular) with MCP control

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-069-superduper-dsp/releases) page:

- **Linux (`x86_64`)**: `atlas-069-superduper-dsp-linux-x86_64.clap.tar.gz` — extract `atlas-069-superduper-dsp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-069-superduper-dsp-macos-arm64.clap.tar.gz` — extract `atlas-069-superduper-dsp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Kiln Ceramic** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
