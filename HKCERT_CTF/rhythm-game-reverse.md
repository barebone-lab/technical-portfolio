# Rhythm Game · Reversing the JS hash chain, the same-tick timestamp constraint, and two server-side design flaws

- Category: web / JavaScript reverse engineering / protocol analysis
- Achievements: `time_keeper_1` (Easy ALL JUST), `time_keeper_2` (Expert ALL JUST)
- Goal: analyse the music-game front end and result-verification mechanism embedded in the game's Webview

## 1. Protocol structure and the RSA-signed time window

Reading the front end (`backend.js`, `utility.js`, `rhythm_game.js`), the entire protocol has just two endpoints:

1. `POST /api/start-live {timestamp, difficulty}` → returns a 1024-bit RSA signature `signature` (public exponent $e = 65537$) and the corresponding `startTime`. The relation checked is:

   $$\text{startTime} = (\text{sig}^{65537} \bmod N_{\text{diff}}) - \text{DIFFICULTY\_OFFSET}[\text{diff}]$$

2. `POST /api/submit-result {result: [...events], difficulty, signature}` → the server validates all note judgement events and then awards achievements.

Each event contains `eventId`, `hitTime` (chart audio time in seconds), `currentTime` (`performance.now()` in milliseconds), `frameTime` (`requestAnimationFrame` timestamp), `source`, `hitLaneRange`, `offsetMs`, `judgement` and the rolling hash `hash`.

## 2. Rolling hash chain and a cross-language modulo trap

From `rhythm_game.js` we recovered the per-event rolling hash formula (update `COMBO` first, then hash):

```python
import math

def i32(x: int) -> int:
    x &= 0xFFFFFFFF
    return x - 0x100000000 if x & 0x80000000 else x

def js_mod(a: int, b: int) -> int:
    return int(math.fmod(a, b))

def compute_chain(sig_hex: str, events: list[dict]) -> list[int]:
    prev = int(sig_hex[:7], 16)
    combo = 0
    out = []
    for ev in events:
        combo = combo + 1 if ev["judgement"] <= 3 else 0
        term = js_mod(100 - ev["eventId"], 0xFEED)
        mixed = i32(prev * (combo + 1) + term + ev["judgement"]) ^ combo
        prev = js_mod(mixed, 0xDEADBED)
        out.append(prev)
    return out
```

Two details that are easy to get wrong:

1. **Operator precedence**: in JavaScript `+` binds tighter than `^`, and `^` truncates its operands to signed 32-bit integers (`ToInt32`).
2. **Negative modulo semantics**: JavaScript `%` keeps the sign of the dividend (e.g. with `eventId = 218`, `(100 - 218) % 0xFEED = -118`), whereas Python `%` is always non-negative (`65143`). After switching to `math.fmod`, it matched the browser's empirically accepted Easy record (66 events, including 27 negative hashes) **66/66 item by item**.

## 3. Why did Easy pass while 20 Expert variants all failed?

After fixing the `currentTime` increase, the Easy chart (41 notes + 25 ticks = 66 events) was quickly accepted by the server and unlocked `time_keeper_1`. But applying the same generator to Expert (218 notes + 9 ticks = 227 events; label indices are negative and don't occupy an eventId) kept getting the same error, `Invalid game result`.

Through systematic elimination — checking contact vs tap field differences, negative hashes, unsigned term, body length, lane-range coverage, even an all-MISS result — we finally compared the structural difference between the Easy and Expert charts and isolated the real key:

- **Easy has 0 simultaneous-note pairs (chords); Expert has 50.**
- The old generator set `currentTime = base + hitTime * 1000`, so two consecutive events at the same beat had **exactly equal** `currentTime`.
- The server does allow simultaneous notes to share `hitTime` and `frameTime`, but requires **`currentTime` to increase strictly from event to event**.

After changing the j-th event in a `hitTime` group to `currentTime = frameTime + 0.1 * j` (making all 226 adjacent gaps strictly increasing), Expert's 227 events **passed in one go**, and the server returned `{"success": true, "achieved": ["time_keeper_2"]}`.

## 4. Two server-side design flaws confirmed along the way

After clearing `time_keeper_1/2`, we also did precise boundary tests on the remaining related achievements:

1. **`time_traveller_1/2/3` (require playing "before launch") are unreachable**: the exact integer-second window accepted by `/api/start-live` is `[1793959200, 1794045600]` (contest start 11-06 18:00 to contest end 11-07 18:00 HKT). The lower bound is exactly launch time, so every "before launch" timestamp is refused by the signing endpoint outright, and submissions at several boundary times inside the window never awarded the traveller achievements.
2. **`time_keeper_3` (Troll difficulty, 606 events)**: even with strictly increasing `currentTime` and 10 variants covering keyboard/mouse/lane clamp/compressed size (97.7 KB), all were still rejected. Inspecting the chart showed Troll has many notes in `lane 19–34`, far beyond the valid `LANE_COUNT = 12` range — suggesting the server-side chart validation conflicts with the chart itself.
