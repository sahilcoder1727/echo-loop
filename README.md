# Echo Loop

A time-loop puzzle platformer where you team up with yourself. Press E and time rewinds: your last run comes back as an echo that repeats every move you made.

**[Play it in your browser](https://echo-loop-game.vercel.app)**

![Echo Loop gameplay](media/gameplay.gif)

## The game

- 40 levels across 4 worlds: Sunny Ruins, Crystal Caves, Clockwork Peaks and Starlight Isles
- Jump pads, lasers, ferries, conveyor belts, portals and light bridges
- A hidden time shard in every level, and 7 more robots to unlock
- Keyboard and on-screen touch controls

| Key | Action |
|---|---|
| Arrow keys or WASD | Move and jump (Space also jumps) |
| E | Rewind and record an echo |
| Z | Remove the last echo |
| R / H / P / M | Restart / hint / pause / mute |

![Level 1-2, Hold the Door](media/level.jpg)

## How it is built

Plain JavaScript and one HTML5 canvas, with no game engine and no runtime libraries. The upload is about 75 KB zipped.

- **Deterministic simulation:** echoes only work if the same inputs always give the same result. The game logic is separate from drawing and has no browser dependency, so the same code runs in the game and in Node tests.
- **Movers as a function of time:** platforms follow the loop clock, so every loop and every echo sees them in the same place.
- **Levels checked by a solver:** a breadth-first search plays each level through the real simulation. It checks that the exit and the shard can be reached, then removes each echo in turn to confirm that the puzzle needs it.
- **Browser checks:** the solver's solutions are replayed inside the real game in Chrome, along with screenshots at common screen sizes.
- **Sound and art in code:** music, effects and graphics are generated at runtime.

![Level select](media/levels.png)

## Source code

This repository is a showcase. The source code is private.

Copyright 2026 Sahil Rathore. All rights reserved. The Fredoka font used in the game is under the SIL Open Font License.
