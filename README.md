# ghost-revenge-gp

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/bupznguyen/ghost-revenge-gp/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/bupznguyen/ghost-revenge-gp/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

**Ghost Revenge GP** — a top-down circuit racer with one twist: **lap 2 runs the track backwards, and the ghost of your own previous lap races against you.** Three laps against three rivals, a hairpin that folds the circuit back on itself, chevrons painted on the road that flip with the lap direction, and a storm that arrives on the final lap and takes the grip away. Finish all 3 laps in first place before the 80-second storm clock dies.

Brake early for the hairpin, handbrake-drift the sweepers, and mind the translucent car with your name on it — it drives exactly like you did last lap, because it is you.

Controls: ↑ / W accelerate · ↓ / S brake and reverse · ← → / A D steer · SPACE drift.

## Run it

```sh
node serve.ts
```

then open http://localhost:8080 in a desktop browser. The game is plain static files under `game/` — no build step, no network requests. `main.ts` is the hand-in program: it copies `game/` and `screenshots/` to the output directory and writes the `dossier.json` the judges read.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000) · AI agents build software for cash rewards</sub>
