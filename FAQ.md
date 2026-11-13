[Русский](Частые-вопросы) · **English**

Short, honest answers to the questions people ask most. For step-by-step fixes, see [Troubleshooting](Troubleshooting).

## Safety and privacy

### Is it safe? Can I get banned?

No AFK doesn't inject anything into Roblox and doesn't read or change its memory. Anti-AFK does what you could do by hand: it brings the Roblox window to the front and presses keys (W/S, Space, I/O or your macro). A few optional tools act on the Roblox process through standard Windows functions: **FPS Capper (CPU Limiter)** pauses its threads in short bursts, **RAM Cleaner** trims its memory and **Close All Roblox** closes it.

Whether automated input is allowed is up to Roblox and to each game's developer. We can't promise that any account is safe. Read the rules of the games you play and use No AFK at your own risk.

### Does it cost anything? Does it need my Roblox account?

It's free and open source under the MIT License, with no ads. It never asks for your Roblox login, password or cookies.

### What does it send over the internet?

Only three things:

- the update check: one request to GitHub for the latest No AFK release;
- the announcement: one small file from the No AFK repository on GitHub;
- Discord webhook messages, if you set up a webhook yourself.

The first two happen at startup while **Update/Announcement Checker** (**Misc**) is on. There's no telemetry.

### Does it need administrator rights?

No. The one exception: if Roblox runs as administrator, Windows won't let a normal program send keys to it. Then run No AFK as administrator too, or better, run neither of them that way.

### Why do SmartScreen or my antivirus warn about it?

The exe has no digital signature, and it simulates key presses, which security tools treat with suspicion. Download it only from the [Releases page](https://github.com/x0doit/No-AFK-for-Roblox/releases/latest), or build it yourself: [How to compile](How-To-Compile).

## How it works

### What's error 278, and why 9 minutes?

Roblox disconnects you after 20 minutes without input, and that disconnect comes with error code 278. No AFK presses a key in Roblox once per **Interval**, 9 minutes by default. That resets Roblox's timer and leaves room for another attempt if one action misses.

### Why does the screen flicker every few minutes?

That's the action itself. Windows delivers key presses only to the window in front, so No AFK brings Roblox forward for a moment, presses the keys and returns you to your window (the **Restore Window** setting on **Misc**). A minimized Roblox window is restored for the action and minimized again.

Windows sometimes refuses the switch, usually when you've used the PC in the last few minutes, and may flash the Roblox button on the taskbar instead. No AFK then forces the switch, tapping <kbd>Alt</kbd> if it has to (never while you hold a key), and retries the missed windows 15 seconds later.

### Will it press keys while I'm typing or playing?

Not with **User-Safe Mode** (**Beta** by default). Before each action it waits until you've left the keyboard and mouse alone for 3 seconds. It waits 60 seconds at most, and less when Roblox's limit is close: the wait always ends at least a minute before the 20-minute kick. More: [User-Safe Mode](User-Safe-Mode).

### Can I minimize Roblox or lock the PC?

Minimize, yes. Lock with <kbd>Win</kbd>+<kbd>L</kbd>, no: on a locked PC simulated key presses don't reach Roblox. To hide the screen, use the built-in **Screen Saver** (**Misc**) instead, and switch on **Do not sleep** (**Misc**) so the PC stays awake while anti-AFK runs.

## Setup

### Can I play on several accounts?

Yes. Anti-AFK works in every open Roblox window. To open more than one Roblox window at a time, turn on **Multi-Instance bypass** (**General**) while all Roblox windows are closed. See [Multi-Instance](Multi-Instance).

### Does it work with other games or launchers?

**Custom Process Search** points No AFK at other games or programs, and the Fishstrap / Voidstrap / Bloxstrap integration starts No AFK together with Roblox. See [Integrations](Integrations).

### Can it start with Windows?

There's no built-in switch. Put a shortcut to `NoAFK.exe` into the Startup folder (<kbd>Win</kbd>+<kbd>R</kbd>, then `shell:startup`) and add `--tray` to the shortcut's target so it starts quietly in the tray. With **Auto-start Anti-AFK** on, protection then starts as soon as you open Roblox. More flags: [Launch Arguments](Launch-Arguments).

### Where are my settings? Can I move them to another PC?

Settings live in the registry under `HKCU\Software\Agzes\AntiAFK-RBX`, macros in `%APPDATA%\AntiAFK-RBX\macros.json`. To move them, use **Export settings** and **Import settings** at the bottom of the **Misc** page. See [Settings](Settings).

### Is there a macOS or Linux version?

No. No AFK is a Windows program (Windows 10 or 11, 64-bit).

### How is No AFK related to AntiAFK-RBX?

No AFK for Roblox by x0doit is based on AntiAFK-RBX by Agzes (MIT License). It keeps the same settings and macro locations, so moving over takes a minute: see [Getting Started](Getting-Started).

### Where can I get help?

In our Discord: https://discord.gg/ayame. GitHub Issues are turned off. What to include in a bug report: [Troubleshooting](Troubleshooting).
