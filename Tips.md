[Русский](Советы) · **English**

Practical habits and settings that keep No AFK reliable day to day. Short on time? Read "Before you walk away".

## Recommended settings

| Setting | Page | Recommended | Why |
|---|---|---|---|
| **Interval** | **General** | 9 min (default) | Roblox kicks after 20 minutes without input. 9 minutes leaves time for another try if one action misses. |
| **Action** | **General** | **W/S** or **Space (Jump)** | They work in most games. Use **Zoom (I/O)** where your character shouldn't move. |
| **User-Safe Mode** | **Advanced** | **Beta** (default) | Waits for a short pause in your input, so it doesn't get in your way. |
| **Restore Window** | **Misc** | **SetForeground** (default); **Smart Alt+Tab** with several Roblox windows | Brings you back to your window after each action. |
| **Auto-Reconnect** | **Auto+Utils** | on (default) | Tries to press Roblox's reconnect button after a disconnect. |
| **Update/Announcement Checker** | **Misc** | on (default) | You find out about fixes. |

## Before you walk away

1. Start anti-AFK, press the ▶ button next to **Interval** (**Test Anti-AFK action on Roblox windows**) and watch your character. If it doesn't react in this game, pick another **Action**. The test works only while anti-AFK is running.
2. Open **Timings** on the **General** page: **Next action in** counts down to the next action.
3. Make sure the PC won't go to sleep: set sleep to **Never** in the Windows power settings, or switch on **Do not sleep** (**Misc**). That option keeps the PC and the screen awake from the moment you switch it on until No AFK closes. After restarting No AFK, switch it off and on again.
4. Don't lock Windows with <kbd>Win</kbd>+<kbd>L</kbd>: on a locked PC simulated key presses don't reach Roblox. To hide the screen, use **Screen Saver** on the **Misc** page instead. It lets clicks and every key except <kbd>Esc</kbd> and <kbd>Win</kbd> through, so the anti-AFK actions still reach Roblox.
5. Want to hear about problems while you're away? Set up a [Discord webhook](Discord-Webhooks).

## Let it run itself

- **Auto-start Anti-AFK** (**Auto+Utils**) starts protection when a Roblox window appears and stops it when the last one closes.
- **I can forget (smart auto-start)** (**Misc**) covers the times you forget to press **Start**: after 18 minutes without input in Roblox it reminds you, and at 19 minutes it starts anti-AFK.
- <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> starts and stops anti-AFK from any window.
- Close the main window instead of quitting: No AFK keeps working in the tray.

More: [Auto-Start](Auto-Start).

## Playing while it runs

- With User-Safe on, No AFK waits until you've been idle for 3 seconds. It waits 60 seconds at most, and less when the 20-minute limit is close.
- A short flicker once per interval is normal: Roblox comes to the front for a moment. The [FAQ](FAQ) explains why.
- With several Roblox windows, turn on **Skip active** (**Misc**): a window you pressed keys in during the last 3 seconds is skipped, and the other windows still get their actions.

## Several Roblox windows

- Turn on **Multi-Instance bypass** (**General**) before you open the Roblox windows, and close all of them before you switch it.
- Set **Restore Window** to **Smart Alt+Tab**.
- <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F2</kbd> arranges the Roblox windows in a grid.
- **FPS Capper (CPU Limiter)** and **RAM Cleaner** (**Auto+Utils**) make long sessions lighter on the PC.

More: [Multi-Instance](Multi-Instance), [Window Management](Window-Management), [Performance](Performance).

## Keep your setup safe

- Before experimenting, press **Export settings** at the bottom of the **Misc** page. It saves `NoAFK-settings.json` and, if you agree, `NoAFK-macros.json`. Your webhook URL isn't written to the file. **Import settings** brings everything back.
- Quit through tray → **Exit**, not through Task Manager: statistics are saved when the program closes properly.

More: [Settings](Settings).

## Small things worth knowing

- If an option is dimmed, **Simple Mode** (**General**) is on. Turn it off to see everything.
- If you use **Enable Opacity (70%)** together with Auto-Reconnect and reconnects stop working, turn opacity off first. The in-app help warns about this pair.
- Keep tray notifications on: the warning **No AFK • Can't reach Roblox** arrives as one.
