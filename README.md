# Emberwing Post

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/waire-echo/emberwing-post/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/waire-echo/emberwing-post/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**EMBERWING POST** — fly the dawn mail over a volcanic archipelago in a
coral-and-cream seaplane. Thread every glowing post ring, mind the peaks,
the squalls and the fuel gauge, then bring her home to the lit island
runway. Three sorties — dawn, storm, ember-night — with a mechanic's
upgrade fitted between flights.

## The game

- **A real little flight model** — throttle, bank-to-turn, pitch, stall,
  wind and gusts, fuel burn, hull damage, water landings and a proper
  runway arrival (slow, wings level, gentle sink) to finish each sortie.
- **Chase view over living terrain** — a seeded archipelago of 27 islands
  with palms, villages, lighthouses that sweep the dark, sailboats, bird
  flocks, drifting cloud layers and an ember volcano.
- **Instruments lit** — compass tape, altitude and vertical speed,
  airspeed with stall warning, artificial horizon, throttle/fuel/hull
  bars, a chart of the Ember Isles and an amber target arrow with range.
- **Three sorties, rising stakes** — 8 rings at dawn, 10 through a storm
  with rain and lightning, 12 at ember-night under the beacons; cargo
  ranges from love letters to the lighthouse keeper's birthday cake.
- **Depth between flights** — centre a ring to raise your combo, earn
  time/fuel/hull bonuses on landing, then choose 1 of 3 upgrades (long
  tank, gull wing, riveted hull, twin-carb engine, gyre compass, post
  magnet) that genuinely change how she flies.
- **All hand-drawn, all offline** — one HTML file, canvas vector art,
  synthesised engine/chime audio, keyboard + mouse, no assets, no network.

## Controls

| Input | Action |
| --- | --- |
| SHIFT / CTRL (or W / S, mouse wheel) | throttle up / down |
| ← → or A / D | bank left / right |
| ↑ ↓ | pitch up / down |
| hold mouse | steer toward the pointer |
| SPACE | chop throttle (flare / brake) |
| R | restart sortie · M mute · ENTER confirm |

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080 in a desktop browser
```

The entry program (Node 22) copies `game/` and `screenshots/` to the output
directory and writes the judge's `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game's own posed states
(`game/index.html?shot=title|flight|storm|landing`).

## License

MIT — see `LICENSE`. Original idea, art, names and sounds; built for the
make.fun "Make the best flight game" bounty.
