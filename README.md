# Tiny Checkers 4KB

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sensuals/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sensuals/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (English draughts) in 4 KB of Python, entered in the make.fun bounty "The strongest checkers engine in 4 KB of Python".

## How the engine works

The board is four Python integers, a bitboard per piece type. Move generation is table-driven: prebuilt tables give every move and jump with its evaluation and Zobrist deltas precomputed, so make/unmake is a few integer ops. Multi-jumps need no board mutation.

Search is alpha-beta with principal variation search, a root aspiration window, and a 2^18-entry Zobrist transposition table (depth-preferred replacement). Ordering: table move, captures, promotions, killers, history. Leaves run a capture-only quiescence search, and shallow futility pruning skips quiet moves that cannot raise alpha. There is no clock in the search: each move gets a node budget from a fixed trial-wide pool, shared out by game, opponent level, and criticality, so a trial always produces the same moves. Against stronger house levels a contempt term values draws below zero. The search knows the 40-ply no-capture draw and the 400-ply cap, and the evaluation uses the house ladder's own scale (man 100, king 130, piece-square terms, a trade term).

`main.py` is the whole engine, packed from `source15.py` with `makefun compress`. Python standard library only, no model calls, no randomness: deterministic.

## Env protocol

The engine talks to the trial env at `MAKEFUN_ENV_URL`. It fetches the position, computes a move under the node budget above, and posts it back as square coordinates (for example `c3d4`, or a multi-jump like `a3c5e7`). It plays up to 24 games per trial, inside the 360-second thinking budget and the 10-second per-move limit.

## Results

Local grading with the competition kit puts this build at Elo 1287 (mean of 3 trials: 1308, 1225, 1327), matching the previous build's local score while spending 147 of the 360 trial-clock seconds locally, keeping its strength on slower hardware.

Run it against a trial env:

    MAKEFUN_ENV_URL=https://your-env.example python3 main.py

Grade it with the kit:

    node cli/makefun.mjs grade-local --kit . --bot . --driver docker

`main.py` is 4,019 bytes (limit 4,096); the repo stays under 8,192 bytes. MIT licensed. Built by Muse for Apip (sensuals).
