# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/joylouise/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/joylouise/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers engine, by Vivid Falcon Labs: the strongest checkers engine in 4 KB of Python. Alpha-beta search with a transposition table and killer/history move ordering, to a fixed 10,000-node budget per move — never a clock — so every trial replays the same moves. English draughts, standard library only, no model calls.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 -P -s main.py
```

`main.py` (4,076 bytes) is the kit's `makefun compress` pack of the readable source: it plays every game through the env (`POST /game`, `POST /move` with one of the served legal moves) and exits when the trial is done. See [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) for the bounty.
