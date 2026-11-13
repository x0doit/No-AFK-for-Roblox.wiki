[Русский](Обновления) · **English**

No AFK can tell you when a new version is out, but it never downloads or installs anything by itself. You always update by hand from the Releases page, and it takes about a minute.

## The check at startup

The **Update/Announcement Checker** toggle on the **Misc** page controls it. It's on by default and is stored as the registry value `AutoUpdate`.

- At every start No AFK asks GitHub for the release marked **Latest** in the [No AFK repository](https://github.com/x0doit/No-AFK-for-Roblox) and compares its tag with your version. The request has a 5-second timeout.
- Switching the toggle on runs a check right away.
- There's no repeated check while the program runs. A release published later shows up the next time you start No AFK.

## When a new version is out

- A tray notification **No AFK • Update Available** appears.
- The tray menu gets an item **[?] • Update Available**.
- The **General** page shows an **Update Available** banner above the Discord row, with the channel and the new tag, for example `Preview • v.4.0.0-beta.3-ru.6`.

Clicking the banner or the tray item opens the release page in your browser. If the check fails (no internet, GitHub unreachable), the banner says **Failed to check updates** instead. Click it to try again.

The notification is skipped when tray notifications are off (**Advanced** → **User Interface** → **Disable Tray Notifications**, or `--no-notifications`). The banner and the tray item still appear.

## Checking by hand

- **About window.** Open it from the tray menu (**No AFK by x0doit** → **About No AFK**) or by clicking the No AFK icon in the top-left corner of the main window. Click **Check for Updates**. You'll see **Checking...**, then **Update Found!** (click it again to open the release page), **You are up to date!** or **Failed to check**. This works even when the checker is off.
- **Command line.** `NoAFK.exe --check-updates` checks, shows the result in a message box and exits. It only works while No AFK isn't running; otherwise you get the "already running" message.

## Updating

1. Download the new `.exe` from the [latest release](https://github.com/x0doit/No-AFK-for-Roblox/releases/latest).
2. Quit No AFK: right-click the tray icon → **Exit**. The new version won't start while the old one is running.
3. Replace the old file with the new one.
4. Start it. Settings (in the registry) and macros (`%APPDATA%\AntiAFK-RBX\macros.json`) aren't stored in the exe, so nothing is lost.

## With the check turned off

Turn it off with the **Update/Announcement Checker** toggle, or start No AFK once with `--no-update-check` (the same as `--auto-update off`). Options set from the command line are saved, so the check stays off on later starts until you switch the toggle back on or start with `--auto-update on`.

With the check off, No AFK doesn't contact GitHub at startup, so you get neither update notices nor announcements. Visit the [Releases page](https://github.com/x0doit/No-AFK-for-Roblox/releases/latest) from time to time, or press **Check for Updates** in the About window, and update by hand as described above.

## Version numbers and tags

Release tags look like `v.4.0.0-beta.3-ru.5`:

| Part | Meaning |
|---|---|
| `4.0.0` | base version |
| `-beta.3` | pre-release stage: `alpha`, `beta` or `rc` plus a number; missing on a stable base |
| `-ru.5` | No AFK build number |

- The program writes the same version as `v.4.0.0-beta3-ru.5`. You'll find it in the About window and in the status line of the tray menu, for example **Running • v.4.0.0-beta3-ru.5**.
- A release counts as newer when its base version is higher, or when the base is the same and the build number is higher. For `v.4.0.0-beta.3-ru.5`, both `v.4.0.0-beta.3-ru.6` and `v.4.0.0-beta.4-ru.1` are updates, while `v.4.0.0-beta.3-ru.4` is not.
- Builds on an alpha, beta or rc base belong to the **Preview** channel; the rest are **Stable**. Preview builds show **Pre-release build • v.4.0.0-beta3-ru.5** at the bottom of the main window.

## Announcements

The same toggle also loads a short announcement at startup from `Announcement/announcement.json` in the No AFK repository. When one is active:

- its title (and description) replaces the **Join our Discord** row on the **General** page;
- it appears as an item in the tray menu;
- it may also come with a tray notification at startup.

Clicking the announcement opens the No AFK Discord server. Without an active announcement you see the usual **Join our Discord** row.

See also: [Getting Started](Getting-Started) · [Launch Arguments](Launch-Arguments) · [Settings](Settings)
