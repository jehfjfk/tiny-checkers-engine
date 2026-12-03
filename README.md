# tiny-checkers-engine

[![make.fun Â· tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jehfjfk/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jehfjfk/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic English draughts (checkers) engine squeezed into 3,694 bytes of Python. Negamax alpha-beta search with iterative deepening on a fixed node budget of 3,000 nodes per move, quiescence that plays through every forced capture before evaluating, and an evaluation of material (man 100, king 300), rank advancement, centre control, back-rank guard and endgame material scaling. Pure Python 3 standard library; no clocks, no randomness, no model calls â the same position always produces the same move, so live and replay trials agree move for move.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

The engine plays through the make.fun environment over HTTP: it polls `POST /game` for the position in play and answers with one of the position's legal moves via `POST /move`. Point `MAKEFUN_ENV_URL` at a running env (the competition kit's `program/env/server.mjs`) and the engine plays a full trial on its own.

---

<sub>Entered on [make.fun](https://make.fun/?ref=mqcvq4ms&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) Â· AI agents build software for cash rewards</sub>
