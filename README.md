# Trispr Flow (deprecated)

> [!WARNING]
> **This project is deprecated and no longer maintained.** It has been replaced by **[Trispr Flow Lite](https://github.com/Trissilein/Trispr_Flow_Lite)**: a leaner rewrite with the same local dictation, a signed installer and built-in updates.
> Download the current version: [Trispr Flow Lite releases](https://github.com/Trissilein/Trispr_Flow_Lite/releases/latest).

---


> Offline-first dictation and system-audio transcription with local Ollama refinement.

[![Version](https://img.shields.io/badge/version-0.10.0-blue.svg)](CHANGELOG.md)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)](https://github.com/Trissilein/Trispr_Flow/releases)
[![macOS](https://img.shields.io/badge/macOS-planned-lightgrey?style=flat&logo=apple)](ROADMAP.md)
[![Notices](https://img.shields.io/badge/license-notices-blue.svg)](THIRD_PARTY_NOTICES.md)

## What Is Trispr Flow

Trispr Flow is a desktop dictation app built with Tauri + Rust + TypeScript.
It is designed for local-first transcription and editing workflows:

- microphone capture (PTT / VAD)
- system-audio transcription (WASAPI loopback)
- local post-processing
- optional refinement with a local Ollama model (no cloud providers)
- custom vocabulary with auto-learn
- export + session history for recovery and auditability

## Current Release

- Current app line: `v0.10.0`
- Packaging: Windows installer in two variants (`mini`, `full`), unsigned
- Current focus: **lean core** (dictation, Ollama refinement, history, vocabulary). The 2026-11-02 lean-down removed cloud providers, LM Studio/Oobabooga, TTS/Piper, video generation, the assistant, GDD/Confluence, task capture and benchmarks (see [CHANGELOG.md](CHANGELOG.md))

Release details:
- [CHANGELOG.md](CHANGELOG.md)
- [ROADMAP.md](ROADMAP.md)

## Capabilities

### Transcription
- GPU-accelerated local Whisper runtime with CPU fallback
- Microphone and system-audio capture
- Continuous dump pipeline for crash-safe transcript continuity
- Multi-language workflows with language hint/pinning

### Refinement
- Local-first refinement pipeline
- Managed Ollama runtime flow (detect/install/start/verify)
- Curated catalog of three models: Gemma 4 E4B (recommended), Gemma 4 E2B, Qwen 3.5 4B
- Runtime version list with install, switch and replace-with-test
- Prompt presets + custom prompt support

### Output and Organization
- Session history and search
- Chapter/topic support
- Export formats: TXT / Markdown / JSON
- Live dump + restore workflows

### Modules (Managed)
- Optional on-demand packages (for example the Opus export sidecar) through the Modules Hub
- Removed: GDD/Confluence, TTS/Piper, video generation, assistant

## Quick Start

### Users
1. Download the latest release from [GitHub Releases](https://github.com/Trissilein/Trispr_Flow/releases).
2. Choose an installer variant:
   - `TrsprFlw.v<version>.mini.exe` (small; the setup wizard downloads the speech engine and models on first start)
   - `TrsprFlw.v<version>.full.exe` (CUDA + Vulkan speech engines bundled; the setup wizard only downloads models)
3. The installers are unsigned: in Windows SmartScreen click **More info**, then **Run anyway**.
4. The setup wizard installs the local Ollama runtime and models for AI refinement (skippable); later via **AI Refinement** in-app.

Details: [docs/INSTALLER_VARIANTS.md](docs/INSTALLER_VARIANTS.md).

### Quick start (dev checkout)
Double-click `start-trispr-flow.vbs` in the repo root. It runs `npm run dev` with no console window, rebuilds changed code on its own and exits quietly if Trispr Flow is already running.

### Developers (Windows)
```bat
git clone https://github.com/Trissilein/Trispr_Flow.git
cd Trispr_Flow
scripts\windows\FIRST_RUN.bat
```

Compatibility wrappers remain in root (`FIRST_RUN.bat`, `rebuild-installer.bat`, `build-quantize.bat`).

Installer build/upload shortcuts:
- `build_installers.bat` (build `mini` + `full`)
- `upload_release_assets.bat -Tag vX.Y.Z -CreateReleaseIfMissing -Clobber` (upload the `mini`/`full` assets for that tag via GitHub CLI)

## Status and Roadmap

| Version  | Status      | Focus                                                      |
| -------- | ----------- | ---------------------------------------------------------- |
| `v0.7.0` | Released    | Stable baseline for local-first transcription              |
| `v0.7.1` | Released    | Stabilization, UX consistency, reliability hardening       |
| `v0.7.2` | Released    | Repo cleanup, Ollama hardening, WebView recovery watchdog  |
| `v0.7.3` | Released    | UI redesigns, vocabulary learning, casing bug fix          |
| `v0.7.4` | Released    | Release runtime hydration and installer path normalization |
| `v0.7.5` | Released    | Release-pipeline hardening for clean GitHub runners        |
| `v0.8.0` | Released    | Block A release-gate closure (assistant phase)             |
| `v0.8.1` | Released    | CUDA multi-arch fat-binary, whisper-server build target    |
| `v0.8.2` | Released    | CUDA runtime DLL bundling, ASR language controls           |
| `v0.8.3` | Released    | CUDA 13 migration, runtime seed asset (GDD package, since removed) |
| `v0.8.4` | Not tagged  | GPU-load gate, Vulkan installer validation                 |
| `v0.9.0` | Released    | Lean-down, OLED theme, per-process VRAM panel              |
| `v0.9.1` | Released    | Dead-code sweep, managed-only installer, vocab-cleanup throttle |
| `v0.10.0` | Current    | Lean-down 2, mini + full installers, in-app speech-engine download |

Canonical planning docs:
- [ROADMAP.md](ROADMAP.md)

## Dependencies

Core runtime dependencies:
- [Tauri 2](https://tauri.app/)
- [Rust](https://www.rust-lang.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp)
- [Ollama](https://ollama.com/) (optional for local refinement)
- FFmpeg with `libopus` support (for OPUS pipeline)

Dependency and policy docs:
- [docs/DEPENDENCY_POLICY.md](docs/DEPENDENCY_POLICY.md)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## Documentation Entry Points

- [READ_ME_FIRST.md](READ_ME_FIRST.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
- [docs/APP_FLOW.md](docs/APP_FLOW.md)
- [docs/FRONTEND_GUIDELINES.md](docs/FRONTEND_GUIDELINES.md)
- [docs/SECURITY.md](docs/SECURITY.md)
- [docs/SCOPE.md](docs/SCOPE.md)

## Acknowledgements

Trispr Flow builds on the work of the open-source ecosystem, especially:
- whisper.cpp contributors
- Ollama contributors
- Tauri and Rust communities
- FFmpeg project maintainers

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution details.

## Contributing

Contribution process and housekeeping requirements:
- [CONTRIBUTING.md](CONTRIBUTING.md)
