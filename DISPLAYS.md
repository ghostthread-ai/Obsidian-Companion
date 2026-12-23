# Set up Contour on your displays

Subscribe to **Obsidian · Contour** once in the Steam Workshop. When the download finishes, look under **Installed** in Wallpaper Engine. Every monitor uses the same item.

**One screen, including ultrawide?** Select Contour and leave **Display position** on **Automatic**. You're done.

| For multiple screens | Best for |
|---|---|
| [Automatic setup](#automatic-setup) in the companion | A single panorama across a row, stacked screens, portrait monitors or a mix |
| [Manual setup](#manual-setup) in Wallpaper Engine | Two or three screens side by side, with a specific position on each |

## Start in Wallpaper Engine

1. Click **Displays** in the top toolbar.

   <img src="images/display-menu.png" width="360" alt="Wallpaper Engine toolbar with Displays highlighted between Mobile and Settings.">

2. In **Choose Display**, select **Wallpaper per display**. Click the tile for your physical left screen, then **Change Wallpaper**. For a vertical stack, start at the top.

   <img src="images/display-picker.png" width="480" alt="Choose Display with Wallpaper per display selected, one monitor selected and Change Wallpaper highlighted below the diagram.">

3. Under **Installed**, click **Obsidian · Contour**. Continue with **one** of the methods below.

## Automatic setup

Open **Setup → Monitor setup** in the companion, or choose **Monitor setup** from its tray menu.

<img src="images/monitor-open.png" width="550" alt="Monitor setup is the rightmost button under Personalize in the companion.">

| Two aligned screens | Stacked screens beside a portrait monitor |
|---|---|
| <img src="images/monitor-setup.png" width="420" alt="Monitor setup showing a 4K and a 1440p display side by side and the Apply to all screens button."> | <img src="images/monitor-mixed.png" width="420" alt="Simulated Windows layout with two landscape displays stacked to the left of one tall display."> |
| Turn on **Align equal-size screens** for monitors of the same physical size with different resolutions and aligned centres. | Leave alignment off to follow Windows positions, including any offsets. This layout is simulated. |

1. Check that the diagram matches your desk. If Contour isn't detected, click **Choose project** and select Contour’s `project.json` in its original folder.
2. Select **Restore on restart** if you want the companion to remember the layout.
3. **Apply to all screens replaces the wallpaper on every display.** Click it when the preview looks right. If two views are reversed, click their tiles to swap them and apply again.

**Moved or rotated a monitor?** Click **Refresh**, check the diagram and apply again.

**After a restart**, both apps need to be running with the same screens and Contour projects. If Wallpaper Engine opens Safe Start, restore the previous wallpapers and allow about 12 seconds for the layout to return. After a manual reload, reapply if necessary.

## Manual setup

If you previously used automatic setup, clear **Restore on restart** in the companion first. This forgets the saved layout.

1. With Contour selected, find **Display position** in the right-hand properties panel. Choose the entry for this monitor’s **physical position**. Ignore the Windows display numbers. Scroll down for the triple options.

| Two displays | Three displays |
|---|---|
| <img src="images/display-dual.png" width="400" alt="Display position menu highlighting Dual · left and Dual · right."> | <img src="images/display-triple.png" width="400" alt="Display position menu highlighting the three Triple choices and the Show screen setup guide switch below."> |

| Physical order | Left | Centre | Right |
|---|---|---|---|
| Two displays | Dual · left | — | Dual · right |
| Three displays | Triple · left | Triple · centre | Triple · right |

2. Return to **Displays**, click the next screen and choose **Change Wallpaper**. Choose **the same Contour item** under **Installed** and set its position. Repeat for a third screen. Choosing **Dual · left** only configures the selected screen.
3. Turn on **Show screen setup guide** on each screen to check the highlighted position. Turn it off when finished and confirm with **OK**. You can save a display profile to recall the layout later.

<img src="images/displays.png" width="600" alt="On-wallpaper guide highlighting the physical right display.">

For a 4K monitor beside a 1440p monitor of the same physical size, align the visible edges. The panorama assumes equal visible heights. Each screen renders independently at its own resolution.

**Clone single wallpaper** repeats the same view. **Stretch single wallpaper** creates one canvas. For stretch, choose **Full panorama** to centre widgets or **Spanned desktop** for widgets on the left half. Different pixel heights can misalign a stretched image.

[Pair each screen separately](SETUP.md#connect) for companion widgets. You can also [sync settings](#copy-once-or-follow-changes) while keeping a different position on each screen.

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
