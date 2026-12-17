# Offline Entitlement · PE resources, a non-standard BSDIFF40 trailer, and RBEC stream decryption

- Category: reverse / forensics
- Achievement: `offline_entitlement` ("Bridge Guardian", solved by only 12 teams on the opening night, 285.91 points)
- Attachments: `ReplayBridge.exe` (152,064 B, PE32+ x64), `incident.pcap` (5,466,221 B)
- Flag: **`hkcert26{offline_entitlement_44a13ac3674f7d57ed901b9ab955f246}`**

## 1. Summary

This challenge was initially treated as a log-steganography task; the real core is in the packet capture and the Windows executable. The analysis has three parts:

1. A homemade Python PCAP/TCP reassembler extracted 11 HTTP flows from `incident.pcap`, finding the `worker-0.11.0.bsdiff` patch and the SHA-256 manifest.
2. Extracted the embedded `BridgeWorker` base PE from PE resource **101** of `ReplayBridge.exe`, found that the patch's `BSDIFF40` seek field uses a **non-standard sign-magnitude int64**, and after fixing it reconstructed `BridgeWorker 0.11.0` exactly.
3. Reversed `ReplayBridge.exe`'s `--inspect-entitlement` logic and decrypted PE resource **120** (`RBEC`)'s `ROR8` + SHA-256 stream cipher to obtain and verify the flag; finally, statistically ruled out the supplied logs and CSV as a steganographic channel.

## 2. PCAP reassembly and embedded PE patch reconstruction

### 2.1 HTTP traffic overview

After reassembling `incident.pcap` by 4-tuple and TCP sequence, the key requests include:

| Method | Path | Summary |
|---|---|---|
| `GET` | `/components/stable/update.json` | records `base_sha256=e0ed6b48…`, `target_sha256=94db01a5…`, `patch_format=BSDIFF40`, `size=12520` |
| `GET` | `/components/stable/worker-0.11.0.bsdiff` | 12,520 B patch, SHA-256 matches `update.json` |
| `POST` | `/components/loaded` | reports `worker` generation 9 loaded (`image_sha256=94db01a5…`) |
| `GET` | `/support/replay-support.zip` | 1,490,089 B diagnostics package (4 `.log` files + `frame-times.csv`) |
| `GET` | `/support/repairs/RS-263159/recovery-result.zip` | four overlapping HTTP 206 Range responses (a different challenge, `recovery_delivery`; see [Legacy SQLi and PCAP Reassembly](legacy-sqli-and-pcap.md)) |

### 2.2 PE Resource 101 and the BSDIFF40 sign-magnitude trap

Parsing `ReplayBridge.exe`'s `.rsrc` section (raw offset `0x19400`, 48,128 B) reveals two RCDATA (type 10) entries:

| Resource ID | Size | Content |
|---:|---:|---|
| `101` | 47,616 B | embedded `BridgeWorker` base PE (file offset `103560`), SHA-256 `e0ed6b48…854` exactly matches `base_sha256` |
| `120` | 152 B | `RBEC` entitlement blob |

When applying `worker-0.11.0.bsdiff`, reading the control triple `(x, y, z)` as an ordinary two's-complement int64 produces many `0x800000000000xxxx` values for `z` (for example `0x8000000000004de9`), which drops `oldpos` to `-9.2e18` and ruins the output. The actual format is **sign-magnitude int64** (highest bit is the sign, low 63 bits are the magnitude):

```python
import bz2, hashlib, struct

def seek_value(q: int) -> int:
    return -(q & 0x7FFFFFFFFFFFFFFF) if (q >> 63) else q

def load_patch(raw: bytes):
    assert raw[:8] == b"BSDIFF40"
    _, _, newsize = struct.unpack("<qqq", raw[8:32])
    pos, blocks = 32, []
    for _ in range(3):
        dec = bz2.BZ2Decompressor()
        out = dec.decompress(raw[pos:])
        pos += len(raw[pos:]) - len(dec.unused_data)
        blocks.append(out)
    return blocks, newsize

def apply_patch(base: bytes, blocks, newsize: int) -> bytes:
    ctrl, diff, extra = blocks
    new = bytearray(newsize)
    oldpos = newpos = cpos = dpos = epos = 0
    while newpos < newsize:
        x, y, z = struct.unpack("<QQQ", ctrl[cpos:cpos + 24])
        cpos += 24
        for i in range(x):
            oi = oldpos + i
            v = diff[dpos + i]
            if 0 <= oi < len(base):
                v = (v + base[oi]) & 0xFF
            new[newpos + i] = v
        dpos += x
        newpos += x
        new[newpos:newpos + y] = extra[epos:epos + y]
        epos += y
        newpos += y
        oldpos += x + seek_value(z)
    return bytes(new)
```

After applying the patch, we reconstruct the 61,440-byte `BridgeWorker 0.11.0`, SHA-256 `94db01a57c0b4202246a8480c34054e8ac4c710ef20893387ea6af5360c4ca40`, bit-for-bit identical to `target_sha256`. Checking the three RCDATA entries inside (201–203) shows only documentation and test reference data; the real secret remains in `ReplayBridge.exe`'s resource 120.

## 3. Reversing the RBEC stream cipher

Disassembling `ReplayBridge.exe` (`main` @ `0x140015760`), `--inspect-entitlement` loads RCDATA `120` and hands it to `0x140014c60` for parsing:

```text
0x00  "RBEC"                  (4 B magic)
0x04  version=1, flags=0      (2 B)
0x06  header_len=0x3c (60)    (u16 LE)
0x08  payload_len=92          (u32 LE, 60 + 92 = 152 B)
0x0c  nonce                   (16 B: 718bc1fda147076650d7a71bf67b8c7d)
0x1c  verification digest     (32 B)
0x3c  encrypted payload       (92 B)
```

At VA `0x140014d48`–`0x140014e53`, the decryption loop first rotates byte `i` right by `(i % 7) + 1` bits, then XORs with a SHA-256 counter keystream:

```python
import hashlib, struct

def ror8(v: int, n: int) -> int:
    return ((v >> n) | (v << (8 - n))) & 0xFF

blob = open("rb_res_120.bin", "rb").read()
assert blob[:4] == b"RBEC" and len(blob) == 152
nonce, payload = blob[0x0C:0x1C], blob[0x3C:]
prefix = b"ReplayBridge/offline-entitlement/v1\x00"

plain = bytes(
    ror8(p, (i % 7) + 1)
    ^ hashlib.sha256(prefix + nonce + struct.pack("<I", i // 32)).digest()[i % 32]
    for i, p in enumerate(payload)
)
assert struct.unpack("<I", plain[:4])[0] == 0x324
flag_len = struct.unpack("<H", plain[0x1C:0x1E])[0]   # 62
print(plain[0x1E:0x1E + flag_len].decode())
```

The decrypted structure matches the program's internal checks exactly:

- `plain[0x00:0x04]` = `0x324` (format version)
- `plain[0x04:0x0C]` = `1756623451` (issued timestamp)
- `plain[0x0C:0x1C]` = `87ca5de0e0f2e1ca9357d1814dbec120` (the License ID printed by `--inspect-entitlement`)
- `plain[0x1C:0x1E]` = `62`; the 62 bytes after it are all printable: `hkcert26{offline_entitlement_44a13ac3674f7d57ed901b9ab955f246}`

Re-encrypting in reverse (XOR the same keystream, then `rol8`) restores the original 92-byte payload byte-for-byte; submitting it unlocked `offline_entitlement`.

## 4. Statistical elimination: why the supplied logs are not a second stego channel

To check whether the diagnostics package's four `.log` files and 7,976-line `frame-times.csv` hide a second flag — beyond scanning 2,160 character/bit-plane mappings (0 hits) — we also measured the generator's statistical fingerprint:

| Field | Sample size `n` | Observed distinct | Uniform expectation | Range |
|---|---:|---:|---:|---|
| `cache.log` `duration_us` | 1,863 | 1,782 | 1,774 | 16–18,995 |
| `cache.log` `object` | 1,863 | 1,235 | 1,235 | 0–2,046 |
| `frame-times.csv` `decode_us` | 7,976 | 4,455 | 4,431 | 450–6,500 |
| `frame-times.csv` `present_us` | 7,976 | 2,002 | 2,000 | 160–2,200 |

- In each numeric field, the proportion of low 7-bit residues in `0–31` lies between `0.217–0.266` (uniform expectation `0.25`); there is no printable-ASCII bias.
- All cross-field 8×8 chi-square tests (df=49) give `|z| < 3.5`; no significant dependence between fields.
- The `pts_us` frame-drop positions (1,962 / 9,937 60 fps slots) are uniform mod 4, and run lengths without a drop match a geometric distribution `Geom(p ≈ 0.25)` — simulated jitter, not a steganographic channel.
