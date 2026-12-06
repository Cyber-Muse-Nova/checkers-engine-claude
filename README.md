# checkers-engine-claude

An entry for make.fun's "The strongest checkers engine in 4 KB of Python" bounty.

`main.py` is the whole engine, packed with the kit's `makefun compress` from a readable source:
bitboard move generation (whole-board shifts, compulsory multi-jumps, crowning ends the move),
negamax alpha-beta with iterative deepening, a transposition table, searching on through
forced captures, and an evaluation of material, advancement, centre, back rank, kings, mobility
and trading down when ahead. It searches a fixed number of nodes per move, never to a clock,
so a replay plays the same moves.

MIT licensed.
