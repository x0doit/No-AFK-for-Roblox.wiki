[Русский](Автопереподключение) · **English**

When the connection drops, Roblox shows a dark dialog with a Reconnect button. Auto-Reconnect spots that dialog and clicks the button for you, so a long unattended session keeps going. It's experimental (hence the asterisk in **Auto Reconnect***) and on by default. It only works while Anti-AFK is running.

## How the dialog is found

No AFK doesn't read any text. Roblox draws its disconnect panel, 400 × 250 pixels, in the middle of the window. No AFK checks one pixel near the panel's top-left corner for the panel's dark grey colour. If it matches, No AFK:

1. picks a random point inside the Reconnect button in the lower right of the panel;
2. moves the cursor there along a smooth path and clicks with slightly random timing;
3. puts the cursor back where it was.

The inside of the Roblox window must be at least 400 × 250 pixels. Because the check looks at what's on screen, anything that changes that spot gets in the way: another window covering Roblox, or the see-through look of **Enable Opacity (70%)**. When you turn on both opacity and Auto-Reconnect, the app warns that they may conflict.

## When it checks

| Reconnect Interval | Behaviour |
|---|---|
| **Off (main cycle)** (default) | once per window in every anti-AFK cycle, right after the window is brought to the front |
| **Every 30 sec**, **Every 1 min**, **Every 2 min**, **Every 5 min**, **Every 10 min** | the cycle check, plus an independent check on this timer |
| **Custom...** | your own value from 0 to 86400 seconds; 0 means the cycle check only |

To set it, click the gear next to **Auto-Reconnect** on the **Auto+Utils** page, or use tray **Settings** → **Reconnect Interval • …**.

The timed check doesn't switch to visible windows; it just looks at the screen. Minimized or hidden windows are restored for a moment and put back afterwards. Only when it finds the dialog does it click. After clicking, the timed and manual checks leave that window alone for 30 seconds.

### Manual check

The refresh button next to the switch (**Manual check (steals focus)**), or tray **Settings** → **Manual Reconnect Check***, checks every window once right now and brings each one to the front for it. This also needs Anti-AFK to be running.

## After a reconnect

- The click is counted in the statistics (**Auto Reconnects**) and can be posted to Discord as a **Reconnect** event (see [Discord Webhooks](Discord-Webhooks)). The timed and manual checks also show **Auto-Reconnect triggered** in the status bar.
- Macros with the reconnect trigger run once the reconnect macro delay has passed.

## Reconnect macros

After a reconnect you may still need to close a menu or walk back somewhere. Record a macro for that and give it the reconnect trigger (see [Macros](Macros)).

- The delay gives the game time to load: 60 seconds by default, 0 to 3600 seconds. Change it in the tray (**Settings** → **Reconnect Macro Delay • … sec**) or with the delay button on the **+ Create New Macro** row of the macro page.
- Several reconnect macros play in the order you turned their trigger on.
- The **Instance Manager** (see [Multi-Instance](Multi-Instance)) can give a window its own reconnect macros.
- If you stop Anti-AFK before the delay is up, the waiting macros are dropped.

## Settings at a glance

| Setting | Where | Default | Command line |
|---|---|---|---|
| **Auto-Reconnect** | **Auto+Utils**; tray **Settings** → **Auto Reconnect*** | on | `--auto-reconnect on\|off` |
| **Reconnect Interval** | gear next to the switch; tray **Settings** | **Off (main cycle)** | `--reconnect-interval <sec>` |
| reconnect macro delay | tray **Settings**; macro page | 60 s | none |

## Tips

- Keep Roblox windows reasonably large and not covered by other windows, especially if you rely on the timed check.
- If reconnects stop working while opacity is on, turn opacity off first.
- Roblox can change how this dialog looks. If detection stops working after a Roblox update, tell us on [Discord](https://discord.gg/ayame) (see also [Troubleshooting](Troubleshooting)).
