[Русский](Интерфейс) · **English**

You control No AFK from a main window with six tabs and from the tray icon. This page covers the window, Simple Mode, the tray-only Legacy interface, the language, the startup screens, the About window, the Status Bar, the Screen Saver and the appearance options.

## Main window

On a normal start the main window opens by itself (but not with `--tray` or in the Legacy interface). You can also open it with a left click on the tray icon or with the tray item **Open No AFK**.

- The **Start** / **Stop** button at the bottom runs Anti-AFK. Inside sub-panels it turns into **BACK**.
- The app icon in the top-left corner opens **About**. The × closes the window, but No AFK keeps running in the tray; right-click the × to minimize the window instead.
- Most settings have a **?** button that explains them.
- The bottom line shows short hints and a **wiki** link to this wiki.

### Tabs

| Tab | What's there |
|---|---|
| **General** | **Interval** (with a test button), **Action** (with a gear for delays), **Multi-Instance bypass**, **Macros**, **Instance Manager**, **Timings**, **Simple Mode**; below them, banners for updates, multi-instance errors and announcements |
| **Auto+Utils** | **Auto-start Anti-AFK**, **Auto-Reconnect**, **Reset in all (Esc+R+Enter)**, **Hide/Show Roblox**, **Enable Opacity (70%)**, **Grid Roblox\***, **Mute Roblox**, **FPS Capper (CPU Limiter)**, **RAM Cleaner** |
| **Misc** | **Update/Announcement Checker**, **Close All Roblox**, **Do not sleep**, **I can forget (smart auto-start)**, **Skip active**, **Fish/Void/Bloxstrap Integration**, **Restore Window**, **Screen Saver**, **Import settings** / **Export settings** |
| **Advanced** | **User Interface**, **Status Bar\***, **Custom Process Search**, **User-Safe Mode**, **Language / Язык**, **Action Delays & Repeats**, **Hotkey**, **Reset All Settings** |
| **Statistics** | Counters and **Reset Statistics** |
| **Webhook** | [Discord Webhooks](Discord-Webhooks) |

On **Auto+Utils**, the switch in each row is a saved setting that applies while Anti-AFK runs, and the small buttons act right away. The features themselves are described on [Anti-AFK](Anti-AFK), [Auto-Start](Auto-Start), [Auto-Reconnect](Auto-Reconnect), [Macros](Macros), [Performance](Performance), [Window Management](Window-Management), [Multi-Instance](Multi-Instance), [Integrations](Integrations) and [Settings](Settings).

## Simple Mode

**General → Simple Mode** (off by default) tidies the window by dimming farming and multi-window options: **Reset in all (Esc+R+Enter)**, **Hide/Show Roblox**, **Enable Opacity (70%)**, **Grid Roblox\***, **Mute Roblox**, **I can forget (smart auto-start)**, **Skip active**, **Fish/Void/Bloxstrap Integration**, **Restore Window**, **Instance Manager**, **Custom Process Search**, **Action Delays & Repeats** and **Hotkey**. Clicking a dimmed option takes you to the Simple Mode switch. Dimmed options keep the values they had, and a hotkey that's already on keeps working. In the tray, **Show Roblox**, **Hide Roblox**, **Window Opacity (70%)** and **Grid Snap Roblox\*** disappear, and the Legacy menu shows **╰ (some options hidden)**.

## Legacy (tray) interface

The tray item **Use Legacy UI (Tray)** turns the main window off. All settings move into the tray's right-click menu (see [Tray and Hotkeys](Tray-and-Hotkeys)), and a left click on the icon does nothing. No AFK confirms the switch with **Switched to Legacy (Tray) mode.** and reminds you on later starts that it runs in legacy mode. Uncheck the same item to go back: the main window opens right away. The command-line flag is `--legacy-ui`.

## Language

**Advanced → Language / Язык** switches the interface between English and Russian instantly. In the Legacy tray menu it's **Settings → Language / Язык**. Until you pick one, No AFK follows the Windows display language: Russian on a Russian Windows, English everywhere else. The choice is saved in the `Language` registry value. **Reset All Settings** clears it, so after a restart the app follows Windows again.

## Startup screens

- **First launch.** The **No AFK • First Welcome** window shows **How to Use** (open No AFK, set it up, open Roblox, press Start), the tray icon legend (**OFF**, **ON**, **MULTI**), what the **?** buttons do, links to Discord and GitHub, and a reminder that the project has no website, so download it only from the official source. **Continue** opens the main window. You can bring it back from the tray: **No AFK by x0doit → Show First Welcome**.
- **Later starts.** The main window opens with a loading animation while No AFK finishes its startup tasks; it fades out by itself after 15 s at most. When started with `--tray`, a separate splash window appears instead and closes after 12 s at most. **Disable Splash-Screen** or `--no-splash` turns both off.
- **Pre-release builds** show a **PREVIEW** badge in the title bar and open an **About this build** panel the first time.

## About

Open it from the tray (**No AFK by x0doit → About No AFK**) or with the app icon in the main window. It shows the version, authorship and licence, GitHub and Discord buttons, and a **Check for Updates** line that reads **Checking...**, **Update Found!**, **You are up to date!** or **Failed to check**. When an update is found, clicking the line opens the latest release. More on [Updates](Updates).

## Status Bar

The Status Bar is a small overlay that briefly shows what No AFK is doing: start and stop, actions, reconnects, macros and replies to your clicks. It doesn't take focus or appear in the taskbar. It's on by default.

Next to the **Advanced → Status Bar\*** switch there are three buttons:

- monitor: **Status Bar pinned to primary monitor**, or **Status Bar follows cursor monitor**;
- position: **Status Bar at top** (default) or **Status Bar at bottom**;
- gear: **No AFK • Status Bar Settings** with **App icon**, **Program name** and five event groups: **Events: Start & Stop**, **Events: Actions**, **Events: Auto-Reconnect**, **Events: Macros**, **Events: Interface feedback**. All are on by default.

A message usually stays for about 1.8 s; some stay until the step is done, such as the wait for inactivity before an action. If you turn off both **App icon** and **Program name**, the Status Bar doesn't appear at all. The Legacy tray menu has the same options under **Settings → Status Bar\***, and the command-line flag is `--status-bar`.

## Screen Saver

**Misc → Screen Saver** (**start** / **stop**) covers every monitor with a black screen and a bouncing, colour-changing "No AFK • Screen Saver" text, and hides the mouse cursor. Anti-AFK keeps running underneath, and its action keys still reach Roblox. Clicks don't pass through the saver, though, so Auto-Reconnect and macros that click can't work while it's shown. Move the mouse or click to see the hint; close the saver with <kbd>Esc</kbd>, <kbd>Win</kbd> or the × in the top-right corner. After a few seconds without input, the hint and the bouncing text fade out; the pin button next to the row (**Always show bouncing text in screen saver**) keeps the text on screen. Legacy tray menu: **Settings → Screen Saver** (**Start Screen Saver**, **Always show text**). The saver doesn't keep the PC awake; use **Do not sleep** for that ([Window Management](Window-Management)).

## Appearance

**Advanced → User Interface** (**open**) shows **No AFK • User Interface** with six switches, all off by default:

| Switch | Effect |
|---|---|
| **Disable Splash-Screen** | No loading animation at startup |
| **Disable Acrylic Blur** | Solid dark background instead of the blur, applied at once |
| **Disable UI Animations** | Pages, panels and toggles change instantly |
| **Disable Tray Notifications** | No balloon notifications near the tray icon; the Status Bar and webhooks still work |
| **Keep Window On Top** | The main window stays above other windows |
| **Disable Rounded Corners** | Square corners on the main window and dialogs |
