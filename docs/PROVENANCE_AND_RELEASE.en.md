# Provenance, Licenses, and Release Inventory

[简体中文](来源与发布清单.md) | **English**

Documents what is published here and the resulting reproduction limits. The repository has no single umbrella license: third-party licenses apply only to the files that state them, and unlabeled original files are not automatically open-source.

## Included

- Format analyses, workflows, and reproduction notes under `docs/` (no game containers, full extracted text, textures, or audio).
- Independently authored Python utilities under `scripts/` and asset-free `smoke_check.py`.
- `assets/psua-title-screen.png`: User-supplied showcase screenshot of the localized title screen (retains SEGA logos and copyrights; not a game file or patch).
- `scripts/prs.py`: Based on MIT-licensed `rust-ages-prs` (license text at `LICENSES/MIT-rust-ages-prs.txt`). Implements PSU/Legacy extended length `+1` semantics (an older header comment saying "Modern/+10" was inaccurate).
- `scripts/swizzle_ps2_4bit.py`: Licensed GPL-3.0 by Bartłomiej Duda; withheld until its full license text is bundled.

## Excluded Source Code

| Path / Scope | Reason |
|---|---|
| `scripts/rofs_crypt.py` | Port of `tools/cvm_tool_src/rofs_crypt.cpp`; upstream states no license for roxfan's contributions. |
| `tools/cvm_tool_src/` | Mixes unlicensed roxfan code with JayFoxRox's CC0 code. |
| `scripts/nbl.py`, `blewfish.py`, `bf_tables.py` | Derived from `PSULib` / `PSU-Archive-Explorer`, which lacks a clear covering license. |
| `tools/psu_ae_src/` | Third-party source without verified redistribution license for NBL/Blewfish. |
| `scripts/check_log.py` | Bound to personal local session logs. |
| `scripts/swizzle_ps2_4bit.py`, `patch_title_menu.py` | GPL-3.0; withheld pending full license attachment. |
| `scripts/decrypt_par3.py` | Contains lookup table with unverified origin/license. |
| `scripts/patch_text_quick.py`, `make_unit_titles_cn.py` | Embed per-line JP→ZH game translations pending scope review. |

Callers of the excluded modules (CVM/NBL rebuilders, batch text importers/exporters, full build orchestrator) are also withheld so the public snapshot does not ship broken half-pipelines.

## Excluded Data and Binaries

- Original or modified CHD, ISO, CVM, ELF, NBL, AFS files, dumps, and rebuilt outputs.
- Extracted dialogue, all translation TXT/JSON/JSONL files, saves, emulator state, and final disc images.
- Third-party font files, external executables, emulators, and build toolchains.
- Personal release drafts, `docs/项目日志.md` (unrevised historical session archive), and `docs/名词规范.md` (full proper-noun table pending scope review).

## Dependency Summary

Pure-stdlib scripts need no extras. Optional per-script packages: `Pillow` (`font_tool.py`), `pycdlib` (ISO tools), `capstone` (MIPS disassembly), `pyelftools` (ELF cross-referencing). `numpy` and `requests` are used only by unpublished local scripts.
