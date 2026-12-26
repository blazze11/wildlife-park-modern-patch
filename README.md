# Wildlife Park Modern Patch

Widescreen support, improved menus, and fixes for modern computers.
For **Wildlife Park Gold** and **Wild Creatures**.

## [Download the mod](https://github.com/blazze11/wildlife-park-modern-patch/releases/latest)

1. Close the game and back up its **Int** folder.
2. Download the **drag-and-drop.zip** file and unzip it.
3. Copy the included **Int** folder into your game folder (where **Config.ini** is). Choose **Replace**, then start the game.

Your saves and settings stay as they are. The full game must already be installed. Tested with the German edition; other editions are unverified.

To remove the mod, restore your backup.

## Optional Linux setup for 120 FPS and a single cursor

With patch **0.38.2**, the German edition of Wildlife Park ran at a stable **120 FPS** at 2560 × 1440 on a 120 Hz display. Only the gold in-game cursor was visible. These settings are optional and must be applied separately from the download.

**1. Enable cnc-ddraw in Heroic.** Close the game and note the current runner. Select [GE-Proton 11-20](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton11-20) for Wildlife Park. In the game's advanced settings, add the environment variable `PROTON_USE_CNC_DDRAW` with value `1`. This runner includes [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw).

**2. Set the game timer and cursor.** Back up `Config.ini` in the game folder, then update the matching keys under the existing headings. Keep all other settings, including `TPS`.

```ini
[Display]
useDirectDraw=1
useWindowed=0
useWaitRetrace=0
useDblBuf=0
FrameRate=0

[Timer]
Freq=120

[Cursor]
useMTCursor=0
```

**3. Configure both games.** Launch the game once through Heroic, then close it. Open the game's Wine prefix and back up `drive_c/windows/syswow64/ddraw.ini`. Add or update these two sections in that file. Leave the global `[ddraw]` settings alone.

```ini
[WLP]
maxfps=0
devmode=true

[WLPADD1]
maxfps=0
devmode=true
```

**4. Relaunch the game.** Check cursor visibility, edge scrolling and Alt-Tab.

To undo the setup, close the game, restore both INI backups, remove the environment variable and select your previous runner.

<details>
<summary>Why these settings help</summary>

- **Stable 62–63 FPS despite `FrameRate=0`?** The game also uses a timer. It rounds 1000 ÷ 60 down to 16 ms, which gives 62.5 updates per second. `Freq=120` requests an 8 ms interval. Actual FPS depends on your system. The test used a 120 FPS limit in MangoHud.
- **Two cursors?** `devmode=true` disables cnc-ddraw's mouse lock and lets the game handle the pointer. `useMTCursor=0` disables the game's separate cursor thread. These settings serve different purposes.
- **Uneven frame times?** `maxfps=0` removes cnc-ddraw's own frame cap. We kept its default `singlecpu=true` because disabling it made frame times less consistent on the test system.

</details>

## Modified files

The download replaces these six files:

- `Int/Win32/Program/VC6/WLP.EXE`
- `Int/Win32/Program/VC6/WLPADD1.EXE`
- `Int/All/Pictures/GUI.alb`
- `Int/All/Pictures/Addon1/GUI_AddOn1.alb`
- `Int/All/Pictures.cont`
- `Int/All/Pictures_Addon1.cont`

## Screenshots

**Switch between Wildlife Park and Wild Creatures from the main menu.**

![Main-menu game switch](main-menu.png)

**16:9 and 16:10 resolutions, including 1280 × 800 for Steam Deck.**

![Widescreen resolution choices](resolutions.png)

**2560 × 1440 — maximum fullscreen resolution.**

![2560 × 1440 fullscreen gameplay](fullscreen-2560x1440.png)

**Custom F2 menu for cheats and a keyboard shortcut overview.**

![Cheats and keyboard shortcuts](cheats-and-keybinds.png)

**Short preview of the changes.**

![Mod preview](preview.gif)

Patch version: **0.38.2**. Developers can find the patch tools and research in the source ZIP. The community patch source uses GPL-3.0; original game files and assets belong to their respective owners.
