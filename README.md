# tiny-checkers engine

Engine for the make.fun tiny-checkers-01 bounty: 8x8 English draughts in the
OpenSpiel dialect (men capture forward only, compulsory capture, crowning ends
the move, 40-ply no-capture and 400-ply draws).

Search is iterative-deepening alpha-beta sized by a fixed 16,000-node budget
per move, never by a clock, so replays choose the same moves. It uses a bitboard
move generator, a Zobrist transposition table, capture quiescence, and a
piece-square evaluation. The readable source packs into main.py with
`makefun compress`.

Practice evidence: trial-0 at seed 3333333333333333333333333333333333333333333333333333333333333333,
16k node cap, Elo 1169 (10W 8D 6L); 60-game lite sparring 33W 26D 1L (76.7%).

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dk1515122-lang/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dk1515122-lang/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
