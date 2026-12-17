# Git Garbage Collector · Rebuilding HANDOFF.txt from a deleted pack

- Category: forensics / 401 Unauthorized "ghostdisk"
- Achievement: `gits_garbage_collector` (name/description hidden, 100 gold)
- Hint: `ghostdisk.part4.hint`: *Something in this repository points at a pack that is no longer there.*
- Flag: **`hkcert26{g4rb4g3_c0ll3ct0r_m1553d_0n3_96164da5}`**

## How we found it

1. Extracted `.git` from the [Ghostdisk USB image](ghostdisk.md). Key state:
   - `objects/pack/pack-5fd79a38ee0de0b393c4ff272986ef96e4c06989.idx` exists (MFT record 126, live).
   - The same-named `.pack`'s MFT record 127 is marked **DEL** (deleted), i.e. "the pack is no longer there".
   - `logs/HEAD` shows `a8e5936e` ("commit: exfil: buyer copy") once existed, then `reset: moving to HEAD~1`, leaving only the reflog pointing at it; the object itself lives only in this deleted pack.
2. The `.idx` ends with the pack checksum `51e42241ffb3c0b9fa57cf94a7f3640fb4bc88a0`, but the tail of the pack on disk has been overwritten by INDX metadata, so it cannot be used directly as a complete pack.
3. Extract the deleted pack directly from the image (4 clusters, offset `0x702000`):
   - pack header: `PACK` v2, 5 objects.
   - commit `a8e5936e…` ("exfil: buyer copy")
   - tree `7aefd0f9…`: `HANDOFF.txt` → `0d095b35…`, `proof.bin` → `cf2712ff…`
   - ref-delta `0d095b35…`, base = `00b31d48…` (HANDOFF)
   - blob `cf2712ff…` (proof.bin, 14336 B, store; its tail is overwritten, but we don't need it)
4. The main trap: the old parser saw every loose object with a bad zlib adler checksum and garbled contents, as if "bit rot" had struck. The real cause was a **broken NTFS fixup**: when reading a record, the last two bytes of each sector must be restored from the original bytes saved in the USA array; the old code instead overwrote them with the USN (`03 00`), corrupting the resident `$DATA` (zlib stream). After fixing fixup:
   - all loose objects inflate cleanly, and every SHA-1 equals its filename.
   - MFT record 73 contains the base blob `00b31d48…` = 370-byte HANDOFF:

     ```text
     HANDOFF - if you can read this, my reset failed.
     ...
     least significant bit plane of every channel. The archive keeps it.
     ...
     ```

5. Applied the git delta (base size 370) to the clean base to produce the 401-byte buyer HANDOFF:

   ```text
   HANDOFF (buyer copy) - for HotR only.
   ...
   buyer: HotR  paid: on delivery
   proof for whoever finds this: hkcert26{g4rb4g3_c0ll3ct0r_m1553d_0n3_96164da5}
   ```

## Verification

- Reconstructed blob SHA-1: `SHA1("blob 401\0" + content)` = `0d095b3594a856e3ac51fd90dbd5ec16a6d55ca5`
  → **exactly equals the object id of `HANDOFF.txt` in tree `7aefd0f9`, and also the 5th object in the pack idx**. This is a byte-exact cryptographic verification, not a guess.
- Base blob `00b31d48…`: after fixing fixup, its SHA-1 matches the object id; the content is 370 bytes, matching the delta header's base size of 370.
- Delta object: zlib intact, adler correct; after applying, result size 401 matches the delta header.
- The pack header records 5 objects. The first 3 (commit, tree, ref-delta) inflate completely. The 4th, `proof.bin`, fails zlib validation, but rebuilding `HANDOFF.txt` only needs the delta and the repaired loose blob.

## Two HANDOFF.txt files

The original version's flag unlocked `gits_witness`. The buyer copy we're after belongs to another commit; the answer is hidden in the delta-reconstructed version.
