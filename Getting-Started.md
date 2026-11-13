[Русский](Начало-работы) · **English**

This guide takes you from the download to a running anti-AFK in a few minutes. The default settings already suit most games, so you can start right away and fine-tune later.

## What you need

- Windows 10 or 11, 64-bit.
- Roblox on the same PC.
- The Microsoft Visual C++ Redistributable (x64). Many PCs already have it; step 2 shows what to do if yours doesn't.

## 1. Download

1. Open the [latest release](https://github.com/x0doit/No-AFK-for-Roblox/releases/latest) and download the `NoAFK…exe` file under **Assets**.
2. Put it in any folder you like and run it. There's no installer: settings are kept in the Windows registry, not next to the file.

Download No AFK only from that page. The project has no website, so a site offering "No AFK" for download isn't ours.

## 2. If Windows stops it

| What you see | What to do |
|---|---|
| **Windows protected your PC** (SmartScreen) | Click **More info**, then **Run anyway**. The warning appears because the file has no digital signature. |
| `MSVCP140.dll`, `VCRUNTIME140.dll` or `VCRUNTIME140_1.dll` was not found | Install the [Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe) and start No AFK again. |

Other startup problems: [Troubleshooting](Troubleshooting).

## 3. First launch

The first start opens the **No AFK • First Welcome** window. It shows the four basic steps, what the tray icons mean and where to get help. Press **Continue** and the main window opens.

- The welcome window appears only once. To see it again, right-click the tray icon → **No AFK by x0doit** → **Show First Welcome**.
- Beta builds also show an **About this build** note once. Press **continue** at the bottom to close it.
- Most settings have a **?** button with a short explanation.
- The **wiki** button at the bottom of the **General** page opens this wiki.

## 4. Start anti-AFK

1. Open Roblox and join a game.
2. Press the big **Start** button at the bottom of the main window.
3. The button turns into **Stop**, the tray icon turns blue and the Status Bar shows **Anti-AFK started**.

The first action runs right away. With User-Safe Mode on, it waits until you leave the mouse and keyboard alone for 3 seconds. After that, No AFK acts once per interval. If no Roblox window is open, the button shows **Roblox not found** and nothing starts.

The defaults suit most games:

| Setting | Page | Default |
|---|---|---|
| **Interval** | **General** | 540 sec (9 min) |
| **Action** | **General** | W/S |
| **User-Safe Mode** | **Advanced** | **Beta** |

More: [Anti-AFK](Anti-AFK), [User-Safe Mode](User-Safe-Mode).

## 5. The tray icon

Closing the main window doesn't quit No AFK: it keeps working in the system tray. If you can't see the icon, open the hidden icons (the ^ arrow next to the clock).

- **Left-click** opens the main window. **Right-click** opens the menu with **Start Anti-AFK**, **Stop Anti-AFK**, **Open No AFK** and **Exit**.
- Icon colour: dark means stopped, blue means running, crimson means running with **Multi-Instance bypass** on.
- <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> starts and stops anti-AFK from any window.
- To quit completely, right-click the icon → **Exit**.

More: [Tray and Hotkeys](Tray-and-Hotkeys).

## 6. Updates

**Update/Announcement Checker** on the **Misc** page is on by default. At every start No AFK checks GitHub and tells you when a new version is out. To update, download the new exe, quit the old one (tray → **Exit**), replace the file and start it. Your settings and macros stay. Details: [Updates](Updates).

## Moving over from AntiAFK-RBX

No AFK reads its settings and macros from the same places as AntiAFK-RBX, so your setup comes with you.

1. Quit AntiAFK-RBX first: right-click its tray icon → **Exit**. Both programs share one "already running" check, so while the old one runs, No AFK only reports that it's already running and opens the old window.
2. Start `NoAFK.exe`. It picks up the settings in `HKCU\Software\Agzes\AntiAFK-RBX` and the macros in `%APPDATA%\AntiAFK-RBX\macros.json`, including hotkeys and statistics. If you'd already seen the welcome window in AntiAFK-RBX, it won't appear again.
3. Delete the old exe, or at least stop starting it: both programs would read and change the same settings.

Next: [Tips](Tips) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)
