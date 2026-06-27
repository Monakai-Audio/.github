# Monakai Audio Open-Core

Welcome to the open-source home of [Monakai Audio](https://monakaiaudio.com).
We build VST3 audio plugins for music producers, and this organization shares
the non-proprietary tooling that powers them.

## Repositories

| Repo | Description |
|------|-------------|
| [**build-tools**](https://github.com/monakai-audio/build-tools) | CMake scripts, JUCE project templates, cross-platform build configs, and PowerShell helpers for Windows, Ubuntu, and macOS. |
| [**midi-utils**](https://github.com/monakai-audio/midi-utils) | Generic C++ MIDI utilities: message handlers, CC mapping, and note event processors. |
| [**ui-kit**](https://github.com/monakai-audio/ui-kit) | Reusable, style-agnostic JUCE UI components: knobs, sliders, meters, and waveform displays. |
| [**docs**](https://github.com/monakai-audio/docs) | Build guides, JUCE setup tutorials, CMake troubleshooting, and contribution guidelines. |

## What Is Open-Core?

Monakai Audio follows an **open-core** model: the build infrastructure,
generic utilities, and reusable UI components are open-sourced under the MIT
License, while our premium DSP, preset banks, synthesis algorithms, and brand
assets remain proprietary.

> **Proprietary notice:** DSP algorithms, premium preset banks, synthesis
> algorithms, and Kai/Monakai brand assets remain proprietary to Monakai Audio.

## Getting Started

- Read the launch announcement on [monakaiaudio.com](https://monakaiaudio.com/announcing-monakai-open-core.html).
- Visit the [open-source hub](https://monakaiaudio.com/open-source.html).
- Browse the [docs](https://github.com/monakai-audio/docs) repository for build
  guides and contribution guidelines.

## Contributing

We welcome contributions that improve build systems, add platform support,
extend generic MIDI or UI utilities, or improve documentation. Please see the
[Contributing Guide](https://github.com/monakai-audio/docs/blob/main/docs/contributing.md)
and each repository's `CODE_OF_CONDUCT.md` before opening a pull request.

## License

All repositories in this organization are released under the
[MIT License](https://github.com/monakai-audio/build-tools/blob/main/LICENSE)
unless otherwise noted.
