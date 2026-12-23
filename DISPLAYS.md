# Set up Contour on your displays

Once Contour is published, subscribe once in the Steam Workshop. Wait for the download to finish, then open Wallpaper Engine. The wallpaper appears under **Installed**. You do not need a separate download for each monitor.

## One screen

Choose **Automatic** for a single monitor, including ultrawide. The wallpaper adapts to the screen width.

## Automatic layout with the companion

1. Set **Displays → Wallpaper per display** in Wallpaper Engine. Apply Contour to one screen.
2. Open **Monitor setup** from the companion tray menu. Check the Windows diagram. If detection fails, use **Choose project** and select Contour’s project.json.
3. For stacked, portrait or offset screens, leave **Align equal-size screens** off to follow Windows positions. Turn it on for equally sized monitors running at different resolutions with their centres lined up.
4. Optionally select **Restore on restart**. Choose **Apply to all screens** to replace the current wallpaper on every display. If the order is wrong, click two tiles to swap their assignments and apply again.
5. [Pair each display](SETUP.md#connect) for widgets. The layout and widget settings are independent.

After changing a monitor’s position or orientation, choose **Refresh** and apply again. Restore waits for the same screens and Contour projects. If Wallpaper Engine prompts for Safe Start, restore the previous wallpapers and allow about 12 seconds for the crops to return. After a manual reload, reapply if necessary.

## Manual setup for two or three screens

1. Select **Displays → Wallpaper per display** in Wallpaper Engine.
2. Select the physical left display and choose **Change Wallpaper**. Under **Installed**, click **Obsidian · Contour** and set **Display position** using the table below.
3. Go back to **Displays**. Choose the next screen and apply the **same item**. Set its position too. Repeat for the third screen if needed.
4. Turn on **Show screen setup guide** in Contour’s properties to highlight the current position. Turn it off when finished. Save a display profile if you want to recall this layout later.

| Physical order | Left | Centre | Right |
|---|---|---|---|
| Two displays | Dual · left | — | Dual · right |
| Three displays | Triple · left | Triple · centre | Triple · right |

![The setup guide highlighting the physical right display](images/displays.png)

Use physical left-to-right order, regardless of Windows display numbers. For a 4K monitor beside a 1440p monitor of the same physical size, use **Wallpaper per display** and align the visible edges. The panorama assumes equal visible heights. Each screen renders independently at its own resolution.

**Clone single wallpaper** repeats the same view. **Stretch single wallpaper** creates one canvas. For stretch, choose **Full panorama** to centre widgets or **Spanned desktop** for widgets on the left half. Different pixel heights can misalign a stretched image.

## Copy once or follow changes

**Without the companion**, use **Displays → Copy to** on the source display to replace the target wallpaper with a copy. Check **Display position** afterwards and correct the target side. Clear any pairing code before copying. Use matching colour and tracer interval settings for continuous lighting. Copies are independent.

**For live sync**, [pair each screen](SETUP.md#connect) with its own code. Leave **Use Wallpaper Engine only** off. On one display choose **Sync via companion → Share this screen’s settings**. On the other displays choose one of the following.

| Mode | What follows the source |
|---|---|
| Follow colours, lighting and audio | Colour, contours, tracers and visualizer settings. Choose your own widgets on this display. |
| Follow style and widgets | The same visual settings plus clock, weather, music and hardware visibility, sizes and positions. |
| Independent | Restores this display’s own values. |

The source controls the rendered result. Wallpaper Engine retains each follower’s saved controls. Screen position, guide visibility, pairing, hover and pin state always stay local. A shared companion palette still applies wherever **Follow companion** is selected.

Allow a few seconds for changes. If a source closes or is suspended, its last settings expire after 30 seconds. Turn on the screen guide to see sync status. If it reports another source, set the old one to **Independent** first. If you have duplicate clocks, use style-only sync and switch off the extra clock.
