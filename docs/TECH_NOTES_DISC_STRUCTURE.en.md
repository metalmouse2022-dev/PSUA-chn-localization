# Technical Notes: Disc Image Structure

[简体中文](技术笔记-镜像结构.md) | **English**

> Format observations from the local Japanese input disc (contains no image data). Re-verify sizes, hashes, and paths against your own disc when reproducing. See [Provenance, Licenses, and Exclusions](PROVENANCE_AND_RELEASE.en.md) for current publishing limits.

## Source Image

| Field | Value |
|---|---|
| File | `PSUA(jap).chd` |
| CHD version | v5 (`cdlz`/`cdzl`/`cdfl`) |
| Logical size | 4,684,453,632 bytes (with subchannel, 2,448 B/unit) |
| Tracks | Single track MODE1, 1,913,584 frames |
| CHD size | 3,383,054,804 bytes (72.2% ratio) |
| Data SHA1 | `a0f572a27b0984f813d1f740f8453c0e8d564066` |

## Unpack Chain

```text
PSUA(jap).chd
  └─ chdman extractcd -> PSUA.bin + PSUA.cue   (work/original/)
       CUE: TRACK 01 MODE1/2048 -> bin is 2,048 B/sector ISO
       PSUA.iso = hardlink to PSUA.bin (zero extra disk usage)
```

`chdman info` reports 2,448 B/unit because CHD stores subchannel data internally; `extractcd` strips it to 2,048 B user data. `scripts/bin2iso.py` remains as a fallback for raw 2,352 B bins.

## ISO9660 Overview

- System ID: `PLAYSTATION`, Volume ID: `ILLUMINUS` (61 files / 7 directories)
- `SYSTEM.CNF`: `BOOT2 = cdrom0:\SLPM_666.63;1`, VER 1.00, NTSC, `HDDUNITPOWER = NIC`

### Key Files

| Path | Size | Role |
|---|---|---|
| `/PSUROFS.CVM` | 3,190,802,432 B | **Main data container** (CRI ROFS 1.52) |
| `/CDPSU0.AFS` | 691,965,952 B | CRI AFS, 17 entries (audio/large data) |
| `/CDPSU1.AFS` | 6,144 B | CRI AFS, 1 entry (`0x1000..0x3000`) |
| `/SLPM_666.63` | 822,400 B | Main boot ELF (primarily IOP/network stack; no substantial game text) |
| `/ERX/PSU.GZ` | 2,894,514 B | gzip-compressed overlay ELF |
| `/MODULES/`, `/NETCNF/` | — | Standard PS2 network/DNAS modules (untouched) |

## `PSUROFS.CVM` Header (`0x00–0x5F`)

```text
00: "CVMH" 00000000
0C: 000007F4   <- header length/version field
20: BE2FC800 6B070D11 39092400   <- timestamp/checksum
30: "ROFSROFS"
38: "BLD Ver.1.52 2003-06-09"
```

No `CD001` within the first 64 KB—this is proprietary CRI ROFS 1.52, not a simple `0x800`-shifted ISO9660.

## `CDPSU0.AFS` Header

```text
00: "AFS\0" 11000000  -> 17 entries
08: Offset table (8-byte stride)
```

## Tool Versions Recorded

| Tool | Version | Source |
|---|---|---|
| `chdman` | 0.287 (`mame0287`) | `umageddon/namDHC` v2.0 |
| PCSX2 | v2.8.2 Windows x64 Qt portable | `PCSX2/pcsx2` |
| `pycdlib` | 1.22 (pip) | Use `PyCdlibIO` with `with` context manager |
| Python | 3.12 | System PATH |
