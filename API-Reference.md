The normal setup is: create a machine, configure it, let players start games, then observe results through events.

## Quick start

```pawn
new machineid = Tetris_CreateMachine(2489.07, -1664.54, 12.68, 0.0);
if (machineid == INVALID_TETRIS_MACHINE)
{
    return 0;
}

Tetris_SetMachineEconomy(machineid, 50, 20);
Tetris_SetMachineLabel(machineid, "BLOCK PARTY");
```

## Machines

### Create a machine

`Tetris_CreateMachine(x, y, z, angle, worldid, interiorid, radius, modelid, streamDistance, drawDistance)` returns a machine ID or `INVALID_TETRIS_MACHINE`.

| Parameter | Meaning | Default |
| --- | --- | --- |
| `x, y, z` | Position on the ground. | Required |
| `angle` | Z rotation. The player faces this angle while playing. At `0.0` the screen faces south. | `0.0` |
| `worldid`, `interiorid` | Streaming dimension. `-1` is all of them. | `-1`, `-1` |
| `radius` | Interaction radius. | `1.6` |
| `modelid` | Object model. The default is one of the game's arcade cabinets. | `2779` |
| `streamDistance`, `drawDistance` | Streamer distances. | `100.0`, `100.0` |

### Remove machines

| Function | Use | Return value |
| --- | --- | --- |
| `Tetris_DestroyMachine(machineid)` | Remove one machine. Games in progress on it are refunded. | `true` when destroyed. |
| `Tetris_DestroyAllMachines()` | Remove all machines. Runs by itself when the gamemode exits. | Number of machines destroyed. |

### Configure a machine

| Goal | Function | Notes |
| --- | --- | --- |
| Economy | `Tetris_SetMachineEconomy(machineid, price, lineReward)` | Price per game and reward per cleared line. A game in progress keeps the terms it started with. |
| Level range | `Tetris_SetMachineLevels(machineid, startLevel, maxLevel = 0)` | `maxLevel = 0` means unlimited. At the maximum the game goes on, the level stays. |
| Speed | `Tetris_SetMachineDifficulty(machineid, fallMs, fallMsPerLevel, minFallMs, linesPerLevel)` | Milliseconds per row at level 1, removed per level, and the fastest speed. |
| Timings | `Tetris_SetMachineTimings(machineid, lockMs, clearMs)` | How long a landed piece can still move, and how long full lines flash. |
| Rules | `Tetris_SetMachineRules(machineid, bool:ghost, bool:randomRotation)` | The landing outline, and whether pieces start in a random rotation. |
| Players at once | `Tetris_SetMachineCapacity(machineid, capacity = 0)` | The default is `1`. `0` means unlimited. |
| Label | `Tetris_SetMachineLabel(machineid, text[])` | The title above the machine, up to 95 characters. How to play and the price follow it. |

All setters return `false` for an invalid machine or invalid values.

Every setter except the label also accepts `INVALID_TETRIS_MACHINE`, which configures games started without a machine.

#### Shipped defaults

| Setting | Default |
| --- | ---: |
| `price`, `lineReward` | `0`, `0` |
| `startLevel`, `maxLevel` | `1`, unlimited |
| `fallMs`, `fallMsPerLevel`, `minFallMs` | `800`, `70`, `80` |
| `linesPerLevel` | `10` |
| `lockMs`, `clearMs` | `500`, `220` |
| `ghost`, `randomRotation` | `true`, `true` |

### Inspect a machine

| Function | Returns |
| --- | --- |
| `Tetris_IsValidMachine(machineid)` | Whether the machine exists. |
| `Tetris_GetMachineCount()` | Number of machines. |
| `Tetris_GetMachineActivePlayers(machineid)` | Open sessions on the machine. |
| `Tetris_GetMachineMaxLevel(machineid)` | Maximum level, or `0` when unlimited. |
| `Tetris_GetMachinePrice(machineid)` | Configured price. |
| `Tetris_GetMachineLineReward(machineid)` | Configured reward per line. |
| `Tetris_GetMachinePosition(machineid, &Float:x, &Float:y, &Float:z, &Float:angle)` | Writes the position and angle, then returns success. |

## Player sessions

A session is the time the game is open. It can hold several games, as the player can play again after a game over.

### Start and control play

| Function | Use | Important behavior |
| --- | --- | --- |
| `Tetris_Start(playerid, machineid = INVALID_TETRIS_MACHINE, requireProximity = true)` | Open the game and start at the machine's starting level. | Charges the price. Without a machine it opens anywhere. |
| `Tetris_StartAtLevel(playerid, machineid, level, requireProximity = true)` | Start at a specific level. | Refuses levels above the machine's maximum. |
| `Tetris_Pause(playerid)`, `Tetris_Resume(playerid)` | Pause and resume. | The board is hidden while paused. |
| `Tetris_Continue(playerid)` | Play again after a game over. | Charges the price shown to the player. If it changed, shows the new one and returns `false`. |
| `Tetris_Stop(playerid)` | Close the game. | An unfinished game still pays for its lines. |
| `Tetris_Void(playerid)` | Close the game because something failed. | Refunds an unfinished game and pays no reward. |
| `Tetris_Input(playerid, E_TETRIS_INPUT:input)` | One press, for custom controls. | Returns `false` when it changed nothing. |
| `Tetris_SetPlayerTouch(playerid, bool:touch)` | Show the on-screen gamepad. | Applies to the next session. The keys keep working. |

The player must be connected, on foot, outside another session, and free of a pending transaction. They also need 226 free player textdraws, or 240 with the gamepad. NPCs cannot play.

Inputs are `TETRIS_INPUT_LEFT`, `TETRIS_INPUT_RIGHT`, `TETRIS_INPUT_ROTATE`, `TETRIS_INPUT_ROTATE_BACK`, `TETRIS_INPUT_DOWN`, and `TETRIS_INPUT_DROP`.

The game pauses by itself when the player's client stops sending updates, for example in the game menu.

### Read player state

| Function | Returns |
| --- | --- |
| `Tetris_GetPlayerState(playerid)` | `E_TETRIS_STATE`, or `TETRIS_STATE_NONE` when the game is closed. |
| `Tetris_GetPlayerMachine(playerid)` | Current machine, or `INVALID_TETRIS_MACHINE`. |
| `Tetris_GetPlayerNearbyMachine(playerid)` | Machine the player stands at, or invalid. |
| `Tetris_IsPlayerAtMachine(playerid, machineid)` | Whether the player is in the machine's area. |
| `Tetris_GetPlayerScore(playerid)`, `Tetris_GetPlayerLines(playerid)`, `Tetris_GetPlayerLevel(playerid)` | Current results. |
| `Tetris_GetPlayerPrice(playerid)` | What the current game cost. |
| `Tetris_GetPlayerReward(playerid)` | What the game would pay now, or paid once it is over. |
| `Tetris_GetPlayerTime(playerid)` | Milliseconds played, without pauses. |
| `Tetris_GetPlayerShape(playerid)`, `Tetris_GetPlayerNextShape(playerid)` | `E_TETRIS_SHAPE` of the falling and the next piece. |
| `Tetris_GetPlayerCell(playerid, column, row)` | Shape of the landed block in a cell, counted from the top left, or `INVALID_TETRIS_SHAPE`. |
| `Tetris_HasPlayerTouch(playerid)` | Whether the gamepad is enabled. |

States are `TETRIS_STATE_NONE`, `TETRIS_STATE_PLAYING`, `TETRIS_STATE_CLEARING`, `TETRIS_STATE_PAUSED`, and `TETRIS_STATE_GAME_OVER`.

## Economy integration

Without overrides, the include uses GTA money. A machine with a price shows it before it can be charged.

### Permission and amounts

| Callback | Purpose | Return value |
| --- | --- | --- |
| `OnTetrisRequestStart(playerid, machineid)` | Allow or refuse a game, including "play again". | `0` to refuse. Do not charge here. |
| `OnTetrisGetPrice(playerid, machineid)` | Price for this player. Replaces the machine's price. | Amount. Negative values become zero. |
| `OnTetrisGetReward(playerid, machineid, score, lines, level)` | Reward for a result. Replaces the reward per line. | Amount. Negative values become zero. |
| `OnTetrisCanPay(playerid, machineid, amount)` | Check funds before payment. | Non-zero when the player can pay. |

The label above a machine shows the configured price, not the one from `OnTetrisGetPrice`.

### Commit money changes

If any of these is supplied, all three are required:

| Callback | Operation |
| --- | --- |
| `OnTetrisPay(playerid, machineid, amount)` | Debit a price. |
| `OnTetrisPayout(playerid, machineid, amount)` | Credit a reward. |
| `OnTetrisRefund(playerid, machineid, amount)` | Credit a refund. |

Return non-zero only after the complete transaction succeeds. A failed payment must not debit anything.

### Who gets paid

| A game that ends by | Pays |
| --- | --- |
| Game over, quitting, `Tetris_Stop`, death, disconnecting | The reward for its result. |
| `Tetris_Void`, a destroyed machine, the gamemode exiting | A refund of the price, no reward. |

### Recover failed credits

If a payout or refund fails, the include calls `OnTetrisTransactionFailed(playerid, machineid, E_TETRIS_TRANSACTION:transaction, amount)`. Return non-zero only after settling the credit or storing it against the player's account. Returning zero leaves it pending and blocks new games for that player.

| Function | Use |
| --- | --- |
| `Tetris_HasPendingTransaction(playerid)` | Check for an unsettled credit. |
| `Tetris_GetPendingTransactionType(playerid)` | `TETRIS_TRANSACTION_PAYOUT` or `TETRIS_TRANSACTION_REFUND`. |
| `Tetris_GetPendingTransactionMachine(playerid)` | Read the originating machine. |
| `Tetris_GetPendingTransactionAmount(playerid)` | Read the amount still owed. |
| `Tetris_AcknowledgePendingTransaction(playerid)` | Clear it after settling it yourself. |

A pending credit is forgotten when the player's ID is reused, so store failures that happen while disconnecting.

## Events

All event callbacks are optional and already forwarded by the include.

| Callback | Fires when |
| --- | --- |
| `OnTetrisMachineCreated(machineid)` | A machine has been created, before its settings are changed. |
| `OnTetrisMachineDestroyed(machineid)` | A machine has been removed. |
| `OnTetrisEnterArea(playerid, machineid)` | A player walks up to a machine. |
| `OnTetrisLeaveArea(playerid, machineid)` | A player walks away from a machine. |
| `OnTetrisStart(playerid, machineid, level, price)` | A paid game begins. |
| `OnTetrisLinesCleared(playerid, machineid, count, totalLines, score)` | One to four lines are cleared together. |
| `OnTetrisLevelUp(playerid, machineid, newLevel)` | The level goes up. |
| `OnTetrisPause(playerid, machineid)`, `OnTetrisResume(playerid, machineid)` | The game pauses or resumes. |
| `OnTetrisEnd(playerid, machineid, E_TETRIS_END_REASON:reason, score, lines, level, reward)` | A game has ended and is settled. Exactly once per game. |

End reasons are `TETRIS_END_GAME_OVER`, `TETRIS_END_QUIT`, `TETRIS_END_STOPPED`, `TETRIS_END_DEATH`, `TETRIS_END_DISCONNECT`, `TETRIS_END_MACHINE_DESTROYED`, `TETRIS_END_SCRIPT_EXIT`, and `TETRIS_END_VOIDED`.

Event callbacks are observational. Functions that start, stop, or otherwise control the player's session return `false` while one is running for that player. Defer them until it returns.

## Texts and translation

The include calls `OnTetrisGetText(playerid, E_TETRIS_TEXT:textid)` before it shows a text. Call `Tetris_SetText(text[])` inside it to replace the text, or do nothing to keep the default:

```pawn
public OnTetrisGetText(playerid, E_TETRIS_TEXT:textid)
{
    switch (textid)
    {
        case TETRIS_TEXT_PAUSED: Tetris_SetText("PAUSA");
        case TETRIS_TEXT_WON: Tetris_SetText("Ganhou %s");
    }
    return 1;
}
```

| Text | Default |
| --- | --- |
| `TETRIS_TEXT_NEXT` | `NEXT` |
| `TETRIS_TEXT_LEVEL` | `LEVEL` |
| `TETRIS_TEXT_SCORE` | `SCORE` |
| `TETRIS_TEXT_ROTATE` | `ROTATE` |
| `TETRIS_TEXT_DROP` | `DROP` |
| `TETRIS_TEXT_PAUSE` | `PAUSE` |
| `TETRIS_TEXT_PAUSED` | `PAUSED` |
| `TETRIS_TEXT_HELP_KEYS` | `UP turn  -  DOWN faster~n~SPACE drop  -  C turn back` |
| `TETRIS_TEXT_HELP_TOUCH` | `Tap RESUME to play on` |
| `TETRIS_TEXT_GAME_OVER` | `GAME OVER` |
| `TETRIS_TEXT_RESULT` | `Score %d  -  Lines %d` |
| `TETRIS_TEXT_WON` | `Won %s` |
| `TETRIS_TEXT_AGAIN_PRICE` | `Again %s` |
| `TETRIS_TEXT_RESUME` | `RESUME` |
| `TETRIS_TEXT_AGAIN` | `AGAIN` |
| `TETRIS_TEXT_QUIT` | `QUIT` |
| `TETRIS_TEXT_KEY_YES` | `F` |
| `TETRIS_TEXT_KEY_NO` | `SPACE` |
| `TETRIS_TEXT_OFFER` | `A game of Tetris costs %s. Press F or ENTER to play.` |
| `TETRIS_TEXT_NO_MONEY` | `You need %s to play Tetris.` |
| `TETRIS_TEXT_BUSY` | `Someone is already playing on this machine.` |
| `TETRIS_TEXT_LABEL` | `Press F or ENTER to play` |

Keep the same `%d` and `%s` placeholders in the same order. `%s` is the amount with its currency prefix. Keep texts about as long as the defaults, because the panel does not resize.

`TETRIS_TEXT_LABEL` is shared by all players, so it is requested with `INVALID_PLAYER_ID`. `TETRIS_TEXT_KEY_YES` and `TETRIS_TEXT_KEY_NO` are the key names on the box's buttons, hidden with the gamepad.

## Scoring

| Action | Points |
| --- | --- |
| 1, 2, 3, or 4 lines together | 100, 300, 500, or 800, times the level |
| Falling faster | 1 per row |
| Dropping | 2 per row |

## Compile-time options

Define options before `#include <tetris>`:

```pawn
#define TETRIS_COLUMNS                       (10)
#define TETRIS_ROWS                          (20)
#define TETRIS_MAX_MACHINES                  (50)
#define TETRIS_MAX_PLAYERS                   (500)
#define TETRIS_CURRENCY_PREFIX               "tokens "

#define TETRIS_DISABLE_DEFAULT_CONTROLS
#define TETRIS_DISABLE_DEFAULT_PRESENTATION
#define TETRIS_DISABLE_DEFAULT_CAMERA
#define TETRIS_DISABLE_DEFAULT_MESSAGES
#define TETRIS_DISABLE_DEFAULT_LABELS
#define TETRIS_DISABLE_DEFAULT_SOUNDS
```

`TETRIS_MAX_PLAYERS` defaults to `MAX_PLAYERS`. Player IDs from that number up cannot play, so lower it to save memory only if real players never get those IDs.

`TETRIS_DISABLE_DEFAULT_CONTROLS` turns off the keys, not the on-screen gamepad. `TETRIS_DISABLE_DEFAULT_PRESENTATION` stops the include from freezing and turning the player, and from moving the camera. `TETRIS_DISABLE_DEFAULT_CAMERA` turns off only the camera.

The camera faces the screen of the default model, and the player is moved to stand behind it. Machines with another model keep the normal camera.

Every cell of the board is a player textdraw, so a larger board needs a server and client with a raised limit.

The include also exposes `TETRIS_*` defaults for the cell size, speed, timings, economy, sounds, and model. They are listed at the top of `tetris.inc`.

> **AI disclosure:** AI tools assisted with parts of the code and documentation. If you find a mistake, please open an issue in the repository with the relevant page and suggested correction.
