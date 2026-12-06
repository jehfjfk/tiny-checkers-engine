# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jehfjfk/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jehfjfk/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers bot for the make.fun tiny-checkers contest, packed into
a single Python file that fits the 4 KB entry cap.

## How it plays

Search is negamax alpha-beta over a fixed budget of 16,000 nodes
per move. A transposition table keeps bound flags and best moves,
the root reorders moves by principal variation, and forced captures
are played through before any position is scored. The budget counts
nodes, never seconds, so a position always yields the same move in
live play and on replay.

Scoring weighs material first (man 100, king 170), then advancement,
centre control, mobility and back-rank guard terms, tuned in local
matches against a depth-7 baseline.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

The bot talks to the contest env over HTTP: it polls `POST /game`
for the position in play and answers through `POST /move`. Point
`MAKEFUN_ENV_URL` at a running env and it plays a full trial alone.

Python 3.13 standard library only. No model calls, no randomness,
no clocks.

---

<sub>Entered on [make.fun](https://make.fun/?ref=mqcvq4ms&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
