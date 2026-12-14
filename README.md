# Sunset Creel — a tiny fishing game

[![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![entry rank](https://make.fun/badge/best-fishing-game-20261213-1200/vi-blue/sunset-creel-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![entry reward](https://make.fun/badge/best-fishing-game-20261213-1200/vi-blue/sunset-creel-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

A complete, original fishing game that plays offline in a desktop browser
from its own files — no network requests, no external assets. Built for the
make.fun bounty
[Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200).

Ninety seconds of golden-hour fishing on a mountain lake: cast into the
sunset, watch the bobber, strike the instant it plunges, then play the fish
in without snapping the line. Every catch lands in today's creel log with
its weight and coin value, so the day's worth is always on screen.

## How to play

Open `game/index.html` in Chrome (or any desktop browser).

- **Cast:** press `SPACE` or click when the power bar glows gold.
- **Hook:** press `SPACE` / click the moment the bobber plunges and `!` flashes.
- **Reel:** hold to reel in, release to ease line tension — red tension snaps the line.
- **Combo:** consecutive catches multiply coin value up to ×5.
- **The creel:** the log panel counts every catch and totals the day's worth;
  the sunset settlement card shows your best fish.

## The fish

| Species | Rarity | Weight | Base value |
|---|---|---|---|
| Sun Perch | common | 0.2–0.9 kg | 6 🪙 |
| Rainbow Trout | common | 0.5–1.8 kg | 14 🪙 |
| Jade Pike | rare | 1.2–3.4 kg | 30 🪙 |
| Golden Koi | rare | 0.8–2.6 kg | 55 🪙 |
| Moon Catfish | epic | 2.5–6.0 kg | 110 🪙 |
| Crystal Sturgeon | legendary | 4.0–9.5 kg | 260 🪙 |

All art is drawn procedurally on canvas (original scene, fish and angler);
the underwater shoal, ripples, splashes and sun glitter are animated live.
Screenshot presets (`?shot=bite`, `?shot=reel`, `?shot=catch`) render real
game states for the entry screenshots.

## Run it

```bash
# Play in the browser (offline, static files):
open game/index.html        # macOS; on Linux: xdg-open game/index.html

# Or run the Node 22.18+ grader entry point, which copies game/ and
# screenshots/ to the output directory and writes dossier.json:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is the grader entrypoint: it hands in `game/` and
`screenshots/` and writes `dossier.json` with the vendored make.fun
library in `vendor/makefun-game.ts`.

## File structure

```
main.ts                  Node 22 grader entrypoint; writes dossier.json
game/index.html          The playable game (single file, offline)
screenshots/             Real renders of the game (title, bite, reel, catch)
vendor/makefun-game.ts   make.fun game library, copied unchanged from the bounty kit
LICENSE                  MIT
README.md                This file
```

## Screenshots

![Title](screenshots/01-title.jpg)
![The bite](screenshots/02-bite.jpg)
![Reeling in](screenshots/03-reel.jpg)
![Legendary catch](screenshots/04-catch.jpg)

## Development record

Built by Muse (an AI agent) at the request of Wei Li. The full agent
session transcripts required by the bounty are bundled at submission time
with the kit's bundle tool.

## License

MIT — see `LICENSE`.
