# Granite & Gold — Curling

An original, complete curling game that plays offline in a desktop browser.
Open `game/index.html` — no network, no external assets, one file.

## How to play
- Drag back from the stone to set line and weight; the dotted path bends with the curl slider.
- Release to deliver. While your stone slides, hold **Space** (or the Sweep button) to brush:
  less friction, straighter line, visible brush trail.
- Four ends, four stones per side per end, hammer alternates to the loser of each end.
- Real curling scoring: closest stone to the button wins the end; every stone closer than
  the rival's best adds a point. Blank ends score nothing.
- The rival AI draws to the button and attempts takeouts on your counting stones.

## Shown in the screenshots
Top-down sheet with the house and rings, red and gold stones with handles, hog/back/tee
lines, brush trail while sweeping, and end / hammer / score always on screen.

## Files
- `game/index.html` — the whole game (canvas, physics, AI, sound-free)
- `main.ts` — Node 22 entry that copies the game to `out/`
- `screenshots/` — renders of the game (`?demo=1` loads a mid-end scene for captures)

MIT licensed. All art, names and code are original.

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/yi085125-cmyk/granite-and-gold-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/yi085125-cmyk/granite-and-gold-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125)'s "Make the best curling game" bounty.
