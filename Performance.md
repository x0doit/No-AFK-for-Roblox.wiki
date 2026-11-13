[Русский](Производительность) · **English**

Even when nobody plays them, Roblox clients keep loading the CPU and slowly take more memory. No AFK has two tools for this: the **FPS Capper (CPU Limiter)**, which cuts the CPU load, and the **RAM Cleaner**, which frees memory. Both are on the **Auto+Utils** tab.

## FPS Capper (CPU Limiter)

The capper works from outside the game and doesn't change any game files. In a short, repeating cycle it suspends all threads of every Roblox process (`RobloxPlayerBeta.exe`) and then lets them run again. While its threads are suspended, Roblox does nothing, so it uses less CPU and draws fewer frames. New clients are picked up automatically. With [Custom Process Search](Integrations) on, the capper works on the processes that search finds.

### Saved switch and session button

The **FPS Capper (CPU Limiter)** row on **Auto+Utils** has three controls:

| Control | What it does |
|---|---|
| The switch | Saved setting. When it's on, capping starts with Anti-AFK and ends when Anti-AFK stops. Off by default. |
| The small button next to it (**Toggle FPS Capper (CPU Limiter)**) | Starts or stops capping right now, even without Anti-AFK. The saved switch stays as it is. |
| The gear (**Open FPS Capper (CPU Limiter) settings**) | Opens the settings described below. |

Stopping Anti-AFK also ends capping that you started with the small button. In the [Legacy (tray) interface](Interface), the same options are under **Settings → FPS Capper (CPU Limiter)\* • …** and **Utils → Session FPS Capper (CPU Limiter)\***.

### Modes

**Capper Mode** decides how the cycle is built:

| Mode | How it works | Settings |
|---|---|---|
| **Legacy (FPS Target)** (default) | One cycle lasts one frame at the target rate (1000 ÷ FPS ms). Roblox runs for 10% of it, but at least 4 ms and at most 15 ms, and is suspended for the rest. | **FPS Limit Preset**: 3, 5, 7, 10 or 15 FPS, or **Custom...** from 0 to 60. Entering 0 turns the capper off. |
| **Beta (CPU Limit %)** | A BES-style cycle: Roblox is suspended for the set share of every cycle and runs for the rest, at least 2 ms. | **CPU Limit %**: 1–99, default 90. **Cycle Period (ms)**: 10–200, default 100. |

Two examples:

- Legacy at 5 FPS: a 200 ms cycle in which Roblox runs for 15 ms and waits for 185 ms.
- Beta with the defaults: out of every 100 ms, Roblox is suspended for 90 ms and runs for 10 ms.

Choosing a value in **FPS Limit Preset** also turns the capper on. The in-game FPS counter can drift around the target, because the capper controls how long the process runs, not the renderer itself.

### Unlock FPS on Focus

With **Unlock FPS on Focus** on, the Roblox window in the foreground isn't capped: the client you're playing stays smooth while the others are slowed down. It needs the saved switch to be on, otherwise No AFK shows **Enable FPS Capper (CPU Limiter) first**. Off by default.

### Working together with Anti-AFK

A suspended game can't react to key presses. So No AFK lifts the cap 1.5 s before every anti-AFK action (and before the test action and **Reset All Roblox**) and puts it back right after. There's nothing to set up.

### One window without the cap

In the Instance Manager (see [Multi-Instance](Multi-Instance)), turn off **FPS Cap** for a window, and that client stays uncapped while the capper runs.

## RAM Cleaner

The RAM Cleaner asks Windows to trim the working set of each Roblox process (`EmptyWorkingSet`). Memory pages the game isn't using at the moment leave physical RAM; the client keeps running, and Windows gives the pages back when the game needs them. Only processes whose file path contains "roblox" are cleaned, even with Custom Process Search on.

### Controls

| Control | What it does |
|---|---|
| **RAM Cleaner** switch | Saved setting: start the cleaner together with Anti-AFK (**Auto-start RAM Cleaner when Anti-AFK starts**). Off by default. |
| Small toggle (**Toggle RAM cleaner**) | Turns the background cleaner on or off right now, without Anti-AFK. |
| Clean button (**Clean RAM now**) | Cleans all Roblox clients once. The Status Bar shows **RAM swept: N clients**. |
| Gear (**Configure RAM cleaner**) | Opens the **RAM Cleaner** window with **RAM Cleaner Mode**, **Clean Cycle Time** and **RAM Limit**. |

Stopping Anti-AFK turns the background cleaner off, even if you started it with the small toggle. In the Legacy tray menu, look for **Settings → RAM Cleaner • …** (**Enabled**, **Auto-start with Anti-AFK**, the modes, **╰ Set Interval...**, **╰ Set Limit...**) and **Utils → Clean Roblox RAM Now**.

### Modes

| **RAM Cleaner Mode** | When it cleans |
|---|---|
| **Time Cycle** (default) | Every **Clean Cycle Time** seconds: 1–86400, default 120. |
| **Smart Clean** | When any Roblox process uses more than **RAM Limit**: 50–16384 MB, default 500. |
| **Hybrid** | On the timer or above the limit, whichever comes first. |

The cleaner checks its rule about every 5 seconds, so a cycle time shorter than that won't make it clean more often.

If [Discord webhooks](Discord-Webhooks) are set up and **Notify RAM Cleaner** is on, every automatic cleanup reports how many processes were optimized. A manual cleanup sends nothing.

## Tips

- For clients that only need to stay online, start with a low preset such as 5 FPS and raise it if a client starts acting up.
- If you play in one window while the others farm, turn on **Unlock FPS on Focus** or exclude your window in the Instance Manager.
- If the capper switch won't turn on (for example, right after **Reset All Settings**), pick a value in **FPS Limit Preset** while in Legacy mode: choosing a preset turns the capper on.
- Command-line flags for both tools are listed on [Launch Arguments](Launch-Arguments).
