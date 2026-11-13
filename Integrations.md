[Русский](Интеграции) · **English**

No AFK works with other software in two ways. **Custom Process Search** points it at other games or programs instead of Roblox, and the launcher integration starts it together with Roblox when you play through Bloxstrap, Fishstrap or Voidstrap.

## Custom Process Search

Normally No AFK looks only for Roblox, that is, windows of `RobloxPlayerBeta.exe`. Custom Process Search gives it your own list of programs, so the anti-AFK cycle can keep another game or app from going idle in the same way.

### Turning it on

1. Open the **Advanced** tab and turn on **Custom Process Search**. The app warns that its clicks, key presses, FPS cap and auto-mute will go to your programs instead of Roblox; confirm with **Yes**.
2. Click the gear button next to the switch. In the **No AFK • Set Custom Search Names** window, enter the names separated by `;` (up to 511 characters).
3. To target only your list and leave Roblox out, also click the button next to it (its tooltip says **Exclude built-in Roblox names**). Otherwise Roblox windows are still found as usual.

In the tray the same options are under **Settings** → **Custom Process Search**: **Enable**, **Set Process Names...** and **Exclude Built-in Names**. The first line of that submenu shows whether the search is on and the start of your list. In **Simple Mode** the submenu is hidden, and clicking these options on the **Advanced** tab takes you to the **Simple Mode** switch.

From the command line, use `--custom-process-search`, `--custom-process-names` and `--custom-process-exclude-builtin` (see [Launch Arguments](Launch-Arguments)). Turning it on with a flag skips the warning.

### How names are matched

Each entry is trimmed and compared without regard to case. A window matches when:

- its program file has exactly that name. `.exe` is added if you left it out, so `mygame` and `mygame.exe` both find `mygame.exe`; or
- its title contains the entry anywhere, so `My Game` finds a window titled "My Game (64-bit)".

Both checks are made for every entry. Windows without a title are skipped, and No AFK uses one window per running program.

| Goal | What to enter |
|---|---|
| Another game instead of Roblox | `mygame.exe`, with **Exclude Built-in Names** on |
| Roblox and another game together | `mygame.exe`, with **Exclude Built-in Names** off |
| A program you only know by its window title | a distinctive part of the title, such as `My Game` |
| Several programs | `mygame.exe;othergame.exe;My Tool` |

### Good to know

- Everything that looks for Roblox uses your list while the search is on: the anti-AFK actions, mute, opacity, hiding, the grid, the FPS Capper, the RAM Cleaner and the reconnect check. That includes **Close All Roblox**: it then closes your other programs too, and force-closes those that don't respond.
- **Skip active** only notices your typing in real Roblox windows, so it never skips a custom target.
- Title matching is broad. A short entry like `Roblox` also matches a browser window with "Roblox" in its title. Prefer the file name when you can.
- No AFK is built for Roblox, so not every feature makes sense in another program. Before you leave the PC alone, start Anti-AFK and try **Test Anti-AFK Action** from the tray **Utils** menu.

## Bloxstrap, Fishstrap and Voidstrap

These launchers can start extra programs together with Roblox. The integration uses this to start No AFK with the game and switch Anti-AFK on by itself.

### Turning it on

Make sure the launcher is installed and is the program Windows uses to open Roblox. Then turn on **Fish/Void/Bloxstrap Integration** on the **Misc** tab (tray: **Settings** → **Fish/Void/Bloxstrap Integration**). The option isn't available in **Simple Mode**. On the command line, `--bloxstrap-integration on` or `off` does the same as the switch.

No AFK then:

1. reads from the registry which program is registered for `roblox-player` links;
2. looks for `Settings.json` or `AppSettings.json` in that program's folder;
3. adds an entry named `AntiAFK-RBX • AutoLaunch` to the `CustomIntegrations` list in that file.

The entry starts `NoAFK.exe` with `--bloxstrap-integration` before Roblox starts (PreLaunch) and lets the launcher close it again afterwards (AutoClose). Turning the switch off removes the entry.

### When you start Roblox through the launcher

- If No AFK isn't running, the launcher starts it in the tray, without the splash screen, and Anti-AFK is switched on right away.
- If No AFK is already running, the launcher's copy closes quietly and your running copy carries on unchanged.
- Your other settings stay as they are, including tray notifications and **Auto-start Anti-AFK**.

### If the switch turns itself off

The integration couldn't be set up, so the switch goes back to off. The reason is shown in a tray notification titled **No AFK • Integration Error**, unless tray notifications are disabled.

| Message | What it means |
|---|---|
| **Could not find a Fishstrap, Voidstrap or Bloxstrap settings file. Make sure the launcher is installed and opens Roblox.** | No program is registered for `roblox-player` links, or its folder has no `Settings.json` or `AppSettings.json`. This happens, for example, when Roblox itself rather than a launcher opens the game. |
| **Could not find/open the launcher settings file.** | The settings file exists but couldn't be opened, for example because it's locked. |
| **Could not find 'CustomIntegrations' array in the launcher settings file.** | The settings file has no `"CustomIntegrations": [` list. |
| **Could not find 'CustomIntegrations' array bounds in the launcher settings file.** | The list starts but its end couldn't be found, so the file may be damaged. |
| **Could not determine the application path.** | No AFK couldn't read where `NoAFK.exe` is, for example because the path is too long. |
| **Failed to write to the launcher settings file. Check permissions.** | The file or its folder can't be written to. |

### Moving NoAFK.exe or coming from AntiAFK-RBX

The entry stores the full path to `NoAFK.exe`. If you move the program, or used this integration in AntiAFK-RBX before, turn the switch off and then on again so the entry points at the current `NoAFK.exe`. Turning it on while an entry with that name already exists changes nothing, so don't skip the "off" step. If the launcher still lists an older entry afterwards, remove it in the launcher.

## Common problems

- **Custom Process Search finds nothing.** Check the file name as Windows shows it in Task Manager on the Details tab, make sure the window has a title, and check whether **Exclude Built-in Names** is on.
- **Anti-AFK is off after the launcher opened Roblox.** No AFK starts before Roblox does and waits up to two minutes for the game window. If Roblox takes longer, it switches Anti-AFK off and shows a tray notification. With **Auto-start Anti-AFK** on, it starts again by itself as soon as the game window appears. Otherwise start it from the tray or with the hotkey (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> by default) once the game is open.
- **Tray notifications don't appear.** Check that **Disable Tray Notifications** is off on the **Advanced** tab under **User Interface**. Older versions turned it on whenever the launcher started No AFK.
- **Roblox starts but No AFK doesn't.** Check that the switch is on, then turn it off and on again to rewrite the launcher entry.

More help: [Troubleshooting](Troubleshooting) or the Discord server https://discord.gg/ayame.
