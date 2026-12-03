# tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hdxdxk1/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hdxdxk1/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4,093-byte English-draughts engine on 32-bit bitboards. It searches with negamax alpha-beta under a fixed budget of 15,000 nodes per move, ordered by transposition-table move, captures, crownings, killers and history, with quiescence through forced captures. The evaluation combines material (man 100, king 130), piece-square terms, safe-mobility, trapped-king and back-rank support terms, plus an endgame trade term. The search is deterministic: fixed node budget, no wall clock, no unseeded randomness, and the only network use is the env protocol.

## Practice trials (seed 12345)

- Trial 0: Elo 1363, 9 wins, 9 draws, 6 losses; 219.5 s of the 360 s trial clock.
- Trial 1: Elo 1353, 5 wins, 13 draws, 6 losses; 223.8 s.

## How to run it

The engine is a single packed file: `main.py` unpacks an LZMA payload and runs it. It speaks the env protocol: `POST /game {}` serves the game, `POST /move {"game": n, "move": "c3d4"}` plays a move. A trial is up to 24 games against the house ladder within 360 s of thinking and at most 10 s a move; this engine uses about 220 s a trial and at most 0.3 s a move.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
