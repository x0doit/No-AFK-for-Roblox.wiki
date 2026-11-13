[Русский](Решение-проблем) · **English**

Find your symptom below and work through the fixes. If nothing helps, ask in Discord; the last section lists what to include.

## The program doesn't start

| Symptom | Fix |
|---|---|
| `MSVCP140.dll`, `VCRUNTIME140.dll` or `VCRUNTIME140_1.dll` was not found | Install the [Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe), then start No AFK again. |
| **Windows protected your PC** | Click **More info** → **Run anyway**. SmartScreen shows this for programs without a digital signature. |
| The exe vanished or is blocked | Your antivirus may have quarantined it. Restore it and add an exception, or build No AFK yourself ([How to compile](How-To-Compile)). Download only from the [Releases page](https://github.com/x0doit/No-AFK-for-Roblox/releases/latest). |
| Nothing seems to happen | No AFK is probably already in the tray. Check the hidden icons (the ^ arrow next to the clock). |
| **No AFK is already running.** | Only one copy can run. Use the one in the tray, quit it with **Exit**, or start the new copy with `--force` to replace it. A running AntiAFK-RBX counts too: quit it first. |
| Left-clicking the tray icon does nothing | The Legacy (tray) interface is on. Right-click the icon and untick **Use Legacy UI (Tray)**. |

## "Roblox window not found"

You get **No AFK • Error** with **Roblox window not found!**, and the Start button shows **Roblox not found**.

- Open Roblox and join a game first, then press **Start**.
- No AFK looks for the Roblox player process `RobloxPlayerBeta.exe`. For a program with a different name, use **Custom Process Search** ([Integrations](Integrations)).
- If **Custom Process Search** is on, make sure **Exclude Built-in Names** is off; otherwise Roblox itself is ignored.
- A Roblox window that another program has hidden is ignored. Show it first.
- When the last Roblox window closes, anti-AFK stops by itself (**No AFK • Auto-Stopped**). That's expected. With **Auto-start Anti-AFK** on, it starts again when Roblox opens.

## Still getting kicked (error 278)

1. Make sure anti-AFK was running: the tray icon is blue or crimson while it runs.
2. Open **Timings** (**General**). **Last action** should never be older than your interval.
3. Keep **Interval** at 9 minutes; it has to stay well under 20.
4. Press the ▶ test button next to **Interval** and watch the game. If nothing happens, choose another **Action**.
5. **Macros Only** without an enabled AFK macro does nothing. No AFK warns you about this when you press **Start**.
6. Check that the window isn't excluded: **Skip active** skips a window you pressed keys in during the last 3 seconds, and the **Instance Manager** can turn anti-AFK off for single windows.
7. A hidden Roblox window is skipped, and the Status Bar says **Anti-AFK skipped: Roblox window is hidden**. Show the window again, for example with tray → **Show Roblox**.
8. Make sure the PC didn't sleep: switch on **Do not sleep** (**Misc**) or set sleep to **Never** in Windows. After restarting No AFK, switch **Do not sleep** off and on again so it takes effect. And don't lock the PC with <kbd>Win</kbd>+<kbd>L</kbd>.
9. If Roblox runs as administrator, run No AFK as administrator too.

## Focus problems

- **Couldn't switch to Roblox • retrying in 15 sec** in the Status Bar: Windows refused to bring Roblox to the front, usually because you used the PC in the last few minutes. No AFK forces the switch (tapping <kbd>Alt</kbd> if needed) and retries only the windows it missed: every 15 seconds for 8 attempts, then every 60 seconds.
- Tray warning **No AFK • Can't reach Roblox**: a Roblox window has gone 18 minutes without input and the switch still fails. Click the Roblox window yourself.
- You only get that warning while tray notifications are on: **Disable Tray Notifications** (**Advanced** → **User Interface**) must be off. The `--no-notifications` flag turns it on, and so does a start through the Fishstrap / Voidstrap / Bloxstrap integration.
- After an action you aren't returned to your window: change **Restore Window** (**Misc**). **SetForeground** is the default; with several Roblox windows try **Smart Alt+Tab**; **Off** leaves Roblox in front.
- The action takes a while to come: with User-Safe on, No AFK waits for 3 seconds without input (**Waiting 3s inactivity • force in …s**). It acts anyway after 60 seconds, sooner when the kick is close.

## Russian or English interface

- Until you choose, No AFK follows the Windows display language: Russian on a Russian Windows, English everywhere else.
- To switch: **Advanced** → **Language / Язык** → **English** or **Русский (перевод: x0doit)**. The main window and the tray menu change at once.
- With the Legacy (tray) interface: tray → **Settings** → **Language / Язык**.
- The choice is saved as the registry value `Language` (1 = English, 2 = Russian) in `HKCU\Software\Agzes\AntiAFK-RBX`. Delete the value to follow Windows again.
- Technical names such as W/S, SetForeground and command-line flags stay the same in both languages.

## The hotkey doesn't work

**Hotkey is in use by another program** means another app already took the combination. Choose a different one: tray → **Change Hotkey...**. See [Tray and Hotkeys](Tray-and-Hotkeys).

## Reporting a bug

Ask in our Discord: https://discord.gg/ayame (GitHub Issues are turned off). Please include:

- your version: About window, or the status line in the tray menu (for example **Running • v.4.0.0-beta3-ru.5**);
- your Windows version and how many Roblox windows you run;
- what you did, what you expected and what happened, with the exact text of any Status Bar message or notification;
- a screenshot and, if settings might matter, the file from **Export settings** (it doesn't contain your webhook URL).
