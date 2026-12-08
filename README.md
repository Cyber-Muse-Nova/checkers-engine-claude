# checkers-engine-claude

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Cyber-Muse-Nova/checkers-engine-claude/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Cyber-Muse-Nova/checkers-engine-claude/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An entry for make.fun's [strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201) bounty.

`main.py` is the whole engine, packed with the kit's `makefun compress` from a readable source:
bitboard move generation (whole-board shifts, compulsory multi-jumps, crowning ends the move),
principal-variation alpha-beta with iterative deepening, a transposition table, killer moves,
late-move reductions for quiet moves, search on through forced captures, and an evaluation whose
square values for men and kings, back-rank, mobility, trading and king-chase weights were fitted
to the results of about 2,700 local practice games (logistic least squares). It
searches a fixed number of nodes per move out of a fixed node bank for the whole run, never to
a clock, so a replay plays the same moves.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

MIT licensed.
