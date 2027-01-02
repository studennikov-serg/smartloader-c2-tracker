# SmartLoader C2 tracker

> **No longer updated since 2 January 2027.** This repository is archived and read-only, so issues are closed too. The data stays here as it was on that day; the words "daily" and "updated" below describe the time before it. New SmartLoader servers still go to [ThreatFox](https://threatfox.abuse.ch/browse/malware/win.smartloader/).

Command-and-control (C2) infrastructure of **SmartLoader**, a LuaJIT-based loader distributed through fake GitHub
repositories (fake AI tools, cheats, cracked software). The data is extracted automatically from public
MalwareBazaar samples and refreshed daily.

**Updated:** 2027-01-02 · 838 samples analysed (newest first seen 2026-12-06) · 63 C2 IPs · 2 Polygon contracts

## Why this exists

At the first snapshot (2026-12-10), ThreatFox listed only 10 of the 45 C2 addresses extracted here, although every
sample was already public on MalwareBazaar. Of the 63 addresses listed now, 15 were in ThreatFox before
we reported them and 21 were reported by this project.

## How the data is produced

1. SmartLoader samples (`signature: SmartLoader`) are downloaded from [MalwareBazaar](https://bazaar.abuse.ch/browse/signature/SmartLoader/).
2. The obfuscated Lua stage runs in an isolated emulator with no network access. The emulator provides a fake Windows
   process (PEB, loader lists, export tables) and records the API calls the script makes.
3. Each C2 is taken from the arguments of the HTTP calls (`InternetConnectW` / `HttpOpenRequestW`) where the
   beacon `POST /api/<loaderID>` is sent.
4. The Polygon contracts the samples query for their fallback C2 are read with a read-only `eth_call`
   through a public RPC node.

No sample is ever executed on Windows, and none of the listed infrastructure is contacted.

## Current C2 (beacon observed in emulation, last seen in samples since 2026-10-07)

| C2 | samples | first seen | last seen | ThreatFox |
|---|---|---|---|---|
| `213[.]176[.]73[.]161:80` | 36 | 2026-10-21 | 2026-12-06 | submitted by us 2026-12-10 |
| `213[.]176[.]73[.]130:80` | 22 | 2026-10-21 | 2026-12-06 | listed before us |
| `2[.]26[.]124[.]201:80` | 47 | 2026-11-30 | 2026-12-05 | listed before us |
| `213[.]209[.]135[.]3:80` | 34 | 2026-12-03 | 2026-12-05 | submitted by us 2026-12-10 |
| `213[.]176[.]73[.]145:80` | 32 | 2026-12-01 | 2026-12-05 | listed before us |
| `85[.]209[.]129[.]2:80` | 29 | 2026-10-21 | 2026-12-05 | submitted by us 2026-12-10 |
| `144[.]31[.]108[.]194:80` | 13 | 2026-12-04 | 2026-12-05 | listed before us |
| `213[.]176[.]73[.]132:80` | 10 | 2026-12-02 | 2026-12-05 | listed before us |
| `217[.]119[.]129[.]83:80` | 7 | 2026-12-04 | 2026-12-05 | submitted by us 2026-12-10 |
| `89[.]169[.]12[.]130:80` | 3 | 2026-12-04 | 2026-12-05 | submitted by us 2026-12-10 |
| `89[.]169[.]12[.]246:80` | 26 | 2026-03-20 | 2026-12-04 | submitted by us 2026-12-10 |
| `89[.]169[.]12[.]248:80` | 18 | 2026-03-20 | 2026-12-03 | submitted by us 2026-12-10 |
| `217[.]119[.]129[.]122:80` | 1 | 2026-12-03 | 2026-12-03 | listed before us |
| `89[.]169[.]12[.]235:80` | 29 | 2026-02-26 | 2026-12-02 | listed before us |
| `213[.]176[.]73[.]151:80` | 64 | 2026-02-26 | 2026-10-21 | submitted by us 2026-12-10 |
| `94[.]156[.]154[.]6:80` | 56 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |
| `89[.]169[.]12[.]245:80` | 38 | 2026-03-20 | 2026-10-21 | submitted by us 2026-12-10 |
| `217[.]119[.]129[.]121:80` | 37 | 2026-10-21 | 2026-10-21 | listed before us |
| `213[.]176[.]73[.]159:80` | 35 | 2026-03-20 | 2026-10-21 | submitted by us 2026-12-10 |
| `217[.]145[.]226[.]228:80` | 33 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-10 |
| `94[.]156[.]154[.]48:80` | 32 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-10 |
| `213[.]176[.]73[.]162:80` | 23 | 2026-10-21 | 2026-10-21 | listed before us |
| `217[.]119[.]129[.]99:80` | 23 | 2026-04-07 | 2026-10-21 | not listed |
| `217[.]28[.]130[.]150:80` | 23 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |
| `94[.]156[.]154[.]50:80` | 21 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-10 |
| `213[.]176[.]73[.]163:80` | 19 | 2026-04-22 | 2026-10-21 | listed before us |
| `89[.]169[.]12[.]199:80` | 18 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-10 |
| `213[.]176[.]73[.]80:80` | 18 | 2025-02-27 | 2026-10-21 | not listed |
| `94[.]156[.]114[.]56:80` | 18 | 2025-02-27 | 2026-10-21 | not listed |
| `213[.]176[.]72[.]213:80` | 14 | 2026-10-19 | 2026-10-21 | listed before us |
| `144[.]31[.]57[.]67:80` | 13 | 2026-04-07 | 2026-10-21 | listed before us |
| `178[.]236[.]243[.]5:80` | 9 | 2025-02-27 | 2026-10-21 | not listed |
| `80[.]66[.]81[.]11:80` | 9 | 2025-02-27 | 2026-10-21 | not listed |
| `87[.]120[.]36[.]50:80` | 9 | 2025-02-27 | 2026-10-21 | not listed |
| `159[.]255[.]37[.]200:80` | 9 | 2025-02-27 | 2026-10-21 | not listed |
| `77[.]105[.]164[.]65:80` | 9 | 2025-02-27 | 2026-10-21 | not listed |
| `144[.]31[.]57[.]90:80` | 5 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |
| `213[.]176[.]73[.]160:80` | 4 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-10 |
| `89[.]169[.]12[.]202:80` | 3 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |
| `89[.]169[.]12[.]191:80` | 2 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |
| `2[.]27[.]14[.]48:80` | 1 | 2026-10-21 | 2026-10-21 | submitted by us 2026-12-11 |

The full list is in [`data/c2.csv`](data/c2.csv). It also contains older addresses (2024-2025) that are embedded in
samples but never received a beacon in emulation. Treat those as lower confidence.

## Polygon dead-drop contracts

| contract | selector | current value (read on) | used by samples |
|---|---|---|---|
| `0x1823a9a0ec8e0c25dd957d0841e3d41a4474badc` | `0x3bc5de30` | `hxxp://2[.]26[.]124[.]108` (2027-01-02) | 2025-12 .. 2026-12 |
| `0xd68910ed4d4a5a9badf9ec95604cae0f3378479b` | `0xb68d1809` | `hxxp://89[.]169[.]12[.]173` (2027-01-02) | 2025-03 .. 2025-12 |

In emulation, the samples contact the hardcoded C2 first. When it gives no answer, they query the contract and send
the same beacon to the address it returns. The contract therefore looks like a fallback, although the case where the C2
answers was not fully traced. The oldest builds (2024-12 .. 2025-03) used a Pastebin dead drop instead.

## Files

- `data/c2.csv`: C2 IPs with sample counts, first and last seen, role, and ThreatFox status.
- `data/contracts.csv`: Polygon contracts, their getter selectors, and the current value.
- `data/samples.csv`: every analysed sample (sha256, first seen, emulation result, C2, contract, dead drop).

## Caveats

- "First seen" and "last seen" are MalwareBazaar dates of the samples, not observations of the servers.
  Liveness is not checked.
- IP addresses are reused. Several C2s sit in the same /24 as unrelated malware, so blocking whole ranges may
  have side effects.
- Attribution covers the malware family only. Nothing here names or implies a specific actor.

## Related research

- Netskope Threat Labs, [Developers in the Crosshairs: Fake AI Tools Deliver Infostealer](https://threatlabs.netskope.com/blog/2026/08/developers-in-the-crosshairs-fake-ai-tools-deliver-infostealer) (2026-08), which documented the first contract.
- [ThreatFox: SmartLoader](https://threatfox.abuse.ch/browse/malware/win.smartloader/)

## License

The data is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Corrections are welcome as GitHub issues.
