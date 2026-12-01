# Tiny checkers engine

A 4 KB Python engine for English draughts, built for the make.fun
tiny-checkers bounty. One file, standard library only.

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
