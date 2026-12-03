# tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hdxdxk1/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hdxdxk1/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A bitboard English-draughts engine in 4,093 bytes: fixed 15,000-node alpha-beta with a transposition table, killer/history move ordering and capture quiescence. Evaluation is material (man 100, king 130) + piece-square terms + mobility, trapped-king and back-rank terms. Deterministic: no clock, no randomness, no network except the env protocol.

## Local results (practice trials, seed 12345)

- Trial 0: Elo 1363 (9W 9D 6L), 219.5 s of the 360 s trial clock.
- Trial 1: Elo 1353 (5W 13D 6L), 223.8 s.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
