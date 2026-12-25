# Technical Notes: PSU Full Data Format Pipeline

[简体中文](技术笔记-数据格式链路.md) | **English**

> Records format findings from the local Japanese CHD input. Not every claim has been tested on real PS2 hardware; "verified" refers to local sample/emulator checks logged during development. Key CVM/NBL scripts are omitted pending third-party license review—see [Provenance, Licenses, and Exclusions](PROVENANCE_AND_RELEASE.en.md).

## Pipeline Overview

```text
PSUA(jap).chd                       CHD v5 (chdman extractcd)
  └─ PSUA.bin/.cue/.iso             ISO9660 MODE1/2048 (bin == ISO, hardlinked)
       ├─ /SLPM_666.63              Main boot ELF (no game text)
       ├─ /ERX/PSU.GZ               Main game code (gzip -> 9.1 MB ELF, holds CVM password)
       ├─ /PSUROFS.CVM              ★ Main data container (2.97 GB)
       │    └─ Inner ISO9660        Volume "PSU", 2,005 flat files
       │         ├─ GA_TEXT_XX.NBL      Menu / item / system text
       │         ├─ GA_APC_WORDS_XX.NBL Character voice lines
       │         ├─ DE_FONT.NBL         Font (width table + bitmap + SJIS2UNI)
       │         ├─ SU_*.NBL (336)      Scene / unit data
       │         ├─ XF_*.NBL (1,346)    Map data (1.5 GB)
       │         ├─ XA_*.ADX/.NBL (194) Audio (1.3 GB)
       │         └─ FA_QE_TABLE*.AFS    Mission tables
       └─ /CDPSU0.AFS /CDPSU1.AFS   Supplementary CRI AFS containers
```

## 1. CVM (CRI ROFS)

- Chunk layout: `[4CC:4][BE64 len:8][data]`; `CVMH` header `0x7F4@0x00C`, `ZONE@0x800`.
- Key big-endian fields: file size `@0x1C` (BE64), flags `@0x30` (**`0x10` = TOC encrypted**), `numEntries@0x80`, `isoStartSector@0x88`, `sectorTable@0x100`; inside `ZONE`, `datalocISO = (sector@0x82C, length@0x830)`.
- Sector mapping: physical = logical + `isoStartSector` (`=3`); decryption seed = logical + `datalocISO.sector - isoStartSector` (`=0`).
- Only the TOC (PVD sector 16 through end of directory tree) is encrypted; data sectors are plaintext.
- Password found in `PSU_ERX.elf` VA `0x5667D0`: **`4147a5c2b5fe0357`** → derived key `40 b7 5f 35 53 47 4f 63`.

## 2. NBL (`NMLL`/`TMLL`)

- `NMLL` header (`0x30` B, little-endian): `version@4` (`2` = PRS / `0x800` align; `0x1002` = deflate / `0x40` align), `headerSize@8`, `numFiles@C`, `uncompSize@10`, `compSize@14`, `pointerLen@18`, **`decryptKey@1C`**, `TMLL` info `@20-2C`.
- File table (`0x30 + 0x60*i`): `ident(4) + chunkSize(4) + unk(8)` + **0x30 B Blewfish-encrypted** `{name[0x20] SJIS, position u32, size u32, ptrPos u32, ptrSize u32}` + `subHeader(0x20)`.
- Data area at `(headerSize + 0x7FF) & ~0x7FF`: for v2, Blewfish-decrypt whole blob then PRS-decompress to `uncompSize`.
- Pointer table at `(dataLoc + size + 0x7FF) & ~0x7FF` (array of `i32` relocation slot positions).

## 3. SEGA Blewfish Variant

- Single `u32` key XORed into all 18 P-box entries before standard self-chaining initialization.
- F-function: `((S0[t0] + S1[t1]) ^ S2[t2]) + S3[t3]` using sub-box offsets `256/512/768`.
- ECB 8-byte blocks, little-endian words inside `NMLL`.

## 4. PRS (Legacy Variant, `scripts/prs.py`)

- LSB-first control bits: `1` = literal byte; `0+1` = long copy (2 B: `raw==0` EOF; `size=raw&7`, if `0` read ext byte **`+1`**; `back=8192-((sext16(raw)>>3)&0x1FFF)`); `0+0` = short copy (2-bit len `2..5`, 1 B `back=256-b`).
- Note: An older comment header mistakenly said "Modern (+10)"; the actual implementation matches Legacy (`+1`).

## 5. Text Format

- **UTF-16LE**, NUL-terminated (`0x0000`). `u32[0]` = total file size, followed by offset table pointing to each string.
- Core files in `GA_TEXT_J.NBL` (16 files): `WindowText` (1,203), `ItemGeneral` (726), `DungeonLobby` (130), `EnemyText` (134), `PlayerText` (80), etc.
- Character lines in `GA_APC_WORDS_J.NBL`: `Words_aXX_{char}_J.bin` × 72 (~10,240 strings / 96,901 chars total in core layer).
- Suffixes: `_J` (JP), `_AE` / `_F` / `_G` (multilingual leftovers).

## 6. Font (`DE_FONT.NBL`)

| File | Size | Purpose |
|---|---|---|
| `sega.bin` | 24,936 B | Proportional width table: `(char_code, px_width)` pairs |
| `segafon.bin` | 531,968 B | Glyph bitmap atlas |
| `sjis2uni.bin` | 28,148 B | Shift-JIS → UTF-16LE mapping (`u16` pairs) |

Because rendering is Unicode-driven, localization only needs bitmap atlas expansion plus UTF-16LE Chinese text.

## 7. Tool Mapping Table

| Layer | Tool | Reference |
|---|---|---|
| CHD | `tools/chdman.exe` | MAME 0.287 |
| ISO | `scripts/iso_*.py` (`pycdlib`) | — |
| CVM | `scripts/cvm_extract.py` + `rofs_crypt.py` (omitted) | JayFoxRox/cvm_tool |
| ELF disasm | `scripts/pair_xref2.py` (`capstone` + `pyelftools`) | — |
| NBL / Blowfish | `scripts/nbl.py` / `blewfish.py` (omitted) | PSULib / PSU-Archive-Explorer |
| PRS | `scripts/prs.py` | `rust-ages-prs` (MIT) |
| PS2 4-bit swizzle | `scripts/swizzle_ps2_4bit.py` (omitted, GPL-3.0) | ReverseBox |
| Menu textures / item descriptions | `patch_title_menu.py` / `translate_all_items.py` / `patch_item_expl.py` | Local workspace only |

## 8. UI Textures & 2D Sprites (`GA_TITLE.NBL`)

- **`TMLL` vs `NMLL`**: Unlike `NMLL`, **`TMLL` data blobs are NOT Blewfish-encrypted**—they are pure PRS-compressed (`header` entries still use key `0x29ef94dc`).
- **`ad_titlelogonormal02.svr` (TMLL #108, 32,832 B)**: Title screen mode menu (`PRESS START BUTTON`, `故事模式`, `系统设置`, `网络模式`, `额外模式`), 256×256 4-bit `PSMT4` with PS2 GS VRAM swizzle. Palette index 1 is black core (for orange selection highlight); indices 8..15 are white glow.
- **`ad_text01.svr` (TMLL #118, 32,832 B)**: Sub-menu options mapped by `options.sncp` (`Scene #7`, full-width `X=[0..256]` slices).
- **`ad_title_select01.svr` (TMLL #17, 32,832 B)**: 6-layer horizontal slices (glow / outline / metallic fill) assembled left-and-right by `title_new.sncp` for the subtitle logo plus attribution (`metalmouse汉化`).

## 9. Item & Equipment Descriptions (`XF_ITEMEXPLANETEX_J.AFS`)

- MiniAFS container (17.7 MB), **4,286 entries** (4,285 single-file `atk.k` NBLs + 1 trailing 205,680 B filename table of 48 B records).
- 2,573 unique descriptions after deduplication. All 4,285 entries have `pointer_size = 0` (safe to resize freely).
- Single-string text files must compute `count = table_size // 4` instead of requiring ≥3 offsets.

## 10. Mission/Room AFS Multilingual Layout & NBL Pointer Relocation Fix (v6)

- Each mission AFS holds `N chunks × 10 language entries`. Reliable JP detection checks for **kana in text**, rather than assuming fixed `#x0` indices (e.g., `XF_MYROOM.AFS` orders 10 languages contiguously with JP at `#07`).
- MiniAFS `count` equals the **last index** (`count + 1` pairs total); odd counts are valid.
- **Root cause of the v3/v5 missing room-door bug**:
  - The NBL pointer table does **not** store target pointers—it stores **offsets where embedded `u32` pointers reside inside file data**.
  - When a file shifts by `delta`, **both** (1) the pointer-table slot offset `+= delta` **and** (2) the embedded `u32` target inside file data `+= delta` must be updated.
  - Cross-file embedded pointers (`quest.snr` referencing `text.bin` base `0x0`/`0x4`) cannot be shifted safely; `find_pinned_texts` pins those `text.bin` containers for in-place replacement (layout preserved).
  - Always include `delta != 0` relocation tests—round-trip testing with `delta == 0` never exercises pointer fixing.

## 11. NPC Partner Names & Stage Title Banners (v10)

- **HUD party member names (`GA_APC_TEXT.NBL`)**: 43 names in `ApcText_J.bin` (sync alongside `_CS`/`_CT` if patching).
- **Stage area banners (`unit_title_*.bin`)**: Entry `0` of each mission AFS (`XF_QE_*.AFS`, `FA_QE_*.AFS`), typically 1 string (`T=12, first_str=16, size=48`). Compute entry count strictly via `(first_str - T) // 4`.
