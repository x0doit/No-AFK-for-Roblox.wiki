[Русский](Анти-AFK) · **English**

Anti-AFK is the main job of No AFK. At a set interval it brings each Roblox window to the front for a moment, sends a short key press and switches you back, so Roblox never sees 20 minutes without input.

## Why 20 minutes

Roblox disconnects a player after 20 minutes without input and shows error 278. Input in the Roblox window resets that count, so the interval only has to stay below 20 minutes. The default of 9 minutes still works if one cycle goes wrong.

## Starting and stopping

| Where | How |
|---|---|
| Main window | the big **Start** / **Stop** button |
| Tray menu | **Start Anti-AFK** / **Stop Anti-AFK** |
| Hotkey | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> by default, see [Tray and Hotkeys](Tray-and-Hotkeys) |
| Automatically | see [Auto-Start](Auto-Start) |

The first cycle runs right after you press **Start**, then one per interval. If no Roblox window is open, nothing starts and the button shows **Roblox not found**. Most settings on this page also have command-line flags, see [Launch Arguments](Launch-Arguments).

## One cycle, step by step

1. If [User-Safe Mode](User-Safe-Mode) is on, No AFK waits until you have been idle for 3 seconds (60 seconds at most).
2. The status bar shows **Performing anti-AFK action**; about 2 seconds later the input starts. The **FPS Capper (CPU Limiter)** pauses meanwhile so Roblox can react.
3. Each Roblox window in turn is restored if minimized and brought to the front. After **Delay Before Action**, No AFK checks it for the disconnect dialog (with [Auto-Reconnect](Auto-Reconnect) on), sends the action **Action Repeat Count** times, runs your macros with the AFK trigger, sends Auto Reset if it's on, waits **Delay After Action** and minimizes the window again if needed.
4. With several windows, the multi-instance delay is added between them ([Multi-Instance](Multi-Instance)).
5. Focus returns to the window you were using (**Restore Window**, see [Window Management](Window-Management)).

## Interval

Set it on **General** → **Interval** or in the tray (**Set Interval • …**). Presets: **3 minutes**, **6 minutes**, **9 minutes** (default), **11 minutes**, **13 minutes**, **15 minutes** and **18 minutes**. **Custom interval...** takes 1 to 1200 seconds.

- The User-Safe wait comes on top of the interval, so stay at 18 minutes or less. A custom value near 20 minutes leaves no margin.
- Changing the interval while Anti-AFK runs starts a cycle at once; the new interval counts from there.
- The **Timings** panel on the **General** page shows when the next action is due.

## Actions

Pick one on **General** → **Action** or in the tray (**Set Action • …**).

| Action | What is sent |
|---|---|
| **Space (Jump)** | <kbd>Space</kbd> |
| **W/S** (default) | <kbd>W</kbd>, then <kbd>S</kbd>: a step forward and back |
| **Zoom (I/O)** | <kbd>I</kbd>, then <kbd>O</kbd>: camera zoom in and out |
| **Random*** | one of the three above, picked anew for each window in each cycle |
| **Macros Only** | no keys, only your macros with the AFK trigger, once per cycle (see [Macros](Macros)) |

Choosing **Macros Only** asks for confirmation. If you press **Start** with it but no macro has the AFK trigger, No AFK warns that nothing would be sent. If one action does nothing in your game, try another.

## Delays and repeats

Click the gear next to **Action**, or open **Advanced** → **Action Delays & Repeats** → **edit**.

| Setting | Default | Safe | Range | What it does |
|---|---|---|---|---|
| **Delay Before Action** | 55 ms | 100 ms | 0–10000 ms | pause after Roblox comes to the front |
| **Key Press Delay** | 25 ms | 50 ms | 1–5000 ms | how long each key is held, and the gap between the two keys of W/S and Zoom |
| **Delay After Action** | 55 ms | 100 ms | 0–10000 ms | pause after the last key, before moving on |
| **Action Repeat Count** | 3 | 5 | 1–100 | how many times the action is sent to each window per cycle |

**Action Preset** switches between **Default**, **Safe** and **Custom**; editing any value selects **Custom**. **Safe** is slower and suits slow PCs or many Roblox windows. **Macros Only** ignores the repeat count.

## Auto Reset (Esc+R+Enter)

**Reset in all (Esc+R+Enter)** on the **Auto+Utils** page (tray: **Auto Reset (Esc+R+Enter)**) adds Roblox's reset shortcut after the action: <kbd>Esc</kbd>, <kbd>R</kbd>, <kbd>Enter</kbd>. Your character respawns every cycle, so use it only where that does no harm. It's off by default.

- The keys go out only while that Roblox window is in front, never into another program.
- **Reset now** next to the switch, or tray **Utils** → **Reset All Roblox**, resets every window at once, whether Anti-AFK is running or not.
- The **Instance Manager** (see [Multi-Instance](Multi-Instance)) can turn it on or off for one window.

## Test action

The play button next to **Interval**, tray **Test Anti-AFK move**, or **Utils** → **Test Anti-AFK Action** sends the current action 3 times to every Roblox window No AFK can bring forward, then returns focus to you. Windows are brought forward with the same forced switch as in the cycle (see the focus fix below). Anti-AFK must be running; otherwise you get a reminder to start it.

## When Roblox closes

When the last Roblox window is gone, Anti-AFK turns itself off: the tray shows **No AFK • Auto-Stopped** and the status bar **Auto-stopped: Roblox not found**. With [Auto-Start](Auto-Start) on, it comes back with the next Roblox window.

## Focus fix (new in this fork)

Windows sometimes won't let a background program bring another window forward, especially right after you used the PC. The keys would then go nowhere. No AFK now handles this:

1. If the normal switch fails, it attaches to the input of the window you're in and tries again. On the second try it also taps <kbd>Alt</kbd> twice to lift the lock, but never while you hold a key.
2. If Roblox still stays behind, the status bar shows **Couldn't switch to Roblox • retrying in 15 sec**. Only the windows that missed the action are retried: every 15 seconds for 8 tries, then every 60 seconds until it works. A shorter interval wins.
3. The User-Safe wait never pushes the action into the last minute before the kick (see [User-Safe Mode](User-Safe-Mode)).
4. If a missed window has gone about 18 minutes without input, the tray shows **No AFK • Can't reach Roblox**. Click the Roblox window yourself to be safe.

## Common problems

- **Roblox not found** on Start: open Roblox first. For other programs, see [Integrations](Integrations).
- **Anti-AFK skipped: Roblox window is hidden**: a window hidden by No AFK couldn't be brought forward. Show it with tray **Utils** → **Show All Roblox**.
- No visible effect in the game: try another action or the **Safe** preset, then run the test.
- Still kicked after 20 minutes: see [Troubleshooting](Troubleshooting).
