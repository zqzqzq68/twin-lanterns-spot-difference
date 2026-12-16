# twin-lanterns-spot-difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zqzqzq68/twin-lanterns-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zqzqzq68/twin-lanterns-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Twin Lanterns** — an original spot-the-difference game. Two near-identical
pictures hang side by side; one of them is quietly lying in a handful of
details. Find every difference before the lanterns dim.

Six hand-painted scenes, all drawn procedurally on canvas (no image assets,
no network requests): Harbor Dawn, Lantern Market, Botanical Garden,
Clocktower Square, Observatory Hill, and the Moonlit Pier Festival finale —
8 to 10 differences per picture, 51 in all.

## How to play

- Click either picture to mark a difference. Correct finds ring both
  pictures, chime, and burst into sparks; the **Still hidden** counter and
  the progress dots track what remains.
- A wrong click costs 5 seconds and 25 points. Finding differences in quick
  succession builds a combo bonus.
- Three hints per picture make the lanterns glow near one secret (for 50
  points). Beat the clock for a time bonus and up to three stars; run out
  of time and the unfound differences are ringed in rose.
- Keyboard: arrow keys / WASD move the lens, Enter marks, Tab switches
  picture, H hint, P pause, M mute, 1–6 jump to a level, R restart.
- Sound is synthesised live with WebAudio — chimes that climb as you find
  more, a soft thud for mistakes, a little fanfare for a solved picture.

## Run it

Open `game/index.html` in a desktop browser — that is the whole game, one
static file, playable offline. Or serve the folder:

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

To produce the make.fun hand-in bundle (`game/`, `screenshots/` and
`dossier.json`) with Node 22:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the complete game (markup, styles, scene painters,
  game logic, synth) in one file.
- `screenshots/` — four real renders of the game in progress.
- `main.ts` — copies `game/` and `screenshots/` to `/output` and writes
  `dossier.json` via the vendored kit library.
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.

---

<sub>Entered on [make.fun](https://make.fun/?ref=daring-condor-23&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
