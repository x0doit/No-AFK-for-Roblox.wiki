[Русский](Настройки) · **English**

No AFK keeps its settings and statistics in the Windows registry and your macros in a separate file. This page covers where everything is stored, backups, moving to another PC, resetting, statistics, and every registry value the app reads and writes.

## Where your data is stored

| What | Where |
|---|---|
| Settings and statistics | registry key `HKEY_CURRENT_USER\Software\Agzes\AntiAFK-RBX` |
| Macros | `%APPDATA%\AntiAFK-RBX\macros.json` |
| Backups you export | wherever you save them (`NoAFK-settings.json`, `NoAFK-macros.json`) |

The key keeps the AntiAFK-RBX name on purpose. No AFK reads the same key, so settings from AntiAFK-RBX carry over without any extra steps. The key is under `HKEY_CURRENT_USER`, so every Windows user on the PC has their own settings.

No AFK saves your settings when you change something and again when it exits.

## Backing up and restoring

### Export

1. Open the **Misc** tab and click **Export settings** at the bottom. In the tray it's **Settings** → **Export Settings...**.
2. Choose where to save `NoAFK-settings.json`.
3. Answer **Also export macros?**. Choose Yes to save a copy of your macros as `NoAFK-macros.json` too.

The file is plain JSON and uses the same names as the registry values below. **Instance Manager** presets are packed into one `InstancePresetsData` entry. Your Discord webhook URL is never written: it's replaced with `[REDACTED]`, so you can share a backup safely. The interface language isn't exported.

### Import

1. Click **Import settings** on the **Misc** tab (tray: **Settings** → **Import Settings...**) and pick the JSON file.
2. Values in the file replace your current ones. Anything missing from the file stays as it is, so a short hand-made file works too. Out-of-range numbers are corrected the same way as on start-up.
3. Your current webhook URL is kept if the file has `[REDACTED]`, no URL, or an invalid one. If the file has a different valid URL, the app asks whether to keep the imported one.
4. **Also import macros?** lets you pick a macros file next. No AFK checks that it really is a macros file and makes a backup of your `macros.json`. If the new file can't be read, it restores your old macros.

Imported settings apply right away: hotkeys are registered again, and the FPS Capper and window opacity are refreshed.

**Moving to another PC:** export on the old PC, copy both files over, import them on the new PC, then paste your webhook URL again.

## Resetting to defaults

Use **Reset All Settings** at the bottom of the **Advanced** tab, **Settings** → **Reset Settings** in the tray, or `--reset-settings` on the [command line](Launch-Arguments). After you confirm, No AFK deletes its registry key and writes the defaults back. This resets:

- every option, including hotkeys and the **User Interface** switches;
- all statistics;
- the webhook URL (cleared) and the mention target (back to `@everyone`);
- **Instance Manager** presets (back to **Default**, **All off** and **All on**);
- the welcome screen, which appears again on the next start.

Your macros file isn't touched. The saved interface language is deleted along with the key. The app keeps its current language until you close it, then follows the Windows display language until you pick a language again.

## Statistics

The **Statistics** tab shows **Total AFK Time**, **Actions Performed**, **Last Action**, **Auto Reconnects**, **Longest Session**, **Webhooks Sent**, **Program Launches** and **AFK Sessions**. The tray **Statistics** submenu shows the same numbers and has **Current Timings...**.

- Counters are written to the registry together with your settings, when No AFK exits normally, and once a minute while Anti-AFK is running. Close the app with **Exit** in the tray rather than ending it in Task Manager.
- **Last Action** isn't stored. After a restart it shows **Never** until the first action.
- **Webhooks Sent** counts messages that Discord accepted, test messages included.
- **Reset Statistics** (on the tab or in the tray submenu) sets every counter to zero after a confirmation. This can't be undone.

## Editing the registry by hand

1. Close No AFK with **Exit** in the tray. It writes every value when it exits, so changes made while it's running get overwritten.
2. Open `regedit`, go to `HKEY_CURRENT_USER\Software\Agzes\AntiAFK-RBX` and edit the values.
3. Start No AFK again. Values outside their range are corrected on start-up.

Export a backup first if you aren't sure.

## Registry values

Switches are `REG_DWORD`: 1 means on, 0 means off. "Default" is the value on a fresh install and after a reset. Ranges in brackets are what the app accepts when it reads the value.

### Anti-AFK

| Value | Type | Default | Meaning |
|---|---|---|---|
| `SelectedTime` | REG_DWORD | 540 | **Interval** between actions, seconds. Read as 1–86400; the interface allows up to 1200. |
| `SelectedAction` | REG_DWORD | 1 | **Action**: 0 **Space (Jump)**, 1 **W/S**, 2 **Zoom (I/O)**, 3 **Random\***, 4 **Macros Only**. |
| `UserSafeMode` | REG_DWORD | 2 | **User-Safe Mode**: 0 Off, 1 Legacy, 2 Beta. |
| `ActionPreset` | REG_DWORD | 0 | **Action Preset**: 0 **Default**, 1 **Safe**, 2 **Custom**. Other values become 0. |
| `PreActionDelay` | REG_DWORD | 55 | **Delay Before Action**, ms (0–10000, otherwise 55). |
| `KeyPressDelay` | REG_DWORD | 25 | **Key Press Delay**: how long a key is held, ms (1–5000, otherwise 25). |
| `PostActionDelay` | REG_DWORD | 55 | **Delay After Action**, ms (0–10000, otherwise 55). |
| `ActionRepeatCount` | REG_DWORD | 3 | **Action Repeat Count** per window (1–100, otherwise 3). |
| `AutoReset` | REG_DWORD | 0 | **Reset in all (Esc+R+Enter)** after each action. |

### Auto-start and reconnect

| Value | Type | Default | Meaning |
|---|---|---|---|
| `AutoStartAfk` | REG_DWORD | 0 | **Auto-start Anti-AFK** when a Roblox window appears. |
| `AfkReminder` | REG_DWORD | 0 | **I can forget (smart auto-start)**: reminder after 18 minutes of inactivity, start at 19. |
| `SkipActive` | REG_DWORD | 0 | **Skip active**: leave out windows you've just used. |
| `AutoReconnect` | REG_DWORD | 1 | **Auto-Reconnect** after a disconnect. |
| `ReconnectCheckInterval` | REG_DWORD | 0 | **Reconnect Interval**: extra check every N seconds; 0 = only with the main cycle (0–86400). |
| `ReconnectMacroDelaySec` | REG_DWORD | 60 | Wait before reconnect macros run, seconds (0–3600). |

### Multi-instance

| Value | Type | Default | Meaning |
|---|---|---|---|
| `MultiSupport` | REG_DWORD | 0 | **Multi-Instance bypass**: allow several Roblox clients. |
| `MultiInstanceInterval` | REG_DWORD | 0 | **Multi-Instance Delay**: pause between windows in one cycle, ms. 0 or 50–60000, anything else becomes 0. |
| `InstancePresetCount` | REG_DWORD | 3 | Number of **Instance Manager** presets (read only if 1–32). |
| `InstancePreset0` … `InstancePreset31` | REG_SZ | 3 built-in | One preset per value, format below. |

A preset string looks like `name|n1,n2,…,n23|AFK macros|reconnect macros|interval macros`, where each macro list is names separated by commas. The 23 numbers come in this order (1 = yes, 0 = no):

- Anti-AFK: override, on; mute: override, on;
- opacity: override, on, alpha (0–255, 180 = 70%); hide: override, on;
- FPS limit: override, on, FPS; reconnect: override, on; reset: override, on;
- timer: override, on, seconds; macros: override, on;
- reconnect macros on; interval macros on.

### Windows

| Value | Type | Default | Meaning |
|---|---|---|---|
| `AutoHideRoblox` | REG_DWORD | 0 | **Hide/Show Roblox**: hide Roblox windows while Anti-AFK runs. |
| `WindowOpacity` | REG_DWORD | 0 | **Window Opacity (70%)**: semi-transparent Roblox windows all the time. |
| `AutoOpacity` | REG_DWORD | 0 | **Enable Opacity (70%)**: semi-transparent only while Anti-AFK runs. |
| `AutoGrid` | REG_DWORD | 0 | **Grid Roblox\***: re-arrange the grid whenever the set of windows changes. |
| `RestoreMethod` | REG_DWORD | 1 | **Restore Window**: 0 Off, 1 SetForeground, 2 Alt+Tab (Legacy), 3 Smart Alt+Tab. |
| `DoNotSleep` | REG_DWORD | 0 | **Do not sleep**: keep the PC and monitor awake while Anti-AFK runs. |
| `GridMode` | REG_DWORD | 0 | **Grid Mode**: 0 **Auto (fit to screen)**, 1 **Fixed window size**, 2 **Fixed columns**, 3 **Fixed rows**, 4 **Fixed window width**, 5 **Fixed window height**. |
| `GridFixedWinW` | REG_DWORD | 800 | Window width for modes 1 and 4, px (100–4000 in the interface). |
| `GridFixedWinH` | REG_DWORD | 600 | Window height for modes 1 and 5, px (100–4000 in the interface). |
| `GridFixedCols` | REG_DWORD | 2 | Columns for mode 2 (1–20 in the interface). |
| `GridFixedRows` | REG_DWORD | 2 | Rows for mode 3 (1–20 in the interface). |
| `GridSpacingBetween` | REG_DWORD | 7 | **Spacing between** windows, px (0–200 in the interface). Becomes 0 after a reset or if the value is missing. |
| `GridSpacingBorders` | REG_DWORD | 8 | **Spacing from borders**, px (0–200 in the interface). Becomes 0 after a reset or if the value is missing. |
| `GridForceSmall` | REG_DWORD | 0 | **Force small window**: let the grid make windows smaller than usual. |
| `GridAllMonitors` | REG_DWORD | 0 | **Use all monitors** for the grid. |
| `GridKeepAspectRatio` | REG_DWORD | 1 | **Keep 4:3 aspect ratio**. |

### Performance and sound

| Value | Type | Default | Meaning |
|---|---|---|---|
| `FpsLimit` | REG_DWORD | 0 | **FPS Capper (CPU Limiter)** limit, 0 = off (0–60). |
| `CpuLimitMode` | REG_DWORD | 0 | **Capper Mode**: 0 **FPS Target**, 1 **CPU Limit %**. |
| `CpuLimitPercent` | REG_DWORD | 90 | **CPU Limit %** in CPU mode (1–99). |
| `CpuLimitPeriod` | REG_DWORD | 100 | **Cycle Period (ms)** in CPU mode (10–200). |
| `UnlockFpsOnFocus` | REG_DWORD | 0 | **Unlock FPS on Focus**: no limit for the window you're using. |
| `RamCleanerEnabled` | REG_DWORD | 0 | **RAM Cleaner**: start it together with Anti-AFK. |
| `RamCleanerMode` | REG_DWORD | 0 | **RAM Cleaner Mode**: 0 **Time Cycle**, 1 **Smart Clean**, 2 **Hybrid**. Other values become 0 and turn the cleaner off. |
| `RamCleanerInterval` | REG_DWORD | 120 | **Clean Cycle Time**, seconds (1–86400). |
| `RamCleanerLimit` | REG_DWORD | 500 | **RAM Limit**, MB (50–16384). |
| `AutoMute` | REG_DWORD | 0 | **Mute Roblox** while Anti-AFK runs. |
| `UnmuteOnFocus` | REG_DWORD | 0 | **Unmute on Focus**: the window you're using keeps its sound. |

### Hotkeys

| Value | Type | Default | Meaning |
|---|---|---|---|
| `HotkeyEnabled` | REG_DWORD | 1 | Start/Stop **Hotkey** on. |
| `HotkeyModifiers` | REG_DWORD | 6 | Its modifier keys, added together: 1 Alt, 2 Ctrl, 4 Shift, 8 Win. 6 = Ctrl+Shift. |
| `HotkeyVk` | REG_DWORD | 112 | Its key as a Windows virtual-key code. 112 = F1. |
| `GridHotkeyEnabled` | REG_DWORD | 1 | **Grid Hotkey** on. |
| `GridHotkeyModifiers` | REG_DWORD | 6 | Same values as `HotkeyModifiers`. |
| `GridHotkeyVk` | REG_DWORD | 113 | 113 = F2. |

### Interface

| Value | Type | Default | Meaning |
|---|---|---|---|
| `Language` | REG_DWORD | not set | **Language / Язык**: 1 English, 2 Russian. If it's missing or holds anything else, the app uses Russian when the Windows display language is Russian, and English otherwise. |
| `UseLegacyUI` | REG_DWORD | 0 | **Use Legacy UI (Tray)**: tray menu only. |
| `SimpleMode` | REG_DWORD | 0 | **Simple Mode**. |
| `StatusBarEnabled` | REG_DWORD | 1 | **Status Bar\*** overlay. |
| `StatusBarPrimaryMonitor` | REG_DWORD | 0 | 1 = always show the status bar on the primary monitor. |
| `StatusBarPositionBottom` | REG_DWORD | 0 | 1 = bottom of the screen, 0 = top. |
| `StatusBarShowIcon` | REG_DWORD | 1 | Status bar element **App icon**. |
| `StatusBarShowBrand` | REG_DWORD | 1 | Status bar element **Program name**. |
| `StatusBarEventSession` | REG_DWORD | 1 | **Events: Start & Stop**. |
| `StatusBarEventAction` | REG_DWORD | 1 | **Events: Actions**. |
| `StatusBarEventReconnect` | REG_DWORD | 1 | **Events: Auto-Reconnect**. |
| `StatusBarEventMacro` | REG_DWORD | 1 | **Events: Macros**. |
| `StatusBarEventUi` | REG_DWORD | 1 | **Events: Interface feedback**. |
| `DisableSplash` | REG_DWORD | 0 | **Disable Splash-Screen**. |
| `DisableAcrylic` | REG_DWORD | 0 | **Disable Acrylic Blur**. |
| `DisableAnimations` | REG_DWORD | 0 | **Disable UI Animations**. |
| `DisableNotifications` | REG_DWORD | 0 | **Disable Tray Notifications**. |
| `KeepWindowOnTop` | REG_DWORD | 0 | **Keep Window On Top**. |
| `DisableWindowCorners` | REG_DWORD | 0 | **Disable Rounded Corners**. |
| `SsAlwaysShowText` | REG_DWORD | 0 | Screen saver: **Always show Exit**. |

### Discord webhook

| Value | Type | Default | Meaning |
|---|---|---|---|
| `DiscordWebhookEnabled` | REG_DWORD | 0 | **Enable webhook** (master switch). |
| `DiscordWebhookUrl` | REG_SZ | empty | Webhook URL. Spaces are removed, up to 2048 characters. Never exported. |
| `DiscordNotifyStart` | REG_DWORD | 1 | Start messages. The **Start / Stop** switch sets this value and the next one together. |
| `DiscordNotifyStop` | REG_DWORD | 1 | Stop messages. |
| `DiscordNotifyAction` | REG_DWORD | 0 | **Action**: a message after every cycle. |
| `DiscordNotifyReconnect` | REG_DWORD | 1 | **Reconnect** messages. |
| `DiscordNotifyErrors` | REG_DWORD | 1 | **Errors** messages. |
| `DiscordNotifyReset` | REG_DWORD | 0 | Auto Reset messages. There's no switch for it in the interface. |
| `DiscordNotifyMacro` | REG_DWORD | 0 | **Macros** messages. |
| `DiscordNotifyIntervalMacros` | REG_DWORD | 0 | **Interval Macros** on/off messages. |
| `DiscordNotifyHeartbeat` | REG_DWORD | 0 | **Heartbeat** messages. |
| `DiscordHeartbeatIntervalMin` | REG_DWORD | 60 | Heartbeat interval, minutes (5–1440). |
| `DiscordNotifyUtilsRam` | REG_DWORD | 0 | **RAM Cleaner** messages. |
| `DiscordDisableEmbed` | REG_DWORD | 0 | **Disable embed**: plain text instead of embeds. |
| `DiscordMentionOnErrors` | REG_DWORD | 0 | **Mention on errors**. |
| `DiscordMentionTarget` | REG_SZ | `@everyone` | Who gets mentioned. |
| `DiscordUseDefaultName` | REG_DWORD | 0 | **Default name**. |
| `DiscordUseDefaultAvatar` | REG_DWORD | 0 | **Default avatar**. |
| `DiscordUseTimestamp` | REG_DWORD | 1 | **Timestamp**. |

### Updates and integrations

| Value | Type | Default | Meaning |
|---|---|---|---|
| `AutoUpdate` | REG_DWORD | 1 | **Update/Announcement Checker** on start-up. |
| `BloxstrapIntegration` | REG_DWORD | 0 | State of the **Fish/Void/Bloxstrap Integration** switch. Only the switch itself edits the launcher's settings. |
| `UseCustomProcessSearch` | REG_DWORD | 0 | **Custom Process Search**. |
| `CustomProcessNames` | REG_SZ | empty | Process names or parts of window titles, separated by `;`. |
| `ExcludeBuiltinNames` | REG_DWORD | 0 | **Exclude Built-in Names**: stop targeting `RobloxPlayerBeta.exe`. |

### Statistics

| Value | Type | Default | Meaning |
|---|---|---|---|
| `TotalAfkTime` | REG_QWORD | 0 | **Total AFK Time** of finished sessions, seconds. |
| `AfkActions` | REG_QWORD | 0 | **Actions Performed** (interval macro runs count too). |
| `AutoReconnects` | REG_QWORD | 0 | **Auto Reconnects**. |
| `LongestAfkSession` | REG_QWORD | 0 | **Longest Session**, seconds. |
| `DiscordWebhooksSent` | REG_QWORD | 0 | **Webhooks Sent**. |
| `ProgramLaunches` | REG_QWORD | 0 | **Program Launches**. |
| `AfkSessionsCompleted` | REG_QWORD | 0 | **AFK Sessions** completed. |

### Service flags

| Value | Type | Default | Meaning |
|---|---|---|---|
| `FirstWelcomeShown` | REG_DWORD | 0 | 1 once the welcome screen is done (or after a start with `--tray`). Set it to 0 to see the welcome screen again. |
| `PreviewAlphaNotify` | REG_DWORD | 0 | 1 once the notice about a pre-release build has been shown. |
| `TutorialShown` | REG_DWORD | 0 | Kept for compatibility. This version doesn't change it. |
