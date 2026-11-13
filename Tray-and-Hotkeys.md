[Русский](Трей-и-горячие-клавиши) · **English**

While No AFK runs, its icon sits in the Windows notification area (the tray). The icon shows whether Anti-AFK is on, opens the main window and holds a menu. Two global hotkeys let you control No AFK without switching away from the app you're in.

## Tray icon

| Icon | Meaning |
|---|---|
| Dark | Anti-AFK is stopped. |
| Blue | Anti-AFK is running. |
| Crimson | Anti-AFK is running and the [Multi-Instance bypass](Multi-Instance) is on, however many clients are open. |

Hovering shows **No AFK • Click right mouse button for menu**. A left click opens the main window (except in the Legacy interface), a right click opens the menu. If Windows Explorer restarts, No AFK puts the icon back by itself. If you can't find the icon, check the hidden icons behind the arrow next to the clock.

## Tray menu

The menu looks different depending on the interface you use ([Interface](Interface)).

### With the main window (default)

| Item | What it does |
|---|---|
| **No AFK by x0doit** | Submenu: **About No AFK**, **Show First Welcome**, **\[Link\] - TipsToUse** (the [Tips](Tips) page in your interface language), **\[Link\] - Wiki**, **\[Link\] - GitHub**, **\[Link\] - Discord** |
| Status line | **Running**, **Running (Multi)** or **Stopped**, plus the version |
| Announcement | Shown when there is one; click to open it |
| **Start Anti-AFK** / **Stop Anti-AFK** | Starts or stops Anti-AFK |
| **Show Roblox**, **Hide Roblox**, **Window Opacity (70%)**, **Grid Snap Roblox\*** | Window tools, see [Window Management](Window-Management). Hidden in Simple Mode. |
| **Open No AFK** | Opens the main window |
| **Hotkey: … \[On\]**, **Change Hotkey...** | Click the first item to turn the Start/Stop hotkey on or off, the second to record a new one |
| **Grid Hotkey: … \[On\]**, **Change Grid Hotkey...** | The same for the Grid Snap hotkey |
| **Use Legacy UI (Tray)** | Switches to the Legacy interface |
| **\[?\] • Update Available** | Shown when an update is found; opens the latest release ([Updates](Updates)) |
| **Exit** | Closes No AFK. Hidden Roblox windows are shown again, transparency is removed and sound is restored. |

### In the Legacy interface

With **Use Legacy UI (Tray)** checked, the menu holds every setting:

- the status line and multi-instance warnings, **Test Anti-AFK move**, **Start Anti-AFK** / **Stop Anti-AFK**;
- **Set Interval • …**, **Set Action • …**, **Macros...**, **Interval Macros**, **Import Macro...** ([Anti-AFK](Anti-AFK), [Macros](Macros));
- the window tools listed above;
- **Settings**: almost every option of the main window, including both hotkeys and **Language / Язык**;
- **Utils**: one-off actions, see below;
- **Statistics**: the counters, **Current Timings...** and **Reset Statistics**;
- **Discord Webhook** ([Discord Webhooks](Discord-Webhooks));
- **Use Legacy UI (Tray)**, **Simple Mode**, **Multi-Instance bypass**, **Multi-Instance Delay • …**, the update item and **Exit**.

### Utils

These items act right away and don't change saved settings:

| Item | What it does |
|---|---|
| **Show All Roblox** / **Hide All Roblox** | Shows or hides all Roblox windows |
| **Grid Snap Roblox\*** | Arranges the windows now |
| **Session Window Opacity**, **Session Mute Roblox**, **Session FPS Capper (CPU Limiter)\*** | Session toggles; they turn off when Anti-AFK stops |
| **Clean Roblox RAM Now** | One-time RAM cleanup ([Performance](Performance)) |
| **Test Anti-AFK Action** | Sends the current action to all windows; Anti-AFK has to be running |
| **Reset All Roblox** | Sends Esc+R+Enter to every Roblox window |
| **Close All Roblox** | Closes all clients after confirmation |

## Notifications

No AFK uses Windows balloon notifications for things you might otherwise miss:

| Title | When |
|---|---|
| **No AFK • Reminder**, **No AFK • Auto-Started** | A Roblox window had no input for 18 or 19 minutes with **I can forget** on ([Auto-Start](Auto-Start)) |
| **No AFK • Auto-Stopped** | Anti-AFK turned off because no Roblox window was found |
| **No AFK • Error** | Something went wrong, for example **Roblox window not found!** |
| **No AFK • Can't reach Roblox** | Windows wouldn't switch to a Roblox window that has had no input for 18 minutes or more. Click that window to be safe. |
| **No AFK • Update Available** | A new version is out |
| Announcement title | A new announcement asked to be shown |
| **No AFK • Multi-Instance**, **No AFK • Integration Error**, **No AFK • UI Mode Changed**, **No AFK • Legacy Mode** | Multi-instance retry, launcher integration, interface mode |

To turn them off, use **Disable Tray Notifications** ([Interface](Interface)) or `--no-notifications`. The Status Bar and Discord webhooks keep working.

## Global hotkeys

| Hotkey | Default | Action |
|---|---|---|
| Start/Stop | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> | Starts or stops Anti-AFK |
| Grid Snap | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F2</kbd> | Arranges Roblox windows in a grid ([Window Management](Window-Management)) |

Both are on by default and work from any app. Where to set them:

- Start/Stop: **Advanced → Hotkey** (the pencil records a combination, the switch turns the hotkey on or off).
- Grid Snap: the gear next to **Grid Roblox\*** → **Grid Hotkey**.
- Tray: the hotkey items in the main menu; in the Legacy menu, **Settings → ├ Enable Hotkey**, **╰ Change Hotkey...**, **├ Enable Grid Hotkey**, **╰ Change Grid Hotkey...**.
- Command line: `--hotkey` and `--hotkey-bind`, Start/Stop only ([Launch Arguments](Launch-Arguments)).

### Recording a new combination

1. Click the pencil or **Change Hotkey...** / **Change Grid Hotkey...**. In the main window the pencil works only while that hotkey is on.
2. The Status Bar asks **Press new hotkey combination...** (or **Press new grid hotkey combination...**).
3. Hold any of <kbd>Ctrl</kbd>, <kbd>Shift</kbd>, <kbd>Alt</kbd> and <kbd>Win</kbd>, then press the main key. The first key that isn't a modifier finishes the recording, so a single key such as <kbd>F8</kbd> works too.
4. The Status Bar shows the new combination. If another program already uses it, you'll see **Hotkey is in use by another program** and the hotkey turns off: choose another combination and switch it back on.

Combinations are written in the order Ctrl+Shift+Alt+Win+key, for example `Ctrl+Shift+F1`. Recording waits for your key even after the prompt is gone, and it works with the Status Bar turned off too; you just won't see the prompt. Pick combinations that your games don't use.

## Timings

**General → Timings** (**open**) shows the live panel **No AFK • Timings**: **Status**, **Next action in**, **Last action**, **Session time**, **Actions performed**, **Auto-reconnects**, **Next interval macro in** and **Next interval macro is**. In the Legacy menu, **Statistics → Current Timings...** opens a short summary: session time, next and last action and the counters while Anti-AFK runs, or the totals while it's stopped.
