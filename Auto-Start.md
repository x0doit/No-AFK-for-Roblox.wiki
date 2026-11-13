[Русский](Автозапуск) · **English**

You don't have to press **Start** every time. Three settings decide when protection turns itself on and which windows it leaves alone. All three are off by default.

| Setting | Page | Tray (**Settings**) | Command line |
|---|---|---|---|
| **Auto-start Anti-AFK** | **Auto+Utils** | **Auto-Start Anti-AFK** | `--auto-start on\|off` |
| **I can forget (smart auto-start)** | **Misc** | **I Can Forget (Smart Auto-Start)** | `--i-can-forget on\|off` |
| **Skip active** | **Misc** | **Skip Active** | `--skip-active on\|off` |

## Auto-start Anti-AFK

- When No AFK starts and Roblox is already open, Anti-AFK starts at once. If Roblox isn't open, the splash screen says **Roblox not found for auto-start.** and No AFK keeps watching.
- While No AFK runs, it looks for Roblox about once a second and turns Anti-AFK on as soon as a window appears. The status bar shows **Anti-AFK auto-started**.
- When Roblox closes, Anti-AFK stops, as it always does (see [Anti-AFK](Anti-AFK)), and starts again with the next Roblox window.

### Stop is remembered

When you press **Stop**, No AFK notes which Roblox clients are running, and auto-start leaves them alone. It starts again when a new Roblox client appears, or when all the old ones are closed and you open Roblox again. Pressing **Start** clears this memory.

## I can forget (smart auto-start)

A safety net for when you forget to start protection at all. While Anti-AFK is off and Roblox is open, No AFK keeps a separate countdown for every Roblox window:

| Time without input in the window | What happens |
|---|---|
| 18 minutes | the AFK reminder: a tray notification **No AFK • Reminder** says that protection will start soon |
| 19 minutes | Anti-AFK starts: tray **No AFK • Auto-Started**, status bar **Auto-started after inactivity** |

- The countdown starts when No AFK first sees the window, or when Anti-AFK is stopped.
- Only a key press or click inside that Roblox window restarts it. Typing in Discord or moving the mouse over other programs doesn't, so a game left in the background still reaches 19 minutes in time.
- It works after a manual **Stop** too: leave Roblox alone for 19 minutes and protection comes back.
- With tray notifications turned off (**Advanced** → **User Interface** → **Disable Tray Notifications**) you won't see the reminder, but the start at 19 minutes still happens.

Combine it with **Auto-start Anti-AFK** for hands-off sessions.

## Skip active

During a cycle, every Roblox window where you pressed a key or clicked within the last 3 seconds is skipped completely: no switch to it, no action, no Auto Reset, no reconnect check. The other windows get the action as usual.

This is made for several clients at once: you play in one window while the rest stay protected. It pairs well with [User-Safe Mode](User-Safe-Mode): if you keep playing, User-Safe stops waiting after 60 seconds, and **Skip active** then leaves your window alone.

## Simple Mode

**I can forget** and **Skip active** are dimmed while **Simple Mode** is on. That only hides the switches: a setting that was already on keeps working.

## Common problems

- Nothing starts after you pressed **Stop**: that's the Stop memory. Press **Start**, or open a new Roblox client.
- Auto-start is off although you turned it on: older versions switched **Auto-start Anti-AFK** off after a start with `--start-afk` or through **Fish/Void/Bloxstrap Integration**. Turn it on again; this version leaves it alone.
- No reminder at 18 minutes: check that tray notifications are on (see [Tray and Hotkeys](Tray-and-Hotkeys)).
