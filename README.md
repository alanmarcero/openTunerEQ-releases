# openTunerEQ

Five-band equalizer with note-snapped frequency controls, a Vicanek matched analog filter engine, per-band dynamic EQ and drive, and a live audio analyzer.

[Download latest release](https://github.com/alanmarcero/openTunerEQ-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openTunerEQ main editor and live spectrum analyzer](docs/screenshots/preview.png)

## Features

- Five independent bands covering 20 Hz to 20 kHz, -24 to +24 dB gain, Q from 0.1 to 18, per-band dynamic range (-24 to +24 dB), and per-band drive (0% to 100%).
- Seven filter shapes per band: Bell, Low shelf, High shelf, High pass, Low pass, Notch, and Band pass, with 12, 24, 48, and 96 dB/oct cut slopes.
- Vicanek matched analog filter engine with selectable Symmetric Q, Constant Q, and Proportional Q laws on Bell filters.
- Per-band Stereo, Left, Right, Mid, and Side placement, with optional Phase align all-pass matching for one-sided cuts.
- Chromatic note snapping with an interactive piano strip, adjustable A4 reference (400.0 to 480.0 Hz), sharp/flat spelling, and semitone stepping. Turn snapping off for continuous Hz tuning with nearest-note and cents readout.
- Global EQ gain scale (0% to 200%), auto-gain compensation, band solo monitoring, dynamic threshold (-60 to 0 dB), output trim (-24 to +12 dB), and zero-latency processing on mono and stereo tracks.
- Built-in Spectrum, Bars, and Spectrogram analyzer with Before/After EQ tapping, Freeze, Slow/Medium/Fast release, and 0 to 6 dB/oct tilt.
- Undo/Redo, A/B comparison slots, right-click MIDI CC mapping per parameter, 11 factory presets (Flat, Low-end cleanup, Kick punch, Vocal presence, Hat air, Off-beat notch, Side high-pass, Mid focus, Warm lows, Harshness tame, and Side air), and user preset management with search and favorites.

## Screenshots

Shaped multi-band curve with a dashed Side (`S`) band response:

![openTunerEQ shaped EQ curve with side placement](assets/native-ui-bars.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `openTunerEQ-Windows-x64.zip` from the [latest release](https://github.com/alanmarcero/openTunerEQ-releases/releases/latest).
2. Extract `openTunerEQ.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Optionally extract the standalone executable to any folder and run it directly.
4. Rescan plugins in your DAW.

Standard plugin folders if building or installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS | AU | `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3 | `~/.vst3/` |

## Platform status

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 binaries (`VST3` and `Standalone`); macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first launch. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/openTunerEQ](https://github.com/alanmarcero/openTunerEQ).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
