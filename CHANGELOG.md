# Obsidian Companion release notes

[Published downloads](https://github.com/ghostthread-ai/Obsidian-Companion/releases) · [Setup and updates](SETUP.md)

## v0.1.0-beta.2

- Read CPU package temperature from a local LibreHardwareMonitor web server without recording sensor logs. [Setup and network precautions](SETUP.md#optional-cpu-temperature).
- Choose an existing LibreHardwareMonitor or iCUE CPU Package log and see connection diagnostics in the tray menu.
- Use the updated Contour wallpaper for individual Spectrum settings, 12- or 24-hour time, an optional compact date and smoother pointer lighting.

## v0.1.0-beta.1 · 2026-12-23

First Windows 11 x64 portable preview for Contour.

- Pair displays with one-time codes and optionally start quietly at sign-in.
- Preview and apply one panorama across mixed resolutions, stacked displays and portrait screens. Optionally restore the layout on restart.
- [Sync paired displays](DISPLAYS.md) from Wallpaper Engine. Follow style alone or include widgets, with a separate panorama position on each screen.
- Show CPU, GPU and memory readings, with temperatures where supported.
- Control Spotify playback and choose Spotify, the Windows default output or a playback device for visualization.
- Pick a town, a temperature unit and a shared colour scheme.
- Check GitHub for updates automatically or from the tray. Download and installation remain manual.

### Known limitations

The executable is unsigned. Windows may block it. CPU temperature needs a compatible existing sensor provider. On hybrid systems Windows GPU load may reflect a different adapter. Spotify-only visualization needs local playback. Weather requires an internet connection.
