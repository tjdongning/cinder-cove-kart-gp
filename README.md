# Cinder Cove Kart GP

An original kart racer for the browser with a heading-up chase camera: the
world rotates around your kart and your nose always points up-screen, so
the road ahead is what fills the view (the minimap stays north-up, with a
heading arrow for your kart). Three laps around a sunset coastal circuit
against five AI rivals: drift the bends to charge a boost, grab item boxes
(Turbo Chili, Soap Slick, Bubble Shield), collect coins, hit the boost
pads, and mind the grass — it slows you down.

Everything — track, art, sound — is generated in code in one HTML file.
No build step, no dependencies, no network requests. Works offline.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Accelerate, brake/reverse, steer |
| Space / Shift (hold + steer) | Drift — release to fire the charged boost |
| E / X / Ctrl | Use item |
| R | Reset kart to the track |
| P / Esc | Pause |
| M | Mute |
| Enter / click | Start / race again |
| Touch / mouse hold | Steer toward the pointer, auto-accelerate |

## Race format

- 6 racers (you + 5 AI with distinct pace, racing lines and item use)
- 3 laps, live standings with gaps, lap / best-lap timing, minimap
- Drift charge tiers (blue / orange / purple sparks) with boost on release
- Item roulette weighted by race position; slicks spin rivals, shields block
- Countdown start lights, final-lap call, projected finish table, restart
- Title screen runs an AI attract race behind the menu
- Procedural WebAudio: engine, drift, boost, pickups, collisions, fanfare

## Layout

- `game/index.html` — the whole game (single file)
- `screenshots/` — captures (`?shot=title|drift|play|finish` stages them)
- `shots.json` — screenshot manifest
- `serve.ts` — tiny local static server for `game/`

Self-test: open `game/index.html?autotest=1` — all six karts are AI-driven
through a full race and the result lands in `document.body.dataset.test`.
