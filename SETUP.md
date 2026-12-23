# Obsidian Companion · Windows 11 x64 preview

Contour works in Wallpaper Engine by itself. This optional tray app adds CPU, GPU and memory readings, Spotify playback controls, source selection and local weather. The .NET runtime is included. This preview is unsigned.

## Connect

1. Extract the archive into a folder you want to keep. Run Obsidian.Companion.exe as your normal user. Only run builds from a source you trust.
2. The Setup window opens on first launch. Choose Copy code. You can reopen Setup from the Fracture hexagon in the Windows notification area.
3. Select Contour in Wallpaper Engine. Paste the eight digits into Optional companion · Pairing code within two minutes. Keep Use Wallpaper Engine only switched off. Wait for the confirmation, then clear the field.
4. Repeat with a fresh code on any screen that still needs pairing. A code works once. The wallpaper remembers the link in local browser storage where available.
5. To start quietly at sign-in, tick Start quietly when I sign in to Windows. Choose your weather location and audio source whenever you like. Click Done to close Setup. Skip for now also closes the guide and keeps the companion running.

The Audio source menu selects Spotify only, Windows default output or a particular playback device. Audio levels are analyzed in memory. A fixed device that disappears stays selected. Use Refresh after reconnecting it.

Startup is off by default. Change it anytime with Start when I sign in in the tray menu. It creates a shortcut in your Windows account’s Startup folder. Keep the extracted folder in place. If you move the app, run the new copy and enable startup again. Before uninstalling, switch off startup, choose Exit in the tray and remove the extracted files. To use the built-in media and audio listeners again, switch on Use Wallpaper Engine only.

## Colour schemes

Choose Ninja Lime, Electric Ice or Void Violet from the top of Settings or the tray menu under Colour scheme. Changes save immediately. Paired screens set to Follow companion update within a few seconds. In Wallpaper Engine you can override each screen with a preset or Custom seam colour. Unpaired displays use the custom colour in Follow mode.

## Compatibility

No third-party hardware monitor or extra driver is required for basic readings. CPU clock is an estimate. CPU temperature is optional and appears when an existing LibreHardwareMonitor WMI provider exposes CPU Package. NVIDIA device 0 can supply load, clock and temperature through NVML. Other configurations use the busiest available Windows GPU engine for load. On hybrid systems that can be a different adapter. Missing sensors display a dash or utilization. No sensor logs are created or managed.

## Data

The companion listens on 127.0.0.1 port 47831. Pair only a wallpaper you trust. Paired pages can read hardware, weather and media data, access frequency levels and control Spotify. Never share your local app data or wallpaper browser storage. Settings and the private bridge key live in %LOCALAPPDATA%\ObsidianContour. Exit the app and remove bridge.key to invalidate existing links before starting it again.

Town searches go to Open-Meteo. German postal code searches use Zippopotam.us first. Forecasts use the town coordinates and time zone. No town is configured initially. Weather by Open-Meteo (https://open-meteo.com/), location data by GeoNames (https://www.geonames.org/) and Zippopotam.us (https://api.zippopotam.us/). Attribution license https://creativecommons.org/licenses/by/4.0/

The redistribution notices are in Notices. Windows SDK components include Microsoft.Windows.SDK.NET and WinRT.Runtime from Microsoft.Windows.SDK.NET.Ref. See https://aka.ms/WinSDKLicenseURL.
