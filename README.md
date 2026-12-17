# Technical Portfolio

This portfolio contains a Kaggle solo competition report and 12 selected write-ups from SEN Team's HKCERT CTF 2026 preliminary round.

## Kaggle · AI Agent Security: Multi-Step Tool Attacks

**🥈 Silver Medal · 206th of 4,186 teams (top 4.92%) · Solo entry**

[Official Kaggle certificate](https://www.kaggle.com/certification/competitions/billychenbarebone/ai-agent-security-multi-step-tool-attacks) · [Read the report “Throughput Is the Whole Game”](Kaggle/WORKING_NOTE.md)

Each model gets only 8,750 seconds to replay its submission — how can we predict how many points a plan will score? The report builds a cost model from measured input-processing and output-generation speeds, and records why it ultimately kept a submission with a lower public-leaderboard score.

| Final two submissions | Public | Private |
|---|---:|---:|
| Marker-post | 52.710 | 0.600 |
| Email hedge | 14.835 | **15.075** |

All experiments ran in the competition's provided offline test environment.

## HKCERT CTF 2026 · Prelims

After reading all 110 competition write-ups, we selected 12: from USB image forensics, .NET IL decompilation, cryptography and game protocols, to web exploitation and AI prompt injection.

| Write-up | Field | Key idea |
|---|---|---|
| [Ghostdisk](HKCERT_CTF/ghostdisk.md) | forensics | Match the file in the Recycle Bin with its deletion record, then turn the deletion time into a SHA-256 stream key. |
| [Git Garbage Collector](HKCERT_CTF/gits-garbage-collector.md) | forensics | Fix the NTFS fixup parser, rebuild the deleted Git pack and delta, then verify the 401-byte HANDOFF.txt against the tree hash. |
| [Offline Entitlement](HKCERT_CTF/offline-entitlement.md) | reverse / forensics | Extract the embedded worker from a PE resource, fix the BSDIFF40 sign-magnitude trap, then decrypt the RBEC SHA-256 stream cipher. |
| [Legacy Auth and PCAP Range Reassembly](HKCERT_CTF/legacy-sqli-and-pcap.md) | web / forensics | PyMySQL `%(password)s` double-format SQLi plus a recovery ZIP rebuilt from four overlapping HTTP 206 Range responses. |
| [SecretComm](HKCERT_CTF/secretcomm-zk-reverse.md) | reverse / crypto | Decompile 22 Unity DLLs and recover 12 proto schemas; reduce a 290-bit Mordell curve and take apart the P-256 Bulletproofs. |
| [Casino Signal Lab](HKCERT_CTF/casino-signal-lab.md) | crypto / game AI | Recover the roulette seed by enumerating a 16-bit LCG; then infer the blackjack dealer's stand rule from 1,916 measured hands. |
| [Vault](HKCERT_CTF/vault-solver.md) | game AI | A live replay overturns a misère misreading; a 256-bit bitboard negamax + UCT MCTS solver clears both stages. |
| [Dungeon Protocol Exploits](HKCERT_CTF/dungeon-protocol-exploits.md) | game protocol | `DescendFloor` validation gaps let one packet go from 1/F to 3/F; a Boss gate collision desync lets a dash slip through to the chest. |
| [Rhythm Game](HKCERT_CTF/rhythm-game-reverse.md) | web / JS reverse | Reconstruct the JS rolling hash chain, negative `%` semantics and the strictly increasing `currentTime` constraint to clear Easy and Expert. |
| [Fin-Sim and Photo-Kiosk](HKCERT_CTF/finsim-and-photo-kiosk.md) | web / WebSocket | A fruit-driven price-oracle model, plus a hidden canvas settings page and the QR-phishing flow. |
| [AI Court](HKCERT_CTF/ai-court-injection.md) | AI security | Within 50 characters, imperative phrasing beats guard and a verdict-subject tweak beats judge; the jury template is proved to cap at 9/12. |
| [Rising Dragon](HKCERT_CTF/mahjong-medium.md) | game AI | Tune the mahjong bot's attack/defence strategy with shanten, ukeire and point difference. |

Ghostdisk and Git Garbage Collector come from the same 64 MiB USB image: start with Ghostdisk for the full forensic trail, or read Git Garbage Collector first to see the NTFS parser fix directly.

All 12 pieces were compiled from in-competition notes and contain solutions. Some challenges involved AI agents in solving and review. Original challenge attachments and tooling are not included.
