[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ZerobyYU/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ZerobyYU/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

A 4 KB Python engine for English draughts, built for the make.fun
tiny-checkers bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201
One file, standard library only.

It plays with a 36-bit board, alpha-beta search and an endgame
tablebase covering all 2- and 3-piece positions. Every move uses a
fixed 16,000-node budget: no clock reads, no randomness, so every
game is fully reproducible.

Local practice trials (3 trials, 72 games): mean Elo 1284 with
zero timeouts. This is the safe version of the budget ladder —
16k, 20k and 24k were all tried, and 16k keeps the most clock
margin while giving up almost nothing in strength.

## Results

Trial Elo (local practice): 1280 / 1250 / 1323, mean 1284.
72 games, 14 wins, 45 draws, 13 losses, 0 timeouts.
20k scored 1287 and 24k scored 1306, but both ate too much
of the 360-second clock, so 16k stays the submitted version.

## Run

The entry is a single packed file; run it with a plain Python 3
interpreter, no dependencies to install:

    python3 main.py
