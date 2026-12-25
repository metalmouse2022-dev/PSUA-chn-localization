# Translation Workflow (For Translators & AI Agents)

[简体中文](翻译工作流.md) | **English**

> **Historical note (2026-10-28)**: Counts and "completed" notes below are snapshots from 2026-10-24 to 2026-10-25. This repository does **not** publish `work/translation/`, supplemental packs, or translated archives. `build_patched.py` only packs pre-built replacement folders. See [Reproduce and Verify](REPRODUCE_AND_VERIFY.en.md).

## Directory Structure

- `work/translation/`: ~760 TXT files to translate (local only)
  - `词条库_*.txt`: Deduplicated global phrase bank (12,179 unique strings sorted by frequency) — **highest priority**
  - Category files: system/menu, items/equipment, enemies/battle, quests, story, events, character voice lines, misc
  - `manifest.json`: File list (do not modify)
- [Translation Format Specification](TRANSLATION_FORMAT.en.md) — Rules for editing TXT files

## Entry Format

```text
# 00042 [窗口/菜单] @GA_TEXT_J.NBL/WindowText_J.bin:12
> キャンセル
= 取消 (official Traditional Chinese reference line, if present; DO NOT EDIT)
< 取消          <- edit only this line
```

## Pipeline Steps

1. Translate `< ` lines according to [TRANSLATION_FORMAT.en.md](TRANSLATION_FORMAT.en.md).
2. Validate: `python scripts/trans_validate.py work/translation` (must report 0 errors).
3. Inject: `python scripts/trans_import.py` (writes `work/cvm_replace/`).
4. Pack: `python scripts/build_patched.py "outputs/PSUA(cn).chd"`.
5. Playtest in PCSX2 and iterate back to step 1 for fixes.

## Hard Constraints

- Preserve exact count and ordering of `printf` specifiers (`%s`, `%d`, etc.).
- Stick to GB2312 Level-1 Hanzi + glyphs already present in the original font atlas.
- Never add, remove, or reorder entries; never modify `#`, `>`, or `=` lines.
- Escapes: `\n` = newline, `\\` = literal backslash.

## Historical Stats (2026-10-24 / 2026-10-25)

- Total occurrences: 244,911 strings (excluding 8,911 foreign-language leftover containers).
- Unique phrase bank: 12,179 strings (10,996 translated; 1,183 intentionally skipped: network profanity filters, DNAS/online strings, numeric/code strings, foreign leftovers, corrupt strings).
- Supplemental pack (`work/translation_supp/`): 868 newly discovered strings after fixing the AFS parser bug (late story dialogue + My Room / Synthesis shop UI); all 868 translated and validated with intact PUA placeholders (`\uF820`, `\uF620`–`\uF623`, `\uF600`).

## Build Recipe (v6 Finalized Locally)

```bash
# 1. Inject (phrase bank + per-line + placeholder guard + foreign-entry guard + pinned containers)
python scripts/trans_import.py work/translation work/cvm_extracted work/cvm_replace work/all_text.json
# 2. Verify (0 foreign edits / pinned layout parity / 0 invalid embedded pointers)
python scripts/validate_v5.py
# 3. Pack (font -> CVM -> ISO -> CHD)
python scripts/build_patched.py "outputs/PSUA(cn-vN).chd"
```
