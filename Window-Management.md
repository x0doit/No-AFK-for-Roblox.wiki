[Русский](Управление-окнами) · **English**

These tools work on the Roblox windows themselves: hide them, make them see-through, mute them, line them up in a grid, keep the PC awake, close them all at once, or handle single clients in the Instance Manager. Most of them are on the **Auto+Utils** and **Misc** tabs, and many are hidden while [Simple Mode](Interface) is on.

## Saved switches and one-off buttons

On **Auto+Utils**, the switch in each row is a saved setting that applies while Anti-AFK is running. The small buttons next to it act right away, with or without Anti-AFK. When Anti-AFK stops, session opacity and mute are turned off as well.

## Hide and show

| Control | What it does |
|---|---|
| **Hide/Show Roblox** switch | Hides all Roblox windows when Anti-AFK starts and shows them again when it stops. Hidden windows disappear from the screen and the taskbar but keep running. The **Auto Hide** switch in the [Instance Manager](Multi-Instance) changes this for single windows. Off by default. |
| **Show all Roblox** / **Hide all Roblox** buttons | Show or hide all windows right now. |
| Tray | **Show Roblox** / **Hide Roblox** in the main menu. In the Legacy menu: **Utils → Show All Roblox / Hide All Roblox** and **Settings → Auto-Hide Roblox**. |

When you exit No AFK, hidden Roblox windows are shown again. If the Status Bar says **Anti-AFK skipped: Roblox window is hidden**, Windows didn't let No AFK bring a hidden window forward, so it got no input in that cycle. If that keeps happening, show the windows or turn off **Hide/Show Roblox**.

## Opacity (70%)

Makes Roblox windows about 70% opaque, so you can see what's behind them.

| Control | What it does |
|---|---|
| **Enable Opacity (70%)** switch | Applies to all Roblox windows while Anti-AFK runs, including ones opened later. Legacy menu: **Settings → Auto Opacity (70%)**. |
| Small button (**Toggle opacity**) | Turns transparency on or off right now. Legacy menu: **Utils → Session Window Opacity**. |
| Tray **Window Opacity (70%)** | A saved switch that keeps the windows translucent regardless of Anti-AFK. |

Transparency is removed when you exit No AFK. It can confuse [Auto-Reconnect](Auto-Reconnect), so the app warns: **Opacity + Auto-Reconnect may conflict, disable Opacity if Reconnect fails**.

## Sound

| Control | What it does |
|---|---|
| **Mute Roblox** switch | Mutes all Roblox windows when Anti-AFK starts and restores the sound when it stops. Roblox is muted in the Windows volume mixer, so other apps aren't affected. Windows opened later get muted during the next cycle. Legacy menu: **Settings → AutoMute Roblox**. |
| Small button (**Toggle mute**) | Mutes or unmutes Roblox right now. Legacy menu: **Utils → Session Mute Roblox**. |
| Second small button (**Unmute on focus**) | An add-on to **Mute Roblox**: the Roblox window you switch to gets its sound back and is muted again when you leave it. If **Mute Roblox** is off, you'll see **Enable AutoMute first**. |

Sound comes back when you exit No AFK.

## Restore Window

After each anti-AFK cycle, No AFK returns focus to the window you were using. **Misc → Restore Window** sets how:

| Option | What happens |
|---|---|
| **Off** | Nothing; a Roblox window may stay in front. |
| **SetForeground** (default) | Your previous window is brought straight back. |
| **Alt+Tab (Legacy)** | One Alt+Tab. With several clients it can land on another Roblox window. |
| **Smart Alt+Tab** | Holds Alt and presses Tab once per Roblox window, skipping all of them. |

Legacy menu: **Settings → Restore Window Method • …**.

## Do not sleep

**Misc → Do not sleep** (Legacy menu: **Settings → Do Not Sleep**) stops Windows from putting the PC to sleep or turning off the display on its idle timer while Anti-AFK runs. This works however Anti-AFK starts (button, hotkey, auto-start or `--start-afk`), and the PC may sleep again when Anti-AFK stops, when you switch the option off or when you exit No AFK. The option itself stays on for the next session. Off by default.

## Close All Roblox

**Misc → Close All Roblox** (the **close** button; Legacy menu: **Utils → Close All Roblox**) asks for confirmation, sends every Roblox window a normal close request and, 0.8 s later, force-closes any Roblox process that is still running.

## Grid Snap

Grid Snap lines up the Roblox windows in a grid, which helps a lot with several clients.

- **Grid Roblox\*** switch: automatic grid. A moment after a Roblox window opens or closes, the windows are arranged again (moving a window by hand doesn't trigger it). Works with or without Anti-AFK. Legacy menu: **Settings → Auto Grid Roblox\***.
- Buttons next to it: **Grid snap windows** (arrange now) and **Grid settings** (gear).
- Tray: **Grid Snap Roblox\***; the Legacy menu also has **Settings → ╰ Grid Settings...**.
- Hotkey: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F2</kbd> by default, see [Tray and Hotkeys](Tray-and-Hotkeys).

Windows that aren't responding, windows hidden by No AFK and small helper windows are skipped; minimized and maximized windows are restored first. Windows keep their current order (top to bottom, left to right) and are placed precisely, with the invisible Windows borders taken into account. While arranging, each window briefly comes to the front.

The grid goes on the monitor with the No AFK window, or the one under the mouse if the window is closed. **Use all monitors** splits the windows evenly across all monitors.

### Grid settings

| Setting | Values |
|---|---|
| **Grid Mode** | **Auto (fit to screen)** (default), **Fixed window size**, **Fixed columns**, **Fixed rows**, **Fixed window width**, **Fixed window height** |
| Mode value | **Window Size**, **Window Width**, **Window Height**: 100–4000 px, default 800×600. **Columns Count**, **Rows Count**: 1–20, default 2. |
| **Spacing between** | Gap between windows, 0–200 px |
| **Spacing from borders** | Margin from the screen edges, 0–200 px |
| **Keep 4:3 aspect ratio** | On by default, used by Auto mode. When off, windows stretch to fill their cell. |
| **Force small window** | Off by default. Lets windows shrink below 800×600. |
| **Use all monitors** | Off by default |
| **Grid Hotkey** | On/off switch and a pencil to record a new combination |

In **Auto (fit to screen)**, No AFK tries every number of columns and keeps the layout with the largest windows. **Keep 4:3 aspect ratio** caps them at 800×600, and without **Force small window** they don't get smaller than 800×600 either, so with the defaults every window is 800×600 and many clients may overlap. Turn on **Force small window** to fit them all (Auto mode goes down to 220×165). The fixed modes do what their names say: you set the window size, the number of columns or rows, or one side of the window, and the rest is calculated from the screen. Calculated sizes also stay at 800×600 or more unless **Force small window** is on.

## Instance Manager

**General → Instance Manager** (the **open** button; Legacy menu: **Settings → Instance Manager**) lists all running Roblox clients and refreshes twice a second. Click a client to select it, or <kbd>Ctrl</kbd>+click to select several.

| Control | What it does |
|---|---|
| Button on a client's row (**Focus window**) | Brings that client to the front |
| **Show** / **Hide** | Shows or hides the selected clients |
| **Geometry** | Sets **X (left)**, **Y (top)**, **Width** and **Height** in pixels (at least 100). All selected clients get the same position and size. |
| **Rename** | Changes the window title, handy for telling clients apart |
| **Close** | Closes the selected clients after confirmation |

Per-window settings and presets are on the [Multi-Instance](Multi-Instance) page.
