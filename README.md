# Giga Wing (Dreamcast)

Native Windows port for the Europe, USA and Japan discs. Contains no game data — requires your own retail disc.

![2-Player Online Gameplay](docs/previews/gameplay.png)

| Online Lobby (`HOST GAME` / `OPEN ROOMS`) |
| :---: |
| ![Online Lobby](docs/previews/online-lobby.png) |

### Europe, USA and Japan (v0.1.1-preview)

Title, main menu, story intro and Stage 1 on each region's own disc, from the same headless replay. Rows are Europe, USA and Japan.

<a href="docs/previews/gigawing-all-regions.png"><img src="docs/previews/gigawing-all-regions.png" width="960" alt="Giga Wing on the Europe, USA and Japan discs: title, main menu, story intro and Stage 1"></a>

### All 7 Stages × 5 Ships vs Emulator (Europe, v0.1.0)

Each row shows the port, the Flycast emulator running the same disc, and the amplified pixel difference (near-black means identical).

<a href="docs/previews/levels-diff.png"><img src="docs/previews/levels-diff.png" width="414" alt="All 7 Stages × 5 Ships vs Emulator"></a>

## Status

| | |
| :--- | :--- |
| **Latest Release** | [`v0.1.1-preview`](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases/tag/v0.1.1-preview) |
| **Performance** | **60 FPS** on all three regions (slowest 1% of frames made in 5.72 ms or less, 0 audio underruns). Europe: **35/35** stage × ship runs checked against the emulator. |
| **Online Multiplayer** | **2 players**, **Europe disc only for now**: Main Menu → `ONLINE` → `HOST GAME` / `OPEN ROOMS` |
| **Supported Discs** | **Europe (PAL)** `T7008D 50` V1.000, **USA (NTSC-U)** `T1209N` V1.000 and **Japan (NTSC-J)** `T1208M` V1.001. Other discs are refused. |

## How to Play

1. Download the latest `GigaWing-port-win32-<version>.zip` from [Releases](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases).
2. Install it with Phangrade and select your retail **Giga Wing** disc image (Europe, USA or Japan; `.cue` / `.gdi`). Phangrade starts the build that matches your disc, and the game sets up its data once. To run it by hand, extract the zip and start `runtime\<Region>\port.exe` for your disc (`Europe`, `USA` or `Japan`). A build refuses any other disc with exit code 5 and names the three supported ones.
3. Play solo or local right away. On the Europe disc, select **`ONLINE`** on the Main Menu to host or join a room.

## Features

- **Three regions:** Europe, USA and Japan each have their own build in one package, with the Japanese text and the extra TUTORIAL and INTERNET menu items on the Japan disc.
- **Native 60 FPS Widescreen:** on the Europe disc, all 35 stage × ship runs verified against the original game running on an emulator; a wide window shows extra scenery, 4:3 keeps the original framing.
- **Main-Menu Online Flow (Europe disc only for now):** **`ONLINE`** → **`HOST GAME`**; the other player picks the room under **`OPEN ROOMS`**, watches the host's menu and presses **`START`** to join as Player 2.
- **Shared Playfield:** both PCs play the same playfield in lockstep.
- **Local Co-op:** choose Arcade, pick a fighter, and press Start on the second pad to join.
- **Rewind & Quick Save:** scrub back through the last 60 seconds, plus quick save/load.

## Links

[Releases](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases) · [PortPipeline](https://github.com/GeneralAtrox/PortPipeline)

This repository contains no copyrighted game assets. Giga Wing is a trademark of its respective owners; this project is unofficial and unaffiliated.

See [docs/DISC_REGIONS.md](docs/DISC_REGIONS.md) for the Europe / USA / Japan disc & asset comparison.

