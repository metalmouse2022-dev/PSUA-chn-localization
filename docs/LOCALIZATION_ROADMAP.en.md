# Localization Roadmap

[简体中文](汉化路线.md) | **English**

> **Snapshot note (2026-10-28)**: This repository publishes format research notes and standalone Python scripts—no game discs, complete translations, build assets, or unverified third-party dependencies. The full CVM/NBL toolchain cannot run standalone from this snapshot. See [Reproduce and Verify](REPRODUCE_AND_VERIFY.en.md) and [Provenance, Licenses, and Exclusions](PROVENANCE_AND_RELEASE.en.md). Earlier phase records below are preserved for historical context.

## Scope Decision (2026-10-24)

**Offline (single-player) content only; leave networking untouched:**
- Skip: all `/NETCNF` modules, DNAS, online lobby/multiplayer/matchmaking UI and text.
- Localize: Story Mode, Extra Mode, menus, items, system messages, and offline-available dialogue.

## High-Level Finding

- Game text lives inside `PSUROFS.CVM` (`GA_TEXT_*.NBL` / `GA_APC_WORDS_*.NBL`) encoded in **UTF-16LE**, rendered natively by Unicode.
- No custom code-table/double-byte hack is required—expanding the font bitmap atlas and writing UTF-16LE Chinese directly suffices. Roughly 3,500 common Hanzi cover the vast majority of text alongside shared CJK kanji.

## Phase Plan

- **Phase 0: Environment** (`2026-10-24`, done) — Workspace, `chdman`, portable PCSX2, `pycdlib` scripts, CHD→ISO extraction.
- **Phase 1: Data Format Pipeline** (`2026-10-24`, done) — CVM decryption (password `4147a5c2b5fe0357`, 2,005 files), NBL decryption/decompression (Blewfish variant + PRS Legacy), UTF-16LE extraction (10,240 strings), font locating (`sega.bin` width table / `segafon.bin` bitmap / `sjis2uni.bin`).
- **Phase 2: Font Reverse-Engineering & Rebuild** — Reverse `segafon.bin` layout, generate Chinese bitmap glyphs, rebuild `sega.bin` widths, verify in PCSX2.
- **Phase 3: Text Pipeline** — Export CSV/JSON with context, locate main story containers (`SU_`/`SS_`/`FA_QE_TABLE`), translate and proofread, write back UTF-16LE.
- **Phase 4: Repacking Pipeline** — NBL rebuild (PRS + Blewfish + pointer relocation), CVM rebuild (in-place preferred), ISO/CHD rebuild, PCSX2 regression pass.

## Key Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Font atlas capacity / memory | Limited glyph count | Build subset of actually used chars; page per context if needed |
| Expanded string length | Pointer table reflow | Chinese UTF-16 is usually shorter than Japanese |
| NBL pointer relocation semantics | Crash after writeback | Match PSULib behavior; test minimal edits first |
| Unlocated story containers | Partial coverage | Audit `SU_`/`SS_`/`QE_TABLE` in Phase 3 |
| Disc LBA layout | Boot failure | Prefer in-place replacement; regression-test reflows |
| Online services (DNAS shut down) | None | Leave `NETCNF` untouched |

## Status Snapshot (2026-10-25, v6 Verified)

**Best local build: `outputs/PSUA(cn-v6).chd`** (room doors confirmed working ✓)

- Phases 1–3 completed locally: full unpack pipeline, expanded font table (9,671 glyphs), full text dump, 10,996-entry deduplicated phrase bank + 868 supplemental strings translated.
- Phase 4 repacking completed and tested: NBL (dual pointer patching), AFS (foreign entries untouched byte-for-byte), CVM, ISO, CHD.
- Kana reduction in quest/room containers: `363,007 -> 9,607` (`-97.4%`). Remaining Japanese consists of `WindowText` online strings (out of scope), pinned containers with tight length bounds, and rare edge strings.
