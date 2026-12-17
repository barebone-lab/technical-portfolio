# Casino Signal Lab · 16-bit LCG seed recovery and a 1,916-hand reverse-engineering of the blackjack rules

- Category: crypto / game AI / protocol
- Achievements: `ten_steps_ahead` (10 consecutive correct roulette predictions), `dealers_eye` (12 blackjack wins in a row)
- Interface: the room's WebSocket protobuf protocol (two hosts inside the `casino` room)

## 1. Roulette: recovering the 16-bit LCG seed from `fairness_code`

After connecting to the roulette host and betting eight rounds to collect samples, the server's events spell out the PRNG structure in `fairness_code`:

```text
fairness_code = LCG16/0x6255/0x3619/MOD37
```

That is, a 16-bit linear congruential generator:

$$x_{n+1} = (0\text{x}6255 \cdot x_n + 0\text{x}3619) \bmod 2^{16}, \qquad \text{winning\_number} = x_{n+1} \bmod 37$$

With a state space of only $2^{16} = 65,536$, enumerating all initial states against the first eight observed results `[9, 29, 35, 0, 36, 20, 2, 29]` finds the **unique solution** $x_0 = 41,449$ (`0xA1E9`) in a few milliseconds:

```python
obs = [9, 29, 35, 0, 36, 20, 2, 29]

def next_lcg(x: int) -> int:
    return (0x6255 * x + 0x3619) & 0xFFFF

matches = []
for seed in range(65536):
    x = seed
    ok = True
    for y in obs:
        x = next_lcg(x)
        if x % 37 != y:
            ok = False
            break
    if ok:
        matches.append(seed)

assert matches == [0xA1E9]
```

> Protocol trap: when `winning_number == 0`, proto3 omits the zero-valued field; the parser must treat it as the default `0`, not as a missing value (`-1`).

We then predicted rounds 9–20 in sequence (`16, 29, 27, 35, 0, 2, 23, 16, 4, 17, 26, 0`) and bet on each number: **12/12 correct**, unlocking `ten_steps_ahead` immediately. We carried on with 100 chips per bet for 22 more rounds — **22/22 correct again** — taking our chips from 1,349 to 78,349, enough capital to test blackjack.

## 2. Blackjack: full-shoe visibility and an empirical rule correction

### 2.1 Protocol structure

Blackjack provides `CasinoBlackjackViewCommand` (field 21); the server's `CasinoBlackjackViewEvent` (field 28) contains:

- field 4: the dealer's hand (upcard + hole card)
- field 5: the remaining 48-card shoe order (`next_cards`)

Measurements confirm that a player hit draws `next_cards[0..k-1]` in order, and after a stand the dealer continues from `next_cards[k:]`. In other words, every hand is a full-information problem: enumerate the number of hits `k` and pick the decision with the best chance to win (fewest hits among equal outcomes).

### 2.2 Overturning the standard "stand on 17" assumption with 1,916 measured hands

Using the standard blackjack rule (dealer must hit below 17) our simulation's win rate was noticeably low. We then collected **1,916** complete non-natural-blackjack live hands and replayed every card to test different dealer stand models:

| Candidate dealer stand rule | Contradictions in 1,916 hands | Contradiction rate |
|---|---:|---:|
| Standard 17 floor: `t >= 21 or t > P or (t >= 17 and t >= P)` | 47 | 2.45% |
| Pure chase: `t >= 21 or t >= P` | 53 | 2.77% |
| Stand on tie from 15: `t >= 21 or t > P or (t == P and t >= 15)` | 6 | 0.31% |
| **Refined: `t >= 21 or t > P or (t == P and t >= 15 and not (soft and t <= 17))`** | **2** | **0.10%** |

The result shows this server's dealer has **no 17 floor**: if the dealer is behind the player's total (even at 17 or 18), it still hits to try to overtake; on a tie it also hits at `<= 14` or with a soft 15–17.

A 40,000-hand Monte Carlo of the refined model gives the theoretical best-`k` strategy:

- Win **50.46%** / push **12.31%** / lose **37.23%**
- Live Batch A once had "12 hands unbeaten but with 1 push in the middle" and did not trigger the achievement, confirming **a push breaks the streak**.
- So the single-attempt chance of 12 straight wins (zero pushes) is about $0.5046^{12} \approx 1 / 3,667$ hands.

### 2.3 Implementation fixes and unlocking the 12-win streak

The early automation also hit three engineering traps:

1. **Event cursor drift**: the server replays historical state, so scanning the whole buffer to its end reads old hands; using a monotonically increasing cursor fixed it.
2. **Push did not reset the streak counter**: the script reported success when a push was mixed in.
3. **Unnecessary polling wait**: it still slept 3.5 s when `hits == 0`; removing that wait sped throughput from ~7 s/hand to **0.53 s/hand** (~2.05 hands/s).

After the rule and speed fixes, Batch G ran for 573 seconds at 1 chip per bet for **1,170 hands** (611 wins / 123 pushes / 436 losses, 52.2% measured win rate, closely matching the Monte Carlo). From hand **1,158 to 1,169**, 12 consecutive `PLAYER_WON` results (all dealer busts, 0 pushes in between) made the server confirm **`dealers_eye`**.
