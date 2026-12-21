# NEON DRIFT — Night City Ring Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/aoteman653749-oss/makefun-flight-game-20261221/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/aoteman653749-oss/makefun-flight-game-20261221/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A complete, original flight game that plays offline in a desktop browser from its own files.
No network requests, no external assets — open `game/index.html` and fly.

![Threading a neon ring over Night City](screenshots/1-action.jpg)

## The game

You are **already airborne** over Night City when the title fades — the first of
**16 glowing rings** hangs dead ahead between neon towers, traffic light-trails
streaming down the avenue below, a full moon over the skyline.

- Thread each ring to score: **dead-center hits pay 750**, clean passes 500, and every
  consecutive ring multiplies your combo (×2, ×3, ×4…) — one miss resets it.
- Every ring buys **+2 seconds** against the dawn. Rings shrink and wander further
  off the avenue as the course goes on.
- Center hits charge your **Neon Charge** meter: hold **Shift** to burn it on a
  boost with speed lines and a screaming engine.
- **Patrol drones** with blinking red eyes hover in the canyon — clip one and you lose
  a shield (you have 3) and your combo. Kiss the avenue or a tower and the run ends.
- Clear all 16 rings and the **rooftop landing pad** lights up ahead: center up,
  descend between the towers, and grease the touchdown for **+1,500** plus a time
  bonus — or sail past for a flyby finish.
- A live HUD tracks **speed, altitude, heading** on a compass, throttle, score, combo,
  rings, shields, charge and time, with a pull-up warning and a guidance arrow
  whenever the next ring leaves your view.
- Everything is generated in code: a seeded procedural neon city (lit windows,
  vertical neon signs, antenna beacons, moon and stars), a banking hero plane with
  strobing nav lights and an afterburner trail, particles, and a fully synthesized
  WebAudio engine, wind and chime soundtrack.

## Controls

- **Mouse** or **← → ↑ ↓ / A D** — steer (bank, climb, dive)
- **W / S** — throttle up / down · **Shift** — boost (burns Neon Charge)
- **Enter / Space / click** — take the stick · **R** — restart instantly, any time
- **P** — pause · **M** — sound on/off

## Layout

- `game/index.html` — the whole game, one offline file
- `screenshots/` — 1280×800 captures from real play
- `main.ts` — hand-in program: copies `game/` + `screenshots/` and writes `dossier.json`
- `serve.ts` — tiny local static server (`node serve.ts`, then open localhost:8080)
- `vendor/makefun-game.ts` — make.fun's vendored dossier library
- `.makefun/owner.json` — payout wallet

## License

MIT — see `LICENSE`.
