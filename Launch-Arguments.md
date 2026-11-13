[Русский](Параметры-запуска) · **English**

`NoAFK.exe` accepts launch arguments (flags). Most of them change the same settings as the interface; the others start Anti-AFK, run a one-off command or control how the app starts. Use them in a shortcut, a `.bat` file or a scheduled task.

## How flags work

- Write flags after the program path, separated by spaces: `NoAFK.exe --tray --start-afk`. In a shortcut, add them at the end of the "Target" field in its properties, after the closing quote of the path.
- Switches take an optional `on` or `off`, in lower case. A switch on its own means `on`, so `--auto-reconnect` is the same as `--auto-reconnect on`.
- Flags are read from left to right, and a later flag wins over an earlier one.
- An unknown word or an out-of-range number is ignored, and the setting stays as it was. Only `--set-interval` (above 1200) and `--reconnect-interval` are cut to their limits instead.
- Settings changed by flags are saved like changes made in the interface: the next time No AFK saves its settings (when you change something or exit normally), they're kept for later launches. Flags marked "this launch" affect only the current run.
- Flags only work in the first running copy. If No AFK is already running, a new copy brings up the running one's window, shows "No AFK is already running" and exits without applying anything. Close it from the tray first, or add `--force`. `--help` works in any case.
- `--help` or `-?` prints the full list into the console you started it from, in the interface language. Run it from Command Prompt or PowerShell; from a shortcut the console closes immediately.

## Start-up and interface

| Flag | Value | What it does |
|---|---|---|
| `--tray`, `--no-ui` | | Start in the tray without opening the main window (this launch). The welcome screen is skipped too. |
| `--no-splash` | | Skip the splash screen (this launch). |
| `--legacy-ui` | `on` / `off` | **Use Legacy UI (Tray)**. |
| `--simple-mode` | `on` / `off` | **Simple Mode**. |
| `--status-bar` | `on` / `off` | **Status Bar\***. |
| `--no-notifications` | | Turns on **Disable Tray Notifications**. |
| `--auto-update` | `on` / `off` | **Update/Announcement Checker**. |
| `--no-update-check` | | Same as `--auto-update off`. |
| `--check-updates` | | Check for an update, show the result in a message box and exit. |
| `--reset-settings` | | Ask for confirmation, reset all settings (see [Settings](Settings)) and exit. |
| `--force` | | If No AFK is already running, close it and start this copy instead. A copy that doesn't close within 3 seconds is ended. |
| `--help`, `-?` | | Print the list of flags and exit. |

## Anti-AFK

| Flag | Value | What it does |
|---|---|---|
| `--start-afk` | | Start Anti-AFK right after launch. If Roblox isn't open yet, No AFK waits up to two minutes for the game window. |
| `--set-interval` | seconds | **Interval**, 1–1200 as in the interface; larger numbers become 1200. Roblox disconnects after 20 minutes without input, so stay below that. |
| `--set-action` | `space`, `ws`, `zoom`, `random` | **Action**. **Macros Only** can't be chosen with a flag. |
| `--user-safe` | `off`, `legacy`, `beta` | **User-Safe Mode**. |
| `--action-preset` | `default`, `safe`, `custom` | **Action Preset**. `default` sets 55 / 25 / 55 ms and 3 repeats, `safe` sets 100 / 50 / 100 ms and 5 repeats, `custom` keeps the current values. |
| `--action-delay-pre` | 0–10000 ms | **Delay Before Action**. Switches the preset to **Custom**. |
| `--action-delay-key` | 1–5000 ms | **Key Press Delay**. Switches the preset to **Custom**. |
| `--action-delay-post` | 0–10000 ms | **Delay After Action**. Switches the preset to **Custom**. |
| `--action-repeat` | 1–100 | **Action Repeat Count**. Switches the preset to **Custom**. |
| `--auto-reset` | `on` / `off` | **Reset in all (Esc+R+Enter)**. |

If you combine them, put `--action-preset` before the delay flags: a preset that comes later overwrites the delays.

## Automation

| Flag | Value | What it does |
|---|---|---|
| `--auto-start` | `on` / `off` | **Auto-start Anti-AFK**. |
| `--i-can-forget` | `on` / `off` | **I can forget (smart auto-start)**. |
| `--skip-active` | `on` / `off` | **Skip active**. |
| `--auto-reconnect` | `on` / `off` | **Auto-Reconnect**. |
| `--reconnect-interval` | seconds | **Reconnect Interval**, 0 = only with the main cycle. Cut to 0–86400. |
| `--bloxstrap-integration` | `on` / `off` or none | `on` adds No AFK to the launcher and `off` removes it, like the switch in the app. Without a value it starts in launcher mode, see the section about this flag below. |

## Windows and multi-instance

| Flag | Value | What it does |
|---|---|---|
| `--multi-instance` | `on` / `off` | **Multi-Instance bypass**. |
| `--multi-instance-interval` | ms | **Multi-Instance Delay**: `0` or 50–60000 ms. `1`, `3`, `5` and `10` are read as seconds. |
| `--auto-hide` | `on` / `off` | **Hide/Show Roblox**. |
| `--window-opacity` | `on` / `off` | **Window Opacity (70%)**, all the time. |
| `--auto-opacity` | `on` / `off` | **Enable Opacity (70%)**, only while Anti-AFK runs. |
| `--auto-grid` | `on` / `off` | **Grid Roblox\***. |
| `--restore-window` | `off`, `foreground`, `alttab`, `smart` | **Restore Window**: Off, SetForeground, Alt+Tab (Legacy), Smart Alt+Tab. |
| `--do-not-sleep` | `on` / `off` | **Do not sleep**. |

## Performance and sound

| Flag | Value | What it does |
|---|---|---|
| `--set-fps-limit` | 0–60 | **FPS Capper (CPU Limiter)** limit, 0 turns it off. |
| `--fps-cap-mode` | `fps`, `cpu` | **Capper Mode**: **FPS Target** or **CPU Limit %**. |
| `--fps-cap-cpu-percent` | 1–99 | **CPU Limit %**. |
| `--fps-cap-cpu-period` | 10–200 ms | **Cycle Period (ms)**. |
| `--unlock-fps-on-focus` | `on` / `off` | **Unlock FPS on Focus**. |
| `--auto-mute` | `on` / `off` | **Mute Roblox** while Anti-AFK runs. |
| `--unmute-on-focus` | `on` / `off` | **Unmute on Focus**. |
| `--ram-cleaner` | `on` / `off` | Start the **RAM Cleaner** together with Anti-AFK. |
| `--ram-cleaner-mode` | `time`, `smart`, `hybrid`, `disabled` | **RAM Cleaner Mode**: **Time Cycle**, **Smart Clean** or **Hybrid**. `disabled` switches the RAM Cleaner off and keeps the mode. |
| `--ram-cleaner-interval` | 1–86400 s | **Clean Cycle Time**. |
| `--ram-cleaner-limit` | 50–16384 MB | **RAM Limit**. |

## Custom Process Search

| Flag | Value | What it does |
|---|---|---|
| `--custom-process-search` | `on` / `off` | **Custom Process Search**, without the warning the interface shows. |
| `--custom-process-names` | list | Names separated by `;` or `,`, in quotes: `"mygame.exe;My Game"`. Commas are saved as `;`, so enter a title part that contains a comma in the app instead. |
| `--custom-process-exclude-builtin` | `on` / `off` | **Exclude Built-in Names**. |

How names are matched is explained in [Integrations](Integrations).

## Hotkey

| Flag | Value | What it does |
|---|---|---|
| `--hotkey` | `on` / `off` | Start/Stop **Hotkey** on or off. |
| `--hotkey-bind` | key combination | Set the Start/Stop hotkey and turn it on, for example `Ctrl+Shift+F1`. |

Join the keys with `+`. Modifiers are `Ctrl`, `Shift`, `Alt` and `Win`. The key is one capital letter `A`–`Z`, a digit `0`–`9`, `F1`–`F12`, `Space`, `Enter`, `Tab`, `Esc`, `Backspace`, `Del`, `Ins`, `Home`, `End`, `PgUp`, `PgDn`, `Left`, `Right`, `Up` or `Down`. Write them exactly like that: `ctrl+f1` isn't recognised. The Grid Snap hotkey has no flag.

## Discord

| Flag | Value | What it does |
|---|---|---|
| `--discord-webhook` | `on` / `off` | **Enable webhook**. |
| `--discord-webhook-url` | URL | Webhook URL, saved like the other settings. |
| `--discord-mention-target` | target | `@everyone`, a user ID, `&` plus a role ID, or `<@…>`. |
| `--discord-notify-start` | `on` / `off` | **Start / Stop** messages. |
| `--discord-notify-action` | `on` / `off` | **Action** messages. |
| `--discord-notify-reconnect` | `on` / `off` | **Reconnect** messages. |
| `--discord-notify-errors` | `on` / `off` | **Errors** messages. |
| `--discord-disable-embed` | `on` / `off` | **Disable embed**. |
| `--discord-mention-on-errors` | `on` / `off` | **Mention on errors**. |

See [Discord Webhooks](Discord-Webhooks) for what each message contains.

## One-off commands

These run once, right after start-up. They imply `--tray` and `--no-splash`, and afterwards No AFK keeps running in the tray. Like every flag, they only work when No AFK isn't already running, or together with `--force`.

| Flag | Value | What it does |
|---|---|---|
| `--utils-show-all` | | Show all Roblox windows. |
| `--utils-hide-all` | | Hide all Roblox windows. |
| `--utils-grid-snap` | | Arrange Roblox windows in a grid now. |
| `--utils-window-opacity` | `on` / `off` | Window opacity for this launch only. |
| `--utils-mute` | `on` / `off` | Mute or unmute Roblox for this launch only. |
| `--utils-fps` | `on` / `off` | FPS Capper for this launch only, at your saved limit or 5 FPS if none is set. |
| `--utils-test-action` | | Send one test action to every Roblox window. Anti-AFK must be running, so add `--start-afk`. |
| `--utils-reset-all` | | Send Esc+R+Enter to every Roblox window. |
| `--utils-close-all` | | Close all Roblox clients, after a confirmation. |
| `--ram-clean-now` | | Clean Roblox RAM once. |
| `--reconnect-manual-check` | | Check every window for a disconnect once. Needs **Auto-Reconnect** on. |
| `--screen-saver` | `on` / `off` | Start the screen saver (`off` stops it if it's running). |
| `--screen-saver-always-show-exit` | `on` / `off` | **Always show text** for the screen saver (the bouncing text doesn't fade), saved right away. |

The two screen saver flags also work on their own. Unlike the other commands in this table, they don't imply `--tray`, so add it if the main window shouldn't open: `--tray --screen-saver`.

## About `--bloxstrap-integration`

Bloxstrap, Fishstrap and Voidstrap start No AFK with this flag, without a value, when the integration is on. In this mode No AFK starts in the tray with no splash screen and starts Anti-AFK at once; your settings, such as Auto-start and tray notifications, stay as they are. If No AFK is already running, the new copy closes silently. With `on` or `off`, the flag instead adds or removes No AFK in the launcher, exactly like the switch in the app (see [Integrations](Integrations)), and No AFK starts as usual.

## Ready-made examples

Run these from the folder with `NoAFK.exe`, or write the full path instead. In PowerShell, start with `.\NoAFK.exe`.

Start quietly in the tray and begin Anti-AFK:

```bat
NoAFK.exe --tray --no-splash --start-afk
```

Set up unattended farming once; the settings stay for later launches:

```bat
NoAFK.exe --set-interval 540 --set-action ws --user-safe beta --action-preset safe --auto-reconnect on --reconnect-interval 120 --multi-instance on --do-not-sleep on
```

Discord messages about errors, with a ping for your user ID:

```bat
NoAFK.exe --discord-webhook on --discord-webhook-url "https://discord.com/api/webhooks/123456789/your-token" --discord-notify-errors on --discord-mention-on-errors on --discord-mention-target 123456789012345678
```

Keep another game awake instead of Roblox:

```bat
NoAFK.exe --custom-process-search on --custom-process-names "mygame.exe;My Game" --custom-process-exclude-builtin on
```

Move Start/Stop to <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F9</kbd>:

```bat
NoAFK.exe --hotkey-bind Ctrl+Alt+F9
```

Restart a running copy with new options:

```bat
NoAFK.exe --force --tray --start-afk
```

Start Anti-AFK and test the action right away:

```bat
NoAFK.exe --start-afk --utils-test-action
```

Screen saver on a farm PC:

```bat
NoAFK.exe --tray --screen-saver
```

Add No AFK to Bloxstrap, Fishstrap or Voidstrap:

```bat
NoAFK.exe --bloxstrap-integration on
```

Show every flag:

```bat
NoAFK.exe --help
```

**Quoting:** put values that contain spaces, `;`, `@`, `&`, `<` or `>` in double quotes, for example `--discord-mention-target "<@123456789012345678>"`. Command Prompt and PowerShell both treat some of these characters as special.
