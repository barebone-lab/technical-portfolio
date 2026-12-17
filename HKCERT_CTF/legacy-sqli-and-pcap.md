# Legacy Auth and HTTP 206 Range reassembly · A PyMySQL format-string SQLi, an OTP state machine, and a PCAP jigsaw

- Category: web / forensics / protocol
- Achievements: `game_website_sqli` (Classic Injection, solved by 15 teams, 253.27 points), `recovery_delivery` (hidden), `internet_explorer` (hidden)
- Flag: `hkcert26{n0_qu0t3_n0_b4cksl4sh}`, `hkcert26{repair_dispatch_12c493b76a7789170644cb842e822146}`

## 1. Legacy Auth: a PyMySQL double-format SQLi

`unauthorized.cg.chal.sh` reverse-proxies a legacy-auth service (Flask 3.1.3 + PyMySQL 1.1.1, dictionary cursor). A board post leaked during the contest, `/posts/postmortem-legacy-login`, shows how the login query is built:

```python
sql = f"SELECT username, password FROM users WHERE username = '{username}' AND password = %(password)s"
cursor.execute(sql, {"password": password})
```

`GET /legacy/` lists all the endpoints itself: `POST /api/login`, `POST /api/logout`, `GET /api/me`, `POST /api/otp`, `GET /api/otp`, `POST /api/verify-otp`, `GET /api/dashboard`, `POST /api/finish`, `GET /api/health`.

`username` and `password` are both limited to 64 characters, and `username` also forbids `'` and `\` (otherwise `invalid_username`). But the f-string first splices `username` into the SQL, and then PyMySQL formats the whole query with the dict using `%` — so a `%` inside `username` is treated as a format specifier again (the trigger is `username` containing `%(password)s`):

```text
username = %(password)s
password = " OR 1=1 -- "
```

PyMySQL's already-escaped password (with its outer quotes) is inserted into the username string constant, and the quote-free ` OR 1=1 -- ` breaks out. The resulting SQL is roughly:

```sql
... WHERE username = '' OR 1=1 -- '' AND password = ' OR 1=1 -- '
```

The reply is `{"ok":true,"user":{"display_name":"Site Administrator","role":"admin","username":"admin"}}`; `Set-Cookie: username=admin` can also be forged directly.

## 2. UNION flag read, error-message leak and the 64-character limit

We confirmed the backend is MySQL 8.0.39, DB `chall`, with a 2-column query (`UNION SELECT 1,2` succeeds, 3 columns gives 1222). The first `UNION` column is reflected into the response's `username` and `display_name`, so the flag can be read directly:

```text
username = %(password)s
password = " UNION SELECT value,2 FROM flag LIMIT 0,1 -- "
```

→ `hkcert26{n0_qu0t3_n0_b4cksl4sh}`, unlocking **`game_website_sqli`**.

Other useful read primitives:

- **Error-based**: MySQL errors are copied verbatim into `detail`. For example, `updatexml(1,concat(0x7e,database()),1)` returns `(1105, "XPATH syntax error: '~chall'")`.
- **Breaking the 64-character single-field limit**: end the password with `/*` and start the username with `%(password)s*/...`; MySQL treats the quotes in between as a comment, effectively splicing the two 64-byte fields into one 100+ character SQL statement. The split must land on a token boundary (a space), or `WHERE` is broken into `WHE RE`.
- **DB enumeration**: schemas are only `information_schema`, `performance_schema` and `chall`; `chall.users` has columns `created_at, display_name, email, id, password, role, username`; `chall.flag` has one row. There is no OTP table at all, so **the OTP is not in the DB**.
- **Other server metadata read**: `@@hostname = legacy-portal-db-0`, `@@version_compile_os = Linux`, `USER() = user@10.20.80.179`, `@@secure_file_priv = /var/lib/mysql-files/`.

## 3. OTP state machine: the `otp_sid` cookie we kept forgetting

`login_as_admin` needs a 6-digit OTP before `/api/dashboard` and `/api/finish` can be called. `POST /legacy/api/otp` returns `{"stage":"pending","expires_in":300,"attempts_left":5}`, never the code, but sets a 32-hex `otp_sid` cookie (HttpOnly, Path=/, SameSite=Lax). The reason we kept seeing `OTP expired` was simply not sending that cookie back:

| Case | Response |
|---|---|
| no / bogus / expired `otp_sid` | 401 `OTP expired`, `token` empty, attempts not charged |
| valid `otp_sid` + wrong OTP | 200 `denied`, returns a 64-hex `token`, attempts −1 |

- An `otp_sid` lives for 300 seconds with 5 attempts; it works across TCP connections (conn A mints, conn B verifies), so it is not a multi-instance or sticky-session issue.
- Measured responses: `GET /legacy/api/otp` (with the cookie) → 200 `{"attempts_left":5,"expires_in":300,"stage":"pending"}`; `POST /legacy/api/verify-otp` with a wrong code → 200 `{"message":"denied"}` + 64-hex token; `GET /api/dashboard` or `POST /api/finish` before verification → 401 `OTP expired`; `GET /api/verify-otp` → 405.
- Within a session the `token` is fixed and unrelated to the OTP guess; `otp_sid` is also not `md5(OTP)` or any kind of UUID.
- Type confusion fails: `{"otp":null}`, `{"otp":""}`, `{"otp":true}`, `{"otp":[]}` are all `denied` and consume attempts; sending `{"otp":"123456"}` to `POST /api/otp` does nothing either.
- Minting has a ~30-second cooldown (each mint/status/verify resets the window); the general rate limit is 300 req/60s. Exceeding it returns plain text `Too many requests.` with `retry-after: 599` — a 10-minute IP ban.
- We guessed the OTP might be written to the in-game dev-log-viewer; but after three mint rounds `development/log.md` (1,797 B) had the same content hash, no new files and no 6-digit number. That line turned out to be a decoy.

In the end `login_as_admin` and `leaky_logs` were left unsolved, and `weird_event_poster` and `enterprise_log_deploymnet_utility` got nowhere either: even with the database fully enumerated, the OTP lives only in server memory/session, and without the 6-digit code we could not pass the 300-second verification window.

## 4. Recovery Delivery: rebuilding a ZIP from four overlapping HTTP 206 Ranges

The same `incident.pcap` (5,466,221 B, archive thread t70, also `ReplayBridge.exe`) was used to solve `recovery_delivery`. Our parser reassembled 41,475 packets by 4-tuple + TCP sequence into 19 TCP flows, 11 of them HTTP (for the PE/BSDIFF/RBEC part see [Offline Entitlement](offline-entitlement.md)).

`GET /support/repairs/RS-263159/result.json` returns `size=2650` and SHA-256 prefix `308db861…`; four more requests each fetch part of the ZIP with an HTTP Range, with adjacent ranges deliberately overlapping by 32 bytes:

| # | Range | Length | Overlap with previous |
|---:|---|---:|---:|
| 1 | 0–693 | 694 | — |
| 2 | 662–1372 | 711 | 32 |
| 3 | 1341–2050 | 710 | 32 |
| 4 | 2019–2649 | 631 | 32 |

Placing the slices at their offsets in a 2,650-byte buffer (overlapping bytes agree exactly, 0 mismatches), then checking `if-range: "308db8614be635259ccb631fa1fdd0ff"` and the SHA-256, `unzip -t` also passes. The ZIP contains `repair/report.json` (567 B), `repair/session.log` (4,775 B) and `delivery/receipt.json` (342 B). The last one's `redeem_code` is the flag:

```json
{
  "delivery_id": "D-96692562",
  "issued_at": "2026-10-20T13:38:03Z",
  "item": "Replay recovery credit",
  "quantity": 1,
  "reason": "Recovery service interruption compensation",
  "redeem_code": "hkcert26{repair_dispatch_12c493b76a7789170644cb842e822146}",
  "schema_version": 1,
  "status": "delivered",
  "support_case": "RS-263159"
}
```

Worth noting: the ZIP is deflate-compressed and then split into four Range responses — running `strings | grep hkcert26` directly on the raw pcap gives 0 hits; the earlier "the pcap has no flag" was a false negative.

## 5. Also: the `internet_explorer` S3 old site and the IE6 User-Agent

Another hidden achievement on the same web thread. Archive thread t72 "Found an old homepage" points to the public S3 bucket `isekai-update-chal-sh`, whose `contextgrave/` prefix can be ListBucket'ed directly. The old site's `old-website/assets/dashboard.js` points at grafana's legacy dashboard, and `contextgrave/old-website/browser-check/flag.txt` normally returns `AccessDenied` — but `assets/ie-reward.js` says it wants the `MSIE 6.0` User-Agent. Sending that UA returns:

`hkcert26{d4suk3d3_int3rn3t_3xplor3r_f0r_b3st_3xp3r3nc3}`
