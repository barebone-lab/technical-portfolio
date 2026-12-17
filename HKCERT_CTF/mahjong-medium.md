# Rising Dragon · How a mahjong bot decides when to attack

The goal is to finish first among four players in a full East-round match on Medium difficulty. In the final match, on East 3 the bot is 12,100 points behind with eight winning tiles left. It calls riichi, first climbs to second, then wins by tsumo on East 4 to take the comeback with **41,900 points**.

## From game state to discard decisions

The game server deals, validates actions and scores. Each turn the Python bot reads the game state and chooses one legal action. The first version focused on closed hands, weighing two numbers in turn.

1. **Shanten** measures how far a hand is from tenpai. A 34-cell count array records tile counts; a depth-first search decomposes ordinary hands, while seven pairs and thirteen orphans are computed separately; take the minimum.
2. **Ukeire** measures how many tiles can lower shanten. For each candidate discard, try drawing each of the 34 tile types and sum the remaining copies that help. With equal shanten, prefer the discard with more ukeire.

The first full East-round game scored only 21,000 and finished third. After adding calls (melds), the hand evaluation had to change too.

## Fixing two estimation errors

- **One meld was under-counted after calling.** The old version only searched the concealed hand, so each meld could overestimate shanten by two. The new version uses `mf` for the number of completed melds; ordinary hands start from `8 - 2 * mf` and then search the remaining combinations.
- **Ukeire was overestimated.** Each tile has four copies; besides your own hand, subtract tiles in the rivers, opponents' melds and dora indicators. For example, waiting on two tile types with three copies of each visible leaves at most two live copies.

After the fixes, three games scored 28,600, 16,200 and 14,900: second, fourth, fourth. This version still pushes with ≤2-shanten even against an opponent's riichi. The fold branch never triggered across the three recorded games.

## Order- and score-aware attack and defence

The final version adds the point difference and the number of remaining rounds. It first picks the tile it most wants to discard when attacking, then evaluates the risk of that discard. Starting from the safest tile when estimating risk would make the bot underestimate the cost of continuing to attack.

| Mode | Example trigger | Trade-off against an opponent's riichi |
|---|---|---|
| Protect the lead | First place, lead > 6,000, two rounds or fewer left | Fold unless tenpai with an estimated ≥4 han and ≥4 winning tiles |
| Normal | Neither other mode triggered | Combine shanten, estimated han, winning tiles and discard danger |
| Chase | Two rounds or fewer left and > 10,000 behind | Keep attacking, relax the riichi threshold |

## Final game

| Round | Key decision and result | Score after |
|---|---|---:|
| East 1 | After pon on a yakuhai, an opponent calls riichi: defended three times, another player dealt in | 25,000 |
| East 2 | 1 han, four winning tiles, chose damaten, finally dealt in for 2,000 | 23,000 |
| East 3 | Two yakuhai pons, opponent won, dealer repeats | 23,000 |
| East 3 repeat | 12,100 behind, switch to chase mode, eight winning tiles, riichi then ron | 29,200 |
| East 4 | Estimated 4 han, four winning tiles, riichi then tsumo to take the lead | **41,900** |

The match took 6 minutes 33 seconds; both riichis won. At 09:41:02 on 7 November 2026 (Hong Kong time), the server confirmed `mahjong_medium_winner` was unlocked.

This match shows how the point difference changes the same bot's decisions. The final version recorded only one complete win; estimating the effect of the changes on win rate needs more games.
