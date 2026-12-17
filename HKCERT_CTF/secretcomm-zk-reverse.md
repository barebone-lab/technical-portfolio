# SecretComm · Full IL decompilation of 22 Unity DLLs and a Mordell curve / Bulletproofs reverse engineering

- Category: reverse engineering / cryptography
- Target: all 22 `CTFGame.*.dll` and `CTFGame.SecretComm*.dll` files from `401 Unauthorized` (corresponding to the high-difficulty achievement `tuning_keyboard_6`)
- Status: **full static reverse engineering and algebraic reduction** (during the contest we lacked a large number-theory solving environment, so the final integer-point search was not completed; the protocol was fully recovered and an earlier misleading video-steganography theory overturned)

## 1. A homemade full IL decompiler and protobuf recovery tool

Facing 22 managed assemblies with **14,138 methods** and **1,957 types** in total, the existing simple scripts lacked method-body boundaries, FieldRVA decoding and protobuf descriptor parsing. We wrote a full decompiler on top of `dnfile` + `dncil`, and used only the Python standard library to extract the `FileDescriptorProto` embedded in `CTFGame.Networking.Wire.dll`, recovering **12 authoritative `.proto` schemas** in one go and locating several key leads for the whole contest:

- Decoded the Konami sequence `int32[10] = (0,0,1,1,2,3,2,3,4,5)` (↑↑↓↓←→←→BA) straight from `FieldRVA`, and found `EnterKonamiCodeCommand` (field 60) is actually an empty message.
- Confirmed that `AchievementEarnedEvent.CtfFlagReward` is hard-coded to pass `ldnull` in `ProtoConvert.ToAchievementEarnedEvent`, and the field does not exist on the wire, ruling out a flag leak via client-pushed logs.
- Confirmed `dev_*` (cmd 100–108) exist in the production wire definition, but no client path can send them and the server unconditionally rejects them (`net.reject.dev_command`).
- Identified that `tuning_keyboard_6` (Parapsychologist) is not a video/dice steganography challenge at all: it is the **SecretComm zero-knowledge proof protocol**, triggered by using the Quest item `signal-calibrator` in the dungeon.

## 2. The SecretComm protocol in full

### 2.1 Dungeon coordinate encoding and the trail format

The three dungeon floors are linearly numbered by a single integer `cell = Offsets[floor - 1] + y * Widths[floor - 1] + x`:

| Floor | Width × height | Cells | Starting offset |
|---:|---|---:|---:|
| 1 | 242 × 198 | 47,916 | 0 |
| 2 | 286 × 234 | 66,924 | 47,916 |
| 3 | 330 × 270 | 89,100 | 114,840 |

The movement trail `entries` downloaded via `SecretCommTrailPageCommand` (field 50) is not encrypted: each cell is a 4-byte big-endian uint32 `(floor << 24) | (x << 12) | y`, capped at 65,536 entries.

### 2.2 Ten prime slots and the Chinese Remainder Theorem (CRT)

The calibration flow has 10 slots with built-in `StopPrimes` (between `130,477` and `193,073`, so all 1/F and 2/F cell numbers are smaller than every prime):

```text
StopPrimes = [176023, 163021, 169733, 170179, 163171,
              130477, 141937, 167801, 158231, 193073]
```

The player runs `CalibrateHere(cell)` at different dungeon cells (at least 4 slots cannot be skipped). After 10 steps the client combines the decided slots with CRT into a single large integer $x$, centres it in $(-M/2, M/2]$, and checks whether it satisfies the **integer Mordell equation**:

$$y^2 = x^3 + B$$

where the production constant $B$ is a 290-bit integer (and `BuildProduction()` hash-checks the parameters itself, so they cannot be tampered with):

```text
B = 1155835262520985874531464062670069142047117030999234823553879381238073282103378439188480
```

## 3. Algebraic reduction: from a 290-bit Mordell curve to a 19-bit curve

$B$ is not a perfect square, so brute-forcing small integers $x$ is hopeless. Factoring $B$ revealed a very structured sixth-power factor:

$$B = 387195 \cdot T^6$$

where:

- $D = 387195 = 3 \times 5 \times 83 \times 311$ (squarefree)
- $T = 37,945,565,829,452 = 2^2 \times 9,486,391,457,363$ (46-bit)

Using the isomorphism $x = T^2 u$, $y = T^3 v$, the original 290-bit curve over $\mathbb{Q}$ reduces directly to a far smaller elliptic curve:

$$E': v^2 = u^3 + 387195$$

We found and verified a rational point on $E'$:

$$(u, v) = \left(\frac{49}{25}, \frac{77782}{125}\right), \qquad \left(\frac{77782}{125}\right)^2 = \left(\frac{49}{25}\right)^3 + 387195$$

Since $5 \nmid T$, the corresponding $x = T^2 \cdot \frac{49}{25}$ is not an integer. But via the group law on $E'(\mathbb{Q})$ or a 2-descent, looking for a rational point whose denominator contains only the factors $2$ and $9,486,391,457,363$ recovers the original curve's integer solution $(x, y)$ directly, and hence the 10 matching cells `x % StopPrimes[i]`.

## 4. The 1.8 KB P-256 Bulletproofs submission structure

Decompiling `Protocol.Submission` and `Protocol.Verifier` confirms that the `submission` sent by `SecretCommTransmitCommand` (field 51) is a strictly fixed-length zero-knowledge proof (no shortcut hash/MAC):

| Offset | Length | Content |
|---:|---:|---|
| `0` | 1 B | Version `0x01` |
| `1` | 33 B | `seal`: compressed P-256 Pedersen commitment (an MSM over `NSeal = 13,313` wires) |
| `34` | 4 B | `trailLength` (big-endian uint32, `1..65536`) |
| `38` | 1 B | `randLen` (`1..128`) |
| `39` | `randLen` | minimal big-endian integer `rand` |
| `39 + randLen` | **1,744 B** | P-256 Bulletproof (`NUsed = 156,390`, `logN = 18`, length $556 + 66 \times 18$) |

The whole circuit uses **Poseidon** over P-256 as its Fiat–Shamir transcript, and the seed is derived from `NameAndSealHash(accountName, B, fingerprint, seal)` (bound to the account name, so another player's submission cannot be replayed). The circuit proves:

1. the private witness $(x, y)$ satisfies $x^3 + B = y^2$;
2. the 10 remainder/quotient pairs satisfy $x = \text{cells}[i] + p_i \cdot \text{quotients}[i]$;
3. the committed `cells` really occur in the Merkle root of the player's dungeon trail, at the challenged positions.

This analysis fully untangles the most complex cryptographic system in the contest: starting from static analysis of 22 DLLs, overturning the time-consuming video-steganography theory, and reducing the problem exactly to a rational-point search on $E': v^2 = u^3 + 387195$ plus a call to the client's built-in prover.
