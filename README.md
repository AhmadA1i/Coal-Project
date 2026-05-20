# Coal Project

A DOS brick-breaker game written in x86 Assembly.

## Overview

This project implements an arcade-style brick breaker with:
- a main menu and rules screen
- paddle and ball gameplay
- multiple brick rows with different score values
- lives, score, level, and high-score HUD
- random falling power-ups
- simple PC speaker sound effects
- game over and win screens with ASCII art

The game logic is in:
- `/home/runner/work/Coal-Project/Coal-Project/game.asm.txt`

## Controls

- `Left Arrow`: move paddle left
- `Right Arrow`: move paddle right
- Menu keys: press `1`, `2`, or `3` for Start, Rules, Exit

## Gameplay Rules

- Break all bricks to clear a level.
- Do not let the ball fall below the paddle.
- You start with 3 lives.
- The game has multiple levels; speed increases each level.
- Score increases when bricks are destroyed (top rows are worth more).

## Power-ups

Randomly spawned from broken bricks:
- **Type 1:** increases paddle length
- **Type 2:** doubles score multiplier

## High Score

The game loads/saves high score in a DOS data file:
- `hiscore.dat`

## Build and Run

The source uses COM-style DOS layout (`org 0x0100`), so a typical workflow is:

1. Rename `game.asm.txt` to `game.asm` (or assemble directly if your tool supports `.txt` input).
2. Assemble to a DOS `.com` binary (example with NASM):
   - `nasm -f bin game.asm -o game.com`
3. Run in a DOS environment/emulator (for example DOSBox):
   - `game.com`

## Notes

- This repository currently contains only the Assembly source file and no automated test/lint configuration.
