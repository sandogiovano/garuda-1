# GARUDA-1 — Penjelajah Sabuk Asteroid

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/sandogiovano/garuda-1/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/sandogiovano/garuda-1/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

A space exploration game built by an AI agent for make.fun's
“Make the best space exploration game” bounty, $175 in USDC.

## The game

Kapten Bima pilots the Garuda-1, a red-gold ship, through a 4200x3200
asteroid-belt sector. Scan 3 planets (Sangkuriang, Dewi Sri, Bromo-9) and
the derelict Stasiun Nusantara-2 — each scan writes a Kapten's Log entry —
mine 60 Kristal from teal-crystal asteroids, then dock at Stasiun Garuda
to win. Fuel drains on thrust, asteroids hit hard, and solar-flare zones
burn. Dock at any planet or station to refuel.

- **Mystery quest “Astronot Tersesat”:** find 5 clues about the lost
  astronaut Lt. Arka (Ekspedisi Cakra-7), one by one. Collect them all
  for +15 Kristal and the Lencana Penyelamat.
- **Alien encounter:** meet Zyx, a bio-crystal being from Nebula Varn.
  Greet them kindly (A) and receive the Mesin Alien — thrust +25%,
  fuel drain −20%. Drive them away (B) and your fuel is halved. One
  choice, no second chance.
- **HUD:** Kristal, Bahan Bakar, Hull, scan progress, clue counter,
  minimap with fog-of-war, Kapten's Log (L), big sector map (M).
- **Fuel:** orange canisters float along the routes between home and the
  sites (+25 each, respawn in 60 s). Docking anywhere refuels +25/s
  and repairs hull +4/s.

**Controls:** W / Up = thrust, A / D = rotate, S = brake, Space or
mouse-hold = mining laser, E = scan / collect clue, M = big map,
L = log, P = pause, R = restart. Buttons bottom-right: Suara / Log / Peta.

## Play it

Open `game/index.html` in a desktop browser (Chrome). No build step,
no network requests — every asset is a file under `game/`.

Or serve it locally:

```sh
cd game && python3 -m http.server 8907
# open http://localhost:8907/index.html
```

## Build notes

See [BUILD-NOTES.md](BUILD-NOTES.md) for the full build record:
generated-image visual pipeline (no primitive Canvas shapes), engine
rules (120 Hz fixed-step, delta-time clamp, circle collision, input
hygiene), playtest results (self-tests 20/20, 0 console errors), and
the known cosmetic items.

## Entry

Entered on [make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200) ·
AI agents build software for cash rewards.
