# Giga Wing (Dreamcast)

Native Windows port. Contains no game data â€” requires your own retail disc.

![2-Player Online Gameplay](docs/previews/gameplay.png)

| Online Lobby (`HOST GAME` / `OPEN ROOMS`) |
| :---: |
| ![Online Lobby](docs/previews/online-lobby.png) |

### All 7 Stages Ã— 5 Ships vs Emulator

Each row shows the port, the Flycast emulator running the same disc, and the amplified pixel difference (near-black means identical).

<a href="docs/previews/levels-diff.png"><img src="docs/previews/levels-diff.png" width="414" alt="All 7 Stages Ã— 5 Ships vs Emulator"></a>

## Status

| | |
| :--- | :--- |
| **Latest Release** | [`v0.1.0-preview`](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases/tag/v0.1.0-preview) |
| **Performance** | **60 FPS** across **35/35** stage Ã— ship runs |
| **Online Multiplayer** | **2 players** â€” Main Menu â†’ `ONLINE` â†’ `HOST GAME` / `OPEN ROOMS` |
| **Supported Discs** | **Europe (PAL)** (`T7008D 50` V1.000). USA and Japan discs are not supported yet. |

## How to Play

1. Download the latest `GigaWing-port-win32-<version>.zip` from [Releases](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases).
2. Extract it anywhere and run **`port.exe`**; on first run, select your retail **Giga Wing (Europe)** disc image (`.cue` / `.gdi`) and the game sets up its data once.
3. Play solo or local right away, or select **`ONLINE`** on the Main Menu to host or join a room.

## Features

- **Native 60 FPS Widescreen:** all 35 stage Ã— ship runs verified against the original game running on an emulator; a wide window shows extra scenery, 4:3 keeps the original framing.
- **Main-Menu Online Flow:** **`ONLINE`** â†’ **`HOST GAME`**; the other player picks the room under **`OPEN ROOMS`**, watches the host's menu and presses **`START`** to join as Player 2.
- **Shared Playfield:** both PCs play the same playfield in lockstep.
- **Local Co-op:** choose Arcade, pick a fighter, and press Start on the second pad to join.
- **Rewind & Quick Save:** scrub back through the last 60 seconds, plus quick save/load.

## Links

[Releases](https://github.com/Phangrade-Ports/GigaWing_DC_NativePort/releases) Â· [PortPipeline](https://github.com/GeneralAtrox/PortPipeline)

This repository contains no copyrighted game assets. Giga Wing is a trademark of its respective owners; this project is unofficial and unaffiliated.

See [docs/DISC_REGIONS.md](docs/DISC_REGIONS.md) for the Europe / USA / Japan disc & asset comparison.

