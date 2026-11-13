[Русский](Макросы) · **English**

Macros replay your own recorded input in a Roblox window: clicks, keys, the mouse wheel and mouse movement. Use them for what a single key press can't do, such as claiming a reward, walking back to a spot or clicking through a menu after a reconnect. The feature is marked **PREVIEW**.

Open the macro page from **General** → **Macros** → **open**, or with tray **Macros...**.

## Recording a macro

1. Click **+ Create New Macro**.
2. Click the box under **Name:** and enter a name. **Target Window:** shows a Roblox window with its title and PID: click it to cycle through the open windows, or use the button on its right to bring that window forward. Click **Next**.
3. On **Ready to Record**, choose whether to **Record mouse movements**, then click **Record**.
4. No AFK restores the window, resizes it to 800 × 600 (moving it fully onto the screen if needed), brings it forward and centres the cursor. Do what the macro should do. A counter shows clicks, keys, wheel turns and seconds.
5. Stop with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>, the floating stop button or **Stop**. **Cancel** throws the recording away.

The window gets its old size and position back, and the macro is saved at once and shows up in the list. If the name is taken, a number is added to it.

> Saving a new macro, or importing one, switches **Action** to **Macros Only**. If W/S or another key action should keep running next to your macro, set **Action** back on the **General** page.

What gets recorded:

- clicks (left, right, middle and side buttons) and the wheel, only inside the target window. Positions are relative to the window's inner area, so they still fit after the window moves;
- keys, only while the target window is in front. A held key becomes one press and one release; auto-repeat is ignored;
- mouse movement over the target window, and anywhere while a mouse button is held, but only with **Record mouse movements** on. Without it, only clicks and keys are kept.

The <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> that stops recording is left out. If the target window closes, recording stops.

## Triggers

A macro runs only when a trigger fires. Every macro row has three trigger buttons; a lit button is on.

| Button (tooltip) | When the macro runs |
|---|---|
| **Run on each AFK action** | in every anti-AFK cycle, for each window, after the key action |
| **Run on reconnect** | after [Auto-Reconnect](Auto-Reconnect) has clicked Reconnect and the reconnect macro delay (60 s by default) has passed |
| **Run on interval timer** | every N seconds in each Roblox window, even with Anti-AFK off |

Several macros with the same trigger play in the order you turned the trigger on; hover over a button to see **Playback order: N**. To reorder them, turn the triggers off and on again in the order you want.

### AFK action and Macros Only

With **Space (Jump)**, **W/S**, **Zoom (I/O)** or **Random***, the key action runs first (**Action Repeat Count** times), then each macro with the AFK trigger. With **Macros Only**, no keys are sent and the AFK macros run once per cycle instead (see [Anti-AFK](Anti-AFK)).

### Interval macros

- Click the clock button to turn the trigger on; a new macro starts with 30 seconds. The seconds appear next to the buttons; click them to change the value. Clicking the clock again turns the trigger off, and the next click asks for the seconds.
- Interval macros also have a master switch: the clock button on the **Macros** row of the **General** page (**Start Interval Macros (work without Anti-AFK)**) or tray **Interval Macros**.
- Pressing **Start** turns that switch on, and any stop of Anti-AFK turns it off. While Anti-AFK runs, the switch is locked. An automatic start ([Auto-Start](Auto-Start)) leaves it as it was.
- Each interval run counts as an AFK action in the statistics.

## Managing macros

| Control | What it does |
|---|---|
| pencil (**Rename macro**) | renames the macro; the **Instance Manager** follows the new name |
| **Test Run** | plays the selected macro once in the window shown above the button (click that row to pick another). Works without Anti-AFK and posts nothing to Discord |
| **Re-record** | records new steps for the selected macro; name and triggers stay |
| **Export macro to file** | saves this macro as a `.json` file |
| **Import macro from file** (top row; tray **Import Macro...**) | adds a macro from a file; a clashing name gets a number |
| folder icon (top row) | opens the folder with `macros.json` |
| **Delete macro** | deletes after confirmation, also from the Instance Manager |

## Playback

- The window is restored if needed, moved and resized to 800 × 600 and brought forward. Afterwards it gets its size and position back, and the cursor returns to where it was.
- Steps replay with the timing you recorded, measured by a precise timer. Recorded clicks land exactly where you clicked, and mouse movement follows the recorded path.
- Humanized clicks apply to click steps (`mouse_click` or `image_click` in a macro file; the recorder doesn't create them): the point shifts by up to 2 pixels, the cursor glides there on a smooth curve, and press and hold times vary.
- Keys and buttons still held at the end are released.
- Playback stops when Anti-AFK stops or No AFK exits. Interval macros and **Test Run** don't need Anti-AFK.

## Per-window macros

In the **Instance Manager** (see [Multi-Instance](Multi-Instance)) a Roblox window can get its own **Custom afk action macro**, **Reconnect Macro** and **Custom interval macro**. For that window they replace the global macros with the same trigger. These options need a preset other than **Default**. With a key action selected, the window still gets the keys first; choose **Macros Only** to use the macro alone.

## Storage

Macros live in `%APPDATA%\AntiAFK-RBX\macros.json`. The file is written via a temporary copy, so a crash can't leave it half-saved. A settings export can include your macros as `NoAFK-macros.json` (see [Settings](Settings)).

## Common problems

- **Failed to save macro - file locked or corrupt**: `macros.json` is read-only, open in another program or damaged. No AFK won't overwrite a file it couldn't read.
- The macro never runs in the cycle: check that its AFK trigger is lit and that **Action** is what you expect.
- Clicks miss after a game update: the layout changed, use **Re-record**.
