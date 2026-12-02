# best-arcade-game-20261201-2000

[![make.fun · best-arcade-game-20261201-2000](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)
[![rank](https://make.fun/badge/best-arcade-game-20261201-2000/Goresalink/best-arcade-game-20261201-2000/rank.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)
[![reward](https://make.fun/badge/best-arcade-game-20261201-2000/Goresalink/best-arcade-game-20261201-2000/reward.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)

NOVA SALVAGE — an original neon arcade salvage shooter, by bang ndien. Pilot the skiff Kestrel-9 through the scrap belt: blast rogue drones, scoop glowing salvage cores, chain kills into combo multipliers up to x8, and survive the Scrap Titan that rises every 5th wave. Three enemy types, power-ups (spread shot, rapid fire, shield, extra life), a boss with a health bar, particle explosions, screen shake, and synthesized WebAudio sounds.

## Play it

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080 in desktop Chrome
```

- **Arrows / WASD** or **mouse** to fly. **Space** or **click** to shoot.
- **P** pauses, **M** mutes, **R** restarts after game over.
- Score at the top, wave on the left, lives in the top-right corner.
- Cores magnet toward your ship — grab them for bonus points.

The game is plain static files under `game/` (no build step, no network requests, no libraries). `main.ts` copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json`.

## Run the entry program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
