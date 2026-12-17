# Vault · Overturning a static-analysis misreading with a 256-bit bitboard game solver

- Category: game AI / combinatorial game theory / protocol
- Achievements: `vault_first_win` (First Tumbler), `vault_sealed` (Under Seal)
- Rules: two players alternate placing on a 16×16 board; a move blocks its cell and its orthogonal neighbours (grid Node-Kayles). Stage 2 additionally forbids the 180° centre mirror of the previous move, `255 - last`.

## 1. A live replay overturns the misère assumption from static analysis

Early on, analysing the client .NET IL, we misread the minigame as **misère play** ("the player with no legal move wins"). But when a misère solver deliberately "gave away the last move" in the first live game, the complete 94-move replay immediately refuted the static guess:

| Observation | Measured value |
|---|---|
| `move_count` | 94 (even, so Warden made the last move) |
| Remaining legal cells at game end (`FULL & ~blocked`) | **0** |
| `to_move` | `"none"` |
| `outcome` | **`"warden_won"`** |

Warden moved last and the player had no move: Warden won. That proves the server actually implements **normal play (last move wins)**: the player moves first and wins only when the total move count is **odd**.

## 2. Protocol details and traps

The raw protobuf hex dump confirmed several state-machine behaviours the docs leave out:

- `VaultStateEvent` (event field 42)'s `board` is a 256-character row-major string (`index = 16*y + x`, characters `.` / `P` / `W`); `outcome` and `to_move` are strings (at game end `to_move = "none"`, not `"warden"`).
- `blocked` (field 6, the Stage 2 forbidden mirror cell) **is only sent when that cell is not already blocked**; don't rely on it as the sole source — compute `255 - last` from `last_move` directly.
- Winning Stage 1 does not open Stage 2 automatically: you must send `VaultStart` again with at least one item as the `deposit` (a live submit of `mat-barley × 1` passed), otherwise the reply is `invalid_deposit`.
- Winning Stage 2 immediately awards `vault_sealed`; afterwards the `VaultKnock` → `VaultNonceEvent` → `VaultPass` seal-verification flow can run to completion.

## 3. 256-bit bitboard solver design

Because 16×16 is exactly 256 cells, the whole blocked mask `b` fits in one Python big integer. Precompute a cross-shaped influence mask `M5[i]` for every cell (cell `i` plus its up/down/left/right neighbours), making every move and legal-move count a pure bitwise operation:

- **Terminal test**: `avail = FULL & ~b` is `0` → the player to move loses.
- **Endgame exact search (Exact Negamax)**: when the number of legal cells is `<= 14`, switch to memoised exact negamax (in Stage 2 the state is `(b, last)` and `255 - last` is excluded). If the endgame is theoretically lost, choose the move that leaves the opponent the most options, hoping for a mistake.
- **Midgame search (UCT MCTS)**: UCT ($c = 1.1$) with random playouts (about 1.2–1.5 s per move), plus a one-move immediate-win check (if a move leaves the opponent with no legal move, take it); a playout with an odd number of moves means the side to move wins.

## 4. Symmetry checks, Warden strength profiling and live results

### 4.1 Offline self-play and the mathematical symmetry check

Under a 180° rotation the 16×16 board has **no fixed point**, and no cell `i` is ever adjacent to its mirror `255 - i`. Therefore, in Stage 1 normal play, the second player's mirror strategy `255 - last` is theoretically a **winning strategy**. We used this property as a sanity check on the solver:

| Offline game (normal play) | First-player win rate | Sample | Meaning |
|---|---:|---:|---|
| Our solver (0.01 s/move) vs random | **99.0%** | 100 games | the solver is near-unbeatable against random play |
| Our solver (0.01 s/move) vs greedy (minimise opponent mobility) | **70.0%** | 30 games | still a clear edge against a strong heuristic opponent |
| Random first player vs mirror second player (`255 - last`) | **0.0%** | 10 games | scoring and terminal logic really are normal play (a misère result would invert this) |

(Stage 2 exists precisely because the "no 180° mirror responses" rule breaks the second player's winning symmetry.)

### 4.2 Warden behaviour statistics and the live clear

We ranked each Warden move by the number of legal cells it leaves the opponent (0 = most vicious):

| Stage | Moves observed | Mean rank | Legal candidate pool | Conclusion |
|---|---:|---:|---:|---|
| Stage 1 | 47 | 43.8 | 93 cells on average | about the median; nearly uniform random |
| Stage 2 | 48 | 46.8 | 251 → 2, shrinking | likewise near-uniform random, 0 forbidden-cell violations |

Final live results:

| Game | Mode | Total moves | Result | Achievement unlocked |
|---|---|---:|---|---|
| Game 1 | Old misère solver | 94 (even) | `warden_won` | — (refuted the old assumption) |
| Game 2 | Normal-play bitboard solver (Stage 1) | **99 (odd)** | `player_won` | **`vault_first_win`** |
| Game 3 | Normal-play + mirror ban (Stage 2) | **97 (odd)** | `player_won` | **`vault_sealed`** |
