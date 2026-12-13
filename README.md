# SENJA PIER — Dusk Pier Angler

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/byarsaxes/senja-pier/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/byarsaxes/senja-pier/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A complete fishing game on a wooden pier at sunset. A chibi angler in a
yellow jacket and green beanie casts into water you can see through: the
lower half of the screen is an underwater cutaway where seven species swim
past seaweed, coral and light rays while the sun sets behind a lighthouse.

## How to play

Open `game/index.html` in desktop Chrome — fully offline, no network, no
build step. Mouse and keyboard:

1. **Cast** — move the mouse to aim (NEAR / MID / FAR zones), hold mouse or
   Space to charge the power meter, release to throw. Farther casts reach
   rarer, heavier fish.
2. **Hook** — small nibbles are fakes and striking early scares the fish.
   When the bobber dives with a **!**, click / Space inside the reaction
   window.
3. **Reel duel** — hold to pull, release while the fish fights or jumps.
   Keep the tension needle in the green zone; sitting in the red snaps the
   line. Each species fights differently: the Rainbow Guppy darts, the
   Midnight Catfish drags, the Golden Arowana leaps.
4. **Sell & upgrade** — every catch lands in today's basket with a result
   card (species, length in cm, coin value, rarity). The catch log tracks
   counts and record lengths; the pier shop sells the day's basket and
   upgrades rod (cast + reel power), line (red-zone tolerance) and bait
   (faster bites, rarer fish).
5. **Daily quota** — earn the day's coin quota (160 coins on day 1, about
   three good fish) before the 3-minute sunset
   timer ends. Clear it and tomorrow's quota rises; fall short and retry
   the day with your gear intact.

Species: Sunset Perch, Rainbow Guppy, Dusk Mackerel, Coral Trout,
Midnight Catfish, Lantern Koi and the legendary Golden Arowana — each
drawn with its own colours, markings, size range and fight pattern.

Synthesized WebAudio sound (cast, plop, bite alarm, reel clicks, catch
jingle, coin chime) with a mute toggle. `P`/`Esc` pause, `M` mute,
`R` restart, `? Help` reopens the instructions.

## Build / hand-in

Node 22, no dependencies:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` with the vendored dossier library in `vendor/`.

MIT licensed. All art is drawn in code (Canvas 2D); there are no external
assets and the game makes no network requests.
