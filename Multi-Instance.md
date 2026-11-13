[Русский](Мульти-инстанс) · **English**

Normally Roblox runs only one client at a time. With the Multi-Instance bypass you can open several clients, for example for different accounts, and No AFK keeps every one of them from being kicked. This page also covers the delay between windows and the Instance Manager's per-window settings and presets.

## How the bypass works

When a Roblox client starts, it looks for a system object named `ROBLOX_singletonEvent` to find out whether Roblox is already running. With the bypass on, No AFK creates and holds this object itself, so Roblox stops enforcing its one-client limit. Anti-AFK works in every open Roblox window even with the bypass off: the bypass only matters for launching more clients.

## Turning it on

1. Close all Roblox windows. The app's own hint asks you to do this before switching the bypass.
2. Turn on **General → Multi-Instance bypass** (off by default). In the Legacy tray menu it's **Multi-Instance bypass** at the top level; on the command line it's `--multi-instance` ([Launch Arguments](Launch-Arguments)).
3. Open as many Roblox clients as you need, then start Anti-AFK.

The setting is saved. On the next start, No AFK tries to take the object up to 5 times, 0.5 s apart. While Anti-AFK runs, it checks the object before every cycle and takes it again if it was lost. While Anti-AFK is running with the bypass on, the tray icon turns crimson and the tray status reads **Running (Multi)**, however many clients are open (see [Tray and Hotkeys](Tray-and-Hotkeys)).

## Status and errors

While the bypass is on, a small status chip sits next to the switch. Hover over it to see the state:

| Tooltip | Meaning |
|---|---|
| **Mutex active • Multi-Instance active** | Everything works. |
| **Mutex registration failed • Click to retry** | No AFK couldn't take the object. Click to open the error window. |
| **Mutex ignored • Click to reset** | You chose **Ignore**. Click to try again. |
| **Mutex invalid** | The object isn't held right now. Click to try to take it again. |

The error window, **No AFK • Multi-Instance Mutex**, lists the usual causes (Roblox was started before No AFK, or another app holds the object) and has four buttons:

- **Try Again**: one more attempt.
- **Close Roblox & Try Again**: after you confirm, closes all Roblox clients and tries again.
- **Ignore**: hides the error until No AFK restarts.
- **Close**: closes the window.

The same retry is in the Legacy tray menu: **Settings → Retry Multi-Instance**. If the object belongs to another program, No AFK says **Mutex held by another program. Multi-Instance still works.**

## Multi-Instance Delay

In each anti-AFK cycle, No AFK goes through the Roblox windows one by one. **Multi-Instance Delay** adds a pause between two windows; there's no pause after the last one. Open it with the gear next to the switch (**Configure multi-instance**) or from the Legacy tray menu (**Multi-Instance Delay • …**).

| Option | Pause |
|---|---|
| **Minimum (0)** (default) | None |
| **1 sec**, **3 sec**, **5 sec**, **10 sec** | As named |
| **Custom delay...** | 50–60000 ms |

Raise it if some windows get skipped, focus jumps around, or Roblox doesn't react reliably on your PC. The test action and **Reset All Roblox** use the same pause.

## Instance Manager: per-window settings

**General → Instance Manager** (marked **PREVIEW** and hidden in Simple Mode; Legacy menu: **Settings → Instance Manager**) shows the **Roblox Clients** list on the left and the settings of the selected window on the right. Each client in the list shows its window title, process ID and preset. Select several clients with <kbd>Ctrl</kbd>+click to change them together. The window tools (focus, show/hide, geometry, rename, close) are described on [Window Management](Window-Management).

Each switch overrides the main setting for the selected windows only:

| Switch | Effect for this window |
|---|---|
| **Anti-AFK** | Off: the window gets no anti-AFK actions. Handy for the client you're playing in. |
| **Auto Reset** | Esc+R+Enter respawn every cycle, see [Anti-AFK](Anti-AFK). |
| **Mute** | Mutes or unmutes this client. |
| **Opacity** | 70% transparency for this window. |
| **Auto Hide** | On: the window is hidden while Anti-AFK runs and shown again when it stops. Off: it stays visible. A change during a run applies at once. |
| **FPS Cap** | Off: this client isn't capped while the [FPS Capper](Performance) runs. |
| **Reconnect** | [Auto-Reconnect](Auto-Reconnect) for this window. |
| **Custom afk action macro** | The selected macros run in this window every anti-AFK cycle. |
| **Reconnect Macro** | Macro run after this window reconnects. |
| **Custom interval macro** | Macro repeated on the interval timer. |

How to record macros: [Macros](Macros).

Overrides belong to a window while it's open. When the client closes, its overrides are dropped, so save them as a preset if you'll need them again.

## Presets

The preset list at the top of the right panel applies a ready-made set of switches to the selected windows:

| Preset | What it does |
|---|---|
| **Default** | Follows the main settings. The switches are dimmed; clicking one switches the window to **Custom**. |
| **All off** | Turns every override off for the window, Anti-AFK included. |
| **All on** | Turns every override on. |
| **Custom** | Set automatically once you change a switch by hand. |
| Your own presets | Made with **Create New Preset...** |

**Create New Preset...** (in the list, or the **+** button next to it) saves the selected window's current switches under a name. You can keep up to 32 presets, counting the built-in ones. Presets are stored with your settings (registry values `InstancePresetCount`, `InstancePreset0`, `InstancePreset1` and so on) and travel with a settings export ([Settings](Settings)). To delete one of your own presets, open the preset list, point to **Delete Preset**, pick the preset and confirm. Windows that used it keep their switches, and their preset becomes **Custom**. The built-in presets can't be deleted.

## Tips

- Start No AFK before Roblox, so it can take the object before the first client does.
- To play in one window while the others stay protected, turn off **Anti-AFK** for your window in the Instance Manager, or use **Skip active** ([Auto-Start](Auto-Start)).
- With many clients, also look at the [FPS Capper and RAM Cleaner](Performance) and at [Grid Snap](Window-Management).
