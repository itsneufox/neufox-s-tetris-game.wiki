# Troubleshooting

## The game does not open

Check the server log first. `Player X has too few free player textdraws` means other scripts use too many: the game needs 226 of the player's 256, or 240 with the gamepad. Destroy some before starting. Hiding them is not enough.

## `Tetris_Start` returns false

The player must be connected, human, on foot, inside the machine's radius, outside another session, and free of a pending transaction. Check the machine's capacity, the player's money, and `OnTetrisRequestStart`. Pass `requireProximity = false` to start from anywhere.

## Machine creation returns `INVALID_TETRIS_MACHINE`

Check `TETRIS_MAX_MACHINES`, and that the radius and stream distance are above zero.

## First `F` or `ENTER` only shows the price

Expected when the price was not shown yet or has changed. The next press accepts it.

## Custom economy prevents every start

`OnTetrisPay`, `OnTetrisPayout`, and `OnTetrisRefund` must be provided together.

## Player has a pending transaction

Settle or store the failed payout or refund, then call `Tetris_AcknowledgePendingTransaction`. Do not acknowledge merely to unblock play.

## A session function returns false inside a callback

Expected. Functions that start, stop, or control a session are refused while a callback is running for that player. Call them after it returns, for example from a timer.

## The cabinet looks larger or smaller behind the panel

It depends on the player's field of view, which changes with widescreen fixes. The panel itself does not change size.

## The camera does not move

Only the default model has a camera position. Machines with another model, and games without a machine, keep the normal camera.

## Camera or controls break during play

An AFK, spectate, cutscene, or other system is changing them. Suppress it while `Tetris_GetPlayerState` is not `TETRIS_STATE_NONE`, or define `TETRIS_DISABLE_DEFAULT_PRESENTATION` and manage them yourself.

## Some player IDs can never play

`TETRIS_MAX_PLAYERS` is lower than their ID.

> **AI disclosure:** AI tools assisted with parts of the code and documentation. If you find a mistake, please open an issue in the repository with the relevant page and suggested correction.
