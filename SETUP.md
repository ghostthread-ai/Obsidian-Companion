# Obsidian Companion · Windows 11 x64 preview

Contour works in Wallpaper Engine by itself. This optional tray app adds CPU, GPU and memory readings, Spotify playback controls, source selection and local weather. The .NET runtime is included.

> **Unsigned Windows preview.** Windows cannot verify the publisher of `Obsidian.Companion.exe`. SmartScreen may warn or block the app. Keep Windows security protections enabled. If you are unsure, skip the companion and use Contour on its own.

## Check the download

[See the illustrated Windows warning guide](#windows-smartscreen).

Only use [official GitHub releases](https://github.com/ghostthread-ai/Obsidian-Companion/releases). Before extracting the ZIP, open PowerShell in your download folder and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Contour-Companion-win-x64.zip
```

Compare the full hash with the SHA-256 value on that release page. If it differs, discard the ZIP. A match confirms the file matches the release. It does not verify the publisher or guarantee safety.

## Windows SmartScreen

**Why the warning appears.** We distribute this preview without a code-signing certificate. Windows cannot verify who published it, and a new build may have little download history. A reputation warning alone doesn't establish whether a file is safe. Running a malicious copy could expose or change files your account can access.

**What we ship.** The companion is an optional portable tray app. We include no ads, bundled offers or usage analytics. It runs under your Windows account and starts at sign-in only if you opt in. Audio analysis stays in memory. Trusted paired wallpapers can read hardware and media data and control Spotify. Update checks contact GitHub. Weather searches and forecasts share location details with Open-Meteo and, for German postcode searches, Zippopotam.us. [Read about data and storage](#data).

**Before opening the app**, check the ZIP against the official release above. Extract the entire archive and open `Obsidian.Companion.exe` as a standard user. If Windows shows an unrecognized-app warning, review it carefully. These illustrations show one common layout. Wording and available buttons vary.

| 1 · Review the warning | 2 · Check the details |
|---|---|
| <img src="images/smartscreen-1.png" width="420" alt="SmartScreen illustration with More info highlighted below Windows protected your PC."> | <img src="images/smartscreen-2.png" width="420" alt="Expanded illustration showing Obsidian.Companion.exe, Unknown publisher and both launch choices."> |
| Select **More info** to inspect the file details. | Expect **Obsidian.Companion.exe** and **Unknown publisher**. Anyone can copy a filename. |

**Your choice.** Only choose **Run anyway** if Windows offers it, the official ZIP hash matches, you trust the release and you accept the risk. Otherwise choose **Don’t run**. Contour works without the companion.

**Stop** if antivirus reports a threat, the file differs, administrator access is requested or Windows blocks the app. Keep security protections enabled. If unsure, [report the issue](https://github.com/ghostthread-ai/Obsidian-Companion/issues) without sharing pairing codes or private data.

Microsoft explains [SmartScreen reputation](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation) and [Smart App Control](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions).

## Connect

Extract the ZIP into a folder you want to keep. Open Wallpaper Engine, choose the display you want to pair and select **Obsidian · Contour** under **Installed**.

### 1. Copy the code in Obsidian Companion

If the companion is closed, open **Obsidian.Companion.exe** as your normal Windows user. In **Connect Contour**, click **Copy code**. The eight digits are now on your clipboard. If the companion is already running, click its hexagon in the Windows notification area and choose **Setup**.

<img src="images/setup.png" width="520" alt="Obsidian Companion Setup. The lime Copy code button is to the right of Ready to pair.">

### 2. Open the pairing section in Wallpaper Engine

In the settings panel on the **right** of Wallpaper Engine, scroll past **Colour scheme** and click the arrow beside **Companion · pairing**.

### 3. Paste within two minutes

Leave **Use Wallpaper Engine only** unchecked. Click the empty box beside **Optional companion · Pairing code** and press **Ctrl+V**. If the box is missing, uncheck **Use Wallpaper Engine only** to reveal it.

| 2 · Expand this section | 3 · Paste in the highlighted box |
| --- | --- |
| <img src="images/pair-group.png" width="315" alt="Collapsed Companion · pairing section below the colour settings. Click its right arrow."> | <img src="images/pair-input.png" width="315" alt="Expanded pairing section with Use Wallpaper Engine only unchecked and the empty pairing field highlighted."> |

### 4. Check the connection

Wait for **Companion connected** on the wallpaper or **Contour connected** in Setup. Then clear the pairing field, click **OK** in Wallpaper Engine and **Done** in Setup. The companion stays in the tray.

**Expired code or another display?** Clear the old field first. Copy a fresh code in Setup and repeat on the screen that needs pairing. Each code works once. Keep it private. Contour remembers the connection when local browser storage is available.


The Audio source menu selects Spotify only, Windows default output or a particular playback device. Audio levels are analyzed in memory. A fixed device that disappears stays selected. Use Refresh after reconnecting it.

Startup is off by default. Change it anytime with Start when I sign in in the tray menu. It creates a shortcut in your Windows account’s Startup folder. Keep the extracted folder in place. If you move the app, run the new copy and enable startup again. Before uninstalling, switch off startup, choose Exit in the tray and remove the extracted files. To use the built-in media and audio listeners again, switch on Use Wallpaper Engine only.

## Multiple displays

[Follow the illustrated automatic and manual setup guide](DISPLAYS.md).

In Wallpaper Engine choose **Wallpaper per display**. Apply the updated Contour project to one screen. In the companion, open **Monitor setup** from Setup or the tray. Check the preview and select **Apply to all screens**. This changes every screen's wallpaper. If automatic detection fails, use **Choose project** to select Contour's project.json. Keep the project in its original folder.

Windows positions handle staggered, stacked and rotated displays. For matching physical screens with different resolutions, try **Align equal-size screens**. If the order differs, click two tiles to swap them and apply again. After moving or rotating a monitor, use **Refresh** and reapply. **Restore on restart** remembers the layout locally. It only reapplies the crop when the companion and Wallpaper Engine are running with the same displays and Contour projects. Uncheck it to forget the saved plan. If Wallpaper Engine opens Safe Start, restore the previous wallpapers first. Allow about 12 seconds for the layout to return. A manual wallpaper reload may require reapplying the layout.

For manual setup, apply the same Contour item to each display in Wallpaper Engine. Choose **Wallpaper per display**, then set **Display position** on each screen in physical left-to-right order. Turn on **Show screen setup guide** for a diagram.

Pair each screen separately. For optional live sync, select **Share this screen’s settings** on one display under **Sync via companion**. Other displays can follow style alone or style and widgets. Select **Independent** to restore local values. Sharing uses the local companion and keeps the selected visual settings in memory for up to 30 seconds after the source stops sending. Display positions, pairing and pins stay local.

## Updates

Open **Updates** from the tray to see the installed version, select **Check now** or turn off **Check daily**. Automatic checks start after one minute and repeat about every 24 hours. If GitHub is unreachable the app retries later. GitHub receives a public release request with the app version and your IP address. This request includes no pairing code, hardware readings, audio, track or weather data.

Beta builds follow newer betas and stable releases. Stable builds follow stable releases only. A new release triggers one tray notification. You can also find the link in **Updates** if Windows silences notifications. The app never downloads or installs an update automatically.

To update, open the GitHub release and verify the new ZIP as described above. Choose **Exit Obsidian Companion** in the tray, extract the new files to the same folder and launch the app again. Your settings and wallpaper pairing stay in your Windows profile. Keep the path unchanged if you use startup.

## Colour schemes

Choose Ninja Lime, Electric Ice or Void Violet from the top of Settings or the tray menu under Colour scheme. Changes save immediately. Paired screens set to Follow companion update within a few seconds. In Wallpaper Engine you can override each screen with a preset or Custom seam colour. Unpaired displays use the custom colour in Follow mode.

## Compatibility

No third-party hardware monitor or extra driver is required for basic readings. CPU clock is an estimate. NVIDIA device 0 can supply load, clock and temperature through NVML. Other configurations use the busiest available Windows GPU engine for load. On hybrid systems that can be a different adapter. Missing sensors display a dash or utilization.

### Optional CPU temperature

**No extra software required for CPU load and estimated clock speed.** When a package sensor is unavailable, Contour keeps showing utilization. Automatic mode also checks for a compatible LibreHardwareMonitor WMI provider. [Recent versions removed that provider](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/issues/2143).

#### Live temperature without CSV logging

This option requires [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases) running on the same PC. First confirm that it shows a live **CPU Package**, **Tctl/Tdie** or **CPU Die (average)** temperature. If that field is empty, the companion cannot supply it. Leave **Options → Log Sensors** unchecked.

1. With **Run** off, open **Options → Remote Web Server → Interface / Port**. Note the port, usually `8085`. Use `127.0.0.1` if offered.
2. **Check network access before starting the server.** Some versions offer only a network adapter or `0.0.0.0` (all interfaces). The latter can expose hardware details and controls to other devices. A single adapter address will not work with Contour's local-only connection. Never force an unsupported address in a configuration file. [LibreHardwareMonitor 0.9.6 can fall back to all interfaces](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/blob/v0.9.6/LibreHardwareMonitor/Utilities/HttpServer.cs).
3. Only use all interfaces if the PC blocks external inbound TCP connections to that port on **Domain, Private and Public** networks. Check **Windows Defender Firewall with Advanced Security → Inbound Rules** for an enabled block rule covering that local TCP port on all profiles. Keep the firewall enabled. Do not allow network access or forward the port. If you cannot verify the restriction, leave **Run** off and use Automatic. [Windows firewall guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)
4. Under **Remote Web Server → Authentication**, use dedicated credentials if available. Never reuse a Windows or other account password. The server uses plain HTTP. Authentication alone does not isolate the server. Enable **Remote Web Server → Run** once network access is restricted.
5. Open the **Obsidian tray icon → CPU temperature → LibreHardwareMonitor web server…**. Enter the matching port and, if enabled, your sensor credentials. Choose **Test connection**. Compare the result in °C with LibreHardwareMonitor, then choose **Save source**. Cancel leaves the previous source active.
6. Keep LibreHardwareMonitor running. Contour requests `/data.json` only from `127.0.0.1`, extracts the CPU temperature and saves no sensor history. The port is remembered. Credentials stay in memory and need to be re-entered after restarting the companion.

**To disconnect**, choose **CPU temperature → Automatic · WMI** and turn off **Remote Web Server → Run** in LibreHardwareMonitor. Switching sources stops Contour's requests but cannot stop another app's server.

**Troubleshooting** — Check Run, port and authentication if the test fails. Port 47831 belongs to the companion. If the server responds but no CPU is found, check the original sensor name, temperature unit and live value. A missing or unreachable sensor leaves utilization available.

#### Existing sensor logs

Use **Choose local sensor log folder** only if you already record LibreHardwareMonitor CSVs or an iCUE log with just **CPU Package** in Celsius. Use a 1–10 second interval. Contour reads the latest complete sample, ignores readings older than 20 seconds and retries WMI if a log goes stale. All-sensor logs can grow large. Manage logging and retention in the sensor app. **Automatic** clears the selected source.

### Controls per display

Under **Clock and weekday**, enable **Use 12-hour clock (AM/PM)** or leave it off for 24-hour time. **Compact layout** has a separate date switch.

On a display following another screen, open **Spectrum · bars** and enable **Set bars independently on this screen**. Adjust visibility, position, size, sensitivity and intensity locally. The master audio controls still follow the source. Switch the override off to resume sharing.

## Data

The companion listens on 127.0.0.1 port 47831. Pair only a wallpaper you trust. Paired pages can read hardware, weather and media data, access frequency levels and control Spotify. Never share your local app data or wallpaper browser storage. Restore on restart saves monitor names, screen positions, assignment order and local project paths on this PC. Switch it off to remove the saved layout. Settings and the private bridge key live in %LOCALAPPDATA%\ObsidianContour. Exit the app and remove bridge.key to invalidate existing links before starting it again.

Town searches go to Open-Meteo. German postal code searches use Zippopotam.us first. Forecasts use the town coordinates and time zone. No town is configured initially. Weather by Open-Meteo (https://open-meteo.com/), location data by GeoNames (https://www.geonames.org/) and Zippopotam.us (https://api.zippopotam.us/). Attribution license https://creativecommons.org/licenses/by/4.0/

The redistribution notices are in Notices. Windows SDK components include Microsoft.Windows.SDK.NET and WinRT.Runtime from Microsoft.Windows.SDK.NET.Ref. See https://aka.ms/WinSDKLicenseURL.
