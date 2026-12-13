# Tetris for open.mp

A playable Tetris include for open.mp gamemodes, drawn with textdraws and started from arcade machines. It uses Incognito's Streamer, and every player has a private board.

> **Textdraw warning:** an open game needs **226** of the player's **256** player textdraws, or **240** with the on-screen gamepad. If too few are free, the game does not open and nothing is charged.

## Install

Requirements:

- open.mp
- Streamer plugin and `streamer.inc` from the same release
- Pawn 3.10.11 or a compatible compiler

Copy `tetris.inc` into your compiler's include path:

```pawn
#include <open.mp>
#include <streamer>
#include <tetris>
```

## Create a machine

```pawn
new gTetrisMachine = INVALID_TETRIS_MACHINE;

public OnGameModeInit()
{
    // On the ground, with the screen facing south.
    gTetrisMachine = Tetris_CreateMachine(2489.07, -1664.54, 12.68, 0.0);

    if (gTetrisMachine == INVALID_TETRIS_MACHINE)
    {
        return 0;
    }

    // $50 a game, $20 for every line.
    Tetris_SetMachineEconomy(gTetrisMachine, 50, 20);
    return 1;
}
```

Machines are free to play by default, and one player can use each machine at a time.

## Controls

| Action | Keys |
| --- | --- |
| Start, pause, resume | `F` / `ENTER` |
| Move | Left / right |
| Turn | Up, or `C` for the other way |
| Fall faster | Down |
| Drop | `SPACE` |
| Quit, while paused or after a game | `SPACE` |

For mobile players, show the on-screen gamepad before they start:

```pawn
Tetris_SetPlayerTouch(playerid, true);
```

## Default difficulty

```text
time per row    = max(80 ms, 800 ms - 70 ms x (level - 1))
next level      = every 10 lines
maximum level   = unlimited
```

See [API Reference](API-Reference) for configuration, functions, callbacks, translation, and custom economies, and [Troubleshooting](Troubleshooting) when something does not work.

> **AI disclosure:** AI tools assisted with parts of the code and documentation. If you find a mistake, please open an issue in the repository with the relevant page and suggested correction.
