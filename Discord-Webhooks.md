[Русский](Discord-вебхуки) · **English**

No AFK can post short status messages to a Discord channel through a webhook: when Anti-AFK starts or stops, when something goes wrong, when Roblox needed a reconnect, and more. It's a simple way to keep an eye on a PC that runs while you're away.

## Setting it up

1. In Discord, open the settings of the channel (or the server), go to Integrations → Webhooks, create a webhook and copy its URL. You need permission to manage webhooks on that server.
2. In No AFK, open the **Webhook** tab and turn on **Enable webhook**. Until you do, every other option on the tab is greyed out.
3. Put the URL in the field: **Paste** replaces the field with whatever is on the clipboard, or click the field and press <kbd>Ctrl</kbd>+<kbd>V</kbd>. Spaces and line breaks are removed, and the field takes up to 2048 characters.
4. Click **Send Test**. A message box shows "Test message sent successfully (HTTP …)" or why it failed, including the HTTP status and Discord's reply.
5. Choose the events you want (see below). Changes are saved right away.

The tray has the same options under **Discord Webhook**. Its first line shows **Webhook URL • Configured** or **Webhook URL • Not set**, and **Set Webhook URL...**, **Paste URL from Clipboard**, **Clear Webhook URL** and **Send Test Webhook** manage the URL from there.

### Which URLs work

The URL must start with `https://`, use the host `discord.com`, `discordapp.com`, `canary.discord.com` or `ptb.discord.com`, and have the path `/api/webhooks/<number>/<token>`. Any other text is saved but never used: nothing is sent, and **Send Test** asks for a valid URL first.

## Events

| Switch | Default | When a message is sent |
|---|---|---|
| **Start / Stop** | on | Anti-AFK started (by you, by **Auto-start Anti-AFK**, by **I can forget (smart auto-start)** or from the command line) or stopped (by you, or because Roblox closed while Auto-start is on). |
| **Action** | off | After every cycle in which No AFK performed an action. With a short interval, that's a lot of messages. |
| **Reconnect** | on | When **Auto-Reconnect** presses the reconnect button. |
| **Errors** | on | Anti-AFK turned itself off because the Roblox window disappeared (with Auto-start off), or couldn't start because no Roblox window was found. |
| **Macros** | off | Every time a macro runs from a trigger, with the macro name and the window title. |
| **Interval Macros** | off | Interval macro mode was turned on or off, by you or together with Anti-AFK. |
| **Heartbeat** | off | Regularly while Anti-AFK runs (see below). |
| **RAM Cleaner** | off | The automatic RAM Cleaner cleaned Roblox processes; the message says how many. |

Two more message types have no switch on the tab. A test message is always sent when you press **Send Test**. Auto Reset messages (after **Reset in all (Esc+R+Enter)** or a manual reset of all windows) depend only on the registry value `DiscordNotifyReset`, which is off by default; see [Settings](Settings).

Embed colours: blue for starts, actions, reconnects, resets, tests and interval macros turning on; red for stops and errors; purple for macros; grey for interval macros turning off; green for the heartbeat; orange for the RAM Cleaner.

## What a message looks like

By default every message is an embed with:

- an author line "No AFK" plus the version, linking to the project page;
- a title such as "Anti-AFK Started" or "Anti-AFK Error";
- a short description. A start message shows how many windows were found, the action, the interval and the extras that are on (Reconnect, Reset, Do Not Sleep, FPS Capper), then your totals. A stop message gives the reason and the numbers for the session;
- the time of the event in UTC, if **Timestamp** is on.

Messages are written in the interface language and posted under the name "No AFK" with the No AFK icon. Turn on **Default name** or **Default avatar** to show the name or picture you gave the webhook in Discord instead.

**Disable embed** sends a single line of plain text that starts with "No AFK" and the version. It suits simple log channels and phone previews.

## Mentions

**Mention on errors** adds a mention to **Errors** and **Reconnect** messages, so you get pinged when something needs attention. Other messages never mention anyone.

Pick who gets mentioned with the gear button next to the switch (tray: **Set Mention Target...**). The default is `@everyone`.

| You enter | Result |
|---|---|
| `@everyone` | pings everyone in the channel |
| `123456789012345678` (digits only) | pings that user; saved as `<@123456789012345678>` |
| `&123456789012345678` | pings that role; saved as `<@&123456789012345678>` |
| `<@…>` or `<@&…>` | used as typed |

An empty field goes back to `@everyone`. You can copy user and role IDs in Discord once Developer Mode is on.

## Heartbeat

The heartbeat is a regular "still running" message while Anti-AFK is on. It shows the session time and the seconds until the next action, followed by your numbers.

- Set the interval with the clock button next to **Heartbeat** (tray: **Heartbeat Interval • 60 min**): 5 to 1440 minutes, 60 by default.
- The first heartbeat comes one full interval after Anti-AFK starts. Stopping Anti-AFK resets the timer, and nothing is sent while it's off.

## Delivery and privacy

- Messages wait in a queue and go out one at a time in the background, so a slow or broken webhook never holds up Anti-AFK. Up to 64 messages can wait; when the queue is full, the oldest one is dropped.
- Each request gives up after 15 seconds. No AFK uses your Windows proxy settings.
- Failed deliveries aren't reported; only **Send Test** shows errors. Every message Discord accepts adds one to **Webhooks Sent** on the **Statistics** tab.
- The URL stays on your PC, in the registry value `DiscordWebhookUrl`. Settings exports replace it with `[REDACTED]`. Anyone who has the URL can post to your channel, so don't share it.

## Command line

| Flag | Value | Same as |
|---|---|---|
| `--discord-webhook` | `on` / `off` | **Enable webhook** |
| `--discord-webhook-url` | URL | the URL field |
| `--discord-mention-target` | target | the mention target |
| `--discord-notify-start` | `on` / `off` | **Start / Stop** |
| `--discord-notify-action` | `on` / `off` | **Action** |
| `--discord-notify-reconnect` | `on` / `off` | **Reconnect** |
| `--discord-notify-errors` | `on` / `off` | **Errors** |
| `--discord-disable-embed` | `on` / `off` | **Disable embed** |
| `--discord-mention-on-errors` | `on` / `off` | **Mention on errors** |

Macros, interval macros, heartbeat, RAM Cleaner, name, avatar and timestamp have no flags. See [Launch Arguments](Launch-Arguments) for how flags work and for examples.

## Common problems

- **Nothing arrives.** Check that **Enable webhook** and the event's switch are on, then press **Send Test** and read Discord's answer in the message box.
- **Too many messages.** Turn off **Action**. **Start / Stop**, **Errors** and a **Heartbeat** with a long interval are usually enough.
- **No ping on errors.** **Mention on errors** only applies to **Errors** and **Reconnect** messages. Check the mention target format above.
- **Nothing is sent on a new PC after importing settings.** Exports never contain the URL, so paste it again.
