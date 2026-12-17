# Fin-Sim and Photo-Kiosk · A price-oracle model and a hidden WebSocket state machine

- Category: web / WebSocket reverse engineering / economic modeling
- Achievements: `fin_sim_cx_fighter_ltt` (CX Fighter Litota-chan, solved by 40 teams, 137 points), `photo_phished` (Quishing, solved by very few teams, +345 points)
- Goal: recover the state machines, pricing model and hidden interaction flows of two embedded Webview mini-apps

## 1. Fin-Sim: market-oracle pricing model and live corrections

`fin-sim` is a 30-day (8 action credits per day) farming-and-token sim game, with a 12,945 B single-page JS front end (`GET /api/state`, `POST /api/action`).

### 1.1 Offline derivation vs live correction

Analysing the front end and early notes revealed a linear oracle linkage between the commodity index and the token quote: buying 1 unit of fruit (`fruit`) raises the index by 4 points, and the token quote follows

$$\text{quote} = 1000 + 8 \times (\text{index} - 100)$$

— a 32-point move (32× leverage). Buying tokens (`token_buy`) itself does not push the quote up. This led to the strategy "buy tokens low → buy fruit to push the index → sell tokens high".

During live testing we reconciled the offline model against the real ledger and corrected three key parameters:

| Parameter | Early offline assumption | Live measurement |
|---|---|---|
| `token_buy` / `token_sell` spread | 0.99× discount both ways | fixed spread: buy at `quote + 2`, sell at `quote - 2` |
| Daily index reset | resets to 100 every day | **ratchet decay**: falls by only ~30 per day, never resets to zero |
| 30-day cash ceiling | thought it would easily break 50,000 CR | because the index accumulates and raises the base, single-run theoretical max ~**25,085 CR** (measured optimal path **24,948.28 CR**) |

### 1.2 Single-cycle profit and the hidden achievement

At base `index = 100` with a full position (`q = 100` tokens, `n = 100` fruit):

- cost: $100 \times 1,002 + (100 \times 100 + 2 \times 100 \times 99) = 130,000$ points
- revenue after pushing: $100 \times (4,200 - 2) = 419,800$ points
- round net profit: **+289,800 points (+2,898 CR)**

On Day 1 we bought `ORNG`, pushed the quote from `1,014` to `4,022` with 94 oranges and sold: the server response showed `"awards": {"cx_fighter_ltt": true}` for the first time, unlocking the hidden achievement **`fin_sim_cx_fighter_ltt`** (its description explicitly mentions the price-oracle mechanism).

We used control groups to rule out the other hypotheses:

- Raising single-run cash to 9,024 / 15,505 / 24,948 CR, buying all 5 assets, holding 4 token types at once, running the logistics and juice production lines through Day 30 — no new achievements.
- Using the fact that invalid action names don't consume the daily quota, we tested 331 financial / alias / debug candidate action names: all `400 Unknown action`, confirming there is no hidden action interface.

## 2. Photo-Kiosk: WebSocket canvas state machine and hidden settings page

`photo-kiosk` exchanges JSON canvas commands over a single WebSocket (`/ws`, `480 × 800` coordinate space); the client sends only three event types: `tap`, `swipe`, `text`.

### 2.1 Full 8-screen state machine and the edge-gesture entry

After reading the 5,660 B front-end `app.js` line by line, we found that besides the normal photo-share flow (`attract → gallery → effect → claim → reward → shared`) there is a hidden switcher triggered by a **bottom-edge swipe-up gesture**:

- a `pointerdown` starting at the very bottom (`y >= 0.99 * 800`) and swiping up `>= 200 px` → enters the simulated phone multitasking page `overview`;
- tapping the right-hand card `(450, 300)` → enters the hidden `setting` page, with a QR link field (`#link`) and an appearance toggle.

### 2.2 Controls and unlocking `photo_phished`

Checking the front-end HTML, the default placeholder of `#link` is an X intent URL wrapping a Rickroll video. Entering the `setting` page over WebSocket, setting the QR link to that URL and clicking Set at `(240, 386)` added **`photo_phished`** (Quishing / QR phishing) to the achievement list a few seconds later.

We ran negative controls at the same time to confirm the trigger condition:

- Completing the normal photo-share flow, opening the hidden `overview` page, or tapping the light-mode button (which triggers `"Light mode is prohibited by the Dark Sky Law."`) did not trigger the achievement.
- Setting a generic non-target link also did not trigger it, confirming the check maps exactly to the specific QR-phishing link.

Also found: the `reward` page's input field is covered by the on-screen numeric keypad in the front end, but sending a `text` message directly over WebSocket bypasses the overlay; the server applies URL-format validation to that field (requiring HTTPS and a specific path format) and makes a network connection check, returning a single generic error string for unreachable or non-200 responses.
