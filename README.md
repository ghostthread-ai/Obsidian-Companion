![Obsidian Companion for Contour](images/companion.png)

# Obsidian Companion

**Windows 11 x64** · Portable · .NET runtime included · Optional for Contour

Add hardware readings, a local forecast and Spotify controls to your Wallpaper Engine desktop. Choose which audio output drives the visualizers, or sync a colour scheme across screens. Contour’s clock, tracers and built-in media features work on their own.

[Contour on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861848564) · Steam may temporarily hide the listing during review.

[Releases](https://github.com/ghostthread-ai/Obsidian-Companion/releases) · [Installation and privacy](SETUP.md) · [Display setup](DISPLAYS.md) · [Release notes](CHANGELOG.md) · [Support](https://github.com/ghostthread-ai/Obsidian-Companion/issues)

> [!WARNING]
> **Unsigned preview.** Windows cannot verify the publisher. SmartScreen may warn or block the app. Keep security protections enabled. If unsure, skip the companion. [See the Windows warning, risks and privacy details](SETUP.md#windows-smartscreen).

## Get started

1. Open [official releases](https://github.com/ghostthread-ai/Obsidian-Companion/releases) and look for **Contour-Companion-win-x64.zip** under Assets. If no ZIP is listed, no public build is available. The “Source code” archives contain documentation only.
2. [Check the SHA-256 hash](SETUP.md#check-the-download). Discard the ZIP if the hash differs. Extract the whole archive into a folder you want to keep. Launch **Obsidian.Companion.exe** as a standard user.
3. Follow the [pairing guide with screenshots](SETUP.md#connect). In **Setup**, select **Copy code**. Open Contour’s properties in Wallpaper Engine and paste the eight digits into **Optional companion · Pairing code** within two minutes. Leave **Use Wallpaper Engine only** off.
4. After confirmation, clear the field. Repeat with a fresh code on any additional display that needs pairing. Startup is optional.

| Pair a screen | Choose a forecast location |
| --- | --- |
| ![Setup before generating a pairing code](images/setup.png) | ![Weather settings in Electric Ice](images/settings-ice.png) |

## On the desktop

<img src="images/contour.gif" alt="Contour’s moving seam light and audio spectrum" width="192" align="right">

**One download covers all displays.** Choose **Displays → Wallpaper per display** in Wallpaper Engine and apply Contour to one screen. Open **Monitor setup** in the companion to preview the panorama across landscape, portrait or stacked screens. **Apply to all screens** replaces each display’s wallpaper. [See screenshots for automatic and manual setup](DISPLAYS.md).

Want matching lighting with different widgets? Pair each display and choose **Sync via companion** in the wallpaper properties. [See the two- and three-screen instructions](DISPLAYS.md).

<br clear="right">

![Electric Ice with Spotify controls, the three-day forecast and hardware graphs expanded](images/electric-ice.png)

Hover to expand and click the pin to keep a panel open. Choose text, graphs or both for hardware. Temperature and clock availability depend on your devices and sensors. [See compatibility](SETUP.md#compatibility).

| Ninja Lime · compact | Void Violet · ultrawide |
| --- | --- |
| ![Ninja Lime with compact widgets](images/ninja-lime.png) | ![Void Violet across an ultrawide display](images/void-violet.png) |

*Wallpaper previews use sample playback, weather, audio and sensor data.*

![Monitor setup with equal-size displays at different resolutions](images/monitor-setup.png)

## Updates and privacy

Open **Updates** in the tray to see your version, check now or disable daily GitHub checks. Beta builds include beta updates. Downloads and installation are always manual. [How to update](SETUP.md#updates)

Pair only trusted wallpapers. The companion uses a local connection for media, audio levels and hardware data. Weather and update checks use external services. [Data and storage](SETUP.md#data)

## Troubleshooting

- **No Setup window** — Select the Fracture hexagon in the Windows tray and choose **Setup**.
- **Missing panels** — Check pairing, widget visibility on that display and the **Use Wallpaper Engine only** switch.
- **Silent visualizer** — Check the selected playback device. For Spotify only, play audio on this PC.

[Report an issue](https://github.com/ghostthread-ai/Obsidian-Companion/issues) with your Windows and companion versions, display layout and steps to reproduce. Issues are public. Keep pairing codes, bridge keys, app settings and personal details out of reports and screenshots.
