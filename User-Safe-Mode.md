[Русский](Режим-User-Safe) · **English**

User-Safe Mode holds the anti-AFK action back while you're using the computer, so a sudden key press doesn't land in the middle of your game or your typing. It's on by default, in **Beta** mode.

## Modes

| Mode | Name in the tray | What counts as activity |
|---|---|---|
| **Off** | **Off** | nothing; the action runs exactly on schedule |
| **Beta** (default) | **Beta (All Input)** | any keyboard or mouse input, mouse movement included |
| **Legacy** | **Legacy (Keys/Clicks)** | the same input, plus any key or mouse button that is being held down |

Choose the mode on **Advanced** → **User-Safe Mode**, or in the tray under **Settings** → **User-Safe Mode • …**. Command line: `--user-safe off|legacy|beta` (see [Launch Arguments](Launch-Arguments)).

## How the wait works

When a cycle is due, No AFK checks how long ago your last input was:

- 3 seconds or more: the action starts right away.
- Less: it waits. The status bar shows **Waiting 3s inactivity • force in Ns**, with N counting down.
- As soon as you've been idle for 3 seconds, the action starts.
- After 60 seconds it starts anyway. User-Safe delays the action, it never skips it.
- Pressing **Stop** during the wait cancels the cycle.

## The deadline before the kick (new in this fork)

When time is short, the 60-second limit gets shorter too. For every window in the cycle, No AFK estimates how long Roblox has gone without input: since its own last action in that window, or since your last key press there, if it has seen one. The wait always ends at least a minute before the 20-minute mark. If there's no time left, the action starts without waiting at all.

Example: with an 18-minute interval, a window has been idle for about 18 minutes when the cycle begins. The wait can then last a minute at most, and the input arrives at around 19 minutes.

The same check runs before every focus retry (see [Anti-AFK](Anti-AFK)), so a window that has already missed an action waits even less.

## Which mode to choose

- **Beta** suits almost everyone, and it's what the app recommends.
- **Legacy** also treats a held key or mouse button as activity, even when nothing else happens. Pick it if you often hold a button down for a long time while playing.
- **Off** fits a PC nobody touches during the session, where you want the action exactly on time.

## Good to know

- Mouse movement counts as activity in both modes. If you use the PC non-stop, expect the action up to a minute late; that's by design.
- A program that sends input all the time, such as a macro tool, keeps User-Safe waiting until the limit.
- User-Safe only affects the anti-AFK cycle. Interval macros, the test action and the timed reconnect check don't wait (see [Macros](Macros) and [Auto-Reconnect](Auto-Reconnect)).
- To spare just the window you're playing in, also turn on **Skip active** (see [Auto-Start](Auto-Start)).
