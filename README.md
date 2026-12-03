# Tiny checkers engine

`main.py` is a bitboard English-draughts engine that plays every game
through the env. It is a single compressed payload: `lzma` + base85,
unpacked and exec'd at startup (payload and unpacker together are
4,093 bytes, inside the 4,096 cap).

## The engine

- Move generation mirrors the house: 32-bit bitboards, recursive
  multi-jumps with dedup, captures compulsory, crowning ends the move.
- Search: negamax alpha-beta with iterative deepening to a **fixed
  node budget of 15,000 nodes/move** (never a clock), transposition
  table (300k entries, keyed on boards + side + quiet plies), 2 killer
  moves per ply, history heuristic, TT / capture / crowning / killer /
  history move ordering, quiescence through forced captures past
  depth 0, single-legal-move shortcut.
- Evaluation: material (man 100, king 130) + piece-square terms (man
  advance, centre, edge, back-rank; king centralisation) + mobility
  (safe empty moves weight 4) + a trapped-king term (20) + back-rank
  support terms + an endgame trade term that grows as pieces leave
  the board.
- Deterministic: no randomness, no wall clock, no network except the
  env protocol. The same position always yields the same move.

## Local results (practice trials, seed 12345)

- Trial 0: Elo 1363 (9W 9D 6L), 219.5 s of the 360 s trial clock.
- Trial 1: Elo 1353 (5W 13D 6L), 223.8 s.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT, BSD, ISC and 0BSD licences fit.
- Search to a fixed depth or node count, never a clock: a contender's
  trials are replayed and must play the same moves.

## The clock

The env gives your engine 360 seconds of thinking a trial of up to 24
games, kept on its side from serving a position to your move reaching
it, and at most 10 seconds a move. This engine uses ~210-230 s per
full trial and at most ~0.4 s a move. Each game is against the house
level your results so far point to; against the top levels you start a
man or two men down.
