# Ghostdisk · Recovering a USB vault from a deletion time

- Category: forensics
- Achievement: `gits_ghost_lock`
- Attachment: `case-bb4471-usb.dd.gz`
- Goal: find `hkcert26{...}` in a 64 MiB USB raw image

## 1. Recon

- `gunzip -k` decompress (leaving the original untouched), yielding 67,108,864 bytes.
- MBR partition entry (offset `0x1BE`): type `0x07`, active, start LBA 128, 128,896 sectors.
  - The partition starts at `0x10000`; the VBR is NTFS: 512 B/sector, 8 sectors/cluster (4 KiB), MFT LCN 5370, MFT record 1024 B.
  - The volume's last sector is 129,023 (start byte 66,059,776); the last ~1 MiB of the image is all zeros, with no hidden partition.
- Wrote a Python NTFS parser (fixup, `$STANDARD_INFORMATION`/`$FILE_NAME`/`$DATA`, resident/non-resident runlists) and read 137 FILE records, including deleted files.

Key files:

- `BH-README.txt`: the asset tag has `hkcert26{w3lc0m3_t0_th3_d35k_d5f9195d}` (checkpoint, see below).
- deleted `ghost_manifest.txt`: `serial : BB-4471-9527`, `mount : 2026-09-28 13:58`, `the key is the moment i killed it`.
- `$RECYCLE.BIN/S-1-5-21-.../$R49OA66.GHOST` (117 B, i.e. `VAULT.GHOST`) and `$I49OA66.GHOST` (58 B).
- `.git`: `HANDOFF.txt` reveals another achievement's flag, `gits_witness`. For the deleted pack, see [Git Garbage Collector](gits-garbage-collector.md).

## 2. Approach

The first 88 bytes of `VAULT.GHOST`:

```text
GHOSTVAULT1seal: the moment i killed it (HHMMSS, case clock)
cipher: sha256-counter xor
```

Then 29 bytes of ciphertext. "The moment i killed it" is the instant the file was deleted; the `$I` record's FILETIME is `2026-09-28 06:02:47 UTC` = **14:02:47 HKT** (the case clock is HKT). So HHMMSS = `140247`.

The cipher is SHA-256 counter mode: keystream block 0 = `SHA256(key || uint32_le(0))`, XORed byte by byte.

## 3. Steps

After extracting `$R49OA66.GHOST` from the image:

```python
import hashlib
v = open("$R49OA66.GHOST", "rb").read()
ct = v[88:]                                  # 29 bytes
ks = hashlib.sha256(b"140247" + (0).to_bytes(4, "little")).digest()
pt = bytes(a ^ b for a, b in zip(ct, ks))
print(pt.decode())
```

Output:

```text
hkcert26{d3l3t3d_15_n0t_g0n3}
```

Verification:

- `SHA256("hkcert26{d3l3t3d_15_n0t_g0n3}")` = `92e6fac9912aabcb234f8f9f66c4e061f031b6507f6099ba1060168a972d1625`
- The game's `CTFGame.GhostDisk.dll` contains the UTF-16 checker hash `92e6fac9...d1625`, an exact match.
- The asset tag flag's SHA-256 `7a4318d2...6920e0` also matches another checker hash in the DLL (part1 checkpoint).

## 4. Other leads in the same image

At first we only compared the vault's checker, and wrongly thought the Git flag was a decoy. The submission record confirms all three achievements were unlocked.

| Source | Achievement |
|---|---|
| `BH-README.txt` asset tag | `gits_first_day` |
| `VAULT.GHOST` deletion time | `gits_ghost_lock` |
| `HANDOFF.txt` in Git history | `gits_witness` |

The Recycle Bin also holds a ZIP containing a 16-bit TIFF; extracting the least significant bit of each colour channel recovers another hidden watermark (achievement `gits_blueprint`).
