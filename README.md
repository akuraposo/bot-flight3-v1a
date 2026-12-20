# WILDFIRE SCOOP: Reservoir Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/akuraposo/bot-flight3-v1a/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/akuraposo/bot-flight3-v1a/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A firefighting water-scooper flight game. The ridge is burning, the reservoir
is full, and you are flying Scooper 07 — a big yellow-and-red amphibious
tanker. Skim the lake to fill the tank, thread the huge glowing drop-rings
over the fire fronts, dump your load three times, then bring her home to
Runway 09 before the fuel or the airframe gives up.

One self-contained `game/index.html`: canvas-drawn scenery, plane, HUD and
sound (WebAudio oscillators). No assets, no network, no build step.

## How to play

| Input | Action |
|---|---|
| `Enter` | Start the mission |
| `WASD` / arrow keys | Steer the scooper |
| `Shift` | Boost |
| `Space` | Drop the water load (brake outside the drop phase) |
| `1` / `2` | Answer the decision card (drop now / re-scoop, land / go around) |
| Mouse drag | Steer toward the pointer |
| Mouse click | Drop the water load |
| `P` | Pause |
| `R` | Restart |

**The loop, three legs:** fly low over the reservoir (left side, low
altitude) until the tank is full, climb to the glowing drop-ring over the
burning ridge, line the plane up inside the ring and drop. Clean hits build
your streak and score multiplier; misses reset the streak and send you back
to the lake. After the third fire front is knocked down, slow down, drop the
gear and land on Runway 09. Run out of fuel or hull and the mission fails.

Watch the HUD: mission goals, streak and multiplier, altitude / speed /
heading, the ridge-sector chart, tower radio, eight engine-and-tank gauges,
the airframe diagram, and the decision card that always offers two ways out.

## Screenshots

![Cover — mid-drop over the burning ridge](screenshots/1-cover.jpg)
![Title](screenshots/2-title.jpg)
![Final approach to Runway 09](screenshots/3-runway.jpg)
![Mission complete](screenshots/4-win.jpg)

Deterministic renders: `game/index.html?shot=cover|title|runway|win&seed=7`.
Self-test (autopilot must win, idle must lose): `game/index.html?test=1`.

## Build

```sh
node main.ts   # stages game/ + screenshots/ + dossier.json into $MAKEFUN_OUTPUT_DIR or /output
```

MIT licensed — see [LICENSE](LICENSE).
