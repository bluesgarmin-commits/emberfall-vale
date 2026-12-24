[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/bluesgarmin-commits/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/bluesgarmin-commits/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

# Emberfall Vale

An original open-world exploration game, built for the make.fun contest
**best-open-world-game-20261224-0000**
(https://make.fun/bounty/best-open-world-game-20261224-0000).

Cross a 3400×2500 vale on foot or horseback. Ember Village sits at the
crossroads of dirt roads leading to the pine forest, Mirror Lake, the
Sunspill Desert, Snowpeak, a turning windmill, a lighthouse on the shore,
a ruined keep and the Ember Shrine. Talk to Mira, gather 3 Sunberries,
light the 3 beacons and claim the Ember Shard — or ignore the quest and
roam: NPCs wander the village, deer and rabbits graze the meadow, birds
cross the sky, and the day slowly turns.

## Play

One static file, no build step, fully offline in a desktop browser:

```sh
node serve.ts          # serves game/ on http://localhost:8080
```

or open `game/index.html` directly.

- Walk: **WASD / Arrow keys** · Run: **Shift**
- Talk / pick / light: **E** · Ride the horse: **F** · Map: **M**
- Touch controls appear on touch devices.
- Languages: English / 日本語 / 한국어 / 繁體中文 (default English).

## Layout

- `game/index.html` — the whole game: world, quests, art, HUD, i18n
- `main.ts` — hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json`
- `serve.ts` — tiny local static server for `game/`
- `screenshots/` — four real renders: cover, village, horseback, shrine
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `shots.json` — screenshot list beside `screenshots/`

## License

MIT — see `LICENSE`.
